# DriveAware — Driver Monitoring & Alert System

## Overview
DriveAware is a responsive dashboard prototype exploring how a driver monitoring interface could present attention, fatigue indicators and safety events.

## Problem statement
Driver fatigue and distraction may reduce driving attention. A monitoring solution can analyse observable indicators and provide timely warnings, subject to careful validation.

## Goals
- Present driver attention information clearly.
- Demonstrate different safety-event states.
- Record and review session events.
- Explain the proposed computer-vision workflow.

## Features implemented
- Responsive monitoring console
- Attention score and fatigue indicator
- Focused, drowsy and distracted demo controls
- Adjustable attention warning threshold
- Alert and distraction counters
- Timestamped event history
- Session timer and reset control
- Safety disclaimer and camera placeholder

## Workflow (proposed)
Camera frames → face/eye landmark detection → eye-state and head-pose features → temporal risk estimation → driver warning → event log.

## Technology
HTML5, CSS3 and vanilla JavaScript.

## Run
Open `index.html` in a modern browser. No installation is needed.

## Current scope and limitations
All values are simulated. This version does not access a webcam, detect a real person, run a trained ML/CV model, or provide real alerts. It is not a medical or automotive safety device.

## Future enhancements
- Integrate a consent-based camera pipeline.
- Evaluate a suitable face/eye landmark model.
- Calibrate fatigue indicators using validated datasets.
- Add accessible alerts and secure event storage.
- Conduct usability, privacy and safety testing before any real-world use.
