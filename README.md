# Jira Automation -- AI Development Automation Platform

A Python-based platform that connects Jira with AI coding agents to help
automate software development tasks, from Jira story refinement to
GitHub pull request creation.

## Overview

The platform helps developers work on selected Jira stories by using
large language models (LLMs) to refine task requirements and coordinate
AI-assisted code changes in a project repository.

It combines Jira, AI coding workflows, Git operations, Docker, and
GitHub to support a more organized development process while keeping
human review part of the workflow.

## Key Features

-   **Jira integration:** Connects with Jira through the Jira REST API
    and allows users to work with selected stories.
-   **AI-assisted story refinement:** Uses LLMs to clarify and refine
    Jira story requirements.
-   **AI code generation:** Coordinates coding agents to make code
    changes in the selected project.
-   **Git automation:** Automates branch creation, commits, and pushing
    changes.
-   **GitHub pull requests:** Creates pull requests for review.
-   **Jira updates:** Adds relevant progress information and pull
    request details back to Jira.
-   **Human-in-the-loop review:** Keeps code review as part of the
    development workflow.
-   **Docker-based execution:** Uses Docker as part of the automation
    workflow.

## Workflow

1.  Select a Jira story.
2.  Refine the story requirements with an LLM.
3.  Provide the refined task to an AI coding agent.
4.  Generate and apply code changes in the project repository.
5.  Create a Git branch and commit the changes.
6.  Push the branch and create a GitHub pull request.
7.  Update the Jira story with the relevant status and pull request
    information.
8.  Review the generated changes before accepting them.

## Technology Stack

-   **Language:** Python
-   **User interface:** Streamlit
-   **Project management integration:** Jira REST API
-   **AI/LLM providers:** ChatGPT, Grok, and Gemini
-   **Version control:** Git and GitHub
-   **Execution environment:** Docker

## Human Review

AI-generated code should be reviewed before it is merged. The workflow
includes human review so developers can check the changes, request
corrections, or decide whether the pull request is ready to be merged.

## Configuration and Security

Configure the required Jira, LLM-provider, and GitHub credentials in the
project's approved configuration or environment setup. Do not commit API
keys, access tokens, passwords, or other secrets to the repository.

## Project Status

This project automates key steps in a Jira-to-GitHub development
workflow. Exact setup commands, required environment variables, and
provider configuration depend on the repository implementation.
