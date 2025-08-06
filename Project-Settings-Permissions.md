# Permission Management

Control who can modify Work Item Decomposer extension settings with intelligent administrator detection.

> [!IMPORTANT]
> Project Administrators, Organization Administrators, and users granted edit access can modify extension settings. The system automatically detects administrative privileges across different Azure DevOps environments. User permissions management is **admin-only** to maintain security.

<p align="center">
  <img src="https://raw.githubusercontent.com/teociaps/azdo-workitem-decomposer/main/assets/docs/project-settings_user-permissions.png" alt="Project Settings - User permissions" width="80%" />
</p>

## 🔐 Permission Levels

### Project Administrators

- ✅ View and modify all settings
- ✅ Manage user permissions
- ✅ Automatically detected through intelligent detection process

### Organization Administrators

- ✅ View and modify all settings
- ✅ Manage user permissions
- ✅ Automatically detected through intelligent detection process

### Users with Granted Permissions

- ✅ View and modify most settings
- ❌ Cannot manage user permissions

<p align="center">
  <img src="https://raw.githubusercontent.com/teociaps/azdo-workitem-decomposer/main/assets/docs/project-settings_user-permissions_edit-access.png" alt="Project Settings - User permissions (edit mode)" width="80%" />
  <br/>
  <i>Users with granted permissions will see this banner.</i>
</p>

### Regular Users

- ✅ View settings (read-only)
- ❌ Cannot modify settings

<p align="center">
  <img src="https://raw.githubusercontent.com/teociaps/azdo-workitem-decomposer/main/assets/docs/project-settings_user-permissions_read-only.png" alt="Project Settings - User permissions (read-only mode)" width="80%" />
  <br/>
  <i>Regular users will see this banner.</i>
</p>

## 🧠 Automatic Permission Detection

The extension automatically recognizes if you're an administrator and gives you the right access level.

### How It Works

The extension checks if you're an admin in a couple of ways:

1. **Checks your Azure DevOps permissions** - This works in most cases
2. **Looks at your group membership** - If the first method doesn't work

### Recognized Administrator Groups

If you're a member of any of these groups, you'll automatically get admin access:

**Project Administrators:**
- `Project Administrators`
- `Project Administrator` 
- `[PROJECT]\Project Administrators`
- `Administrators`

**Organization Administrators:**
- `Project Collection Administrators`
- `[TEAM FOUNDATION]\Project Collection Administrators`
- `Collection Administrators`
- `Organization Administrators`

> [!NOTE]
> Your permissions are remembered during your session for faster loading.

> [!WARNING]
> If your organization uses custom admin groups with different names, the automatic detection might not work. Contact your admin to grant you access manually.

## 👥 Granting Permissions

Project and organization administrators can grant edit access to specific users:

1. **User Selection** - Use Azure DevOps Identity Picker to find users
2. **Permission Granting** - Selected users gain edit access to most settings
3. **Automatic Filtering** - System excludes non-team members

## 🚀 Need Access?

If you need to modify settings but lack permissions:

### For Regular Users

1. Contact your Project Administrator or Organization Administrator
2. Request permission elevation if appropriate
3. Document what settings changes you need

### For Administrators

If you're an administrator but can't access settings:

1. **Refresh the page** - Permission detection may need a moment
2. **Check your roles** - Ensure you have Project or Organization admin rights
3. **Try again** - The system automatically detects admin privileges

> [!TIP]
> The system automatically recognizes both project and organization administrators.

## 📚 Related Settings

- [Comment Configuration](Project-Settings-Comments) - Configure automatic comments
- [Work Item Types](Project-Settings-Work-Item-Types) - Manage tagging behavior
- [Delete Confirmation](Project-Settings-Delete-Confirmation) - Safety measures

---

[← Back to Project Settings](Project-Settings)
