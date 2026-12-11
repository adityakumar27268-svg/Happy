# HAPPY Dental Care website

A static website: no build step, no server. It works on GitHub Pages as is, including project sites such as `https://yourname.github.io/your-repo/` and custom domains, because every path is relative.

## Put it online
1. Create a GitHub repository and upload everything in this folder, so that `index.html` sits at the top level of the repository.
2. In the repository open **Settings > Pages**, choose **Deploy from a branch**, pick the `main` branch and the `/ (root)` folder, then Save.
3. After a minute your site address appears on that page.

## Add or change photos (no code changes)
Upload image files named after the spot they fill, using **Add file > Upload files** in the repository. Put them in the `images` folder or at the top level, either works. See `images/README.txt` for the names and sizes (`hero`, `dentist`, `clinic`, `gallery-before`, `gallery-after`, `review-1` to `review-3`). Accepted formats: jpg, jpeg, png, webp, avif. Use lowercase names. Wait a minute for GitHub to publish, then refresh the page (Ctrl/Cmd + Shift + R).

## Edit text
Services, statistics, "why choose us" points and patient reviews are in `js/content.js`. Opening hours, the address, the dentist's qualifications and similar details are in `index.html`.

## Booking form
GitHub Pages has no server, so the form cannot email you by itself. Create a free form endpoint (for example at Formspree) and paste its URL into `formEndpoint` in `js/content.js`. Until you do, the form checks the input and shows a success message, but nothing is sent anywhere.

## Folder layout
    index.html        the page
    css/style.css     styles
    js/content.js     editable text content
    js/main.js        behaviour and automatic image pickup
    images/           your photos
    favicon.svg       browser tab icon
    404.html          "page not found" page
    .nojekyll         tells GitHub Pages to serve the files as they are
