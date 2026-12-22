# Roadmap 2027–2028

Target: portfolio ready for PhD applications due **December 2028** (Fall 2029 start).
Phases follow `docs/templates/phase-plan.md`. Dates are a first draft.

## Phase 0: Set up (2026-12 → 2027-01)
**Goal:** the system exists, so logging is a habit before the big build.
- [ ] Repo created and pushed to GitHub (private until ready)
- [ ] First monthly log written (`log/2026-12.md`)
- [ ] Clear with manager what can be shown about the work project

## Phase 1: Design the encoder study (2027-02 → 2027-04)
**Goal:** test plan, rig design and bill of materials done; ROS 2 basics working.
- [ ] Decision records: CAD ownership (own design vs. kit chassis), MCU, ground-truth method
- [ ] Test plan: paths, surfaces, number of runs, metrics
- [ ] Rig CAD v1 + BOM (4 encoder types, motor-shaft and wheel-shaft mounts)
- [ ] ROS 2 differential-drive basics in simulation

## Phase 2: Build the rig (2027-05 → 2027-10)
**Goal:** a differential-drive robot logging several encoders on one wheel, time-synchronized.
- [ ] Mechanical + electrical build
- [ ] Timestamped multi-encoder capture into rosbag
- [ ] Ground truth working (LiDAR + AprilTags or ceiling camera)
- [ ] Failure reports for everything that breaks

## Phase 3: Run the study (2027-11 → 2028-05)
**Goal:** the results table filled in, with error bars.
- [ ] Runs on all paths and surfaces
- [ ] Drift, heading, velocity-noise and speed-control analysis
- [ ] Slip contribution separated out
- [ ] Optional: encoder + IMU fusion comparison
- [ ] Video + plots

## Phase 4: Curate (2028-06 → 2028-10)
**Goal:** every case study complete; site public.
- [ ] Fill all TBDs in case studies
- [ ] Work case study cleared and finalized
- [ ] Site live on GitHub Pages
- [ ] 2-page PDF version for applications

## Phase 5: Apply (2028-11 → 2028-12)
- [ ] Statement of purpose matches the flagship story
- [ ] Portfolio link and PDF in every application
