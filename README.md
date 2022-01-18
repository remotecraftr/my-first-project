# Git Commit History Generator 🚀

Generate realistic commit history for your projects with proper timeline, conventional commits, and automatic GitHub integration.

Perfect for portfolios, learning projects, and demonstrating development workflows.

## ✨ Features

- 🎯 **70+ Realistic Commits** - Organized into 7 development phases
- 📅 **Flexible Timeline** - 1 month to 1+ year duration
- 🤖 **Automatic Push** - Create GitHub repo and push in one command
- 📝 **Conventional Commits** - feat, fix, refactor, test, docs, etc.
- 🔄 **Cross-Platform** - Works on Windows, macOS, and Linux
- ⚡ **Fast Setup** - Get started in minutes

## 🚀 Quick Start

### One Command Solution

```bash
# Install GitHub CLI first (one-time setup)
# macOS: brew install gh
# Windows: winget install --id GitHub.cli
# Linux: See https://cli.github.com/

# Authenticate
gh auth login

# Generate 3-month project and push to GitHub
node complete_workflow.js --repo my-awesome-project --months 3 --public
```

That's it! Your repository is live with realistic commit history.

## 📦 Installation

```bash
# Clone or download this repository
git clone <this-repo>
cd git-commit-history-generator

# No dependencies needed! Just Node.js 14+
```

## 🎯 Common Use Cases

### Hackathon Project (1 month)
```bash
node complete_workflow.js --repo hackathon-winner --months 1 --public
```

### Bootcamp Final Project (3 months)
```bash
node complete_workflow.js --repo bootcamp-project --months 3 \
  --start-date 2023-09-01 --public
```

### Side Project (6 months)
```bash
node complete_workflow.js --repo side-hustle --months 6 --public
```

### Portfolio Project (1 year)
```bash
node complete_workflow.js --repo portfolio-app --months 12 \
  --start-date 2022-01-01 --public
```

## 📖 Documentation

- **[QUICK_REFERENCE.md](QUICK_REFERENCE.md)** - Quick commands and examples
- **[README_COMMIT_GENERATOR.md](README_COMMIT_GENERATOR.md)** - Full documentation
- **[TIMELINE_EXAMPLES.md](TIMELINE_EXAMPLES.md)** - Timeline control examples
- **[USAGE_EXAMPLES.md](USAGE_EXAMPLES.md)** - Advanced usage patterns
- **[PUSH_GUIDE.md](PUSH_GUIDE.md)** - Manual push instructions

## 🛠️ Available Scripts

### Complete Workflow (Recommended)
```bash
node complete_workflow.js --repo <name> --months <number>
```

### Step-by-Step
```bash
# 1. Generate commit plan
node generate_commit_history.js --months 3

# 2. Apply commits locally
node apply_commits_node.js

# 3. Push to GitHub
node auto_push.js --repo my-project --public
```

### NPM Scripts
```bash
npm run generate:1month    # Generate 1-month timeline
npm run generate:3months   # Generate 3-month timeline
npm run generate:6months   # Generate 6-month timeline
npm run generate:1year     # Generate 1-year timeline
npm run apply              # Apply commits
npm run push               # Push to remote
```

## 🎨 Development Phases

The generator creates commits across 7 realistic phases:

1. **Project Setup** (Month 1-2)
   - Initial configuration
   - Dependencies
   - Docker setup
   - CI/CD pipeline

2. **Core Backend** (Month 2-4)
   - API setup
   - Authentication
   - User management
   - Core models

3. **Database Integration** (Month 4-5)
   - Database setup
   - Migrations
   - Storage backends
   - Caching

4. **Frontend Implementation** (Month 5-7)
   - React/TypeScript setup
   - UI components
   - State management
   - Real-time features

5. **AI/ML Features** (Month 7-9)
   - ML model integration
   - Predictions
   - Training pipelines
   - Active learning

6. **Testing & Quality** (Month 9-11)
   - Unit tests
   - Integration tests
   - E2E tests
   - Code quality tools

