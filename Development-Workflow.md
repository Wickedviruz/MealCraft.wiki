# Contributing to MealCraft

## Development Workflow

### Setup
```bash
# Clone repository
git clone https://github.com/Wickedviruz/MealCraft.git
cd MealCraft

# Install dependencies
npm install        # Root
npm install:all    # Root
```

### Branch Strategy
- `main` - Production-ready code
- `feature/*` - New features
- `fix/*` - Bug fixes
- `docs/*` - Documentation only

### Workflow Steps

**1. Sync with main**
```bash
git checkout main
git pull origin main
```

**2. Create feature branch**
```bash
# NameConvention:
# feature/feature-name
# fix/bug-description
# docs/what-you-document

git checkout -b feature/add-recipe-search
```

**3. develop and commit**
```bash
# Make changes...

git add .
git commit -m "feat: add recipe search functionality"

# Multiple commits is OK
git commit -m "fix: handle empty search results"
```

**4. Push and create PR**
```bash
git push origin feature/add-recipe-search
```

Go to GitHub -> **Pull requests** -> **New pull request**

**5. Code review och merge**
- CI have to be successful (Ubuntu + Windows builds)
- Merge thru GitHub UI

**6. Cleanup after merge**
```bash
git checkout main
git pull origin main
git branch -d feature/add-recipe-search
```

### Commit Message Convention
```
<type>: <description>

Types:
  feat     - New feature
  fix      - Bug fix
  docs     - Documentation only
  style    - Formatting, missing semicolons, etc
  refactor - Code change that neither fixes a bug nor adds a feature
  test     - Adding tests
  chore    - Maintenance tasks

Examples:
  feat: add user authentication
  fix: resolve database connection timeout
  docs: update API documentation
  refactor: simplify recipe filtering logic
```

### What Triggers CI

CI runs on all code changes EXCEPT:
- `*.md` files (README, docs)
- `docs/` folder
- `.gitignore`
- `LICENSE`
- `.github/` workflows

To update workflows, include a code change or trigger manually.

### Running Locally

**Backend:**
```bash
npm run dev:backend #Root
```

**Frontend:**
```bash
npm run dev:frontend #Root
```

**Both:**
```bash
npm run dev  # From root
```

### Before Submitting PR

- [ ] Code builds without errors
- [ ] Follows project structure
- [ ] Commit messages follow convention
- [ ] No sensitive data (API keys, passwords)
- [ ] Update relevant documentation

### Getting Help

- Check existing [Issues](https://github.com/Wickedviruz/MealCraft/issues)
- Create new issue with `question` label
- Contact: [johanivarsson.se](https://www.johanivarsson.se)