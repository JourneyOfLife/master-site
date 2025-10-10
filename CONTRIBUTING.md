
# Contributing to Journey of Life Website (`journey-of-life-master-website`)

First off, thank you for considering contributing to the Journey of Life website! 🙏 Your efforts help build a vital digital bridge for faith and community services across Europe.

All contributions are welcome, whether they are bug reports, feature requests, documentation improvements, or code enhancements. Please read this document carefully before you begin. Adherence to these guidelines is mandatory for any contribution to be considered.

## Table of Contents

1.  [Code of Conduct](#code-of-conduct)
2.  [Getting Started](#getting-started)
3.  [How Can I Contribute?](#how-can-i-contribute)
4.  [Development Workflow](#development-workflow)
5.  [Coding Standards](#coding-standards)
6.  [Commit Message Guidelines](#commit-message-guidelines)
7.  [Pull Request Process](#pull-request-process)
8.  [Security & Compliance](#security--compliance)

## Code of Conduct

This project and everyone participating in it are governed by the [Journey of Life Code of Conduct](CODE_OF_CONDUCT.md). By participating, you are expected to uphold this code. Please report unacceptable behavior to [INSERT CONTACT EMAIL/FORM LINK].

## Getting Started

1.  **Fork the Repository:** Click the 'Fork' button at the top right of the [repository page](https://github.com/JourneyOfLife/journey-of-life-master-website).
2.  **Clone Your Fork:**
    ```bash
    git clone https://github.com/YOUR_USERNAME/journey-of-life-master-website.git
    cd journey-of-life-master-website
    ```
3.  **Set Upstream Remote:**
    ```bash
    git remote add upstream https://github.com/JourneyOfLife/journey-of-life-master-website.git
    ```
4.  **Install Dependencies:** Ensure you have [Node.js](https://nodejs.org/) (LTS version recommended) installed. Then run:
    ```bash
    npm install
    ```
5.  **Run Locally:** Follow the instructions in the main `README.md` to start the development server.

## How Can I Contribute?

*   **Reporting Bugs:** Use the GitHub Issues section. Search for existing issues first. Provide a clear, detailed report including steps to reproduce.
*   **Suggesting Enhancements:** Use GitHub Issues to propose new features or improvements. Explain the value and potential implementation.
*   **Adding/Updating Documentation:** Improvements to the `README.md`, `CONTRIBUTING.md`, `ARCHITECTURE.md`, and inline code comments are highly valued.
*   **Writing Code:** Contribute features or bug fixes via Pull Requests (PRs). Ensure your code aligns with the architecture and coding standards defined below.

## Development Workflow

1.  **Sync with Upstream:** Before starting work, ensure your `develop` branch is up-to-date.
    ```bash
    git checkout develop
    git pull upstream develop
    ```
2.  **Create a Feature Branch:** Always create a new branch for your work, branching from `develop`. Use a descriptive name.
    ```bash
    git checkout -b feature/descriptive-name-for-feature
    # or
    git checkout -b fix/descriptive-name-for-bug-fix
    ```
3.  **Make Changes:** Develop your feature or fix the bug.
4.  **Test Your Changes:** Run linting and tests locally.
    ```bash
    npm run lint
    npm test # or the specific test command defined in package.json
    ```
5.  **Commit Changes:** Follow the commit message guidelines below.
6.  **Push to Your Fork:**
    ```bash
    git push origin feature/descriptive-name-for-feature
    ```
7.  **Open a Pull Request:** Submit your PR to the `develop` branch of the main repository.

## Coding Standards

*   **Language:** All code must be written in standard, modern JavaScript (ES2022+ features allowed), HTML5, and CSS3.
*   **Formatting:**
    *   Use [Prettier](https://prettier.io/) for automatic code formatting. The configuration is defined in `.prettierrc`.
    *   Run `npm run format` before committing.
*   **Linting:**
    *   Use [ESLint](https://eslint.org/) for code quality and consistency. The configuration is defined in `.eslintrc.cjs`.
    *   Run `npm run lint` to check for linting errors. Fix all errors before committing.
*   **CSS Methodology:** Adhere strictly to the [BEM (Block Element Modifier)](http://getbem.com/) methodology for naming CSS classes.
    *   Example: `.card__title--highlighted`
    *   This ensures consistency, maintainability, and scalability of the styles.
*   **JavaScript Style:**
    *   Use `const` and `let` for variable declaration. Avoid `var`.
    *   Use arrow functions where appropriate, but prefer regular functions for object methods for clarity.
    *   Use template literals for string concatenation.
    *   Write concise, readable code. Add comments for complex logic, but let the code be self-explanatory where possible.
*   **HTML Structure:**
    *   Use semantic HTML elements (`<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<footer>`, etc.).
    *   Ensure proper heading hierarchy (`<h1>` to `<h6>`).
    *   Always include `alt` attributes for `<img>` tags.
*   **Accessibility (a11y):**
    *   Ensure all interactive elements are keyboard accessible.
    *   Use ARIA attributes where necessary to enhance accessibility.
    *   Follow Web Content Accessibility Guidelines (WCAG) 2.1 AA standards.

## Commit Message Guidelines

Clear and consistent commit messages are crucial for project history and automation. We follow a variant of the [Conventional Commits](https://www.conventionalcommits.org/) specification.

**Format:**
```
<type>(<scope>): <short summary>
<BLANK LINE>
<body (optional)>
<BLANK LINE>
<footer (optional)>
```

*   `<type>`: Must be one of:
    *   `feat`: A new feature.
    *   `fix`: A bug fix.
    *   `docs`: Documentation only changes.
    *   `style`: Changes that do not affect the meaning of the code (white-space, formatting, missing semi-colons, etc).
    *   `refactor`: A code change that neither fixes a bug nor adds a feature.
    *   `perf`: A code change that improves performance.
    *   `test`: Adding missing tests or correcting existing tests.
    *   `build`: Changes that affect the build system or external dependencies (example scopes: gulp, broccoli, npm).
    *   `ci`: Changes to our CI configuration files and scripts (example scopes: Travis, Circle, BrowserStack, SauceLabs).
    *   `chore`: Other changes that don't modify src or test files.
*   `<scope>`: (Optional) The place of the commit change. For example: `header`, `footer`, `blog-page`, `api-client`, `seo`, `a11y`.
*   `<short summary>`: A brief, imperative tense description of the change (max 72 characters).
*   `<body>`: (Optional) A more detailed description of the change.
*   `<footer>`: (Optional) Contains information about breaking changes or references to issues (e.g., `Closes #123`, `Fixes #456`).

**Examples:**
```
feat(homepage): add hero section with CTA
```
```
fix(blog): correct image alt text for accessibility
```
```
docs(readme): update installation instructions
```

## Pull Request Process

1.  **Target Branch:** All PRs must be submitted against the `develop` branch.
2.  **Descriptive Title:** Use a clear, concise title reflecting the changes.
3.  **Detailed Description:** Provide a summary of what was changed and why. Link related issues using `Closes #123` or `Related to #456`.
4.  **Follow Standards:** Ensure your code adheres to the Coding Standards and Commit Message Guidelines.
5.  **Pass Checks:** Your PR must pass all automated checks (linting, tests, build).
6.  **Review:** At least one other team member must approve the PR.
7.  **Merge:** After approval, the author or an admin can merge the PR into `develop`. Squash and merge is preferred to keep a clean history, using the primary commit message that follows the guidelines.

## Security & Compliance

*   **GDPR:** All code must respect GDPR principles. Minimize data collection on the frontend. Trust backend (Bitrix24) for sensitive data handling.
*   **Security:** Be vigilant about potential security vulnerabilities, especially regarding user input and integration with backend APIs (even if primarily handled server-side). Avoid inline JavaScript where possible.
*   **Sensitive Information:** Never commit API keys, passwords, or other sensitive information to the repository. Use environment variables if necessary for local development (managed carefully).
*   **Dependencies:** Keep dependencies updated. Run `npm audit` regularly and address vulnerabilities.

---

Thank you for your contributions and for helping to build a platform that serves our faith communities with integrity and excellence. 🙏
```
