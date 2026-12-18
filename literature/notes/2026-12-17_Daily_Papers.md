# 🤖 具身智能/机器人学术日报 (2026-12-17)

## 🏆 SOP 精选论文 (≥ 8 分)

### 1. Extending Behavior Foundation Models for Interaction-Aware Humanoid Control
- **SOP Score:** 22
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +20 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** humanoid, locomotion, whole-body control, sim-to-real
- **Zotero:** 待入库
- **Abstract:** Humanoid control requires accurate responses to diverse commands, coordinated whole-body motion, and robust generalization across environments. Behavior Foundation Models (BFMs) have recently emerged as a promising paradigm for achieving these capabilities. By decoupling behavior learning from task specifications, BFMs enable large-scale pretraining of general humanoid controllers that respond reliably to diverse behavioral specifications.
- 📄 [arXiv](https://arxiv.org/abs/2612.26057) | 📥 [PDF](https://arxiv.org/pdf/2612.26057.pdf)

---

### 2. Benchmarking and Advancing Physical Reasoning in Large Language Models Through Agents
- **SOP Score:** 19
- **SOP 评分证据:** Venue +10 | Institution +0 | Keywords +9 | Hardware +0 | Code +0 | cs.RO +0
- **Venue:** IROS
- **Keywords:** locomotion, manipulation, robot
- **Zotero:** 待入库
- **Abstract:** A robot that handles objects needs some working knowledge of how they behave, and most language systems were not built for that. We ask whether an off-the-shelf large language model (LLM), given the right scaffolding, can act as a physical reasoning engine for robotics without any specialized training.
- 📄 [arXiv](https://arxiv.org/abs/2612.25837) | 📥 [PDF](https://arxiv.org/pdf/2612.25837.pdf)

---

### 3. ADAPT-M: Adaptive Observation-Conditioned Priors for Multi-Task Robotic Manipulation
- **SOP Score:** 17
- **SOP 评分证据:** Venue +5 | Institution +0 | Keywords +10 | Hardware +0 | Code +0 | cs.RO +2
- **Venue:** AAAI
- **Keywords:** manipulation, VLA, reinforcement learning, robot
- **Zotero:** 待入库
- **Abstract:** Conditional variational autoencoder (CVAE) action heads enable single-pass continuous action generation, but have largely been replaced in recent vision-language-action (VLA) systems by diffusion, flow-matching, or discrete-token heads. ACT-style CVAE heads deploy a fixed, observation-independent latent prior, creating a train-inference mismatch. We propose ADAPT-M, a CVAE action head with an adaptive prior that predicts latent statistics from deployable observations.
- 📄 [arXiv](https://arxiv.org/abs/2612.25728) | 📥 [PDF](https://arxiv.org/pdf/2612.25728.pdf)

---

### 4. Leaping Beyond the Teacher via Reinforced On-Policy Distillation for Robotic Manipulation
- **SOP Score:** 17
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +15 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** robot learning, manipulation, VLA, reinforcement learning, robot
- **Zotero:** 待入库
- **Abstract:** In vision-language-action (VLA) post-training, reinforcement learning (RL) with sparse rewards can penalize valid intermediate actions in failed trajectories, slowing early convergence. On-policy distillation (OPD) provides dense teacher guidance but does not directly optimize task success and can constrain later improvements.
- 📄 [arXiv](https://arxiv.org/abs/2612.26675) | 📥 [PDF](https://arxiv.org/pdf/2612.26675.pdf)

---

### 5. TGS-Planner: Trajectory-Guided Surface Mapping and Planning for Ground Robot Navigation in Multi-Level Environments
- **SOP Score:** 17
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +12 | Hardware +0 | Code +3 | cs.RO +2
- **Keywords:** quadruped, robot navigation, terrain, robot
- **Zotero:** 待入库
- **Abstract:** Ground robots often perform tasks in multi-level buildings and on rough terrain. Sparse scans of stairs or turning landings can fragment traversable paths in the map. Moreover, simple height thresholds struggle to distinguish mapped steps from low obstacles and to detect unexpected gaps in the ground. We present TGS-Planner, a lightweight, trajectory-guided surface mapping and navigation framework for multi-level environments.
- 📄 [arXiv](https://arxiv.org/abs/2612.26670) | 📥 [PDF](https://arxiv.org/pdf/2612.26670.pdf)

---

### 6. DextraVerse: A Unified Platform for Tactile-Rich Bimanual Dexterous Manipulation
- **SOP Score:** 16
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +14 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** dexterous manipulation, manipulation, imitation learning, reinforcement learning
- **Zotero:** 待入库
- **Abstract:** Diverse hardware, sensing modalities, and learning algorithms offer complementary capabilities for dexterous manipulation, but fragmented implementations hinder their systematic investigation and integration. We present DextraVerse, a unified and versatile research platform that addresses this fragmentation through shared control and data interfaces connecting teleoperation, multimodal sensing, imitation learning (IL), reinforcement learning (RL), and execution in simulation and on real robots.
- 📄 [arXiv](https://arxiv.org/abs/2612.25982) | 📥 [PDF](https://arxiv.org/pdf/2612.25982.pdf)

---

### 7. World-Model-Based System Identification and Adaptive Humanoid Control
- **SOP Score:** 16
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +14 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** humanoid, sim-to-real, reinforcement learning, robot
- **Zotero:** 待入库
- **Abstract:** Efficient and reliable system identification is essential for bridging the sim-to-real gap and adapting robot policies to changing physical conditions. We present WMsysID, which leverages differentiable world models for system identification in both model-based and model-free reinforcement learning. By optimizing dynamics parameter inputs to minimize multi-step prediction errors on hardware rollouts, WMsysID enables gradient-based identification without requiring simulator evaluations.
- 📄 [arXiv](https://arxiv.org/abs/2612.25700) | 📥 [PDF](https://arxiv.org/pdf/2612.25700.pdf)

---

### 8. Correlation Is Not Agreement: Rethinking World Models as Robot Policy Evaluators
- **SOP Score:** 15
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +9 | Hardware +4 | Code +0 | cs.RO +2
- **Keywords:** robot policy, world model, robot
- **Zotero:** 待入库
- **Abstract:** Action-conditioned world models are increasingly used to evaluate robot policies without real rollouts, and recent systems report near-perfect correlation between imagined and real success rates. Yet prior work scores open-loop replay by video fidelity and closed-loop rollouts by aggregate correlation, leaving unclear whether individual verdicts agree with the real robot and which imagined rollouts can be trusted.
- 📄 [arXiv](https://arxiv.org/abs/2612.26425) | 📥 [PDF](https://arxiv.org/pdf/2612.26425.pdf)

---

### 9. EgoTrack: Learning Humanoid Loco-Manipulation from Human Egocentric Demonstrations
- **SOP Score:** 15
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +9 | Hardware +4 | Code +0 | cs.RO +2
- **Keywords:** humanoid, manipulation, robot
- **Zotero:** 待入库
- **Abstract:** We present EgoTrack, a two-stage framework for learning humanoid loco-manipulation from egocentric human demonstrations with limited teleoperation. A shared whole-body action space connects public videos, task demonstrations recorded without a robot, and teleoperated episodes. In public videos, we preserve the recorded viewpoint and replace the demonstrator's arms with robot arms that follow the retargeted motion.
- 📄 [arXiv](https://arxiv.org/abs/2612.25410) | 📥 [PDF](https://arxiv.org/pdf/2612.25410.pdf)

---

### 10. GigaBrain-R0: Recursive Self-Improvement-Empowered Online RL for Precise Robotic Manipulation
- **SOP Score:** 15
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +10 | Hardware +0 | Code +3 | cs.RO +2
- **Keywords:** manipulation, VLA, reinforcement learning, robot
- **Zotero:** 待入库
- **Abstract:** Precise robotic manipulation requires adapting learned skills to the poses, contacts, and execution errors encountered in deployment. We present GigaBrain-R0, a flexible and effective online reinforcement learning framework for precise robotic manipulation that supports both Human-in-the-Loop (HIL) and Agent-in-the-Loop (AIL), with AIL enabling Recursive Self-Improvement (RSI).
- 📄 [arXiv](https://arxiv.org/abs/2612.26856) | 📥 [PDF](https://arxiv.org/pdf/2612.26856.pdf)

---

### 11. Narcissus: Any-Video, Any-Robot Real-to-Sim for Sim-to-Real Agent Evolution
- **SOP Score:** 14
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +12 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** humanoid, sim-to-real, robot, embodied
- **Zotero:** 待入库
- **Abstract:** A visually convincing real-to-sim replay does not guarantee a controller will survive on physical hardware. For embodied agents, a digital twin pays off when it serves real-to-sim for sim-to-real--letting agents practice under realistic hardware quirks, deploy to the robot, and use real logs to refine the twin. We present Narcissus, an open-source framework for any-video, any-robot real-to-sim built for sim-to-real agent evolution.
- 📄 [arXiv](https://arxiv.org/abs/2612.26114) | 📥 [PDF](https://arxiv.org/pdf/2612.26114.pdf)

---

### 12. EffectVLA: Grounding Action Representations through Effect Prediction
- **SOP Score:** 13
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +11 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** dexterous manipulation, manipulation, VLA
- **Zotero:** 待入库
- **Abstract:** Recent vision-language-action (VLA) models leverage future prediction to enhance robotic manipulation. However, many existing approaches predict future observations from vision-language representations, leaving the relationship between actions and the resulting environmental changes largely implicit. We introduce EffectVLA, a framework that grounds action representations through action-conditioned effect prediction.
- 📄 [arXiv](https://arxiv.org/abs/2612.25986) | 📥 [PDF](https://arxiv.org/pdf/2612.25986.pdf)

---

### 13. FreeStrike: Learning Humanoid Badminton with Compatible Task Objectives
- **SOP Score:** 13
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +8 | Hardware +0 | Code +3 | cs.RO +2
- **Keywords:** humanoid, reinforcement learning
- **Zotero:** 待入库
- **Abstract:** Humanoid badminton couples whole-body balance, precise racket--shuttle contact, and control of the outgoing shuttle. We present FreeStrike, a reinforcement learning system that trains whole-body policies to satisfy these objectives jointly. Its balance reward admits a range of striking postures, and its approach reward scores the closest racket--shuttle encounter within a descending flight window.
- 📄 [arXiv](https://arxiv.org/abs/2612.26546) | 📥 [PDF](https://arxiv.org/pdf/2612.26546.pdf)

---

### 14. Web-VLA: Pretraining Generalist Vision-Language-Action Models on In-the-Wild Internet Videos
- **SOP Score:** 13
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +7 | Hardware +4 | Code +0 | cs.RO +2
- **Keywords:** manipulation, VLA, robot
- **Zotero:** 待入库
- **Abstract:** Generalist Vision-Language-Action (VLA) models remain bottlenecked by manipulation data scale and diversity: robot-aligned sources such as teleoperation, handheld interfaces, and curated egocentric recordings ease domain alignment but face high collection cost and limited scene coverage, whereas open Internet videos offer rich objects, scenes, and skills yet consist largely of uncontrolled third-person footage, challenging action supervision extraction and cross-viewpoint, cross-embodiment trans...
- 📄 [arXiv](https://arxiv.org/abs/2612.25745) | 📥 [PDF](https://arxiv.org/pdf/2612.25745.pdf)

---

### 15. TrustIntervene: Certified Interventions via World Modeling for Real-Robot Agentic Reinforcement Learning
- **SOP Score:** 12
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +10 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** manipulation, world model, reinforcement learning, robot
- **Zotero:** 待入库
- **Abstract:** Human-in-the-Loop reinforcement learning (HIL-RL) enables robots to learn precise manipulation in the real world, but its training relies on extensive interventions from human supervisors. Recent work introduces intervention agents that automate these interventions by replaying demonstrations or learning from human recovery experience. However, existing agents intervene open-loop, without anticipating the consequences of their corrections.
- 📄 [arXiv](https://arxiv.org/abs/2612.26920) | 📥 [PDF](https://arxiv.org/pdf/2612.26920.pdf)

---

### 16. DesignAgent: Efficient and Adaptive Search Framework for Robot Morphology Design
- **SOP Score:** 11
- **SOP 评分证据:** Venue +5 | Institution +0 | Keywords +4 | Hardware +0 | Code +0 | cs.RO +2
- **Venue:** AAAI
- **Keywords:** terrain, robot
- **Zotero:** 待入库
- **Abstract:** Designing high-performing artifacts under hard validity constraints and expensive evaluations remains challenging. LLM-based methods often spend substantial tokens on low-level design edits, whereas specialized optimizers typically require offline data collection and model training. We present DesignAgent, a model-agnostic agentic search framework that separates strategic reasoning from low-level design operations.
- 📄 [arXiv](https://arxiv.org/abs/2612.25718) | 📥 [PDF](https://arxiv.org/pdf/2612.25718.pdf)

---

### 17. HOI2ROI: Toward Reliable Indoor Humanoid Loco-Manipulation from Generated Human-Object Interaction
- **SOP Score:** 11
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +9 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** humanoid, manipulation, robot
- **Zotero:** 待入库
- **Abstract:** Teaching humanoids human-like whole-body interactions in everyday rooms is bottlenecked by data: robot teleoperation is costly to scale, and motion capture covers few objects and scenes. Two recent advances could lift this bottleneck. Generative human-object interaction (HOI) models synthesize diverse rearrangement motions in 3D scenes, and foundation trackers such as SONIC imitate unseen human motions on real humanoids. Together, they would turn any HOI generator into a zero-shot skill planner.
- 📄 [arXiv](https://arxiv.org/abs/2612.26246) | 📥 [PDF](https://arxiv.org/pdf/2612.26246.pdf)

---

### 18. Knowing Is Not Acting: When Better Representations Fail to Improve Robot Control
- **SOP Score:** 11
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +9 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** robot policy, manipulation, robot
- **Zotero:** 待入库
- **Abstract:** A robot policy can encode its arm pose more accurately yet fail more often when deployed from an unfamiliar starting configuration. We investigate this discrepancy in $\pi_{0.5}$ through paired closed-loop manipulation rollouts spanning auxiliary objectives, supervision interfaces, and adaptation regimes. Under low-rank adaptation, dense geometric supervision increases held-out arm-state probe $R^2$ from 0.698 to 0.727 and reduces position error from 8.21 to 7.
- 📄 [arXiv](https://arxiv.org/abs/2612.26909) | 📥 [PDF](https://arxiv.org/pdf/2612.26909.pdf)

---

### 19. Force Sensorless Learning-Based Adaptive Admittance Control for Cooperative Dual-Arm Manipulations
- **SOP Score:** 10
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +8 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** manipulation, reinforcement learning, robot, MuJoCo
- **Zotero:** 待入库
- **Abstract:** Physical human-robot interaction (pHRI) in dual-arm manipulation requires reliable force feedback and adaptive compliance. However, force and torque sensors increase hardware costs and usually are quite noisy in measurements, while fixed admittance parameters may not adapt to varying payloads and interaction forces. This paper proposes a learning-based adaptive admittance framework without force/torque measurements for cooperative manipulation tasks.
- 📄 [arXiv](https://arxiv.org/abs/2612.27036) | 📥 [PDF](https://arxiv.org/pdf/2612.27036.pdf)

---

### 20. LARO: Look-Ahead and Roll-Out with a Dual-Mode World-Action Model for Visual Navigation
- **SOP Score:** 10
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +8 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** quadruped, world model
- **Zotero:** 待入库
- **Abstract:** Image-goal visual navigation requires balancing fast reactive control with forward planning: end-to-end policies lack action verification, whereas generative world models incur high diffusion latency. We propose LARO (Look-Ahead and Roll-Out), a dual-mode world-action model that uses one latent world model to guide trajectory generation and evaluate candidates in real time.
- 📄 [arXiv](https://arxiv.org/abs/2612.26008) | 📥 [PDF](https://arxiv.org/pdf/2612.26008.pdf)

---

### 21. WAIM: Scaling Cross-Embodiment Manipulation with World Action Image Models
- **SOP Score:** 10
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +4 | Hardware +4 | Code +0 | cs.RO +2
- **Keywords:** manipulation, robot
- **Zotero:** 待入库
- **Abstract:** Learning from experience collected across embodiments can improve manipulation capabilities and reduce the need to demonstrate every skill on each platform. Video-based World Action Models (WAMs) pursue this goal through joint observation and action prediction, with action representations shaping both cross-robot knowledge sharing and the use of pretrained video priors. We present World Action Image Models (WAIM), which render end-effector poses and gripper states as action-image sequences.
- 📄 [arXiv](https://arxiv.org/abs/2612.26898) | 📥 [PDF](https://arxiv.org/pdf/2612.26898.pdf)

---

### 22. Can Astra Guide a VLA to Solve RoboMME? A Self-Evolving Harness for Memory-Dependent Manipulation
- **SOP Score:** 9
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +7 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** manipulation, VLA, robot
- **Zotero:** 待入库
- **Abstract:** Robot manipulation often requires information from past observations to guide current actions. We present a self-evolving harness that combines GPT-6 Astra with the official RoboMME GroundSG vision-language-action model (VLA) for memory-dependent manipulation. Astra reasons over task history to determine subgoals and delegates their execution to the VLA.
- 📄 [arXiv](https://arxiv.org/abs/2612.26742) | 📥 [PDF](https://arxiv.org/pdf/2612.26742.pdf)

---

### 23. Demonstration-Free VLA Adaptation by Inferring Actions from Task-Agnostic Probing
- **SOP Score:** 9
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +7 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** manipulation, VLA, robot
- **Zotero:** 待入库
- **Abstract:** Vision-language-action (VLA) policies degrade under different deployment configurations such as repositioned cameras or reoriented robot bases even when tasks remain unchanged. Adapting to new configurations often requires new demonstrations. Some demonstration-free methods instead train auxiliary predictors that adapt the policy's representations while leaving the task action expert unchanged.
- 📄 [arXiv](https://arxiv.org/abs/2612.25949) | 📥 [PDF](https://arxiv.org/pdf/2612.25949.pdf)

---

### 24. EventGate: Hand-Object Interaction-Weighted Event Gating for Proactive Robotic Assistance
- **SOP Score:** 9
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +7 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** manipulation, world model, robot
- **Zotero:** 待入库
- **Abstract:** Conventional request-driven human-robot interaction (HRI) relies on user-issued requests to initiate robotic assistance. During collaborative manipulation, task-directed human behavior provides visual cues about unexpressed assistance needs. In dynamic workspaces, background motion can obscure task-state transitions, and continuous semantic reasoning incurs computation outside task-relevant event windows.
- 📄 [arXiv](https://arxiv.org/abs/2612.26362) | 📥 [PDF](https://arxiv.org/pdf/2612.26362.pdf)

---

### 25. HandLoop: A Vision-in-the-Loop Trajectory World Model for 3D Hand Motion Reconstruction
- **SOP Score:** 9
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +9 | Hardware +0 | Code +0 | cs.RO +0
- **Keywords:** robot learning, world model, robot
- **Zotero:** 待入库
- **Abstract:** Reconstructing 3D hand motion from RGB videos is fundamental to turning human demonstrations into data for robot learning. While recent methods recover plausible hand shapes, they lack knowledge of how hands move, and thus misplace the hand under occlusion and depth ambiguity. Existing motion priors only restore poses after visual estimation; they neither revisit the image nor predict future motion.
- 📄 [arXiv](https://arxiv.org/abs/2612.27022) | 📥 [PDF](https://arxiv.org/pdf/2612.27022.pdf)

---

### 26. MooM: A Unified Multimodal Motion Engine for Heterogeneous Humanoids
- **SOP Score:** 9
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +7 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** humanoid, robot, MuJoCo
- **Zotero:** 待入库
- **Abstract:** Scaling humanoid control requires executable motion across diverse inputs and robot morphologies. Yet conventional pipelines first reconstruct or generate human motion and then retarget it to each robot, creating an information bottleneck that can compound errors across two inference stages. We present MooM, a unified motion engine whose Many-to-one, one-to-Many architecture maps monocular video, SMPL motion capture, text, and sparse keyframes into a shared space from which lightweight decoders...
- 📄 [arXiv](https://arxiv.org/abs/2612.26521) | 📥 [PDF](https://arxiv.org/pdf/2612.26521.pdf)

---

### 27. Rethinking High-Fidelity View Synthesis: Simple Homography Augmentation for Viewpoint-Robust VLAs
- **SOP Score:** 9
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +7 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** manipulation, VLA, robot
- **Zotero:** 待入库
- **Abstract:** Vision-Language-Action (VLA) models perform strongly across diverse language-conditioned manipulation tasks but remain sensitive to camera viewpoint changes. Recent 3D-aware augmentation methods address this challenge by generating observations from novel viewpoints through learned view synthesis or 3D reconstruction. However, generating these views is computationally expensive and requires additional pretrained models.
- 📄 [arXiv](https://arxiv.org/abs/2612.25825) | 📥 [PDF](https://arxiv.org/pdf/2612.25825.pdf)

---

### 28. Surviving the Delay Cliff in Continuous Control RL: When Smooth Open-Loop Smith Prediction Beats Recurrent Policies and Neural Filtering
- **SOP Score:** 9
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +9 | Hardware +0 | Code +0 | cs.RO +0
- **Keywords:** locomotion, reinforcement learning, MuJoCo
- **Zotero:** 待入库
- **Abstract:** Continuous-control reinforcement learning policies trained without latency can lose most of their return when actions are delayed. Across five MuJoCo locomotion benchmarks, vanilla PPO loses 91% of its return under out-of-distribution delays of three to five steps. Recurrent and action-buffer baselines either generalize poorly to longer delays or sacrifice nominal return. Lightly regularized neural Smith prediction performs well under clean delays but is sensitive to observation noise.
- 📄 [arXiv](https://arxiv.org/abs/2612.25689) | 📥 [PDF](https://arxiv.org/pdf/2612.25689.pdf)

---

### 29. TLS: Transitional Limit Surface Theory for Modeling Frictional Contact during Incipient Slip
- **SOP Score:** 9
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +7 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** manipulation, grasping, robot
- **Zotero:** 待入库
- **Abstract:** Robotic grasping and in-hand manipulation with compliant fingertips typically enter an incipient-slip regime before macro slip, where part of the contact sticks while the remainder slips. The classical limit surface (LS) bounds the admissible frictional wrenches before macro slip but does not specify the extent of partial slip at an interior wrench.
- 📄 [arXiv](https://arxiv.org/abs/2612.26550) | 📥 [PDF](https://arxiv.org/pdf/2612.26550.pdf)

---

### 30. Where Does Cluttered Manipulation Stand? A Six-Paradigm SOTA Audit on FetchBench++
- **SOP Score:** 9
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +4 | Hardware +0 | Code +3 | cs.RO +2
- **Keywords:** manipulation, MuJoCo
- **Zotero:** 待入库
- **Abstract:** How reliably can robots retrieve objects from cluttered shelves, drawers, and deep bins without collisions? We audit six manipulation paradigms on 52 FetchBench tasks in 74 runs, including 64 open-source runs on NVIDIA GeForce RTX 4090 GPUs and 10 local runs (five pairs) with computer-use agents powered by two cloud model families. We measure strictly collision-free retrieval (StrictCF) using exact triangle-mesh checks with FCL.
- 📄 [arXiv](https://arxiv.org/abs/2612.25782) | 📥 [PDF](https://arxiv.org/pdf/2612.25782.pdf)

---

### 31. asFinger: Harnessing Parametric Design for Robot Learning with A Simple Finger
- **SOP Score:** 8
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +6 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** robot learning, robot
- **Zotero:** 待入库
- **Abstract:** Robots are usually developed in a line, which we call Build-then-Learning: a mechanism is designed, fabricated, and a simulation model is built by hand; only then are policies learned. We propose Design-to-Learning (D2L). The system is designed once, as a parametric description. From this description we generate, within seconds, three consistent assets: a mesh that is both printed and simulated, an MJCF model for learning, and an editable CAD model with its full edit history for manufacturing.
- 📄 [arXiv](https://arxiv.org/abs/2612.26141) | 📥 [PDF](https://arxiv.org/pdf/2612.26141.pdf)

---

### 32. Correct Me (Not): Effect of Robot Motion Predictability on Human Corrections
- **SOP Score:** 8
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +6 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** robot learning, robot
- **Zotero:** 待入库
- **Abstract:** In Human-Interactive Robot Learning (HIRL), a person supervises a robot and provides feedback it uses to improve. Learning from Correction (LfC) is one such setting, where a common modelling choice treats corrections as feedback on task state and task error. People correct a robot while watching it move, yet how it moves is left unmodeled: if motion affects how a person corrects it, the robot partly determines the supervision it learns from.
- 📄 [arXiv](https://arxiv.org/abs/2612.26165) | 📥 [PDF](https://arxiv.org/pdf/2612.26165.pdf)

---

### 33. EtherWM: Large Video Models for Minute-Long Robot World Modeling
- **SOP Score:** 8
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +6 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** flow matching, robot
- **Zotero:** 待入库
- **Abstract:** Adapting large video models to robot world modeling requires action following and interaction consistency to persist over minutes. We present EtherWM, which adapts 33B MiniMax-H3 through explicit transition prediction and learned flow correction. A lightweight Motion Tower forecasts latent state changes from visual history and execution trajectories. Transition disagreement with H3's clean-video estimate yields an analytic denoising correction with learned strength.
- 📄 [arXiv](https://arxiv.org/abs/2612.26939) | 📥 [PDF](https://arxiv.org/pdf/2612.26939.pdf)

---

### 34. Learn Your Geometry: Camera Geometry-Aware Multi-View Transformers for View-Robust Robot Imitation Policies
- **SOP Score:** 8
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +6 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** robot policy, robot
- **Zotero:** 待入库
- **Abstract:** Vision-based robot imitation policies are often sensitive to changes in camera configuration, limiting generalization beyond the viewpoints observed during training. Existing approaches either rely on the policy to infer geometry from visual observations or incorporate camera calibration through absolute geometric encodings. However, how camera geometry should be represented within a robot policy to support viewpoint generalization remains an open question.
- 📄 [arXiv](https://arxiv.org/abs/2612.26913) | 📥 [PDF](https://arxiv.org/pdf/2612.26913.pdf)

---

### 35. RoboQuiz 1.0: Towards General Physical Agents
- **SOP Score:** 8
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +2 | Hardware +4 | Code +0 | cs.RO +2
- **Keywords:** robot, embodied
- **Zotero:** 待入库
- **Abstract:** A general physical agent must understand a goal, anticipate the consequences of its actions, and adapt as it acts. RoboQuiz 1.0 evaluates these abilities across four tracks: embodied agency, physical foresight, simulation deployment, and real-world deployment. The simulation tracks share task goals and cases across visual, semantic, and behavioral shifts, as well as failure recovery, while the hardware track uses independent physical trials.
- 📄 [arXiv](https://arxiv.org/abs/2612.25717) | 📥 [PDF](https://arxiv.org/pdf/2612.25717.pdf)

---

## 👀 SOP 关注论文 (5–7.99 分)

- **Geometry and collective bubble response govern force generation in bubble-driven acoustic robots** (SOP: 7) [Link](https://arxiv.org/abs/2612.25162)
- **Integrating Large Language Models with Decentralized Robotic Control for Complex Manipulation in Healthcare Environments** (SOP: 7) [Link](https://arxiv.org/abs/2612.26796)
- **RoboRookie: Benchmarking Embodied Manipulation in Realistic Hidden-State Search Tasks** (SOP: 7) [Link](https://arxiv.org/abs/2612.26252)
- **RUABench: A Real-Time Dynamic Manipulation Benchmark for Robot-Use Agents** (SOP: 7) [Link](https://arxiv.org/abs/2612.25287)
- **Act to See: Evolving Articulated Memory for Vision-Language Manipulation** (SOP: 6) [Link](https://arxiv.org/abs/2612.27082)
- **BlueprintAgent v2: Relation-Level Agent Control for Constructing Structural Digital Assets from Technical Drawings** (SOP: 6) [Link](https://arxiv.org/abs/2612.26617)
- **Comet: Growing Full-Body Motion from Egocentric Observations** (SOP: 6) [Link](https://arxiv.org/abs/2612.25656)
- **CommunityWeaver: Hierarchical Generation of Connected Indoor-Outdoor Communities for Embodied AI** (SOP: 6) [Link](https://arxiv.org/abs/2612.26777)
- **Explicit Intelligence: Scaling Real-Time and Closed-Loop Code-as-Policies for Robot Deployments** (SOP: 6) [Link](https://arxiv.org/abs/2612.26639)
- **Kernel-Guided Optimal Transport for Visual Token Compression in Vision-Language-Action Policies** (SOP: 6) [Link](https://arxiv.org/abs/2612.26459)
- **LIBERO-Belt: Benchmarking Vision-Language-Action Models When the World Keeps Moving** (SOP: 6) [Link](https://arxiv.org/abs/2612.25945)
- **MemFrontier: Unifying Memory and Exploration for Long-Term Robot Navigation** (SOP: 6) [Link](https://arxiv.org/abs/2612.26544)
- **MonoCatch: Learning to Intercept and Secure Thrown Objects with a Dexterous Hand** (SOP: 6) [Link](https://arxiv.org/abs/2612.26945)
- **MOSAIC: Benchmarking Late-Bound Robotic Manipulation** (SOP: 6) [Link](https://arxiv.org/abs/2612.27226)
- **Safety Handshakes: Bidirectional Assurances for Hierarchical Embodied Systems** (SOP: 6) [Link](https://arxiv.org/abs/2612.27056)
- **SCOUT: Task-Driven Robotic Ultrasound Scanning for Anatomical Target Localization** (SOP: 6) [Link](https://arxiv.org/abs/2612.25719)
- **SeamPrune: One Visual-Token Pruner for Any Driving VLA** (SOP: 6) [Link](https://arxiv.org/abs/2612.25979)
- **Separating Benign Micro-Slip from Grasp Failure: Cross-Gripper FiLM Tactile-Wrist Fusion and Cost-Aware Reflex Control under Stribeck Contact** (SOP: 6) [Link](https://arxiv.org/abs/2612.25707)
- **SkillGEM: Agentic Skill Discovery through Action-Effect Mining - A Case Study on Real-World Robot Garment Manipulation** (SOP: 6) [Link](https://arxiv.org/abs/2612.25417)
- **StreamRUA: Full-Duplex Streaming Robot-Use Agents** (SOP: 6) [Link](https://arxiv.org/abs/2612.26902)
- **XR-Harness: Unified Embodiment Primitives for Physical Foundation Models** (SOP: 6) [Link](https://arxiv.org/abs/2612.26417)
- **AA-LIO: Axis-Aware LiDAR-Inertial Odometry for Dynamic and Geometrically Degenerate Road Tunnels** (SOP: 5) [Link](https://arxiv.org/abs/2612.26110)
- **AMPLIFIED: A Modular Toolchain for Evaluating Deliberative Planning and Verifiable Execution in Robotics** (SOP: 5) [Link](https://arxiv.org/abs/2612.25167)
- **Hearing the Vehicle's Shadow: Vehicle-Related Transfer Functions for Acoustic Digital Twins** (SOP: 5) [Link](https://arxiv.org/abs/2612.26433)
- **Sampling-based Model Predictive Control over Latent World Models for Interaction-Aware Planning** (SOP: 5) [Link](https://arxiv.org/abs/2612.26579)
- **SpokeSLAM: GNSS-Denied SLAM using the Raw Polar Spokes of a Marine X-Band Radar** (SOP: 5) [Link](https://arxiv.org/abs/2612.26667)
- **You Only Denoise Once: $L_1$ Fine-Tuning for One-Step Action Prediction in World Action Models** (SOP: 5) [Link](https://arxiv.org/abs/2612.27170)

## 📊 今日统计
- 评分机制: `paper-evaluation-sop-v1`
- 总抓取: 622 篇 | 精选: 35 篇 | 关注: 27 篇 | 过滤: 560 篇
