# Prismic

[Prismic](https://prismic.io) is a headless CMS that is more or less a Contentful clone, but is less robust and far more cost-effective. All in all, it slaps. The largest pain is getting it up and running, which is why this project exists.

Out of the box this repo assumes that you've configured two **Custom Types** within your Prismic repo and have populated them with some content:

• `home` (single, non-repeatable)
• `pieces_single` (repeatable)

Want to use other Custom Types - like `pieces` or whatever? That's fine, but I recommend starting off with these two until you get the hang of it. When you get your sea legs and you're ready to add/edit these types, here are few steps:

## Connect your Prismic account

After your Primic account is setup, head over to Settings > API & Security and grab your API Endpoint here. Once you got it, head over to `prismic-config.js` and plug it into your baseUrl.

```bash
export const prismicConfig = {
  baseUrl: 'ENTER YOUR API ENDPOINT HERE',
}
```


## Adding Prismic Content Types

1. Edit the `generate` property found in `nuxt.config.js`
2. Create a template(s) for your new Content Type `pages/pageName.vue`. For the single, non-repeatable types, I recommend using the Home template `./pages/index.vue` as your starter. For repeatable tyeps, I recommend using the Pieces templates as a starter — `./pages/pieces/index.vue` `./pages/pieces/_slug.vue`.
3. Add/Edit `generatePageData()` found in `prismic-config.js`
4. Test it out by running 'npm run generate'. Something shit the bed? Hope not!
