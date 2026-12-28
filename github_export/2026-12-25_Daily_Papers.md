# 🤖 具身智能/机器人学术日报 (2026-12-25)

## 🏆 SOP 精选论文 (≥ 8 分)

### 1. From Parts to Sim: Bottom-Up Autoregressive Generation of Sim-Ready 3D Assets
- **SOP Score:** 25
- **SOP 评分证据:** Venue +5 | Institution +0 | Keywords +16 | Hardware +4 | Code +0 | cs.RO +0
- **Venue:** ICLR
- **Keywords:** robot learning, sim-to-real, manipulation, robot, embodied, physical simulation
- **Zotero:** 待入库
- **Abstract:** Recent advances in 3D generation have enabled high-quality object synthesis, yet most generated assets remain static, limiting their use in physical simulation and embodied learning. A simulation-ready articulated asset must specify not only its geometry and appearance, but also how its components are organized, how they move, and which physical properties govern their interactions.
- 📄 [arXiv](https://arxiv.org/abs/2612.39800) | 📥 [PDF](https://arxiv.org/pdf/2612.39800.pdf)

---

### 2. COLD: Correcting Open-Loop Dexterous Trajectories from Reinforcement Learning with LLMs and Human Feedback
- **SOP Score:** 22
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +20 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** dexterous manipulation, sim-to-real, manipulation, grasping, reinforcement learning, robot
- **Zotero:** 待入库
- **Abstract:** Dexterous trajectories learned by reinforcement learning in simulation often fail on the real robot because of small contact and alignment errors. They are easy to see but hard to turn into corrections of a high-dimensional joint trajectory. We present COLD, which corrects such trajectories with a large language model and human feedback, without retraining the policy.
- 📄 [arXiv](https://arxiv.org/abs/2612.41132) | 📥 [PDF](https://arxiv.org/pdf/2612.41132.pdf)

---

### 3. A Differentiable Stabilization Layer for Blind Quadruped Stair Locomotion
- **SOP Score:** 21
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +15 | Hardware +4 | Code +0 | cs.RO +2
- **Keywords:** quadruped, locomotion, reinforcement learning, robot, Isaac Lab
- **Zotero:** 待入库
- **Abstract:** Blind quadruped locomotion has achieved strong robustness through reinforcement learning, but many existing policies rely on implicit latent representations whose physical meaning is difficult to inspect. During stair ascent, this makes it difficult to distinguish how the controller uses current foot contacts and anticipated changes in support.
- 📄 [arXiv](https://arxiv.org/abs/2612.40524) | 📥 [PDF](https://arxiv.org/pdf/2612.40524.pdf)

---

### 4. From Policies to Systems: Characterizing and Optimizing Embodied AI Execution with EmbodiedPerf
- **SOP Score:** 21
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +19 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** humanoid, whole-body control, embodied AI, manipulation, embodied
- **Zotero:** 待入库
- **Abstract:** Embodied AI policies are increasingly capable, but their growing computational demands strain robots' limited onboard compute and energy budgets. Improving efficiency requires a systematic understanding of execution costs and bottlenecks. Yet existing evaluations (1) lack comparable measurement, (2) overlook co-execution interference between high-level policies and low-level control, and (3) often use inference metrics as a proxy for task-level efficiency.
- 📄 [arXiv](https://arxiv.org/abs/2612.40954) | 📥 [PDF](https://arxiv.org/pdf/2612.40954.pdf)

---

### 5. AWKN-Mark: A Stage-Level Benchmark for Whole-Body Humanoid Loco-Manipulation with Real-to-Sim Validation
- **SOP Score:** 20
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +14 | Hardware +4 | Code +0 | cs.RO +2
- **Keywords:** humanoid, locomotion, manipulation, robot
- **Zotero:** 待入库
- **Abstract:** Humanoids must coordinate locomotion, balance, and object manipulation throughout long-horizon tasks. To guide policy improvement and selection, simulation benchmarks must reveal differences in performance that whole-task success rates obscure and reflect how policies compare on real robots. We introduce AWKN-Mark, the first diagnostic simulation benchmark for whole-body loco-manipulation on the EngineAI T800 Pro. It comprises 18 tasks, 62 scored stages, and 1,800 teleoperated demonstrations.
- 📄 [arXiv](https://arxiv.org/abs/2612.41209) | 📥 [PDF](https://arxiv.org/pdf/2612.41209.pdf)

---

### 6. ProDigi: Towards Generalized Dexterous Manipulation with Agentic Policies
- **SOP Score:** 17
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +15 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** dexterous manipulation, manipulation, grasping, motion planning, robot
- **Zotero:** 待入库
- **Abstract:** Recent work shows that agents based on large language models can act as robot policies that plan movements and adapt them through visual feedback. These results use robots with parallel grippers, and it remains unclear whether the approach extends to dexterous manipulation, where an agent must coordinate multiple joints across the arms, hands and torso. We present ProDigi, an agentic policy for bimanual dexterous manipulation.
- 📄 [arXiv](https://arxiv.org/abs/2612.41434) | 📥 [PDF](https://arxiv.org/pdf/2612.41434.pdf)

---

### 7. SplatWorlds: Scaling Visual Environment Diversity with 3D Gaussian Splatting World Model for Generalizable Robot Manipulation
- **SOP Score:** 17
- **SOP 评分证据:** Venue +5 | Institution +0 | Keywords +10 | Hardware +0 | Code +0 | cs.RO +2
- **Venue:** AAAI
- **Keywords:** manipulation, VLA, world model, robot
- **Zotero:** 待入库
- **Abstract:** Vision-language-action (VLA) models and visuomotor policies have advanced robot manipulation, yet their generalization to unseen environments remains limited by the lack of environment diversity in training data. Real-world data collection is costly, while existing synthetic data generation approaches often struggle to simultaneously achieve environment diversity, visual realism, scalability, and efficiency.
- 📄 [arXiv](https://arxiv.org/abs/2612.40948) | 📥 [PDF](https://arxiv.org/pdf/2612.40948.pdf)

---

### 8. LoopRUA: A Self-Improving Robot-Use Agent: the Winning Solution to PhyRC 2027 Phase 1
- **SOP Score:** 16
- **SOP 评分证据:** Venue +10 | Institution +0 | Keywords +4 | Hardware +0 | Code +0 | cs.RO +2
- **Venue:** ICRA
- **Keywords:** manipulation, robot
- **Zotero:** 待入库
- **Abstract:** Robot-use agents (RUAs), which operate a robot through its sensors and actuators, have demonstrated tabletop, dexterous, and household manipulation, including folding garments on a table, yet little research has examined how they manipulate deformable objects with two coordinated robots. We present LoopRUA, a robot-use agent that improves a program through recursive self-improvement (RSI) on a long-horizon task in which two mobile manipulators dress a seated manikin in a T-shirt.
- 📄 [arXiv](https://arxiv.org/abs/2612.40549) | 📥 [PDF](https://arxiv.org/pdf/2612.40549.pdf)

---

### 9. PPATO: Whole-Body Trajectory Optimization with a Tracking-Policy Prior for Humanoid-Object Interaction
- **SOP Score:** 16
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +14 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** humanoid, locomotion, manipulation, robot
- **Zotero:** 待入库
- **Abstract:** Physics-based retargeting of human motions provides dynamically feasible trajectories as high quality training data for general robot control, but retargeting whole-body motions that involve human-object interaction is difficult. Trajectory optimization, the main approach to this problem, has so far worked mostly on hand-only manipulation clips or full-body motions without objects.
- 📄 [arXiv](https://arxiv.org/abs/2612.41247) | 📥 [PDF](https://arxiv.org/pdf/2612.41247.pdf)

---

### 10. Semi-Supervised Inverse Dynamics Models: Labeling Human Videos with Robot Actions
- **SOP Score:** 15
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +9 | Hardware +4 | Code +0 | cs.RO +2
- **Keywords:** robot learning, manipulation, robot
- **Zotero:** 待入库
- **Abstract:** Human videos are a promising source of diverse and scalable data for vision-based robot learning, but they lack the action labels required to train robot policies. An inverse dynamics model (IDM), which infers the action between consecutive observations, can recover these labels. However, IDMs are typically trained on limited robot datasets, and the embodiment gap between humans and robots limits their accuracy on human videos.
- 📄 [arXiv](https://arxiv.org/abs/2612.40520) | 📥 [PDF](https://arxiv.org/pdf/2612.40520.pdf)

---

### 11. SSPARC: Stable Streaming Parallel Text-to-Motion Humanoid Robot Controller
- **SOP Score:** 15
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +9 | Hardware +4 | Code +0 | cs.RO +2
- **Keywords:** humanoid, world model, robot
- **Zotero:** 待入库
- **Abstract:** Natural language offers an intuitive interface for controlling humanoid robots, yet real-world interaction demands more than executing isolated prompts: a robot must incorporate newly arriving instructions on the fly while concurrently coordinating independent actions across body parts. However, existing generator-tracker approaches still face two key limitations: kinematic motion generators struggle to jointly support streaming and multi-track composition directly in robot space without retarge...
- 📄 [arXiv](https://arxiv.org/abs/2612.39819) | 📥 [PDF](https://arxiv.org/pdf/2612.39819.pdf)

---

### 12. SteerWBC: Precise and Steerable Whole-Body Control for Humanoids
- **SOP Score:** 15
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +13 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** humanoid, whole-body control, manipulation
- **Zotero:** 待入库
- **Abstract:** Humanoid manipulation data remains scarce, while demonstrations from human hands, hand-held grippers, and other robots are far more abundant. Reusing these sources for humanoids requires a whole-body controller that executes sparse 6D keypoint trajectories with millimeter-level precision and coordinated body support.
- 📄 [arXiv](https://arxiv.org/abs/2612.40660) | 📥 [PDF](https://arxiv.org/pdf/2612.40660.pdf)

---

### 13. WorldPACE: Physically Aligned Post-Training for Reliable World Modeling
- **SOP Score:** 15
- **SOP 评分证据:** Venue +5 | Institution +0 | Keywords +8 | Hardware +0 | Code +0 | cs.RO +2
- **Venue:** CVPR
- **Keywords:** manipulation, world model, robot, embodied
- **Zotero:** 待入库
- **Abstract:** World models are rapidly emerging as a foundation for embodied intelligence, enabling candidate robot behaviors to be simulated and evaluated. However, perceptually realistic prediction do not guarantee physically fidelity: current models frequently hallucinate contact dynamics, object state transitions, and task execution boundaries. Existing methods provide limited supervision of how real dynamics evolve and insufficiently constrain physical consistency.
- 📄 [arXiv](https://arxiv.org/abs/2612.40834) | 📥 [PDF](https://arxiv.org/pdf/2612.40834.pdf)

---

### 14. DexTrust: Learning Dexterous Manipulation from Noisy Hand-Object Estimates in Monocular Videos
- **SOP Score:** 14
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +12 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** dexterous manipulation, manipulation, reinforcement learning, robot
- **Zotero:** 待入库
- **Abstract:** Learning dexterous manipulation from human videos is important for scaling robot skills. A common approach estimates the hand and object poses from a monocular video and learns the task with reinforcement learning (RL) in simulation. However, the estimated poses are inevitably noisy, and residual errors can remain even after reference refinement.
- 📄 [arXiv](https://arxiv.org/abs/2612.40788) | 📥 [PDF](https://arxiv.org/pdf/2612.40788.pdf)

---

### 15. EquiKey: Object-Centric SE(3)-Equivariant Keypose Guidance for One-Shot VLA Adaptation
- **SOP Score:** 14
- **SOP 评分证据:** Venue +5 | Institution +0 | Keywords +7 | Hardware +0 | Code +0 | cs.RO +2
- **Venue:** ICLR
- **Keywords:** manipulation, VLA, robot
- **Zotero:** 待入库
- **Abstract:** Vision-Language-Action (VLA) models acquire broad semantic and visuomotor priors from large-scale robot data, yet adapting them to novel manipulation tasks remains challenging when only a single demonstration is available. In particular, a generalist VLA may recognize task-relevant objects and reuse familiar motor skills while still failing to infer the precise three-dimensional configurations required for successful execution.
- 📄 [arXiv](https://arxiv.org/abs/2612.40587) | 📥 [PDF](https://arxiv.org/pdf/2612.40587.pdf)

---

### 16. LeanRetarget: Are We Overcomplicating Physics-Based Dexterous Retargeting?
- **SOP Score:** 14
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +12 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** dexterous manipulation, manipulation, reinforcement learning, robot
- **Zotero:** 待入库
- **Abstract:** Physics-based retargeting turns human demonstrations into physically feasible robot interactions, enabling scalable data generation for dexterous manipulation. To address the high-dimensional, nonconvex optimization problem of contact-rich hand-object interactions, existing methods have introduced increasingly complex training mechanisms, such as dynamics curricula and various forms of contact supervision, that reshape or augment the problem.
- 📄 [arXiv](https://arxiv.org/abs/2612.40583) | 📥 [PDF](https://arxiv.org/pdf/2612.40583.pdf)

---

### 17. YanLing: Contact-Centric Humanoid Skill Learning from Language and Human Demonstrations
- **SOP Score:** 14
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +9 | Hardware +0 | Code +3 | cs.RO +2
- **Keywords:** humanoid, grasping, robot
- **Zotero:** 待入库
- **Abstract:** YanLing turns language requests and human demonstrations into whole-body humanoid skills. It represents each interaction through contacts between the robot and moving surfaces. These contacts guide dexterous retargeting, let a single demonstration support multiple approaches and layouts, and provide targets for object-conditioned control. Across 47 object types in GRAB, YanLing completes 84.5% of guided tabletop replays (153 of 181).
- 📄 [arXiv](https://arxiv.org/abs/2612.41243) | 📥 [PDF](https://arxiv.org/pdf/2612.41243.pdf)

---

### 18. JASPER: Joint Action-State Prediction with Embedding Regularization
- **SOP Score:** 13
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +11 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** diffusion policy, manipulation, world model
- **Zotero:** 待入库
- **Abstract:** World-action models (WAMs) mostly use future prediction as a training signal and report limited benefit from imagining the future at test time. We argue that this stems from two design choices: frozen encoders, whose representations are not shaped by prediction, and action-conditioned predictors, which restrict imagination to the outcomes of candidate actions.
- 📄 [arXiv](https://arxiv.org/abs/2612.40588) | 📥 [PDF](https://arxiv.org/pdf/2612.40588.pdf)

---

### 19. LitchiCore: A Task-Oriented Physics Engine for Real-to-Sim-to-Real Robot Learning
- **SOP Score:** 13
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +11 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** robot learning, sim-to-real, robot
- **Zotero:** 待入库
- **Abstract:** Simulation is to physical AI what a coding environment is to software agents: the place where ideas are run, tested, and improved. Its value depends on whether what a robot learns in simulation still works on real hardware, and that depends on whether the simulator captures the physics and sensing each task relies on. We present LitchiCore, the engine and development harness behind the Litchi simulators, built on two ideas.
- 📄 [arXiv](https://arxiv.org/abs/2612.40699) | 📥 [PDF](https://arxiv.org/pdf/2612.40699.pdf)

---

### 20. R3M-WAM: Rethinking End-to-End Memory Supervision for History-Dependent Robotic Manipulation
- **SOP Score:** 13
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +11 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** flow matching, manipulation, VLA
- **Zotero:** 待入库
- **Abstract:** Robotic manipulation is inherently partially observable: similar observations may require different actions depending on interaction history. Many existing vision-language-action (VLA) and world-action model (WAM) policies learn action generation primarily through action-denoising objectives (e.g., diffusion or flow matching), and memory-augmented extensions often inherit these objectives when fine-tuned end-to-end.
- 📄 [arXiv](https://arxiv.org/abs/2612.40741) | 📥 [PDF](https://arxiv.org/pdf/2612.40741.pdf)

---

### 21. Constrained Chunking: Online Policy Optimization for Contact-Rich Manipulation via Inference-Time Refinement
- **SOP Score:** 12
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +10 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** manipulation, imitation learning, reinforcement learning, robot
- **Zotero:** 待入库
- **Abstract:** Contact-rich manipulation is challenging for autonomous learning because complex contact dynamics can turn small pose errors into large interaction forces. Existing methods struggle to balance efficiency and safety: imitation learning depends on expert data and suffers from distribution shift; risk-neutral reinforcement learning (RL) can generate hardware-damaging forces; and safe RL can become unstable or over-conservative under non-convex contact constraints.
- 📄 [arXiv](https://arxiv.org/abs/2612.40531) | 📥 [PDF](https://arxiv.org/pdf/2612.40531.pdf)

---

### 22. PiP-X revisited: Online global feedback motion planning in dynamic workspaces using forward reachable funnels
- **SOP Score:** 12
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +7 | Hardware +0 | Code +3 | cs.RO +2
- **Keywords:** robot navigation, motion planning, robot
- **Zotero:** 待入库
- **Abstract:** Computing kinodynamically feasible motion plans and repairing them on-the-fly as the environment changes is a challenging, yet relevant problem in robot navigation. We propose an online sampling-based motion replanning algorithm using finite-time invariant sets, commonly referred to as `funnels'. We combine concepts from dynamical systems analysis, sampling-based planning, and graph-search methods to create a single framework that enables long-horizon feedback motion planning with online replann...
- 📄 [arXiv](https://arxiv.org/abs/2612.40079) | 📥 [PDF](https://arxiv.org/pdf/2612.40079.pdf)

---

### 23. RUA-R1: Scaling Reinforcement Learning across Heterogeneous Simulators for Robot-Use Agents
- **SOP Score:** 12
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +7 | Hardware +0 | Code +3 | cs.RO +2
- **Keywords:** manipulation, reinforcement learning, robot
- **Zotero:** 待入库
- **Abstract:** Recent advances in robot-use agents (RUAs) show that vision-language models can learn manipulation via online reinforcement learning (RL) without costly teacher demonstrations. Yet scaling tasks within a single simulator still shares one physical model; training across simulators introduces variations in appearance, dynamics, and embodiment that complicate exploration and training, but can improve generalization. We introduce RUA-R1, a generalist RUA trained from Qwen3.
- 📄 [arXiv](https://arxiv.org/abs/2612.41437) | 📥 [PDF](https://arxiv.org/pdf/2612.41437.pdf)

---

### 24. Contact Force on Demand: A Factored Diffusion Policy with Closed-Loop Compliant Execution
- **SOP Score:** 11
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +9 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** diffusion policy, manipulation, robot
- **Zotero:** 待入库
- **Abstract:** Contact-rich manipulation tasks, such as wiping and polishing, require the robot to apply a contact force that depends on the material and on the surface. Therefore, demonstrations of a single task often contain several distinct force strategies. However, a diffusion policy trained on such demonstrations gives no direct control over the force it applies.
- 📄 [arXiv](https://arxiv.org/abs/2612.40440) | 📥 [PDF](https://arxiv.org/pdf/2612.40440.pdf)

---

### 25. GRAM: Geometric Relational Action Model for Robotic Manipulation
- **SOP Score:** 11
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +9 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** humanoid, manipulation, robot
- **Zotero:** 待入库
- **Abstract:** Recent Vision-Language-Action models have achieved strong robotic manipulation performance by predicting future visual goals to guide action generation through inverse dynamics. However, we find that policies learn shortcuts from visual-goal conditioning that limit spatial generalization, and these shortcuts continue to dominate even when additional geometric information is provided.
- 📄 [arXiv](https://arxiv.org/abs/2612.40603) | 📥 [PDF](https://arxiv.org/pdf/2612.40603.pdf)

---

### 26. Hi-H2H: Human Motion Mid-Training for Data-Efficient Humanoid Learning
- **SOP Score:** 11
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +9 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** humanoid, manipulation, robot
- **Zotero:** 待入库
- **Abstract:** Learning long-horizon whole-body loco-manipulation requires diverse, temporally coherent demonstrations that are costly to collect through humanoid teleoperation. While internet data offer a scalable alternative, effective transfer requires both visual and motion alignment with target tasks. We propose Hi-H2H, a framework that introduces task-oriented human data as an intermediate training stage between policy pretraining and real-robot post-training.
- 📄 [arXiv](https://arxiv.org/abs/2612.40758) | 📥 [PDF](https://arxiv.org/pdf/2612.40758.pdf)

---

### 27. Inference-Time Attention Manipulation
- **SOP Score:** 11
- **SOP 评分证据:** Venue +5 | Institution +0 | Keywords +3 | Hardware +0 | Code +3 | cs.RO +0
- **Venue:** ICLR
- **Keywords:** manipulation
- **Zotero:** 待入库
- **Abstract:** Open-weight language models expose their internal computation at inference time, creating a safety surface that is not captured by robustness to adversarial prompts alone. We introduce a novel white-box threat model based on region-level attention manipulation, which tests refusal behavior by steering or cutting attention between semantic regions of a conversation.
- 📄 [arXiv](https://arxiv.org/abs/2612.39943) | 📥 [PDF](https://arxiv.org/pdf/2612.39943.pdf)

---

### 28. Learning Snake Robot Locomotion over Challenging Terrain with Adversarial Motion Priors
- **SOP Score:** 11
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +9 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** locomotion, terrain, robot
- **Zotero:** 待入库
- **Abstract:** Snake robots can access confined environments, but conventional geometric controllers often require terrain-specific gait design and parameter tuning. We present a reinforcement-learning framework that incorporates an analytic 3D-pedal wave as an adversarial motion prior. We also introduce Snake Base Estimator, which provides a stable whole-body state representation for privileged training. The resulting single policy traverses challenging terrain without explicit gait switching.
- 📄 [arXiv](https://arxiv.org/abs/2612.40509) | 📥 [PDF](https://arxiv.org/pdf/2612.40509.pdf)

---

### 29. MF-OPD: On-Policy Distillation for Multi-Task Flow VLAs
- **SOP Score:** 11
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +9 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** manipulation, VLA, reinforcement learning
- **Zotero:** 待入库
- **Abstract:** Vision-language-action (VLA) models have recently achieved remarkable progress through large-scale pretraining followed by supervised fine-tuning and reinforcement learning, particularly with the emergence of flow-based policies. However, existing post-training methods primarily optimize individual manipulation tasks and struggle to extend to multi-task settings.
- 📄 [arXiv](https://arxiv.org/abs/2612.41128) | 📥 [PDF](https://arxiv.org/pdf/2612.41128.pdf)

---

### 30. What Should We Collect Next? Budget-Aware Data Mixture Allocation for Policy Hill Climbing
- **SOP Score:** 11
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +9 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** humanoid, VLA, robot
- **Zotero:** 待入库
- **Abstract:** Robot policies are often improved through hill climbing, an iterative process of collecting new demonstration data, updating the policy, and evaluating it. Each hill-climbing step typically has a limited collection budget, and some demonstrations cost substantially more to obtain than others. Collecting data uniformly across available demonstration sources can be inefficient. Sources may differ in task type, demonstrator proficiency, or collection environment (simulation vs. real world).
- 📄 [arXiv](https://arxiv.org/abs/2612.39999) | 📥 [PDF](https://arxiv.org/pdf/2612.39999.pdf)

---

### 31. WSP4VLA: Cross-Task Generalization in Weight Space Programming for Vision-Language-Action Models
- **SOP Score:** 11
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +9 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** robot learning, VLA, robot
- **Zotero:** 待入库
- **Abstract:** In Weight Space Programming, a large language model writes a program that computes a weight update. To assess the potential of this approach for efficient and stable robot learning, we test how well edits transfer across tasks and which skills the robot retains. We study a program that edits one visual projection in a vision-language-action policy. It uses the projection's original output on a clean image as the target for a perturbed image of the same state.
- 📄 [arXiv](https://arxiv.org/abs/2612.41035) | 📥 [PDF](https://arxiv.org/pdf/2612.41035.pdf)

---

### 32. Virtual Hand: Test-Time Grasp Canonicalization for Sim-Trained VLAs in Precision Insertion
- **SOP Score:** 10
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +8 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** sim-to-real, VLA
- **Zotero:** 待入库
- **Abstract:** Simulation offers scalable demonstrations for precision insertion, but vision-language-action (VLA) policies fine-tuned on them face two sim-to-real gaps, namely an appearance gap and an in-hand offset that long parts amplify until insertion fails. An intuitive fix rotates the gripper to align the part with the socket. However, it fails even in simulation, since the rotated gripper is out-of-distribution.
- 📄 [arXiv](https://arxiv.org/abs/2612.40013) | 📥 [PDF](https://arxiv.org/pdf/2612.40013.pdf)

---

### 33. $η_0$: On the Emergence of Robot Use Capabilities in Agentic Models
- **SOP Score:** 9
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +4 | Hardware +0 | Code +3 | cs.RO +2
- **Keywords:** VLA, robot
- **Zotero:** 待入库
- **Abstract:** We introduce $\eta_0$ (ETA0), a 27B agentic model for robot use. In the ETA System, $\eta_0$ controls simulated and physical robots through a shared interface called OpenETA. Given a goal, the model decides what to measure and how to move the robot, then uses the result of each motion to revise its plan. To study which capabilities emerge from simulated experience alone, we fine-tune the base model directly on 2,083 successful trajectories from 38 LIBERO tasks.
- 📄 [arXiv](https://arxiv.org/abs/2612.40976) | 📥 [PDF](https://arxiv.org/pdf/2612.40976.pdf)

---

### 34. Duo-Branch Fuzzy System via DDPG with Shared Rewards for Batch and Neighbor Decisions in Motion Planning
- **SOP Score:** 9
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +7 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** manipulation, motion planning, robot
- **Zotero:** 待入库
- **Abstract:** Robot motion planning often involves searching high-dimensional, continuous configuration spaces. Popular informed planners such as Batch Informed Trees (BIT*) build graphs from batches of sampled states to prioritize candidate connections. However, valid states are hard to sample in narrow passages, and standard rules for batch size and neighbor count ignore where samples lie in obstacles, even though those samples provide problem-specific information about obstacles.
- 📄 [arXiv](https://arxiv.org/abs/2612.40455) | 📥 [PDF](https://arxiv.org/pdf/2612.40455.pdf)

---

### 35. MoRA-World: A World Robots Can Practice In
- **SOP Score:** 9
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +9 | Hardware +0 | Code +0 | cs.RO +0
- **Keywords:** robot learning, manipulation, robot
- **Zotero:** 待入库
- **Abstract:** Robot learning depends on environments in which to collect data, train policies, and evaluate their performance. On real robots, hardware costs and repeated scene resets make it difficult to run many trials in parallel. We present MoRA-World, a hybrid neural simulator that combines video generation with explicit 3D guidance ranging from projected gripper trajectories to full simulated scenes.
- 📄 [arXiv](https://arxiv.org/abs/2612.40964) | 📥 [PDF](https://arxiv.org/pdf/2612.40964.pdf)

---

### 36. MOSAIC: Multi-task Orchestration via Sparse Atomic Interpolated Control
- **SOP Score:** 9
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +9 | Hardware +0 | Code +0 | cs.RO +0
- **Keywords:** robot learning, manipulation, robot
- **Zotero:** 待入库
- **Abstract:** Multi-task robot learning is not limited only by policy capacity, but also by the structure through which tasks share control. Dense sharing couples incompatible task dynamics in a common pathway, while expert isolation reduces transfer and scales poorly. We introduce MOSAIC, a sparse basis-sharing framework for scalable multi-task manipulation.
- 📄 [arXiv](https://arxiv.org/abs/2612.40343) | 📥 [PDF](https://arxiv.org/pdf/2612.40343.pdf)

---

### 37. NetScribe: Learning to Write Robot Policy Networks from Expert Networks
- **SOP Score:** 9
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +9 | Hardware +0 | Code +0 | cs.RO +0
- **Keywords:** robot policy, manipulation, robot
- **Zotero:** 待入库
- **Abstract:** Large language models (LLMs) enable zero-shot robotic control without task-specific training: given a language instruction, they either synthesize a control program or directly predict end-effector poses. While effective for quasi-static pick-and-place, both paradigms break down on dynamic and fine-grained manipulation, where the robot must react continuously to visual feedback at every control step.
- 📄 [arXiv](https://arxiv.org/abs/2612.40615) | 📥 [PDF](https://arxiv.org/pdf/2612.40615.pdf)

---

### 38. STARS*: Staged Agentic Robotic Disassembly System with a Self-Improving Frontier Model
- **SOP Score:** 9
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +7 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** manipulation, VLA, robot
- **Zotero:** 待入库
- **Abstract:** Robotic manipulation in industrial practice, such as disassembly of end-of-life (EoL) products, must handle product variation and perform precise, contact-rich operations. Vision-language-action (VLA) policies perform well in familiar scenes, but they generalize poorly to unseen products and configurations. While frontier models such as GPT-6.2 Astra can generalize and control robots directly, they are slow, costly, and inaccurate for high-precision tasks.
- 📄 [arXiv](https://arxiv.org/abs/2612.40330) | 📥 [PDF](https://arxiv.org/pdf/2612.40330.pdf)

---

### 39. SuTaR: Surrogate-Guided Tactile Residual Learning for Vision-Language-Action Models
- **SOP Score:** 9
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +7 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** manipulation, VLA, robot
- **Zotero:** 待入库
- **Abstract:** Adapting pretrained vision-language-action (VLA) models to contact-rich manipulation with limited tactile demonstrations remains challenging. Action-level supervision provides only indirect guidance on how tactile features should modify the policy's predictions. We introduce Surrogate-Guided Tactile Residual Learning (SuTaR), a post-training method that constructs explicit supervision for tactile residuals.
- 📄 [arXiv](https://arxiv.org/abs/2612.40558) | 📥 [PDF](https://arxiv.org/pdf/2612.40558.pdf)

---

### 40. VoxWAM: 4D Semantic Occupancy Fields for World-Action Manipulation from Multi-View RGB
- **SOP Score:** 9
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +7 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** manipulation, world model, robot
- **Zotero:** 待入库
- **Abstract:** World-Action Models (WAMs) ground robotic manipulation in anticipating how candidate motions reshape physical workspace states. However, view-indexed video and depth predictors expend multi-billion-parameter backbones on photometric appearance or tie geometric density to camera frustums, whereas Lagrangian 3D surface-point trajectories define no state variable at fixed workspace coordinates, leaving vacated free-space clearance and newly exposed occluded structures unsupervised.
- 📄 [arXiv](https://arxiv.org/abs/2612.40194) | 📥 [PDF](https://arxiv.org/pdf/2612.40194.pdf)

---

### 41. WAM Beats VLA on Most Tasks in a Controlled Comparison
- **SOP Score:** 9
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +4 | Hardware +0 | Code +3 | cs.RO +2
- **Keywords:** VLA, robot
- **Zotero:** 待入库
- **Abstract:** Comparisons between vision-language-action models (VLAs) and world action models (WAMs) usually conflate differences in pretrained backbones, action experts, and training data. We present a controlled comparison built on two pretrained backbones of comparable scale: Qwen3-VL-8B, and Wan2.2-TI2V-5B with its frozen 5.7B UMT5-XXL text encoder.
- 📄 [arXiv](https://arxiv.org/abs/2612.41454) | 📥 [PDF](https://arxiv.org/pdf/2612.41454.pdf)

---

### 42. Acceptance of Autonomous Mobile and Humanoid Service Robots in Application Contexts: The Role of Trust, Perceived Safety, and Intention to Use
- **SOP Score:** 8
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +6 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** humanoid, robot
- **Zotero:** 待入库
- **Abstract:** Service robots are increasingly deployed in human-shared environments to provide orientation, information, and guidance. Their successful integration depends not only on technical performance, but also on human acceptance, particularly trust, perceived safety and security, and intention to use. This paper examines students' acceptance of autonomous mobile and humanoid service robots using a scenario-based online survey.
- 📄 [arXiv](https://arxiv.org/abs/2612.40767) | 📥 [PDF](https://arxiv.org/pdf/2612.40767.pdf)

---

### 43. Motion World Models for Robot Control
- **SOP Score:** 8
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +6 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** robot learning, robot
- **Zotero:** 待入库
- **Abstract:** We introduce Motion World Models (MWMs), a framework for language-conditioned robot control that jointly predicts future RGB frames, dense pixel motion, and relative depth with RGB-only visual conditioning. MWMs adapt a pretrained image-text-to-video diffusion model into a Motion Dreamer. Given the current RGB observation and a language instruction, the Motion Dreamer predicts a video using view tiling to combine camera views and all three modalities in each frame.
- 📄 [arXiv](https://arxiv.org/abs/2612.41448) | 📥 [PDF](https://arxiv.org/pdf/2612.41448.pdf)

---

### 44. PNEO: Pairwise Neural Energy Operators for Scalable Collision Dynamics of 3D Deformable Objects
- **SOP Score:** 8
- **SOP 评分证据:** Venue +5 | Institution +0 | Keywords +3 | Hardware +0 | Code +0 | cs.RO +0
- **Venue:** ICLR
- **Keywords:** world model
- **Zotero:** 待入库
- **Abstract:** Accurate prediction of 3D deformable-object collision dynamics is important for robotic interaction, world model, and a broad range of engineering simulation problems. Numerical methods are accurate but become increasingly inefficient as the number of interacting objects grows. Learning-based simulators predict faster, but typically require training on large multi-object scenes to scale up, limiting generalisation to unseen object counts.
- 📄 [arXiv](https://arxiv.org/abs/2612.40383) | 📥 [PDF](https://arxiv.org/pdf/2612.40383.pdf)

---

## 👀 SOP 关注论文 (5–7.99 分)

- **Adapting Strong Receding-Horizon Quadruped Stair Policies: Action Selection, Dynamics Identification, Tracking Compensation, and Capability Retention** (SOP: 7) [Link](https://arxiv.org/abs/2612.40820)
- **Obs2Act: Co-Evolving Reusable Tools and Task Experience from Structured Execution Feedback** (SOP: 7) [Link](https://arxiv.org/abs/2612.40783)
- **PhysBarrier-WM: Division-Free Polytope Control Barriers, Stateless Antithetic Dithering, and Structure-Preserving Online World Models** (SOP: 7) [Link](https://arxiv.org/abs/2612.41052)
- **Blink: Efficient Egocentric Video Labeling for Robot Foundation Models** (SOP: 6) [Link](https://arxiv.org/abs/2612.40092)
- **Design and Analysis of Nano Medical Foundation Models** (SOP: 6) [Link](https://arxiv.org/abs/2612.39824)
- **GroundedRUA: Local Physical Grounding for Long-Horizon Robot-Use Agents** (SOP: 6) [Link](https://arxiv.org/abs/2612.41331)
- **InpaintTrace: An Object-Level Benchmark for Inpainting Localization Across Time** (SOP: 6) [Link](https://arxiv.org/abs/2612.40548)
- **One-shot contact-rich manipulation via keypoint-anchored retargeting** (SOP: 6) [Link](https://arxiv.org/abs/2612.41192)
- **SkydivetoLab: From Screen Actions to Robot Motion and Scientific Measurements** (SOP: 6) [Link](https://arxiv.org/abs/2612.40507)
- **SwiftRTC: Accelerating Real-Time Chunking in World Action Models Without Retraining** (SOP: 6) [Link](https://arxiv.org/abs/2612.39884)
- **The cost of repeated robot reconfiguration: an experimental comparison of imitation learning and conventional programming** (SOP: 6) [Link](https://arxiv.org/abs/2612.40286)
- **WEDex: Can Frontier Models Control Two Dexterous Hands in the Real World?** (SOP: 6) [Link](https://arxiv.org/abs/2612.40532)
- **When Should Robot-Use Agents Forget?** (SOP: 6) [Link](https://arxiv.org/abs/2612.41181)
- **A two-finger harvesting end-effector with belt-driven active surfaces for in-hand reorientation and continuous transfer of fruit: design analysis and laboratory proof of concept** (SOP: 5) [Link](https://arxiv.org/abs/2612.41306)
- **Attention-Guided Multimodal Physiological Signal Fusion Network for Driver Cognitive Workload Recognition** (SOP: 5) [Link](https://arxiv.org/abs/2612.40852)
- **Auriga-Atom: Hierarchical Composition of Deliberative Planners and Action Models for Bimanual Manipulation** (SOP: 5) [Link](https://arxiv.org/abs/2612.40608)
- **PhysFauna: World-Grounded 3D Quadruped Motion Across Species** (SOP: 5) [Link](https://arxiv.org/abs/2612.39975)
- **Polarity-Aware Interactive Routing for VLA-Based Autonomous Driving** (SOP: 5) [Link](https://arxiv.org/abs/2612.40282)

## 📊 今日统计
- 评分机制: `paper-evaluation-sop-v1`
- 总抓取: 527 篇 | 精选: 44 篇 | 关注: 18 篇 | 过滤: 465 篇
