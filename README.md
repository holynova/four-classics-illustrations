# 四大名著叙事插画

中国文学经典场景的暗调厚涂叙事插画。

[简体中文](README.zh-CN.md) · English

[Live gallery](https://four-classics-illustrations.xiaosang.cc/) · [Source repository](https://github.com/holynova/four-classics-illustrations)

![四大名著叙事插画 live gallery preview](./assets/readme-preview.png)

## Open on your phone

Scan the QR code to visit the live gallery.

![QR code for 四大名著叙事插画](./assets/qr.png)

## What's inside

This collection contains 10 artworks. Ten dark-toned, richly painted narrative illustrations of scenes from classic Chinese literature. The responsive gallery includes filters, batched loading, a keyboard and touch friendly lightbox, and on-demand downloads. Original images are stored in `incoming/`; Sharp generates AVIF, WebP, and JPEG thumbnails and detail renditions during the build.

## Run locally

```bash
pnpm install
pnpm run build
pnpm run preview
```

After changing the collection, update `content/images.yml`, then run `pnpm run ingest` and `pnpm run validate`. `public/media/` and `src/data/` are generated build inputs and outputs; do not edit them by hand.

## License

The gallery code is adapted from the [MIT-licensed Image Gallery Template](https://github.com/holynova/image-gallery-template); that license applies only to the reused code. The artwork is not licensed for reuse. Please obtain permission from the rights holder before copying or redistributing it.
