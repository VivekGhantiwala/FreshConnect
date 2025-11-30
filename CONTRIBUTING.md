# 🤝 Contributing to Fresh Connect

First off, thank you for considering contributing to Fresh Connect! It's people like you that make Fresh Connect such a great tool.

## 📋 Table of Contents

- [Code of Conduct](#code-of-conduct)
- [Getting Started](#getting-started)
- [How Can I Contribute?](#how-can-i-contribute)
- [Development Setup](#development-setup)
- [Pull Request Process](#pull-request-process)
- [Style Guidelines](#style-guidelines)
- [Community](#community)

---

## 📜 Code of Conduct

This project and everyone participating in it is governed by our Code of Conduct. By participating, you are expected to uphold this code. Please report unacceptable behavior to the project maintainers.

### Our Pledge

We pledge to make participation in our project a harassment-free experience for everyone, regardless of age, body size, disability, ethnicity, gender identity and expression, level of experience, nationality, personal appearance, race, religion, or sexual identity and orientation.

---

## 🚀 Getting Started

### Prerequisites

Before you begin, ensure you have:

- **Node.js** (v16.x or higher)
- **MongoDB** (v6.x or higher)
- **Git**
- A code editor (VS Code recommended)

### Fork the Repository

1. Fork the repo on GitHub
2. Clone your fork locally:
   ```bash
   git clone https://github.com/VivekGhantiwala/Fresh-Connect.git
   cd Fresh-Connect
   ```
3. Add the original repository as upstream:
   ```bash
   git remote add upstream https://github.com/ORIGINAL_OWNER/Fresh-Connect.git
   ```

---

## 💡 How Can I Contribute?

### 🐛 Reporting Bugs

Before creating bug reports, please check existing issues to avoid duplicates.

**When creating a bug report, include:**

- **Clear title** describing the issue
- **Steps to reproduce** the behavior
- **Expected behavior** vs **actual behavior**
- **Screenshots** if applicable
- **Environment details** (OS, browser, Node version)

Use this template:
```markdown
## Bug Description
[Clear description of the bug]

## Steps to Reproduce
1. Go to '...'
2. Click on '...'
3. Scroll down to '...'
4. See error

## Expected Behavior
[What you expected to happen]

## Actual Behavior
[What actually happened]

## Screenshots
[If applicable]

## Environment
- OS: [e.g., Windows 11]
- Browser: [e.g., Chrome 120]
- Node Version: [e.g., 18.17.0]
```

### ✨ Suggesting Enhancements

Enhancement suggestions are tracked as GitHub issues. Create an issue and provide:

- **Clear title** for the suggestion
- **Detailed description** of the proposed feature
- **Use cases** explaining why this would be useful
- **Possible implementation** approach (optional)

### 🔧 Pull Requests

1. **Create a branch** for your feature/fix:
   ```bash
   git checkout -b feature/amazing-feature
   ```

2. **Make your changes** following our style guidelines

3. **Test your changes** thoroughly

4. **Commit your changes** with clear messages:
   ```bash
   git commit -m "feat: add amazing feature"
   ```

5. **Push to your fork**:
   ```bash
   git push origin feature/amazing-feature
   ```

6. **Open a Pull Request** with a clear description

---

## 🛠️ Development Setup

### Backend Setup

```bash
cd Major-Project-main/backend
npm install
cp .env.example .env
# Configure your .env file
npm run dev
```

### Frontend Setup

```bash
cd Major-Project-main/frontend
npm install
npm run dev
```

### Admin Panel Setup

```bash
cd admin
npm install
npm start
```

### Running Tests

```bash
# Backend tests
cd Major-Project-main/backend
npm test

# Frontend tests
cd Major-Project-main/frontend
npm test
```

---

## 📝 Pull Request Process

1. **Update documentation** if you're changing functionality
2. **Follow the coding standards** outlined below
3. **Include tests** for new features
4. **Ensure all tests pass** before submitting
5. **Update the README.md** if needed
6. **Request review** from maintainers

### PR Title Convention

Use conventional commit format:

| Type | Description |
|------|-------------|
| `feat:` | New feature |
| `fix:` | Bug fix |
| `docs:` | Documentation changes |
| `style:` | Code style changes (formatting) |
| `refactor:` | Code refactoring |
| `test:` | Adding tests |
| `chore:` | Maintenance tasks |

**Examples:**
- `feat: add user wishlist functionality`
- `fix: resolve cart calculation error`
- `docs: update API documentation`

---

## 🎨 Style Guidelines

### JavaScript/React

- Use **ES6+** features
- Use **functional components** with hooks
- Follow **React best practices**
- Use **meaningful variable names**
- Add **comments** for complex logic

```javascript
// ✅ Good
const UserProfile = ({ userId }) => {
  const [user, setUser] = useState(null);
  
  useEffect(() => {
    fetchUser(userId);
  }, [userId]);
  
  return <div>{user?.name}</div>;
};

// ❌ Avoid
const UP = ({id}) => {
  const [u, setU] = useState(null);
  return <div>{u?.n}</div>;
};
```

### CSS/TailwindCSS

- Use **TailwindCSS utility classes**
- Follow **mobile-first** approach
- Keep styles **consistent**

```jsx
// ✅ Good
<button className="px-4 py-2 bg-blue-500 text-white rounded-lg hover:bg-blue-600 transition-colors">
  Click Me
</button>

// ❌ Avoid inline styles when Tailwind can be used
<button style={{padding: '8px 16px', backgroundColor: 'blue'}}>
  Click Me
</button>
```

### Git Commit Messages

- Use **present tense** ("Add feature" not "Added feature")
- Use **imperative mood** ("Move cursor to..." not "Moves cursor to...")
- Keep first line under **72 characters**
- Reference issues when applicable

```bash
# ✅ Good
git commit -m "feat: add order tracking notification system

- Implement real-time order status updates
- Add email notification on status change
- Update order tracking page UI

Closes #123"

# ❌ Avoid
git commit -m "fixed stuff"
```

### File Naming

| Type | Convention | Example |
|------|------------|---------|
| React Components | PascalCase | `UserProfile.jsx` |
| Utilities | camelCase | `formatDate.js` |
| Styles | Component name | `UserProfile.css` |
| Constants | UPPER_SNAKE | `API_ENDPOINTS.js` |

---

## 📁 Project Structure Guidelines

When adding new features:

```
src/
├── components/          # Reusable UI components
│   └── Button/
│       ├── Button.jsx
│       ├── Button.test.js
│       └── index.js
├── pages/               # Page components
├── hooks/               # Custom React hooks
├── utils/               # Utility functions
├── services/            # API services
└── context/             # React Context providers
```

---

## 🧪 Testing Guidelines

- Write tests for new features
- Maintain existing test coverage
- Use descriptive test names

```javascript
describe('ShoppingCart', () => {
  it('should add item to cart correctly', () => {
    // Test implementation
  });

  it('should calculate total price accurately', () => {
    // Test implementation
  });

  it('should remove item from cart', () => {
    // Test implementation
  });
});
```

---

## 🌟 Recognition

Contributors will be recognized in:

- README.md contributors section
- Release notes
- Project documentation

---

## 💬 Community

- **Issues**: For bug reports and feature requests
- **Discussions**: For questions and ideas
- **Pull Requests**: For code contributions

---

## ❓ Questions?

Feel free to open an issue with your question or reach out to the maintainers.

---

<p align="center">
  <b>Thank you for contributing to Fresh Connect! 🎉</b>
</p>
