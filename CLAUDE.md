# CLAUDE.md

This file provides guidance for AI assistants (Claude Code and similar tools) working with this repository.

## Repository Status

This repository is freshly initialized and currently empty. It contains no source code, dependencies, or configuration files yet. The structure will evolve as the project develops.

## Git Configuration

- **Remote:** `http://local_proxy@127.0.0.1:29335/git/imv75/ivan`
- **Default branch:** `master`
- **Feature branches:** Follow the pattern `claude/<description>-<session-id>`

## Branch Workflow

- Develop on feature branches, never directly on `master`
- Branch naming: `claude/<short-description>-<session-id>`
- Push with: `git push -u origin <branch-name>`
- Always use descriptive commit messages

## Development Setup

> No stack has been chosen yet. Update this section once a language/framework is selected.

When a stack is established, document here:
- Language and runtime version requirements
- Package manager and install command
- How to start a development server
- Environment variables / `.env` setup

## Running Tests

> No test framework is configured yet. Update this section once tests are added.

Document here:
- Test runner command
- How to run a single test file
- How to run tests in watch mode
- Coverage report command

## Linting and Formatting

> No linting or formatting tools are configured yet. Update this section once tooling is added.

Document here:
- Lint command
- Format/autofix command
- Whether formatting is enforced in CI

## Build and CI/CD

> No build process or CI/CD pipeline is configured yet.

Document here:
- Build command
- CI platform used (GitHub Actions, etc.)
- How to trigger a deploy

## Project Conventions

Once code is added, document key conventions here, such as:
- Directory layout and what belongs where
- Naming conventions (files, variables, functions, types)
- How to add a new feature (e.g., create a route, model, component)
- Error handling patterns
- Logging approach

## Key Files (to be updated)

| File/Directory | Purpose |
|---|---|
| *(none yet)* | *(add entries as the project grows)* |

## Notes for AI Assistants

- This repo is empty — do not assume any framework, language, or pattern is in use
- Before writing code, confirm the intended stack with the user if unclear
- Keep this `CLAUDE.md` up to date as the project evolves
- Prefer editing existing files over creating new ones
- Do not add unnecessary complexity; match the simplicity of the current state
