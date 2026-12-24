# Development Roadmap

This roadmap describes work areas and sequencing. It is not a claim that these features are complete.

## Phase 1 — Foundation

- [ ] Confirm application requirements with clinic users.
- [ ] Establish repository structure and development workflow.
- [ ] Document Electron security configuration.
- [ ] Define database entities and relationships.
- [ ] Define authentication and clinic membership.
- [ ] Establish backup and recovery requirements.

## Phase 2 — Core clinic workflows

- [ ] Patient records
- [ ] Treatment history
- [ ] Appointment scheduling
- [ ] Payment recording
- [ ] Inventory tracking
- [ ] Administrator and receptionist permissions

## Phase 3 — Reliability

- [ ] Define local persistence strategy.
- [ ] Implement offline behavior for agreed workflows.
- [ ] Define synchronization queue and retry behavior.
- [ ] Define conflict detection and resolution.
- [ ] Test interrupted connections and concurrent updates.
- [ ] Test backup and restore procedures.

## Phase 4 — Product quality

- [ ] French and English localization.
- [ ] Accessibility and usability review.
- [ ] Automated tests for critical workflows.
- [ ] Error reporting without exposing sensitive data.
- [ ] Packaging and update strategy for Windows.
- [ ] Pilot feedback and iteration.

## Definition of done

A feature is not complete merely because its interface exists. For critical workflows, completion should include:

- Validated requirements
- Correct persistence behavior
- Permission checks
- Error and offline-state handling
- Relevant automated or manual tests
- Updated documentation

## Status updates

Update this roadmap as implementation changes. Move items only when there is evidence from the code and tests.
