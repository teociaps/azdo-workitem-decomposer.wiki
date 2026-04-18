# Project Settings

Configure Work Item Decomposer extension settings, manage automatic tagging behavior, and view your project's work item type hierarchy.

## ⚙️ Accessing Settings

1. **Navigate to Project Settings** in Azure DevOps
2. **Find "Work Item Decomposer"**
3. **Access the extension's configuration area**

<p align="center">
  <img src="https://raw.githubusercontent.com/teociaps/azdo-workitem-decomposer/main/assets/project-settings.png" alt="Project Settings" width="65%" style="border-radius: 12px;" />
</p>

The extension provides a comprehensive settings area with multiple configuration sections.

> [!TIP]
> **Quick Navigation**: Use the links below to jump directly to specific settings areas, or browse the sidebar for easy navigation between all project settings pages.

## 🔧 Settings Overview

> [!NOTE]
> **Autosave Enabled**: All extension settings are automatically saved as you make changes. No manual save action is required.

The extension settings are organized into specialized areas for better manageability:

```
Project Settings
├── 🔐 Permission Management - Who can modify settings
├── 💬 Comment Configuration - Automatic comments on work items
├── ⚡️ Batch Creation - Parallel and fast creation
├── ⚠️ Delete Confirmation - Safety measures for deletions
├── 🏷️ Work Item Types - Tagging, and assignments
└── 📊 WIT Hierarchy - View work item relationships & Text Hierarchy
```

### 🔐 [Permission Management](Project-Settings-Permissions)

Control who can modify extension settings and grant access to non-administrator users.

**Key Features:**

- Project administrator controls
- User permission granting
- Permission-based interface adaptation
- Security and access management

### 💬 [Comment Configuration](Project-Settings-Comments)

Configure automatic comment creation on newly created work items.

**Key Features:**

- Enable/disable automatic comments
- Custom comment templates

### ⚡️ [Batch Creation](Project-Settings-Batch-Creation)

Splits large create operations into parallel batches and auto-adjusts batch size and concurrency.

**Key Features:**

- Parallelized creation to increase throughput
- Adaptive batch size and concurrency based on workload
- Safe default enabled for common scenarios

### ⚠️ [Delete Confirmation](Project-Settings-Delete-Confirmation)

Set up safety measures to prevent accidental work item deletions.

**Key Features:**

- Confirmation prompts configuration
- Visual safety indicators
- Flexible confirmation rules

### 🏷️ [Work Item Types](Project-Settings-Work-Item-Types)

Manage work item type configurations, automatic tagging, and assignment behavior. Configure settings globally or customize per area path for team-specific workflows.

**Key Features:**

- Area path-based configuration
- Automatic tag assignment with inheritance options
- Assignment settings per work item type and area path
- Visual management interface with area path selector

### 📊 [WIT Hierarchy](Project-Settings-WIT-Hierarchy)

View and understand your project's work item type relationships, and access the Text Hierarchy feature for text-based hierarchy creation.

**Key Features:**

- Process template visualization
- Allowed relationships display
- Custom work item types support

## 📖 Next Steps

Learn about all available [Features](Features) or return to [Getting Started](Getting-Started) for usage instructions.
