# Diagrams

This page contains visual representations of the project's architecture and workflows.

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

## Email Architecture

The email system follows a specific flow to ensure secure and efficient communication. Below is an overview of the email architecture:

![Email Architecture Diagram](./assets/Email%20Architecture.webp)

> Some icons used in the Email Architecture Diagram are provided by [Flaticon](https://www.flaticon.com/).

[Download as .drawio file](./assets/Email%20Architecture.drawio)

The process can be divided into 8 steps:

1. A sender submits a message through the contact form on the website.
2. The form data is sent to EmailJS servers.
3. EmailJS sends a submission notification to the custom email address (e.g., hello@semplaatsman.nl).
4. Cloudflare Email Routing directs this email to the developer's personal inbox.
5. EmailJS sends an auto-reply email to the Mailgun service.
6. Mailgun sends the auto-reply email to the sender, using the custom email address.
7. For follow-up communication, the developer can send emails from their personal inbox through Mailgun, appearing as if sent from the custom email address.
8. Mailgun delivers the developer's response to the original sender.