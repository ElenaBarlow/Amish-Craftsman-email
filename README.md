# The Amish Craftsman promotional email

Hand-written HTML email in `index.html`, with the plain-text alternative in `index.txt`.

## Degradation verification

At a 700px viewport, the normal render and the render with the head `<style>` element removed were byte-identical. The images-blocked render and the render with both images blocked and `<style>` removed were also byte-identical. In other words, the layout, backgrounds, buttons, spacing, and copy do not depend on the head stylesheet; critical presentation is carried by attributes and inline styles.

The verification renders are intentionally not kept in the repository. They cannot be reproduced directly from the committed HTML until the placeholder image host, `https://amish-craftsman.pages.dev`, is replaced with the real deployed asset URL.
