# Contributing to Inventory Tracking System

Thank you for your interest in contributing to the Inventory Tracking System! This document provides guidelines for contributing to the project.

## 🚀 Getting Started

### Prerequisites
- Node.js (v14 or higher)
- MongoDB (local or Atlas)
- Git

### Development Setup
1. Fork the repository
2. Clone your fork: `git clone https://github.com/yourusername/inventory-tracking-system.git`
3. Install dependencies: `npm run install-all`
4. Set up environment variables (see `ITS-Server/env.example`)
5. Start development servers: `npm run dev`

## 📝 Development Guidelines

### Code Style
- Use consistent indentation (2 spaces)
- Follow existing naming conventions
- Add comments for complex logic
- Keep functions focused and small

### Commit Messages
Use clear, descriptive commit messages:
```
feat: add barcode scanning functionality
fix: resolve order tracking issue
docs: update API documentation
style: format code according to guidelines
```

### Pull Request Process
1. Create a feature branch from `main`
2. Make your changes
3. Test thoroughly
4. Update documentation if needed
5. Submit a pull request with a clear description

## 🧪 Testing

### Frontend Testing
```bash
cd ITS-Frontend
npm test
```

### Backend Testing
```bash
cd ITS-Server
npm test
```

## 📋 Issue Reporting

When reporting issues, please include:
- Clear description of the problem
- Steps to reproduce
- Expected vs actual behavior
- Screenshots if applicable
- Environment details (OS, Node version, etc.)

## 🎯 Feature Requests

For new features:
- Check existing issues first
- Provide clear use case
- Include mockups or examples if applicable
- Consider backward compatibility

## 📚 Documentation

- Update README.md for significant changes
- Add inline comments for complex code
- Update API documentation for backend changes
- Include examples for new features

## 🔒 Security

- Never commit sensitive information (passwords, API keys)
- Use environment variables for configuration
- Validate all inputs
- Follow security best practices

## 📞 Getting Help

- Check existing issues and discussions
- Create a new issue for questions
- Contact maintainers for urgent issues

## 🏆 Recognition

Contributors will be recognized in:
- README.md contributors section
- Release notes
- Project documentation

Thank you for contributing to the Inventory Tracking System!
