# 🤖 具身智能/机器人学术日报 (2026-12-15)

## 🏆 SOP 精选论文 (≥ 8 分)

### 1. Cross-Terrain VLA: Vision-Language-Action Learning for Coordinated Quadrupedal Mobile Manipulation across Terrains
- **SOP Score:** 24
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +22 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** quadruped, locomotion, manipulation, VLA, reinforcement learning, terrain
- **Zotero:** 待入库
- **Abstract:** Quadrupedal mobile manipulation on stairs and ramps requires coordinated body placement and arm motion. Traversable terrain can restrict the arm workspace, while arm motion changes support demands. Terrain must therefore inform joint task-action generation as well as locomotion command tracking. We present Cross-Terrain VLA for language-conditioned retrieval, transport, and object interaction, using terrain geometry as shared context for locomotion and manipulation.
- 📄 [arXiv](https://arxiv.org/abs/2612.21441) | 📥 [PDF](https://arxiv.org/pdf/2612.21441.pdf)

---

### 2. Contact-Aware Neural Reduced Dynamics for Robot Policy Learning
- **SOP Score:** 23
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +17 | Hardware +4 | Code +0 | cs.RO +2
- **Keywords:** humanoid, quadruped, robot policy, robot, MuJoCo
- **Zotero:** 待入库
- **Abstract:** Robot policies can exploit errors in how learned simulators predict contact. We present a contact-aware neural reduced dynamics (NRD) model that follows the structure of a numerical contact solver. One network predicts each body's free motion, a second identifies pairs in contact, and a third predicts a velocity correction for each active pair.
- 📄 [arXiv](https://arxiv.org/abs/2612.21354) | 📥 [PDF](https://arxiv.org/pdf/2612.21354.pdf)

---

### 3. More Tasks, Less Signal: Generalizing Interaction Feedback for Success Tracking in Adaptive Curricula
- **SOP Score:** 22
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +17 | Hardware +0 | Code +3 | cs.RO +2
- **Keywords:** locomotion, dexterous manipulation, manipulation, reinforcement learning, robot
- **Zotero:** 待入库
- **Abstract:** Success-guided curricula, which concentrate training on tasks near a target success rate, are a simple and effective way to scale robot reinforcement learning to large task pools. We find that per-task tracking can break down as the pool grows: as a nut-threading pool grows from 32K to 4M configurations under a fixed budget, a per-task success-guided sampler falls from 34% to 2% held-out success.
- 📄 [arXiv](https://arxiv.org/abs/2612.22333) | 📥 [PDF](https://arxiv.org/pdf/2612.22333.pdf)

---

### 4. SuperSafe: Safe Humanoid Whole-Body Control via Constrained Reinforcement Learning
- **SOP Score:** 22
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +20 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** humanoid, whole-body control, world model, reinforcement learning, agile, robot
- **Zotero:** 待入库
- **Abstract:** General and expressive humanoid whole-body control requires tracking diverse human motions while maintaining safety in the physical world. In this work, we present SuperSafe, a whole-body humanoid control framework that jointly synthesizes a safe tracking policy and its candidate forward invariant set as the safety certificate. SuperSafe formulates humanoid motion tracking as a safety-constrained optimal control problem and solves its epigraph form via bilevel optimization.
- 📄 [arXiv](https://arxiv.org/abs/2612.22962) | 📥 [PDF](https://arxiv.org/pdf/2612.22962.pdf)

---

### 5. InSpatio-R2S2R: An Open-Source Real-to-Sim-to-Real System for Learning Robot Manipulation from Simulation
- **SOP Score:** 21
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +15 | Hardware +4 | Code +0 | cs.RO +2
- **Keywords:** embodied AI, sim-to-real, manipulation, robot, embodied
- **Zotero:** 待入库
- **Abstract:** Simulation scales robot manipulation data with compute rather than human labor. Given a task scene and a privileged-state planning expert, demonstrations can be generated in parallel without per-trajectory teleoperation. We introduce InSpatio-R2S2R, an open-source real-to-sim-to-real system for developing manipulation policies in simulation and deploying them zero-shot on physical robots.
- 📄 [arXiv](https://arxiv.org/abs/2612.21930) | 📥 [PDF](https://arxiv.org/pdf/2612.21930.pdf)

---

### 6. REACH: Trust-Weighted Sensor Fusion through Reachability Estimation for Robust Robot Policy Learning
- **SOP Score:** 21
- **SOP 评分证据:** Venue +5 | Institution +0 | Keywords +14 | Hardware +0 | Code +0 | cs.RO +2
- **Venue:** AAAI
- **Keywords:** robot learning, robot policy, manipulation, robot
- **Zotero:** 待入库
- **Abstract:** Learning robot policies from offline datasets increasingly relies on multimodal observations such as multiple RGB cameras and depth sensors. While multimodal sensing has the potential to improve robustness, existing fusion mechanisms often become overly dependent on particular modalities or structurally privileged components, leading to brittle behavior when sensors become unavailable or corrupted at deployment.
- 📄 [arXiv](https://arxiv.org/abs/2612.20363) | 📥 [PDF](https://arxiv.org/pdf/2612.20363.pdf)

---

### 7. ImPress: Imitation Learning from VR Human Demonstrations via Contact Pressure-Guided Retargeting
- **SOP Score:** 20
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +18 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** dexterous manipulation, manipulation, imitation learning, behavior cloning, reinforcement learning, robot
- **Zotero:** 待入库
- **Abstract:** Dexterous manipulation depends on how the hand interacts with an object and how the object interacts with its surroundings. Contact pressure provides a representation of these interactions and can guide their transfer from humans to robots. We present ImPress, a framework built around contact pressure for learning dexterous robot manipulation from immersive virtual reality (VR) human demonstrations.
- 📄 [arXiv](https://arxiv.org/abs/2612.22931) | 📥 [PDF](https://arxiv.org/pdf/2612.22931.pdf)

---

### 8. Learning Contact-Guided Blind Navigation for Humanoid Robots
- **SOP Score:** 20
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +14 | Hardware +4 | Code +0 | cs.RO +2
- **Keywords:** humanoid, locomotion, reinforcement learning, robot
- **Zotero:** 待入库
- **Abstract:** Humanoid navigation typically relies on cameras, depth sensors or LiDARs to avoid obstacles before physical interaction. These sensing modalities, however, may become unreliable in darkness, smoke, or environments containing transparent and reflective objects. This work studies contact-guided blind navigation, where a humanoid robot must reach a local target without remote obstacle sensing and receives only two binary hand-contact signals as obstacle-specific observations.
- 📄 [arXiv](https://arxiv.org/abs/2612.20769) | 📥 [PDF](https://arxiv.org/pdf/2612.20769.pdf)

---

### 9. MTC 2.0: An Immersive Data Collection System for Humanoid Tasks in Cluttered Spaces
- **SOP Score:** 20
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +14 | Hardware +4 | Code +0 | cs.RO +2
- **Keywords:** humanoid, locomotion, reinforcement learning, robot
- **Zotero:** 待入库
- **Abstract:** For humanoid robots to be deployed in cluttered real-world environments, they must tightly coordinate their whole-body movements with hand-object interactions---for example, crawling on the floor to reach an object under a sofa. Learning to perform such tasks from humans requires demonstrations that pair accurate environment geometry with whole-body motions, including articulated hand movements.
- 📄 [arXiv](https://arxiv.org/abs/2612.19352) | 📥 [PDF](https://arxiv.org/pdf/2612.19352.pdf)

---

### 10. Navigate By Abstraction: Learning Accurate Quadruped Navigation on Rough Terrain
- **SOP Score:** 20
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +14 | Hardware +4 | Code +0 | cs.RO +2
- **Keywords:** quadruped, locomotion, terrain, robot
- **Zotero:** 待入库
- **Abstract:** Autonomous quadruped navigation over rough terrain has primarily focused on relatively open spaces, whereas navigation in such terrain within highly constrained environments remains largely unexplored. Existing methods typically assume the robot moves as commanded and approximate its shape with fixed geometric primitives, overlooking terrain-induced motion deviations and leg configurations, which are tolerable in open spaces but risk collisions in tight spaces.
- 📄 [arXiv](https://arxiv.org/abs/2612.19473) | 📥 [PDF](https://arxiv.org/pdf/2612.19473.pdf)

---

### 11. Tabletop Benchmarks Hide the Gap: Evaluating Frontier LLMs on Real Humanoids and Dexterous Hands
- **SOP Score:** 20
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +18 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** humanoid, dexterous manipulation, manipulation, terrain, robot, embodied
- **Zotero:** 待入库
- **Abstract:** Frontier LLMs can control robots directly through visual reasoning and tool use. Existing real-robot evaluations, however, largely focus on gripper-based tabletop tasks, where frontier models achieve comparable performance. Outside this setting, robots may need to move and adjust their viewpoint to see and reach objects. Humanoids must coordinate their steps and posture with reaching, while dexterous hands must establish and maintain appropriate finger contacts during manipulation.
- 📄 [arXiv](https://arxiv.org/abs/2612.19531) | 📥 [PDF](https://arxiv.org/pdf/2612.19531.pdf)

---

### 12. AGenCode: Agents Synthesize Generalizable Low-Level Code Policies for Dexterous Manipulation and Humanoid Control
- **SOP Score:** 19
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +17 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** humanoid, dexterous manipulation, manipulation, grasping, robot
- **Zotero:** 待入库
- **Abstract:** Learning policies for dexterous manipulation and humanoid control requires collecting representative data and tuning training procedures, both of which are challenging in high-dimensional state and action spaces. Recent advances in vision-language models (VLMs) suggest a different approach to policy learning.
- 📄 [arXiv](https://arxiv.org/abs/2612.20951) | 📥 [PDF](https://arxiv.org/pdf/2612.20951.pdf)

---

### 13. BENI Parkour: Depth-Based Obstacle Crossing for a Wheel-Legged Robot
- **SOP Score:** 19
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +14 | Hardware +0 | Code +3 | cs.RO +2
- **Keywords:** legged robot, parkour, parkour, robot
- **Zotero:** 待入库
- **Abstract:** Parkour requires a robot to perceive each obstacle ahead and to select the right skill at the right time. We study this problem on BENI, a small wheel-legged robot that crosses simulated lanes of four to six mixed obstacles from an 80x60 depth image and its body state. Two low-level skills stay frozen, the OpenBeni jump policy and a crawl policy that we fine-tune from it, and a high-level controller decides how fast to drive, how low to carry the body, and when to jump.
- 📄 [arXiv](https://arxiv.org/abs/2612.19655) | 📥 [PDF](https://arxiv.org/pdf/2612.19655.pdf)

---

### 14. Floating-Base Distillation: Accelerating RL Skill Training over Humanoid Whole-Body Controllers
- **SOP Score:** 19
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +17 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** humanoid, legged robot, manipulation, reinforcement learning, robot
- **Zotero:** 待入库
- **Abstract:** Humanoid skills are often trained with reinforcement learning (RL) on top of a whole-body controller (WBC) that exposes a floating-base interface. Through this interface, a task-specific skill controller issues arm targets and root commands for torso velocity and posture, while the WBC abstracts away the legs and drives their motors. Yet every training step still simulates the full legged robot, and the legs dominate the cost of humanoid simulation.
- 📄 [arXiv](https://arxiv.org/abs/2612.19425) | 📥 [PDF](https://arxiv.org/pdf/2612.19425.pdf)

---

### 15. Nav2Manip: Bridging Long-Horizon Navigation and Physical Manipulation with a Unified Model
- **SOP Score:** 19
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +17 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** flow matching, sim-to-real, manipulation, grasping, embodied
- **Zotero:** 待入库
- **Abstract:** General-purpose household robots are expected to follow language instructions across rooms, integrating long-horizon navigation with precise object interaction. However, the separation of navigation and manipulation introduces brittle execution handoffs, hindering reliable mobile manipulation and scalable learning from heterogeneous embodied data.
- 📄 [arXiv](https://arxiv.org/abs/2612.20732) | 📥 [PDF](https://arxiv.org/pdf/2612.20732.pdf)

---

### 16. SuperDexGen: Generating Dexterous Manipulation Demonstrations from Egocentric Human Videos via Hand-Object Tracking and Contact-Guided Curriculum Learning
- **SOP Score:** 19
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +17 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** dexterous manipulation, robot learning, manipulation, agile, robot
- **Zotero:** 待入库
- **Abstract:** Egocentric videos of human manipulation offer an accessible and diverse source of data for robot learning. However, unreliable hand-object references and the computational cost of physics-based optimization hinder efficient robot demonstration generation from human motions. To address these challenges, we propose SuperDexGen, a demonstration-generation framework for dexterous manipulation with two components: occlusion-robust hand-object tracking refinement and efficient contact-guided dynamics...
- 📄 [arXiv](https://arxiv.org/abs/2612.22349) | 📥 [PDF](https://arxiv.org/pdf/2612.22349.pdf)

---

### 17. DynaFlow+: Unifying Humanoid Motion Tracking and Generation via Dynamics-Embedded Flow Matching
- **SOP Score:** 18
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +16 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** humanoid, whole-body control, flow matching, control policy
- **Zotero:** 待入库
- **Abstract:** While motion tracking has advanced humanoid whole-body control, versatile control further requires generative capabilities to produce behaviors from sparse or even absent specifications. Existing methods build these capabilities through fragmented, multi-stage designs, such as hierarchical planner-tracker pipelines or expert-student distillation, which introduce planning-execution or expert-student gaps that require additional alignment stages to mitigate.
- 📄 [arXiv](https://arxiv.org/abs/2612.22298) | 📥 [PDF](https://arxiv.org/pdf/2612.22298.pdf)

---

### 18. Human-Robot Collaboration Performance and Failure Taxonomy in Generative Visuomotor Models
- **SOP Score:** 16
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +14 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** robot learning, diffusion policy, manipulation, robot
- **Zotero:** 待入库
- **Abstract:** Generative visuomotor policies, such as the Action Chunking Transformer (ACT) and Diffusion Policy, are commonly evaluated for autonomous solo manipulation skills, leaving their collaborative capabilities less understood. To assess their collaborative performance, we conducted a within-subjects study (N = 32) in a representative medication-dispensing collaborative kitting task, in which participants collaborated with either a human partner, a robot controlled by ACT, or a Diffusion Policy to ful...
- 📄 [arXiv](https://arxiv.org/abs/2612.19197) | 📥 [PDF](https://arxiv.org/pdf/2612.19197.pdf)

---

### 19. PATH: Probabilistic Assistance for Teleoperated Humanoids via Hierarchical Intent Beliefs
- **SOP Score:** 16
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +14 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** humanoid, robot learning, manipulation, robot
- **Zotero:** 待入库
- **Abstract:** Humanoid teleoperation is an important tool for collecting whole-body manipulation demonstrations for large-scale robot learning. However, most existing systems mainly focus on reproducing human motion. For precise manipulation, even small errors in contact location or hand orientation can cause the robot to miss the intended interaction.
- 📄 [arXiv](https://arxiv.org/abs/2612.21807) | 📥 [PDF](https://arxiv.org/pdf/2612.21807.pdf)

---

### 20. Runtime Monitoring of Robot Behavior with Model-Checked Differentiable Ternary Logic Networks
- **SOP Score:** 16
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +14 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** quadruped, parkour, parkour, robot
- **Zotero:** 待入库
- **Abstract:** Rewards for learned robot policies are generally designed for trainability and against reward hacking, not to state the semantic intent of the task. Signal Temporal Logic (STL) states the intent of complex behaviors directly, as requirements over bounded time windows, so a runtime monitor of an STL specification checks what the robot does against what the task demands.
- 📄 [arXiv](https://arxiv.org/abs/2612.22822) | 📥 [PDF](https://arxiv.org/pdf/2612.22822.pdf)

---

### 21. SeeBFM: Behavior Foundation Model That Sees
- **SOP Score:** 16
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +14 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** humanoid, whole-body control, terrain, robot
- **Zotero:** 待入库
- **Abstract:** Can a humanoid climb stairs with the same prompt it uses to walk on flat ground? We introduce SeeBFM, a behavior foundation model for humanoid whole-body control. We fine-tune BFM-Zero on motions paired with terrain. A local height scan lets the policy adjust its gait, while the task encoder uses only body states. We test both controllers on a simulated Unitree G1 with six reward prompts computed before fine-tuning. With training perturbations enabled, SeeBFM completes 48.
- 📄 [arXiv](https://arxiv.org/abs/2612.20633) | 📥 [PDF](https://arxiv.org/pdf/2612.20633.pdf)

---

### 22. SHARK: Shape- and History-Aware Reduced-Order Kinematics with Residual Transport for a Spiral Continuum Robot
- **SOP Score:** 16
- **SOP 评分证据:** Venue +10 | Institution +0 | Keywords +4 | Hardware +0 | Code +0 | cs.RO +2
- **Venue:** ICRA
- **Keywords:** motion planning, robot
- **Zotero:** 待入库
- **Abstract:** Tendon-driven continuum robots offer flexible motion, but nonuniform bending and hysteresis complicate shape prediction and motion planning. We present SHARK, a shape- and history-aware reduced-order kinematic model for the planar, 24-joint SpiRob. The model combines one elastic bending pattern with six cable-neutral redistribution patterns that adjust bending along the body.
- 📄 [arXiv](https://arxiv.org/abs/2612.21715) | 📥 [PDF](https://arxiv.org/pdf/2612.21715.pdf)

---

### 23. Progress-aware Visual Token Pruning for Efficient Vision-Language-Action Manipulation
- **SOP Score:** 15
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +13 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** embodied AI, manipulation, VLA, robot, embodied
- **Zotero:** 待入库
- **Abstract:** Vision-language-action (VLA) models have shown great promise for embodied AI, yet repeatedly processing hundreds of visual tokens during robot execution incurs substantial computational overhead. Existing pruning methods reduce this cost by retaining task-relevant visual tokens and discarding irrelevant ones. However, the retention priority of task-relevant evidence changes with execution progress, particularly in long-horizon manipulation involving multiple subtasks.
- 📄 [arXiv](https://arxiv.org/abs/2612.22290) | 📥 [PDF](https://arxiv.org/pdf/2612.22290.pdf)

---

### 24. Quad-Explorer: A Voxel-Centric Autonomous 3D Exploration System for Quadrupedal Search and Rescue in Complex Environments
- **SOP Score:** 15
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +13 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** quadruped, locomotion, terrain
- **Zotero:** 待入库
- **Abstract:** Autonomous 3D exploration is a fundamental capability for robots performing search-and-rescue operations in unknown and complex environments. The superior terrain adaptability of quadruped robots makes them particularly promising for such applications. However, exploiting their locomotion capabilities for autonomous exploration requires identifying traversable and reachable terrain from incomplete observations and coordinating exploration across different elevations.
- 📄 [arXiv](https://arxiv.org/abs/2612.20830) | 📥 [PDF](https://arxiv.org/pdf/2612.20830.pdf)

---

### 25. Trust-Region Residual Alignment: Dynamic Meta-Alignment for Embodied Agents
- **SOP Score:** 15
- **SOP 评分证据:** Venue +5 | Institution +0 | Keywords +10 | Hardware +0 | Code +0 | cs.RO +0
- **Venue:** AAAI
- **Keywords:** manipulation, behavior cloning, reinforcement learning, embodied
- **Zotero:** 待入库
- **Abstract:** Many ways of aligning an embodied agent with human input, including behavior cloning, inverse reinforcement learning, preference fine-tuning, and fixed-blend shared autonomy, reduce the question of how much to trust a person to a single global weight. A human teacher is not uniformly reliable. Guidance can be clear in one state and ambiguous or unsafe to extrapolate in another, and across several users genuine preferences conflict.
- 📄 [arXiv](https://arxiv.org/abs/2612.20734) | 📥 [PDF](https://arxiv.org/pdf/2612.20734.pdf)

---

### 26. WorldEdit: Agents Edit the Weights, a Differentiable World Model Checks and Refines Them
- **SOP Score:** 15
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +11 | Hardware +4 | Code +0 | cs.RO +0
- **Keywords:** humanoid, world model, robot, control policy, MuJoCo
- **Zotero:** 待入库
- **Abstract:** A control policy trained on one robot usually fails on a changed one. Two recent ideas repair such a policy from opposite ends: language-model agents that edit its weights, and gradient-based optimisation through a learned, differentiable world model. WorldEdit combines them. Agents write short edit programs for the source policy.
- 📄 [arXiv](https://arxiv.org/abs/2612.21440) | 📥 [PDF](https://arxiv.org/pdf/2612.21440.pdf)

---

### 27. Multi-agent Quadruped Cooperation: How Contact Choice and Team Size Affect Delivery
- **SOP Score:** 14
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +9 | Hardware +0 | Code +3 | cs.RO +2
- **Keywords:** quadruped, manipulation, robot
- **Zotero:** 待入库
- **Abstract:** When a single robot struggles to push an object, an additional robot can help complete the task. While an additional robot can help, the way it is trained and the size of the team heavily influence the task performance. We explore this coordination through a quadruped manipulation task using ANYmal in simulation across twelve object shapes with position and heading targets. We test multi-agent learning methods and planning to evaluate the benefit of various coordination attempts.
- 📄 [arXiv](https://arxiv.org/abs/2612.19599) | 📥 [PDF](https://arxiv.org/pdf/2612.19599.pdf)

---

### 28. Online RL Must Earn Control of the Robot
- **SOP Score:** 14
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +9 | Hardware +0 | Code +3 | cs.RO +2
- **Keywords:** quadruped, reinforcement learning, robot
- **Zotero:** 待入库
- **Abstract:** Reinforcement learning (RL) policies can outperform hand-designed controllers, but training them requires either a simulator, which takes substantial effort to build for each robot and task, or practice on the robot, where crashes damage hardware and learning is slow. Existing methods reduce these crashes by blending the policy with a classical controller and handing over control on a fixed schedule or by the learner's own uncertainty, neither of which reflects whether the robot is succeeding at...
- 📄 [arXiv](https://arxiv.org/abs/2612.19296) | 📥 [PDF](https://arxiv.org/pdf/2612.19296.pdf)

---

### 29. SHAPE: Scaling Collaborative Planning in LLM-Powered Heterogeneous Multi-Robot Systems
- **SOP Score:** 14
- **SOP 评分证据:** Venue +10 | Institution +0 | Keywords +2 | Hardware +0 | Code +0 | cs.RO +2
- **Venue:** CoRL
- **Keywords:** robot, embodied
- **Zotero:** 待入库
- **Abstract:** Planning in heterogeneous robot teams requires agents to coordinate work allocation based on task requirements and their capability compositions. Adding robots to heterogeneous teams can enable concurrent work and combine complementary capabilities, but coordination overhead may limit performance gains. Understanding this trade-off requires distinguishing opportunities within a task from how effectively a planning method uses them.
- 📄 [arXiv](https://arxiv.org/abs/2612.19615) | 📥 [PDF](https://arxiv.org/pdf/2612.19615.pdf)

---

### 30. STREAM-Nav: Two-Stage Route-Guided Generation of Whole-Body Motion for Humanoid Navigation in Dynamic Crowds
- **SOP Score:** 14
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +12 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** humanoid, reinforcement learning, agile, robot
- **Zotero:** 待入库
- **Abstract:** Humanoid navigation in dynamic crowds requires coordinating route choice and passage timing with whole-body motion. A clear path for the robot's base can still bring its arms or torso into contact with pedestrians. Base routes and velocity commands leave joint configurations unspecified, yet planning full-body motion over a long horizon substantially increases computational cost.
- 📄 [arXiv](https://arxiv.org/abs/2612.21739) | 📥 [PDF](https://arxiv.org/pdf/2612.21739.pdf)

---

### 31. TATE: Teleoperation-Anchored Transformation of Egocentric Data for Robot Learning
- **SOP Score:** 14
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +9 | Hardware +0 | Code +3 | cs.RO +2
- **Keywords:** robot learning, manipulation, robot
- **Zotero:** 待入库
- **Abstract:** Egocentric human videos offer a scalable source of manipulation demonstrations, providing rich visual observations and embodiment-agnostic action supervision at low collection costs. Pioneering efforts have applied large-scale egocentric data to pre-training and functional retargeting, yet they often rely on specialized capture or tracking equipment, whereas low-cost monocular RGB recordings suffer from reconstruction errors and embodiment or workspace mismatches.
- 📄 [arXiv](https://arxiv.org/abs/2612.21340) | 📥 [PDF](https://arxiv.org/pdf/2612.21340.pdf)

---

### 32. 3D Value Maps from Human Demonstrations for Learning Scene-Aware Humanoid Locomotion
- **SOP Score:** 13
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +11 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** humanoid, locomotion, robot
- **Zotero:** 待入库
- **Abstract:** Learning scene-aware humanoid locomotion from human demonstrations requires simultaneously preserving spatial relations and bridging morphological variations across diverse demonstrators and target humanoids. Existing methods, such as motion retargeting, attempt to transfer demonstrator intent by enforcing human-to-humanoid posture similarity, which often leads to geometric inconsistencies due to differences in body sizes and proportions.
- 📄 [arXiv](https://arxiv.org/abs/2612.19342) | 📥 [PDF](https://arxiv.org/pdf/2612.19342.pdf)

---

### 33. APXInf-RACE: An Efficient Robot-Use Agent System via Cloud-Edge Collaboration from Routing Policy Search to Execution
- **SOP Score:** 13
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +4 | Hardware +4 | Code +3 | cs.RO +2
- **Keywords:** VLA, robot
- **Zotero:** 待入库
- **Abstract:** Cloud-based foundation models have become a powerful reasoning backbone for robot-use agents (RUA), but repeated API calls incur substantial costs and latency. Model collaboration offers a promising alternative by delegating routine decisions to a smaller model while invoking cloud big models when needed. Existing collaboration methods follow two main strategies.
- 📄 [arXiv](https://arxiv.org/abs/2612.20788) | 📥 [PDF](https://arxiv.org/pdf/2612.20788.pdf)

---

### 34. AVATAR: Accelerating Flow-Based Action Policies via Adaptive Velocity Allocation across Trajectory and Refinement
- **SOP Score:** 13
- **SOP 评分证据:** Venue +5 | Institution +0 | Keywords +6 | Hardware +0 | Code +0 | cs.RO +2
- **Venue:** AAAI
- **Keywords:** manipulation, VLA
- **Zotero:** 待入库
- **Abstract:** Dense iterative inference in flow-based action policies introduces substantial latency at each replanning cycle, posing a major challenge for responsive robotic manipulation. Prior acceleration methods mainly focus on denoising redundancy along integration time and remain limited in three aspects: dependence on task- or model-specific training data, limited explicit adaptation, and largely overlooked action-time redundancy.
- 📄 [arXiv](https://arxiv.org/abs/2612.20857) | 📥 [PDF](https://arxiv.org/pdf/2612.20857.pdf)

---

### 35. Beyond Observed Surfaces: Grounding Complete Object Geometry in 4D Scene Reconstruction
- **SOP Score:** 13
- **SOP 评分证据:** Venue +5 | Institution +0 | Keywords +5 | Hardware +0 | Code +3 | cs.RO +0
- **Venue:** AAAI
- **Keywords:** manipulation, robot, embodied
- **Zotero:** 待入库
- **Abstract:** Embodied systems require dynamic scene representations in which objects retain complete geometry, scene-relative size, and temporal state, rather than only the surfaces visible in each frame. Existing 4D reconstruction recovers increasingly coherent geometry and motion, but its completeness remains bounded by input-supported surfaces.
- 📄 [arXiv](https://arxiv.org/abs/2612.22443) | 📥 [PDF](https://arxiv.org/pdf/2612.22443.pdf)

---

### 36. Drift-JEPA: Drift-Aware Joint-Embedding Predictive World Models for Long-Horizon Visual Planning
- **SOP Score:** 13
- **SOP 评分证据:** Venue +5 | Institution +0 | Keywords +6 | Hardware +0 | Code +0 | cs.RO +2
- **Venue:** AAAI
- **Keywords:** manipulation, world model
- **Zotero:** 待入库
- **Abstract:** Action-conditioned latent world models enable visual planning without pixel reconstruction, but their long-horizon predictions suffer from a mismatch between training and autoregressive inference. The predictor is trained on clean encoder features and must then consume its own increasingly drifted predictions during planning. This mismatch causes errors to accumulate throughout autoregressive rollouts, preventing accurate prediction of distant future states.
- 📄 [arXiv](https://arxiv.org/abs/2612.22331) | 📥 [PDF](https://arxiv.org/pdf/2612.22331.pdf)

---

### 37. Beyond Force History: Coupled Force-Displacement Encoding and Active Probing for Contact-Rich VLAs
- **SOP Score:** 12
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +7 | Hardware +0 | Code +3 | cs.RO +2
- **Keywords:** manipulation, VLA, robot
- **Zotero:** 待入库
- **Abstract:** Robots rely on force feedback for manipulation when contact is hard to observe. Yet policies interpreting force history in isolation overlook end-effector motion under load. Initial resistance buildup and end-travel jams can generate nearly identical short force trajectories despite requiring opposite actions. For a button-pressing robot, releasing before the click fails the press, while pushing a jammed button risks damaging the mechanism.
- 📄 [arXiv](https://arxiv.org/abs/2612.21396) | 📥 [PDF](https://arxiv.org/pdf/2612.21396.pdf)

---

### 38. Embodied-SafeWorld: A Comprehensive Benchmark for Human-Centric Safety in Embodied AI
- **SOP Score:** 12
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +6 | Hardware +4 | Code +0 | cs.RO +2
- **Keywords:** embodied AI, embodied
- **Zotero:** 待入库
- **Abstract:** As Embodied AI advances in perception, prediction, and control, safety evaluation becomes increasingly critical before real-world deployment. Yet existing safety evaluations primarily emphasize \textbf{machine-centric safety}, which focuses on robotic motion and physical constraints while overlooking that physical compliance does not guarantee real-world harmlessness and that safety depends on both the task and the environment.
- 📄 [arXiv](https://arxiv.org/abs/2612.21936) | 📥 [PDF](https://arxiv.org/pdf/2612.21936.pdf)

---

### 39. Hierarchical Reinforcement Learning with Temporally-extended Latent Action World Models
- **SOP Score:** 12
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +9 | Hardware +0 | Code +3 | cs.RO +0
- **Keywords:** manipulation, world model, reinforcement learning
- **Zotero:** 待入库
- **Abstract:** World Models enable counterfactual reasoning and planning but struggle in long horizon tasks because prediction errors compound over the horizon. Temporal abstraction can mitigate these errors by simply requiring fewer consecutive predictions for a given horizon. We propose a Temporally-extended Latent Action World Model (Te-LAWM) and present a hierarchical model-based framework for goal-conditioned reinforcement learning that leverages it to generate subgoals for a value-based model-free policy...
- 📄 [arXiv](https://arxiv.org/abs/2612.20272) | 📥 [PDF](https://arxiv.org/pdf/2612.20272.pdf)

---

### 40. Knowing When to Stop: Risk-Controlled Internal Stopping for Vision-Language-Action Policies
- **SOP Score:** 12
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +12 | Hardware +0 | Code +0 | cs.RO +0
- **Keywords:** robot policy, manipulation, VLA, robot
- **Zotero:** 待入库
- **Abstract:** A robot policy can solve a task and then undo its own work. Standard manipulation benchmarks hide this failure by ending an episode as soon as the simulator detects success. We disable this automatic termination and evaluate four pretrained vision-language-action (VLA) policies across 90 tasks. On Meta-World MT50, SmolVLA reaches the goal in 52.6% of episodes but retains it in only 26.8% at the standard horizon. On LIBERO, the gap between goal attainment and retention reaches 12.0-15.
- 📄 [arXiv](https://arxiv.org/abs/2612.19947) | 📥 [PDF](https://arxiv.org/pdf/2612.19947.pdf)

---

### 41. Playing to Their Strengths: Matching Task Objectives to Humanoid Motion-Tracker Capabilities
- **SOP Score:** 12
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +10 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** humanoid, manipulation, robot, MuJoCo
- **Zotero:** 待入库
- **Abstract:** Long-horizon humanoid tasks need diverse capabilities, such as accurate wrist tracking for manipulation, whole-body interaction to carry large objects, and precise foot placement on stairs. Many pretrained motion trackers exist, but each excels at only some. We introduce MATCHA, a scheduler that takes the best of existing trackers to finish a task as the user wants.
- 📄 [arXiv](https://arxiv.org/abs/2612.22832) | 📥 [PDF](https://arxiv.org/pdf/2612.22832.pdf)

---

### 42. SG-Drift: Training-Time Action Refinement for One-Step Visuomotor Policies
- **SOP Score:** 12
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +10 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** manipulation, grasping, imitation learning, robot
- **Zotero:** 待入库
- **Abstract:** Despite recent advances in generative modeling, learning an efficient visuomotor policy remains challenging. Diffusion-based policies model multimodal action distributions but typically rely on iterative denoising, while flow- and consistency-based methods reduce action generation to one or a few steps, leaving limited scope for action refinement at inference. Moreover, existing semantic-rich visual representations do not reliably preserve the geometric cues required for robotic manipulation.
- 📄 [arXiv](https://arxiv.org/abs/2612.21461) | 📥 [PDF](https://arxiv.org/pdf/2612.21461.pdf)

---

### 43. SoloXR: Streamlined XR Teleoperation for Humanoid Data Collection
- **SOP Score:** 12
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +6 | Hardware +4 | Code +0 | cs.RO +2
- **Keywords:** humanoid, robot
- **Zotero:** 待入库
- **Abstract:** Extended reality (XR) headsets offer a reusable interface for teleoperating high-DoF bimanual and humanoid robots, yet turning live teleoperation into scalable real-world data collection remains a workflow bottleneck. Existing XR setups often need a second operator at a keyboard to start and save episodes and to reset the scene, while the operator wearing the headset must teleoperate the arms back inside every episode, which lengthens episodes and risks collisions with the workspace.
- 📄 [arXiv](https://arxiv.org/abs/2612.21978) | 📥 [PDF](https://arxiv.org/pdf/2612.21978.pdf)

---

### 44. SumDiff: Sum-of-Costs Guided Diffusion for Collision-Free Motion Planning
- **SOP Score:** 12
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +7 | Hardware +0 | Code +3 | cs.RO +2
- **Keywords:** manipulation, motion planning, robot
- **Zotero:** 待入库
- **Abstract:** Generating collision-free motions for robotic manipulators in cluttered workspaces remains challenging, especially when the arrangement of obstacles differs from the problems seen during training. Diffusion models address this challenge by learning a general prior over robot trajectories, but this prior does not account for the obstacles of a new scene, so the generated trajectories may still contain collisions.
- 📄 [arXiv](https://arxiv.org/abs/2612.22048) | 📥 [PDF](https://arxiv.org/pdf/2612.22048.pdf)

---

### 45. Collective Robot Learning through Shared Motor Experience
- **SOP Score:** 11
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +9 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** robot learning, VLA, robot
- **Zotero:** 待入库
- **Abstract:** Deploying generalist vision-language-action (VLA) policies across diverse environments continually generates valuable robot data, from policy rollouts to newly collected demonstrations, yet this experience is largely wasted because multi-view camera videos capture private spaces or are costly to transmit and store centrally. Federated learning (FL) avoids centralizing raw data, but parameter averaging degrades when heterogeneous clients specialize to distinct scenes and tasks.
- 📄 [arXiv](https://arxiv.org/abs/2612.22644) | 📥 [PDF](https://arxiv.org/pdf/2612.22644.pdf)

---

### 46. CoMaR: Collecting Contact Map Representation for Cross-Embodiment Dexterous Manipulation
- **SOP Score:** 11
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +9 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** dexterous manipulation, manipulation, robot
- **Zotero:** 待入库
- **Abstract:** Morphological differences across human and robot hands break motion-centric transfer of dexterous demonstrations: copying joint angles misplaces contacts, while matching fingertips ignores the rest of the hand. Since hands act on objects only through surface contact, we introduce CoMaR (Contact Map Representation), a morphology-agnostic interface encoding timed 3D contact positions, normals, and forces (t, p, n, f) in the head-camera frame.
- 📄 [arXiv](https://arxiv.org/abs/2612.22294) | 📥 [PDF](https://arxiv.org/pdf/2612.22294.pdf)

---

### 47. FakeFlickr: A Paired Benchmark for AI-Generated Image Detection with Recursive Generative Inpainting
- **SOP Score:** 11
- **SOP 评分证据:** Venue +5 | Institution +0 | Keywords +3 | Hardware +0 | Code +3 | cs.RO +0
- **Venue:** AAAI
- **Keywords:** manipulation
- **Zotero:** 待入库
- **Abstract:** As generative AI models produce increasingly realistic imagery, detecting synthetic content has become a critical research objective. However, existing benchmarks often introduce semantic biases or miss modern, high-resolution multi-stage manipulation pipelines. We introduce FakeFlickr, a benchmark of 349,613 fully generated or locally edited images paired with 31,783 real photographs from Flickr30k.
- 📄 [arXiv](https://arxiv.org/abs/2612.22133) | 📥 [PDF](https://arxiv.org/pdf/2612.22133.pdf)

---

### 48. Learning Where to Look: Privileged Observation-Goal Distillation for Active VLA Manipulation
- **SOP Score:** 11
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +9 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** manipulation, grasping, VLA
- **Zotero:** 待入库
- **Abstract:** Existing vision-language-action (VLA) policies primarily rely on passive visual observations, which may lack the evidence required for manipulation when targets are occluded or outside the field of view. We propose Privileged Observation-Goal Distillation (POGD), a framework that equips pretrained VLA policies with active wrist-camera viewpoint adjustment.
- 📄 [arXiv](https://arxiv.org/abs/2612.19612) | 📥 [PDF](https://arxiv.org/pdf/2612.19612.pdf)

---

### 49. Planning Far by Imagining Near: Long-Horizon Control with Short-Horizon World Models
- **SOP Score:** 11
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +9 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** manipulation, behavior cloning, world model
- **Zotero:** 待入库
- **Abstract:** We introduce Trajectory Prior World Model (TP-WM), a framework that learns which intermediate visual goals to pursue. Long-horizon planning with world models is expensive and error-prone, while short-horizon planning can miss the steps needed to reach distant goals. Instead of predicting an entire trajectory, our approach learns a denoising prior that imagines an intermediate subgoal and future keyframes from the current observation and goal image. The same prior serves two purposes.
- 📄 [arXiv](https://arxiv.org/abs/2612.20149) | 📥 [PDF](https://arxiv.org/pdf/2612.20149.pdf)

---

### 50. PolicyKF: Learning to Control a Kalman Filter
- **SOP Score:** 11
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +8 | Hardware +0 | Code +3 | cs.RO +0
- **Keywords:** locomotion, reinforcement learning
- **Zotero:** 待入库
- **Abstract:** Kalman noted estimation-control duality; learned policies have since reshaped control by mapping sensory evidence to actions. Filtering has not followed: model-driven filters still infer noise under an assumed model family before updating, so reliability hinges on that family and mismatch often forces reselection or retuning.
- 📄 [arXiv](https://arxiv.org/abs/2612.20605) | 📥 [PDF](https://arxiv.org/pdf/2612.20605.pdf)

---

### 51. Robotic Reward-R1: RL-Based Reward Model Training for World-Model-Driven VLA Policy
- **SOP Score:** 11
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +9 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** VLA, world model, reinforcement learning
- **Zotero:** 待入库
- **Abstract:** We present Robotic Reward-R1, a video-language reward model that reasons before it scores and that replaces the task-specific success classifier in world-model-based policy optimization without any in-domain reward training. Learned world models let Vision-Language-Action (VLA) policies improve by reinforcement learning in imagination, but the reward is still a classifier trained on labeled frames of each target task suite, and this classifier stops working outside the suite it was trained on.
- 📄 [arXiv](https://arxiv.org/abs/2612.19314) | 📥 [PDF](https://arxiv.org/pdf/2612.19314.pdf)

---

### 52. Sys0.5: Decoupling Action Generation from Physical Execution for Dexterous Manipulation
- **SOP Score:** 11
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +9 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** dexterous manipulation, manipulation, robot
- **Zotero:** 待入库
- **Abstract:** Remote robot APIs can bring general-purpose foundation models to robots with modest onboard compute, but their responses are long and variable, with a median response time of 845 ms in one measured configuration. This timing mismatch is especially consequential in contact-rich dexterous manipulation, where fingertip support and friction can shift within tens of milliseconds, potentially causing an object to slip before the next action chunk arrives.
- 📄 [arXiv](https://arxiv.org/abs/2612.19876) | 📥 [PDF](https://arxiv.org/pdf/2612.19876.pdf)

---

### 53. Trajectory and Variable Stiffness Generalization via Passivity-Preserving Dynamic Movement Primitives for Human-Robot Co-manipulation
- **SOP Score:** 11
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +9 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** humanoid, manipulation, robot
- **Zotero:** 待入库
- **Abstract:** Human-robot collaboration has been a driving factor of Industry 4.0, encouraged by safety-oriented manipulators such as cobots, which operate without protective barriers separating the human and robot workspace. These robots enable new programming paradigms for human operators, with Learning from Demonstration (LfD) being one of the emerging tools.
- 📄 [arXiv](https://arxiv.org/abs/2612.22309) | 📥 [PDF](https://arxiv.org/pdf/2612.22309.pdf)

---

### 54. Beyond Temporal Compression: Accelerating Visuomotor Policy Execution through Multi-Timescale Coordination
- **SOP Score:** 10
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +8 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** diffusion policy, manipulation
- **Zotero:** 待入库
- **Abstract:** Visuomotor policies learned from expert demonstrations often inherit the slow execution pace of human teleoperation. Temporal downsampling provides a straightforward way to shorten demonstration sequences, but removes intermediate action targets essential for precise manipulation. Instead, retaining both original and downsampled demonstrations provides complementary fine- and coarse-timescale supervision.
- 📄 [arXiv](https://arxiv.org/abs/2612.19693) | 📥 [PDF](https://arxiv.org/pdf/2612.19693.pdf)

---

### 55. DexMem: Powering Dexterity with Visual and Tactile Memory
- **SOP Score:** 10
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +8 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** dexterous manipulation, manipulation
- **Zotero:** 待入库
- **Abstract:** Dexterous manipulation requires retaining visual cues and contact events as finger motion hides objects and contact signals are no longer available. Existing robotic memory benchmarks mainly evaluate visual recall and procedural tracking, providing limited coverage of memory during finger interaction and the use of tactile history.
- 📄 [arXiv](https://arxiv.org/abs/2612.21537) | 📥 [PDF](https://arxiv.org/pdf/2612.21537.pdf)

---

### 56. MemoryDP: Memory-Augmented Causal Diffusion Policy for State-Ambiguous Manipulation
- **SOP Score:** 10
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +8 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** diffusion policy, manipulation
- **Zotero:** 待入库
- **Abstract:** Modern visuomotor policies have made rapid progress in robotic manipulation, but typically rely on short-term observations and struggle to capture non-Markovian dependencies. This limitation becomes critical in state-ambiguous manipulation, where visually recurring observations appear at different task phases and require different subsequent actions.
- 📄 [arXiv](https://arxiv.org/abs/2612.20459) | 📥 [PDF](https://arxiv.org/pdf/2612.20459.pdf)

---

### 57. Task-State Energy Fields for Safe Reactive Control under Contact Constraints: Theory and Application to Bimanual Robotic Manipulation
- **SOP Score:** 10
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +8 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** manipulation, grasping, robot, Isaac Lab
- **Zotero:** 待入库
- **Abstract:** Reactive manipulation requires motion responses that preserve physical contacts for grasping, supporting, and positioning objects while avoiding moving obstacles. Existing safety filters and energy-based governors either penalize every joint deviation from a nominal posture or decouple arm avoidance from the kinetic energy of the robot-object system.
- 📄 [arXiv](https://arxiv.org/abs/2612.21149) | 📥 [PDF](https://arxiv.org/pdf/2612.21149.pdf)

---

### 58. AtomHarness: Atomic-Level Harnessing for Efficient Agentic Robots
- **SOP Score:** 9
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +7 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** manipulation, VLA, robot
- **Zotero:** 待入库
- **Abstract:** Agentic robots have rapidly gained traction in robot manipulation. An LLM agent perceives the scene through tools and controls the arm with analytic primitives, often with a frozen vision-language-action model (VLA) as one more primitive. Such systems are robust where end-to-end policies are not. However, this robustness comes from calling the LLM at every step, which makes them expensive and slow. We ask whether the LLM is actually needed at every step.
- 📄 [arXiv](https://arxiv.org/abs/2612.22959) | 📥 [PDF](https://arxiv.org/pdf/2612.22959.pdf)

---

### 59. Auto-Insert: A Code-as-Policies Framework for Contact-Rich Manipulation
- **SOP Score:** 9
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +4 | Hardware +0 | Code +3 | cs.RO +2
- **Keywords:** manipulation, robot
- **Zotero:** 待入库
- **Abstract:** Frontier coding agents make Code-as-Policies (CaP) an appealing route to robot manipulation, revising control code directly against hardware APIs without demonstrations or policy training. On contact-rich insertion tasks, however, multi-hour CaP sessions routinely stall in heavy token spend. Inspecting failed revisions shows that agents do not lack coding skill, as they write URDF gravity compensation, subpixel edge fits, and SIFT/ECC registration from scratch.
- 📄 [arXiv](https://arxiv.org/abs/2612.22108) | 📥 [PDF](https://arxiv.org/pdf/2612.22108.pdf)

---

### 60. CAPE-VLA: Correntropy-Based Progressive Robust Learning for Continuous-Action VLA Models
- **SOP Score:** 9
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +7 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** manipulation, VLA, robot
- **Zotero:** 待入库
- **Abstract:** Vision-Language-Action (VLA) models remain vulnerable to multi-source perturbations, including visual degradation, action disturbances, and environmental changes, which can impair closed-loop execution during deployment. Training with heterogeneous perturbations introduces two challenges: complex perturbations may interfere with nominal skill acquisition, while extreme residuals may dominate optimization under quadratic objectives.
- 📄 [arXiv](https://arxiv.org/abs/2612.21666) | 📥 [PDF](https://arxiv.org/pdf/2612.21666.pdf)

---

### 61. Ego-MINT: Learning Generalist Manipulation Policies from Ego-Centric Human and Robot Data
- **SOP Score:** 9
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +7 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** manipulation, VLA, robot
- **Zotero:** 待入库
- **Abstract:** Training a foundational vision-language-action (VLA) policy across robot demonstrations, human demonstrations, and unlabeled egocentric videos faces embodiment mismatch and asymmetric supervision. Under this heterogeneity, exact trajectories rarely transfer, whereas abstract behaviors do. To this end, we introduce Ego-MINT, trained on 11,128 h of heterogeneous robot and human data.
- 📄 [arXiv](https://arxiv.org/abs/2612.19892) | 📥 [PDF](https://arxiv.org/pdf/2612.19892.pdf)

---

### 62. Emerge-Harness: Harnessing Skill-Specialized VLA for Robot Use Agent System
- **SOP Score:** 9
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +7 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** manipulation, VLA, robot
- **Zotero:** 待入库
- **Abstract:** Vision-Language-Action (VLA) models trained on task-level demonstrations must jointly capture task intentions and diverse local manipulation behaviors, making it difficult to explicitly organize, invoke, and selectively improve individual this http URL propose Skill4Harness, a Robot Use Agent (RUA) system that organizes robot capabilities into callable, skill-specific harnesses, each backed by a dedicated VLA expert.
- 📄 [arXiv](https://arxiv.org/abs/2612.22178) | 📥 [PDF](https://arxiv.org/pdf/2612.22178.pdf)

---

### 63. FullDexArt: Full-Body Dexterous Manipulation of Articulated Objects
- **SOP Score:** 9
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +9 | Hardware +0 | Code +0 | cs.RO +0
- **Keywords:** dexterous manipulation, manipulation, robot
- **Zotero:** 待入库
- **Abstract:** Synthesizing human-object interactions with articulated objects is a challenging task due to the need to coordinate whole-body motion with dexterous manipulation of moving object parts. We present FullDexArt, a pipeline for full-body dexterous manipulation of articulated objects in furnished scenes. Our approach combines an analytical grasp search, guided by an articulation-aware affordance field and a learned wrist comfort model, with learned body pose and motion priors and a deformable hand mo...
- 📄 [arXiv](https://arxiv.org/abs/2612.19799) | 📥 [PDF](https://arxiv.org/pdf/2612.19799.pdf)

---

### 64. I-WAM: Data-Efficient In-Context Learning from Human Videos with Supervised Interaction Tokens
- **SOP Score:** 9
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +7 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** manipulation, world model, robot
- **Zotero:** 待入库
- **Abstract:** In-context robot imitation asks a policy to perform the manipulation task shown in a single human video within its own workspace, without updating weights at test time. Current world action models condition directly on raw human videos and infer the demonstrated interactions only indirectly through future-frame and action losses, which forces them to rely on large robot pretraining corpora and extensive human-robot paired datasets.
- 📄 [arXiv](https://arxiv.org/abs/2612.21000) | 📥 [PDF](https://arxiv.org/pdf/2612.21000.pdf)

---

### 65. Intent-Driven Shared Autonomy Enables In-Hand Manipulation in Dexterous Teleoperation
- **SOP Score:** 9
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +7 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** manipulation, reinforcement learning, robot
- **Zotero:** 待入库
- **Abstract:** In-hand manipulation, such as rotating or sliding a grasped object, is central to dexterous hands but is hard to demonstrate through teleoperation for real-world data. Without force feedback, the teleoperator cannot act reactively, and their finger motions do not carry over to a robot hand with a different morphology. We ask whether the operator can instead specify only the desired manipulation intent through hand gestures while a learned controller coordinates the robot's fingers.
- 📄 [arXiv](https://arxiv.org/abs/2612.20185) | 📥 [PDF](https://arxiv.org/pdf/2612.20185.pdf)

---

### 66. KA-VLA: A Kinematics-Aware Vision-Language-Action Model for Cross-Embodiment Transfer
- **SOP Score:** 9
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +7 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** manipulation, VLA, robot
- **Zotero:** 待入库
- **Abstract:** Learning from diverse robot embodiments requires VLA models to capture both shared manipulation skills and embodiment-specific kinematics, making effective representations of robot structure important for policy learning and cross-embodiment generalization. We propose KA-VLA, a kinematics-aware vision-language-action model that explicitly conditions action generation on robot morphology.
- 📄 [arXiv](https://arxiv.org/abs/2612.22208) | 📥 [PDF](https://arxiv.org/pdf/2612.22208.pdf)

---

### 67. KeyTree: Efficient RL Post-Training for Interactive Robot World Models with Adaptive Prefix Trees
- **SOP Score:** 9
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +7 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** world model, reinforcement learning, robot
- **Zotero:** 待入库
- **Abstract:** Interactive robot world models let policies be trained and evaluated without real-world interaction, but a policy is only as good as the physics of its model. Reinforcement learning (RL) post-training can optimize physical consistency, yet it is prohibitively expensive for these autoregressive models, and mostly wasted: physically critical moments are sparse, so most frames carry little signal yet cost as much as the rest.
- 📄 [arXiv](https://arxiv.org/abs/2612.19717) | 📥 [PDF](https://arxiv.org/pdf/2612.19717.pdf)

---

### 68. LinkAgent 1.0: Bridging Continuous Human-Robot Interaction and Long-Horizon Embodied Task Execution
- **SOP Score:** 9
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +7 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** humanoid, robot, embodied
- **Zotero:** 待入库
- **Abstract:** As robots are deployed at scale in real-world services, they must track evolving requirements from multiple users across interleaved topics and execute long-horizon tasks from environmental feedback. However, speaker switching and interruptions often cause requirements to be misattributed and unfinished topics to be lost, while long-horizon execution demands tracking step dependencies, adapting to mid-task changes, and verifying goal completion. To bridge this gap, we propose LinkAgent 1.
- 📄 [arXiv](https://arxiv.org/abs/2612.22771) | 📥 [PDF](https://arxiv.org/pdf/2612.22771.pdf)

---

### 69. Mix and Match: Amplifying Human Demonstrations with Mixed-Embodiment Data
- **SOP Score:** 9
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +7 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** manipulation, imitation learning, robot
- **Zotero:** 待入库
- **Abstract:** Imitation learning for robot manipulation faces a fundamental data tradeoff. Human demonstrations are cheap and scalable but lack labels in the robot's action space, whereas teleoperated robot demonstrations provide exact action supervision at a much higher collection cost. Existing approaches typically collect these domains separately, leaving the correspondence between human and robot behavior to be inferred during learning.
- 📄 [arXiv](https://arxiv.org/abs/2612.21253) | 📥 [PDF](https://arxiv.org/pdf/2612.21253.pdf)

---

### 70. ORTHOBASE: Learning Base-Pose Sequences for Multi-Object Mobile Manipulation from Top-Down Orthographic Scene Projections
- **SOP Score:** 9
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +7 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** manipulation, reinforcement learning, robot
- **Zotero:** 待入库
- **Abstract:** Mobile manipulators must decide where to position their base and in which order to grasp objects distributed across one or more workspaces. Existing sequential planners rely on explicit object poses and accurate feasibility estimates, whereas visual base-placement methods address a single manipulation goal. We present ORTHOBASE, a two-stage framework that plans base-pose sequences from top-down orthographic scene projections.
- 📄 [arXiv](https://arxiv.org/abs/2612.20144) | 📥 [PDF](https://arxiv.org/pdf/2612.20144.pdf)

---

### 71. Reshaping Action Flow: Behavior Correction for Flow-Matching Vision-Language-Action Policies
- **SOP Score:** 9
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +7 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** manipulation, VLA, robot
- **Zotero:** 待入库
- **Abstract:** Vision-language-action (VLA) models have shown remarkable capability across diverse manipulation tasks. After deployment, however, a pretrained policy may encounter situations unseen during training, such as an unexpected obstacle that requires a change in its usual behavior. Existing approaches either intervene at inference time, leaving the policy unchanged, or fine-tune it on new demonstrations, which can disrupt its original capabilities.
- 📄 [arXiv](https://arxiv.org/abs/2612.19798) | 📥 [PDF](https://arxiv.org/pdf/2612.19798.pdf)

---

### 72. StereoHOI: Metric 3D Hand-Object Interaction Recovery from Egocentric Stereo Videos
- **SOP Score:** 9
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +9 | Hardware +0 | Code +0 | cs.RO +0
- **Keywords:** embodied AI, manipulation, embodied
- **Zotero:** 待入库
- **Abstract:** Reconstructing 3D hand-object interaction (HOI) in physical metric space is important for skill learning in embodied AI and robotic manipulation. Existing HOI recovery approaches mostly rely on RGB observations from monocular images or video streams, where the lack of binocular metric scale makes physical hand-object alignment challenging, often necessitating expensive test-time optimization.
- 📄 [arXiv](https://arxiv.org/abs/2612.21135) | 📥 [PDF](https://arxiv.org/pdf/2612.21135.pdf)

---

### 73. Turning Actions Against Policies: Adversarial 3D Objects for Vision-Language-Action Models
- **SOP Score:** 9
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +7 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** manipulation, VLA, robot
- **Zotero:** 待入库
- **Abstract:** Vision-language-action (VLA) models couple visual perception with robotic control, making their actions vulnerable to adversarial changes in workspace appearance. We study adversarial 3D textures on a fixed carrier placed in the robot's workspace, where only the surface texture is optimized to disrupt closed-loop manipulation.
- 📄 [arXiv](https://arxiv.org/abs/2612.21649) | 📥 [PDF](https://arxiv.org/pdf/2612.21649.pdf)

---

### 74. Vision-Grounded Metric Primitives for Precise and Compositional Robotic Manipulation
- **SOP Score:** 9
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +7 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** manipulation, VLA, robot
- **Zotero:** 待入库
- **Abstract:** Robotic manipulation requires both flexible instruction understanding and precise geometric execution, from numerical placement constraints and object-attribute comparisons to ordered multi-step operations. Despite advances in vision-language-action (VLA) models, satisfying explicit metric and compositional constraints remains challenging.
- 📄 [arXiv](https://arxiv.org/abs/2612.21781) | 📥 [PDF](https://arxiv.org/pdf/2612.21781.pdf)

---

### 75. VTL-GraphNet: A Graph-based Visual-Tactile-Language Fusion Framework with Derived High-level Semantic Priors
- **SOP Score:** 9
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +9 | Hardware +0 | Code +0 | cs.RO +0
- **Keywords:** dexterous manipulation, manipulation, embodied
- **Zotero:** 待入库
- **Abstract:** Visual-tactile perception is essential for intelligent robotic manipulation, providing complementary information about object appearance and physical properties. However, existing methods mainly rely on convolutional or Transformer-based architectures, which provide limited explicit modeling of patch-level relational dependencies and high-level semantic information.
- 📄 [arXiv](https://arxiv.org/abs/2612.21599) | 📥 [PDF](https://arxiv.org/pdf/2612.21599.pdf)

---

### 76. Which VLAs Learn a Grasp That Transfers to New Object Positions?
- **SOP Score:** 9
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +7 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** grasping, VLA, robot
- **Zotero:** 待入库
- **Abstract:** Vision-language-action (VLA) models are commonly evaluated end to end, where one policy must locate the target, reach it, grasp it, and complete the task. When such a policy fails under a distribution shift, the final score does not reveal which part of this chain failed. For instance, on the position swap of LIBERO-PRO, eight policies that achieve 96.8 to 100% on LIBERO-Object fall to 0 to 18%, and this collapse does not show whether their grasping ability itself fails to generalize.
- 📄 [arXiv](https://arxiv.org/abs/2612.21161) | 📥 [PDF](https://arxiv.org/pdf/2612.21161.pdf)

---

### 77. BioScout: Agentic Evidence Navigation for Biomedical Knowledge Graph Link Prediction
- **SOP Score:** 8
- **SOP 评分证据:** Venue +5 | Institution +0 | Keywords +3 | Hardware +0 | Code +0 | cs.RO +0
- **Venue:** AAAI
- **Keywords:** behavior cloning
- **Zotero:** 待入库
- **Abstract:** Link prediction over biomedical knowledge graphs (KGs) supports drug repurposing, drug-drug interaction prediction, and target discovery. Compared with general KGs, biomedical KGs involve specialized relation semantics, with query-relevant evidence often sparse and distributed across multiple hops. Large language models (LLMs) can leverage biomedical knowledge and entity semantics but cannot process a full KG, requiring a compact, query-specific evidence subgraph.
- 📄 [arXiv](https://arxiv.org/abs/2612.20542) | 📥 [PDF](https://arxiv.org/pdf/2612.20542.pdf)

---

### 78. Can an Optimizer Agent Replace a Learning-Rate Sweep? A Diagnostic Study of Agent-in-the-Loop Optimization for VLA Post-Training
- **SOP Score:** 8
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +3 | Hardware +0 | Code +3 | cs.RO +2
- **Keywords:** VLA
- **Zotero:** 待入库
- **Abstract:** Agent-in-the-loop optimizers let a coding agent rewrite the optimizer while a model trains, and have been reported to match or improve on fixed recipes not tuned for the target setting when models are trained from scratch. We ask whether this carries over to vision-language-action (VLA) post-training, where runs are short, the model is pretrained, and the goal is closed-loop task success. We fine-tune $\pi_{0.
- 📄 [arXiv](https://arxiv.org/abs/2612.22083) | 📥 [PDF](https://arxiv.org/pdf/2612.22083.pdf)

---

### 79. DIFF-AE: Filling the Detail Gap in Visual Tokenizers with Diffusion Decoding
- **SOP Score:** 8
- **SOP 评分证据:** Venue +5 | Institution +0 | Keywords +3 | Hardware +0 | Code +0 | cs.RO +0
- **Venue:** AAAI
- **Keywords:** manipulation
- **Zotero:** 待入库
- **Abstract:** A visual tokenizer plays a critical role in modern generative pipelines, as its reconstruction quality effectively determines the upper bound of overall generation performance. However, widely used KL-VAEs still suffer from reconstruction artifacts, which our spectral analysis attributes to a pronounced mid-high-frequency reconstruction gap. To address this, we propose DIFF-AE, which replaces the KL-VAE decoder with a diffusion model.
- 📄 [arXiv](https://arxiv.org/abs/2612.20848) | 📥 [PDF](https://arxiv.org/pdf/2612.20848.pdf)

---

### 80. Direct Text-Driven Humanoid Control as Motion Diffusion
- **SOP Score:** 8
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +8 | Hardware +0 | Code +0 | cs.RO +0
- **Keywords:** humanoid, world model
- **Zotero:** 待入库
- **Abstract:** Text-driven humanoid control either pairs a kinematic motion generator with a separate tracking policy or trains a direct action-space policy via teacher imitation. Both paradigms still rely on a separately trained tracker, incurring heavy compute and semantic degradation when plans cannot be tracked, or imitation errors that guarantee neither physical stability nor text alignment.
- 📄 [arXiv](https://arxiv.org/abs/2612.22772) | 📥 [PDF](https://arxiv.org/pdf/2612.22772.pdf)

---

### 81. Don't Shoot from One End: A Preplay Planner for Frozen JEPA World Models
- **SOP Score:** 8
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +3 | Hardware +0 | Code +3 | cs.RO +2
- **Keywords:** world model
- **Zotero:** 待入库
- **Abstract:** Pretrained JEPA world models predict latent dynamics accurately, yet planning with them fails on long-horizon tasks that require a detour. The cause lies in how planning is posed: existing planners fix only the current state and push the predicted future toward the goal, but latent distance does not measure reachability, so paths that must first move away from the goal lose to staying stuck at the obstacle.
- 📄 [arXiv](https://arxiv.org/abs/2612.21260) | 📥 [PDF](https://arxiv.org/pdf/2612.21260.pdf)

---

### 82. Interpretability (Propositional and Mechanistic) Needs Behavior
- **SOP Score:** 8
- **SOP 评分证据:** Venue +5 | Institution +0 | Keywords +3 | Hardware +0 | Code +0 | cs.RO +0
- **Venue:** AAAI
- **Keywords:** manipulation
- **Zotero:** 待入库
- **Abstract:** As LLMs become more capable, researchers have turned to ``under-the-hood'' methods, using mechanistic interpretability techniques to test whether LLMs learn and maintain internal representations that function as beliefs, desires, or intentions. We argue that, as currently practiced, attitude attributions drawn from these methods rest on insevere tests.
- 📄 [arXiv](https://arxiv.org/abs/2612.22864) | 📥 [PDF](https://arxiv.org/pdf/2612.22864.pdf)

---

### 83. Is Action Repair Enough for Embodied Planning? Joint Grounding-Action Repair from Plan Evidence
- **SOP Score:** 8
- **SOP 评分证据:** Venue +5 | Institution +0 | Keywords +1 | Hardware +0 | Code +0 | cs.RO +2
- **Venue:** AAAI
- **Keywords:** embodied
- **Zotero:** 待入库
- **Abstract:** Embodied planning is a key capability in agentic robotics, enabling agents to transform perceptual observations and task instructions into executable action sequences through symbolic grounding and reasoning. Recent action-repair methods improve such systems by revising flawed action domains from plan evidence. However, they typically assume that task-specific symbolic grounding is error-free, an assumption that is difficult to satisfy in robotic applications with noisy perception and language.
- 📄 [arXiv](https://arxiv.org/abs/2612.21312) | 📥 [PDF](https://arxiv.org/pdf/2612.21312.pdf)

---

### 84. KKT-Inspired Learning for Balancing Safety and Progress in Driving Planners
- **SOP Score:** 8
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +3 | Hardware +0 | Code +3 | cs.RO +2
- **Keywords:** imitation learning
- **Zotero:** 待入库
- **Abstract:** End-to-end driving planners predominantly rely on imitation learning, which implicitly entangles safety, progress, and other driving objectives within expert trajectories. Motivated by the distinct roles of safety constraints and progress optimization, we propose an asymmetric learning framework that combines explicit physical safety supervision with imitation learning.
- 📄 [arXiv](https://arxiv.org/abs/2612.22782) | 📥 [PDF](https://arxiv.org/pdf/2612.22782.pdf)

---

### 85. Learning the Low-Dimensional Structure of Locomotion for Biomechanics-in-the-Loop Exoskeleton Control
- **SOP Score:** 8
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +6 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** locomotion, robot
- **Zotero:** 待入库
- **Abstract:** Estimators trained on a population bring the plantarflexor demand from the laboratory to a new wearer. Their accuracy shows that they transfer and leaves open what they carry over. This work characterizes the locomotor state that such an estimator learns and validates it in biomechanics-in-the-loop control of an ankle exoskeleton. SCALE is a causal estimator supervised by musculoskeletal analysis.
- 📄 [arXiv](https://arxiv.org/abs/2612.22762) | 📥 [PDF](https://arxiv.org/pdf/2612.22762.pdf)

---

### 86. Moisture-State-Dependent Manipulation of Textile Materials through Imitation Learning with Contact Heat-Flow Sensing
- **SOP Score:** 8
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +6 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** manipulation, imitation learning
- **Zotero:** 待入库
- **Abstract:** Imitation-learning-based action generation has attracted attention for reducing the need to design task-specific action rules and motion sequences. To manipulate a wider range of objects, robots must adapt their actions to object states, such as the moisture state of textile materials, which is sometimes difficult to determine visually.
- 📄 [arXiv](https://arxiv.org/abs/2612.21338) | 📥 [PDF](https://arxiv.org/pdf/2612.21338.pdf)

---

### 87. Policy-Conditioned Agentic Teaching: LLMs as Teachers that Improve VLA Performance at the Competence Frontier
- **SOP Score:** 8
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +6 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** manipulation, VLA
- **Zotero:** 待入库
- **Abstract:** Vision-language-action (VLA) policies often struggle to generalize beyond their training demonstrations, whereas large language model (LLM) agents can now solve manipulation scenes in simulation through structured tool calls. However, existing data generation pipelines ignore the learner, and policy-as-a-tool frameworks assist only at execution time without improving the policy itself.
- 📄 [arXiv](https://arxiv.org/abs/2612.21809) | 📥 [PDF](https://arxiv.org/pdf/2612.21809.pdf)

---

### 88. Restorative Swarming: Decomposing Behavioral Rehabilitation in LLM Agent Networks
- **SOP Score:** 8
- **SOP 评分证据:** Venue +5 | Institution +0 | Keywords +3 | Hardware +0 | Code +0 | cs.RO +0
- **Venue:** AAAI
- **Keywords:** manipulation
- **Zotero:** 待入库
- **Abstract:** As LLM agents increasingly operate in multi-agent settings with limited oversight and no single point of control, adversarial agents that violate community norms or infringe on shared infrastructure create a governance problem. Disciplinary responses such as blocking require direct control over the rogue that the intervener may lack. We propose restorative swarming, in which a coordinated swarm of benevolent agents pressures a rogue with cooperative actions and reflective messages.
- 📄 [arXiv](https://arxiv.org/abs/2612.19277) | 📥 [PDF](https://arxiv.org/pdf/2612.19277.pdf)

---

### 89. Revisiting Exo2Ego in Robotics: Single-Step vs. Multi-Step Spatial Perspective Synthesis
- **SOP Score:** 8
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +6 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** flow matching, robot
- **Zotero:** 待入库
- **Abstract:** In human-robot interaction, robots often need to render a scene from a human's point of view to effectively collaborate. Recent approaches increasingly rely on multi-step generative models, such as diffusion, to synthesize these spatial perspectives. However, the literature, especially in robotics, often overlooks whether the underlying exocentric-to-egocentric mapping is genuinely highly ambiguous or largely deterministic.
- 📄 [arXiv](https://arxiv.org/abs/2612.21962) | 📥 [PDF](https://arxiv.org/pdf/2612.21962.pdf)

---

### 90. SemAct-VLA: Causal Mask-to-Action Tuning for Online Target Rebinding
- **SOP Score:** 8
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +6 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** manipulation, VLA
- **Zotero:** 待入库
- **Abstract:** Vision-language-action (VLA) policies encode the manipulation target implicitly inside a language-conditioned action process. Consequently, updating an instruction after motion has begun may change the recognized phrase without revising the object that the policy is already acting toward. We introduce SemAct-VLA, which externalizes the active target as a mutable open-vocabulary mask binding and causally tunes the VLA Action Expert to obey this binding.
- 📄 [arXiv](https://arxiv.org/abs/2612.21044) | 📥 [PDF](https://arxiv.org/pdf/2612.21044.pdf)

---

### 91. SemBridge: Shared Semantic Mapping for Navigation across Heterogeneous Robots
- **SOP Score:** 8
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +6 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** locomotion, robot
- **Zotero:** 待入库
- **Abstract:** Heterogeneous multi-robot systems can benefit from shared exploration experience, but differences in viewpoints, locomotion, and control interfaces hinder its reuse across platforms. We present SemBridge, a shared semantic mapping framework that connects compact exploration memory with navigation adapted to the receiving robot. SemBridge compresses visual observations and motion records into semantic places, landmarks, and topological relations.
- 📄 [arXiv](https://arxiv.org/abs/2612.22314) | 📥 [PDF](https://arxiv.org/pdf/2612.22314.pdf)

---

### 92. SpeechForcing: Streaming Co-Speech Motion Generation for Humanoid Robots
- **SOP Score:** 8
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +6 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** humanoid, robot
- **Zotero:** 待入库
- **Abstract:** Generating expressive humanoid motion from speech is essential for natural human-robot interaction. While recent methods have begun to generate motion directly for robot embodiments, achieving coherent and responsive motion during continuous speech remains challenging. Existing approaches typically rely on window-based generation, which is fundamentally ill-suited for causal streaming.
- 📄 [arXiv](https://arxiv.org/abs/2612.21790) | 📥 [PDF](https://arxiv.org/pdf/2612.21790.pdf)

---

### 93. Tactile sensors on Fin-Ray fingers for high-speed, high-accuracy robotic assembly
- **SOP Score:** 8
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +3 | Hardware +0 | Code +3 | cs.RO +2
- **Keywords:** grasping
- **Zotero:** 待入库
- **Abstract:** Soft fingers can compensate for geometry variation in both the grasping and insertion phases of assembly---even at high-speed due to passive, low-inertia compliance. However, compliant fingers typically have limited positioning accuracy due to unmeasured and complex finger deformation; limiting their use in high-speed assembly. We address this by integrating commercial tactile sensors to a medium-stiffness adapted Fin-Ray finger.
- 📄 [arXiv](https://arxiv.org/abs/2612.19742) | 📥 [PDF](https://arxiv.org/pdf/2612.19742.pdf)

---

### 94. VLAlign: Bridging Navigation and Manipulation through a Learned Alignment Model
- **SOP Score:** 8
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +6 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** manipulation, imitation learning
- **Zotero:** 待入库
- **Abstract:** Manipulation policies learned through imitation learning excel at dexterous tasks. However, in a mobile manipulation system, navigation rarely guarantees suitable initialization states for downstream manipulation. We introduce VLAlign, a model for last-mile alignment that predicts policy-compatible whole-body initialization states from multi-view RGB observations and task instructions. VLAlign learns directly from manipulation demonstrations without additional policy rollouts.
- 📄 [arXiv](https://arxiv.org/abs/2612.20474) | 📥 [PDF](https://arxiv.org/pdf/2612.20474.pdf)

---

## 👀 SOP 关注论文 (5–7.99 分)

- **ActAlign: Action-Aware Representation Alignment for Generalizable Vision-Language-Action Models** (SOP: 7) [Link](https://arxiv.org/abs/2612.21677)
- **Antaedon - React Like a Human, Act One Step at a Time - From Next-Token Prediction to Closed-Loop Robot Manipulation** (SOP: 7) [Link](https://arxiv.org/abs/2612.21894)
- **Beyond Task Success: Benchmarking and Improving Manipulation Safety in Cluttered Scenes** (SOP: 7) [Link](https://arxiv.org/abs/2612.20880)
- **Built for the Long Run: Sustained Mobile Manipulation under Incomplete Knowledge and Execution Uncertainty** (SOP: 7) [Link](https://arxiv.org/abs/2612.21816)
- **Embodied Task Topology: Discovering Task Relationships from Embodied Motion** (SOP: 7) [Link](https://arxiv.org/abs/2612.20749)
- **Fast World Models Without Losing Sight of Objects** (SOP: 7) [Link](https://arxiv.org/abs/2612.20875)
- **FRAME: Fact-Grounded Reasoning and Arbitration for Multiple Embodied Agents on Edge Devices** (SOP: 7) [Link](https://arxiv.org/abs/2612.22655)
- **FunFrame: Function-Centric Role Frames for Embodied Interaction** (SOP: 7) [Link](https://arxiv.org/abs/2612.21997)
- **JEPAGeneralist: Generalizing Action-Conditioned Latent World Models with Video Model Rewards** (SOP: 7) [Link](https://arxiv.org/abs/2612.19163)
- **Scaling Native Robot Control in Foundation Models from Pre-Training to Real-Time Deployment** (SOP: 7) [Link](https://arxiv.org/abs/2612.22941)
- **TrickDog: Learning Quadrupedal Skateboarding Tricks via Interaction-Gated Reference Progress** (SOP: 7) [Link](https://arxiv.org/abs/2612.20170)
- **Vec-DESPOT: Vectorized Belief-Tree Search on CPUs for Online POMDP Planning** (SOP: 7) [Link](https://arxiv.org/abs/2612.19910)
- **"Subtask Is All You Need" (and some more): A Subtask-Conditioned Control DiT for Robot Manipulation on VLABench** (SOP: 6) [Link](https://arxiv.org/abs/2612.20742)
- **Action-Free Spatial Supervision Boosts Hand-Eye Generalization** (SOP: 6) [Link](https://arxiv.org/abs/2612.19323)
- **Bayesian-RUA: Posterior-Guided Epistemic Control Across Robot-Use Agents** (SOP: 6) [Link](https://arxiv.org/abs/2612.22791)
- **Bri4Dge: Bridging Agent Reasoning with World Model Prediction through 4D Point Steering** (SOP: 6) [Link](https://arxiv.org/abs/2612.19475)
- **Bridging the Reachability-Completion Gap in Active UAV Vision-Language Navigation: A Benchmark and Framework** (SOP: 6) [Link](https://arxiv.org/abs/2612.22279)
- **CoEgoGuide: Learning Handler-Aware Navigation for Robot Guide Dogs from Paired Robot and Human Egocentric Views** (SOP: 6) [Link](https://arxiv.org/abs/2612.19403)
- **CP-VLA: Coding Prior-Guided Visual Token Pruning for Efficient Vision-Language-Action Models** (SOP: 6) [Link](https://arxiv.org/abs/2612.22363)
- **DemoEvo: Agentic Evolution beyond a Single Human Demonstration toward Deployable Robot Skills** (SOP: 6) [Link](https://arxiv.org/abs/2612.19550)
- **Development of a Low-Cost 3D-Printed Four-Degree-of-Freedom Delta Robot as a Multidisciplinary Engineering Education Platform** (SOP: 6) [Link](https://arxiv.org/abs/2612.22352)
- **Dirtflow: Adapting 3D Generative Models for Minecraft World Editing** (SOP: 6) [Link](https://arxiv.org/abs/2612.20237)
- **Don't Retrain, Re-Frame: Kinematic Re-Anchoring as a Geometric Interface for Spatial Generalization of Frozen VLAs** (SOP: 6) [Link](https://arxiv.org/abs/2612.22954)
- **DriveDistill: A Unified Distillation Framework for Real-Time Autonomous Driving with Vision-Language-Action Models** (SOP: 6) [Link](https://arxiv.org/abs/2612.21380)
- **DuplexWAM: Memory Deserves Its Own Expert in World Action Models** (SOP: 6) [Link](https://arxiv.org/abs/2612.20826)
- **EASE: Guiding Vision-Language-Action Model Quantization with Execution-Aware Sensitivity** (SOP: 6) [Link](https://arxiv.org/abs/2612.19715)
- **Efficient Reward Manipulation Attacks against GRPO under RLVR** (SOP: 6) [Link](https://arxiv.org/abs/2612.21403)
- **EgoHOIR: A Benchmark for Hand-Object Interaction Recovery from Egocentric Video** (SOP: 6) [Link](https://arxiv.org/abs/2612.20864)
- **EgoWrist: Reconstructing World-Space Hand Interaction from Head and Wrist Videos** (SOP: 6) [Link](https://arxiv.org/abs/2612.22525)
- **Emerge-ICL: A Unified Interaction Context for Robot Use Agent System** (SOP: 6) [Link](https://arxiv.org/abs/2612.22199)
- **ForensicWorld: A Residual World Model of Authentic Imaging for Generalizable Image Manipulation Localization** (SOP: 6) [Link](https://arxiv.org/abs/2612.19747)
- **Future-Action-Aware Grasp Intent Reasoning for Multi-Step Service Robot Manipulation** (SOP: 6) [Link](https://arxiv.org/abs/2612.19756)
- **GET-VLA: Grounded Execution Tokens for Compact Vision-Language-Action Policies** (SOP: 6) [Link](https://arxiv.org/abs/2612.21757)
- **PRIORA: Integrating Multimodal Reasoning and Learned Action Priors for Generalist Robot Manipulation** (SOP: 6) [Link](https://arxiv.org/abs/2612.22936)
- **Real-Time Volumetric Prediction of Intrinsic Tissue Deformation in 4D Optical Coherence Tomography for Robot Motion Planning** (SOP: 6) [Link](https://arxiv.org/abs/2612.19458)
- **Reasoning, Planning, Action: Physical-structured reasoning and dynamic planning for Articulated Object Manipulation Policy Learning** (SOP: 6) [Link](https://arxiv.org/abs/2612.21448)
- **ScaleMore: Scaling Object Motion Representations for Robotic Manipulation** (SOP: 6) [Link](https://arxiv.org/abs/2612.22658)
- **Spotlight-WAM: Interaction Grounding for Few-Shot Robot Manipulation** (SOP: 6) [Link](https://arxiv.org/abs/2612.22905)
- **Stage-Wise Deterministic Inference for Vision-Language-Action Models** (SOP: 6) [Link](https://arxiv.org/abs/2612.20552)
- **Think Faster, Act Better: Scaling Down Tool-Free Robot-Use Agents** (SOP: 6) [Link](https://arxiv.org/abs/2612.21840)
- **Toward Observability in Physical AI: Offline Diagnostics for Imitation-Learning Policies in Robotics** (SOP: 6) [Link](https://arxiv.org/abs/2612.19325)
- **Understanding Active Perception in MLLM-Based Robot Policies** (SOP: 6) [Link](https://arxiv.org/abs/2612.20083)
- **Uni-StereoX: Metric Point Clouds as Shared State for Robot-Use Agents** (SOP: 6) [Link](https://arxiv.org/abs/2612.22483)
- **VIREO: Visual-Inertial-based Reconstruction with Euclidean-Distance Optimization** (SOP: 6) [Link](https://arxiv.org/abs/2612.19402)
- **When Fine-Tuning Drifts: Mitigating Policy Drift with Base Action-Field Regularization** (SOP: 6) [Link](https://arxiv.org/abs/2612.20995)
- **Actively Detachable Surgical Tool Modules for the Surgenoid: Toward Skin-Surgery Tasks with General-Purpose Robots** (SOP: 5) [Link](https://arxiv.org/abs/2612.20467)
- **Agentic Controller Design from Quantitative and Natural-Language Feedback** (SOP: 5) [Link](https://arxiv.org/abs/2612.22550)
- **AuxGeoWAM: Auxiliary Geometry Denoising for World Action Models** (SOP: 5) [Link](https://arxiv.org/abs/2612.21728)
- **Cone-LIO: Cone Casting for Dynamic Point Removal in LiDAR-Inertial Odometry in Urban Environments** (SOP: 5) [Link](https://arxiv.org/abs/2612.20116)
- **DCTM-RRT: Distributed and Communication-Aware Temporal Memory-Based RRT Exploration for Multi-AGV in Unknown Environments** (SOP: 5) [Link](https://arxiv.org/abs/2612.20025)
- **Depth-Aware Visual Manipulation Relationship Reasoning with Gated Decoder-Layer Aggregation** (SOP: 5) [Link](https://arxiv.org/abs/2612.20850)
- **Drift-Aware Cooperative Localization on SE(3) for MAV Swarms** (SOP: 5) [Link](https://arxiv.org/abs/2612.21203)
- **From general-purpose software to laboratory-specific methods: coding-agent-assisted animal tracking** (SOP: 5) [Link](https://arxiv.org/abs/2612.21387)
- **IndoorUAV-v2: Benchmarking Indoor Vision-Language UAV Navigation at Larger Scale and Higher Fidelity** (SOP: 5) [Link](https://arxiv.org/abs/2612.20084)
- **LapDiGS: Real-Time Anatomy-Consistent Laparoscopic Simulation via Video Diffusion and Relightable Gaussian Splatting** (SOP: 5) [Link](https://arxiv.org/abs/2612.19636)
- **Physics-Aware World Model and Grouped MPPI Control for Product Firing Quality in a Roller Kiln Physics Twin** (SOP: 5) [Link](https://arxiv.org/abs/2612.21472)
- **Reins: Agentic Autonomous Driving** (SOP: 5) [Link](https://arxiv.org/abs/2612.22840)
- **TTRG-Planner: A Robust Multi-Story Global Path Planner** (SOP: 5) [Link](https://arxiv.org/abs/2612.22667)

## 📊 今日统计
- 评分机制: `paper-evaluation-sop-v1`
- 总抓取: 1274 篇 | 精选: 94 篇 | 关注: 58 篇 | 过滤: 1122 篇
