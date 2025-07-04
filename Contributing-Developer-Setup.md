# Developer Setup

Get your development environment ready to contribute.

## 🛠️ Prerequisites

- **Node.js 18+** - [Download here](https://nodejs.org/)
- **Visual Studio Code** - [Download here](https://code.visualstudio.com/) (recommended)
- **Git** - [Download here](https://git-scm.com/)
- **Azure DevOps Personal Access Token** - [How to create one](https://docs.microsoft.com/en-us/azure/devops/organizations/accounts/use-personal-access-tokens-to-authenticate)
- **TFX CLI** - Automatically installed as dev dependency

## 🚀 Quick Start

1. **Fork and clone the repository**

   ```bash
   git clone https://github.com/YOUR_USERNAME/azdo-workitem-decomposer.git
   cd azdo-workitem-decomposer
   ```

2. **Set up the remote upstream**

   ```bash
   git remote add upstream https://github.com/teociaps/azdo-workitem-decomposer.git
   ```

3. **Install dependencies**

   ```bash
   npm install
   ```

4. **Generate Local HTTPS Certificates**

   Install `mkcert`: Follow instructions at [mkcert installation](https://github.com/FiloSottile/mkcert#installation)

   ```bash
   # Install local CA (one-time setup)
   mkcert -install

   # Generate certificates in project root
   mkcert localhost
   ```

5. **Set up environment variables**

   Create a `.env` file in the root directory:

   ```
   AZURE_DEVOPS_EXT_PAT=your_personal_access_token
   ```

> [!IMPORTANT]
> Never commit your `.env` file to version control!

6. **Update extension publisher**

   Edit `vss-extension.json` and change the publisher to your own:

   ```json
   {
     "publisher": "your-publisher-name",
     // ...rest of the configuration
   }
   ```

> [!NOTE]
> This prevents conflicts with the original extension when testing locally. 
> 
> **Need a publisher account?** Create one at the [Visual Studio Marketplace](https://marketplace.visualstudio.com/manage) - it's free and only takes a few minutes to set up.

> [!IMPORTANT]
> Do NOT commit these changes to `vss-extension.json` when creating pull requests! This file should only be modified for local development and testing.

## 📁 Project Structure

```
src/                   # Main source code for the extension
├── components/         # React components
├── services/           # API integration and business logic
├── managers/           # State management and workflows
├── core/               # Models, utilities, and shared code
├── context/            # React context providers
└── common/             # Shared styles and utilities

scripts/               # Build and deployment scripts
├── package.ts          # Creates VSIX packages
└── publish.ts          # Publishes extensions to marketplace

marketplace/           # Extension marketplace assets
configs/               # Configuration files
├── dev.json            # Development environment settings
└── prod.json           # Production environment settings

vss-extension.json     # Extension manifest
```

## 🔧 Development Commands

```bash
# Build the extension
npm run build:dev

# Package dev extension
npm run package:dev

# Publish dev extension
npm run publish:dev

# Start webpack dev server
npm run start:dev

# Lint your code
npm run lint

# Format code
npm run format
```

## 🧪 Local Testing

1. **Package the dev extension:**

   ```bash
   npm run package:dev
   ```

2. **Publish to your organization:**

   ```bash
   npm run publish:dev
   ```

3. **Start the dev server:**

   ```bash
   npm run start:dev
   ```

4. **Test in Azure DevOps:**
   - Navigate to your Azure DevOps organization
   - Share and install the extension
   - Test your changes with different work item types

## 🚨 Common Issues

**Build fails?**

- Delete `node_modules` and run `npm install` again
- Check your Node.js version is 18+

**Extension won't load?**

- Check browser console for errors
- Verify the extension was installed correctly

**Need help?**

- Check existing [GitHub Issues](https://github.com/teociaps/azdo-workitem-decomposer/issues)
- [Create a new discussion](https://github.com/teociaps/azdo-workitem-decomposer/discussions) if you're stuck
