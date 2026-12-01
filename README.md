# GitForge

**A Git-compatible version control system built from scratch with TypeScript and Node.js.**

GitForge is an independent implementation of Git's core version control functionality. It is designed to explore and implement Git's internal architecture, object storage, indexing, commit history, branching, merging, diff algorithms, packfiles, and remote communication protocols.

The project focuses on correctness, interoperability, modular architecture, type safety, security, and cross-platform compatibility.

---

## Table of Contents

- [Overview](#overview)
- [Project Status](#project-status)
- [Key Features](#key-features)
- [Technology Stack](#technology-stack)
- [Requirements](#requirements)
- [Installation](#installation)
- [Getting Started](#getting-started)
- [Command Reference](#command-reference)
- [Development](#development)
- [Project Architecture](#project-architecture)
- [Testing and Git Compatibility](#testing-and-git-compatibility)
- [Security](#security)
- [Known Limitations](#known-limitations)
- [Documentation](#documentation)
- [Contributing](#contributing)
- [License](#license)

---

## Overview

GitForge is a from-scratch implementation of a Git-compatible version control system using TypeScript and Node.js.

Unlike projects that wrap an existing Git implementation, GitForge aims to implement Git's internal mechanisms directly.

The project covers the fundamental concepts behind Git, including:

- Repository initialization and discovery.
- Git object storage and serialization.
- SHA-1 object hashing and zlib compression.
- Binary index and staging operations.
- Commit creation and history traversal.
- Branch and reference management.
- Three-way merging and conflict handling.
- Myers diff algorithm.
- Packfile generation and parsing.
- Delta compression.
- Remote repository communication.
- Advanced version control operations.
- Repository integrity and security checks.

Native Git is used as an interoperability reference during development and testing, not as the core implementation.

## Project Status

GitForge follows an eleven-phase development roadmap.

<text color="secondary" size="xs" weight="medium">REPORTED TEST RESULTS — NOT A FINAL RELEASE CERTIFICATION</text>

| Metric | Reported result |
|---|---:|
| Development phases | 11 |
| Tests passed | 384 |
| Tests reported | 430 |
| Tests not passing | 46 |
| Reported pass rate | 89.3% |
| TypeScript build | Reported successful |

**Current quality status:** Further verification is required before declaring the project fully complete or production-ready. All failing tests and outstanding implementation requirements must be resolved and independently verified.

The README and project status should be updated as new verification results become available.

---

## Key Features

### 1. Repository Management

- Initialize standard repositories.
- Initialize bare repositories.
- Discover existing repositories.
- Manage repository configuration.
- Validate repository structure.
- Handle initialization errors and rollback.

### 2. Git Object Database

- Blob objects for file contents.
- Tree objects for directory structures.
- Commit objects for project history.
- Tag objects for annotated tags.
- Git-compatible SHA-1 object hashing.
- Object serialization and parsing.
- Zlib compression and decompression.
- Loose object storage.
- Object integrity validation.

### 3. Index and Staging

- Git index binary format.
- Index entry parsing and serialization.
- File staging.
- Unstaging operations.
- Index checksum validation.
- Atomic index updates and locking.
- Staged file tracking.
- Status reporting.

### 4. Commit and History

- Commit creation.
- Author and committer metadata.
- Parent commit relationships.
- HEAD and reference management.
- Commit history traversal.
- Commit inspection.

### 5. Branching and Merging

- Branch creation and deletion.
- Branch listing.
- Branch switching.
- Detached HEAD support.
- Merge-base calculation.
- Fast-forward merging.
- Three-way merging.
- Merge conflict detection.
- Conflict resolution.

### 6. Diff Engine

- Myers shortest edit script algorithm.
- Line-level comparison.
- File-level comparison.
- Added and deleted line detection.
- Unified diff formatting.
- Working-tree and staged-change comparisons.

### 7. Packfiles and Delta Compression

- Git packfile parsing.
- Packfile generation.
- Object delta compression.
- OFS_DELTA and REF_DELTA support where implemented.
- Pack index generation and parsing.
- Packed object lookup.

### 8. Remote Operations

- Remote configuration.
- HTTP smart protocol client.
- Repository cloning.
- Fetching objects and references.
- Pushing objects and references.
- Pulling remote changes.
- Packfile transfer.

### 9. Advanced Operations

- Lightweight and annotated tags.
- Soft, mixed, and hard reset.
- Commit revert.
- Cherry-pick.
- Stash creation and restoration.
- Filesystem and object integrity checks.

### 10. Security and Reliability

- Input validation.
- Repository path validation.
- Path traversal protection.
- Symlink safety checks.
- TLS certificate validation.
- Network timeout and size limits.
- Atomic reference operations.
- Error handling and corruption detection.

Feature availability and exact Git compatibility depend on the implementation and its verified test coverage.

---

## Technology Stack

| Technology | Purpose |
|---|---|
| TypeScript | Main implementation language |
| Node.js | Runtime environment |
| Node.js Buffer | Binary data processing |
| Node.js Crypto | SHA-1 hashing and checksums |
| Node.js Zlib | Object and packfile compression |
| Node.js File System | Repository and object storage |
| Vitest | Unit and integration testing |
| GitHub Actions | Continuous integration |
| Native Git | Compatibility testing and verification |

The implementation is designed to use Node.js built-in APIs for Git internals rather than depending on an existing Git implementation.

---

## Requirements

Before installing GitForge, make sure the following tools are available:

- **Node.js:** Version 20 or later, subject to the version declared in `package.json`.
- **npm:** Compatible with the installed Node.js version.
- **Git:** Optional for native Git interoperability testing.

Check your installed versions:

```bash
node --version
npm --version
git --version
```

---

## Installation

Clone the repository:

```bash
git clone <repository-url>
```

Navigate into the project directory:

```bash
cd gitforge
```

Install dependencies:

```bash
npm install
```

Build the TypeScript project:

```bash
npm run build
```

Run the test suite:

```bash
npm run test
```

**Note:** Replace `<repository-url>` with the actual GitHub repository URL.

---

## Getting Started

The following examples demonstrate the intended GitForge CLI workflow. Confirm command availability and exact options using the current CLI help output before relying on them.

### 1. Initialize a Repository

Create a new repository:

```bash
gitforge init
```

Create a bare repository:

```bash
gitforge init --bare
```

### 2. Stage Changes

Stage an individual file:

```bash
gitforge add README.md
```

Stage all supported changes:

```bash
gitforge add .
```

### 3. Check Repository Status

```bash
gitforge status
```

### 4. Create a Commit

```bash
gitforge commit -m "Initial commit"
```

### 5. Manage Branches

List branches:

```bash
gitforge branch
```

Create a branch:

```bash
gitforge branch feature/new-feature
```

Switch branches:

```bash
gitforge switch feature/new-feature
```

### 6. Merge Branches

Merge a branch into the current branch:

```bash
gitforge merge feature/new-feature
```

Abort an active merge, if supported:

```bash
gitforge merge --abort
```

### 7. Compare Changes

Show working-tree changes:

```bash
gitforge diff
```

Show staged changes:

```bash
gitforge diff --cached
```

### 8. Work with Remote Repositories

Add a remote:

```bash
gitforge remote add origin <remote-url>
```

Fetch remote changes:

```bash
gitforge fetch origin
```

Push a branch:

```bash
gitforge push origin main
```

Pull remote changes:

```bash
gitforge pull origin
```

### 9. Advanced Operations

Create a tag:

```bash
gitforge tag v1.0.0
```

Create a stash:

```bash
gitforge stash
```

Apply a stash:

```bash
gitforge stash apply
```

Reset to a previous commit:

```bash
gitforge reset HEAD~1
```

Revert a commit:

```bash
gitforge revert <commit-hash>
```

Cherry-pick a commit:

```bash
gitforge cherry-pick <commit-hash>
```

**Important:** These examples describe the intended command interface. Some commands or options may have implementation-specific syntax or limitations. Use `gitforge --help` and the relevant command help to check the actual supported interface.

---

## Development

GitForge is designed for continued development, testing, and maintenance.

### Available Development Commands

```bash
# TypeScript type checking
npm run typecheck

# Run the test suite
npm run test

# Watch tests, if configured
npm run test:watch

# Generate test coverage, if configured
npm run test:coverage

# Compile TypeScript
npm run build

# Remove generated build output
npm run clean
```

Check `package.json` for the exact scripts configured in the current repository.

### Recommended Development Workflow

1. Create a dedicated feature branch.
2. Inspect the relevant architecture and existing tests.
3. Implement the change without breaking existing functionality.
4. Add unit and integration tests.
5. Run type checking.
6. Run the complete test suite.
7. Build the project.
8. Review the changes before committing.
9. Verify GitHub Actions results before merging.

---

## Project Architecture

GitForge is organized into separate modules to keep repository management, Git internals, CLI operations, and maintenance logic independent.

```text
gitforge/
│
├── src/
│   ├── cli/                 # Command-line interface
│   ├── objects/             # Blob, tree, commit and tag objects
│   ├── references/          # HEAD, branches and tag references
│   ├── branching/           # Branch and merge operations
│   ├── diff/                # Myers diff implementation
│   ├── remote/              # Remote transport and operations
│   ├── repository/          # Repository initialization and discovery
│   ├── utils/               # Shared utilities and validation
│   ├── config/              # Configuration management
│   ├── stash/               # Stash operations
│   ├── tags/                # Tag management
│   ├── reset/               # Reset operations
│   ├── revert/              # Revert operations
│   ├── cherrypick/          # Cherry-pick operations
│   └── maintenance/         # Repository integrity and maintenance
│
├── tests/
│   ├── unit/                # Unit tests
│   ├── integration/         # Integration tests
│   └── helpers/             # Shared testing utilities
│
├── docs/
│   ├── ARCHITECTURE.md      # Architecture documentation
│   └── SECURITY.md          # Security model
│
├── .github/
│   └── workflows/           # GitHub Actions workflows
│
├── package.json
├── tsconfig.json
└── README.md
```

This is a conceptual overview. The actual directory structure may contain additional modules and files.

---

## Development Roadmap

GitForge is organized into eleven development phases.

| Phase | Area |
|---|---|
| 1 | Repository Foundation |
| 2 | Git Object Database |
| 3 | Git Plumbing Commands |
| 4 | Index and Staging |
| 5 | Commit and History |
| 6 | Branching and Merging |
| 7 | Myers Diff Algorithm |
| 8 | Packfiles and Delta Compression |
| 9 | Remote Protocol |
| 10 | Advanced Git Operations |
| 11 | Production Hardening, Documentation and CI |

Each phase should be considered complete only after implementation, testing, regression verification, and documentation are finished.

---

## Testing and Git Compatibility

Testing is a core part of GitForge development.

The project uses multiple levels of verification:

### Unit Tests

Validate individual algorithms, classes, utilities, parsers, and data structures.

### Integration Tests

Validate interactions between repository storage, objects, references, index, commands, and other modules.

### Regression Tests

Ensure changes do not break previously implemented functionality.

### Native Git Compatibility

Compare GitForge behavior with native Git where applicable.

Examples include:

```bash
git cat-file -p <object-hash>
git rev-parse HEAD
git ls-tree HEAD
git log
git verify-pack -v <pack-index-file>
```

The goal is to verify that GitForge-generated data can be read by native Git and that GitForge can correctly read supported data created by native Git.

### Cross-Platform CI

GitHub Actions is configured to test supported platforms:

- Windows.
- Ubuntu.
- macOS.

A green CI result should be confirmed from an actual GitHub Actions run, not assumed from the existence of a workflow file.

---

## Design Principles

**Git Compatibility**

Implement Git-compatible object formats, references, and supported command behavior.

**Type Safety**

Use strict TypeScript and explicit data models.

**Modularity**

Keep object storage, repository management, CLI, diff, remote operations, and maintenance logic separated.

**Correctness**

Prioritize data integrity and correct Git behavior over superficial feature completeness.

**Testability**

Use unit, integration, regression, and interoperability tests.

**Security**

Validate input, protect repository boundaries, and avoid unsafe filesystem operations.

**Cross-Platform Support**

Maintain compatibility with Windows, Linux, and macOS.

**No Existing Git Implementation**

Implement GitForge's core Git internals directly rather than wrapping an existing Git implementation.

---

## Known Limitations

GitForge is an independent implementation and does not currently claim complete compatibility with every Git feature.

The following areas are documented as unsupported or requiring further verification:

- Signed commits and tags through GPG.
- SSH-based remote authentication.
- Native Git credential-helper integration.
- Git submodules.
- Git hooks execution.
- Rebasing.
- Git worktrees.
- Full compatibility with every Git protocol capability.
- Atomic working-tree updates in every failure scenario.
- Guaranteed safe concurrent operations on all network filesystems.

The actual support level should be checked against the current implementation and test results.

### Production Considerations

Before using GitForge with important repositories:

- Keep independent backups.
- Test operations on disposable repositories first.
- Verify remote authentication and transport behavior.
- Review known filesystem and concurrency limitations.
- Do not rely on unsupported Git features.
- Do not assume that a successful build alone establishes production readiness.

---

## Security

Security is an important part of GitForge's architecture.

The implementation aims to protect against:

- Path traversal.
- Invalid repository paths.
- Symlink-related filesystem attacks.
- Malformed object data.
- Corrupted packfiles.
- Unsafe reference updates.
- Network timeouts and oversized responses.
- Accidental exposure of credentials.

For more details, see:

[Security Documentation](docs/SECURITY.md)

To report a security issue, use the repository's private vulnerability reporting mechanism if configured. Avoid publishing sensitive exploit details in a public issue.

---

## Documentation

Additional project documentation:

- [Architecture](docs/ARCHITECTURE.md) — Internal architecture and module responsibilities.
- [Security](docs/SECURITY.md) — Security model and mitigations.
- [Audit Report](AUDIT_REPORT.md) — Project audit findings and verification status, if present.
- [Remediation Plan](REMEDIATION_PLAN.md) — Implementation fixes and outstanding work, if present.

Documentation links should be kept synchronized with the actual files in the repository.

---

## Contributing

Contributions, bug reports, and technical feedback are welcome.

Before submitting changes:

1. Review the existing architecture.
2. Follow established TypeScript conventions.
3. Add tests for new behavior.
4. Add regression tests for bug fixes.
5. Run the type checker.
6. Run the complete test suite.
7. Build the project.
8. Update relevant documentation.

Please include the following information in bug reports:

- GitForge version or commit SHA.
- Operating system.
- Node.js version.
- Steps to reproduce.
- Expected behavior.
- Actual behavior.
- Relevant error output.

---

## License

This project is licensed under the MIT License.

See the [LICENSE](LICENSE) file for details.

---

**GitForge — Understanding and implementing Git from the inside out.**
