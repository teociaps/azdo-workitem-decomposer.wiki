# Documentation Guidelines

Keep documentation clear, concise, and helpful.

## 📝 Documentation Types

### User Documentation

Help users understand and use the extension.

- **Getting Started** - Installation and basic usage
- **Feature Guides** - How to use specific features
- **Troubleshooting** - Solutions to common problems

### Developer Documentation

Help contributors understand the codebase.

- **Setup Guides** - Environment configuration
- **Code Guidelines** - Standards and best practices
- **Architecture** - How the extension works

## ✍️ Writing Guidelines

### Keep It Simple

- Use plain English
- Avoid unnecessary jargon
- Be direct and concise
- Use active voice: "Click the button" not "The button should be clicked"

### Structure Content Well

```markdown
## How to Create a Work Item Hierarchy

1. **Right-click on any work item** in Azure DevOps
2. **Select "Decompose Work Item"** from the context menu
3. **Choose your hierarchy structure** in the panel
4. **Click "Create Hierarchy"** to generate the work items
```

### Use Examples

Show, don't just tell:

```markdown
## Example Hierarchy

Parent Item: "Improve User Experience"
├── Feature: "Redesign Dashboard"
│ ├── Story: "Update navigation menu"
│ └── Story: "Add quick actions"
└── Feature: "Mobile Optimization"
└── Story: "Responsive layout"
```

## 📚 Content Standards

### Screenshots

- Use clear, high-resolution images
- Highlight relevant areas with arrows or boxes
- Keep screenshots up-to-date with current UI

### Code Examples

- Include complete, working examples
- Add comments for complex logic
- Use consistent formatting

### Links

- Link to related topics
- Keep internal links up-to-date
- Verify external links work

## 📋 What to Update

When making changes, consider updating:

- **README.md** - For major feature changes
- **marketplace/details.md** - For user-facing features
- **Inline comments** - For complex code sections
- **Wiki pages** - For detailed explanations

## 🔧 Maintaining Documentation

### When to Update

- **New features** - Add documentation before releasing
- **UI changes** - Update screenshots and instructions
- **Bug fixes** - Update troubleshooting guides
- **User feedback** - Address common questions

### Review Process

1. Write documentation alongside code changes
2. Test instructions by following them exactly
3. Have someone else review for clarity
4. Update related pages and links

### Common Issues

- **Outdated screenshots** - Review regularly and update
- **Broken links** - Check internal and external links
- **Missing steps** - Test instructions with fresh eyes
- **Too much detail** - Keep it focused on what users need

---

**Key principle:** Good documentation helps users succeed quickly and reduces support requests.
