# Work Item Types

Configure work item type behavior and automatic tagging when items are created through the decomposer.

## 🎨 Visual Interface Features

- **Management Cards** - Each work item type gets its own configuration card
- **Live Tag Counter** - See tag count for each work item type at a glance
- **Smart Tag Picker** - Prevents duplicate tags and shows only available options

<p align="center">
  <img src="https://raw.githubusercontent.com/teociaps/azdo-workitem-decomposer/main/assets/docs/project-settings_wit-management.png" alt="Project Settings" width="80%" style="border-radius: 12px;" />
</p>

## 🏷️ Automatic Tagging

Configure how tags are automatically applied to work items during creation.

### Tag Management Options

- **Custom Tag Assignment** - Add specific tags for different work item types
- **Project Integration** - Choose from existing project tags

### Tag Inheritance Options

Choose how tags flow down through work item hierarchies:

#### No Inheritance

Work items only get manually assigned tags.

#### From Parent

Inherit tags from the immediate parent work item.

#### From All Ancestors

Inherit tags from all parent work items up the hierarchy.

> [!TIP]
> Configure inheritance settings first, then add specific tags for each work item type.

## 👤 Assignment Settings

Configure automatic assignment behavior for newly created work items during decomposition.

### Assignment Behaviors

Choose how work items should be assigned when created:

#### No Assignment (Default)

Work items are left unassigned after creation.

#### Assign to Decomposing Item Assignee

New work items inherit the assignee from the original work item being decomposed.

#### Assign to Current User (Creator)

New work items are assigned to the person using the decomposer extension.

### Per Work Item Type Configuration

Each work item type can have its own assignment behavior, allowing you to configure different assignment strategies based on the type of work item being created.

> [!NOTE]
> Assignment settings work independently for each work item type, allowing flexible assignment strategies across your hierarchy.

> [!IMPORTANT]
> The highest work item type in your process hierarchy (e.g., Epic in Agile, Feature in Scrum) will not show assignment options since these items cannot be created from within the extension - they can only be decomposed into child items.

## 📚 Related Settings

- [Permission Management](Project-Settings-Permissions) - Control who can modify settings
- [Hierarchy Viewer](Project-Settings-Hierarchy-Viewer) - View work item relationships
- [Comment Configuration](Project-Settings-Comments) - Automatic comments

---

[← Back to Project Settings](Project-Settings)
