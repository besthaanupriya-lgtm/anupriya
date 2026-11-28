# CivicConnect — Urban Issue Reporting & Resolution App

## Overview
CivicConnect is a responsive community portal prototype for reporting neighbourhood issues and following their status.

## Problem statement
Residents need a simple way to describe civic problems and see whether reports are open, being addressed or resolved.

## Goals
- Make issue reporting simple.
- Organise reports by category, priority and location.
- Make status changes visible.
- Provide basic search and reporting tools.

## Features implemented
- Report form with required-field validation
- Categories: roads, street lights, water, waste, drainage, public safety and other
- Low, Medium and High priority
- Open, In Progress and Resolved workflow
- Search by report text and location
- Category and status filters
- Dashboard counts
- Sample report loader
- Delete action with confirmation
- CSV export
- Browser localStorage persistence

## Workflow
Citizen enters issue → form validates details → report appears in tracker → status advances → summary counts update → reports can be exported.

## Technology
HTML5, CSS3, vanilla JavaScript, localStorage and browser Blob API.

## Run
Open `index.html` in a modern browser. No installation is needed.

## Current scope and limitations
Data is saved only in the current browser profile. There is no login, server API, shared database, photo upload or municipal authority integration. Do not submit sensitive personal data.

## Future enhancements
- Add secure citizen and administrator accounts.
- Build REST APIs and a database.
- Add validated photo attachments.
- Add assignment, comments and notifications.
- Add audit logs and role-based access.
- Integrate only with authorised municipal systems.
