# Hosting and Deployment

The semplaatsman.nl portfolio uses a combination of services for hosting and deployment, providing a robust and efficient setup.

## Hosting Architecture

This diagram illustrates the interaction between GitHub, Cloudflare, and Namecheap in hosting and serving the semplaatsman.nl website.

![Hosting Architecture Diagram](./assets/Hosting%20Architecture.webp)

> Some icons used in the Hosting Architecture Diagram are provided by [Flaticon](https://www.flaticon.com/).

[Download as .drawio file](./assets/Hosting%20Architecture.drawio)

This process can be divided into 9 steps:

Prerequisites:
<ol type="A">
    <li>Namecheap points the domain to Cloudflare's nameservers</li>
</ol>

Process steps:
1. Developer pushes code to GitHub repository
2. GitHub Actions is triggered to build the website
3. Built files are deployed to GitHub Pages
4. User requests the website through your custom domain
5. Request goes through Cloudflare DNS
6. Cloudflare CDN checks for cached content
7. If not cached, Cloudflare requests content from GitHub Pages
8. GitHub Pages serves the website content to Cloudflare CDN
9. Cloudflare CDN delivers the content to the User

This architecture offers several advantages:
- Free hosting through GitHub Pages
- Global content delivery and improved performance via Cloudflare's CDN
- DDoS protection and other security features from Cloudflare
- Easy SSL setup for HTTPS
- Simplified deployment process through GitHub Actions

## Deployment Process

The deployment process is automated using GitHub Actions:

1. A pull request is made from `development` to `main`.
2. GitHub Actions workflow is triggered.
3. Linting is performed and an ESLint report is generated.
4. The application is built.
5. All checks must be successful
6. The pull request is merged to `main`. 
7. Changes are pushed to the `main` branch.
8. GitHub Actions workflow is triggered.
9. The application is built.
10. Built files are deployed to the `gh-pages` branch.
11. GitHub Pages serves the content from the `gh-pages` branch.
12. Cloudflare caches and distributes the content globally.

For detailed setup instructions, refer to the following guides:
- [GitHub Pages Setup Guide](GitHub-Pages-Setup)
- [Cloudflare Setup Guide](Cloudflare-Setup)
- [Namecheap Setup Guide](Namecheap-Setup)