# Project Settings

Configure Work Item Decomposer extension settings and view your project's work item type hierarchy.

## ⚙️ Accessing Settings

1. **Navigate to Project Settings** in Azure DevOps
2. **Find "Work Item Decomposer"** under Extensions
3. **Access the extension's configuration area**

<p align="center">
  <img src="https://raw.githubusercontent.com/teociaps/azdo-workitem-decomposer/main/assets/project-settings.png" alt="Project Settings" width="65%" style="border-radius: 12px;" />
</p>

The extension provides a dedicated settings area with two main sections:

## ⚙️ Settings Menu

> [!IMPORTANT]
> **Admin-Only Configuration**: Only users with **Project Administrator** permissions can modify extension settings.
>
> **Why Admin-Only?** The extension's permission system ensures that only authorized users can modify project-wide settings, maintaining security and preventing unauthorized changes that could affect the entire team's workflow.

### Permission Requirements

The extension automatically detects your permission level and adjusts the interface accordingly:

#### For Project Administrators

- **✅ View all settings** - See current configuration
- **✅ Modify settings** - Change extension configuration and preferences
- **✅ Save changes** - Apply settings to the project

#### For Regular Users

- **✅ View settings** - See current project configuration (read-only)
- **❌ Cannot modify** - Settings controls are disabled
- **❌ Cannot save** - Save button is disabled with helpful tooltip

### Comment Creation Settings

Control how the extension handles comments on newly created work items:

#### Enable/Disable Comments

- **Enable Comments** - Add automatic comments to created work items
- **Disable Comments** - Skip comment creation entirely

#### Custom Comment Configuration

When comments are enabled, you can:

- **Use Default Comment** - Standard message indicating the work item was created by the extension
- **Custom Comment** - Write your own comment template

**Example Custom Comments:**

```
Created via Work Item Decomposer extension
```

```
Auto-generated from parent work item decomposition
```

```
Part of large item breakdown - created on {date}
```

> [!NOTE]
> When comments are disabled, the extension will not add any comments below the created work items.

> [!TIP]
> **Performance Consideration**: Disable comments when creating many work items at once. Comment creation can slow down the process, especially during large decompositions with dozens of items.

### Delete Confirmation Settings

Configure safety measures when removing work items from hierarchies to prevent accidental deletions:

#### Enable/Disable Delete Confirmation

- **Enable Delete Confirmation** - Show confirmation prompts when deleting work items
- **Disable Delete Confirmation** - Allow immediate deletion without confirmation (not recommended)

#### Confirmation Options

When delete confirmation is enabled, you can configure:

- **Confirmation Only for Items with Children** - Skip confirmation for leaf items without children
- **Visual Cues** - Enhanced visual feedback during confirmation mode with red highlighting

#### Safety Features

The delete confirmation system provides:

- **Visual Highlighting** - Red background covers items being deleted and all their children
- **Keyboard Support** - Platform-aware shortcuts
- **Interaction Blocking** - All other UI elements disabled during confirmation mode
- **Clear Actions** - Confirm with checkmark button or cancel with X button

> [!IMPORTANT]
> **Recommended Setting**: Keep delete confirmation enabled, especially in team environments, to prevent accidental removal of work item hierarchies.

> [!TIP]
> **Best Practice**: Enable "Confirmation Only for Items with Children" to balance safety with efficiency - you'll get confirmations for critical deletions but can quickly remove leaf items.

## 📊 Hierarchy Viewer

### Project Work Item Type Configuration

The Hierarchy Viewer displays your project's work item type relationships as an interactive tree structure.

#### Tree View Example

```
Large Item
├── Medium Item
│   ├── Small Item
│   │   └── Task
│   └── Bug
│       └── Task
└── Medium Item
    └── Small Item
        └── Task
```

#### What You Can See

- **Work Item Type Hierarchy** - Parent-child relationships between work item types
- **Process Template Structure** - How your Agile/Scrum/CMMI process is configured
- **Allowed Relationships** - Which work item types can be children of others
- **Custom Process Types** - Any custom work item types your organization has defined

## 🔧 Using the Settings

### Permission Management

#### Project Administrator Experience

As a Project Administrator, you have full access to modify all extension settings, save changes, and configure comment behavior for your project.

#### Non-Administrator Experience

Non-administrators can view current settings but cannot make changes. The interface shows a read-only mode with disabled controls and helpful explanations.

### Getting Administrator Access

If you need to modify extension settings but don't have admin permissions:

1. **Contact Project Administrator** - Ask them to make the necessary changes
2. **Request Permission Elevation** - If appropriate for your role, request admin access
3. **Document Requirements** - Clearly explain what settings changes are needed
4. **Provide Examples** - Share specific comment templates or configuration needs

### Comment Configuration Best Practices

- **Team Consistency** - Decide on a standard comment format for your team
- **Meaningful Messages** - Use comments that provide context about the work item creation
- **Date/Time Info** - Consider including timestamps in custom comments
- **Process Integration** - Align comments with your team's workflow documentation
- **Admin Coordination** - Work with project administrators to establish team standards

### Hierarchy Viewer Benefits

- **Visual Understanding** - See your project's work item structure at a glance
- **Process Validation** - Verify your process template is configured correctly
- **Planning Reference** - Use as a guide when creating work item hierarchies
- **Team Training** - Help new team members understand your work item relationships

## 📖 Next Steps

Learn about all available [Features](Features) or return to [Getting Started](Getting-Started) for usage instructions.
