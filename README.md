# Astro 7.5.1 blog with Pages CMS

Four Markdown stories and local cover images, ready to edit in [Pages CMS](https://app.pagescms.org/). The content and configuration live in your GitHub repository.

## Start a project

1. [Use this template](https://github.com/pagescms/astro-blog-template/generate) to create a GitHub repository.
2. Open [Pages CMS](https://app.pagescms.org/), sign in with GitHub and grant the GitHub App access to the new repository.
3. Choose the repository and open **Blog**. Edit **Swimming before sunrise** and save. Check the commit in `src/content/blog/`.

## Run locally

Use Node.js 24.22.2 or a newer 24.x release and npm. Clone your repository and run these commands from its root.

```sh
npm ci
npm run dev
```

Open [localhost:4321](http://localhost:4321/). Pull the latest commit after saving in Pages CMS.

## Edit content

- [`.pages.yml`](.pages.yml) defines the editor fields and upload locations.
- [`src/content/blog/`](src/content/blog/) contains the posts and their YAML front matter.
- [`src/assets/blog/`](src/assets/blog/) stores images. Select a cover in the editor.

The collection in `src/content.config.ts` checks front matter at build time. Keep posts directly inside `src/content/blog` so the relative cover paths resolve. Astro optimizes each cover and the homepage displays the full stories, newest first. Set **Date** to change the order. Each title links to that story on the homepage.

## Build and deploy

Run `npm run build` and publish the contents of `dist/` at your domain root. Configure your host to build from your publishing branch after each push. Pages CMS commits the files to GitHub. Your host runs the build and deploys the result.

[Astro setup guide](https://pagescms.org/docs/integrations/astro/) · [Pages CMS configuration](https://pagescms.org/docs/configuration/) · [MIT license](LICENSE)
