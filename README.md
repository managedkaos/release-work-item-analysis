# Release Work Item Analysis

A Python tool for analyzing Jira work items across releases in a given project.

The tool retrieves work items associated with each release in the project, calculates lead times, and generates summary reports.

## Overview

This tool connects to Jira via API to analyze work items (issues) across different releases/versions in the SHFT project. It provides insights into:

- Work items per release
- Lead time analysis (creation to resolution)

## Prerequisites

Before running the tool, you need:

1. **Docker**: Install Docker on your system
2. **Jira API Access**: Obtain an API token from [Atlassian Account Settings](https://id.atlassian.com/manage-profile/security/api-tokens)
3. **Environment Variables**: Set the following environment variables:
   - `JIRA_URL`: Your Jira instance URL (e.g., `https://yourcompany.atlassian.net`)
   - `JIRA_EMAIL`: Your Jira account email
   - `JIRA_API_TOKEN`: Your Jira API token

## Usage

### Basic Usage

```bash
docker run --rm \
  --env JIRA_API_TOKEN \
  --env JIRA_EMAIL \
  --env JIRA_URL \
  --mount $(PWD):/data \
  ghcr.io/managedkaos/release-work-item-analysis:main
```

This will analyze only released versions and generate a summary report in the current directory.

**Note**: The `--mount $(PWD):/data` flag mounts your current directory to `/data` inside the container, allowing the CSV report to be saved to your local filesystem.

### Command Line Options

| Option | Description | Default |
|--------|-------------|---------|
| `--include-unreleased` | Include unreleased versions in analysis | Only released versions |
| `--verbose` | Show detailed work item information | Summary only |
| `--csv FILENAME` | Specify CSV output filename | `release_analysis.csv` |

### Examples

```bash
# Analyze only released versions (default)
docker run --rm \
  --env JIRA_API_TOKEN \
  --env JIRA_EMAIL \
  --env JIRA_URL \
  --mount $(PWD):/data \
  ghcr.io/managedkaos/release-work-item-analysis:main

# Include unreleased versions
docker run --rm \
  --env JIRA_API_TOKEN \
  --env JIRA_EMAIL \
  --env JIRA_URL \
  --mount $(PWD):/data \
  ghcr.io/managedkaos/release-work-item-analysis:main \
  --include-unreleased

# Show detailed work item information
docker run --rm \
  --env JIRA_API_TOKEN \
  --env JIRA_EMAIL \
  --env JIRA_URL \
  --mount $(PWD):/data \
  ghcr.io/managedkaos/release-work-item-analysis:main \
  --verbose

# Specify custom CSV report filename
docker run --rm \
  --env JIRA_API_TOKEN \
  --env JIRA_EMAIL \
  --env JIRA_URL \
  --mount $(PWD):/data \
  ghcr.io/managedkaos/release-work-item-analysis:main \
  --csv my_analysis.csv

# Combine multiple options
docker run --rm \
  --env JIRA_API_TOKEN \
  --env JIRA_EMAIL \
  --env JIRA_URL \
  --mount $(PWD):/data \
  ghcr.io/managedkaos/release-work-item-analysis:main \
  --include-unreleased --verbose --csv detailed_report.csv
```

## Output

### Console Output

The script provides detailed console output including:

1. **Connection Status**: Confirms successful Jira connection
2. **Available Releases**: Lists all releases (filtered by options)
3. **Work Items per Release**: Shows count and details for each release
4. **Lead Time Analysis**: For each release with resolved items:
   - Average lead time (creation to resolution)
   - Minimum and maximum lead times
   - Number of resolved work items
5. **Overall Summary**: Total work items and overall average lead time

### CSV Report

The script generates a CSV file with the following columns:

| Column | Description |
|--------|-------------|
| `release_name` | Name of the release/version |
| `release_id` | Jira internal ID of the release |
| `status` | Released or Unreleased |
| `work_items_found` | Total work items in this release |
| `work_items_resolved` | Number of resolved work items |
| `average_lead_time_days` | Average lead time in days |
| `min_lead_time_days` | Minimum lead time in days |
| `max_lead_time_days` | Maximum lead time in days |

### Sample Output

```text
Connected to Jira successfully

=== All Available Releases (Versions) in SHFT Project ===
- Showing only released versions (use --include-unreleased to see all)
- ID: 12345, Name: 'v1.2.0', Status: Released
- ID: 12346, Name: 'v1.1.0', Status: Released

=== Work Items for Each Release ===

--- v1.2.0 (ID: 12345)
Work items found   : 15
Work items resolved: 12

Lead Time Summary for v1.2.0:
  Average: 8.5 days
  Minimum: 2 days
  Maximum: 18 days

=== Writing Summary Report to release_analysis.csv ===
Summary report written successfully to release_analysis.csv
Total releases analyzed: 2
Overall summary:
  Total work items found: 25
  Total work items resolved: 20
  Overall average lead time: 7.2 days
```

## Error Handling

The script includes comprehensive error handling:

- **Missing Environment Variables**: The script will exit with clear instructions if required environment variables are not set
- **Jira Connection Issues**: Detailed error messages for connection failures
- **Date Parsing Errors**: Warnings for work items with invalid date formats (shown in verbose mode)
- **CSV Writing Errors**: Graceful handling of file writing issues

## Troubleshooting

### Common Issues

1. **"Missing required environment variables"**
   - Ensure all three environment variables (`JIRA_URL`, `JIRA_EMAIL`, `JIRA_API_TOKEN`) are set in your shell
   - Verify the API token is valid and has appropriate permissions

2. **"Failed to connect to Jira"**
   - Check that `JIRA_URL` is correct and accessible
   - Verify `JIRA_EMAIL` and `JIRA_API_TOKEN` are correct
   - Ensure your Jira instance allows API access

3. **"No versions found matching the criteria"**
   - Check if the project exists and has versions
   - Try using `--include-unreleased` to see all versions

4. **Empty CSV report**
   - Verify the project has work items associated with releases
   - Check if work items have the correct fix version set

5. **CSV file not found after running**
   - Ensure the volume mount `-v $(PWD):/data` is included in your Docker command
   - Check that you have write permissions in the current directory
   - The CSV file will be created in the current directory where you run the Docker command

## Development Setup

This template includes pre-commit hooks for code quality and security checks. To set up the development environment:

1. Install development dependencies:

   ```bash
   make development-requirements
   ```

2. Install pre-commit hooks:

   ```bash
   make pre-commit-install
   ```

3. Run pre-commit on all files (optional):

   ```bash
   make pre-commit-run
   ```

## Pre-commit Hooks

The following hooks are configured to run automatically on commit:

- **Black**: Code formatting with consistent style
- **isort**: Import sorting and organization
- **flake8**: Linting for code quality
- **bandit**: Security vulnerability scanning
- **detect-secrets**: Secret detection in code
- **Various checks includings**:
  - Merge conflict detection
  - YAML/JSON validation
  - Large file detection
  - Trailing whitespace removal
  - End-of-file fixes

## Available Make Targets

- `make development-requirements` - Install development dependencies
- `make pre-commit-install` - Install pre-commit hooks
- `make pre-commit-run` - Run pre-commit on all files
- `make pre-commit-clean` - Remove pre-commit hooks
- `make lint` - Run linting tools manually
- `make fmt` - Format code with black and isort
