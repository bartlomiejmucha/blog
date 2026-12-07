---
layout: post
title: "How to deploy your files to Sitecore 10.5 Docker containers"
description: "A follow up to the Sitecore 10.5 Docker setup: add the Sitecore Docker tools image and its Development entrypoint, so files dropped into a local deploy folder are synced into the CM and CD containers while they run."
date: "2026-12-07 +0100"
tags: [Sitecore, Sitecore 10.5, Docker]
---
## The problem

In the [previous article]({{ site.baseurl }}{% post_url 2026-12-02-how-to-run-sitecore-10-5-in-docker-with-spe-sxa-and-headless-services %}) we got Sitecore 10.5 running in Docker, together with SPE, SXA and Headless Services. That is a good start, but on a real project you also have your own code: config patches, DLLs, views and so on. These need to end up in `C:\inetpub\wwwroot` inside the CM and CD containers.

You could bake them into the image with a `COPY` instruction in the Dockerfile, but then every small change means rebuilding the image and recreating the container. That is fine for a CI build, but way too slow for local development.

What we want instead is a folder on the host where we publish files into it from Visual Studio and they show up in the running container a moment later.

Why not simply mount a host folder onto `C:\inetpub\wwwroot`? Because on Windows, Docker requires the target folder of a volume to be either empty or not exist at all, and `wwwroot` is full of Sitecore files. So we need a separate folder to mount, and something that copies its content into `wwwroot`.

## How it works

Sitecore ships a **tools image**, `sitecore-docker-tools-assets`. It contains a few PowerShell scripts, and two of them do the work:

- `C:\tools\entrypoints\iis\Development.ps1` is an alternative entrypoint for the IIS based containers (CM and CD). Before it starts IIS, it checks if the `C:\deploy` folder exists. If it does, it starts `Watch-Directory.ps1` as a background job.
- `C:\tools\scripts\Watch-Directory.ps1` runs `robocopy` from `C:\deploy` to `C:\inetpub\wwwroot` every 200 ms. It also listens for deleted files and removes them from `wwwroot` as well.

So the plan is:

1. Copy the `C:\tools` folder from the tools image into our CM and CD images.
2. Replace the default entrypoint with `Development.ps1`.
3. Mount a host folder as `C:\deploy`.

