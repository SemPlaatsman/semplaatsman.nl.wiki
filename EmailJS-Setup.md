# EmailJS Setup

## Installation Guide

1. Go to [EmailJS](https://www.emailjs.com/) and create an account.
2. Click "Create a new service" and select your email service provider (e.g., Gmail, Outlook). I personally used Mailgun (See the [Mailgun Setup Guide](Mailgun-Setup) for more information).
3. Follow the prompts to connect your email account.
4. Once the service is created, go to "Email Templates" and click "Create new template".
5. Design your email templates for contact form submissions and auto-replies (See [Setting Up Templates](#setting-up-templates)).
6. Save your templates.

## Configuration Options

Since all configuration options (Service ID, Template ID's, etc...) are user-specific and private I cannot show any those values.

## Email Templates

The system uses two main email templates:

1. **Contact Submission Template**: Notifies the developer of new form submissions.
![EmailJS Contact Submission Template](./assets/emailjs-contact-submission-template.png)

2. **Auto-Reply Template**: Sends an automatic response to the sender.
![EmailJS Auto-Reply Template](./assets/emailjs-auto-reply-template.png)

Both templates use variables for dynamic content and language-specific text, allowing for seamless multilingual support.

### Contact Submission Template

This template is designed to notify you of new contact form submissions. Here's a breakdown of its structure:

- **Subject**: `{{submission_subject}}`
- **To Email**: hello@semplaatsman.nl
- **From Name**: `[/contact] {{name}}`
- **From Email**: ☑️ Use Default Email Address
- **Reply To**: `{{email}}`

Content structure:
1. `{{submission_received}}` (Acknowledgment of submission)
2. `{{message}}` (The sender's message)
3. `{{submission_reachabilityMessage}}` (Information about response time)
4. `{{common_regards}}` (Closing salutation)
5. `{{config_domain}}` (Your website domain)

Settings:
- Enable reCAPTCHA V2 verification: ✅
- reCAPTCHA Secret Key: Obtain this by following the [reCAPTCHA Setup Guide](reCAPTCHA-Setup)

The template also has a Linked Auto-Reply email configured, which triggers the Auto-Reply Template.

### Auto-Reply Template

This template sends an automatic response to the person who submitted the contact form. Its structure is as follows:

- **Subject**: `{{autoReply_subject}}`
- **To Email**: `{{email}}` (The sender's email)
- **From Name**: `{{config_senderName}}`
- **From Email**: ☑️ Use Default Email Address
- **Reply To**: hello@semplaatsman.nl

Content structure:
1. `{{autoReply_greetings}}` (Opening greeting)
2. `{{autoReply_appreciationMessage}}` (Thank you message)
3. `{{autoReply_received}}` (Confirmation of received message)
4. `{{message}}` (The original message sent by the user)
5. `{{autoReply_responsePromise}}` (Promise to respond)
6. `{{common_regards}}` (Closing salutation)
7. `{{config_senderName}}` (Your name)
8. `{{autoReply_designation}}` (Your designation)
9. `{{config_domain}}` (Your website domain)

### Template Variables

Both templates make extensive use of variables (denoted by `{{ }}`) which allows for dynamic content insertion and multi-language support. These variables are populated with language-specific content based on the user's language preference. Some key variables include:

From contact form fields:
- `{{name}}`: The sender's name
- `{{email}}`: The sender's email address
- `{{message}}`: The content of the sender's message

From `email.json` locale files:
- `{{submission_subject}}`, `{{autoReply_subject}}`: Dynamic subject lines
- `{{submission_received}}`, `{{autoReply_received}}`: Confirmation messages
- `{{submission_reachabilityMessage}}`, `{{autoReply_responsePromise}}`: Response time information
- `{{common_regards}}`: Closing salutation, used in both the Submission and Auto-Reply templates

From the injected configuration variables:
- `{{config_domain}}`, `{{config_senderName}}`: Configuration variables from your settings

## Setting Up Templates

1. In the EmailJS dashboard, go to the "Email Templates" section.
2. Create a new template for the Contact Submission.
3. Set up the template structure as described above, using the provided variables.
4. Create another template for the Auto-Reply.
5. Set up the Auto-Reply template structure using the variables as shown.
6. In the Contact Submission template settings, configure the Linked Auto-Reply to use the Auto-Reply template.

By using these templates with dynamic variables, you ensure that your email communications are consistent, customizable, and easily adaptable to multiple languages.