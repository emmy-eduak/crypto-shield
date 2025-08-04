# Contributing to CryptoShield Privacy Mixer Protocol

Thank you for your interest in contributing to CryptoShield! We welcome contributions from developers of all skill levels. This document provides guidelines and information to help you contribute effectively.

## 🤝 How to Contribute

### 1. **Report Issues**

- Use GitHub Issues to report bugs, request features, or ask questions
- Search existing issues before creating new ones
- Provide detailed information including:
  - Environment details (OS, Clarinet version, Node.js version)
  - Steps to reproduce
  - Expected vs. actual behavior
  - Relevant logs or error messages

### 2. **Submit Pull Requests**

- Fork the repository
- Create a feature branch from `main`
- Make your changes following our coding standards
- Add tests for new functionality
- Update documentation as needed
- Submit a pull request with a clear description

## 🏗️ Development Setup

### Prerequisites

- [Clarinet](https://github.com/hirosystems/clarinet) v2.0+
- [Node.js](https://nodejs.org/) v18+
- [Git](https://git-scm.com/)

### Local Setup

```bash
# Clone your fork
git clone https://github.com/YOUR_USERNAME/crypto-shield.git
cd crypto-shield

# Add upstream remote
git remote add upstream https://github.com/emmy-eduak/crypto-shield.git

# Install dependencies
npm install

# Run tests to ensure everything works
npm test
```

## 📋 Coding Standards

### Clarity Smart Contracts

#### Code Style

- Use descriptive variable and function names
- Add comprehensive comments for complex logic
- Follow Clarity naming conventions (kebab-case for functions)
- Use proper indentation (2 spaces)

#### Example

```clarity
;; Good: Descriptive function name with clear purpose
(define-public (create-mixer-pool (pool-id uint) (initial-amount uint))
  (begin
    ;; Validate input parameters
    (asserts! (>= initial-amount MIN-POOL-AMOUNT) ERR-INVALID-AMOUNT)
    
    ;; Implementation logic here
    (ok true)
  )
)

;; Bad: Unclear naming and missing comments
(define-public (create (id uint) (amt uint))
  (begin
    (asserts! (>= amt u100000) ERR-INVALID-AMOUNT)
    (ok true)
  )
)
```

#### Security Guidelines

- Always validate input parameters
- Use `asserts!` for precondition checks
- Handle all error cases explicitly
- Avoid hardcoded values (use constants)
- Implement proper access controls

### TypeScript Tests

#### Test Structure

- Use descriptive test names
- Group related tests using `describe` blocks
- Include both positive and negative test cases
- Test edge cases and error conditions

#### Example

```typescript
describe("Privacy Pool Operations", () => {
  it("should create a new mixer pool with valid parameters", () => {
    // Test implementation
  });

  it("should reject pool creation with insufficient amount", () => {
    // Test implementation
  });

  it("should handle maximum pool participants correctly", () => {
    // Test implementation
  });
});
```

## 🧪 Testing Guidelines

### Writing Tests

- Write tests for all new functionality
- Ensure tests cover edge cases and error conditions
- Use meaningful assertions and error messages
- Mock external dependencies when appropriate

### Running Tests

```bash
# Run all tests
npm test

# Run tests in watch mode
npm run test:watch

# Generate coverage report
npm run test:report

# Check contract syntax
clarinet check
```

### Test Coverage

- Aim for >90% code coverage
- Ensure all public functions are tested
- Test both success and failure scenarios
- Include integration tests for complex workflows

## 📖 Documentation

### Code Documentation

- Add comprehensive comments to complex functions
- Document public APIs and their parameters
- Include usage examples where appropriate
- Update README.md for significant changes

### Commit Messages

Follow the conventional commit format:

```
type(scope): description

feat(pools): add support for custom pool fees
fix(security): resolve vulnerability in withdrawal logic
docs(readme): update installation instructions
test(pools): add edge case tests for pool creation
```

Types: `feat`, `fix`, `docs`, `test`, `refactor`, `style`, `chore`

## 🔒 Security Considerations

### Security Review Process

- All changes affecting security must be reviewed by maintainers
- Consider the impact on user funds and privacy
- Test for common smart contract vulnerabilities
- Validate all input parameters and boundary conditions

### Reporting Security Issues

- Report security vulnerabilities privately via email
- Do not create public issues for security problems
- Allow reasonable time for fixes before disclosure

## 🚀 Release Process

### Branch Strategy

- `main`: Production-ready code
- `develop`: Integration branch for features
- `feature/*`: Individual feature branches
- `hotfix/*`: Critical bug fixes

### Pull Request Process

1. Create feature branch from `main`
2. Implement changes with tests
3. Update documentation
4. Submit pull request
5. Address review feedback
6. Merge after approval

### Review Criteria

- Code quality and style compliance
- Test coverage and quality
- Documentation updates
- Security considerations
- Performance impact

## 🎯 Contribution Areas

### High Priority

- Security audits and improvements
- Test coverage expansion
- Performance optimizations
- Documentation enhancements

### Feature Requests

- Additional privacy features
- Enhanced pool mechanics
- Improved error handling
- Better monitoring and analytics

### Bug Fixes

- Security vulnerabilities
- Logic errors
- Edge case handling
- Performance issues

## 📞 Getting Help

### Communication Channels

- **GitHub Issues**: Technical questions and bug reports
- **GitHub Discussions**: General questions and ideas
- **Code Reviews**: Pull request feedback and suggestions

### Mentorship

- New contributors welcome!
- Maintainers available for guidance
- Pair programming sessions for complex features
- Code review feedback for learning

## 📄 Legal

### License

By contributing to CryptoShield, you agree that your contributions will be licensed under the ISC License.

### Contributor License Agreement

- Contributors retain copyright to their contributions
- Contributions are licensed under the project's ISC License
- Contributors grant the project maintainers necessary rights

## 🙏 Recognition

### Contributors

All contributors will be recognized in:

- Project README.md
- Release notes
- Project documentation

### Types of Contributions

We value all types of contributions:

- Code contributions (features, bug fixes)
- Documentation improvements
- Test additions and improvements
- Issue reporting and triage
- Code reviews and feedback
- Community support and mentoring

---

Thank you for contributing to CryptoShield! Together, we're building a more private and secure cryptocurrency ecosystem on Stacks.
