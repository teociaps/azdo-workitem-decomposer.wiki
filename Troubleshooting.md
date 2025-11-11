# Troubleshooting

Having issues with Work Item Decomposer? This guide helps you quickly resolve common problems and get back to productive work item management.

## 🚨 Quick Fixes (Try These First)

### ⚡ Common Solutions

1. **🔄 Refresh**: Press `Ctrl+F5` to hard refresh your browser
2. **🧹 Clear Cache**: Clear browser cache and cookies
3. **🕵️ Incognito Mode**: Try in private/incognito browser window
4. **🌐 Different Browser**: Test with Chrome, Edge, or Firefox
5. **🔌 Check Connection**: Ensure stable internet connection
6. **✅ Verify Installation**: Confirm extension is installed and shared with your project

### 📋 Quick Diagnosis Checklist

- [ ] Extension installed and enabled in your organization
- [ ] Extension shared with your current project
- [ ] You have work item creation permissions
- [ ] Work item types exist in your process template
- [ ] Browser cache cleared recently
- [ ] No JavaScript errors in console (F12)
- [ ] Azure DevOps service status is normal

## 🔧 Common Issues & Solutions

### 🎯 Extension Not Appearing

#### "Decompose work item" Missing from Context Menu

**Quick Fixes:**

- **Installation**: Check Organization Settings → Extensions → Verify installed and shared
- **Permissions**: Ensure you have "Edit work items" permission
- **Browser**: Clear cache, disable other extensions, try different browser

#### Extension Panel Won't Open

**Quick Fixes:**

- **JavaScript Errors**: Press F12 → Console tab → Look for errors
- **Popup Blockers**: Disable for Azure DevOps domain
- **Browser Restrictions**: Try incognito mode or different browser

### ⚠️ Work Item Creation Issues

#### "Invalid Work Item Type" Error

**Solutions:**

- **Process Check**: Verify type exists in **Project Settings** → **Process**
- **Relationships**: Ensure parent-child rules are valid
- **Custom Process**: Check custom types are properly configured

#### "Access Denied" Error

**Solutions:**

- **Area Permissions**: Verify "Edit work items in this node" permission
- **Type Permissions**: Some orgs restrict creation of certain types
- **Test Manually**: Try creating the work item types manually first

#### Partial Creation (Some Items Fail)

**Solutions:**

- **Review Errors**: Check creation progress for specific failure details
- **Smaller Batches**: Try creating smaller hierarchies to isolate issues
- **Service Status**: Check Azure DevOps service status for API issues

### 🐌 Performance Issues

#### Slow Extension Loading

**Solutions:**

- **Network**: Check internet speed, try different network
- **Browser**: Close extra tabs, clear cache, restart browser
- **Corporate**: Contact IT about network restrictions

#### Slow Work Item Creation

**Solutions:**

- **Batch Size**: Limit to 50 items or fewer for best performance
- **Timing**: Try during off-peak Azure DevOps hours
- **Service Status**: Check Azure DevOps status page

### ⚙️ Configuration Issues

#### Wrong Work Item Types Available

**Solutions:**

- **Process Review**: Verify project uses expected process template
- **Recent Changes**: Check if process changes affected available types
- **Extension Settings**: Review configuration in Project Settings

#### Settings Not Applying to Specific Area Paths

**Solutions:**

- **Area Path Check**: Verify the work item's area path matches your work item type configuration
- **Global Defaults**: Ensure global work item type settings are configured as fallback
- **Settings Panel**: Use area path selector in Work Item Types settings to verify configuration
- **Refresh Cache**: Clear browser cache and refresh Project Settings

#### Unexpected Tag or Assignment Behavior

**Solutions:**

- **Area Path Configuration**: Verify work item type settings for the work item's specific area path
- **Inheritance Mode**: Check tag inheritance option (None, Parent, All Ancestors)
- **Global vs Specific**: Confirm which work item type configuration is being used (global or area-specific)

#### Field Validation Errors

**Solutions:**

- **Required Fields**: Configure default values in process template
- **Field Rules**: Check for conditional rules that prevent batch creation
- **Manual Population**: Add required fields after creation if needed

