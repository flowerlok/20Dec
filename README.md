# Business 360 Dashboard — Vercel deployment

This is a static, single-page HTML dashboard. The `index.html` file is at the project root.

## Deploy with Vercel

1. Extract this ZIP file.
2. Open https://vercel.com/new and import a Git repository containing these files, or use the Vercel CLI from this folder.
3. For a static HTML site, leave the framework preset as **Other** and leave the build command and output directory empty.
4. Deploy. Vercel will serve `index.html` at the project URL.

The dashboard loads Chart.js from jsDelivr, so charts require an internet connection. User-entered data is stored in the browser's LocalStorage and is local to that browser/device.
