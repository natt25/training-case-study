<div align="center">

# Training Management System
### Case Study — Internal Web System for a Health, Safety & Environment Program

![Node.js](https://img.shields.io/badge/Node.js-Express-339933?logo=node.js&logoColor=white)
![EJS](https://img.shields.io/badge/Views-EJS-B4CA65?logo=ejs&logoColor=white)
![SQL Server](https://img.shields.io/badge/Database-SQL%20Server-CC2927?logo=microsoftsqlserver&logoColor=white)
![Auth](https://img.shields.io/badge/Auth-Session%20%2B%20bcrypt-000000)
![Status](https://img.shields.io/badge/Status-In%20Production-0f8a5f)

An internal system that centralizes an annual employee training program — planning, attendance, grading, and compliance-driven rescheduling — for a department responsible for occupational health, safety, and environmental training.

</div>

---

## Key results

<!-- TODO: replace with your own figures before publishing — see note at the end of this document -->

| | | |
|:---:|:---:|:---:|
| **[X]** | **[X]** | **[X]** |
| employees / training records managed per annual program cycle | manual tracking files replaced by a single system | roles with distinct, enforced access levels |

## Summary

Designed and built end to end, as the sole developer, this system centralizes the annual training program for a health, safety, and environmental compliance department: training catalog and categories, monthly session planning, attendance and grading, and — its most distinctive feature — a rescheduling tool that automatically recommends how to regroup employees who missed or failed a session, based on their job role's training requirements and what they still owe. It is in active, exclusively internal (intranet) production use.

## The problem

The department runs a structured annual training program tied to job-role requirements: each role is required to complete a defined set of trainings, tracked by category, with a passing grade threshold. Before this system, planning, attendance, and grading were tracked manually, with no structured way to determine — when a session was cancelled or an employee missed one — which employees still needed which training, or how to regroup them efficiently into new sessions without re-running the entire annual plan.

## At a glance

| | |
|---|---|
| **Role** | Full Stack Developer — sole developer (database design, backend, and server-rendered frontend) |
| **What it does** | Training catalog management, session planning, attendance/grading, rescheduling recommendations, and compliance reporting |
| **Stack** | Node.js (Express) · EJS (server-rendered views) · Microsoft SQL Server · session-based authentication with bcrypt |
| **Build** | Designed and implemented end to end, from database schema to production deployment |
| **Status** | In active, internal-only (intranet) production use |

## Before / After

| Before | After |
|---|---|
| Training planning, attendance, and grading tracked manually, with no single system of record | One centralized system covering the full annual training cycle |
| No structured way to know which employees still needed which training after a missed or cancelled session | An automated recommendation engine surfaces exactly who still needs what, grouped by shared requirement |
| Rescheduling required manually re-checking each employee's role and training history | Regrouping is computed automatically and ranked by group size, to minimize the number of new sessions needed |
| Undifferentiated or informal access to training records | Three enforced role levels: full management, session-scoped trainer access, and read-only |
| Compliance reporting assembled by hand | Built-in PDF / Excel export by module |

## What I had to solve

### Rescheduling as a set-coverage problem, not a lookup

When a session is cancelled or an employee doesn't pass, someone has to work out which training each affected employee still owes — based on their specific job role's requirements — and how to regroup them into new sessions as efficiently as possible. I built a recommendation engine that takes a bulk list of employee IDs, cross-references each employee's role against the role-to-training requirement mapping, excludes anything they've already passed (attended, with a recorded passing grade), and then groups the remaining obligations by training topic — ranking groups by how many affected employees share that same requirement, so the sessions that resolve the most people's outstanding training are surfaced first. This turns a manual, error-prone cross-referencing task into a single bulk lookup.

### Access control scoped to actual assignment, not just role

A read-only role was straightforward, but the trainer role (*capacitador*) needed a stricter rule than "logged in as a trainer": a trainer can register attendance and grades only for sessions they are specifically assigned to, not any session in the system. This required middleware that checks session-level assignment, not just the user's role, on every relevant request.

## Results

| Result | What changed | Context |
|---|---|---|
| **Centralized program tracking** | A single system of record for the full annual training cycle | Previously split across manual tracking methods |
| **Automated rescheduling** | Recommendation engine replaces manual role-by-role cross-referencing | Groups outstanding requirements by shared training need, ranked by group size |
| **Scoped access control** | Three enforced roles, with trainer access scoped to assigned sessions only | Prevents a trainer from registering attendance/grades outside their own sessions |
| **Faster compliance reporting** | Built-in PDF / Excel export per module | Replaces manually assembled reports |

## What I built

1. **Training catalog and category management** — defining trainings, their categories, duration, and which job roles require them.
2. **Monthly session planning** — scheduling sessions against the annual plan, by training and month.
3. **Attendance and grading** — recording attendance and a 0–20 grade per employee per session, with a defined passing threshold.
4. **Rescheduling recommendation engine** — bulk employee lookup that identifies outstanding training obligations by role and groups them for efficient regrouping (described above).
5. **Role-scoped access control** — full management, session-scoped trainer access, and read-only, enforced at the middleware level.
6. **Reporting** — PDF / Excel export across relevant modules for compliance and management visibility.

## Architecture

![Architecture diagram](architecture-diagram.svg)

An editable source file is included as [`architecture-diagram.drawio`](architecture-diagram.drawio) (opens in [diagrams.net](https://app.diagrams.net)).

Evidence (e.g. signed attendance sheets) referenced by the system is stored externally; the application persists only the file path, not the files themselves. The diagram above is a generic, high-level view — no real schema, infrastructure, or credential details are shown.

## Tech stack

| Technology | Why |
|---|---|
| **Node.js / Express** | Lightweight routing layer, consistent with the rest of the organization's internal tooling |
| **EJS** | Server-rendered views — appropriate for an internal, form-heavy intranet tool with no need for a client-side SPA |
| **Microsoft SQL Server** | Matched the organization's existing database infrastructure |
| **Session-based auth + bcrypt** | Simple, well-understood authentication model suited to a trusted internal network, with properly hashed credentials |

## Disclosure

This system was built for a private organization whose name, industry, and internal data are withheld at its request. This document describes the system's design, my individual contribution as sole developer, and its functional outcomes, without identifying the organization, its sector, or any of its data.

---

**Note to self before publishing:** the "Key results" row above has placeholders — fill in real figures (e.g., number of employees/roles covered, number of trainings tracked per year, sessions per month) before this goes on GitHub. Don't publish a number that isn't accurate.
