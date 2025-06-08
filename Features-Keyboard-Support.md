# ⌨️ Keyboard Support

Navigate and control the Work Item Decomposer efficiently using keyboard shortcuts and accessibility features.

## Overview

Access all extension features through keyboard navigation, making it faster for power users and fully accessible for users with disabilities. The interface follows standard accessibility patterns and integrates seamlessly with screen readers.

## How It Works

### 1. Automatic Focus Activation

The extension automatically gains keyboard focus when it opens, so you can start using keyboard shortcuts immediately without needing to click first.

<p align="center">
  <img src="https://raw.githubusercontent.com/teociaps/azdo-workitem-decomposer/main/assets/docs/focus-area.png" alt="Extension Focus Area" width="500" />
</p>

> [!IMPORTANT] > **Focus Behavior**: The Work Item Decomposer automatically receives keyboard focus when opened, enabling immediate use of shortcuts. If you click elsewhere in Azure DevOps, simply click back inside the extension panel (highlighted area above) to restore keyboard control.

**Technical Context:**

- **Auto-Focus on Open** - Extension automatically captures keyboard focus when initialized
- **Focus Restoration** - Click inside the extension panel to regain focus after interacting with Azure DevOps
- **Extension Isolation** - Browser security requires extensions to operate in sandboxed environments
- **Event Boundaries** - Keyboard events only reach the extension when it has active focus

### 2. Access the Keyboard Shortcuts Help

Press **Alt + H** while focused in the extension panel to open the built-in keyboard shortcuts reference modal.

<p align="center">
  <img src="https://raw.githubusercontent.com/teociaps/azdo-workitem-decomposer/main/assets/docs/keyboard-shortcuts-help.png" alt="Keyboard Shortcuts Help Modal" width="600" />
  <br>
  <em>Press <strong>Alt + H</strong> or click the help button to access the complete keyboard shortcuts reference</em>
</p>

> [!NOTE]
> The shortcuts modal displays all available shortcuts organized into sections based on different areas of the extension, such as main panel navigation, modal dialogs, tree operations, and settings panels.

### 3. Navigate with Standard Keys

Use familiar keyboard patterns for navigation and interaction. The shortcuts follow standard conventions you already know from other applications:

- **Tab navigation** follows logical flow through controls
- **Arrow keys** work intuitively in trees and lists
- **Enter and Escape** behave as expected for confirmation and cancellation
- **Standard modifiers** (Ctrl, Alt, Shift) combine with keys for advanced actions

## Keyboard Shortcuts Reference

### Built-in Help Modal

The extension includes a comprehensive keyboard shortcuts reference that you can access anytime:

- **Press Alt+H** while focused in the extension panel
- **Complete shortcut list** organized by function
- **Context-sensitive help** showing relevant shortcuts for your current state
- **Always up-to-date** with the latest shortcuts and features

> [!TIP]
> Click inside the extension panel first, then press **Alt+H** to see all available keyboard shortcuts. If shortcuts stop responding, click back in the panel to restore focus.

---

[← Back to Features](Features) | [Previous: Universal Compatibility](Features-Universal-Compatibility)
