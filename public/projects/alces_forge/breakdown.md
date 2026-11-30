# Why Was This needed?

When interacting with a cluster, it is nice to have your options presented to you in a way that makes it easy to figure out what this cluster can do.
To this effect, a suite of web tools for interacting with said cluster is very useful, as it can present the usage of a cluster to the user in a clear and convenient way.
An attempt to tackle this can be found in the "Flight Web Suite" section of the Flight Environment page.

[project](flight_environment)

The main issue with this approach is that it was not suited to _every_ cluster.
Some clusters use slurm as their scheduler, while others use OpenPBS.
Some clusters have an accounting database, while others do not.
One organisation may have proprietary software that may not be available to the public, and yet they still want a web UI for it.

These are the problems that Alces Forge aims to solve.
A plugin system would allow theoretically any functionality to be included in the website, from having different plugins for different job schedulers, to a custom plugin for the propritary software.

# Designs

We created a few mockups for how the website should be designed and how it should function, and came up with the following criteria:

Things to like/do/use/create with:

- The framework needs to be able to be used on any configuration of cluster
- Should be skinnable/brandable
   - This may not be a full UI, but it should be considered when designing the HTML/CSS
- Navigation needs to be clear and well-categorized
   - Plugins could indicate what category they are in
- The UI should be Engaging/inviting
- Users should be able to customise their own experience
   - They should be able to enable/disable plugins
   - Plugins should have per-user settings
- There should be a site that centralises plugins - like a marketplace website
- Plugins should be as simple as possible to install
   - They could be a single `.tgz` file or a url that the package can be pulled from
- There should be guidance for novice users
   - This could be after first login
   - It should differentiate where possible between novice and experienced users
- Upgrades should be painless
   - This could be as simple as remove Plugin v1.0.0 and install Plugin v1.0.1
   - It could be more complex such as uploading Plugin v1.0.1 automatically overwrites v1.0.0

Base Features:

- User accounts
   - Logging in
   - Passing authentication to plugins
- Tell the user a story of what to do next
- Landing pages
   - 404, unauthenticated, etc
   - Different pages for users/admins

Things to avoid:

- Plugins depending on each other to avoid spaghetti code
   - Having plugins not depend on each other could result in code duplication between plugins
- Full reskinnability as this would heavily increase complexity
- Information overload
- Too much up front work for users
   - They should be guided or there should be a base environment ready for them to customize from
- Multiple versions of plugins for each framework version
   - i.e. when a new framework is released, plugins are verified/repackaged for that version

:::page-break

# Framework

The way that the framework works is that it is split in two: a backend that serves the API, and a frontend that serves the pages.
A small supervisor script runs the pair as one service.
The backend is a Hono server, and documents its routes with OpenAPI.
The frontend is a Next.js site, where plugin pages live at `/plugins/<id>` and plugins are installed through `/manage`.

A plugin is a self-contained directory.
It consists of:

- `plugin.json`, its manifest
- an optional `settings.json`
- `backend/index.ts`, default-exporting a Hono router mounted at `/api/plugins/<id>`
- `frontend/index.tsx`, default-exporting a React component rendered at `/plugins/<id>`

The component fetches its data client-side with `pluginFetch` from the frontend SDK, which points at the plugin's own API routes.
Plugin code is only allowed to import two things: the backend SDK, which covers routes, errors and manifest types, and the frontend SDK, which covers `pluginFetch` and page types.
Everything else under `backend/src` and `frontend/app` is internal to the framework, and can change between releases.

The manifest is validated on install.
Its `id` has to match the directory name, and may only contain lowercase letters, numbers, hyphens and underscores.
That is deliberately strict: the id is used to build filesystem paths, so a slash or a dot in it would let a bad manifest write outside the plugins directory.
Its `frameworkVersion` is a range, matched against the running framework with semver.

Installing ships the plugin as a `.tgz`, uploaded through `/manage` or `POST`ed to `/api/base/plugins/install`.
On the way in, the install:

- validates the manifest
- writes the plugin into `plugins/<id>/`
- creates a `package.json` for it, and installs its dependencies into the plugin's own `node_modules`
   - the SDKs are wired in with `file:` links, so the framework's own `package.json` and lockfile are never modified
- bundles the backend entry file with esbuild

New routes and pages only exist once the frontend has rebuilt.
To this effect an install asks the service to rebuild and restart, and answers `202` with `{"status": "restartScheduled"}`.
The manage page sends you through the restart automatically.
A failed install rolls back to the previous version, and returns a `400` saying what went wrong.
Uninstalling works the same way in reverse.

The framework version starts at `0.1.0`.
The backend SDK is the compatibility contract: when a release changes its exports in a breaking way, the framework major version bumps.
A plugin declares the range it supports, and the framework skips its endpoints when the range does not match, with a flag in the UI.

Plugins are trusted code.
They run inside the backend process with full privileges, and are compiled into the frontend build.
There is no sandbox, so only install a plugin whose code you would be happy running yourself.

:::page-break

# Frontend Flow

On a fresh install, the website is purely just a framework with no functionality installed.

![homepage](extras/homepage_no_plugin.webp)

In order to install a plugin, users must go to the manage panel, and upload their tgz file.

![manage](extras/manage_no_plugin.webp)

The flow for how a plugin is installed can be seen here:

![video demo](extras/forgeDemo.mp4)

:::page-break

# Plugins

The following are some plugins that we have developed:

## File Manager

This is a plugin that shows the files that are on a cluster and allows users to interact with them.

![file manager](extras/file_manager.webp)

## Modules

This shows the user what modules are installed on a cluster.

![modules](extras/modules.webp)

## Monitor

This plugin interacts with an existing monitoring agent/database that is installed on the cluster and reports on the data it's collected.
This shows how a plugin can be developed for proprietary software.

![monitor](extras/monitor.webp)

## Quota

This interacts with the `quota` command to find out how much storage a user has left.

![quota](extras/quota.webp)

## SACCT Viewer

This is a plugin implementation of the sacct viewer that can be found here:

[project](SACCT_reporter_and_SACCT_API)

## Slurm

This plugin interacts with slurm to run jobs and view the queue.

![slurm](extras/slurm.webp)

:::page-break

# Next Steps

As this is an ongoing project, our next steps is to implement more skinability and implement auth, so the plugins can interact with the existing auth system.
