# ♾️ Universal Compatibility

Works seamlessly with every Azure DevOps configuration, process template, and custom setup.

## Overview

No matter how your Azure DevOps is configured, the Work Item Decomposer adapts intelligently to your environment. Whether you're using standard process templates, inherited processes, or completely custom configurations, the extension works flawlessly without requiring any additional setup or configuration.

## Process Template Support

### Standard Process Templates

Full compatibility with all Microsoft-provided process templates, including their complete hierarchies and relationships:

**Agile Process**

```
Epic → Feature → User Story → Task
```

**Scrum Process**

```
Epic → Feature → Product Backlog Item → Task
```

**CMMI Process**

```
Epic → Feature → Requirement → Task
```

**Basic Process**

```
Epic → Issue → Task
```

> [!NOTE]
> The extension automatically adapts to your process template's specific work item types and relationships, ensuring perfect compatibility regardless of which template you're using.

### Inherited Processes

Complete support for inherited and customized processes with advanced flexibility:

- **Custom Work Item Types** - Automatically recognizes and works with any custom types you've created, including custom fields and workflows
- **Extended Processes** - Seamlessly works with processes that extend standard templates with additional types or modified relationships
- **Custom States** - Respects custom workflow states and transitions you've defined
- **Industry-Specific Types** - Healthcare, Finance, Manufacturing, and other domain-specific work item types
- **Enterprise Methodologies** - SAFe, LeSS, and other scaled agile framework implementations
- **Hybrid Approaches** - Mixed methodologies and custom workflow combinations

## Work Item Type Compatibility

The extension provides comprehensive support for all work item types, automatically detecting and adapting to your organization's specific configuration.

### Standard Types

Supports all out-of-the-box work item types:

- Planning items, Development items, Issue tracking items

### Custom Types

Automatically detects and works with any custom work item types your organization has created:

- **Requirements Management** - Change Requests, Business Requirements, Functional Specifications
- **Feature Development** - Business Features, Technical Stories, Implementation Tasks
- **Architecture & Design** - Architecture Decisions, Design Documents, Technical Spikes
- **Project Management** - Milestones, Deliverables, Risk Items
- **Any Custom Type** - The extension adapts to any work item type you've defined, regardless of naming or purpose
- **Any Custom Type** - The extension adapts to any work item type you've defined, regardless of naming or purpose

### Bugs Behavior (Team-specific)

The extension respects Azure DevOps' configurable Bugs behavior. Bugs can be handled three ways at the team level:

- **BugsBehavior.AsRequirements**: Bugs appear at the same level as requirements (e.g. User Stories).
- **BugsBehavior.AsTasks**: Bugs appear at the same level as Tasks and act like tasks. They become children of requirement-level items.
- **BugsBehavior.Off**: Bugs are excluded from backlogs and boards and are not managed by hierarchy rules.

When opening the decomposer from Boards, Backlogs or Sprints the panel applies the selected Team's Bugs behavior, updating the hierarchy view accordingly.

> [!NOTE]
> Query results do not expose a team selection, so decomposer operations started from Queries use the project/general Bugs configuration.

> [!IMPORTANT]
> Custom work item types are automatically detected when you open the decomposer, ensuring immediate compatibility without manual configuration.

### Hierarchical Relationships & Field Support

**Parent-Child Relationships**
The extension respects and works with all parent-child hierarchical relationships defined in your process template, ensuring proper work item decomposition that follows your organization's established hierarchy.

**Standard Field Support**
Complete compatibility with all Azure DevOps standard fields, automatically adapting to your organization's field configurations and maintaining data integrity during decomposition.

**Link Type Support**
Full support for parent-child link types as defined in your process template, maintaining proper hierarchical structure during decomposition.

## Cloud & Server Deployment

### Azure DevOps Services (Cloud)

- **Complete Feature Set** - All decomposition features work seamlessly in the cloud environment
- **Automatic Updates** - Receives new features and improvements without manual intervention
- **Global Accessibility** - Available across all Azure regions worldwide

---

[← Back to Features](Features) | [Previous: One-Click Decomposition](Features-One-Click-Decomposition) | [Next: Keyboard Support →](Features-Keyboard-Support)
