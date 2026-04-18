# Getting Started with Work Item Decomposer

Welcome! This guide will help you install and start using the Work Item Decomposer extension in your Azure DevOps organization.

## 📦 Installation

### Step 1: Install from Marketplace

1. Visit the [Azure DevOps Marketplace](https://marketplace.visualstudio.com/items?itemName=teociaps.work-item-decomposer)
2. Click **"Get it free"**
3. Select your Azure DevOps organization
4. Click **"Install"**

### Step 2: Grant Permissions

The extension requires the following permissions to function properly:

- **Read work items** - To access existing work item data
- **Write work items** - To create new work items in hierarchies
- **Read project and team** - To understand your project structure

> [!NOTE]
> Organization administrators can install extensions for the entire organization, or individual users can install them for specific projects (if permitted).

## 🎯 First Steps

### 1. Locate the Extension

After installation, you can find **Work Item Decomposer** in several places within Azure DevOps:

**Context Menus** (Right-click anywhere you see work items):

- **Boards** - Right-click any work item card
- **Backlogs** - Right-click any backlog item
- **Sprints** - Right-click any sprint item
- **Queries** - Right-click any work item in query results

**Work Item Details**:

- Open any work item
- Click the **"..."** (more actions) button in the toolbar
- Select **"Decompose work item"**

### 2. View and Configure Project Settings (Optional)

You can customize the extension's behavior and view the work item hierarchy it uses:

1. Go to **Project Settings** → **Extensions** → **Work Item Decomposer**
2. Configure general settings for the extension
3. For work item type settings, you can configure globally or per area path
4. View the current work item type hierarchy configured for the project

> [!TIP]
> While configuration is optional, setting up work item type settings can make hierarchy creation more efficient! You can configure different tags and assignments per area path for team-specific workflows (e.g., Platform, UI, DevOps teams).

### 3. Create Your First Hierarchy

Let's create a simple hierarchy:

1. **Select a work item** - Navigate to any work item in your project
2. **Open the decomposer** - Right-click and select "Decompose work item"
3. **Build your structure** (choose one method):

   **Option A: Manual Creation**
   - Click **"+"** (Add Child) to add items beneath the current level
   - Choose the work item type from the dropdown
   - Enter a title for the new item
   - Use **"+"** (Add Child) to add children to current level items

   **Option B: Text Hierarchy (BETA)**
   - Click the **"Create hierarchy from text"** button in the decomposer panel
   - Enter text using the format `Type: Title` with dashes for nesting
   - Review validation feedback and click **Create**
   - Visit Project Settings → WIT Hierarchy for examples and AI prompts

4. **Save your hierarchy** - Click **"Save"** when ready

> [!TIP]
> The Text Hierarchy feature lets you create complex structures faster by pasting AI-generated breakdowns. See [Text Hierarchy](Features-Text-Hierarchy) for details.

## 🎨 Interface Overview

### Main Panel

- **Tree View**: Visual representation of your hierarchy
- **Work Item Types**: Dropdown menus for selecting item types
- **Action Buttons**: Add, remove, promote, and demote items
- **Title Fields**: Editable names for each work item
- **Text Hierarchy**: Import AI-generated or manually typed hierarchies (BETA)

<br />
<p align="center">
  <img src="https://raw.githubusercontent.com/teociaps/azdo-workitem-decomposer/main/assets/decomposer-main-panel.png" alt="Project Settings" width="65%" style="border-radius: 12px;" />
</p>

### Keyboard Shortcuts

The extension supports full keyboard navigation. Press **`Alt + H`** while in the decomposer to see all available shortcuts.

## 📖 Next Steps

Now that you're set up, explore these topics:

- **[Features](Features)** - Learn about all available features
- **[Text Hierarchy](Features-Text-Hierarchy)** - Create hierarchies from structured text
- **[Project Settings](Project-Settings)** - Advanced configuration options

---

_Need help? Check our [FAQ](FAQ), [Troubleshooting](Troubleshooting) or [create an issue](https://github.com/teociaps/azdo-workitem-decomposer/issues) on GitHub._
