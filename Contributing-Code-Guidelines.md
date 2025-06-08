# Code Guidelines

Follow these guidelines to maintain code quality and consistency.

## 🎯 Code Quality

- **Follow the configured linting rules** - Run `npm run lint:check` to check
- **Use Prettier for formatting** - Run `npm run format` to auto-format
- **Follow existing code patterns** - Look at how similar features are implemented
- **Use meaningful names** - Variables and functions should be self-explanatory

> [!NOTE]
> Husky pre-commit hooks automatically format and lint-check your code before commits.

## 📝 TypeScript Best Practices

- **Use strong typing** wherever possible
- **Follow existing code structure** and patterns
- **Document complex functions** with JSDoc comments
- **Ensure consistent formatting** and linting across the codebase

## ⚛️ React Component Guidelines

- **Keep components focused** on a single responsibility
- **Use functional components** with hooks when possible
- **Follow component naming conventions** in the project
- **Use SCSS files** and follow Azure DevOps UI framework patterns

## ✅ Before Submitting

1. **Run the linter:** `npm run lint`
2. **Format your code:** `npm run format`
3. **Follow existing patterns in the codebase**
4. **Write clear commit messages**

## 🔧 Development Commands

```bash
# Check code style
npm run lint:check

# Auto-fix style issues
npm run lint

# Format code with Prettier
npm run format

# Build the project
npm run build
```

## 💡 Tips

- Look at existing components for examples
- Keep functions small and focused
- Use TypeScript types properly
- Handle errors gracefully
- Write self-documenting code
