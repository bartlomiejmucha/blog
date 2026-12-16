---
layout: post
title: "jss deploy or not?"
description: "Sitecore recommends starting every JSS project code-first and importing it with jss deploy to set up the proper item structure. But that is not always the right approach."
date: "2026-12-21 +0100"
tags: [Sitecore, Sitecore 10.5, SXA, Headless Services, JSS, Next.js]
---
## Should I run `jss deploy`?

Sitecore [recommends](https://doc.sitecore.com/xp/en/developers/hd/23/sitecore-headless-development/development-workflows.html#recommendations):

> We recommend that all JSS projects start code-first, even if the intent is to switch to Sitecore-first right after scaffolding the new app. Initializing projects from our code-first application samples and then importing them into Sitecore sets up the proper item structures in Sitecore.

Setting up the proper item structure from a code-first sample app means running `jss deploy config` and then `jss deploy items`. However, there are some exceptions, spread across the docs.

## `jss deploy` is not one command

What each one does, according to the [CLI reference](https://doc.sitecore.com/xp/en/developers/hd/23/sitecore-headless-development/sitecore-javascript-rendering-sdk-cli-tools-api-reference.html):

- `jss deploy config` - copies the config patches from `sitecore/config` to the Sitecore instance.
- `jss deploy items` - imports the items defined in the app's code, such as templates and renderings. Content, media and dictionary items are skipped unless you add `--includeContent --includeDictionary` (`-c -d`).
- `jss deploy files` - builds the app and copies the build to the Sitecore instance.
- `jss deploy app` - `jss deploy items` and `jss deploy files` together, with the same options.
- `jss deploy component` and `jss deploy template` - create or update the Sitecore items for a single component or template. [Sitecore-first only](https://doc.sitecore.com/xp/en/developers/hd/23/sitecore-headless-development/sitecore-first-development-workflow.html#scripted-component-scaffolding).

## The exceptions

**[Next.js](https://doc.sitecore.com/xp/en/developers/hd/23/sitecore-headless-development/sitecore-jss-for-next-js-differences-from-jss-for-react-angular-and-vue-js.html#development)**

> Specifically, when working with JSS for Next.js remember the following:
> - Do not use the JSS CLI commands `jss deploy app` or `jss deploy files`.
> - Use `jss deploy items` for code-first item import.

A Next.js app runs on its own server, even for the Experience Editor, so there is no reason to copy its build to Sitecore. `jss deploy app` is out too, because it includes `jss deploy files`.

**[Headless SXA](https://doc.sitecore.com/xp/en/developers/sxa/105/sitecore-experience-accelerator/import-a-jss-app-into-your-headless-site.html)**

> Because you are working on a SXA deployment on JSS, you can skip the config deployment step.

> If you need to define GraphQL endpoints, and therefore using the Config Deployment step, you must comment out app and site nodes in the configuration.

> To import your app, open a command prompt/terminal within your JSS app and run:
>
> `jss deploy app --includeContent --includeDictionary`

In SXA, the site and the app are configured in items, not in the config. If you still need to deploy the config, remove the `<site>` and `<app>` nodes and delete `<appName>.deploysecret.config`, because it registers the app too. The deployment secret goes into the site's *Settings* item.

**`jss deploy app` doesn't fit Next.js.** The same page has a step for Next.js, but the Next.js docs forbid `jss deploy app`. For a Next.js app I would use `jss deploy items` with the same options.

**[After switching to Sitecore-first](https://doc.sitecore.com/xp/en/developers/hd/23/sitecore-headless-development/transitioning-from-code-first-to-sitecore-first.html)**

> When developing Sitecore-first, you *must not run* the `jss deploy app -c -d` command.

`jss deploy app` includes `jss deploy items`, which can overwrite the items you changed in Sitecore.

**[Authors are already working](https://doc.sitecore.com/xp/en/developers/hd/23/sitecore-headless-development/code-first-development-workflow.html#incremental-app-deployment)**

> ...if Content Authors have already started their activities, we recommend you only deploy code artifacts, with the command `jss deploy files`, which does not deploy any items (routes, content, images).

For Next.js, just deploy the app to its own host.

**[Sitecore on Azure](https://doc.sitecore.com/xp/en/developers/hd/23/sitecore-headless-development/walkthrough--deploying-a-jss-application-to-azure.html)**

> When deploying the app to Azure, instead of the `jss deploy app` command, use `jss deploy items` with the same parameters.

## When to use which command

| Command | When it makes sense |
| --- | --- |
| `jss deploy items` | code-first |
| `jss deploy files` | not Next.js |
| `jss deploy app` | code-first and not Next.js |
| `jss deploy config` | not SXA, or SXA with a cleaned-up config |
| `jss deploy component`, `jss deploy template` | Sitecore-first, optional |
{: .table}

The full steps are in the walkthroughs for [React, Angular and Vue.js](https://doc.sitecore.com/xp/en/developers/hd/23/sitecore-headless-development/walkthrough--connecting-a-jss-application-to-sitecore.html) and for [Next.js](https://doc.sitecore.com/xp/en/developers/hd/23/sitecore-headless-development/walkthrough--connecting-a-code-first-jss-next-js-application-to-sitecore.html).

## Next.js, Sitecore-first and SXA

There is nothing to import, the build doesn't go to Sitecore, and SXA already defines the site. So you don't need `jss deploy` to connect the app. I didn't find a page that says it directly, but that is how I connected the app in the [previous article]({{ site.baseurl }}{% post_url 2026-12-14-how-to-create-and-connect-a-next-js-jss-app-to-a-sitecore-sxa-headless-site-running-on-docker %}).

The exception is the config, if your app resizes images. The sizes have to be [whitelisted in `allowedMediaParams`](https://doc.sitecore.com/xp/en/developers/hd/23/sitecore-headless-development/media-handler.html), otherwise Sitecore returns the image without resizing it. The config patch from the Next.js template already has a list of sizes, so add yours if needed and deploy it cleaned up as described above.

For new components, the SXA docs [create the items by hand](https://doc.sitecore.com/xp/en/developers/sxa/105/sitecore-experience-accelerator/walkthrough--building-a-simple-custom-component.html), because they also need a rendering parameters template and a headless variant.

## Less common cases

- **Headless SSR proxy** (not for Next.js): `jss deploy files` can [copy the build to the proxy](https://doc.sitecore.com/xp/en/developers/hd/23/sitecore-headless-development/walkthrough--rendering-a-jss-app-server-side-using-the-headless-jss-proxy.html) instead of Sitecore, if you point `instancePath` in `scjssconfig.json` to it.
- **Additional languages** need [a separate run](https://doc.sitecore.com/xp/en/developers/hd/23/sitecore-headless-development/supporting-multilingual-applications-in-jss.html) for each one, e.g. `jss deploy items --language da-DK -c -d`.
- **Full wipe**, `jss deploy items -c -d -w`, [deletes the imported items first](https://doc.sitecore.com/xp/en/developers/hd/23/sitecore-headless-development/code-first-development-workflow.html#importing-in-full-wipe-mode). Use it only for local development or CI, never where authors work.

## So, deploy or not?

Without SXA, follow the recommendation: start code-first, import once to create the item structure, then switch to Sitecore-first as soon as possible and stop importing. With Headless SXA, the site wizard creates that structure for you, so for a new Next.js app my answer is: not, except for the config when you need it.

Happy Sitecoring!