#### Delete Confirmation Not Working

**Solutions:**

- **Settings Check**: Verify delete confirmation is enabled in Project Settings
- **Keyboard Focus**: Ensure extension panel has focus before using the shortcuts
- **Browser Compatibility**: Try different browser if shortcuts don't respond
- **Permission Check**: Confirm you have work item editing permissions

#### Delete Confirmation Shortcuts Not Responding

**Solutions:**

- **Focus Restoration**: Click inside the extension panel to restore keyboard focus
- **Platform Detection**: Verify correct shortcuts shown
- **Extension Context**: Ensure you're in the hierarchy builder, not Azure DevOps interface
- **Conflicting Shortcuts**: Check for browser or OS shortcuts that might interfere

### 🔐 Authentication Issues

#### "HostAuthorizationNotFound" Error

**Solutions:**

- **Re-authenticate**: Sign out of Azure DevOps and sign back in
- **Clear Auth Cache**: Clear browser cookies for `dev.azure.com` and `visualstudio.com`
- **Extension Reinstall**:
  - Go to Azure DevOps Organization Settings → Extensions
  - Find your extension and click "Uninstall"
  - Install the extension again from the marketplace
- **Permissions Reset**: Have admin reshare extension with your project

## 🔍 Advanced Troubleshooting

### 🛠️ Browser Developer Tools

1. **Open Tools**: Press `F12` or right-click → Inspect
2. **Console Errors**: Click Console tab → reproduce issue → copy errors
3. **Network Issues**: Click Network tab → look for failed (red) requests
4. **Save Details**: Right-click errors and copy for support

### 🐛 Azure DevOps API Issues

#### Rate Limiting ("Too Many Requests")

**Solutions:**

- Reduce batch size to smaller hierarchies
- Wait a few minutes before retrying
- Create items in smaller batches over time

#### API Timeouts

**Solutions:**

- Check Azure DevOps status page
- Retry during off-peak hours
- Report persistent issues to Microsoft support

## 📞 Getting Help

### 🔍 Before Contacting Support

**Gather This Info:**

1. **Error Details**: Exact error messages and screenshots
2. **Environment**: Browser type/version, extension version
3. **Process**: Which Azure DevOps process template you use
4. **Steps**: Exact steps that reproduce the issue
5. **Context**: What you were trying to accomplish

**🆘 Support Channels**

| **Type**           | **Best For**         | **Where**                                                                                                | **Response Time** |
| ------------------ | -------------------- | -------------------------------------------------------------------------------------------------------- | ----------------- |
| **🐛 Bug Reports** | Issues, errors       | [GitHub Issues](https://github.com/teociaps/azdo-workitem-decomposer/issues/new?template=bug_report.yml) | 1-2 business days |
| **❓ Questions**   | How-to, general help | [GitHub Discussions](https://github.com/teociaps/azdo-workitem-decomposer/discussions/categories/q-a)    | Community-driven  |
| **💡 Feedback**    | Quick comments       | [Marketplace Reviews](https://marketplace.visualstudio.com/items?itemName=teociaps.work-item-decomposer) | Public, varies    |

## ✅ Self-Diagnosis Checklist

### Essential Checks

- [ ] Extension installed and shared with project
- [ ] Have work item creation permissions
- [ ] Work item types exist in process template
- [ ] Parent-child relationships are valid
- [ ] Browser cache cleared recently
- [ ] No JavaScript console errors
- [ ] Azure DevOps service status normal

### Detailed Validation

- [ ] Can create work items manually
- [ ] Other Azure DevOps extensions work
- [ ] Issue happens in multiple browsers
- [ ] Issue happens for other team members
- [ ] No recent process template changes
- [ ] No recent Azure DevOps organization changes

---

**Need More Help?**

- 💬 [Community Support](https://github.com/teociaps/azdo-workitem-decomposer/discussions)
- 🐛 [Report Issues](https://github.com/teociaps/azdo-workitem-decomposer/issues)
- 📖 [FAQ](FAQ) for quick answers
