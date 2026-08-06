# WIT Hierarchy

View your project's work item type relationships through a tree structure, and access the Text Hierarchy feature for text-based hierarchy creation.

## 📊 Hierarchy Diagram

The WIT Hierarchy page displays work item relationships as a visual tree:

<p align="center">
  <img src="https://raw.githubusercontent.com/teociaps/azdo-workitem-decomposer/main/assets/docs/project-settings_wit-hierarchy-viewer.png" alt="Text Hierarchy Viewer" width="30%" style="border-radius: 12px;" />
</p>

## 🔍 Information Displayed

- **Work Item Type Hierarchy** - Parent-child relationships
- **Allowed Relationships** - Valid work item type connections
- **Custom Process Types** - Organization-specific work item types
- **Disabled Work Item Types** - Shown greyed out with a "Disabled" badge for reference; excluded from pickers (add child, promote/demote) and Text Hierarchy creation

> [!NOTE]
> The WIT Hierarchy reflects the work item relationships for the current project and shows the project-level Bugs configuration (Project Settings does not include a team selection).

## 📝 Text Hierarchy (BETA)

The WIT Hierarchy page includes a dedicated **Text Hierarchy** section with three tabs to help you master text-based hierarchy creation.

<p align="center">
  <img src="https://raw.githubusercontent.com/teociaps/azdo-workitem-decomposer/main/assets/docs/project-settings_wit-hierarchy-text-hierarchy.png" alt="Text Hierarchy" width="30%" style="border-radius: 12px;" />
</p>

### How it Works Tab

- **Quick Steps** - 3-step guide to using the feature
- **Text Format Reference** - Shows the `Type: Title` pattern with dash nesting
- **Usable Types** - Lists all work item types available in your project for text input

### Examples Tab

- **Type-Specific Examples** - Expand any work item type to see exact text to paste
- **Ready to Copy** - Each example is formatted and ready to use
- **Context-Aware** - Examples reflect your project's actual hierarchy rules

### Use with AI Tab

- **Prompt Templates** - Ready-to-use prompts for ChatGPT, Copilot, Claude, etc.
- **Screenshot Tip** - Attach your hierarchy diagram for better AI results
- **Best Practices** - Tips for getting the most useful AI output

### How to Use

1. **Review your hierarchy** - See the type relationships at the top of the page
2. **Choose your approach** - Manual text entry or AI-generated
3. **Copy a template** - Use prompts from "Use with AI" tab if using AI
4. **Check examples** - See exact format for your target work item type
5. **Open decomposer** - Right-click a work item → "Decompose work item"
6. **Click "Create Hierarchy from Text"** - Paste your text and create

> [!TIP]
> Take a screenshot of the hierarchy diagram and attach it when prompting AI assistants. This helps them understand your exact work item type structure.

## 🎯 Use Cases

### Planning & Design

- Plan work breakdown structure before creating items
- Validate intended hierarchy against process rules
- Choose appropriate work item types for different levels

### Team Training

- Help new members understand work item relationships
- Provide visual reference for team processes
- Ensure consistent work item type usage

### Troubleshooting

- Debug relationship issues
- Understand why certain connections don't work
- Identify process configuration problems

## 📋 Benefits

- **Visual Understanding** - See project structure at a glance
- **Process Validation** - Verify correct process template setup
- **Planning Reference** - Guide for creating work item hierarchies
- **Team Communication** - Shared visual reference for discussions

## 📚 Related Settings

- [Work Item Types](Project-Settings-Work-Item-Types) - Configure automatic tagging
- [Permission Management](Project-Settings-Permissions) - Control access to WIT Hierarchy
- [Comment Configuration](Project-Settings-Comments) - Automatic comments
- [Text Hierarchy](Features-Text-Hierarchy) - Full guide on text-based hierarchy creation

---

[← Back to Project Settings](Project-Settings)
