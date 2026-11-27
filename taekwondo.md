---
layout: default
title: Taekwondo
permalink: /taekwondo/
# GALLERY: add a photo by dropping the file in assets/images/ and adding two lines below.
# Landscape and portrait photos mix automatically into collage rows (like Google Photos).
# The first 5 show on the page; the last preview tile shows "+N" and opens the full album.
# Clicking any photo opens it full screen with arrows to browse.
gallery:
  - src: /assets/images/gallery-taekwondo-wide.svg
    caption: "[PLACEHOLDER: caption 1]"
  - src: /assets/images/gallery-taekwondo-tall.svg
    caption: "[PLACEHOLDER: caption 2]"
  - src: /assets/images/gallery-taekwondo-wide.svg
    caption: "[PLACEHOLDER: caption 3]"
  - src: /assets/images/gallery-taekwondo.svg
    caption: "[PLACEHOLDER: caption 4]"
  - src: /assets/images/gallery-taekwondo-wide.svg
    caption: "[PLACEHOLDER: caption 5]"
  - src: /assets/images/gallery-taekwondo-tall.svg
    caption: "[PLACEHOLDER: caption 6]"
  - src: /assets/images/gallery-taekwondo-wide.svg
    caption: "[PLACEHOLDER: caption 7]"
  - src: /assets/images/gallery-taekwondo.svg
    caption: "[PLACEHOLDER: caption 8]"
  - src: /assets/images/gallery-taekwondo-wide.svg
    caption: "[PLACEHOLDER: caption 9]"
  - src: /assets/images/gallery-taekwondo-tall.svg
    caption: "[PLACEHOLDER: caption 10]"
  - src: /assets/images/gallery-taekwondo-wide.svg
    caption: "[PLACEHOLDER: caption 11]"
  - src: /assets/images/gallery-taekwondo.svg
    caption: "[PLACEHOLDER: caption 12]"
  - src: /assets/images/gallery-taekwondo-wide.svg
    caption: "[PLACEHOLDER: caption 13 — in the album]"
  - src: /assets/images/gallery-taekwondo-tall.svg
    caption: "[PLACEHOLDER: caption 14 — in the album]"
  - src: /assets/images/gallery-taekwondo.svg
    caption: "[PLACEHOLDER: caption 15 — in the album]"
---

# Taekwondo

[PLACEHOLDER: A paragraph about your taekwondo background — when you started, your rank/belt, what it means to you.]

## Videos

<!-- To add a YouTube video: take the video URL, e.g. https://www.youtube.com/watch?v=dQw4w9WgXcQ,
     copy the part after "v=" (the video ID), and paste it in place of YOUTUBE_VIDEO_ID below.
     Copy the whole <div class="video-wrapper"> block to add more videos. -->
<div class="video-wrapper">
  <iframe src="https://www.youtube.com/embed/YOUTUBE_VIDEO_ID"
          title="[PLACEHOLDER: video title]"
          frameborder="0"
          allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
          allowfullscreen></iframe>
</div>
<p class="caption">[PLACEHOLDER: caption for the video — replace YOUTUBE_VIDEO_ID in the file with your video's ID]</p>

## Competition & Training

- [PLACEHOLDER: Competition or achievement, year]
- [PLACEHOLDER: Another achievement, year]

## Photos

{% include photo-gallery.html photos=page.gallery %}
