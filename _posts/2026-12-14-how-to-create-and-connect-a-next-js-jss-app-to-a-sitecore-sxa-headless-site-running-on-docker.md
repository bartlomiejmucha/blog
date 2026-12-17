---
layout: post
title: "How to create and connect a Next.js JSS app to a Sitecore SXA headless site running on Docker"
description: "A step-by-step guide to creating a Next.js JSS app with the nextjs-sxa template and connecting it to a Headless SXA site in Docker, including the Sitecore Experience Editor."
date: "2026-12-14 +0100"
tags: [Sitecore, Sitecore 10.5, SXA, Headless Services, JSS, Next.js, Docker]
---
## Why not just follow the walkthroughs?

Sitecore has good walkthroughs for [creating a JSS Next.js app with the initializer](https://doc.sitecore.com/xp/en/developers/hd/23/sitecore-headless-development/walkthrough--creating-a-jss-next-js-application-with-the-jss-initializer.html), for [connecting a code-first app to Sitecore](https://doc.sitecore.com/xp/en/developers/hd/23/sitecore-headless-development/walkthrough--connecting-a-code-first-jss-next-js-application-to-sitecore.html) and for [connecting it to the Sitecore experience editor](https://doc.sitecore.com/xp/en/developers/hd/23/sitecore-headless-development/walkthrough--connecting-a-next-js-jss-app-to-sitecore-editors.html), and SXA has a page on how to [import a JSS app into your headless site](https://doc.sitecore.com/xp/en/developers/sxa/105/sitecore-experience-accelerator/import-a-jss-app-into-your-headless-site.html).

The problem is that the steps are spread across several pages, and the JSS walkthroughs assume a code-first JSS app and a non-SXA site. Some steps are different when you connect the app to a Headless SXA site and run Sitecore in Docker.

On top of that, the current initializer gives you **Next.js 16** and **React 19**. With them, the Experience Editor first showed me a blank page in development mode, and once that was fixed, renderings could not be selected. Neither problem is covered in the official docs. The blank page is explained in [a blog post by Mannkumar Pandya](https://exploringsitecore1.wordpress.com/2026/10/22/sitecore-experience-editor-shows-a-blank-page-after-upgrading-to-next-js-16/), but I didn't find anything about the second one. Images didn't work either.

So this post is the whole path from an empty folder to a working Experience Editor, with every fix I needed along the way.

Everything below was done on the `xm1` Docker setup from the [Sitecore 10.5 Docker article]({{ site.baseurl }}{% post_url 2026-12-02-how-to-run-sitecore-10-5-in-docker-with-spe-sxa-and-headless-services %}), extended with the local deploy folder from the [follow-up article]({{ site.baseurl }}{% post_url 2026-12-07-how-to-deploy-your-files-to-sitecore-10-5-docker-containers %}).

## 0. Prerequisites

- Sitecore 10.5 with SXA and Headless Services running in Docker
- Node.js and npm installed on the host. In this exercise, the Next.js app runs directly on your machine, not in a container.
- The **JSS CLI** [installed globally](https://doc.sitecore.com/xp/en/developers/hd/23/sitecore-headless-development/install-the-jss-cli-globally.html), so you can run `jss` commands from any folder:

  ``` powershell
  npm install -g @sitecore-jss/sitecore-jss-cli
  ```

## 1. Create the app

Run the JSS initializer with two templates, `nextjs` and `nextjs-sxa`, and provide *appName* of your choice:

``` powershell
npx create-sitecore-jss --templates nextjs,nextjs-sxa --appName blog-sxa
```

The initializer then asks a few questions about the app. For data fetching choose **GraphQL**, which is the default and recommended option if you work with SitecoreAI or Experience Edge. For prerendering keep the default, **SSG**.

If you want to use **Sitecore Forms**, choose **REST** and **SSR** instead. Both options can be changed later.

## 2. Fix the npm scripts for npm 12

With npm 12, `jss build`, `jss start:connected` and `jss start:production` all fail immediately:

``` text
npm error code EUNKNOWNCONFIG
npm error Unknown cli flags:
npm error   - --appName (blog-sxa:appName)
npm error   - --language (blog-sxa:language)
...
ERROR: "bootstrap" exited with 1.
```

The scripts use `npm-run-all` 4.1.5. When the `npm_package_name` environment variable is set, it turns every entry of the `config` section in `package.json` into a flag like `--blog-sxa:appName=blog-sxa` and passes it to the sub-script. Older npm versions ignored flags they didn't know, but npm 12 rejects them.

The workaround is to clear `npm_package_name` in the three scripts that call `npm-run-all`. Edit them like this in `package.json`:

``` json
"build": "cross-env NODE_ENV=production npm_package_name= npm-run-all --serial bootstrap next:build",
"start:connected": "cross-env NODE_ENV=development npm_package_name= npm-run-all --serial bootstrap --parallel next:dev start:watch-components",
"start:production": "cross-env-shell NODE_ENV=production npm_package_name= npm-run-all --serial bootstrap next:build next:start",
```

Nothing is lost by doing this. When npm runs each sub-script, it sets `npm_package_name` and the config variables again, and the JSS scripts read the `config` section from `package.json` directly anyway.

## 3. Create the headless site in Sitecore

In the Content Editor, right-click `/sitecore/content` and insert a **Headless Site Collection**, then insert a **Headless Site** under it, as described in the [SXA documentation](https://doc.sitecore.com/xp/en/developers/sxa/105/sitecore-experience-accelerator/create-a-headless-site-collection-and-site.html#create-a-headless-site-collection). I called the site `Blog` which is different from the `blog-sxa` JSS app name.

The wizard creates the whole SXA structure: *Settings*, *Presentation* with headless variants, page designs, partial designs and available renderings. The important item for us is the **Site Grouping** item under `Blog/Settings/Site Grouping`. Its *Site name* field is the name the app will use to find the site.

## 4. Create an API key

The app reads content through the GraphQL endpoint, and every request needs an API key. Create an item under `/sitecore/system/Settings/Services/API Keys` and leave default values.

Copy the item ID. That ID is the API key.

To check the key before going further, ask GraphQL for the list of sites:

``` powershell
$body = '{"query":"{ site { siteInfoCollection { name rootPath } } }"}'
$r = Invoke-RestMethod -Method Post -Uri https://xm1cm.localhost/sitecore/api/graph/edge `
  -Headers @{ sc_apikey = "{YOUR-API-KEY}" } -ContentType "application/json" -Body $body
$r.data.site.siteInfoCollection
```

Your site should be in the result, together with `website`. If you get *Provided SSC API keyData is not valid.*, the ID doesn't match an existing key item. Check the ID, and publish the key item.

## 5. Make Node trust the Docker certificates

The Next.js server fetches content from `https://xm1cm.localhost`, which uses the certificate that `compose-init.ps1` created. The script added its root certificate to the Windows certificate store, but by default Node doesn't use that store. So the first page request fails with *unable to verify the first certificate*.

Tell Node to use the Windows certificate store with a user environment variable:

``` powershell
[Environment]::SetEnvironmentVariable('NODE_USE_SYSTEM_CA', '1', 'User')
```

Then open a new terminal. Node now trusts the same certificates as your browser.

If the page request still fails, but the error now says *self-signed certificate*, the problem is not Node. Traefik serves its own *TRAEFIK DEFAULT CERT*, and its logs say *tls: failed to parse private key*. That happens when `compose-init.ps1` runs in **PowerShell 7**: a `String.Split` call in the SitecoreDockerTools module (10.4.7) behaves differently there, and the RSA algorithm ID ends up missing from the `.key` files. Delete the `.crt` and `.key` files in `traefik\certs`, run `compose-init.ps1` again from **Windows PowerShell 5.1** (`powershell.exe`) and restart the containers.

## 6. Run `jss setup`

`jss setup` asks where your Sitecore is and writes the answers to `scjssconfig.json`, which is gitignored. In the app folder run:

``` powershell
jss setup
```

My answers:

- *Is your Sitecore instance on this machine or accessible via network share?* - yes, and as *Path to the Sitecore folder* use the `deploy\cm` folder from the [previous article]({{ site.baseurl }}{% post_url 2026-12-07-how-to-deploy-your-files-to-sitecore-10-5-docker-containers %}), e.g. `C:\path\to\xm1\deploy\cm`. Anything copied there ends up in the CM container.
- *Sitecore hostname*: `https://xm1cm.localhost`
- *Sitecore import service URL*: keep the default, `https://xm1cm.localhost/sitecore/api/jss/import`.
- *Sitecore API Key*: the ID from step 4.
- *Please enter your deployment secret*: press Enter to generate one.

The app only uses two of those values, the host name and the API key. Environment variables like `SITECORE_API_HOST` and `SITECORE_API_KEY` take priority over this file, so you can also skip `jss setup` and put both values in `.env.local`.

## 7. Clean up and deploy the config patch

The `sitecore/config` folder now has two files, and `jss deploy config` copies both to Sitecore. **Don't deploy them as they are.** They register a site and an app called `blog-sxa`, but with Headless SXA both are already defined in items, so you would get conflicting ones.

**Delete `blog-sxa.deploysecret.config`.** It registers the app with the deployment secret, which is only needed to import items with commands like `jss deploy items`. We don't import anything here. If you ever do, [enter the secret in the *DeploymentSecret* field](https://doc.sitecore.com/xp/en/developers/sxa/105/sitecore-experience-accelerator/import-a-jss-app-into-your-headless-site.html) of the site's *Settings* item instead.

**Edit `blog-sxa.config`.** Remove the `<site>` and `<app>` elements, and add this next to the `default` and `jss` configs:

``` xml
<config name="sxa-jss">
  <rendering>
    <renderingContentsResolver>
      <IncludeServerUrlInMediaUrls>false</IncludeServerUrlInMediaUrls>
    </renderingContentsResolver>
  </rendering>
</config>
```

This makes the media URLs relative, because the app proxies `/-/` URLs to Sitecore. The template sets it only for `default` and `jss`, but SXA uses `sxa-jss`.

Now deploy the cleaned-up config:

``` powershell
jss deploy config
```

It copies the file to `App_Config\Include\zzz` in the `deploy\cm` folder. If you skipped `jss setup`, copy it there by hand.

## 8. Set the site name

Create `.env.local` in the app folder. It is gitignored, so it's the right place for local values:

``` ini
SITECORE_SITE_NAME=Blog
```

Use the exact *Site name* from the Site Grouping item. **This one is easy to miss.** If `SITECORE_SITE_NAME` is empty, the app falls back to the `appName` from `package.json`, which is `blog-sxa`. That site doesn't exist, so the layout comes back empty and every page is a 404.

## 9. Start the app

``` powershell
jss start:connected
```

This runs the bootstrap script (it generates `src/temp/config.js` from `scjssconfig.json` and the env variables), starts `next dev` on [http://localhost:3000](http://localhost:3000), and watches `src/components` for new components.

The home page is still empty, because the `Blog` site has no renderings yet. With the Headless Layout you get three empty placeholders: `headless-header`, `headless-main` and `headless-footer`. To fill them, we need the Experience Editor.

## 10. Share an editing secret between CM and the app

When you open a page in the Experience Editor, the CM sends a POST request to the app's `/api/editing/render` endpoint, and the app sends back the rendered HTML. The endpoint is protected with a shared secret.

The names differ on the two sides: the CM reads `SITECORE_JSS_EDITING_SECRET`, and the Next.js app reads `JSS_EDITING_SECRET`.

Generate an alphanumeric value of at least 16 characters:

``` powershell
-join ((48..57)+(65..90)+(97..122) | Get-Random -Count 32 | % {[char]$_})
```

Add it at the end of the Docker `.env`:

``` ini
SITECORE_JSS_EDITING_SECRET=<your-secret>
```

Pass it to the CM container in `docker-compose.override.yml`:

``` yaml
  cm:
    ...
    environment:
      SITECORE_JSS_EDITING_SECRET: ${SITECORE_JSS_EDITING_SECRET}
    volumes:
      - ${LOCAL_DEPLOY_PATH:-.\deploy}\cm:C:\deploy
```

And add the same value to the app's `.env.local`:

``` ini
SITECORE_SITE_NAME=Blog
JSS_EDITING_SECRET=<your-secret>
```

Then recreate the CM container:

``` powershell
docker compose up -d cm
```

And restart the app with `jss start:connected`, so it picks up the new value.

## 11. Point the rendering host to your app

In code-first JSS, the rendering host URLs are attributes on the `<app>` element in the config patch. With Headless SXA, they live in an item. On the Site Grouping item, the *Predefined application rendering host* field tells you which item that is, usually `/sitecore/system/Settings/Services/Rendering Hosts/Default`. On that item set:

- *Server side rendering engine endpoint URL*: `http://host.docker.internal:3000/api/editing/render`
- *Server side rendering engine application URL*: `http://localhost:3000`

The two URLs are used by different machines. The CM calls the **endpoint URL** server to server, from inside its container, and there `localhost` is the container itself. `host.docker.internal` is the name Docker gives your host. The **application URL** is used by your browser, which runs on the host, so `localhost` is correct there.

If the CM can't reach the app, allow inbound connections on port 3000 in Windows Firewall.

## 12. Fix the blank Experience Editor page

With the dev server running, the Experience Editor showed a blank page, and the browser console was full of 403 errors:

``` text
GET http://localhost:3000/_next/static/chunks/webpack.js 403 (Forbidden)
```

The Next.js 16 dev server blocks cross-site requests for its `/_next` files, and the Experience Editor page (`https://xm1cm.localhost`) loads them from another site (`http://localhost:3000`). [Mannkumar Pandya explains it in detail](https://exploringsitecore1.wordpress.com/2026/10/22/sitecore-experience-editor-shows-a-blank-page-after-upgrading-to-next-js-16/). Only the dev server does this check, so you have a few options:

- **Run a production build** with `jss start:production`. This is the simplest one. The downside is that there is no hot reload, so you have to run it again after every code change.
- **Add a referrer meta tag** in `src/pages/_app.tsx`, as described in the post above. It works in Chrome and Edge, but not in Firefox.
- **Run the dev server over HTTPS** with `next dev --experimental-https`. Then the CM has to call the editing endpoint over HTTPS too and trust the certificate. I didn't try this one.

I decided to use option 1, because it works in every browser and needs no code changes.

## 13. Make renderings selectable

With the scripts loading, I had two more problems. The browser console showed a hydration error on every page load, and after adding a rendering I couldn't select, move or remove it. Fields were editable, but there was no frame and no toolbar.

Both come from the Experience Editor and React 19 working on the same markup. The editor changes the server-rendered HTML before React hydrates it, so React sees a mismatch and renders that part again, which removes the editor's changes. On top of that, JSS 23 wraps every rendering in a `<div style="display: contents">` while editing. That wrapper has no size, so the editor has nothing to draw the frame around.

The fix goes into `src/Layout.tsx`, and it only does anything in the Experience Editor. Change the React import and add one more:

``` tsx
import { JSX, useEffect } from 'react';
import { resetEditorChromes } from '@sitecore-jss/sitecore-jss-nextjs/utils';
```

Add an effect after the `mainClassPageEditing` line. It removes the wrappers and asks the editor to scan the page again:

``` tsx
useEffect(() => {
  if (!isPageEditing) return;
  document.querySelectorAll<HTMLElement>('.editing-mode div').forEach((el) => {
    if (el.style.display === 'contents') {
      el.replaceWith(...Array.from(el.childNodes));
    }
  });
  resetEditorChromes();
}, [isPageEditing]);
```

And replace the content `<div>` at the end of the component, so that in the browser React leaves the editing markup alone:

``` tsx
{isPageEditing && typeof window !== 'undefined' ? (
  <div
    className={mainClassPageEditing}
    dangerouslySetInnerHTML={% raw %}{{ __html: '' }}{% endraw %}
    suppressHydrationWarning
  />
) : (
  <div className={mainClassPageEditing}>{renderContent()}</div>
)}
```

After you run `jss start:production` again and reload the page, renderings get their frame and toolbar, and you can select, move and remove them. One side effect: components are not interactive inside the Experience Editor, so things like click handlers won't run there. Editing and normal visits are not affected.

## 14. Make images work

Add an *Image* rendering to the page, and you run into the next problem. The template uses `NextImage`, a wrapper for `next/image`, and besides the relative URLs from step 7 it needs two more changes.

### 14.1. Stop Traefik from trusting forwarded headers

Proxied images return a 500 error, with this in the CM event log:

``` text
X-Forwarded-Port and port from the host should be the same
```

Next.js sends `X-Forwarded-Host: localhost:3000`, Traefik passes it on, and the port doesn't match. Remove this line from the `traefik` service in `docker-compose.yml`, so Traefik sets its own headers instead:

``` yaml
      - "--entryPoints.websecure.forwardedHeaders.insecure"
```

Then run `docker compose up -d traefik`.

### 14.2. Allow media URLs in `next.config.js`

The page itself still returns a 500 error:

``` text
Error: Image with src "/-/jssmedia/..." is using a query string which is not configured in images.localPatterns.
```

Next.js 16 [doesn't allow query strings](https://nextjs.org/docs/app/guides/upgrading/version-16) in local image URLs by default, and Sitecore media URLs have them. Add `localPatterns` to the existing `images` section:

``` js
localPatterns: [
  { pathname: '/-/media/**' },
  { pathname: '/-/jssmedia/**' },
  { pathname: '**', search: '' }, // the default for everything else
],
```

Restart the app, and the image should be there. If it returns a 404, the JSS media handler is missing on the CM. Update your Dockerfile to match the [Sitecore 10.5 Docker article]({{ site.baseurl }}{% post_url 2026-12-02-how-to-run-sitecore-10-5-in-docker-with-spe-sxa-and-headless-services %}) and rebuild the image.

## So does it work?

Yes. `jss start:connected` serves the `Blog` site on `http://localhost:3000` with hot reload, straight from the CM's `master` database, so you see changes without publishing. For the Experience Editor, run `jss start:production` instead. There you can add SXA renderings to `headless-header`, `headless-main` and `headless-footer`, edit their fields in place and move them around, all rendered by your local Next.js app. Images work too.

From here, adding your own component is a matter of creating a JSON rendering in Sitecore and a React component with the same name in `src/components`.

Happy Sitecoring!
