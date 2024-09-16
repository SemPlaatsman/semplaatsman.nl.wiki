# Email System

The semplaatsman.nl portfolio uses a sophisticated email system that provides multilingual support and obfuscates the developer's personal email address. This system integrates EmailJS, Mailgun, and Cloudflare Email Routing to handle form submissions and email communications efficiently.

## Email Architecture

The email system follows a specific flow to ensure secure and efficient communication. Below is an overview of the email architecture:

![Email Architecture Diagram](./assets/Email%20Architecture.webp)

> Some icons used in the Email Architecture Diagram are provided by [Flaticon](https://www.flaticon.com/).

The process can be divided into 8 steps:

1. A sender submits a message through the contact form on the website.
2. The form data is sent to EmailJS servers.
3. EmailJS sends a submission notification to the custom email address (e.g., hello@semplaatsman.nl).
4. Cloudflare Email Routing directs this email to the developer's personal inbox.
5. EmailJS sends an auto-reply email to the Mailgun service.
6. Mailgun sends the auto-reply email to the sender, using the custom email address.
7. For follow-up communication, the developer can send emails from their personal inbox through Mailgun, appearing as if sent from the custom email address.
8. Mailgun delivers the developer's response to the original sender.

This setup provides several benefits:
- Email address obfuscation
- Multilingual support for both submission notifications and auto-replies
- Streamlined communication process
- Integration with static hosting

For detailed setup instructions, refer to the [EmailJS Setup Guide](EmailJS-Setup) and [Mailgun Setup Guide](Mailgun-Setup).

## Email Templates

The system uses two main email templates:

1. **Contact Submission Template**: Notifies the developer of new form submissions.
![EmailJS Contact Submission Template](./assets/emailjs-contact-submission-template.png)

2. **Auto-Reply Template**: Sends an automatic response to the sender.
![EmailJS Auto-Reply Template](./assets/emailjs-auto-reply-template.png)

Both templates use variables for dynamic content and language-specific text, allowing for seamless multilingual support.

For more information on implementing and customizing these templates, see the [EmailJS Setup Guide](EmailJS-Setup).