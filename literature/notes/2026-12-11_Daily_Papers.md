# 🤖 具身智能/机器人学术日报 (2026-12-11)

## 🏆 SOP 精选论文 (≥ 8 分)

### 1. Equations, Not Networks: LLM-Written Robot Models for Data-Efficient Control from One Video
- **SOP Score:** 23
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +17 | Hardware +4 | Code +0 | cs.RO +2
- **Keywords:** quadruped, locomotion, manipulation, reinforcement learning, robot
- **Zotero:** 待入库
- **Abstract:** Robot controllers are typically trained either in a high-fidelity physics simulator or through extensive online interaction with the physical system. We investigate a third approach in which a large language model (LLM) observes a short demonstration video and writes a compact, differentiable physical model of the robot as equations in code.
- 📄 [arXiv](https://arxiv.org/abs/2612.16265) | 📥 [PDF](https://arxiv.org/pdf/2612.16265.pdf)

---

### 2. Model-Based Reinforcement Learning Through Hybrid Transitions
- **SOP Score:** 21
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +15 | Hardware +4 | Code +0 | cs.RO +2
- **Keywords:** humanoid, quadruped, reinforcement learning, robot, MuJoCo
- **Zotero:** 待入库
- **Abstract:** First-order model-based reinforcement learning (MBRL) trains robot policies efficiently by propagating gradients through a differentiable simulator. Contact-rich dynamics, however, are hybrid, and even a soft-contact simulator such as MuJoCo switches on contact forces abruptly when a contact engages. For a given policy, a small change in the parameters leads to a small change in the actions that, however, triggers a corresponding shift in contact times.
- 📄 [arXiv](https://arxiv.org/abs/2612.17195) | 📥 [PDF](https://arxiv.org/pdf/2612.17195.pdf)

---

### 3. Asynchronous Sim-Real Co-training for On-Policy Robot Learning with Limited Real Hardware
- **SOP Score:** 20
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +14 | Hardware +4 | Code +0 | cs.RO +2
- **Keywords:** robot learning, robot policy, manipulation, robot
- **Zotero:** 待入库
- **Abstract:** Improving an already capable robot policy through online interaction is challenging when only a single physical robot is available. While simulation can supply parallel rollouts, physical collection is slow and intermittently interrupted by resets and operator feedback, complicating PPO-style fine-tuning that requires both real-world grounding and fresh on-policy data.
- 📄 [arXiv](https://arxiv.org/abs/2612.16584) | 📥 [PDF](https://arxiv.org/pdf/2612.16584.pdf)

---

### 4. ContactFlow: A video action conditioning that transfers across embodiments
- **SOP Score:** 17
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +12 | Hardware +0 | Code +3 | cs.RO +2
- **Keywords:** sim-to-real, manipulation, world model, robot
- **Zotero:** 待入库
- **Abstract:** We propose ContactFlow, an embodiment-agnostic action representation for video world models that encodes manipulation through the spatiotemporal trajectories of 3D contact points between an actor and the environment. We introduce the ContactFlow-335K dataset and a cross-embodiment benchmark, where a ContactFlow-conditioned video world model outperforms published world models zero-shot.
- 📄 [arXiv](https://arxiv.org/abs/2607.26579) | 📥 [PDF](https://arxiv.org/pdf/2607.26579.pdf)

---

### 5. BriLL: Bridging the Perception Gap in LiDAR Height Maps for Humanoid Locomotion
- **SOP Score:** 16
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +14 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** humanoid, locomotion, terrain, robot
- **Zotero:** 待入库
- **Abstract:** Humanoid robots require reliable terrain perception when traversing complex terrains such as stairs, high platforms, and gaps. Light detection and ranging (LiDAR) height maps can provide structured terrain information, but point cloud noise, occlusion, and odometry drift cause real-world height maps to deviate from simulation inputs, degrading foot-placement accuracy and locomotion stability.
- 📄 [arXiv](https://arxiv.org/abs/2612.16671) | 📥 [PDF](https://arxiv.org/pdf/2612.16671.pdf)

---

### 6. DoS-VLA: Distilling Optimized Safety Policies into Vision-Language-Action Models
- **SOP Score:** 16
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +14 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** flow matching, manipulation, VLA, reinforcement learning
- **Zotero:** 待入库
- **Abstract:** Vision-Language-Action (VLA) models have demonstrated strong capabilities in robotic manipulation, but ensuring safety while maintaining task performance remains challenging. Existing runtime safety filters typically enforce geometric constraints by minimizing deviations from nominal actions, yet lack explicit guidance for advancing the task when those actions are obstructed.
- 📄 [arXiv](https://arxiv.org/abs/2612.17024) | 📥 [PDF](https://arxiv.org/pdf/2612.17024.pdf)

---

### 7. YOMO: You Only Move Once - Grasping While Moving
- **SOP Score:** 16
- **SOP 评分证据:** Venue +10 | Institution +0 | Keywords +4 | Hardware +0 | Code +0 | cs.RO +2
- **Venue:** ICRA
- **Keywords:** grasping, robot
- **Zotero:** 待入库
- **Abstract:** In a conventional stop-and-grasp sequence, the arm approaches an object, stops while the gripper closes, and then carries the object to its destination. To overlap acquisition with transport, we present YOMO (You Only Move Once), a strategy that coordinates a fixed-base manipulator with an octopus-inspired soft gripper.
- 📄 [arXiv](https://arxiv.org/abs/2612.16229) | 📥 [PDF](https://arxiv.org/pdf/2612.16229.pdf)

---

### 8. AssetWeave: Closing the Asset-to-Data Loop for Contact-Rich Robot Learning
- **SOP Score:** 14
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +12 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** robot learning, manipulation, world model, robot
- **Zotero:** 待入库
- **Abstract:** Simulation scales contact-rich manipulation data, yet prevailing workflows often fix assets and sensors upfront and feed rollouts one-way into training. Simplified assets may omit internal load paths, costly tactile models do not necessarily improve task-state recovery, and data collection may overlook evolving learning needs.
- 📄 [arXiv](https://arxiv.org/abs/2612.16464) | 📥 [PDF](https://arxiv.org/pdf/2612.16464.pdf)

---

### 9. Live Imitation: Robot Learning in Minutes
- **SOP Score:** 14
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +12 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** robot learning, manipulation, reinforcement learning, robot
- **Zotero:** 待入库
- **Abstract:** Learning a reliable policy for a new manipulation task still takes hours or days of wall-clock time. Prior research has made significant progress optimizing for sample-efficient rather than time-efficient learning, often by collecting offline demonstrations and then using online human interventions and experience to improve the policy with imitation or reinforcement learning (RL).
- 📄 [arXiv](https://arxiv.org/abs/2612.16126) | 📥 [PDF](https://arxiv.org/pdf/2612.16126.pdf)

---

### 10. STARFlow Policy: Learning Robot Actions with Normalizing Flows
- **SOP Score:** 14
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +12 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** humanoid, manipulation, reinforcement learning, robot
- **Zotero:** 待入库
- **Abstract:** We introduce STARFlow Policy, a generative model that uses autoregressive normalizing flows to learn the joint distribution of a robot's next several continuous actions given its observations and task. Building on recent advances in TARFlow-based image generation, we model each action chunk with invertible Transformer blocks that alternate between forward and reverse temporal order. The flow evaluates the exact log-likelihood of a chunk in one pass.
- 📄 [arXiv](https://arxiv.org/abs/2612.16334) | 📥 [PDF](https://arxiv.org/pdf/2612.16334.pdf)

---

### 11. What to Follow in In-Context Imitation Learning
- **SOP Score:** 14
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +12 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** robot policy, manipulation, imitation learning, robot
- **Zotero:** 待入库
- **Abstract:** In-context imitation learning (ICIL) allows a robot policy to perform tasks in a new scene following demonstrations. A demonstration, however, shows many cues that the task may depend on, such as the object the robot handles and its position. When these cues diverge, a policy must decide what to follow: for example, whether to act on the demonstrated object or at the demonstrated position.
- 📄 [arXiv](https://arxiv.org/abs/2612.16879) | 📥 [PDF](https://arxiv.org/pdf/2612.16879.pdf)

---

### 12. Adaptive Arbitration in Command Space for Target Following Under Passability Mismatch
- **SOP Score:** 13
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +11 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** legged robot, locomotion, robot
- **Zotero:** 待入库
- **Abstract:** A legged robot following a person through clutter may encounter passages that the person can traverse but the robot cannot safely negotiate. This passability mismatch creates conflicts between target recovery and obstacle clearance. We propose an adaptive arbitration framework in command space that coordinates analytic forward-yaw following and pretrained lateral avoidance proposals.
- 📄 [arXiv](https://arxiv.org/abs/2612.16210) | 📥 [PDF](https://arxiv.org/pdf/2612.16210.pdf)

---

### 13. Informing the Base Policy with Manipulator State for Coordinated Quadrupedal Loco-Manipulation
- **SOP Score:** 13
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +11 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** locomotion, manipulation, grasping
- **Zotero:** 待入库
- **Abstract:** Loco-manipulation policy learning for quadrupedal manipulators is an important yet challenging problem that requires whole-body coordination. A common learning-based paradigm is hierarchical: a base policy is trained for locomotion and paired with an arm controller, on top of which a higher-level policy generates base and manipulator commands. Such a base policy tracks only its own motion command and has limited awareness of the manipulator state, which limits whole-body coordination.
- 📄 [arXiv](https://arxiv.org/abs/2612.16279) | 📥 [PDF](https://arxiv.org/pdf/2612.16279.pdf)

---

### 14. Brain-VPA: A Unified Eight-Part Cortico-Cerebellar Architecture for Multi-Rate Embodied Control
- **SOP Score:** 12
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +10 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** sim-to-real, VLA, robot, embodied
- **Zotero:** 待入库
- **Abstract:** Monolithic vision-language-action (VLA) models keep a multi-billion-parameter decoder inside the control loop, where batch-one DRAM bandwidth bounds the decision rate: a 3B-parameter FP16 autoregressive decoder on a 68 GB/s edge module needs at least 353 ms for one four-token command. Vision-Predictor-Action (VPA) and Aero-VPA remove language decoding from the loop and run a sub-20M-parameter latent predictor with a two-step flow-matching solver, but their preprints show that such a loop is neit...
- 📄 [arXiv](https://arxiv.org/abs/2612.16461) | 📥 [PDF](https://arxiv.org/pdf/2612.16461.pdf)

---

### 15. CodeScaff: From Agent-Written Programs to Zero-Shot Mobile Bimanual Visuomotor Policies
- **SOP Score:** 12
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +10 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** manipulation, behavior cloning, reinforcement learning, robot
- **Zotero:** 待入库
- **Abstract:** Coding agents can write programs for robotic manipulation, but these programs often rely on precise object poses and struggle to recover when a grasp slips or an object moves unexpectedly. We present CodeScaff, a framework that uses agent-written programs as temporary scaffolds for reinforcement learning. A teacher starts from intermediate states of successful program executions. It imitates a program action only when the critic predicts a higher return than for the teacher's own action.
- 📄 [arXiv](https://arxiv.org/abs/2612.16912) | 📥 [PDF](https://arxiv.org/pdf/2612.16912.pdf)

---

### 16. Reflexshield: force-estimated action blending for compliant humanoid control
- **SOP Score:** 12
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +10 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** humanoid, locomotion
- **Zotero:** 待入库
- **Abstract:** Unexpected contact alters the control requirements while the task objective remains unchanged. Inspired by the human withdrawal reflex, we add a learned safety layer to a loco- motion policy while leaving the nominal policy frozen. The layer estimates a seven-dimensional interaction signal from proprioceptive history, predicts per-joint action-authority co- efficients, and blends the nominal action with a dynamically relaxed target.
- 📄 [arXiv](https://arxiv.org/abs/2612.16264) | 📥 [PDF](https://arxiv.org/pdf/2612.16264.pdf)

---

### 17. A Kresling Origami Locomotor with Adaptive Control for Granular Terrain Mobility
- **SOP Score:** 11
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +9 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** locomotion, terrain, robot
- **Zotero:** 待入库
- **Abstract:** Achieving reliable locomotion on granular terrain is challenging due to uncertain contact forces, terrain deformation, and varying slip conditions. Addressing these challenges requires co-design of the mechanical structure and the control algorithm. In this study, we present a crawling locomotor based on Kresling origami modules, whose geometric parameters enable tailoring of their force-displacement characteristics and associated energy landscapes.
- 📄 [arXiv](https://arxiv.org/abs/2612.15687) | 📥 [PDF](https://arxiv.org/pdf/2612.15687.pdf)

---

### 18. BodyHarness: An Efficient Path Toward General-Purpose Humanoid Autonomy
- **SOP Score:** 11
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +9 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** humanoid, world model, robot
- **Zotero:** 待入库
- **Abstract:** Enabling humanoid robots to perform diverse real-world tasks autonomously often requires carefully designed control hierarchies and large-scale model training, making it costly to deploy these capabilities on new humanoid embodiments. Building on the perception and planning capabilities of pretrained vision-language models (VLMs), we introduce BodyHarness, a simple, unified two-level framework that pairs a pretrained VLM with efficiently trained motor experts for diverse whole-body tasks.
- 📄 [arXiv](https://arxiv.org/abs/2612.16041) | 📥 [PDF](https://arxiv.org/pdf/2612.16041.pdf)

---

### 19. CanonMimic: A Canonical Interface for Zero-Shot Motion Tracking on Unseen Humanoids
- **SOP Score:** 11
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +9 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** humanoid, world model, robot
- **Zotero:** 待入库
- **Abstract:** Whole-body motion tracking serves as a core foundation for humanoid motor skills and control. Yet as humanoid hardware diversifies rapidly, existing trackers still require per-robot training, motivating a single policy that generalizes across morphologies and transfers zero-shot to unseen humanoids. Prior cross-embodiment methods train one conditioned policy on real or generated bodies to absorb all variation across robots.
- 📄 [arXiv](https://arxiv.org/abs/2612.17317) | 📥 [PDF](https://arxiv.org/pdf/2612.17317.pdf)

---

### 20. LabFixer: A Policy-Agnostic Execution Framework for Reliable Embodied Manipulation in Biomedical Laboratories
- **SOP Score:** 11
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +9 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** embodied AI, manipulation, embodied
- **Zotero:** 待入库
- **Abstract:** Embodied AI aims to translate perception and task understanding into physical actions, yet biomedical laboratories pose particular challenges: transparent containers, reflective surfaces, and complex instruments complicate visual grounding and precise interaction. Consequently, even capable manipulation policies may fail to achieve intended physical outcomes when small localization or alignment errors cause missed grasps, misplaced objects, or unintended contact.
- 📄 [arXiv](https://arxiv.org/abs/2612.16223) | 📥 [PDF](https://arxiv.org/pdf/2612.16223.pdf)

---

### 21. MiDiVLA: Pretraining Vision-Language-Action Models with Multi-Scale Decoupled Latent Actions from Internet Videos
- **SOP Score:** 11
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +7 | Hardware +4 | Code +0 | cs.RO +0
- **Keywords:** manipulation, VLA, robot
- **Zotero:** 待入库
- **Abstract:** Vision-language-action (VLA) models are promising for general-purpose robotic manipulation, but their reliance on large-scale teleoperated trajectories limits scalability. We propose \textbf{MiDiVLA}, a framework for learning latent actions from unlabeled Internet videos through multi-scale decoupled dynamics modeling.
- 📄 [arXiv](https://arxiv.org/abs/2612.16918) | 📥 [PDF](https://arxiv.org/pdf/2612.16918.pdf)

---

### 22. REUSE: REgrasping for USE in Task-Conditioned In-Hand Manipulation
- **SOP Score:** 11
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +9 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** manipulation, grasping, VLA
- **Zotero:** 待入库
- **Abstract:** A dexterous hand can change how it holds a tool after picking it up, and tool use often requires it: a claw hammer picked for striking must be rotated in the hand before it can pry, closed scissors must be opened before cutting, and a pencil held eraser-end forward must be flipped before writing. Task-oriented grasping chooses a grasp once, before the pick; in-hand reorientation is given its goal. Neither judges whether the grasp already in the hand fits the instructed use.
- 📄 [arXiv](https://arxiv.org/abs/2612.16579) | 📥 [PDF](https://arxiv.org/pdf/2612.16579.pdf)

---

### 23. TrackBack: Improving Humanoid Motion Executability via Closed-Loop Execution Feedback
- **SOP Score:** 11
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +9 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** humanoid, world model, robot
- **Zotero:** 待入库
- **Abstract:** Recovering physically executable humanoid motions from monocular video offers a scalable path toward robot skill acquisition. However, because reference estimation is decoupled from closed-loop control, even kinematically accurate video estimates frequently drift or lose balance during execution. We introduce TrackBack, a lightweight refinement module that improves the physical executability of humanoid reference motions by backpropagating closed-loop tracking dynamics through a differentiable w...
- 📄 [arXiv](https://arxiv.org/abs/2612.16392) | 📥 [PDF](https://arxiv.org/pdf/2612.16392.pdf)

---

### 24. When Does Tracking Error Matter in UMI? An Empirical Study of Pose Noise and Manipulation Performance
- **SOP Score:** 11
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +9 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** robot learning, manipulation, robot
- **Zotero:** 待入库
- **Abstract:** Data quality is critical to robot learning, encompassing acquisition quality and scene, object, and trajectory diversity. Previous studies primarily focus on increasing data diversity and selecting informative demonstrations, while intrinsic sensing quality remains less explored, with exceptions such as Robo-Fisheye's investigation of camera selection. In this work, we evaluate pose-tracker errors and their effects on policy learning.
- 📄 [arXiv](https://arxiv.org/abs/2612.16040) | 📥 [PDF](https://arxiv.org/pdf/2612.16040.pdf)

---

### 25. Human Demonstrations and RL Data Yield Different Chunking Effectiveness: Activity Sparsity as a Key Indicato
- **SOP Score:** 10
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +8 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** diffusion policy, reinforcement learning
- **Zotero:** 待入库
- **Abstract:** Action chunking has emerged as a promising technique for robotic learning, yet it remains unclear when an action-chunking policy can be more effective. \rev{Our extensive empirical studies reveal a human--RL gap: policies trained on human demonstrations perform well with moderate chunk sizes, whereas those trained on reinforcement learning (RL)-generated data often degrade as the chunk size increases, consistently across Diffusion Policy, ACT, and image-based policies.
- 📄 [arXiv](https://arxiv.org/abs/2612.15903) | 📥 [PDF](https://arxiv.org/pdf/2612.15903.pdf)

---

### 26. OnCue: Reusing a Humanoid Whole-Body Policy for Precision Manipulation
- **SOP Score:** 10
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +8 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** humanoid, manipulation
- **Zotero:** 待入库
- **Abstract:** Whole-body controllers keep humanoids balanced, but adapting them to precision manipulation typically requires retraining. Retraining lower bodies or learning task-specific residuals is costly and range-limited, whereas directly overriding arm joints alters encoder feedback to the base policy and triggers arm-body conflict. We present OnCue, a deployment-time method that reuses a fixed whole-body policy alongside an independent arm controller and optional torso support.
- 📄 [arXiv](https://arxiv.org/abs/2612.16075) | 📥 [PDF](https://arxiv.org/pdf/2612.16075.pdf)

---

### 27. Efficient mmWave Perception for Through-Occlusion Robotic Retrieval
- **SOP Score:** 9
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +3 | Hardware +4 | Code +0 | cs.RO +2
- **Keywords:** manipulation
- **Zotero:** 待入库
- **Abstract:** Robots are expected to retrieve and manipulate items in fully occluded or cluttered settings, e.g., in warehouses, manufacturing plants, and homes. However, today's robots perceive their surroundings mainly with cameras, which are inherently limited to the line of sight. This paper introduces mmGrasp, a robotic system that can see through occlusions and retrieve fully occluded objects using a commercial off-the-shelf millimeter-wave (mmWave) radar.
- 📄 [arXiv](https://arxiv.org/abs/2612.16163) | 📥 [PDF](https://arxiv.org/pdf/2612.16163.pdf)

---

### 28. FORM-HOI: A Large-Scale 4D Dataset and Markerless Pipeline for Human-Object Interactions
- **SOP Score:** 9
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +9 | Hardware +0 | Code +0 | cs.RO +0
- **Keywords:** humanoid, manipulation, robot
- **Zotero:** 待入库
- **Abstract:** Learning to reconstruct, forecast, and imitate human-object interactions (HOI) requires 4D data that records how both the person and the object move. Existing 4D HOI datasets, however, remain small, because they rely on markers, wearable sensors, or manual annotation. We introduce FORM-HOI, a large-scale 4D HOI dataset captured without markers or wearable sensors, with 43.6 hours of multiview stereo video of 50 subjects interacting with 96 everyday objects.
- 📄 [arXiv](https://arxiv.org/abs/2612.15683) | 📥 [PDF](https://arxiv.org/pdf/2612.15683.pdf)

---

### 29. Generative Action Synthesis: Inferring Robot Actions from Kinematic Demonstrations
- **SOP Score:** 9
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +7 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** manipulation, grasping, robot
- **Zotero:** 待入库
- **Abstract:** For dexterous hands, kinematic demonstrations from motion-capture gloves and DexUMI-style exoskeletons are easier and faster to collect than demonstrations collected via robot teleoperation, but they record only observed hand motion, not the corresponding joint commands. This missing information is crucial during contact, when applying forces to objects or the environment requires joint commands to differ from the hand's observed configuration.
- 📄 [arXiv](https://arxiv.org/abs/2612.17334) | 📥 [PDF](https://arxiv.org/pdf/2612.17334.pdf)

---

### 30. Real-Time VLAs with World Model Foresight
- **SOP Score:** 9
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +7 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** VLA, world model, robot
- **Zotero:** 待入库
- **Abstract:** The high inference latency of vision-language-action (VLA) policies remains a major obstacle to real-time robot control. Asynchronous action chunking overlaps VLA inference with robot execution, but each new chunk is still planned from a stale visual observation, causing observation-execution misalignment. We propose WM4VLA, a real-time VLA inference framework that mitigates this misalignment by forecasting the execution-time observation.
- 📄 [arXiv](https://arxiv.org/abs/2612.17132) | 📥 [PDF](https://arxiv.org/pdf/2612.17132.pdf)

---

### 31. ReasonGrasp: Grounded Vision-Language Reasoning for Constraint-Aware and Multi-Stage Task-Oriented Grasping
- **SOP Score:** 9
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +7 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** manipulation, grasping, robot
- **Zotero:** 待入库
- **Abstract:** Vision-Language Models (VLMs) offer advanced semantic reasoning for task-oriented robotic grasping but frequently fail in physical execution due to spatial and mechanical hallucinations. This paper introduces a hybrid reasoning framework that bridges high-level semantic logic with low-level geometric precision. The architecture operates across four sequential stages. First, a VLM evaluates scene feasibility and plans pre-grasp operations.
- 📄 [arXiv](https://arxiv.org/abs/2612.16436) | 📥 [PDF](https://arxiv.org/pdf/2612.16436.pdf)

---

### 32. Visual State-Attention Stagnation for Detecting and Escaping VLA Failures
- **SOP Score:** 9
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +7 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** manipulation, VLA, robot
- **Zotero:** 待入库
- **Abstract:** Vision-Language-Action (VLA) models may enable general-purpose robotic manipulation, yet current state of the arts are often trapped in loops of ineffective actions, repeating similar actions from nearly unchanged observations until the execution budget runs out, leading to task failure. Existing approaches to detect or recover from failures typically rely on auxiliary models, labeled failure data, or repeated policy forward passes, limiting their practicality at deployment.
- 📄 [arXiv](https://arxiv.org/abs/2612.16143) | 📥 [PDF](https://arxiv.org/pdf/2612.16143.pdf)

---

### 33. CDO: Conditioning Deformation Operators for Adaptive Multi-Task Trajectory Generation
- **SOP Score:** 8
- **SOP 评分证据:** Venue +5 | Institution +0 | Keywords +1 | Hardware +0 | Code +0 | cs.RO +2
- **Venue:** AAAI
- **Keywords:** robot
- **Zotero:** 待入库
- **Abstract:** Multi-task trajectory generation is a fundamental challenge in robotics, as real-world robots must execute complex sequences of behaviors such as exploration, navigation, and dynamic obstacle avoidance. Yet the offline data available for this are mostly disjoint single-task fragments that lack any multi-task switching annotations, and exhaustively collecting datasets that cover the random combinations of tasks is impractical.
- 📄 [arXiv](https://arxiv.org/abs/2612.16581) | 📥 [PDF](https://arxiv.org/pdf/2612.16581.pdf)

---

### 34. Emelia: An Exploration-Mastery-Distillation Loop for Generalizable Humanoid Locomanipulation
- **SOP Score:** 8
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +6 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** humanoid, robot
- **Zotero:** 待入库
- **Abstract:** Humanoid locomanipulation controllers act largely as reference trackers, so their capability is bounded by their reference library. Yet references from teleoperation, mocap, or generative models are costly, require retargeting, and may fail on the robot. We present Emelia, a self-improving loop that builds a destination-only policy and its robot-executable reference library jointly.
- 📄 [arXiv](https://arxiv.org/abs/2612.16207) | 📥 [PDF](https://arxiv.org/pdf/2612.16207.pdf)

---

### 35. From My Robot to Yours: Turning Local Experience into Transferable Robot Skills
- **SOP Score:** 8
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +6 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** sim-to-real, robot
- **Zotero:** 待入库
- **Abstract:** Robot developers accumulate valuable experience when implementing and debugging tasks. To transfer this experience to a new embodiment, camera, or scene, learning-based approaches typically require new data and retraining of model weights. Instead, we investigate whether coding agents can distill this experience into explicit task skills, which another agent can adapt to a different robot without new data or retraining.
- 📄 [arXiv](https://arxiv.org/abs/2612.17072) | 📥 [PDF](https://arxiv.org/pdf/2612.17072.pdf)

---

### 36. How Far Next: Interaction-Guided Adaptive Action Chunking for Vision-Language-Action Policies
- **SOP Score:** 8
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +6 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** manipulation, VLA
- **Zotero:** 待入库
- **Abstract:** In vision-language-action (VLA) models, action chunking is a key technique for improving robotic manipulation capabilities. However, longer action chunks slow the model's response to new information, whereas shorter chunks are more prone to motion discontinuities due to mode switching. Therefore, selecting the optimal chunk length remains a major challenge.
- 📄 [arXiv](https://arxiv.org/abs/2612.16123) | 📥 [PDF](https://arxiv.org/pdf/2612.16123.pdf)

---

### 37. Learn, Then Edit: LLM-Agent Weight-Space Programming for Continual VLA Learning
- **SOP Score:** 8
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +6 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** manipulation, VLA
- **Zotero:** 待入库
- **Abstract:** Vision-language-action (VLA) policies must keep acquiring skills after deployment, but fine-tuning them on a new task can erase the skills they already have. We present, to the best of our knowledge, the first study of weight-space programming (WSP) for continual learning of VLA manipulation policies, in which a language-model agent reads and edits network weights directly.
- 📄 [arXiv](https://arxiv.org/abs/2612.16706) | 📥 [PDF](https://arxiv.org/pdf/2612.16706.pdf)

---

### 38. Learning When to Stiffen: Online Spine Impedance Scheduling for Quadrupedal Bounding
- **SOP Score:** 8
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +6 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** quadruped, robot
- **Zotero:** 待入库
- **Abstract:** A galloping cheetah arches its back as its legs gather under its body, then straightens it as they stretch out. The back acts as a spring and adds length to every stride. Some legged robots mimic this motion with a flexible spine, but its stiffness is not adjusted in real time. Here we show that adjusting spinal stiffness and damping within the stride makes a bounding quadruped robot faster.
- 📄 [arXiv](https://arxiv.org/abs/2612.16946) | 📥 [PDF](https://arxiv.org/pdf/2612.16946.pdf)

---

### 39. PhAIL: Real-Robot Policy Benchmarking from First Principles
- **SOP Score:** 8
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +6 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** robot policy, robot
- **Zotero:** 待入库
- **Abstract:** Benchmarking physical AI across fast reactive policies, slow-thinking language models, and human teleoperators faces a practical trilemma: fixed task suites require re-running every prior model when tasks are added, pairwise arenas discard tied runs and output shifting Elo scores instead of task completion rates, and raw averages confound policy skill with lucky task or session draws.
- 📄 [arXiv](https://arxiv.org/abs/2612.16633) | 📥 [PDF](https://arxiv.org/pdf/2612.16633.pdf)

---

### 40. SAVER: Leveraging Successful Demonstrations for Anomaly Diagnosis and Factor-Guided VLA Execution Recovery
- **SOP Score:** 8
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +6 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** manipulation, VLA
- **Zotero:** 待入库
- **Abstract:** Recent advances in vision-language-action (VLA) models have demonstrated strong generalization in robotic manipulation, yet long-horizon execution remains vulnerable to perception and control disturbances. Existing monitors detect anomalies but lack physical attribution, while rollback recovery can discard valid progress. Moreover, failure annotations remain costly despite the availability of successful demonstrations.
- 📄 [arXiv](https://arxiv.org/abs/2612.16278) | 📥 [PDF](https://arxiv.org/pdf/2612.16278.pdf)

---

### 41. TouchMeter: Grounding Robotic Reward Models in Physical Interaction Events
- **SOP Score:** 8
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +6 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** manipulation, reinforcement learning
- **Zotero:** 待入库
- **Abstract:** Robotic reward models replace task-specific hand-crafted rewards by estimating manipulation progress from observations, providing dense feedback for reinforcement learning, trajectory ranking, demonstration filtering, and failure detection. However, existing vision-language reward models typically train on coarse temporal or terminal labels that leave intermediate physical interactions unsupervised, causing RGB-only estimators to conflate elapsed arm motion with genuine goal progress and miss lo...
- 📄 [arXiv](https://arxiv.org/abs/2612.17163) | 📥 [PDF](https://arxiv.org/pdf/2612.17163.pdf)

---

## 👀 SOP 关注论文 (5–7.99 分)

- **ExFlow: Learning Executable Control Plans through Rollout-Grounded Training across Diverse World Models** (SOP: 7) [Link](https://arxiv.org/abs/2612.16079)
- **Interactive Navigation for Open-Vocabulary Object Goals in Cluttered Environments** (SOP: 7) [Link](https://arxiv.org/abs/2612.16268)
- **Learning Latent Skills for Hierarchical World Models** (SOP: 7) [Link](https://arxiv.org/abs/2612.16244)
- **LoopROS: A Deployable Embodied Recursive Self-Improvement Framework Based on Logical and Physical Constraints** (SOP: 7) [Link](https://arxiv.org/abs/2612.16642)
- **Think Like Doctor Strange: Marginalizing over Imagined Futures in Latent World-Action Models** (SOP: 7) [Link](https://arxiv.org/abs/2612.16972)
- **DebrisBench: Evaluating and Improving Robotic Grasping and Sorting of Construction and Demolition Waste** (SOP: 6) [Link](https://arxiv.org/abs/2612.16100)
- **DexReach: GPU-Accelerated, Task-Driven Whole-Body Grasp and Contact-Aware Motion Generation with Online Safety Filtering** (SOP: 6) [Link](https://arxiv.org/abs/2612.17331)
- **Edge-Expert VLA: Efficient Multi-View Integration for Vision-Language-Action Models** (SOP: 6) [Link](https://arxiv.org/abs/2612.15996)
- **FACT: Curating Learned Dynamics for MPPI When Most Logs Are Wrong** (SOP: 6) [Link](https://arxiv.org/abs/2612.17272)
- **Flow Model Post-Training as Representation Distribution Matching** (SOP: 6) [Link](https://arxiv.org/abs/2612.16508)
- **FocalRoute: Where to Focus, What to Preserve for Visual Token Compression in Vision-Language-Action Models** (SOP: 6) [Link](https://arxiv.org/abs/2612.16444)
- **FoosBench: A Real-Robot Adversarial Benchmark** (SOP: 6) [Link](https://arxiv.org/abs/2612.15836)
- **Generative Clustering of Irregularly Sampled Time Series with Latent ODEs** (SOP: 6) [Link](https://arxiv.org/abs/2612.16129)
- **GeoAlign-WAM: A 4D World Action Model for Generalizable and Robust Robot Manipulation Using Video Foundation Prior** (SOP: 6) [Link](https://arxiv.org/abs/2612.16256)
- **GeoRefiner: Geometry-Conditioned Plug-and-Play Action Refinement for Vision-Language-Action Models** (SOP: 6) [Link](https://arxiv.org/abs/2612.16438)
- **Kinematic Evaluation of Primate-Derived Finger Length Proportions in Robotic Hands** (SOP: 6) [Link](https://arxiv.org/abs/2612.15985)
- **L2M-RC: Calibration-Free Language-to-Motion Control under Hardware Variation via Residual Reinforcement Learning** (SOP: 6) [Link](https://arxiv.org/abs/2612.17077)
- **Learning Vacancy Flow Fields for Clearance-Aware Online 3D Navigation with Directional Continuity** (SOP: 6) [Link](https://arxiv.org/abs/2612.16977)
- **MIRACLE: A Benchmark for Robot Imitation from Actionless Demonstrations under Embodiment Shift** (SOP: 6) [Link](https://arxiv.org/abs/2612.16936)
- **PyRUA-Coder 1.0: Towards a Real-Time Open-World Robot-Use Agent** (SOP: 6) [Link](https://arxiv.org/abs/2612.17172)
- **REVEAL: Agentic In-Hand Manipulation for Visual Exploration** (SOP: 6) [Link](https://arxiv.org/abs/2612.16866)
- **Surrogate-Guided Reinforcement Learning for Policy Synthesis in Exoskeleton Assistance** (SOP: 6) [Link](https://arxiv.org/abs/2612.16841)
- **Unified-RUA: Unifying Multimodal Reasoning and Continuous Trajectory Generation in a Robot-Use Agent** (SOP: 6) [Link](https://arxiv.org/abs/2612.16356)
- **What Can My Robot Do? Revealing Policy Modes through Guided Diffusion for Shared Autonomy** (SOP: 6) [Link](https://arxiv.org/abs/2612.17166)
- **A Reproducible Multi-Camera Framework for Synchronized Video Acquisition, Calibration, 3D Human Pose Reconstruction, and Markerless Gait Analysis** (SOP: 5) [Link](https://arxiv.org/abs/2612.15574)
- **Adaptive Fast-Slow UAV Navigation with Scene Complexity Awareness** (SOP: 5) [Link](https://arxiv.org/abs/2612.16456)
- **Analytic policy gradients for contact-rich loco-manipulation in soft robots** (SOP: 5) [Link](https://arxiv.org/abs/2612.15864)
- **DriveVerse: Agentic Driving World Modeling for Generation, Simulation and Evaluation** (SOP: 5) [Link](https://arxiv.org/abs/2612.17071)
- **PrimateBench: A Multi-Species Video Benchmark for Fine-Grained Primate Behavior Understanding** (SOP: 5) [Link](https://arxiv.org/abs/2612.16410)
- **UpMimic: Unified Physical Grounding of Heterogeneous Motion and Diverse Shapes in Human-Object Interaction** (SOP: 5) [Link](https://arxiv.org/abs/2612.17239)
- **Warp Your View, Rethink Your Action: Geometry-Predictive VLA for Fine-Grained UAV Navigation** (SOP: 5) [Link](https://arxiv.org/abs/2612.17206)

## 📊 今日统计
- 评分机制: `paper-evaluation-sop-v1`
- 总抓取: 619 篇 | 精选: 41 篇 | 关注: 31 篇 | 过滤: 547 篇
