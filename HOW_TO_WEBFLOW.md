# hugo-home Webflow Usage

This package is JS-only and does not include CSS.

## 1) Add Dependencies (Footer)

```html
<script src="https://cdn.jsdelivr.net/npm/gsap@3.12.5/dist/gsap.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/gsap@3.12.5/dist/ScrollTrigger.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/gsap@3.12.5/dist/Draggable.min.js"></script>
<!-- <script src="https://cdn.jsdelivr.net/gh/zen-aperios/hugo-home@main/hugo-home.min.js"></script> -->
```

## 2) Ensure Markup Exists

The script expects existing project classes/ids such as:

- `.blur-layer`
- `.js-blur-custom`
- `.sticky-wrap`
- `#stack` / `.stack` / `[data-stack]`
- `.card-stack-item`
- `.hero-media-layer`
- `#card-list`, `.card-list-item`, `[data-card]`, `.card-stack`
- `.ticker-slider .track`

## 3) Publish

Publish and hard refresh.
