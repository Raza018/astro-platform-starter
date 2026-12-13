# Astro on Netlify Platform Starter

This copy of [Netlify’s Astro starter](https://github.com/netlify-templates/astro-platform-starter) uses Astro, React and Tailwind CSS. The walkthrough below uses the same image in two local environments so you can isolate a missing source file from an Image CDN problem.

[Upstream demo](https://astro-platform-starter.netlify.app/) · [Netlify platform overview](https://docs.netlify.com/core/overview/#develop)

## Start with Astro

Install Node.js with npm and Git. From a terminal, run the following commands.

```sh
git clone https://github.com/Raza018/astro-platform-starter.git
cd astro-platform-starter
npm ci
npm run dev
```

Open the URL printed by Astro (usually http://localhost:4321). The home page should say **Netlify Platform Starter for Astro**. A message about full functionality is expected when the Netlify context is absent. Open [/images/corgi.jpg](http://localhost:4321/images/corgi.jpg) to check the source image.

## Run the Netlify examples

Stop Astro with Ctrl+C. From the same directory, use the [Netlify CLI](https://docs.netlify.com/cli/local-development/). If you have an existing test site, run `netlify link` and verify the selected site before starting the server.

```sh
netlify dev
```

Use the proxy URL printed by the CLI. The links below assume port 8888. Substitute the actual port if it differs.

| Check | Expected result | If it fails |
| --- | --- | --- |
| [Original image](http://localhost:8888/images/corgi.jpg) | The corgi photo loads. | Check the proxy URL and the file under `public/images/`. |
| [640 px transformation](http://localhost:8888/.netlify/images?url=/images/corgi.jpg&w=640&fm=webp) | The response is a WebP image. | If the original loads, inspect the response status and Netlify CLI output for the transformation request. |
| [Responsive example](http://localhost:8888/image-cdn) | The page displays the image. | Open the Network panel, filter for `.netlify/images` and reload. Check which width the browser requested. |

[The image page](src/pages/image-cdn.astro) offers 640, 1280 and 2048 pixel widths. The browser chooses a candidate based on layout and pixel density. The page explicitly requests WebP when `CONTEXT` is `dev`, so a deployed response may use a different format.

## Before proposing a change

Run `npm run build` from the project root. For changes to the image example, repeat the checks above and record the command, URL, HTTP status and expected versus actual result. Include Node and Netlify CLI versions with bug reports. Remove tokens and account details from logs before sharing.

## Deploy this copy

[![Deploy to Netlify](https://www.netlify.com/img/deploy/button.svg)](https://app.netlify.com/start/deploy?repository=https://github.com/Raza018/astro-platform-starter)

## Astro commands

All commands are run from the root of the project, from a terminal:

| Command                   | Action                                           |
| :------------------------ | :----------------------------------------------- |
| `npm install`             | Installs dependencies                            |
| `npm run dev`             | Starts local dev server at `localhost:4321`      |
| `npm run build`           | Build your production site to `./dist/`          |
| `npm run preview`         | Preview your build locally, before deploying     |
| `npm run astro ...`       | Run CLI commands like `astro add`, `astro check` |
| `npm run astro -- --help` | Get help using the Astro CLI                     |
