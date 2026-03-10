# Repository Security Scorecard

A command-line tool that analyzes GitHub repositories for security best practices and generates a score badge.

## Features

- Checks for LICENSE, CODEOWNERS, README, and SECURITY.md files
- Verifies branch protection settings
- Calculates weighted security score (max 100 points)
- Generates SVG badges (Shields.io style)
- Supports JSON, Markdown, and table output formats
- GitHub Action for automated scanning

## Scoring Breakdown

| Check | Weight | Requirement |
|-------|--------|-------------|
| LICENSE file | 15 | Add LICENSE or LICENSE.md to repository root |
| CODEOWNERS | 20 | Add CODEOWNERS file to root or .github/ directory |
| README.md | 10 | Add README.md to repository root |
| SECURITY.md | 15 | Add security policy to root or .github/ directory |
| Branch protection | 25 | Enable protection on main/master branch |
| PR reviews required | 10 | Require pull request reviews in branch protection |
| Signed commits | 5 | Require signed commits in branch protection |

**Maximum Score: 100**

| Grade | Score Range | Color |
|-------|-------------|-------|
| A | 90-100 | Bright Green |
| B | 75-89 | Green |
| C | 60-74 | Yellow |
| D | 40-59 | Orange |
| F | 0-39 | Red |

## Installation

### Prerequisites

- Python 3.8 or higher
- GitHub personal access token

### Step 1: Clone or Create Project Directory

```bash
mkdir repo-security-scorecard
cd repo-security-scorecard

# Step 2: Install Dependencies

## What to Do

Install the required Python packages that the scorecard tool needs to function.

## How to Do It


Run this command in your terminal:

```bash
pip install PyGithub requests

Option B: Using requirements.txt (Recommended)
Step 1: Create a file named requirements.txt in your project directory
Step 2: Add these lines to the file:
PyGithub>=2.1.0
requests>=2.31.0
Step 3: Install from the file: 
pip install -r requirements.txt

## Usage

### Basic Analysis

Analyze any public GitHub repository:

```bash
python run_scorecard.py owner/repo

Example: python run_scorecard.py microsoft/vscode

Output Formats
Table format (default):
python run_scorecard.py facebook/react

JSON format:
python run_scorecard.py microsoft/vscode --format json

Markdown format:
python run_scorecard.py owner/repo --format markdown

Full Example Workflow
# Set your GitHub token
export GITHUB_TOKEN="ghp_your_token_here"

# Run analysis with markdown output
python run_scorecard.py torvalds/linux --format markdown --output-dir ./badges

# View generated files
ls ./badges/