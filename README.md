# Larobi's Pizza - Static Website

This project is a simple static website built for Larobi's Pizza in St. Albans, WV.
It includes a menu presentation, order ahead instructions, contact details, and hosting guidance for GitHub Pages and Netlify.

## Files

- `index.html` — main website page for hosting
- `styles.css` — site styling
- `netlify.toml` — Netlify configuration
- `LarobisIndex.html` — working copy for local editing
- `.nojekyll` — helps GitHub Pages serve the site as plain static files
- `images/pizza1.jpeg`, `images/pizza2.jpeg`, `images/pizza3.jpeg` — site photos

## Deploying to Netlify

1. Sign in to Netlify and create a new site from Git.
2. Connect the repository or drag and drop the project folder.
3. Set the publish directory to `/`.
4. Netlify will deploy the site automatically.

### Custom domain on Netlify

1. In Netlify, go to Site Settings → Domain management → Custom domains.
2. Add your custom domain.
3. Follow Netlify's DNS instructions to add the required records.
4. Enable HTTPS once DNS is verified.

## Deploying to GitHub Pages

1. Create a new GitHub repository and upload all files in this folder.
2. In GitHub, open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select the `main` branch and `/root`, then save.
5. Your live URL will be something like `https://yourusername.github.io/repository-name/`.

### Custom domain on GitHub Pages

1. Buy or use a domain you already own.
2. In **Settings → Pages**, enter your custom domain.
3. In your domain provider DNS, point the domain to GitHub Pages using the records GitHub shows.
4. Wait for DNS to verify, then enable **Enforce HTTPS**.

## Ordering ahead

- Call: `(304) 727-4205`
- Email: `larobis1952@gmail.com`
- Address: `2412 MacCorkle Ave, Saint Albans, WV 25177`
- Open daily from 10 AM

## Notes

This site is intentionally static and optimized for quick deployment.
It uses a phone call and email workflow for ordering ahead and does not require a backend.