7. **Continuous Improvements** (Month 11+)
   - Webhooks
   - Analytics
   - RBAC
   - Monitoring
   - Plugins

## ⚙️ Options

### Timeline Control
```bash
--start-date <date>    # Start date (YYYY-MM-DD)
--months <number>      # Duration in months (1, 2, 3, 6, 12)
--end-date <date>      # End date (YYYY-MM-DD)
```

### Repository Options
```bash
--repo <name>          # Repository name (creates new)
--url <url>            # Git remote URL (uses existing)
--private              # Create private repository
--public               # Create public repository
--description <text>   # Repository description
```

### Git Configuration
```bash
--name <name>          # Git user name
--email <email>        # Git user email (important for contribution graph!)
--branch <name>        # Branch name (default: master)
```

## 📊 Timeline Comparison

| Duration | Commits/Day | Best For |
|----------|-------------|----------|
| 1 month  | 2-3         | Hackathons, intensive sprints |
| 2 months | 1-2         | Freelance projects |
| 3 months | ~1          | Bootcamp projects, internships |
| 6 months | 0.5         | Side projects, part-time |
| 12 months| 0.2         | Long-term projects, OSS |

## 🔧 Prerequisites

### Required
- Node.js 14.0.0 or higher
- Git installed and configured

### For Automatic Push
- GitHub CLI (gh): https://cli.github.com/
- Authenticated: `gh auth login`

### Alternative
- Use `--url` option to push to existing repository

## 💡 Tips

1. **Match GitHub Email**: Use `--email` with your GitHub email for contribution graph
2. **Preview First**: Check `commit_plan.json` before applying
3. **Choose Timeline**: 1 month = intensive, 6+ months = realistic
4. **Make Public**: Use `--public` for portfolio visibility
5. **Add README**: Add project description after pushing

## 🐛 Troubleshooting

### Commits don't show in contribution graph
- Email must match your GitHub account email
- Commits must be in default branch (master/main)
- Repository must not be a fork
- Commits must be after GitHub account creation date

### "GitHub CLI not found"
```bash
# Install GitHub CLI or use URL method
node complete_workflow.js --url https://github.com/user/repo.git --months 3
```

### "Not authenticated"
```bash
gh auth login
```

## 📝 Examples

### Example 1: Quick Portfolio Project
```bash
node complete_workflow.js \
  --repo portfolio-2023 \
  --months 6 \
  --start-date 2023-01-01 \
  --public \
  --name "John Doe" \
  --email "john@example.com"
```

### Example 2: Bootcamp Final Project
```bash
node complete_workflow.js \
  --repo bootcamp-final-project \
  --months 3 \
  --start-date 2023-09-01 \
  --public \
  --description "Full-stack web application built during bootcamp"
```

### Example 3: Push to Existing Repo
```bash
node complete_workflow.js \
  --url https://github.com/username/existing-repo.git \
  --months 2 \
  --start-date 2023-10-01
```

## 🎓 Learning Resources

- [Conventional Commits](https://www.conventionalcommits.org/)
- [GitHub CLI Documentation](https://cli.github.com/manual/)
- [Git Best Practices](https://git-scm.com/book/en/v2)

## 📄 License

MIT License - Free to use for learning and portfolio purposes.

## 🤝 Contributing

Feel free to customize phases, commit messages, and timing to match your needs!

## ⭐ Show Your Support

If this helped you create an awesome portfolio, give it a star! ⭐

---

**Made with ❤️ for developers building their portfolios**

## 🔗 Quick Links

- [Quick Reference](QUICK_REFERENCE.md) - Fast commands
- [Full Documentation](README_COMMIT_GENERATOR.md) - Complete guide
- [Timeline Examples](TIMELINE_EXAMPLES.md) - Timeline control
- [Usage Examples](USAGE_EXAMPLES.md) - Advanced patterns

---

**Ready to build your commit history?** Start with:
```bash
node complete_workflow.js --repo my-project --months 3 --public
```
# chore(init): initialize project structure
# docs(readme): add project documentation and setup guide
# chore(init): initialize project structure
# docs(readme): add project documentation and setup guide
