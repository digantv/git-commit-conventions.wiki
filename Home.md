# Conventional Commits

## Introduction

* Conventional Commits is a specification for writing standardized commit messages. It aims to create a clear and consistent commit history, making it easier to understand and manage project changes.

## Why Conventional Commits?

1. Semantic Versioning: Enables automatic versioning based on commit messages.
2. Automated Release Notes: Simplifies the generation of release notes.
3. Standardization: Provides a consistent structure for commit messages.

## Structure Of Conventional Commit

###<type>(<optional-scope>): <description

[optional-body]

[optional-footer]

## Components

* Type: Describes the purpose of the commit (e.g., feat, fix, chore).
* Scope (optional): Specifies the module or area affected by the commit.
* Description: A brief and concise summary of the change.
* Body (optional): Provides additional details about the change.
* Footer (optional): Contains metadata or references (e.g., issue tracker IDs).

## Types Of Commits

* feat: A new feature for the user.
* fix: A bug fix for the user.
* docs: Documentation changes.
* style: Code style changes.
* test: Adding or modifying tests.
* chore: Routine tasks, maintenance, or tooling changes.

## Example 

feat(user): add profile picture upload functionality

- Users can now upload a profile picture.
- Improved user experience.
- Resolves #123.