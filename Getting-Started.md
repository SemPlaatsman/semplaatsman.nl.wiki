# Getting Started

## Prerequisites

Before you begin, ensure you have:

- The latest version of [Node.js](https://nodejs.org/en) and npm
- [Git](https://git-scm.com/downloads) installed on your machine
- (Optional) Read our [Contributing Guidelines](https://github.com/SemPlaatsman/semplaatsman.nl/blob/main/CONTRIBUTING.md) if you're looking to contribute

## Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/SemPlaatsman/semplaatsman.nl.git
   cd semplaatsman.nl
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Set up environment variables:
   - Copy `.env.example` to `.env`
   - Update the values in `.env` as needed

4. Start the development server:
   ```bash
   npm run dev
   ```

5. Open your browser and visit `http://localhost:5173` to see the website running locally

For more detailed setup instructions, including configuration and customization, see the [Configuration and Customization](Configuration-and-Customization) page.

## Additional Scripts

- `npm run build`: Build the application for production
- `npm run lint`: Run ESLint to check for code quality issues
- `npm run lint:fix`: Automatically fix ESLint issues where possible