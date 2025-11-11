# Work Item Types

Configure work item type behavior and automatic tagging when items are created through the decomposer. Settings can be configured globally or customized per area path for maximum flexibility.

## 🎨 Visual Interface Features

- **Management Cards** - Each work item type gets its own configuration card
- **Live Tag Counter** - See tag count for each work item type at a glance
- **Smart Tag Picker** - Prevents duplicate tags and shows only available options
- **Area Path Indicator** - Clearly shows which area path configuration you're viewing

<p align="center">
  <img src="https://raw.githubusercontent.com/teociaps/azdo-workitem-decomposer/main/assets/docs/project-settings_wit-management.png" alt="Project Settings" width="80%" style="border-radius: 12px;" />
</p>

## 🗂️ Area Path-Based Configuration

Configure different settings for different area paths to match your team's specific workflows.

### Configuration Scope

- **Global Settings (Default)** - Apply to all area paths without specific configuration
- **Area Path-Specific Settings** - Override global settings for specific areas

### Area Path Selector

Use the intuitive area path selector to:

- **Navigate Hierarchy** - Browse through area paths in a tree view
- **Quick Search** - Find area paths quickly with indexed search
- **Visual Indicators** - See which area paths have custom configurations
- **Easy Switching** - Switch between configurations with a single click

### Settings Inheritance

Settings follow a simple hierarchical inheritance pattern:

1. Check for configuration at the current area path
2. If not found, fall back to global defaults

### Managing Configurations

- **Add Configuration** - Select an area path and customize its settings
- **Edit Configuration** - Switch to any configured area path to modify its settings
- **Reset Configuration** - Clear area-specific settings with confirmation dialog
- **Auto-Save** - Changes are automatically saved as you work

> [!TIP]
> Start with global defaults, then add area-specific configurations only where needed to keep management simple.

## 🏷️ Automatic Tagging

Configure how tags are automatically applied to work items during creation. Each area path can have its own tagging strategy.

### Tag Management Options

- **Custom Tag Assignment** - Add specific tags for different work item types
- **Project Integration** - Choose from existing project tags
- **Area-Specific Tags** - Define different tags for different area paths

### Tag Inheritance Options

Choose how tags automatically flow down through your work item hierarchy. Pick the option that best matches your team's tagging strategy:

| Option | Behavior | Use When |
|--------|----------|----------|
| **No Inheritance** | Child work items only receive the tags you explicitly assigned to them | You want each work item type to have its own specific tags |
| **From Parent** | Child items automatically inherit tags from their immediate parent item | You want a parent's tags to apply to all its direct children |
| **From All Ancestors** | Child items automatically inherit tags from all parents up the hierarchy | You want to track lineage through the entire hierarchy chain |

> [!NOTE]
> You can always specify additional tags manually during decomposition - these settings only define automatic behavior.

> [!TIP]
> Configure inheritance settings first, then add specific tags for each work item type. Use area path-specific settings to organize tags by team or feature area.

## 👤 Assignment Settings

Configure automatic assignment behavior for newly created work items during decomposition. Different teams can have different assignment strategies based on their area path.

### Assignment Behaviors

Choose who should be automatically assigned when new work items are created. Each work item type can have a different assignment strategy:

| Option | Behavior | Use When |
|--------|----------|----------|
| **No Assignment** | Work items are created without an assignee | You want team leads to manually assign work items |
| **Assign to Decomposing Item Assignee** | New items inherit the assignee from the parent work item being decomposed | The same person working on the parent should handle the child items |
| **Assign to Current User (Creator)** | New items are assigned to whoever is creating the decomposition | The person doing the decomposition should own the created items |

### Per Work Item Type Configuration

Each work item type can have its own assignment behavior, allowing you to configure different assignment strategies based on the type of work item being created and the area path.

> [!NOTE]
> Assignment settings work independently for each work item type and area path, allowing flexible assignment strategies across your hierarchy and teams.

> [!IMPORTANT]
> The highest work item type in your process hierarchy (e.g., Epic in Agile, Feature in Scrum) will not show assignment options since these items cannot be created from within the extension - they can only be decomposed into child items.

## 🔄 Data Migration

The extension automatically handles migration from older settings formats:

- **Backward Compatibility** - Old settings continue to work
- **Auto-Migration** - Settings are automatically converted to area-based format
- **Lossless Conversion** - All existing settings are preserved during migration

> [!NOTE]
> When you first use the new area path feature, your existing global settings are preserved and continue to work as before. No manual migration is required.

> [!NOTE]
> The work item types configuration interface supports full keyboard navigation for complete accessibility across all controls and area path selections.

## 📚 Related Settings

- [Permission Management](Project-Settings-Permissions) - Control who can modify settings
- [Hierarchy Viewer](Project-Settings-Hierarchy-Viewer) - View work item relationships
- [Comment Configuration](Project-Settings-Comments) - Automatic comments

---

[← Back to Project Settings](Project-Settings)
