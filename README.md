# GitHub API & UI Test Automation (Playwright + Pytest)

This project is an end-to-end (E2E) test automation example that combines GitHub REST API requests and UI checks using **Playwright** and **Pytest**.

When a test session starts, a temporary repository is created via the GitHub API, an issue is opened, a full-page screenshot of the issues view is captured in the browser, the created issue payload is verified through the API, and the temporary repository is deleted at the end of the session.

## Tech Stack

* **Python 3.x**
* **Pytest** (Fixtures and test execution)
* **Playwright (Sync API)** (`APIRequestContext` and `Page`)

## Setup

1. **Clone the repository:**
   ```bash
   git clone <repo-url>
   cd <project-folder>