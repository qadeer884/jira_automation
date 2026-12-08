# Jira Automation – AI Development Automation Platform

A Python-based platform that connects Jira with AI coding agents to automate software development tasks, from Jira story refinement to GitHub pull request creation.

## Overview

This platform helps developers work on selected Jira stories using LLMs to refine requirements and coordinate AI-assisted code changes in project repositories.

It connects Jira, AI coding agents, Git, Docker, and GitHub to simplify development tasks while keeping human code review part of the process.

## Key Features

- **Jira Integration:** Select and manage Jira stories through the Jira REST API.
- **AI Story Refinement:** Use LLMs to clarify and improve task requirements.
- **AI Code Generation:** Coordinate coding agents to implement requested changes.
- **Git Automation:** Create branches, commit changes, and push code automatically.
- **GitHub Integration:** Generate pull requests for code review.
- **Jira Updates:** Add progress updates and pull request details to Jira.
- **Human Review:** Allow developers to review AI-generated changes before merging.
- **Docker Support:** Run the automation workflow in a Docker-based environment.

## Workflow

1. Select a Jira story.
2. Refine its requirements using an LLM.
3. Send the task to an AI coding agent.
4. Generate and apply code changes.
5. Create a Git branch and commit changes.
6. Push the branch and create a GitHub pull request.
7. Update Jira with progress and pull request details.
8. Review the generated code before merging.

## Technology Stack

- **Language:** Python
- **Frontend:** Streamlit
- **Project Management:** Jira REST API
- **AI Models:** ChatGPT, Grok, Gemini
- **Version Control:** Git, GitHub
- **Containerization:** Docker

## Human-in-the-Loop Review

AI-generated code is not merged automatically. Developers can inspect changes, request corrections, and approve the pull request before merging.
