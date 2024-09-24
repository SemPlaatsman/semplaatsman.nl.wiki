# Contact Page

The Contact page provides visitors with a means to get in touch with the developer. It features a contact form, additional contact information, and a map showing the developer's location.

[![Contact mockup of semplaatsman.nl](./assets/contact-mockup.png)](https://semplaatsman.nl/contact)

## Key Features

1. **Contact Form**: An interactive form allowing visitors to send messages directly from the website. The form includes fields for:
   - Name
   - Email address
   - Message

2. **Form Validation**: Client-side validation to ensure all required fields are filled and the email address is in a valid format.

3. **reCAPTCHA**: Secure reCAPTCHA validation before email submissions.

4. **Email Integration**: Backend integration (using EmailJS and Mailgun) to process form submissions and send emails to the developer, including an Auto-Reply to the sender.

5. **Map**: An embedded map showing the developer's general location or area of operation.

6. **Success/Error Messages**: Feedback to the user after form submission, confirming successful sending or notifying of any errors.

## Customization

Users of the template can customize the Contact page by:
1. Updating the appropriate config values and asset maps in the config directory.
2. Modifying the content in the corresponding localization files. 
3. Modifying the contact form fields in the component to suit their needs.
4. Adjusting the styling in the component's SCSS module. 
5. Updating the `.env` file to use their own EmailJS, Mailgun, and reCAPTCHA keys.
6. Adding or removing sections as needed by modifying the main Contact component.
7. Customizing email templates in EmailJS and email content in the `useSendEmail` hook.

This structure allows users to create a contact page that fits their specific needs while maintaining the overall design and functionality of the template.
