# Configuration and Customization

This section guides you through the process of configuring and customizing the semplaatsman.nl portfolio for your own use.

## Initial Setup

1. Fork this repository to your GitHub account.

2. Clone your forked repository:
   ```bash
   git clone https://github.com/SemPlaatsman/semplaatsman.nl.git
   cd semplaatsman.nl
   ```

3. Install dependencies:
   ```bash
   npm install
   ```

## File Updates

Update the following files with your personal information:

- `.github/workflows/main.yml`: Modify the workflow to use your domain
- `public/CNAME`: Update with your domain
- `public/robots.txt`: Adjust as needed for your SEO preferences
- `public/site.webmanifest`: Update with your site information
- `public/sitemap.xml`: Update with your site structure
- `src/config/`: Modify configuration variables and asset maps
- `src/i18n/languages.ts`: Update with your supported languages
- `package.json`: Change name, description, and author
- `index.html`: Update meta tags for SEO

## Styling Customization

Modify the SCSS variables in `src/styles/_variables.scss` to customize the site's appearance.

## Content Customization

Update the locale files in `public/locales/` to change the site's content. If you modify the structure of these files, ensure the changes are reflected in the associated components.

## Email Setup

1. Sign up for EmailJS and Mailgun accounts
2. Create an EmailJS service connected to your Mailgun account
3. Create email templates in EmailJS (refer to the [Email System](Email-System) page for details)
4. Set up Cloudflare Email Routing
5. Update the `.env` file with your EmailJS credentials

Refer to the [EmailJS Setup Guide](EmailJS-Setup) and [Mailgun Setup Guide](Mailgun-Setup) for further details. 

## Environment Variables

Copy `.env.example` to `.env` and update the values as needed.

## Hosting Setup

Choose between a custom domain from Namecheap and connected with Cloudflare (recommended) or the default GitHub Pages URL. Follow the detailed instructions in the [Hosting and Deployment](Hosting-and-Deployment) page for your chosen setup.

Remember to test your site thoroughly after making these changes. DNS changes may take some time to propagate, so be patient if your site doesn't work immediately after configuration.
