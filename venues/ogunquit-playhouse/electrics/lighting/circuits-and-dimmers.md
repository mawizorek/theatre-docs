---
id: oph-circuits
title: Circuits and dimmers
type: reference
status: public
revised: 2026-08
summary: >-
  The rack schedule: every soca run out of the three dimmer racks and the two ML
  panels, what it is called, and where it lands.
binder:
  - binder-oph
related:
  - oph-dimmer-runs
data:
  schedule:
    file: circuits-and-dimmers.tsv
---

# Circuits and dimmers

This is the reference you trace backwards from a dead fixture. Find the circuit
number, read the rack letter, and the colour column tells you which loom to
follow in the rack itself.

## Reading it

**The rack rows are section breaks, not records.** `RACK 1`, `ML PANEL 2` and
so on divide the sheet; everything under one belongs to it until the next.

The table is wider than a phone screen. Swipe it sideways rather than turning
the phone.

!!! warning "Blanks mean unknown, not empty"

    A blank destination is a run nobody has traced, not a run that goes
    nowhere. `No Soca` in the notes column is different and does mean what it
    says: the dimmer exists in the rack with no soca run out of it.

!!! data "schedule"
