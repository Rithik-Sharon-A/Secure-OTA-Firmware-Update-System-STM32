# Workflow

## Where things go
Each phase folder under `phases/` has:
- `README.md` - goal, exit criteria (tick boxes), progress log
- `notes/` - study notes as `.md` files
- `code/` - source files for that phase
- `images/` - screenshots, logic-analyser captures, diagrams

A phase starts when the previous phase's exit criteria are ticked. Update the status table in the root `README.md` when a phase changes.

## Git habits
- Commit at the end of each session.
- Commit messages: `P1: short description` (P1 = phase 1), e.g. `P1: add UART theory notes`.
- Do not commit build output (`Debug/`, `*.o`, `*.elf`) or the ST manual PDFs.
- Claim on the resume only what is ticked and tested.
