# Vid

All videos are rendered using the `vid.vue` component. Out of the box, this component is lazyloaded.

## Props

### Video

The only required prop is an `video` object, in the shape of prismic's video/media data.

### Caption

Can take an array or string. If it's an array, it's to accomodate prismic's rich text data.

### Functionality

- Videos can loop.
- They can autoplay.
- Controls can be hidden or shown
- Can have poster image
- Can be muted

Note that autoplay videos don't autoplay if prefers-reduced-motion is activated.
