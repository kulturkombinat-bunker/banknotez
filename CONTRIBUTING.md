# Contributing to Banknotez

Thank you for your interest in contributing to Banknotez! This document provides guidelines and information for contributors.

## About This Project

Banknotez is a maintained fork of the original [banknote](https://github.com/zalando-incubator/banknote) library by Zalando. We aim to continue providing updates, bug fixes, and improvements to this valuable currency formatting library.

## How to Contribute

### Reporting Issues

- Use the GitHub issue tracker to report bugs or request features
- Before creating a new issue, please search existing issues to avoid duplicates
- Provide as much detail as possible including:
  - Node.js version
  - Operating system
  - Steps to reproduce
  - Expected vs actual behavior
  - Code examples when relevant

### Submitting Pull Requests

1. **Fork the repository** and create a feature branch from `main`
2. **Make your changes** following our coding standards
3. **Add tests** for any new functionality
4. **Run the test suite** to ensure everything passes
5. **Update documentation** if necessary
6. **Submit a pull request** with a clear description of your changes

### Development Setup

1. Clone your fork:
   ```bash
   git clone https://github.com/your-username/banknotez.git
   cd banknotez
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Run tests:
   ```bash
   npm test
   ```

4. Run linting:
   ```bash
   npm run lint
   ```

5. Run benchmarks:
   ```bash
   npm run benchmark
   ```

## Areas We're Particularly Interested In

- **Performance improvements** - Making the library faster
- **Bug fixes** - Resolving issues with currency formatting
- **CLDR data updates** - Keeping up with the latest Unicode CLDR releases
- **Test coverage** - Adding more comprehensive tests
- **Documentation** - Improving docs and examples
- **Browser compatibility** - Ensuring it works well in various browsers
- **Node.js compatibility** - Supporting newer Node.js versions

## Coding Standards

- Follow existing code style and patterns
- Use meaningful variable and function names
- Add comments for complex logic
- Ensure all tests pass
- Maintain backward compatibility when possible

## Testing

- All new features must include tests
- Run `npm test` before submitting
- Ensure tests cover edge cases
- Update existing tests if you change behavior

## Release Process

Releases are managed by the maintainers. When submitting PRs:

- Update the version in `package.json` if needed
- Update `CHANGELOG.md` with your changes
- Ensure all tests pass
- Follow semantic versioning principles

## Code of Conduct

- Be respectful and inclusive
- Welcome newcomers and help them get started
- Focus on constructive feedback
- Help maintain a positive community environment

## License

By contributing to this project, you agree that your contributions will be licensed under the same MIT License that covers the project.

## Questions?

If you have questions about contributing, feel free to:
- Open an issue with the "question" label
- Reach out to the maintainers
- Check existing issues and discussions

Thank you for helping make Banknotez better! 🚀
