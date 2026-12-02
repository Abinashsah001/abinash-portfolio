# SEO deployment notes

This update keeps the existing static HTML/CSS/JavaScript portfolio and adds foundational personal SEO.

## Files changed or added
- `index.html`: title, description, canonical URL, Open Graph/Twitter metadata, Person/ProfilePage/WebSite JSON-LD, and descriptive image alternatives.
- `public/robots.txt`: general crawl access and explicit OAI-SearchBot access.
- `public/sitemap.xml`: canonical homepage sitemap.

## Before deploying
1. Confirm `https://abinashkumarsah.com.np/` is the final canonical HTTPS hostname and redirects any alternate host (such as `www`) to it.
2. Confirm `profile.jpeg` is the intended public headshot and that you own or have permission to publish it.
3. Deploy the project using the same Vite build process (`npm run build`).
4. Verify these URLs after deployment:
   - `https://abinashkumarsah.com.np/robots.txt`
   - `https://abinashkumarsah.com.np/sitemap.xml`
   - `https://abinashkumarsah.com.np/profile.jpeg`
5. Add the domain property in Google Search Console and Bing Webmaster Tools; submit `/sitemap.xml`.
6. Use URL Inspection in Search Console to request indexing of the homepage.

## Important
SEO markup does not guarantee a first-place ranking, a Google knowledge panel, or inclusion in ChatGPT answers. Search engines decide indexing and ranking. OAI-SearchBot access supports ChatGPT Search discovery; it does not guarantee a mention or ranking. `GPTBot` is a separate crawler and is not explicitly configured here.

The schema uses only the LinkedIn and GitHub profile URLs supplied by the site owner. Keep all public identity information accurate and consistent.
