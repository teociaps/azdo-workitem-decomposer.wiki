# Frequently Asked Questions (FAQ)

Quick answers to common questions about Work Item Decomposer. For more help, visit [GitHub Discussions](https://github.com/teociaps/azdo-workitem-decomposer/discussions) or check our [Troubleshooting](Troubleshooting) guide.

## 🚀 Getting Started

### Q: How do I install and access the extension?

**A:**

1. **Install**: Visit the [Azure DevOps Marketplace](https://marketplace.visualstudio.com/items?itemName=teociaps.work-item-decomposer) → "Get it free" → select your organization
2. **Access**: Right-click any work item in Boards, Backlogs, Sprints, or Query results → "Decompose work item"
3. **Permissions**: You need "Contributor" access and work item creation permissions

### Q: I can't see the "Decompose work item" option. Why?

**A:** Check these common issues:

- Extension installed and shared with your project
- You have work item creation permissions
- Try refreshing your browser or clearing cache
- Ensure popup blockers aren't interfering

## 🔧 Core Features

### Q: What is Text Hierarchy and how do I use it?

**A:** Text Hierarchy (BETA) lets you paste structured text to create work item hierarchies instantly:

1. **Open decomposer** - Right-click a work item → "Decompose work item"
2. **Click "Create Hierarchy from Text"** - Opens the text input modal
3. **Enter text** - Use the format `Type: Title` with dashes for nesting
4. **Create** - Validate and convert to work items

**Example text:**
```
User Story: Login Feature
-Task: Design login form
-Task: Implement authentication
```

> [!TIP]
> Visit Project Settings → WIT Hierarchy for format guides, examples, and AI prompt templates.

### Q: What work item types can I create?

**A:** All types in your Azure DevOps project:

- **Standard**: Planning items, development items, testing items, issue tracking items
- **Custom**: Any custom types from your process template
- **Inherited**: Types from customized processes

### Q: How deep can hierarchies go?

**A:** No technical limit, but we recommend **3-4 levels maximum** for:

- Better team comprehension
- Optimal Azure DevOps performance
- Easier maintenance

### Q: What happens if creation fails?

**A:** The extension has smart error handling:

- ✅ Already created items remain
- 📋 Detailed error messages provided
- 🔄 You can retry or create remaining items manually
- 💾 No data is lost

## 📝 Text Hierarchy

### Q: What text formats are supported for Text Hierarchy?

**A:** The feature uses a specific format:

- **Pattern:** `Type: Title` (e.g., `Task: Implement login`)
- **Nesting:** Use dashes to indicate depth (`-`, `--`, `---`, etc.)
- **Root level:** First-level children have no dash
- **Type names:** Case-insensitive

**Example:**
```
User Story: Login Module
-Task: Design login form
-Task: Implement authentication
--Task: Add validation
```

### Q: Why am I getting "Unknown type" errors?

**A:** This happens when the type name doesn't match your project's work item types. Solutions:

- Check the **Usable Types** list in Project Settings → WIT Hierarchy → "How it Works" tab
- Type names are case-insensitive, but must match your process types exactly
- Common types: Task, User Story, Bug, Feature, Epic (varies by process)

### Q: Why am I getting "Invalid nesting" errors?

**A:** This means a child type isn't allowed under the specified parent. Solutions:

- Review your process configuration for valid parent-child relationships
- Check the WIT Hierarchy page to see allowed relationships
- Adjust the type or move the item to a valid parent

### Q: Why can't I use a work item type I see in the hierarchy tree?

**A:** Azure DevOps lets project administrators disable a work item type (for example after replacing it with a custom type). Disabled types are still shown in the WIT Hierarchy tree and in the Work Item Types settings for reference, but they can't be used to create work items:

- Look for the greyed-out styling and a **"Disabled"** badge next to the type name
- Disabled types are excluded from the "add child" picker, the promote/demote type picker, and Text Hierarchy creation
- Pasting text that names a disabled type returns a specific error explaining it's disabled, rather than "Unknown type"

### Q: Can I save my own templates for Text Hierarchy?

**A:** Custom templates are coming soon! Currently, you can:

- Use the built-in examples in the WIT Hierarchy's "Examples" tab
- Copy the AI prompt templates from the "Use with AI" tab
- Share template text with your team manually

### Q: How do I use AI to generate hierarchies?

**A:** Follow these steps:

1. Go to **Project Settings → WIT Hierarchy** and screenshot your type hierarchy
2. Use the prompt templates in the **"Use with AI"** tab
3. Share the screenshot with your AI assistant along with the prompt
4. Paste the AI output into the text hierarchy modal

### Q: Why isn't AI directly integrated into the extension?

**A:** This is intentional to give you maximum flexibility:

- **Freedom of choice** - Use any AI you prefer (ChatGPT, Claude, Copilot, Gemini, etc.)
- **No vendor lock-in** - We don't tie you to a specific provider
- **Free to use** - Integrating AI APIs would require costs passed on as a paid feature
- **Privacy** - Your project data stays between you and your chosen AI

> [!NOTE]
> This approach lets you leverage your existing AI subscriptions or even free tiers, while keeping the extension completely free.

## 🏗️ Configuration

### Q: Does this work with custom processes?

**A:** Yes! Works with all Azure DevOps process types:

- ✅ Standard (Agile, Scrum, CMMI)
- ✅ Inherited processes
- ✅ Custom work item types and fields
- ✅ Custom parent-child relationships

### Q: How are Bugs handled? I see different behaviors across teams.

**A:** Azure DevOps allows each Team to choose how Bugs are handled on backlogs (BugsBehavior). The decomposer respects that team setting when opened from Boards, Backlogs or Sprints:

- **AsRequirements** — Bugs behave like requirement-level items (User Stories) and can have Tasks as children.
- **AsTasks** — Bugs behave like tasks and cannot have children.
- **Off** — Bugs are excluded from backlogs/boards and not included in hierarchy rules.

When you use the decomposer from Query results there is no team selection available, so the extension uses the project-level/general Bugs configuration instead.

### Q: How do I configure parent-child relationships?

**A:** The extension automatically uses your process configuration:

1. **Project Settings** → **Process** → Select your process
2. Configure work item type relationships
3. Extension follows these rules automatically

### Q: Can I set default field values?

**A:** Currently creates work items with:

- ✅ Title and type (as specified)
- ✅ Parent-child links
- ✅ Process template defaults
- 🔄 Custom field defaults coming in future releases

### Q: How does delete confirmation work?

**A:** The extension provides configurable delete confirmation:

- ✅ **Visual confirmation** - Red highlighting shows items being deleted
- ✅ **Keyboard shortcuts** - Provides shortcuts for confirmation or cancellation
- ✅ **Configurable settings** - Enable/disable confirmation in Project Settings
- ✅ **Flexible settings** - Configure in Project Settings for your team's needs
- ✅ **Child protection** - Option to require confirmation only for items with children

### Q: Can I configure different settings for different teams?

**A:** Yes! Work item type settings (tags and assignments) support area path-based configuration:

- ✅ **Global Defaults** - Set baseline tags and assignments that apply everywhere
- ✅ **Area Path-Specific** - Override global settings for specific team areas
- ✅ **Independent Settings** - Each area can have unique tags and assignment rules

> [!NOTE]
> Area path configuration is available only for work item type settings (tags and assignments). Other settings like comments, delete confirmation, and batch creation are configured globally.

### Q: How do area path settings work?

**A:** Work item type settings follow a clear inheritance pattern:

1. **Check current area path** - Look for configuration at the work item's area path
2. **Use global defaults** - If not found, use global settings

This allows you to set organization-wide defaults while customizing for specific teams.

## ⚡ Performance

### Q: The extension seems slow. How to improve performance?

**A:** Quick fixes:

1. **Browser**: Use Chrome/Edge, close extra tabs, clear cache
2. **Size**: Keep hierarchies under 50 items
3. **Network**: Check internet connection
4. **Timing**: Avoid peak Azure DevOps usage hours

### Q: What is "Batch Creation" and when should I use it?

**A:** Batch Creation is a performance feature that splits work item creation into parallel batches when you decompose large hierarchies. It is enabled by default and the system will automatically use batches when the number of items to create is high. In most cases you can leave it enabled to get the best performance — it's adaptive and chooses batch sizes and concurrency automatically.

### Q: Will Batch Creation change the order of work item IDs?

**A:** Yes — when Batch Creation is enabled, work item IDs may not be strictly sequential because multiple creation requests are processed concurrently. This is expected behavior and does not affect parent-child relationships or links between work items. If your process requires strictly sequential IDs, you can disable Batch Creation to fall back to sequential creation.

## 🐛 Common Issues

### Q: Extension won't load

**A:** Try this checklist:

1. ✅ Refresh browser (Ctrl+F5)
2. ✅ Clear cache and cookies
3. ✅ Check extension is installed for your project
4. ✅ Verify permissions
5. ✅ Try incognito/private mode

### Q: Missing custom work item types

**A:** Ensure:

- ✅ Types are configured in your process template
- ✅ You have creation permissions
- ✅ Types are enabled for your project
- ✅ Not restricted in inherited processes

### Q: Parent-child links missing

**A:** Check if:

- ✅ Process allows the parent-child relationship
- ✅ You have link creation permissions
- ✅ All work items created successfully
- ✅ No network interruptions during creation

### Q: I don't see the new features from the latest version

**A:** The extension updates automatically, but sometimes requires manual action:

1. **Check Organization Settings**:
   - Go to **Organization Settings** → **Extensions**
   - Find "Work Item Decomposer" in the list
   - Look for any pending authorization requests

2. **Clear browser cache**:
   - Clear browser cache and cookies
   - Hard refresh with Ctrl+F5
   - Try opening in incognito/private mode

3. **Verify extension version**:
   - Check the extension version in Organization Settings
   - Compare with the [latest release](https://github.com/teociaps/azdo-workitem-decomposer/releases)

### Q: Why don't I see the latest version installed?

**A:** Extension updates may be delayed for several reasons:

- ✅ **Automatic Updates**: Most updates install automatically within 24-48 hours
- ⚠️ **Permission Changes**: New versions requiring additional permissions need manual authorization
- ⚠️ **Scope Changes**: Updates with expanded scopes require admin approval
- 🔄 **Organization Policy**: Some organizations have automatic updates disabled

**To resolve**:
1. Check **Organization Settings** → **Extensions** for pending updates
2. Ask your Azure DevOps administrator to authorize the update
3. Ensure your organization allows automatic extension updates

## 🌍 Compatibility & Security

### Q: What browsers and platforms are supported?

**A:** Works on modern browsers with Azure DevOps Services (cloud):

- **Browsers**: Chrome 80+, Edge 80+, Firefox 75+, Safari 13+
- **Platform**: Azure DevOps Services Cloud

### Q: Is my data secure?

**A:** Absolutely! The extension:

- ✅ Only accesses work items you choose to decompose
- ✅ Communicates directly with Azure DevOps (no external servers)
- ✅ Stores no data outside Azure DevOps

For detailed privacy information, see our [Privacy Policy](https://github.com/teociaps/azdo-workitem-decomposer/blob/main/PRIVACY.md).

## 🤝 Getting Help

### Q: How can I get support or contribute?

**A:** Multiple ways to engage:

**🆘 Need Help:**

- **Quick Questions**: [GitHub Discussions](https://github.com/teociaps/azdo-workitem-decomposer/discussions)
- **Bug Reports**: [GitHub Issues](https://github.com/teociaps/azdo-workitem-decomposer/issues/new?template=bug_report.yml)
- **User Guide**: This FAQ and [Troubleshooting](Troubleshooting)

**🚀 Want to Contribute:**

- **Feature Ideas**: [Feature Requests](https://github.com/teociaps/azdo-workitem-decomposer/issues/new?template=feature_request.yml)
- **Code**: See our [Contributing Guide](Contributing)
- **Documentation**: Help improve guides and examples
- **Testing**: Try features and provide feedback

---

**Still need help?** Check our [Troubleshooting](Troubleshooting) guide or join the [community discussions](https://github.com/teociaps/azdo-workitem-decomposer/discussions)!
