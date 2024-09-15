# Project Architecture

The semplaatsman.nl project consists of two main parts:
1. The React application (frontend)
2. External services for hosting, email, and content delivery

## React Application Architecture

This project follows a [colocated](https://medium.com/trabe/colocating-react-component-files-the-tools-you-need-c377a61382d3) component-based architecture. Here's an overview of the folder structure:

```text
.github/
└── workflows
    └── main.yml    # GitHub Actions workflow (CI/CD Pipeline)

public/
├── fonts/          # Font files
├── locales/        # Internationalization locales
├── resume/         # Resume PDF files
└── CNAME           # CNAME record pointing to your custom URL

src/
├── assets/         # Assets that are not globally used
├── components/     # Components that are not page-specific
├── config/         # Configuration files and asset mappings
├── contexts/       # Context definitions
├── hooks/          # Custom hooks
├── i18n/           # Internationalization configuration files
├── pages/          # Top-level page-specific components
├── providers/      # Context providers
├── routes/         # Routing configurations
├── skeletons/      # Skeleton components
├── styles/         # Global SCSS styling
├── types/          # General/global types
├── utils/          # Utility functions and helper methods
├── App.tsx
└── main.tsx

.env.example        # Example environment variables
.eslintrc.cjs       # ESLint configuration
.prettierrc         # Prettier configuration
index.html          # Entry point, SEO values for static scrapers are defined here
package.json        # Packages
vite.config.ts      # Vite (build tool) configuration
```

Components (including page components) are structured as follows:

```text
Component/
├── index.ts                  # Provides default export gateway
├── Component.module.scss     # SCSS module with component-specific styling
└── Component.tsx             # Main component
```

### Routing

The application uses React Router for client-side routing. Routes are defined in `src/routes/routes.ts`:

- Each route is defined with a path, a lazily-loaded component, and a page key for i18n.
- The `App.tsx` file sets up the routes using the `Routes` and `Route` components from React Router.
- A `BrowserRouter` is set up in the `main.tsx` file, which is the entry point of the application.

The routing setup allows for:
- Lazy loading of page components for improved performance
- Easy addition of new routes
- Integration with the i18n system for multilingual support

## External Services Architecture

The project integrates several external services:

1. **Hosting**: [GitHub Pages](https://pages.github.com/) hosts the static files of the built React application.
2. **Content Delivery and DNS**: [Cloudflare](https://www.cloudflare.com/) acts as a CDN and manages DNS, improving performance and providing additional security features.
3. **Email System**: 
   - [EmailJS](https://www.emailjs.com/) handles sending emails from the contact form.
   - [Mailgun](https://www.mailgun.com/) is used for sending outgoing emails from your custom domain.
   - [Cloudflare Email Routing](https://www.cloudflare.com/nl-nl/developer-platform/email-routing/) redirects incoming emails to your personal inbox.

For more details on the external services setup, see the [Hosting and Deployment](Hosting-and-Deployment) and [Email System](Email-System) pages.