# Troubleshooting - MedCare

If something is not working, work through the table below first. When opening an issue, include the error message and the steps you followed.

| Problem | Things to check |
| --- | --- |
| Page appears unstyled | Make sure `style.css` is in the same directory as `index.html` and the path has not changed. |
| Video does not play on mobile | Verify the `muted` and `playsinline` attributes are present on the `<video>` tag. |
| Animations never trigger | Scroll-reveal elements start hidden; check that `script.js` loaded without console errors. |

## General checklist

1. Confirm every prerequisite in [SETUP.md](SETUP.md) is installed.
2. Re-read the configuration in `.env.example` and ensure required values are set.
3. Check the terminal or browser console for the first error message - later errors are often consequences.
4. Search existing issues before opening a new one.
