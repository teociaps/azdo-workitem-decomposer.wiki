# 🪄 One-Click Decomposition

Transform any work item into a structured hierarchy with a single click—create complex, multi-level structures in seconds instead of manually linking items one by one.

## Overview

Right-click any work item in Azure DevOps and instantly break it down into a complete hierarchy. The "Decompose work item" option opens a powerful interface to design and create comprehensive work item structures with automatic linking.

## Key Benefits

- **Save Time** - Create complex hierarchies in seconds instead of minutes
- **Reduce Errors** - Eliminate manual linking mistakes with automated relationships
- **Stay Consistent** - Build standardized hierarchy patterns across your organization
- **Unlimited Depth** - Create hierarchies as deep as your process allows
- **Mixed Types** - Combine different work item types in the same structure
- **Batch Creation** - Generate multiple related items simultaneously

## Where You Can Use It

Access decomposition from anywhere in Azure DevOps:

- **Boards** - Right-click any card on Kanban boards
- **Backlogs** - Right-click items in product or sprint backlogs
- **Sprints** - Right-click items during sprint planning
- **Queries** - Right-click any item in query results
- **Work Item Forms** - Use the "..." menu in the toolbar

## How It Works

### 1. Right-Click to Start

Select "Decompose work item" from the context menu to open the decomposer panel.

### 2. Design Your Structure

The interface provides:

- **Parent Item** displayed at the top
- **Interactive Tree Builder** for designing your hierarchy
- **Type Selectors** for choosing work item types at each level
- **Real-time Preview** of the structure you're building
- **Promote/Demote Controls** - Move items up or down hierarchy levels easily
- **Delete Confirmation** - Safe item removal with visual feedback and keyboard shortcuts (if enabled in settings)

### 3. Flexible Hierarchy Adjustments

While designing your hierarchy, you can easily reorganize the structure:

#### Promote Work Items ⬆️

Move items up one level in the hierarchy:

- **Small → Medium** - Elevate detailed items to work item level
- **Medium → Large** - Promote work items to top-level items
- **Any Level** - Move items closer to the root of your hierarchy

#### Demote Work Items ⬇️

Move items down one level in the hierarchy:

- **Large → Medium** - Break down large items into manageable components
- **Medium → Small** - Convert work items into detailed implementation items
- **Any Level** - Create deeper, more granular structures

> [!TIP]
> Use promotion and demotion to quickly reorganize your hierarchy structure as you design it, without having to delete and recreate items. This lets you experiment with different structures until you find the perfect organization.

### 4. Safe Hierarchy Editing

The extension includes comprehensive safety features for editing hierarchies:

#### Delete Confirmation System

- **Visual Feedback** - Red highlighting shows items being deleted and their children
- **Keyboard Shortcuts** - Shortcuts for confirmation or cancellation
- **Interaction Blocking** - All other UI disabled during confirmation to prevent mistakes
- **Configurable Safety** - Adjust settings for confirmation requirements in Project Settings

#### Smart Deletion Protection

- **Child Protection** - Option to require confirmation only for items with children
- **Visual Cues** - Enhanced highlighting makes deletion impact clear
- **Cancel Anytime** - Escape key or cancel button exits confirmation mode

> [!IMPORTANT]
> Delete confirmation settings can be configured in [Delete Confirmation Settings](Project-Settings-Delete-Confirmation) to match your team's safety preferences.

### 5. Smart Defaults

The extension suggests appropriate child types based on your process:

- **Large Work Items** → suggests medium-sized work items
- **Medium Work Items** → suggests smaller work items or detailed items
- **Small Work Items** → suggests implementation tasks
- **Custom Types** → follows your process template rules

> [!NOTE]
> Bugs behavior is applied based on the selected Team when opening the decomposer from Boards, Backlogs or Sprints (AsRequirements / AsTasks / Off). Because Query results lack a team context, the decomposer invoked from Queries will use the project-level Bugs configuration.

### 6. Save and Create

Click "Save" and watch as:

- All work items are created in the correct order
- Parent-child relationships are established automatically
- Fields like area and iteration paths are inherited from parent items automatically

## Example Hierarchies

### Large Work Item Breakdown

```
Parent Item: Customer Portal
├── Work Item: User Authentication
│   ├── Child Item: Login with Email
│   ├── Child Item: Social Media Login
│   └── Child Item: Password Reset
├── Work Item: Dashboard
│   ├── Child Item: View Profile
│   └── Child Item: Update Settings
└── Work Item: Notifications
    └── Child Item: Email Alerts
```

### Mid-Level Work Item Breakdown

```
Parent Item: Shopping Cart
├── Work Item: Add Items to Cart
│   ├── Sub-item: Design Cart UI
│   └── Sub-item: Implement Add Logic
├── Work Item: Remove Items from Cart
│   └── Sub-item: Implement Remove Logic
└── Work Item: Checkout Process
    ├── Sub-item: Payment Integration
    └── Sub-item: Order Confirmation
```

## Performance & Reliability

### Fast Creation

- **Batch Operations** - Generate the entire hierarchy in a single operation
- **Proper Ordering** - Creates items in the correct dependency order
- **Automatic Linking** - Establishes parent-child relationships automatically

### Error Prevention

- **Error Handling** - Graceful handling of any creation failures

## Benefits Over Manual Creation

| Manual Process                           | With Work Item Decomposition    |
| ---------------------------------------- | ------------------------------- |
| Create each item individually            | Create entire structure at once |
| Manually link parent-child relationships | Automatic relationship linking  |
| Risk of missing links                    | Guaranteed consistent structure |
| Time-consuming for large hierarchies     | Scales to any size hierarchy    |
| Prone to naming inconsistencies          | Consistent naming patterns      |

## Example Workflow

1. **Select Parent**: Right-click "Parent Item: Mobile App"
2. **Add Children**:
   - Work Item: User Interface
   - Work Item: Backend Services
   - Work Item: Testing & QA
3. **Add Grandchildren**: Under User Interface add:
   - Child Item: Login Screen
   - Child Item: Dashboard
   - Child Item: Settings
4. **Add Tasks**: Under critical items add implementation tasks
5. **Create**: Click Save to generate the entire hierarchy (15+ items in seconds)

---

[← Back to Features](Features) | [Next: Universal Compatibility →](Features-Universal-Compatibility)
