# Mixins

## Route Transitions

Out of the box, all pages come with a default fade in/out page transition. To include this in a new page, simply add this to the vue template:

```bash
export default {
  mixins: [routeTransitionFade],
}
```

The animations leverage Nuxt's transition prop and use GSAP to for silky-smooth javascript animations. Creating a new in/out transition shouldn't be too difficult. The default `routeTransitionFade` should be a great starter template. 
