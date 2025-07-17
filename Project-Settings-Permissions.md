# Permission Management

Control who can modify Work Item Decomposer extension settings.

> [!IMPORTANT]
> Only Project Administrators and users granted edit access can modify extension settings.

<p align="center">
  <img src="https://raw.githubusercontent.com/teociaps/azdo-workitem-decomposer/main/assets/docs/project-settings_user-permissions.png" alt="Project Settings" width="80%" style="border-radius: 12px;" />
</p>

## 🔐 Permission Levels

### Project Administrators

- ✅ View and modify all settings
- ✅ Configure tag inheritance and work item types
- ✅ Manage user permissions

### Users with Granted Permissions

- ✅ View and modify most settings
- ✅ Configure tag inheritance
- ❌ Cannot manage user permissions

### Regular Users

- ✅ View settings (read-only)
- ❌ Cannot modify settings

## 👥 Granting Permissions

Project administrators can grant edit access to specific users:

1. **User Selection** - Use Azure DevOps Identity Picker to find users
2. **Permission Granting** - Selected users gain edit access to most settings
3. **Automatic Filtering** - System excludes admins and non-team members

> [!NOTE]
> User permissions management is admin-only to maintain security.

## 🚀 Need Access?

If you need to modify settings but lack permissions:

1. Contact your Project Administrator
2. Request permission elevation if appropriate
3. Document what settings changes you need

## 📚 Related Settings

- [Comment Configuration](Project-Settings-Comments) - Configure automatic comments
- [Work Item Types](Project-Settings-Work-Item-Types) - Manage tagging behavior
- [Delete Confirmation](Project-Settings-Delete-Confirmation) - Safety measures

---

[← Back to Project Settings](Project-Settings)
