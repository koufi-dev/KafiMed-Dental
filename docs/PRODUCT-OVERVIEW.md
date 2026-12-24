# Product Overview

## Summary

KafiMed Dental is a Windows desktop application in development for managing routine operations in dental clinics.

The product is intended to bring patient records, treatment information, appointments, payments, and inventory into a consistent workflow.

## Intended users

- Dentist / clinic owner
- Receptionist or other authorized clinic staff

## Product goals

- Make common clinic workflows quick and understandable.
- Keep patient and clinic information organized.
- Support role-based access for clinic staff.
- Remain useful during temporary internet interruptions.
- Synchronize data carefully when connectivity returns.
- Reduce the risk of accidental data loss.

## Initial functional areas

| Area | Intended capability |
|---|---|
| Patients | Patient profiles and treatment history |
| Appointments | Scheduling and daily planning |
| Treatments | Record treatments and related details |
| Payments | Track payments and outstanding balances |
| Finance | Daily and monthly financial summaries |
| Inventory | Track supplies and stock |
| Users | Administrator and receptionist permissions |

## Non-functional priorities

- Data integrity and recoverability
- Privacy and access control
- Responsive daily workflows
- Maintainable code and clear module boundaries
- Localization in French and English
- Offline-aware behavior

## Offline and synchronization expectations

The application is intended to support local work during internet interruptions and synchronize changes when connectivity returns.

The exact local storage strategy, synchronization protocol, conflict policy, and backup mechanism must be documented and tested before being described as production-ready.

## Scope boundaries

This document describes product direction, not a guarantee that every listed capability is already implemented. Update feature status as implementation and testing progress.

## Status vocabulary

- **Planned:** not implemented yet.
- **In progress:** implementation has started.
- **Implemented:** code exists.
- **Tested:** behavior has been verified against documented cases.
- **Production-ready:** security, recovery, and operational requirements have been reviewed.
