# GitHub Pages Setup

> 💡 This guide assumes you've already followed the following two articles for connecting your domain to GitHub Pages:
> - [Verifying your custom domain for GitHub Pages](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/verifying-your-custom-domain-for-github-pages)
> - [Managing a custom domain for your GitHub Pages site](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site)

## Installation Guide

1. Go to [GitHub](https://github.com/) and sign in to your account.
2. Navigate to your repository settings.
3. Scroll down to the "Pages" section.
4. Under "Source", select `Deploy from a branch`
5. Select the branch you want to deploy, which is `gh-pages` and the root (`/`) folder for this project.
6. (Optional) If using a custom domain, enter it in the "Custom domain" field.
7. (Optional) If using a custom domain, verify it through DNS records (See the [Cloudflare Setup Guide](Cloudflare-Setup)).
8. (Optional) If using a custom domain, select the "Enforce HTTPS" option (I was personally not able to enable this but I have already enforced HTTPS through Cloudflare anyway).
9. Click "Save".

## Configuration Options

- Branch protection rules (classic):
    - Branch name pattern: `main`
    - Require a pull request before merging: ✅
    - Require status checks to pass before merging: ✅
    - Status checks that are required:
        - `lint` (from GitHub Actions)
        - `build` (from GitHub Actions)
- Actions > General
    - Actions permissions: Allow all actions and reusable workflows
    - Workflow permissions: Read and write permissions
- Actions secrets and variables:
    - Repository secrets:
        - `EMAILJS_PUBLIC_KEY` (from `.env`)
        - `EMAILJS_SERVICE_ID` (from `.env`)
        - `EMAILJS_TEMPLATE_ID` (from `.env`)
        - `RECAPTCHA_SITE_KEY` (from `.env`)

For more information on why the `.env` values need to be copied as GitHub repository secrets, see [this StackOverflow answer](https://stackoverflow.com/a/59320508/18598382).