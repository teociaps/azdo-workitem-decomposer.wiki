# Delete Confirmation Settings

Configure safety measures to prevent accidental work item deletions.

<p align="center">
  <img src="https://raw.githubusercontent.com/teociaps/azdo-workitem-decomposer/main/assets/docs/project-settings_delete-confirmation.png" alt="Project Settings" width="80%" style="border-radius: 12px;" />
</p>

## ⚠️ Confirmation Options

### Enable/Disable

- **Enable** - Show confirmation prompts when deleting work items
- **Disable** - Allow immediate deletion (not recommended)

### Confirmation Modes

- **All Deletions** - Confirm every deletion for maximum safety
- **Items with Children Only** - Skip confirmation for leaf items

## 🛡️ Safety Features

- **Visual Highlighting** - Red background shows deletion impact
- **Keyboard Support** - Platform-specific shortcuts for quick actions
- **UI Protection** - Other elements disabled during confirmation
- **Clear Actions** - Only confirm (✓) or cancel (✗) buttons active

## 🎯 When to Use Each Mode

### Full Confirmation

- Team environments
- Critical work items
- Inexperienced users

### Children-Only Confirmation

- Balanced safety and speed
- Experienced users
- Mixed work item complexity

### No Confirmation

- Personal projects only
- Experienced users
- Controlled environments

## 📚 Related Settings

- [Permission Management](Project-Settings-Permissions) - Control who can modify settings
- [Work Item Types](Project-Settings-Work-Item-Types) - Automatic tagging
- [Comment Configuration](Project-Settings-Comments) - Automatic comments

---

[← Back to Project Settings](Project-Settings)
