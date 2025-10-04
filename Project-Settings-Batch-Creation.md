# Batch Creation

Control how the extension batches work item creation to improve performance for large decompositions.

<p align="center">
  <img src="https://raw.githubusercontent.com/teociaps/azdo-workitem-decomposer/main/assets/docs/project-settings_batch-creation.png" alt="Batch Creation settings" width="80%" style="border-radius: 12px;" />
</p>

## ⚡ Batch Creation

Keep Batch Creation enabled (default) to get the best performance for large operations. The system automatically uses batching when the number of items to create is high.

### Enable / Disable

- **Enabled (default)** - Adaptive batching is used automatically for large creations.
- **Disabled** - Forces sequential creation. Use this only for small hierarchies or when strictly sequential IDs are required.

### Quick behavior notes

- IDs may not be strictly sequential when batching is active — this is expected and doesn't impact links or hierarchy.
- If some items fail, successfully created items remain and the UI shows details so you can retry.

> [!TIP]
> For best performance, leave Batch Creation enabled. Disable only when you need strict ordering or while troubleshooting.

## 📚 Related settings

- [Delete Confirmation](Project-Settings-Delete-Confirmation)
- [Comment Configuration](Project-Settings-Comments)

---

[← Back to Project Settings](Project-Settings)
