# Zero-Shot Robot Arm

**English** · [한국어](./README.ko.md) · [References](./references/README.md)

Can a multimodal agent operate a custom robot arm from camera views and a short description of its controls?

This project investigates how **relative and absolute motion commands affect task success and completion time**. We plan to run the same tasks through the GPT API and the Skydive GUI, then compare failure modes in simulation and on the physical arm.

> **Design stage** · This document describes the planned experiments. Control software and measured results are not yet available.

## Experimental design

Example instruction: “Put the red block in the blue box.” At each step, the agent observes camera images and the robot state, then selects its next action. Each zero-shot trial starts in a fresh session without task-specific demonstrations or fine-tuning.

| Control interface | Relative motion | Absolute position |
| --- | --- | --- |
| GPT API | Send an offset from the current position | Send a target in the robot base frame |
| Skydive GUI | Select a direction and step size | Enter target coordinates on screen |

We will compare relative and absolute commands within each interface first. If the underlying models or image processing pipelines differ, comparisons across interfaces will measure whole-system performance.

## Proposed architecture

```mermaid
flowchart LR
    O["Camera + robot state"] --> A["GPT API"]
    O --> B["Skydive GUI"]
    A --> C["Command validation"]
    B --> C
    C --> D["IK + motion controller"]
    D --> E["Simulation or physical arm"]
    E --> O
```

- **Hardware targets** · 3D-printed parts, a two-finger gripper, a 50 × 50 cm workspace and a 1 kg payload. Actual reach and payload capacity require separate measurements.
- **Control** · Both interfaces will use the same inverse kinematics solver and motion controller. The system will reject and log commands that exceed workspace or joint limits before execution.
- **Changes in arm geometry** · We will vary link lengths in simulation and test within the shared reachable workspace, with and without kinematic information supplied to the agent.

## Evaluation plan

Each task will use matched initial layouts across control conditions. The baseline protocol calls for 3 tasks × 4 conditions × 20 layouts, totaling 240 trials per environment.

| Task | Success criterion |
| --- | --- |
| Grasp and lift | Lift the object to the specified height and hold it for the required duration |
| Pick and place | Release the object and let it come to rest inside the target region |
| Sort by color | Place every object in its matching bin and wait until all objects are stationary |

Before testing, we will fix the lift height, hold duration, position tolerance, time limit and command budget. Timeouts and human interventions count as failures.

**Metrics** · We will report successes and attempts per task, success rates with 95% confidence intervals, placement error (mm), completion time (s), command counts and retries. We will review failed trials for incorrect object selection, unreachable targets, dropped objects and placement errors.

## Planned releases

- [ ] CAD files, print settings, bill of materials and assembly photos
- [ ] Simulation model and physical calibration procedure
- [ ] Shared controller, API tool definitions and GUI
- [ ] Model versions, prompts, initial layouts and trial logs
- [ ] Analysis code and videos of successful and failed trials
