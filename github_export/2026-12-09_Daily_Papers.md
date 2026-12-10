# 🤖 具身智能/机器人学术日报 (2026-12-09)

## 🏆 SOP 精选论文 (≥ 8 分)

### 1. HU2NUT: Human-Aware Humanoid Navigation Over Uneven Terrain via Hierarchical Deep Reinforcement Learning
- **SOP Score:** 28
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +22 | Hardware +4 | Code +0 | cs.RO +2
- **Keywords:** humanoid, locomotion, sim-to-real, reinforcement learning, terrain, robot
- **Zotero:** 待入库
- **Abstract:** This article introduces HU2NUT, a hierarchical deep reinforcement learning (H-DRL) framework for HUman-aware HUmanoid Navigation over Uneven Terrain. Conventional humanoid navigation frameworks plan motions on simplified robot models, neglecting the low-level whole-body dynamics and the roughness of the terrain, while locomotion controllers trained with pure DRL tend to produce unnatural gaits. We propose a two-stage training framework comprising four learning pipelines.
- 📄 [arXiv](https://arxiv.org/abs/2612.12609) | 📥 [PDF](https://arxiv.org/pdf/2612.12609.pdf)

---

### 2. HumanoidDojo: A Comprehensive Humanoid Loco-Manipulation Benchmark for Whole-Body Coordination and Long-Horizon Tasks
- **SOP Score:** 23
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +21 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** humanoid, locomotion, dexterous manipulation, manipulation, VLA
- **Zotero:** 待入库
- **Abstract:** Despite significant advances in humanoid locomotion and manipulation, existing benchmarks primarily evaluate individual skills or their sequential compositions, overlooking the demands of whole-body coordination over long horizons. Hand dexterity and tactile perception, both central to human manipulation, also remain underrepresented.
- 📄 [arXiv](https://arxiv.org/abs/2612.11989) | 📥 [PDF](https://arxiv.org/pdf/2612.11989.pdf)

---

### 3. AgentMimic: Cross-Embodiment Transfer for Humanoid Whole-Body Control with Agentic Weight Editing
- **SOP Score:** 22
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +16 | Hardware +4 | Code +0 | cs.RO +2
- **Keywords:** humanoid, whole-body control, sim-to-real, robot
- **Zotero:** 待入库
- **Abstract:** Whole-body motion tracking enables humanoids to imitate diverse behaviors, yet extending existing trained policies to a new embodiment typically requires substantial retraining with large-scale motion data and compute. We present AgentMimic, which transfers a tracking policy pretrained on one humanoid to new humanoids by directly editing its weights, without gradient-based training. Editing the weights does not require GPU training, the original training data, or its training pipeline.
- 📄 [arXiv](https://arxiv.org/abs/2612.12289) | 📥 [PDF](https://arxiv.org/pdf/2612.12289.pdf)

---

### 4. Forget-Me-Not: Long-horizon Visual Memory for Humanoid Control with Large-Scale Reinforcement Learning
- **SOP Score:** 22
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +20 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** humanoid, locomotion, manipulation, reinforcement learning, agile, robot
- **Zotero:** 待入库
- **Abstract:** Reinforcement Learning enables humanoids to learn agile whole-body skills directly from depth images. However, the real world is highly partially observable, so policies must be able to remember observations multiple seconds or even minutes ago. We propose Forget-Me-Not, an architecture that keeps a long-horizon visual memory for Reinforcement Learning policies in three ways.
- 📄 [arXiv](https://arxiv.org/abs/2612.12774) | 📥 [PDF](https://arxiv.org/pdf/2612.12774.pdf)

---

### 5. Bridging the Near-Field Blind Spot: Phase-Selective Geometric Guidance for Dexterous VLAs
- **SOP Score:** 20
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +14 | Hardware +4 | Code +0 | cs.RO +2
- **Keywords:** dexterous manipulation, manipulation, grasping, VLA
- **Zotero:** 待入库
- **Abstract:** Fine-grained dexterous manipulation with Vision-Language-Action (VLA) policies requires precise near-field perception, but wrist RGB is scale-ambiguous and suffers end-effector occlusion. We hypothesize that wrist-mounted direct Time-of-Flight (dToF) sensing can bridge this near-field geometric gap via metric depth, and that its control utility is not uniform but phase-dependent, contributing more during close-range interactions than free-space motion.
- 📄 [arXiv](https://arxiv.org/abs/2612.12606) | 📥 [PDF](https://arxiv.org/pdf/2612.12606.pdf)

---

### 6. Unified SE(3) Whole-Body Trajectory Optimization and Command-Adjustable Agile Motion Imitation for Wheeled-Quadruped Robots
- **SOP Score:** 20
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +18 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** quadruped, bipedal, imitation learning, agile, robot, MuJoCo
- **Zotero:** 待入库
- **Abstract:** Agile motion control for wheeled-quadruped robots remains challenging in both trajectory generation and closed-loop tracking. Existing trajectory optimization (TO) methods often rely on simplified single rigid-body dynamics (SRBD) or require per-skill weight retuning, while imitation learning policies mostly replay fixed trajectories or incur high storage or runtime costs for continuous command coverage.
- 📄 [arXiv](https://arxiv.org/abs/2612.11864) | 📥 [PDF](https://arxiv.org/pdf/2612.11864.pdf)

---

### 7. Adaptive Behavioral Foundation Models: Continual Training from Reward-Free Experience
- **SOP Score:** 18
- **SOP 评分证据:** Venue +5 | Institution +0 | Keywords +13 | Hardware +0 | Code +0 | cs.RO +0
- **Venue:** NeurIPS
- **Keywords:** humanoid, locomotion, manipulation
- **Zotero:** 待入库
- **Abstract:** Behavioral foundation models (BFMs) learn general-purpose policies and successor features from reward-free offline data, enabling agents to retrieve a policy for a given reward function without additional learning or planning. However, this policy can fail when test-time dynamics differ from those seen during pretraining. Memory-based approaches address this mismatch through in-context learning without updating model parameters.
- 📄 [arXiv](https://arxiv.org/abs/2612.13513) | 📥 [PDF](https://arxiv.org/pdf/2612.13513.pdf)

---

### 8. Execution-Constrained Action-Chunk Learning for Few-Episode Quadruped Locomotion Adaptation
- **SOP Score:** 18
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +16 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** quadruped, locomotion, reinforcement learning, terrain
- **Zotero:** 待入库
- **Abstract:** Frozen quadruped locomotion stacks fail at localized contact phases under unmodeled terrain or payload mismatch. Adapting them on-site within 4-12 episodes via flat residual reinforcement learning (RL) perturbs Generation-0 behavior, triggers actuator slew limits, and breaks execution-attribution consistency and auditability under runtime safety filtering. We separate this problem into two layers.
- 📄 [arXiv](https://arxiv.org/abs/2612.13137) | 📥 [PDF](https://arxiv.org/pdf/2612.13137.pdf)

---

### 9. Scaling Quadruped World Models: A 120-Million-Parameter Predictive Model of the Unitree Go2
- **SOP Score:** 18
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +12 | Hardware +4 | Code +0 | cs.RO +2
- **Keywords:** quadruped, world model, terrain, MuJoCo
- **Zotero:** 待入库
- **Abstract:** How do model size and training exposure affect a quadruped world model's ability to forecast motion from joint commands? We train five recurrent predictors of the Unitree Go2, spanning 8--120 million per-step parameters and four budgets of 0.36--2.88 billion sampled transitions. All 20 checkpoints forecast 30 proprioceptive channels on the same 24,576 held-out simulation windows, given the recorded commands and terrain scans.
- 📄 [arXiv](https://arxiv.org/abs/2612.11790) | 📥 [PDF](https://arxiv.org/pdf/2612.11790.pdf)

---

### 10. Contact as a Unified World-Model Interface for Humanoid Whole-Body Interaction
- **SOP Score:** 17
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +15 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** humanoid, world model, reinforcement learning, terrain, robot
- **Zotero:** 待入库
- **Abstract:** World models offer an efficient path to humanoid motion tracking compared to costly model-free reinforcement learning. However, existing humanoid world models observe only the robot state, or add local ground height and clearance, which describe static terrain but not movable objects. We introduce ContactWM, a world model that represents the environment through pairwise contact tokens.
- 📄 [arXiv](https://arxiv.org/abs/2612.12429) | 📥 [PDF](https://arxiv.org/pdf/2612.12429.pdf)

---

### 11. RoboRAS: A Unified Calibration and Domain Randomization System for Zero-Shot Sim-to-Real
- **SOP Score:** 16
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +14 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** humanoid, sim-to-real, manipulation, robot
- **Zotero:** 待入库
- **Abstract:** Collecting real-world interaction data is expensive, limiting the scalability of robotic manipulation policies; synthesizing data at scale in simulation for zero-shot real-world transfer is a key path to overcoming this bottleneck. However, real robots and simulators suffer from simultaneous kinematic, sensing, and control mismatches, and existing work lacks an end-to-end Real-to-Sim-to-Real (R2S2R) pipeline connecting calibration with domain randomization (DR).
- 📄 [arXiv](https://arxiv.org/abs/2612.12589) | 📥 [PDF](https://arxiv.org/pdf/2612.12589.pdf)

---

### 12. VAGA: Towards Scalable Subtask Supervision for Robot Foundation Models
- **SOP Score:** 16
- **SOP 评分证据:** Venue +5 | Institution +0 | Keywords +9 | Hardware +0 | Code +0 | cs.RO +2
- **Venue:** CVPR
- **Keywords:** robot learning, VLA, robot
- **Zotero:** 待入库
- **Abstract:** Recent robot foundation models use high-level policies to decompose complex tasks into executable subtasks, reducing the reasoning burden on low-level vision-language-action (VLA) policies. However, most existing robot datasets provide only episode-level instructions, lacking the temporally aligned subtask annotations needed to supervise high-level planning and subtask-conditioned action generation.
- 📄 [arXiv](https://arxiv.org/abs/2612.13611) | 📥 [PDF](https://arxiv.org/pdf/2612.13611.pdf)

---

### 13. Kinodynamic Motion Diffusion via Temporal-Difference Learning
- **SOP Score:** 15
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +9 | Hardware +4 | Code +0 | cs.RO +2
- **Keywords:** humanoid, world model, robot
- **Zotero:** 待入库
- **Abstract:** Autoregressive motion diffusion models act as kinematic world models, typically controlled through in-distribution conditioning such as a future pose of the same recorded trajectory. Such models must generalise to compose motions that do not appear together in one demonstration, and their plans ignore what a robot can execute. We introduce Temporal-Difference Motion Diffusion (TD-MD), which treats the world model as the transition of a goal-conditioned decision problem.
- 📄 [arXiv](https://arxiv.org/abs/2612.12040) | 📥 [PDF](https://arxiv.org/pdf/2612.12040.pdf)

---

### 14. ProxyPilot: Render-Aware Physical Adversarial Patches for Robot Policies
- **SOP Score:** 15
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +9 | Hardware +4 | Code +0 | cs.RO +2
- **Keywords:** humanoid, VLA, robot
- **Zotero:** 待入库
- **Abstract:** Visual adversarial patches optimized through digital image overlays can lose effectiveness during physical robot execution, as they overlook perspective projection, spatial-frequency attenuation from image resampling, and dynamic occlusions in uncalibrated environments. We present ProxyPilot, a render-aware physical patch approach against vision-language-action (VLA) models and world action models (WAMs).
- 📄 [arXiv](https://arxiv.org/abs/2612.12375) | 📥 [PDF](https://arxiv.org/pdf/2612.12375.pdf)

---

### 15. LOD-Grasp: Language-Aligned Diffusion with Part-Orientation Conditioning for Task-Oriented Grasping
- **SOP Score:** 14
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +12 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** sim-to-real, manipulation, grasping, robot
- **Zotero:** 待入库
- **Abstract:** Task-oriented grasping requires more than physical stability: for many tools, contacting the wrong functional part or adopting an incompatible orientation can render a stable grasp unusable. However, existing language-guided methods mainly infer grasp regions, while task-relevant orientations are obtained from demonstrations, retrieval, or post-hoc filtering, limiting explicit language control.
- 📄 [arXiv](https://arxiv.org/abs/2612.13117) | 📥 [PDF](https://arxiv.org/pdf/2612.13117.pdf)

---

### 16. Efficient Online Anomaly Recovery from Memory for Robotic Systems
- **SOP Score:** 13
- **SOP 评分证据:** Venue +10 | Institution +0 | Keywords +1 | Hardware +0 | Code +0 | cs.RO +2
- **Venue:** RSS
- **Keywords:** robot
- **Zotero:** 待入库
- **Abstract:** Model predictive controllers (MPCs) on deployed robots rely on design-time assumptions: the state estimate is current, the reference is feasible, and the response model predicts the robot. Anomalies such as a localization lag, sensor dropout, or a weak motor break these assumptions, and many cannot be anticipated. An MPC has a finite number of tunable parts, so recovery can be written in advance as a library of behaviors, each a predefined edit to a few parameters whose values are fitted online.
- 📄 [arXiv](https://arxiv.org/abs/2612.12156) | 📥 [PDF](https://arxiv.org/pdf/2612.12156.pdf)

---

### 17. Motion2Force: Motion-Conditioned Interaction-Force Augmentation for Humanoid Whole-Body Control
- **SOP Score:** 13
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +11 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** humanoid, whole-body control, robot
- **Zotero:** 待入库
- **Abstract:** Humanoid robots can imitate complex whole-body motions from kinematic demonstrations, but these demonstrations typically lack interaction-force information, making it difficult to construct diverse training loads compatible with a given motion. Random-force augmentation may introduce loads inconsistent with motion dynamics, whereas explicit-object training typically requires task-specific scene models.
- 📄 [arXiv](https://arxiv.org/abs/2612.12764) | 📥 [PDF](https://arxiv.org/pdf/2612.12764.pdf)

---

### 18. RAEM: Retrieval-Aware Episodic Memory with Hindsight Credit Assignment for Long-Horizon Robotic Manipulation
- **SOP Score:** 13
- **SOP 评分证据:** Venue +5 | Institution +0 | Keywords +6 | Hardware +0 | Code +0 | cs.RO +2
- **Venue:** AAAI
- **Keywords:** manipulation, reinforcement learning
- **Zotero:** 待入库
- **Abstract:** Long-horizon manipulation requires acting on information that is no longer visible in the current observation. We study episodic memory for hierarchical vision-language-action policies, in which a high-level model retains keyframes and retrieves them for later decisions. Prior systems organize memory as a flat buffer and use task-agnostic heuristics to decide what to store, without considering whether a frame will later be useful.
- 📄 [arXiv](https://arxiv.org/abs/2612.12668) | 📥 [PDF](https://arxiv.org/pdf/2612.12668.pdf)

---

### 19. Is the Source Code There, and Does It Run? Availability and Reproducibility in Robotics
- **SOP Score:** 12
- **SOP 评分证据:** Venue +10 | Institution +0 | Keywords +0 | Hardware +0 | Code +0 | cs.RO +2
- **Venue:** ICRA
- **Zotero:** 待入库
- **Abstract:** Robotics papers increasingly say that their source code is available, but how many actually point to it, what that code needs in order to run, and whether it still runs, have not been measured at the scale of a whole field. We screened the IEEE Xplore records of all 44,478 papers published in the two flagship robotics conferences, ICRA and IROS, and three IEEE journals, RA-L, T-RO and the Robotics & Automation Magazine, from 2015 to 2026.
- 📄 [arXiv](https://arxiv.org/abs/2612.13548) | 📥 [PDF](https://arxiv.org/pdf/2612.13548.pdf)

---

### 20. MimicPhys: Execution-Aware Video Motion Capture for Humanoids with a Differentiable World Model
- **SOP Score:** 12
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +10 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** humanoid, world model, robot, MuJoCo
- **Zotero:** 待入库
- **Abstract:** Monocular motion capture recovers 3D human movement from video, providing whole-body demonstrations that humanoid robots can imitate. The robot's controller tracks a reference motion, a sequence of target poses inferred from the video. Even when the targets match the person in the video, the robot can miss a gesture or fall. Each action changes the state from which the controller tracks the next pose, so a later error can originate in an earlier target.
- 📄 [arXiv](https://arxiv.org/abs/2612.12622) | 📥 [PDF](https://arxiv.org/pdf/2612.12622.pdf)

---

### 21. Motion Atlas: Zero-Shot Humanoid Control via Execution-Aware Graph Search
- **SOP Score:** 12
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +10 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** humanoid, locomotion
- **Zotero:** 待入库
- **Abstract:** Motion Atlas enables zero-shot humanoid control by coupling a promptable controller with execution-aware search. The controller is trained end to end on one GPU without distillation. A command is not an outcome: tracking errors and switches require selecting commands by how they execute. Our atlas predicts one-second outcomes from the current state and calibrates transition risk across human motions.
- 📄 [arXiv](https://arxiv.org/abs/2612.12968) | 📥 [PDF](https://arxiv.org/pdf/2612.12968.pdf)

---

### 22. Scale2Act: Exploring Efficient Embodied Pretraining Recipe with Egocentric and Robot Experience
- **SOP Score:** 12
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +10 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** robot learning, manipulation, robot, embodied
- **Zotero:** 待入库
- **Abstract:** Egocentric human data offers a scalable source of manipulation experience for robot learning, yet how to integrate human experience with robot demonstrations for scalable embodied pretraining remains insufficiently explored. In Scale2Act, we conduct a series of experiments, collectively termed Scale2Act-Study, to systematically investigate data characteristics, the use of human experience, and pretraining strategies for efficient and scalable embodied learning.
- 📄 [arXiv](https://arxiv.org/abs/2612.13357) | 📥 [PDF](https://arxiv.org/pdf/2612.13357.pdf)

---

### 23. VLA-HIL: Hardware-Aware Closed-Loop Evaluation of VLA Policies on Embedded Platforms
- **SOP Score:** 12
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +10 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** manipulation, grasping, VLA, robot
- **Zotero:** 待入库
- **Abstract:** Vision-Language-Action (VLA) models provide a unified interface for translating visual observations and natural-language instructions into robot manipulation. However, deploying VLA models on resource-constrained embedded platforms introduces computational and timing constraints that can affect closed-loop task performance. Evaluating inference efficiency alone is therefore insufficient to characterize their behavior during robotic execution.
- 📄 [arXiv](https://arxiv.org/abs/2612.13613) | 📥 [PDF](https://arxiv.org/pdf/2612.13613.pdf)

---

### 24. PhysQuant: A Study of Quantitative Physical Understanding, Control, and Planning in Vision-Language-Action Models
- **SOP Score:** 11
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +9 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** manipulation, VLA, motion planning
- **Zotero:** 待入库
- **Abstract:** Quantitative physical understanding refers to a model's ability to perceive and reason about measurable properties of the physical world, such as object dimensions, spatial distances, and geometric relationships, in metric units. This capability is essential for robotic manipulation, where agents must ground numerical instructions in physical environments and translate them into precise actions.
- 📄 [arXiv](https://arxiv.org/abs/2612.11964) | 📥 [PDF](https://arxiv.org/pdf/2612.11964.pdf)

---

### 25. PIVOT: Policy Improvement via Trust-Region Optimization from Deployment Experience
- **SOP Score:** 11
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +9 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** flow matching, manipulation, robot
- **Zotero:** 待入库
- **Abstract:** Post-training with real-world experience is critical for reliable deployment of robot foundation models, but heterogeneous data from demonstrations, human corrections, and autonomous rollouts are difficult to convert into stable policy updates. We present PIVOT, an iterative real-world post-training system built on Trust-Region Flow Matching Optimization (TRFO).
- 📄 [arXiv](https://arxiv.org/abs/2612.13002) | 📥 [PDF](https://arxiv.org/pdf/2612.13002.pdf)

---

### 26. WholeDex: Hand Pose as an Interface for Whole-Body Dexterous Interaction Generation from Human Videos
- **SOP Score:** 11
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +9 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** dexterous manipulation, manipulation, robot
- **Zotero:** 待入库
- **Abstract:** Monocular human videos capture diverse whole-body dexterous manipulation behaviors, yet recovering finger articulation and hand-object geometry remains challenging due to occlusion and depth ambiguity, while embodiment differences further complicate interaction retargeting. We present WholeDex, a framework that constructs whole-body dexterous manipulation references from monocular videos without reconstructing object trajectories or human finger articulation.
- 📄 [arXiv](https://arxiv.org/abs/2612.13359) | 📥 [PDF](https://arxiv.org/pdf/2612.13359.pdf)

---

### 27. Contact-Informed Visuomotor Interface: Learning Force-Vision Fusion in Image Space for Contact-Rich Manipulation
- **SOP Score:** 10
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +8 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** diffusion policy, manipulation
- **Zotero:** 待入库
- **Abstract:** Visually similar observations can correspond to different contact states and interaction loads in contact-rich manipulation. We present CIVI, a Contact-Informed Visuomotor Interface that learns to encode force and torque information into RGB observations for reuse across visuomotor policies. An action-supervised teacher fuses wrench histories with visual tokens to learn contact-sensitive representations.
- 📄 [arXiv](https://arxiv.org/abs/2612.13510) | 📥 [PDF](https://arxiv.org/pdf/2612.13510.pdf)

---

### 28. Never Stop Learning: Test-Time Reinforcement Learning for Vision-Language-Action Models
- **SOP Score:** 10
- **SOP 评分证据:** Venue +5 | Institution +0 | Keywords +3 | Hardware +0 | Code +0 | cs.RO +2
- **Venue:** NeurIPS
- **Keywords:** VLA
- **Zotero:** 待入库
- **Abstract:** Test-time compute scaling offers a promising path for improving foundation models beyond training-time data and parameters. For Vision-Language-Action (VLA) models, however, applying this paradigm through online reinforcement learning remains challenging due to two coupled limitations. Candidate chunks are often biased toward the pretrained policy's high-likelihood regions, while sparse outcome-level feedback lacks process grounding, making reward signals weakly discriminative and exploration in...
- 📄 [arXiv](https://arxiv.org/abs/2612.12304) | 📥 [PDF](https://arxiv.org/pdf/2612.12304.pdf)

---

### 29. PrototypeBench: Real-World Robot Evaluation with Reproducible Scenes, Automated Scene Switching, and Process Understanding
- **SOP Score:** 10
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +8 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** manipulation, VLA, robot, MuJoCo
- **Zotero:** 待入库
- **Abstract:** Reliable real-world benchmarking of vision-language-action (VLA) policies requires not only standardized task scenes, but also reproducible physical transitions and validated process assessment. We present PrototypeBench (PBench), a manipulation benchmarking platform integrating modular 3D-printed task fixtures, an automated tray-based scene-switching mechanism verified at 100% reliability over 180 consecutive exchanges, and rule-grounded process assessment of execution videos.
- 📄 [arXiv](https://arxiv.org/abs/2612.13404) | 📥 [PDF](https://arxiv.org/pdf/2612.13404.pdf)

---

### 30. Safety-Aware Diffusion Policies via Denoising-Time CBF Filtering for Robotic Manipulation
- **SOP Score:** 10
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +8 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** diffusion policy, manipulation
- **Zotero:** 待入库
- **Abstract:** Ensuring collision avoidance while maintaining task progress remains a challenge for diffusion-based manipulation control. Constrained state-space plans remain sensitive to inverse-dynamics and tracking errors during execution, while path-preserving safety filters can stop unsafe motion but cannot redirect a blocked trajectory.
- 📄 [arXiv](https://arxiv.org/abs/2612.12245) | 📥 [PDF](https://arxiv.org/pdf/2612.12245.pdf)

---

### 31. Scalable Simulation of Humanoid Walking on Sand with Learned Contact
- **SOP Score:** 10
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +8 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** humanoid, terrain
- **Zotero:** 待入库
- **Abstract:** Training humanoid walking policies on sand requires predicting how yielding terrain changes foot contact forces. The material point method (MPM) resolves this interaction accurately, but simulating particles makes policy training expensive. We test whether explicit particles can be replaced during training by the deforming local sand surface, the geometry of the intruding body, and its recent motion.
- 📄 [arXiv](https://arxiv.org/abs/2612.12146) | 📥 [PDF](https://arxiv.org/pdf/2612.12146.pdf)

---

### 32. State-Aware Adaptive Task Synthesis for Goal-Oriented Multimodal Planning
- **SOP Score:** 10
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +10 | Hardware +0 | Code +0 | cs.RO +0
- **Keywords:** sim-to-real, manipulation, robot, embodied
- **Zotero:** 待入库
- **Abstract:** Goal-oriented multimodal planning aims to predict actions that carry the world from its current state to a desired goal state, where states and actions are represented as video, images or text. However, continuously improving such planners remains challenging: existing approaches rely on either costly simulation environments that suffer from sim-to-real gaps or fixed annotated video datasets that cannot adapt to a planner's evolving weaknesses.
- 📄 [arXiv](https://arxiv.org/abs/2612.12715) | 📥 [PDF](https://arxiv.org/pdf/2612.12715.pdf)

---

### 33. ViTacDex: Visuo-Tactile Policy Learning for Dexterous In-hand Object Reorientation
- **SOP Score:** 10
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +4 | Hardware +4 | Code +0 | cs.RO +2
- **Keywords:** manipulation, robot
- **Zotero:** 待入库
- **Abstract:** In-hand object reorientation is a fundamental yet challenging capability for dexterous robot manipulation. Both vision and tactile sensing can provide complementary information necessary for robust control under uncertainty that generalizes across diverse objects and sensing conditions. In this work, we present ViTacDex, a visuo-tactile policy learning framework for general in-hand object reorientation.
- 📄 [arXiv](https://arxiv.org/abs/2612.12760) | 📥 [PDF](https://arxiv.org/pdf/2612.12760.pdf)

---

### 34. vla-hip: Real-Time Vision-Language-Action Inference on an AMD APU with HIP Kernels and Reference-Gated Numerics
- **SOP Score:** 10
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +4 | Hardware +4 | Code +0 | cs.RO +2
- **Keywords:** VLA, robot
- **Zotero:** 待入库
- **Abstract:** Vision-language-action (VLA) policies are deployed on small computers next to the robot, where their inference latency sets the control rate. Optimized VLA inference exists for NVIDIA GPUs and for CPUs, but on AMD hardware only generic compilation is available, and a recent benchmark on an AMD Ryzen AI Max+ 395 finds no fused kernels or low-bit paths for VLAs there.
- 📄 [arXiv](https://arxiv.org/abs/2612.13120) | 📥 [PDF](https://arxiv.org/pdf/2612.13120.pdf)

---

### 35. A Non-Visual, Ego-Centric Predictive World Model for RoboCup Soccer Games
- **SOP Score:** 9
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +9 | Hardware +0 | Code +0 | cs.RO +0
- **Keywords:** humanoid, world model, robot
- **Zotero:** 待入库
- **Abstract:** Robots in the real world need to make decisions in a chaotic environment, sometimes so quickly that they cannot afford the processing time of a large or remote reasoner. In this work, we present a small predictive world model that works on Cartesian coordinates rather than raw images, which significantly lowers its requirements for running locally on robot hardware.
- 📄 [arXiv](https://arxiv.org/abs/2612.13376) | 📥 [PDF](https://arxiv.org/pdf/2612.13376.pdf)

---

### 36. CoEvoDAgger: A Self-Improving Agentic DAgger Framework for Robot Manipulation
- **SOP Score:** 9
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +7 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** manipulation, VLA, robot
- **Zotero:** 待入库
- **Abstract:** Pretrained vision-language-action (VLA) policies often fail to recover once compounding errors push them into out-of-distribution states. DAgger addresses this distribution shift through expert interventions, but online human takeover is hard to scale. Replacing humans with agentic teachers in simulation raises two challenges. Unlike a human expert, an imperfect teacher makes mistakes during recovery and struggles to adapt across failures with static knowledge.
- 📄 [arXiv](https://arxiv.org/abs/2612.13474) | 📥 [PDF](https://arxiv.org/pdf/2612.13474.pdf)

---

### 37. Fully On-Board: Real-Time Multimodal VLA Navigation on Embedded Hardware
- **SOP Score:** 9
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +7 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** robot navigation, VLA, robot
- **Zotero:** 待入库
- **Abstract:** Vision-language-action (VLA) models bring foundation-model perception to robot navigation, but they are commonly evaluated with the model off-board, while a robot in the field must run its policy on an embedded computer. We propose a deployment method that brings GemNav, a Gemma-4-based navigation VLA, fully on-board NVIDIA Jetson Thor and Orin: a single-forward discrete readout that removes the autoregressive action-decoding loop, a strongly-typed TensorRT export with precision assigned per com...
- 📄 [arXiv](https://arxiv.org/abs/2612.12066) | 📥 [PDF](https://arxiv.org/pdf/2612.12066.pdf)

---

### 38. GraphGit: A Robotic Manipulation System with Scene-Graph Memory and Checkable World Modeling
- **SOP Score:** 9
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +7 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** manipulation, world model, robot
- **Zotero:** 待入库
- **Abstract:** Many manipulation tasks depend on things the robot can no longer see, such as how many blocks are already inside an opaque bin, which cube was highlighted a moment ago, or whether an object was moved by the robot or by a person. Vision-language-action policies act on what is currently in view and fail once the view no longer tells the whole story, and existing memories kept as text, keyframes, or predicted images make it hard to tell whether the next step has actually been completed.
- 📄 [arXiv](https://arxiv.org/abs/2612.13192) | 📥 [PDF](https://arxiv.org/pdf/2612.13192.pdf)

---

### 39. Kinex: One Self-Improving Agent for Every Robot
- **SOP Score:** 9
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +7 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** sim-to-real, robot, embodied
- **Zotero:** 待入库
- **Abstract:** Coding agents now excel at software engineering, yet controlling physical robots remains difficult without a general embodied harness. Existing harnesses rely on rigid task-specific wrappers, suffer from timing mismatches between simulation and hardware, and expose static tools that cannot accumulate experience.
- 📄 [arXiv](https://arxiv.org/abs/2612.12448) | 📥 [PDF](https://arxiv.org/pdf/2612.12448.pdf)

---

### 40. Observation-Guided Coordination of Geometry and Local VLA Policies for Long-Horizon Manipulation
- **SOP Score:** 9
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +7 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** manipulation, VLA, robot
- **Zotero:** 待入库
- **Abstract:** Long-horizon manipulation requires deciding when a local action has made enough progress to transfer control between executors. Building on HexaShell, we introduce a stateful agentic execution harness that coordinates geometric tools and a local vision-language-action (VLA) policy through observation-guided handoffs. A single code-writing planner connects target localization, geometric preparation, VLA contact and extraction, visual review, transport, placement, and outcome verification.
- 📄 [arXiv](https://arxiv.org/abs/2612.12633) | 📥 [PDF](https://arxiv.org/pdf/2612.12633.pdf)

---

### 41. PhysGuide: Steering Robotic Actions through Active Physical Perception
- **SOP Score:** 9
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +7 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** manipulation, VLA, robot
- **Zotero:** 待入库
- **Abstract:** Vision-language-action (VLA) models and world-action models (WAMs) enable versatile manipulation, yet tasks sensitive to physical properties require quantitative information that visual and tactile observations do not directly specify. Large language model (LLM) agents possess physical priors and reasoning capabilities, but need task-relevant property estimates to apply them effectively.
- 📄 [arXiv](https://arxiv.org/abs/2612.13239) | 📥 [PDF](https://arxiv.org/pdf/2612.13239.pdf)

---

### 42. RoboAct-WorldVLA: Reinforcing Action Generation with a Latent Action-Understanding World Model
- **SOP Score:** 9
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +9 | Hardware +0 | Code +0 | cs.RO +0
- **Keywords:** manipulation, VLA, world model
- **Zotero:** 待入库
- **Abstract:** Vision-Language-Action (VLA) models have shown strong potential in robotic manipulation, but imitation-based training primarily encourages them to reproduce demonstrated actions. Such supervision does not explicitly require a model to capture the underlying action dynamics and interaction semantics. A policy may therefore lack intrinsic physical action understanding, generating motions that resemble demonstrations without assessing whether their consequences advance the task.
- 📄 [arXiv](https://arxiv.org/abs/2612.12818) | 📥 [PDF](https://arxiv.org/pdf/2612.12818.pdf)

---

### 43. Structured Experience Distillation for VLA Self-Improvement
- **SOP Score:** 9
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +7 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** manipulation, VLA, robot
- **Zotero:** 待入库
- **Abstract:** Recursive self-improvement (RSI) of vision-language-action (VLA) models requires turning limited interactions into effective supervision. Homogeneous collection and uniform imitation underuse the structure of successful experience, restricting behavioral coverage across trajectories and overlooking action-value differences among alternatives from the same state.
- 📄 [arXiv](https://arxiv.org/abs/2612.12927) | 📥 [PDF](https://arxiv.org/pdf/2612.12927.pdf)

---

### 44. Visuo-Functional Semantic Anchors for Cross-Category Grasp Region Transfer between Construction Hand Tools
- **SOP Score:** 9
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +7 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** manipulation, grasping, robot
- **Zotero:** 待入库
- **Abstract:** Being able to use construction tools is critical for dexterous robotic assistance. Recognising the correct part to grasp is the first step. To avoid manually annotating the grasp region of every tool, this study establishes correspondences between objects that differ in geometry and appearance but share functional roles so that manipulation knowledge can be transferred.
- 📄 [arXiv](https://arxiv.org/abs/2612.12425) | 📥 [PDF](https://arxiv.org/pdf/2612.12425.pdf)

---

### 45. WorldAA: A Unified Framework for World Model Evaluation and Capability Analysis
- **SOP Score:** 9
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +6 | Hardware +0 | Code +3 | cs.RO +0
- **Keywords:** manipulation, world model
- **Zotero:** 待入库
- **Abstract:** World modeling is increasingly pursued across diverse model paradigms, including general world models, world action models, vision-language-action policies, video generation models, and foundation models. However, heterogeneity in evaluation protocols, model interfaces, and execution environments hinders systematic comparison across these paradigms.
- 📄 [arXiv](https://arxiv.org/abs/2612.13258) | 📥 [PDF](https://arxiv.org/pdf/2612.13258.pdf)

---

### 46. WorldTruth: Benchmarking Failure Fidelity in Robotic World Models
- **SOP Score:** 9
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +7 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** manipulation, grasping, robot
- **Zotero:** 待入库
- **Abstract:** Robotic world models simulate action consequences for planning and policy evaluation. When they simulate successful outcomes for failed robot actions, this success hallucination obscures risks and leads to overly optimistic policy assessments. To address this problem, we introduce a benchmark for evaluating whether world models faithfully simulate robot action failures.
- 📄 [arXiv](https://arxiv.org/abs/2612.11851) | 📥 [PDF](https://arxiv.org/pdf/2612.11851.pdf)

---

### 47. WrenchVLA: Learning Direct Wrench Control from Motion Demonstrations
- **SOP Score:** 9
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +7 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** manipulation, VLA, robot
- **Zotero:** 待入库
- **Abstract:** Many manipulation tasks require precise control of contact forces and torques. Most Vision-Language-Action (VLA) models, however, predict pose trajectories and leave contact forces to the low-level controller rather than directly commanding end-effector wrenches. As a consequence, demonstration data is recorded almost exclusively as pose trajectories, and the wrench-annotated data needed to train policies that directly command contact forces remains scarce.
- 📄 [arXiv](https://arxiv.org/abs/2612.12116) | 📥 [PDF](https://arxiv.org/pdf/2612.12116.pdf)

---

### 48. A Portable Data Collection System with Human Gaze toward Coarse-to-Fine Imitation Learning
- **SOP Score:** 8
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +6 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** manipulation, imitation learning
- **Zotero:** 待入库
- **Abstract:** We address the problem of collecting multi-granularity demonstrations for coarse-to-fine imitation learning in robotic manipulation. Such demonstrations require global scene context for coarse-level decision-making and local visual cues for fine-grained manipulation, where human gaze provides direct attention to task-relevant regions.
- 📄 [arXiv](https://arxiv.org/abs/2612.12717) | 📥 [PDF](https://arxiv.org/pdf/2612.12717.pdf)

---

### 49. FireNav: A Physics-Grounded Benchmark for Cooperative Multi-Agent Navigation in Dynamic Indoor Fire Environments
- **SOP Score:** 8
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +6 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** quadruped, embodied
- **Zotero:** 待入库
- **Abstract:** Multi-agent robotic systems offer a promising approach to search and rescue in indoor fires, yet their systematic design and evaluation remain challenging. Real-fire experiments are dangerous, expensive, and difficult to reproduce, while existing embodied navigation benchmarks primarily target single-agent tasks in static, hazard-free environments.
- 📄 [arXiv](https://arxiv.org/abs/2612.12106) | 📥 [PDF](https://arxiv.org/pdf/2612.12106.pdf)

---

### 50. Integrating Symbolic and World Model Planning via Learned Abstraction and Concretization
- **SOP Score:** 8
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +6 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** manipulation, world model
- **Zotero:** 待入库
- **Abstract:** We propose a planning framework for multi-stage robotic manipulation using latent world models. We consider tasks in which some operations must be performed before others can succeed. Solving such tasks requires both task planning (i.e., which operations to perform and in what order) and continuous action planning (i.e., how to execute each operation).
- 📄 [arXiv](https://arxiv.org/abs/2612.12812) | 📥 [PDF](https://arxiv.org/pdf/2612.12812.pdf)

---

### 51. Knowing Where It Matters: Branching Off Demonstrations for On-Policy and Corrective Preferences in VLA Post-Training
- **SOP Score:** 8
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +6 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** imitation learning, VLA
- **Zotero:** 待入库
- **Abstract:** Vision-Language-Action (VLA) policies trained by imitation learning often exhibit brittle behavior at deployment. Failures during task execution can originate from subtle deviations in seemingly reasonable earlier actions, driving the policy beyond the coverage of its training demonstrations and into unfamiliar states.
- 📄 [arXiv](https://arxiv.org/abs/2612.13296) | 📥 [PDF](https://arxiv.org/pdf/2612.13296.pdf)

---

### 52. PreFlight: Agent Review and Inference-Time Guidance for Frozen Vision-Language-Action Policies
- **SOP Score:** 8
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +6 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** manipulation, VLA
- **Zotero:** 待入库
- **Abstract:** Vision-language-action (VLA) policies provide reusable motor skills, yet local spatial choices---specifically where to initiate an approach and when to terminate corrective motions---often govern manipulation success. We introduce PreFlight, a training-free interface that couples an agent's tool-grounded spatial reasoning with frozen VLA action sampling.
- 📄 [arXiv](https://arxiv.org/abs/2612.12919) | 📥 [PDF](https://arxiv.org/pdf/2612.12919.pdf)

---

### 53. RoT-WAM: Refinement of Transitions for World-Action Models
- **SOP Score:** 8
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +6 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** robot policy, robot
- **Zotero:** 待入库
- **Abstract:** World-action models (WAMs) train a robot policy jointly with a prediction of how the scene will change. In Mixture-of-Transformers (MoT) WAMs such as FastWAM, this prediction is detached from the policy: a visual expert predicts future frames without reading the actions and this prediction is discarded at test time, so the action expert attends to cached observation features by appearance alone. We propose Refinement of Transitions (RoT), which couples the prediction with the policy's attention.
- 📄 [arXiv](https://arxiv.org/abs/2612.11791) | 📥 [PDF](https://arxiv.org/pdf/2612.11791.pdf)

---

### 54. SuperDynamics: Learning Implicit Policies as Continuous-Time Action Functions
- **SOP Score:** 8
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +6 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** flow matching, robot
- **Zotero:** 待入库
- **Abstract:** Implicit policies encode structure in a learned function rather than prescribe each action separately. Yet a single representation must accommodate motions with different geometry and timing across tasks. We introduce SuperDynamics, which trains a vision-language model (VLM) to construct a local implicit policy at each replan.
- 📄 [arXiv](https://arxiv.org/abs/2612.12251) | 📥 [PDF](https://arxiv.org/pdf/2612.12251.pdf)

---

### 55. Watching the Demo, or Ignoring It? Demonstration-Faithful In-Context Imitation for World Action Models
- **SOP Score:** 8
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +6 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** robot policy, robot
- **Zotero:** 待入库
- **Abstract:** In-context imitation lets a robot policy perform an unseen task from a single demonstration without finetuning. World action models (WAMs) acquire this ability by predicting the future video and decoding actions from it. Yet such policies are evaluated by task success, which hides whether the demonstration is followed: the strongest of them selects the demonstrated object but often leaves its route.
- 📄 [arXiv](https://arxiv.org/abs/2612.11911) | 📥 [PDF](https://arxiv.org/pdf/2612.11911.pdf)

---

## 👀 SOP 关注论文 (5–7.99 分)

- **Controlling Robot Behavior at Inference Time: Weights-based SAE Steering in Vision Language Action Models** (SOP: 7) [Link](https://arxiv.org/abs/2612.13645)
- **Embodied Veto for Vision-Language-Action Policies: Training-Free Runtime Subtask Selection via Low-Level Trajectory Previews** (SOP: 7) [Link](https://arxiv.org/abs/2612.12911)
- **Listen, Speak, and Move: Controllable Whole-Body Conversational Interaction from Avatars to Humanoids** (SOP: 7) [Link](https://arxiv.org/abs/2612.12202)
- **MoBridge: Learning Transferable Latent Actions for Cross-Embodiment World Modeling** (SOP: 7) [Link](https://arxiv.org/abs/2612.13011)
- **ActRefiner: Spatially Grounded Action Conditioning for Precise Action Following in World Models** (SOP: 6) [Link](https://arxiv.org/abs/2612.13170)
- **Beyond the Executed Prefix: Risk-Aware Full-Chunk Optimization for Robotic Manipulation** (SOP: 6) [Link](https://arxiv.org/abs/2612.13380)
- **DuoWAM: Dual-Level Predictive Representation Learning for Robot Manipulation** (SOP: 6) [Link](https://arxiv.org/abs/2612.12636)
- **EnRoute3D: Active 3D Exploration in Occluded Spaces with Mobile Manipulators** (SOP: 6) [Link](https://arxiv.org/abs/2612.13083)
- **Exploring Visual Representations for World-Action Models** (SOP: 6) [Link](https://arxiv.org/abs/2612.12528)
- **FlashRUA: Fast and Safe Robot-Use Agents via Action--Stop Decoupling** (SOP: 6) [Link](https://arxiv.org/abs/2612.13580)
- **Height-Aware World Modeling for Continuous Vision-and-Language Navigation** (SOP: 6) [Link](https://arxiv.org/abs/2612.13264)
- **MobileMambaV2: Scaling Multi-Receptive Visual Mamba Networks** (SOP: 6) [Link](https://arxiv.org/abs/2612.13492)
- **ParticleNavigation: Sampling-based Active Inference for Range-based Mobile Robot Navigation on a Prior Map** (SOP: 6) [Link](https://arxiv.org/abs/2612.12269)
- **PhaseTex: Phase-Guided Multi-View Texture Attacks on Vision-Language-Action Models** (SOP: 6) [Link](https://arxiv.org/abs/2612.12638)
- **Rehearse, Then Act: Safe, Constrained Long-Horizon Manipulation with a Digital Twin** (SOP: 6) [Link](https://arxiv.org/abs/2612.12095)
- **RoboCommons: Open, Evolving Evaluation for Generalist Robot Policies** (SOP: 6) [Link](https://arxiv.org/abs/2612.12064)
- **SPECTRE: Skeleton Priority Estimation Conditioned on TAMP Refinement Evidence** (SOP: 6) [Link](https://arxiv.org/abs/2612.12126)
- **Stable Deformation Flight of Multilinked Aerial Robots Near Ceilings Considering Ceiling Effect and Rotor-to-Rotor Interference** (SOP: 6) [Link](https://arxiv.org/abs/2612.13374)
- **Task-Level Compute Energy of Asynchronous VLA Execution: A Preregistered Real-Robot Study** (SOP: 6) [Link](https://arxiv.org/abs/2612.12567)
- **ThermoWeaver: Thermal Data Policies for Task-Valid Manipulation Data** (SOP: 6) [Link](https://arxiv.org/abs/2612.11780)
- **UnMix-SEM: Uncalibrated Multi-Detector Intrinsics Extraction and Denoising in Single-View Scanning Electron Microscopy** (SOP: 6) [Link](https://arxiv.org/abs/2612.13210)
- **Fast and Intersection-free Simulation by Minimal-Coordinate Preconditioning for Articulated Manipulation** (SOP: 5) [Link](https://arxiv.org/abs/2612.12431)
- **Glance to Update, One Pass to Decide: Real-Time Vision-Language-Action Models for Autonomous Driving** (SOP: 5) [Link](https://arxiv.org/abs/2612.12009)
- **Governed Autonomous Nanoindentation on a Commercial Instrument with Large Language Model Agents** (SOP: 5) [Link](https://arxiv.org/abs/2612.11787)
- **Learning to Act from Unified Visual Experience** (SOP: 5) [Link](https://arxiv.org/abs/2612.13253)
- **PAT: A Local Physical Agent That Teaches Its Own VLA** (SOP: 5) [Link](https://arxiv.org/abs/2612.04896)
- **StateWAM: Persistent World State for World Action Models** (SOP: 5) [Link](https://arxiv.org/abs/2612.11841)
- **Task-conditioned Generative Design of Robotic Hands with Simulation in the Loop** (SOP: 5) [Link](https://arxiv.org/abs/2612.13247)
- **Touch in the Loop: Hierarchical Visuo-Tactile World Action Models for Contact-Rich Manipulation** (SOP: 5) [Link](https://arxiv.org/abs/2612.13532)
- **VideoFS: Agentic Long-Form Video Understanding via File-System Workspaces** (SOP: 5) [Link](https://arxiv.org/abs/2612.12509)
- **Vision-language models as zero-shot annotators for animal pose estimation** (SOP: 5) [Link](https://arxiv.org/abs/2612.13460)

## 📊 今日统计
- 评分机制: `paper-evaluation-sop-v1`
- 总抓取: 734 篇 | 精选: 55 篇 | 关注: 31 篇 | 过滤: 648 篇
