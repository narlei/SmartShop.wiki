This document outlines the continuous integration (CI) strategy for our iOS project, powered by [Tuist](https://tuist.io) and optimized for **selective testing** and **efficient caching**.

## 🚀 Overview

We use GitHub Actions to automatically build and test our iOS codebase on every push and pull request to the `main` branch. This CI setup ensures fast feedback and high reliability, thanks to Tuist's smart test execution and caching capabilities.

## ⚙️ Tuist & Selective Testing

Tuist is a command-line tool that helps define, maintain, and scale Xcode projects. One of its most powerful features is **Selective Testing**, which:

- Analyzes which parts of the codebase changed
- Maps those changes to affected test targets
- Executes only the relevant tests

This approach significantly reduces CI time and makes the feedback loop faster and more focused.

Tuist achieves this by maintaining a local graph of project dependencies and file mappings inside its cache, which is reused across builds.

## 🧠 Caching Strategy

Our pipeline includes multiple caching layers:

- **Tuist internal cache**: stored at `~/.cache/tuist` and `~/Library/Caches/tuist`
- **SelectiveTests state**: used to determine impacted test targets
- **Xcode DerivedData**: speeds up build and indexing in successive runs

These caches ensure that we avoid redundant work and reuse previous results wherever possible.

## 🔐 Authentication

We use a `TUIST_CONFIG_TOKEN` (stored securely in GitHub Secrets) to authenticate Tuist operations that require remote access (e.g., configuration or cloud cache retrieval).

## ✅ Summary

This CI setup leverages:

- **Tuist for project generation and automation**
- **Selective Testing for faster, smarter test runs**
- **Layered caching for performance**
- **GitHub Actions for orchestration**

Together, these tools create a robust and scalable CI environment tailored for modern iOS development.