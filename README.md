# Student E-Portfolio

A responsive, static student e-portfolio that can be deployed on Vercel.

## Included features
- Student name, grade and section, school, and class adviser fields
- Editable score table with percentage calculations and average
- Multiple activity photo uploads with editable captions
- Automatic saving in the current browser using localStorage
- Export portfolio data and photos as a JSON backup
- Print-friendly layout

## Deploy to Vercel
1. Extract this ZIP file.
2. Create a new GitHub repository and upload `index.html` and `vercel.json` from this folder.
3. Sign in to https://vercel.com/ and choose **Add New → Project**.
4. Import the GitHub repository.
5. Leave the framework preset as **Other**. No build command or output directory is needed for this static site.
6. Click **Deploy**. Vercel will provide your live website URL.

You can also deploy using the Vercel CLI from this folder with `vercel`.

## Important note about photo storage
This starter version stores portfolio entries and uploaded photos in the visitor's own browser on that device. It does **not** upload photos to a shared online database. Clearing browser data or switching devices can remove access to locally saved entries, so use **Export backup** regularly. If you want students, teachers, or parents to access the same portfolio from different devices, connect a storage/database service (for example, Supabase or Firebase) and add authentication and access rules.

## Customize
Open `index.html` in a code editor to change the title, colors, labels, or layout. The page is plain HTML, CSS, and JavaScript, so it does not require a package installation.
