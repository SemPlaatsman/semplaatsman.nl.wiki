# Mailgun Setup

## Installation Guide

1. Go to [Mailgun](https://www.mailgun.com/) and create an account.
2. Verify your account
3. (Optional) Add a payment method, this will give you access to a higher email sending limit and more features (I personally did not add a payment method, since 100 emails a day is enough for me).
4. Add and verify your domain:
   - Go to "Domains" and click "Add New Domain".
   - Enter your domain name (e.g., mg.yourdomain.com).
   - Follow the DNS verification steps provided (See the [Cloudflare Setup Guide](Cloudflare-Setup)).
5. Once verified, note down your API key and domain details.
6. (Optional) If you haven't received an API key, you can create one when opening the menu by clicking on the chevron, and selecting [API Security](https://app.eu.mailgun.com/settings/api_security). On this page you can create a new API key.
7. Go to Send > Sending > Domain settings.
8. Go to SMTP credentials.
9. Click "Add new SMTP user".
10. Create a new SMTP user (I personally created a user named hello@semplaatsman.nl).
11. Note down your SMTP details.

> 💡 The following section is used for adding your SMTP user to a personal inbox (in this case Gmail):

11. Log in to your Gmail account.
12. Click on the gear icon in the top right corner and select "See all settings".
13. Go to the "Accounts and Import" tab.
14. In the "Send mail as" section, click on "Add another email address".
15. Add your SMTP details (I personally chose port 465, which is for encrypted SSL traffic).
16. Make sure to select "Secured connection using SSL".
17. Click "Add Account".
18. Gmail will send a verification code to the email address you're adding. Check your inbox and enter the code in Gmail to complete the verification process.
19. Once verified, you can now send emails from Gmail using your Mailgun email address.

## Configuration Options

No additional configuration options were used besides those from the installation guide.