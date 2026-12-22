<div align="center">
<img src="https://cdn.nedbot.org/icons/blue.png" width="112" alt="NedBot logo">

<h1>@TeamNedBot/template</h1>
<p><strong>Shared repository configuration and GitHub template for NedBot projects.</strong></p>

<p>
    <a href="https://discord.gg/pMQh2fdCV5"><img src="https://img.shields.io/badge/Discord-Join%20server-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord server"></a>
    <a href="https://github.com/TeamNedBot/template"><img src="https://img.shields.io/github/stars/TeamNedBot/template?style=for-the-badge&logo=github&label=Stars" alt="GitHub stars"></a>
    <a href="https://github.com/TeamNedBot/template/fork"><img src="https://img.shields.io/github/forks/TeamNedBot/template?style=for-the-badge&logo=github&label=Forks" alt="GitHub forks"></a>
</p>
<p>
    <a href="https://github.com/TeamNedBot/template/issues"><img src="https://img.shields.io/github/issues/TeamNedBot/template?style=flat-square&logo=github" alt="GitHub issues"></a>
    <a href="https://github.com/TeamNedBot/template/blob/master/LICENSE"><img src="https://img.shields.io/github/license/TeamNedBot/template?style=flat-square" alt="License"></a>
    <a href="https://github.com/TeamNedBot/template/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/TeamNedBot/template/ci.yml?branch=master&style=flat-square&logo=githubactions&label=CI" alt="CI status"></a>
    <a href="https://github.com/TeamNedBot/template/commits/master"><img src="https://img.shields.io/github/last-commit/TeamNedBot/template?style=flat-square&logo=git" alt="Last commit"></a>
</p>
</div>

---

## Overview

`template` provides the baseline configuration and repository conventions used across NedBot projects. Create new repositories from this template, then extend or override its defaults where the project requires additional tooling.

This repository is a template, not a runtime package or application. It intentionally contains no application source, entry point, or build output.

## Included defaults

- Node.js 22
- Copyable TypeScript project configuration with native Node.js ESM conventions (`NodeNext`)
- ESLint flat configuration
- Four-space indentation, single quotes and semicolons
- EditorConfig and LF line-ending rules
- npm configuration with exact dependency versions
- GitHub Actions baseline workflow
- VS Code extension recommendations

## Using this template

1. Create a repository using **Use this template**.
2. Update the package name, description, repository metadata and README.
3. Add the project's own source directories and dependencies.
4. Extend the ESLint and TypeScript configuration only where necessary.

Project-specific configuration should build on these defaults rather than replacing them wholesale. For example, a Next.js project can add its framework-specific ESLint rules and TypeScript options while retaining the shared conventions.

## TypeScript and modules

New projects should use TypeScript and ESM:

- Set `"type": "module"` in `package.json`.
- Use `module` and `moduleResolution` set to `NodeNext`.
- Use `import` and `export`.
- Include `.js` extensions in relative imports that will run as native Node.js ESM after compilation.

Tooling configuration may use `.mjs` when it needs to be explicitly ESM. A copyable project-level configuration is provided at `templates/tsconfig.json`. When creating a project from this template, move that file into the new repository root as `tsconfig.json`, then remove the `templates/` directory. The resulting project has one root `tsconfig.json` with all shared defaults included; adjust its paths and options for the project as needed.

## Customisation

Keep shared defaults in `template`. Add project-specific configuration in the consuming repository, and document any intentional deviation so projects remain consistent where possible.
