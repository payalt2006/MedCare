# Content Editing Guide

All copy for MedCare lives in `index.html` so the page can be updated without a build step.

## Editing text

1. Open `index.html` in your editor.
2. Search for the section comment you want to change (for example `<!-- ========== NAVBAR ========== -->`).
3. Update the heading, paragraph or link text directly.

## Replacing images and video

| Asset | Location |
| --- | --- |
| Logo | `logo.png`, `logo_text.png` |
| Hero video | `hero_section_video/` |
| Specialist portraits | `people/`, `portrait_photos/`, `square_photo/` |
| Landscape imagery | `landscape/` |

Keep the same file names when replacing assets so no HTML changes are needed. For best performance, export photos as compressed JPG/WebP under 300 KB and keep the hero video under 10 MB.

## Editing styles

Brand colors, radii and spacing tokens are CSS custom properties at the top of `style.css`. Change them there instead of editing individual rules.
