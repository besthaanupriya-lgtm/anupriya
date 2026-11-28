# Anupriya | Application Portfolio

This repository contains two separate, responsive web application prototypes built with HTML, CSS and vanilla JavaScript.

## Applications

### 1. DriveAware — Driver Monitoring & Alert System
**Folder:** `driver-monitoring-alert-system/`

**Problem:** Driver fatigue and distraction can contribute to road incidents. A monitoring system can help identify risk indicators and alert the driver.

**Proposed solution:** A driver-safety console that presents attention and fatigue indicators, tracks events, and demonstrates a monitoring workflow.

**Implemented in this prototype**
- Responsive driver monitoring dashboard
- Attention score and fatigue status display
- Focused, drowsy and distracted simulation scenarios
- Configurable attention threshold
- Alert and distraction counters
- Timestamped session event history
- Monitoring workflow explanation
- Clear safety and privacy notices

**Proposed production architecture**
1. Camera input with explicit consent.
2. Face and eye landmark detection.
3. Eye-closure and head-pose feature extraction.
4. Temporal risk estimation with calibrated thresholds.
5. Visual/audio warning and event logging.

**Important limitation:** The committed version is a front-end simulation. It does not access a camera, run a machine-learning model, detect real drowsiness, or provide safety-critical alerts. A production implementation requires a validated computer-vision model, suitable datasets, device testing, privacy controls and safety evaluation.

### 2. CivicConnect — Urban Issue Reporting & Resolution App
**Folder:** `urban-issue-reporting-app/`

**Problem:** Residents may find it difficult to report neighbourhood problems and understand whether they are being addressed.

**Proposed solution:** A simple civic issue portal for creating reports and tracking their status.

**Implemented in this prototype**
- Issue submission with title, category, priority, location and description
- Required-field validation
- Community report list
- Open, In Progress and Resolved status workflow
- Search by title, location and description
- Status and category filters
- Dashboard summary counts
- Sample data for demonstration
- Delete report action
- CSV export
- Browser localStorage persistence

**Proposed production architecture**
1. Citizen and administrator authentication.
2. REST API for issue submission and updates.
3. Relational database for reports and users.
4. Image upload with file validation.
5. Assignment and status notifications.
6. Admin analytics and audit trail.
7. Integration with authorised municipal workflows.

**Important limitation:** The committed version stores reports only in the current browser. It has no server, shared database, login, real municipal connection or cross-device synchronisation.

## Technology stack
- HTML5 for semantic structure
- CSS3 for responsive layouts and visual design
- Vanilla JavaScript for application logic and interactions
- Browser localStorage for CivicConnect demo persistence
- Browser Blob API for CSV export

## Run locally
1. Download or clone this repository.
2. Open either project folder.
3. Open its `index.html` file in a modern browser.
4. No build tools or package installation are required.

## Suggested next engineering milestones
- Add automated tests and accessibility checks.
- Build backend APIs and database schemas.
- Add authentication and role-based permissions where required.
- Add secure deployment and environment configuration.
- Validate all real-world integrations before production use.

## Portfolio honesty
These are original portfolio prototypes created from the project titles. The current implementations and their limitations are documented above; proposed production capabilities should not be described as already implemented.