This approach is also described in the Sitecore documentation: [Deploying files into running containers](https://doc.sitecore.com/xp/en/developers/104/developer-tools/deploying-files-into-running-containers.html).

Everything below builds on top of the `xm1` folder from the previous article.

## 1. Extend `.env`

Add these lines at the end of `.env`:

``` ini
SITECORE_TOOLS_REGISTRY=scr.sitecore.com/tools/
TOOLS_VERSION=10.5-ltsc2025
LOCAL_DEPLOY_PATH=.\deploy
```

`SITECORE_TOOLS_REGISTRY` and `TOOLS_VERSION` point to the tools image. As before, if you use the `ltsc2022` folder, use the `-ltsc2022` tag instead. You can check the available tags in the [Image and Tags List](https://github.com/Sitecore/docker-images/tree/master/tags).

`LOCAL_DEPLOY_PATH` is the folder on the host that we will mount into the containers. A relative path is resolved against the `xm1` folder.

## 2. Create the deploy folders

Next to `docker-compose.yml`, create a `deploy` folder with a subfolder for each container:

``` text
xm1
├── build
│   └── ...
├── deploy
│   ├── cd
│   └── cm
├── docker-compose.yml
└── docker-compose.override.yml
```

CM and CD get separate folders, because they don't always need the same files. For example, a config patch that only makes sense on CM goes only to `deploy\cm`.

Whatever you put in these folders is build output, so it shouldn't end up in source control. Add this to `.gitignore`:

``` text
# --- Deploy folders (synced into CM/CD wwwroot by the file watcher) --------
deploy/*/*
```

## 3. Add the tools to the cm Dockerfile

In `build\cm\Dockerfile` add a new `TOOLS_IMAGE` argument, a `tools` stage, and a `COPY` of the `C:\tools` folder.

``` dockerfile
# escape=`

ARG BASE_IMAGE
ARG HEADLESS_SERVICES_IMAGE
ARG SPE_RESOURCES_IMAGE
ARG SXA_RESOURCES_IMAGE
ARG TOOLS_IMAGE

FROM ${TOOLS_IMAGE} as tools
FROM ${HEADLESS_SERVICES_IMAGE} as hs
FROM ${SPE_RESOURCES_IMAGE} as spe
FROM ${SXA_RESOURCES_IMAGE} as sxa
FROM ${BASE_IMAGE}

# Development entrypoint + file watcher (syncs C:\deploy -> C:\inetpub\wwwroot)
COPY --from=tools C:\tools C:\tools

COPY --from=spe C:\module\cm\content C:\inetpub\wwwroot

COPY --from=hs C:\module\cm\content C:\inetpub\wwwroot
COPY --from=hs C:\module\tools C:\module\tools

COPY --from=sxa C:\module\cm\content C:\inetpub\wwwroot
COPY --from=sxa C:\module\tools C:\module\tools

RUN C:\module\tools\Initialize-Content.ps1 -TargetPath C:\inetpub\wwwroot; `
  Remove-Item -Path C:\module -Recurse -Force;
```

Note that we copy to `C:\tools` and not to `C:\module\tools`. The `RUN` instruction at the end removes `C:\module`, and we need the tools to stay in the final image.

## 4. Add the tools to the cd Dockerfile

Same change in `build\cd\Dockerfile`:

``` dockerfile
# escape=`

ARG BASE_IMAGE
ARG HEADLESS_SERVICES_IMAGE
ARG SXA_RESOURCES_IMAGE
ARG TOOLS_IMAGE

FROM ${TOOLS_IMAGE} as tools
FROM ${HEADLESS_SERVICES_IMAGE} as hs
FROM ${SXA_RESOURCES_IMAGE} as sxa
FROM ${BASE_IMAGE}

# Development entrypoint + file watcher (syncs C:\deploy -> C:\inetpub\wwwroot)
COPY --from=tools C:\tools C:\tools

COPY --from=hs C:\module\cd\content C:\inetpub\wwwroot
COPY --from=hs C:\module\tools C:\module\tools

COPY --from=sxa C:\module\cd\content C:\inetpub\wwwroot
COPY --from=sxa C:\module\tools C:\module\tools

RUN C:\module\tools\Initialize-Content.ps1 -TargetPath C:\inetpub\wwwroot; `
  Remove-Item -Path C:\module -Recurse -Force;
```

## 5. Update docker-compose.override.yml

For both `cd` and `cm` we need three things: pass `TOOLS_IMAGE` to the build, switch the entrypoint, and mount the deploy folder as `C:\deploy`. 

``` yaml
services:
  cd:
    image: ${REGISTRY}${COMPOSE_PROJECT_NAME}-cd:${VERSION:-latest}
    build:
      context: ./build/cd
      args:
        BASE_IMAGE: ${SITECORE_DOCKER_REGISTRY}sitecore-xm1-cd:${SITECORE_VERSION}
        HEADLESS_SERVICES_IMAGE: ${SITECORE_DOCKER_MODULES_REGISTRY}sitecore-headless-services-xm1-assets:${SITECORE_HEADLESS_SERVICES_VERSION}
        SXA_RESOURCES_IMAGE: ${SITECORE_DOCKER_MODULES_REGISTRY}sitecore-sxa-xm1-assets:${SITECORE_SXA_VERSION}
        TOOLS_IMAGE: ${SITECORE_TOOLS_REGISTRY}sitecore-docker-tools-assets:${TOOLS_VERSION}
    # Development entrypoint: starts IIS + a watcher that copies C:\deploy into C:\inetpub\wwwroot
    entrypoint: powershell -Command "& C:/tools/entrypoints/iis/Development.ps1"
    volumes:
      - ${LOCAL_DEPLOY_PATH:-.\deploy}\cd:C:\deploy
  cm:
    image: ${REGISTRY}${COMPOSE_PROJECT_NAME}-cm:${VERSION:-latest}
    build:
      context: ./build/cm
      args:
        BASE_IMAGE: ${SITECORE_DOCKER_REGISTRY}sitecore-xm1-cm:${SITECORE_VERSION}
        HEADLESS_SERVICES_IMAGE: ${SITECORE_DOCKER_MODULES_REGISTRY}sitecore-headless-services-xm1-assets:${SITECORE_HEADLESS_SERVICES_VERSION}
        SPE_RESOURCES_IMAGE: ${SITECORE_DOCKER_MODULES_REGISTRY}sitecore-spe-assets:${SITECORE_SPE_VERSION}
        SXA_RESOURCES_IMAGE: ${SITECORE_DOCKER_MODULES_REGISTRY}sitecore-sxa-xm1-assets:${SITECORE_SXA_VERSION}
        TOOLS_IMAGE: ${SITECORE_TOOLS_REGISTRY}sitecore-docker-tools-assets:${TOOLS_VERSION}
    # Development entrypoint: starts IIS + a watcher that copies C:\deploy into C:\inetpub\wwwroot
    entrypoint: powershell -Command "& C:/tools/entrypoints/iis/Development.ps1"
    volumes:
      - ${LOCAL_DEPLOY_PATH:-.\deploy}\cm:C:\deploy
```

`${LOCAL_DEPLOY_PATH:-.\deploy}` means: use `LOCAL_DEPLOY_PATH` from `.env`, and fall back to `.\deploy` if it is not set.

The `Development.ps1` entrypoint still starts IIS at the end, exactly like the default one does, so Sitecore itself works the same way as before.

## 6. Build and start

``` powershell
docker compose up -d --build
```

When the containers are up, check the CM logs:

``` powershell
docker compose logs cm
```

Near the top you should see the watcher being started:

``` text
Development ENTRYPOINT: starting...
Development ENTRYPOINT: 'Watch-Directory.ps1' validating...
What if: Performing the operation "Start file watchers" on target "C:\deploy".
Development ENTRYPOINT: 'Watch-Directory.ps1' starting...
Development ENTRYPOINT: 'Watch-Directory.ps1' started.
Development ENTRYPOINT: ready!
```

If you see *Skipping start of 'Watch-Directory.ps1'* instead, the volume is not mounted. Check the `volumes` section and the `LOCAL_DEPLOY_PATH` value.

## Things to keep in mind

- **The sync is one way.** Files go from `deploy` to `wwwroot`, never back. Changes made inside the container are not copied to the host.
- **Some files are skipped.** By default the watcher ignores `*.user`, `*.cs`, `*.csproj`, `packages.config`, `*ncrunch*`, `.gitignore`, `.gitkeep`, `.dockerignore`, `*.example` and `*.disabled` files, and the `obj`, `Properties` and `node_modules` folders. So you can't deploy a `.disabled` config this way. If you need different rules, `Development.ps1` accepts a `-WatchDirectoryParameters` hashtable that is passed to `Watch-Directory.ps1`. When you use it, you have to give `Path` and `Destination` as well, for example: `powershell -Command "& C:/tools/entrypoints/iis/Development.ps1 -WatchDirectoryParameters @{ Path = 'C:\deploy'; Destination = 'C:\inetpub\wwwroot'; ExcludeFiles = @('Web.config') }"`.
- **Deleting a file deletes it in the container too.** This also applies to stock files. If your `deploy\cm` contains a `Web.config` that overwrote the original one, and you delete it from `deploy\cm`, the watcher deletes `Web.config` from `wwwroot` too. The original is not restored. Recreate the container to get it back: `docker compose up -d --force-recreate cm`. Folders are a different story, because the watcher skips them on delete. If you delete a folder from PowerShell with `Remove-Item -Recurse`, the files inside it are removed one by one, so they are deleted in the container too, but the empty folder stays. If you delete a folder in Explorer, it is moved to the Recycle Bin in one go, and nothing is deleted in the container: the folder and all its files stay there.
- **Deployed files don't live in the image.** They are copied into the container's writable layer. When the container is recreated, they are gone, but on startup the watcher copies everything from `deploy` again. Your deployment survives `docker compose down` and `up`.
- **Changes to `bin` or `App_Config` recycle the application**, the same as on a regular IIS. Give Sitecore a moment after each deploy.

Happy Sitecoring!
