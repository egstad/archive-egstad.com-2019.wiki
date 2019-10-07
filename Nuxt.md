# Nuxt Configuration

Nuxt.js is a server-rendered Vue.js framework. This particular repo is running Nuxt `2.9.2` and is made up of the following packages:

- Vue 2
- Vue Router
- Vuex
- Vuex (included only when using the store option)
- Vue Server Renderer (excluded when using mode: 'spa')
- vue-meta

A total of only 60kB min+gzip. Bitchin'. [Learn more about Nuxt here](https://nuxtjs.org/guide).

## Build Scripts

| Command            | Description                            |
|--------------------|----------------------------------------|
| `npm start`        | Launch dev server                      |
| `npm run build`    | Build for production                   |
| `npm run server`   | Serve for production (run build first) |
| `npm run generate` | Build application and generate routes  |
| `npm run lint`     | Lint application                       |

Nuxtlific's `start` command is Nuxt's `nuxt run dev`. For detailed explanation on how things work, check out [Nuxt.js command docs](https://nuxtjs.org/guide/commands/).

## Updated globalName

Keep in mind that Nuxtlific updates Nuxt's global ID from `nuxt` to `app`. Doing so changes the name of a handful of global names. See below.

```bash
{
  id: "__app",
  nuxt: "$app",
  context: "__App__",
  pluginPrefix: "__app",
  readyCallback: "onAppReady",
  loadedCallback: "_onAppLoaded"
}
```

## Nuxtlific Events

In addition to Vue's and Nuxt's hooks, Nuxtlific contains a handful of event emitters that disperse information throughout the app. 

| Emitter          | Description                                                               |
|------------------|---------------------------------------------------------------------------|
| `page::mounted`  | The page has mounted. This informs certain events for teardown/inits/etc. |
| `route::updated` | The page is changing. This informs certain events for teardown/inits/etc. |
| `scroll::start`  | The user has begun scrolling.                                             |
| `scroll::end`    | The user has stopped scrolling.                                           |

### Event Emitter

- Emit inside of a `.vue` file? `this.$app.$emit('page::mounted')`
- Emit inside of a `.js` file? `window.$app.$emit('route::updated', () => {...})`

### Event Listener

- Emit inside of a `.vue` file? `this.$app.$on('page::mounted')`
- Emit inside of a `.js` file? `window.$app.$on('route::updated', () => {...})`

### Event Unsubscribe

To stop listening, run `off` intead. (`this.$app.$off('page::mounted')`)
