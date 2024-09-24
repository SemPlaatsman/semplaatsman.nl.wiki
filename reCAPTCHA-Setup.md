# reCAPTCHA Setup

## Installation Guide

1. Go to the [reCAPTCHA Admin Console](https://www.google.com/recaptcha/admin) and sign in with your Google account.
2. Click on the "+" button to add a new site.
3. Fill in the following details:
   - Label: Choose a descriptive name for your site.
   - reCAPTCHA type: Select "reCAPTCHA v2".
   - Domain: Enter your domain (in my case `semplaatsman.nl`).
   - Owners: Enter your personal address, or any other address of your choice.
4. Under "Advanced Settings":
   - Select "Verify the origin of reCAPTCHA solutions".
   - Check the box for "Send alerts to owners".
5. Accept the reCAPTCHA Terms of Service.
6. Click "Submit" to create your reCAPTCHA.
7. On the next page, you'll see your Site Key and Secret Key. Make note of these, as you'll need them for implementation (see the [EmailJS Setup Guide](EmailJS-Setup)).

## Configuration Options

- reCAPTCHA Type: v2
- Security Preference: Highest security (user always has to solve a CAPTCHA)
- Domain: your domain (in my case `semplaatsman.nl`)
- Verify reCAPTCHA solutions origins: ✅
- Send alerts to owners: ✅