# Hosting and Deployment

The semplaatsman.nl portfolio uses a combination of services for hosting and deployment, providing a robust and efficient setup.

## Hosting Architecture

![Hosting Architecture Diagram](./assets/Hosting%20Architecture.webp)

The hosting setup involves three main components:

1. **GitHub Pages**: Hosts the static files of the built React application.
2. **Cloudflare**: Acts as a CDN and manages DNS, improving performance and providing additional security features.
3. **Namecheap**: Serves as the domain registrar.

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