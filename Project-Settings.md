# Project Settings

Configure Work Item Decomposer extension settings, manage automatic tagging behavior, and view your project's work item type hierarchy.

## ⚙️ Accessing Settings

1. **Navigate to Project Settings** in Azure DevOps
2. **Find "Work Item Decomposer"** under Extensions
3. **Access the extension's configuration area**

<p align="center">
  <img src="https://raw.githubusercontent.com/teociaps/azdo-workitem-decomposer/main/assets/project-settings.png" alt="Project Settings" width="65%" style="border-radius: 12px;" />
</p>

The extension provides a dedicated settings area with three main sections:

## ⚙️ Settings Menu

> [!NOTE]
> **Autosave Enabled**: All extension settings are automatically saved as you make changes. No manual save action is required.

> [!IMPORTANT]
> **Permission-Based Configuration**: Only users with **Project Administrator** permissions or users granted edit access by administrators can modify extension settings.
>
> **Why Permission-Based?** The extension's permission system ensures that only authorized users can modify project-wide settings, maintaining security and preventing unauthorized changes that could affect the entire team's workflow.

### Permission Requirements

The extension automatically detects your permission level and adjusts the interface accordingly:

#### For Project Administrators

- **✅ View all settings** - See current configuration
- **✅ Modify settings** - Change extension configuration and preferences (automatically saved)
- **✅ Configure tag inheritance** - Set up automatic tag propagation through work item hierarchies and assign specific tags to different work item types
- **✅ Manage user permissions** - Grant settings edit access to specific non-admin users

#### For Non-Admin Users with Granted Permissions

- **✅ View settings** - See current project configuration
- **✅ Modify most settings** - Change extension configuration and preferences (automatically saved)
- **✅ Configure tag inheritance** - Set up automatic tag propagation
- **❌ Cannot manage user permissions** - User permissions section is admin-only

#### For Regular Users

- **✅ View settings** - See current project configuration (read-only)
- **❌ Cannot modify** - Settings controls are disabled

### User Permissions Management

Project administrators can grant specific non-admin users the ability to edit extension settings without making them project administrators.

#### Admin-Only Access

- **User Selection** - Use Azure DevOps Identity Picker to search and select users
- **Permission Granting** - Selected users gain edit access to all settings (except user permissions management)
- **Automatic Filtering** - System excludes project administrators and non-team members

#### How It Works

When administrators grant permissions to users:

- **Granted Users** - Can modify most extension settings but cannot manage user permissions
- **Regular Users** - Continue to see read-only settings
- **Admins** - Retain full control over all settings and user permissions

> [!NOTE]
> User permissions management is exclusively available to project administrators to maintain security and prevent unauthorized access escalation.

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

### Work Item Types Management Settings

Configure automatic tagging behavior for different types of work items when they are created through the decomposer.

#### Automatic Tag Management

Control how tags are automatically applied to work items during creation:

- **Smart Tagging** - Work items automatically receive tags based on their type and position in the hierarchy (see inheritance options below)
- **Custom Tag Assignment** - Add specific tags that will always be applied to certain work item types
- **Project Tag Integration** - Choose from existing project tags

#### Tag Inheritance Options

Choose how tags flow down through work item hierarchies:

- **No Inheritance** - Work items only get manually assigned tags
- **From Parent** - Inherit tags from the immediate parent work item
- **From All Ancestors** - Inherit tags from all parent work items up the hierarchy

#### Visual Work Item Types Management

The new card-based interface provides:

- **Management Cards** - Each work item type (User Stories, Features, Bugs, etc.) gets its own management card
- **Live Tag Counter** - See how many tags are configured for each work item type at a glance
- **Smart Tag Picker** - The tag selector automatically hides tags you've already selected for a work item type
- **Contextual Help** - Hover over any setting to see helpful explanations

#### User Experience Features

- **Autosave** - All changes are automatically saved as you make them
- **Real-Time Feedback** - Visual indicators show when settings are being saved, successfully saved, or if there's an error
- **Quick Access to Hierarchy View** - One-click button to view your work item hierarchies

> [!NOTE]
> **Automatic Operation**: Once configured, the system handles all tag assignment automatically during work item creation - no manual tagging needed.

> [!TIP]
> **Setup Recommendation**: Configure inheritance settings first, then add specific tags for each work item type. This ensures consistent tagging across your project's work item hierarchies.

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

As a Project Administrator, you have full access to modify all extension settings, manage user permissions, configure comment behavior, and set up automatic tagging for your project. All changes are automatically saved as you make them.

#### Non-Administrator Experience

Non-administrators can view current settings but cannot make changes unless they have been granted edit permissions by a project administrator. The interface shows a read-only mode with disabled controls and helpful explanations.

#### Users with Granted Permissions

Users who have been granted edit access by administrators can modify most extension settings but cannot manage user permissions themselves.

### Getting Administrator Access

If you need to modify extension settings but don't have admin permissions:

1. **Contact Project Administrator** - Ask them to make the necessary changes
2. **Request Permission Elevation** - If appropriate for your role, request admin access
3. **Document Requirements** - Clearly explain what settings changes are needed
4. **Provide Examples** - Share specific comment templates, tag configurations, or inheritance requirements

### Comment Configuration Best Practices

- **Team Consistency** - Decide on a standard comment format for your team
- **Meaningful Messages** - Use comments that provide context about the work item creation
- **Date/Time Info** - Consider including timestamps in custom comments
- **Process Integration** - Align comments with your team's workflow documentation
- **Admin Coordination** - Work with project administrators to establish team standards

### Work Item Type Management Best Practices

- **Inheritance Strategy** - Choose an inheritance model that matches your team's workflow:
  - Use "From Parent" for simple hierarchies where context flows one level down
  - Use "From All Ancestors" for complex projects where full context is needed at every level
  - Use "No Inheritance" when work items should only have explicitly assigned tags
- **Tag Organization** - Establish consistent tag naming conventions across your project
- **Type-Specific Tags** - Configure tags that clearly identify work item purposes (e.g., "frontend", "backend", "critical")
- **Review and Adjust** - Regularly review tag assignments and inheritance settings as your project evolves
- **Team Training** - Ensure team members understand how automatic tagging works in your configuration

### Hierarchy Viewer Benefits

- **Visual Understanding** - See your project's work item structure at a glance
- **Process Validation** - Verify your process template is configured correctly
- **Planning Reference** - Use as a guide when creating work item hierarchies
- **Team Training** - Help new team members understand your work item relationships

## 📖 Next Steps

Learn about all available [Features](Features) or return to [Getting Started](Getting-Started) for usage instructions.
