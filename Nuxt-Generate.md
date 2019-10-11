# Generate

Nuxt builds the application and generates every route as a HTML file when `nuxt.generate` is executed during build (or `npm run generate`). It's fucking magical.

All pages on this site are statically rendered — even the dynamic routes (ie. `/pieces/_slug`). This means the site is blazing fast. 🔥

**Note**: We'll be working in `nuxt.config.js` only!

## Generating Dynamic Routes

By default, Nuxt builds every page that isn't dyanamic. For example `_slug.vue` or `_id.vue` don't get rendered, but `information.vue` or `index.vue`, do. 

In order to generate dynamic pages, all we need to do is make an API call to Prismic and pass the response into an array of dynamic routes (objects with a `route` and `payload`).

[Learn more about generating dynamic routes here](https://nuxtjs.org/api/configuration-generate)

## Sitemap Generation

`@nuxtjs/sitemap` is installed in this project and handles the generation of... well... the sitemap.

At the top of `nuxt.config.js`, you'll notice a variable named `siteMapRoutes`. I've gone ahead and defined the top-level pages here and defined important sitemap info like `changefreq` and `priority`. Supposedly this helps search engines understand when and how often to crawl... but like who the fuck knows.

You'll notice that dynamic pages don't exist here — Fuck! Hold on to your butt though, dude. While the dynamic pages are being generated, we push their sitemap route info into `siteMapRoutes`.

`nuxt.sitemap` doesn't run until all pages are generated, meaning that our `siteMapRoutes` array will be up to date with all the goods.

### Blacklist

Blacklisting a single, non-repeatable, page is easy – just add it to `nuxt.sitemap.exclude`.

However, if you want to blacklist a dynamically generated page, you'll need to also tell Prismic to fuck off in `nuxt.generate`. 

For example, there is a page called `/system`, which is essentially a page filled with my library of components for the site. I don't care if someone sees it, but I don't want Google to prioritize it over other pages, so I'd like to leave it out of my sitemap.

I found excluding it in `nuxt.sitemap.exclude` didn't work - `/system` was still in the sitemap. Then I realized, "Oh, wait... `system` is also a dynamic url, and I'm asking Prismic to add that dynamic route to the `siteMapRoutes` array". In short, I think it was being added twice... or something.

That said, my fix is to use Prismic's `not` predicate which checks that the path doesn't match the provided value exactly. By adding `Prismic.Predicates.not('my.page.uid', 'system')` to the query, that page is skipped during `nuxt.generate`.

TL;DR - to blacklist dynamic routes, use Prismic's `not` Predicate and add the route name to `nuxt.sitemap.exclude`
