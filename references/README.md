# References

[← Project](../README.md) · **English** · [한국어](./README.ko.md)

**At x = 100 mm, does “move right 20 mm” work as well as “move to x = 120 mm”?** If right is +X, both commands specify the same target. This project asks how the command format affects success and completion time through the GPT API and the Skydive GUI.

The numbers below come from the cited studies. **Experiment note** marks a proposal for this project. Tasks and observations differ across studies, so compare rates within each study.

| Research topic | Papers |
| --- | --- |
| [Relative and absolute commands](#relative-and-absolute-commands) | [Astranomy](#01-astranomy) · [UMI](#02-umi) · [Action space design](#03-action-space-design) · [OC-VLA](#04-oc-vla) |
| [API and GUI control](#api-and-gui-control) | [VIA](#05-via) · [Show-Harness](#06-show-harness) · [GUI and API](#07-gui-and-api) · [FAEA](#08-faea) |
| [Visual feedback and task time](#visual-feedback-and-task-time) | [PIVOT](#09-pivot) · [EASG](#10-easg) · [RoboDawn](#11-robodawn) · [Agent as Policy](#12-agent-as-policy) |
| [Arm geometry and hardware tests](#arm-geometry-and-hardware-tests) | [AnyBody](#13-anybody) · [EmbodiX](#14-embodix) · [Mirage](#15-mirage) · [SIMPLER](#16-simpler) |

## Relative and absolute commands

### 01. Astranomy

[Astranomy: An empirical study of GPT-6 Astra as a native robot policy](https://research.nvidia.com/labs/srl/projects/astranomy/)<br>
Jenai Xuning Yang et al. · CoRL 2026 · Late-Breaking Report · §2.2 · Fig. 6 · Fig. 10

GPT-6 Astra generated gripper targets directly from three camera views in a 30-task simulation study.<br>
Across 150 trials per condition, success was 72.7% for absolute targets, 66.0% for offsets from the previous target and 64.7% for offsets from the current observation.<br>
In a separate test, adding gripper and camera geometry to the base prompt raised direct-control success from 19.3% to 72.7%.<br>
**Experiment note** · Specify the reference point for each offset and give both command formats the same geometry information.

### 02. UMI

[Universal Manipulation Interface: In-The-Wild Robot Teaching Without In-The-Wild Robots](https://www.roboticsproceedings.org/rss20/p045.html)<br>
Cheng Chi et al. · RSS 2024 · [Fig. 6 · §V-A](https://arxiv.org/html/2402.10329v1)

A policy trained on human demonstrations expressed a whole predicted trajectory relative to the current gripper pose.<br>
On a physical cup-arrangement task, it succeeded in 20/20 trials, versus 16/20 for successive offsets and 5/20 for absolute poses.<br>
The authors suspected that calibration between the SLAM and robot base frames biased the absolute targets.<br>
**Experiment note** · Measure coordinate conversion error at several known points before hardware trials and report it alongside command performance.

### 03. Action space design

[Demystifying Action Space Design for Robotic Manipulation Policies](https://proceedings.mlr.press/v306/feng26ab.html)<br>
Yuchun Feng et al. · ICML 2026 · [Fig. 3 · Table 1](https://arxiv.org/html/2602.23408v1)

The authors compared learned policies that accumulate offsets step by step with policies that anchor a whole action sequence to its starting pose.<br>
The fixed anchor earned higher scores on all three single-arm AgileX tasks in this comparison.<br>
On cup pick-and-place, ACT scored 84.7 for anchored end-effector offsets and 66.8 for absolute targets. These progress scores include partial credit.<br>
**Experiment note** · Keep the number of motions executed before the next camera observation equal across conditions.

### 04. OC-VLA

[Grounding Actions in Camera Space: Observation-Centric Vision-Language-Action Policy](https://arxiv.org/abs/2508.13103)<br>
Tianyi Zhang et al. · AAAI 2026 · [Table II](https://arxiv.org/html/2508.13103v1)

OC-VLA used camera extrinsics to express gripper poses in the camera frame and trained a policy to predict motion in that frame.<br>
At novel viewpoints, mean success across 15 physical tasks was 54.0% with camera-frame targets and 41.3% with robot-base targets.<br>
Zero-shot evaluation here refers to camera viewpoints held out during training.<br>
**Experiment note** · Use the same robot-base XYZ axes for both offsets and absolute targets to keep viewpoint effects separate.

[↑ Back to list](#references)

## API and GUI control

### 05. VIA

[VIA: Visual Interface Agent for Robot Control](https://arxiv.org/abs/2607.11119v2)<br>
Hengyuan Hu et al. · arXiv 2026 · [Fig. 5 · Tables 1, 3, 8](https://arxiv.org/html/2607.11119v2)

The agent previews a target with a virtual gripper and can revise its pose before committing the robot to a move.<br>
With matched observations and controllers on six simulated tasks, Codex Sol 5.6 averaged 25.0% success with immediate execution and 73.3% with VIA.<br>
In a separate physical evaluation, Codex Astra 6 completed 24/25 trials across five tasks on a Stretch 4 mobile manipulator.<br>
**Experiment note** · Count GUI target edits separately from motions executed by the arm.

### 06. Show-Harness

[Show-Harness: Just a VLM Agent Can Play Robots](https://arxiv.org/abs/2609.10522)<br>
Yanzhe Chen et al. · arXiv 2026 · [§3.2 · Fig. 10](https://arxiv.org/html/2609.10522v1)

Show-Harness defined single-step motions relative to a reference view and translated them through a controller for each robot.<br>
On block and banana transfers to a plate, arbitrary symbols for the six directions worked nearly as well as descriptive names when their effects were explained.<br>
With the same symbols and no explanation, the agent succeeded in only 1/20 trials.<br>
**Experiment note** · Give GUI buttons and API commands equivalent descriptions of axis directions, distance units and step size.

### 07. GUI and API

[Computer-Use Agents Are Embodied Generalists](https://arxiv.org/abs/2611.09847)<br>
Pranjal Aggarwal & Sean Welleck · arXiv 2026 · [§3.2 · Table 2](https://arxiv.org/html/2611.09847v1)

The authors matched the model, inputs and available operations across a GUI and a text API for four navigation and segmentation benchmarks.<br>
On a 100-point scale, the gap was at most four points. The GUI led on two benchmarks and the API led on the other two.<br>
These software tasks covered navigation, video segmentation and 3D segmentation. Physical grasping remains untested in this comparison.<br>
**Experiment note** · If GPT API and Skydive use different models or image processing, prioritize relative versus absolute commands within each interface.

### 08. FAEA

[Demonstration-Free Robotic Control via LLM Agents](https://arxiv.org/abs/2601.20334v2)<br>
Brian Y. Tsui et al. · IROS 2026 · [§III-A · Table I](https://arxiv.org/html/2601.20334v2)

An agent read simulator API documentation, wrote Python code for absolute Cartesian targets and iteratively tested its solutions.<br>
Across 120 LIBERO tasks, the authors reported 84.9% success without demonstrations or a preset trial limit.<br>
The simulator exposed ground-truth object positions and gripper state directly to the agent.<br>
**Experiment note** · Reserve ground-truth object positions for scoring and log the observations the agent actually received.

[↑ Back to list](#references)

## Visual feedback and task time

### 09. PIVOT

[PIVOT: Iterative Visual Prompting Elicits Actionable Knowledge for VLMs](https://proceedings.mlr.press/v235/nasiriany24a.html)<br>
Soroush Nasiriany et al. · ICML 2024 · [Table 2 · Fig. 9](https://arxiv.org/html/2402.07872v1)

PIVOT drew candidate moves on the camera image and repeatedly sampled near the options a vision-language model selected.<br>
On the can-picking task, three iterations with three parallel queries reached the can in 100% of trials and grasped it in 67%.<br>
As the gripper approached the object, occlusion made action selection harder during grasp and lift.<br>
**Experiment note** · Separate failures to reach the object from losses of grip after contact when reviewing video.

### 10. EASG

[VLMs are Native Action Models: Unleashing the Manipulation Capabilities of VLMs with Explicit Action-Space Grounding](https://arxiv.org/abs/2610.12832)<br>
Jingkun Yi et al. · arXiv 2026 · [Fig. 2 · Table 8](https://arxiv.org/html/2610.12832v1)

EASG projected the tool-center axes onto the image and supplied a metric distance to the nearest visible surface along the approach direction.<br>
With both cues present, mean success reached 79.4% across six physical task variants.<br>
Removing either the visual frame or metric depth reduced mean success to 0% in that experiment.<br>
**Experiment note** · Match axis overlays and depth cues across interfaces and check for information visible on only one screen.

### 11. RoboDawn

[Transferring the Intelligence of VLMs to Robotic Control](https://arxiv.org/abs/2609.22966)<br>
Meng-Hao Guo et al. · arXiv 2026 · [§3.2 · Fig. 3](https://arxiv.org/html/2609.22966v1)

RoboDawn used the midpoint between the fingertips as its interaction point and defined translations and rotations along world axes.<br>
The authors varied the command budget on 42 simulated bimanual tasks in RoboDojo.<br>
With no demonstrations, increasing the budget from 60 to 240 commands raised success from 23.7% to 35.7%.<br>
**Experiment note** · Apply the same command cap to all four conditions and log both budget exhaustion and distance traveled.

### 12. Agent as Policy

[Agent as Policy for Robotic Manipulation](https://arxiv.org/abs/2609.12541v4)<br>
Mengzhao Jia et al. · arXiv 2026 · [§3.2 · Table 1](https://arxiv.org/html/2609.12541v4)

A coding agent queried overhead and wrist cameras, joint state and post-motion pose errors through a Python client.<br>
Given a target image, it built a six-block tower on a physical YAM arm in 9/10 trials.<br>
Successful runs averaged 28.2 minutes, with the slowest success taking 55.0 minutes.<br>
**Experiment note** · Report completion time on successful trials alongside the timeout rate over all attempts.

[↑ Back to list](#references)

## Arm geometry and hardware tests

### 13. AnyBody

[AnyBody: A Benchmark Suite for Cross-Embodiment Manipulation](https://arxiv.org/abs/2505.14986)<br>
Meenal Parakh et al. · arXiv 2025 · [Table 1 · Fig. 8](https://arxiv.org/html/2505.14986v1)

AnyBody tested reaching and pushing in simulation after resizing links, recombining parts or holding out entire robots.<br>
Policies trained across several robots performed well on unseen link lengths and widths of the three-joint Arm3.<br>
Those multi-robot policies recorded 0% success on the Arms-push test with the held-out WidowX.<br>
**Experiment note** · Limit conclusions about link length to variants with the same joint structure operating in their shared reachable workspace.

### 14. EmbodiX

[EmbodiX: Robot morphology bridges task intent and robot-native action for embodied intelligence](https://arxiv.org/abs/2612.07456v2)<br>
Yunpeng Wang et al. · arXiv 2026 · [§2.4 · Fig. 5e](https://arxiv.org/html/2612.07456v2)

EmbodiX trained an encoder to extract link and joint structure from robot description files such as URDF and supply it to the policy.<br>
In the morphology test, success fell from 17.5% with an accurate description to 6.7% with numerical perturbations of ±30%.<br>
The unconditioned baseline achieved 4.0%. These comparisons involve a learned encoder.<br>
**Experiment note** · Keep the true link lengths in the inverse kinematics solver and vary only the dimensions disclosed to the agent.

### 15. Mirage

[Mirage: Cross-Embodiment Zero-Shot Policy Transfer with Cross-Painting](https://roboticsproceedings.org/rss20/p069.html)<br>
Lawrence Yunliang Chen et al. · RSS 2024 · [Appendix A · Tables I, VIII](https://arxiv.org/html/2402.19249v3)

Mirage replaced the visible robot with the training arm in camera images and aligned gripper targets to transfer a Franka policy to a UR5.<br>
In a separate simulation study, sending offsets without waiting for completion performed worse than waiting for the robot to reach each absolute pose.<br>
The comparison changed both the action representation and the wait policy, so it cannot isolate their individual effects.<br>
**Experiment note** · Use identical motion-completion tests and observation timing for both command formats.

### 16. SIMPLER

[Evaluating Real-World Robot Manipulation Policies in Simulation](https://proceedings.mlr.press/v270/li25c.html)<br>
Xuanlin Li et al. · CoRL 2024 · PMLR 2025 · [Table I](https://arxiv.org/pdf/2405.05941#page=8)

SIMPLER matched simulated controller responses and camera views to hardware, then evaluated the same policies in both environments.<br>
With visual matching, the mean Pearson correlation between simulated and physical success rates was 0.924 across three Google Robot task groups with six policy checkpoints.<br>
Strong correlation can coexist with a gap in absolute success rates.<br>
**Experiment note** · Pair trials by initial layout, measure the success-rate gap and review failures on hardware after simulated successes.

[↑ Back to list](#references)
