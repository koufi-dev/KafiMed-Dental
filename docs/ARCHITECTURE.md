# Architecture Notes

## Purpose

This document records the architecture of KafiMed Dental. Keep it aligned with the actual codebase. Do not describe proposed components as implemented until they exist and have been reviewed.

## Application shape

The product is planned as a Windows desktop application using Electron.

At a high level, keep responsibilities separated:

1. **Renderer:** user interface and presentation.
2. **Preload bridge:** a narrow, explicitly exposed API between renderer and main process.
3. **Main process:** privileged desktop capabilities and application lifecycle.
4. **Local data layer:** data needed for offline operation.
5. **Remote service:** authenticated synchronization and shared clinic data.

## Security principles

- Keep Electron context isolation enabled.
- Keep Node integration disabled in renderer processes.
- Expose only the minimum required APIs through preload.
- Validate and authorize privileged operations in the main process.
- Never put service-role keys or other privileged secrets in renderer code.
- Treat all renderer input and remote data as untrusted.
- Keep patient data out of logs, screenshots, public issues, and public repositories.

## Data and synchronization

The intended product needs local operation during connectivity interruptions and shared updates across authorized clinic users.

Before implementation is considered reliable, document:

- Local database choice and schema versioning.
- Remote database schema and access-control policies.
- Authentication and clinic/user membership model.
- Unique identifiers and timestamps.
- Retry behavior and idempotency.
- Conflict detection and resolution.
- Deletion handling and audit requirements.
- Backup, restore, and recovery procedures.

Do not assume that a simple updatedAt field alone is sufficient to prevent data loss or resolve concurrent edits.

## Proposed data flow

1. A user performs an authorized action in the interface.
2. The application validates the input.
3. The local persistence layer stores the change when offline-first behavior is supported.
4. A synchronization process attempts to deliver pending changes when connectivity is available.
5. The remote service validates identity, permissions, and data constraints.
6. The client reconciles confirmed changes and any conflicts.
7. The interface reflects the resulting state.

This is a conceptual flow. Replace it with the actual implementation as the architecture becomes concrete.

## Architecture decision records

For significant choices, record:

- Context and problem
- Options considered
- Decision
- Trade-offs
- Security and data-integrity implications
- Date and implementation status

## Current status

Initial architecture framework. Confirm each section against the current code before treating it as an implementation description.
