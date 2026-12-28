# Google Cloud AI Hackathon

[![Google Cloud](https://img.shields.io/badge/Google%20Cloud-4285F4?logo=googlecloud&logoColor=white)](https://cloud.google.com/)
[![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Status](https://img.shields.io/badge/Status-In%20Development-yellow)](#project-status)

A learning-focused repository for the Google Cloud AI Hackathon. It currently documents the participant's Week 1 Python baseline and provides supporting evidence for foundational exercises.

## Table of Contents

- [Project Status](#project-status)
- [Overview](#overview)
- [Learning Objectives](#learning-objectives)
- [Repository Structure](#repository-structure)
- [Architecture](#architecture)
- [Getting Started](#getting-started)
- [Usage](#usage)
- [Configuration](#configuration)
- [Baseline Evidence](#baseline-evidence)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [Security](#security)
- [References](#references)

## Project Status

This repository is in its initial phase. The application source code has not been added yet. The available content consists of a baseline assessment, exercise screenshots, and this project documentation.

Planned additions will include the application implementation, setup scripts, tests, deployment configuration, and cloud resource documentation.

## Overview

The project explores how artificial intelligence and Google Cloud services can be used to solve a practical, user-focused problem. Development will build on Python fundamentals, including variables, data types, input/output, conditional statements, loops, and basic data literacy.

At this stage, the repository serves as a documented learning baseline before application development begins.

## Learning Objectives

The Week 1 baseline identifies the following goals:

- Strengthen Python variables and data types
- Improve conditional statement design
- Practise `for` and `while` loops
- Develop problem-solving and programming logic
- Build a stronger understanding of basic data literacy
- Use Google Cloud AI and supporting services in later implementation stages

## Repository Structure

```text
.
├── README.md                    # Project documentation
├── baseline_results.txt         # Week 1 baseline assessment
├── even_odd.jpeg                # Even/odd exercise evidence
├── largest_number.jpeg          # Largest-number exercise evidence
├── multiplication_table.jpeg    # Multiplication-table exercise evidence
├── positive_negative.jpeg       # Positive/negative exercise evidence
└── sum_of_numbers.jpeg          # Sum-of-numbers exercise evidence
```

## Architecture

The final application architecture will be documented after implementation is selected. A typical target architecture will separate the experience into presentation, application logic, AI services, and data storage:

```text
User
  │
  ▼
Web or client interface
  │
  ▼
Application service / API
  │
  ├── Google Cloud AI service
  ├── Data and storage service
  └── Configuration and secrets
```

Recommended design principles:

- Keep credentials outside source control
- Separate UI, application logic, and service integration
- Validate and sanitize user input
- Log operational events without recording sensitive data
- Add tests around core application and AI-service behavior
- Document external API dependencies and quotas

## Getting Started

### Prerequisites

For the current repository, no application runtime is required. A text viewer or Git is enough to read or clone the project.

For planned application development, typical prerequisites may include:

- Python 3.10 or later
- `git`
- A Google Cloud account
- Google Cloud CLI (`gcloud`), if cloud deployment is added
- An application-specific virtual environment

### Clone the Repository

```bash
git clone https://github.com/Harshitha-Manikandan/Google-Cloud-AI-Hackathon.git
cd Google-Cloud-AI-Hackathon
```

No dependencies are declared because application code has not been added yet.

## Usage

### View the Baseline Assessment

```bash
cat baseline_results.txt
```

### Review Exercise Evidence

Open the JPEG files in the repository root to review the Week 1 Python exercises:

- Even and odd number check
- Largest number selection
- Multiplication table
- Positive and negative number check
- Sum of numbers

### Run the Future Application

Application run commands will be added here with verified commands when the source code and dependency manifest are available.

## Configuration

Do not commit API keys, service-account JSON files, access tokens, or `.env` files containing secrets.

If environment variables are introduced later, use a local example file such as `.env.example`:

```bash
cp .env.example .env
```

Example placeholders:

```dotenv
GOOGLE_CLOUD_PROJECT=your-project-id
GOOGLE_CLOUD_LOCATION=us-central1
GOOGLE_APPLICATION_CREDENTIALS=/absolute/path/to/credentials.json
```

Adapt and document variable names to match the implemented application.

## Baseline Evidence

The baseline assessment was recorded on 25 December 2026:

- Baseline quiz: 4 out of 5 correct
- Quiz score: 80%
- Programming logic level: Beginner
- Python programs: Simple programs can be written independently
- Areas identified for improvement: conditionals, data types, loops, problem-solving, and data literacy

The assessment is available in [`baseline_results.txt`](baseline_results.txt).

## Roadmap

- [ ] Define the problem statement and target users
- [ ] Select and document the application stack
- [ ] Add application source code
- [ ] Integrate an appropriate Google Cloud AI service
- [ ] Add automated tests and sample data
- [ ] Document environment setup and configuration
- [ ] Add deployment instructions
- [ ] Add a demo, screenshots, or architecture diagram
- [ ] Select an open-source license

## Contributing

Contributions are welcome after the implementation scope is established.

1. Fork the repository.
2. Create a branch for the change.
3. Keep changes focused and documented.
4. Add or update tests when application code is introduced.
5. Open a pull request with a clear summary and verification steps.

## Security

- Never commit secrets or credentials.
- Use Google Cloud IAM with least-privilege access.
- Restrict and rotate exposed credentials immediately.
- Add a security policy before accepting external integrations.

To report a suspected vulnerability, open a private security report if repository security reporting is enabled, or contact the repository owner.

## License

A license has not been selected. The repository currently does not grant permission to reuse or redistribute its contents. A license should be selected before broader contribution or distribution.

## References

- [Google Cloud documentation](https://cloud.google.com/docs)
- [Google Cloud AI overview](https://cloud.google.com/products/ai)
- [Google Cloud Console](https://console.cloud.google.com/)
- [Python 3 documentation](https://docs.python.org/3/)
- [Git documentation](https://git-scm.com/doc)
- [Markdown guide](https://www.markdownguide.org/)
