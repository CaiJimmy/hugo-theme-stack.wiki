Stack uses Hugo's [Page Bundle](https://gohugo.io/content-management/page-bundles/) feature to manage post images and optimize them.

The featured image of each post **must be placed under the same folder as the Markdown file**, as the example below:

```
---
title: "Random post title"
description: "Lorem Ipsum"
date: "2020-08-10 01:00:00+0200"
slug: "example-post"
image: "cover.jpg"
---
```

`image` slug is used to specify the filename. The folder structure could be like:

```
+---Example post
|       cover.jpg
|       example_image.jpg
|       index.md
```

## Insert an image within the post

It's recommended to insert post images in the same way, using the Page Bundle feature. By doing that, Stack can generate different image sizes and delivery the appropriate one using `srcset` feature from HTML5.

Also, the image's width and height attributes are added automatically to avoid the layout shift.

> See [/layouts/_default/_markup/render-image.html](https://github.com/CaiJimmy/hugo-theme-stack/blob/master/layouts/_default/_markup/render-image.html)

Example:

```
---
title: "Random post title"
description: "Lorem Ipsum"
date: "2020-08-10 01:00:00+0200"
slug: "example-post"
image: "cover.jpg"
---

![Example image](example_image.jpg)

```

## Add description and image to taxonomy item

Create `_index.md` file under `content/{Taxonomy}/{Term}/`, with following structure:

```
title: "{Term}"
description: "A description here"
image: "cover.jpg"
```