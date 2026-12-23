# 🤖 具身智能/机器人学术日报 (2026-12-22)

## 🏆 SOP 精选论文 (≥ 8 分)

### 1. Lagrange: Topology-Aware Compilation and Adaptive Contact-Pool Isolation for Heterogeneous GPU Robot Learning
- **SOP Score:** 31
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +26 | Hardware +0 | Code +3 | cs.RO +2
- **Keywords:** humanoid, locomotion, robot learning, manipulation, reinforcement learning, terrain, robot, MuJoCo
- **Zotero:** 待入库
- **Abstract:** GPU-parallel physics engines accelerate robot reinforcement learning by stepping thousands of environments in lockstep inside a single compiled execution graph. However, this design assumes a static scene topology and a fixed shared contact pool across all parallel worlds. When training spans heterogeneous scenes, such as variable-object clutter, articulated furniture, uneven terrain, or multiple robot morphologies, practitioners must either pad every world to the union of all objects, wasting m...
- 📄 [arXiv](https://arxiv.org/abs/2612.33284) | 📥 [PDF](https://arxiv.org/pdf/2612.33284.pdf)

---

### 2. Counterfactual Residual Learning for Arm-Induced Dynamic Coupling in Wheeled Bipedal Robots
- **SOP Score:** 28
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +26 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** bipedal, locomotion, whole-body control, manipulation, reinforcement learning, agile, robot, MuJoCo
- **Zotero:** 待入库
- **Abstract:** Wheeled bipedal robots enable more agile and efficient loco-manipulation than purely legged robots. However, due to their inherently unstable dynamics, arm-induced dynamic coupling readily degrades both locomotion tracking accuracy and body stability. We propose counterfactual residual learning (CRL), a hierarchical whole-body control framework that augments existing nominal locomotion and manipulation controllers instead of training a full control stack end to end.
- 📄 [arXiv](https://arxiv.org/abs/2612.34182) | 📥 [PDF](https://arxiv.org/pdf/2612.34182.pdf)

---

### 3. WBC-Agent: Scaling Self-Improving Agents for Humanoid Whole-Body Control
- **SOP Score:** 24
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +18 | Hardware +4 | Code +0 | cs.RO +2
- **Keywords:** humanoid, locomotion, whole-body control, manipulation
- **Zotero:** 待入库
- **Abstract:** Scaling autonomous self-improvement offers a path toward general-purpose humanoids whose capabilities continually expand through experience. Existing agentic frameworks developed primarily for robotic manipulation struggle to bridge the gap between agent reasoning and the real-time, high-dimensional demands of whole-body control. We introduce WBC-Agent, a framework for scaling humanoid self-improvement through open-ended exploration.
- 📄 [arXiv](https://arxiv.org/abs/2612.32725) | 📥 [PDF](https://arxiv.org/pdf/2612.32725.pdf)

---

### 4. Do as SIMON Says: Agentic Self-Improving Motion Synthesis for Humanoid Robots
- **SOP Score:** 21
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +19 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** humanoid, robot learning, sim-to-real, manipulation, robot
- **Zotero:** 待入库
- **Abstract:** We study agentic humanoid robot learning through self-improving motion synthesis, leveraging coding agents' reasoning, tool use, and continual learning. Our approach rests on three insights: (1) high-DoF whole-body motion can be produced by editable code, (2) comparing kinematic references with physical execution reveals kinematic-dynamic mismatches, and (3) language-only recursive self-improvement distills verified reflections, tools, and skills into transferable context without weight updates.
- 📄 [arXiv](https://arxiv.org/abs/2612.35514) | 📥 [PDF](https://arxiv.org/pdf/2612.35514.pdf)

---

### 5. A Cross-Embodiment Agent for Humanoid Loco-Manipulation
- **SOP Score:** 20
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +18 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** humanoid, bipedal, locomotion, manipulation
- **Zotero:** 待入库
- **Abstract:** We study how a single agent coordinates locomotion and manipulation on simulated bipedal humanoids and wheeled robots. Given onboard observations, GPT-6.3 Astra issues direct commands or writes programs that respond to sensor feedback. Across 10 simulation benchmarks, the agent passed 72 of 145 tasks (49.66%) with one seed per task and no vision-language-action policy. We used benchmark task predicates under local budgets and termination rules that differ from published protocols.
- 📄 [arXiv](https://arxiv.org/abs/2612.35138) | 📥 [PDF](https://arxiv.org/pdf/2612.35138.pdf)

---

### 6. Can NVIDIA Alpamayo2-Edge-Robotics Replace Nav2? Lessons from Testing a Vision-Language-Action Model for Indoor Navigation
- **SOP Score:** 20
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +14 | Hardware +4 | Code +0 | cs.RO +2
- **Keywords:** humanoid, quadruped, VLA, MuJoCo
- **Zotero:** 待入库
- **Abstract:** Vision-Language-Action (VLA) models aim to guide autonomous robots directly from RGB observations and natural-language instructions without requiring prebuilt maps. NVIDIA recently introduced Alpamayo 2 Edge for Robotics and reported strong results on indoor route-following and object-goal navigation benchmarks. However, independent closed-loop evaluations comparing foundation VLA navigation against conventional modular stacks in realistic robotic setups remain limited.
- 📄 [arXiv](https://arxiv.org/abs/2612.31680) | 📥 [PDF](https://arxiv.org/pdf/2612.31680.pdf)

---

### 7. GWO-SVPIO: STL-Guided Grey Wolf Noise Adaptation for Quadruped Locomotion
- **SOP Score:** 20
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +14 | Hardware +4 | Code +0 | cs.RO +2
- **Keywords:** quadruped, locomotion, terrain, robot
- **Zotero:** 待入库
- **Abstract:** Safe quadruped locomotion on uncertain terrain requires online adaptation of stochastic exploration without driving the robot toward unsafe states. We present GWO-SVPIO, an STL-guided adaptive exploration framework that tunes the action-noise variance $\sigma^2$ applied around a fixed locomotion policy, using Signal Temporal Logic (STL) robustness as the fitness signal.
- 📄 [arXiv](https://arxiv.org/abs/2612.34551) | 📥 [PDF](https://arxiv.org/pdf/2612.34551.pdf)

---

### 8. Preserving Plasticity in Continual Robot Learning from Pixels with Stiefel-Constrained Optimization
- **SOP Score:** 20
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +20 | Hardware +0 | Code +0 | cs.RO +0
- **Keywords:** locomotion, robot learning, manipulation, behavior cloning, reinforcement learning, robot
- **Zotero:** 待入库
- **Abstract:** A robotic agent that continually learns new tasks from pixel-based inputs must maintain the plasticity of deep neural networks that process high-dimensional observations. We show that existing methods based on regularizing neural network parameters to mitigate loss of plasticity remain insufficient in continual visual-control settings. We show that changing the optimizer from AdamW to Skewon (Solonko et al., 2026) mitigates the loss of plasticity.
- 📄 [arXiv](https://arxiv.org/abs/2612.31800) | 📥 [PDF](https://arxiv.org/pdf/2612.31800.pdf)

---

### 9. When Does a Spare Arm Steady the Torso? Reach-Dependent Counterbalancing on a Full-Size Humanoid with Learned Locomotion Policies
- **SOP Score:** 20
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +14 | Hardware +4 | Code +0 | cs.RO +2
- **Keywords:** humanoid, locomotion, manipulation, robot
- **Zotero:** 待入库
- **Abstract:** When a standing humanoid moves one arm along a prescribed path, the reaction tilts and turns its torso. We ask when the other arm, used as a counter arm, reduces this sway on a full-size humanoid with a fixed learned locomotion policy. Reducing the robot to a double inverted pendulum with a hip, we show that the counter arm's weight holds at most 15 N m against the 57-115 N m the soles allow, and that its momentum only redistributes the disturbance in time.
- 📄 [arXiv](https://arxiv.org/abs/2612.31783) | 📥 [PDF](https://arxiv.org/pdf/2612.31783.pdf)

---

### 10. ConfluxNav: Unifying RL Specialists via On-Policy Distillation for Generalist Embodied Navigation
- **SOP Score:** 19
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +17 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** humanoid, quadruped, imitation learning, reinforcement learning, embodied
- **Zotero:** 待入库
- **Abstract:** Online reinforcement learning (RL) has emerged as an effective approach to improving vision-and-language navigation beyond imitation learning. However, extending RL to multiple navigation tasks can undermine the performance of individual tasks. Empirically, a policy trained jointly on instruction following, object goal navigation and embodied visual tracking underperforms its single-task counterparts.
- 📄 [arXiv](https://arxiv.org/abs/2612.34907) | 📥 [PDF](https://arxiv.org/pdf/2612.34907.pdf)

---

### 11. ConRobo-Nav: A Quadruped Robot Navigation System for Construction Sites via End-to-End Reinforcement Learning
- **SOP Score:** 19
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +17 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** quadruped, locomotion, robot navigation, reinforcement learning, robot
- **Zotero:** 待入库
- **Abstract:** The construction industry is facing a severe labor shortage, and robotic automation systems are increasingly being deployed to support construction tasks. However, most existing robotic navigation systems in construction environments rely on manually designed modular pipelines, where each component is developed independently. Errors introduced by earlier modules are difficult to compensate for in subsequent modules, which ultimately degrades overall navigation performance.
- 📄 [arXiv](https://arxiv.org/abs/2612.33888) | 📥 [PDF](https://arxiv.org/pdf/2612.33888.pdf)

---

### 12. Demystifying Cross-Domain Policy Adaptation with World Models
- **SOP Score:** 18
- **SOP 评分证据:** Venue +5 | Institution +0 | Keywords +13 | Hardware +0 | Code +0 | cs.RO +0
- **Venue:** ICLR
- **Keywords:** locomotion, sim-to-real, manipulation
- **Zotero:** 待入库
- **Abstract:** Cross-domain policy adaptation seeks to reuse source-domain knowledge under dynamics shifts with limited target-domain interaction. Model-based methods address this problem by adapting source-pretrained world models, but we find that their apparent sample-efficiency advantage partly arises from value transfer: model-based methods often retain source-trained value functions, while model-free baselines learn critics from scratch.
- 📄 [arXiv](https://arxiv.org/abs/2612.31964) | 📥 [PDF](https://arxiv.org/pdf/2612.31964.pdf)

---

### 13. SlotWorld: A Fast Object-Centric World Model for Robot Learning
- **SOP Score:** 18
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +18 | Hardware +0 | Code +0 | cs.RO +0
- **Keywords:** robot learning, manipulation, behavior cloning, world model, reinforcement learning, robot
- **Zotero:** 待入库
- **Abstract:** World models let robots plan and learn policies without costly trials on real hardware. Existing world models typically learn dynamics on top of a frozen visual representation that was never trained to be predictable, and are either too slow for policy learning or inaccurate over long horizons. We present SlotWorld, a world model that represents every frame with a few object slots and learns them jointly with their action-conditioned dynamics, predicting hundreds of steps from a single frame.
- 📄 [arXiv](https://arxiv.org/abs/2612.32619) | 📥 [PDF](https://arxiv.org/pdf/2612.32619.pdf)

---

### 14. Certified Exciting Trajectories to Identify the Limbs of a Full-Size Humanoid for Sim-to-Real Imitation
- **SOP Score:** 17
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +11 | Hardware +4 | Code +0 | cs.RO +2
- **Keywords:** humanoid, sim-to-real, robot
- **Zotero:** 待入库
- **Abstract:** Humanoid policies are often trained with the manufacturer's (CAD) model, which differs from the robot. Classical exciting trajectories fix the duration and optimize a global criterion. We instead bound the accuracy and the coupling of each parameter, and the duration becomes the result. We minimize it by column generation over brief collision-free minimum-time motions. The certificate is checked before the experiment, for a rigid model and a reference noise.
- 📄 [arXiv](https://arxiv.org/abs/2612.33252) | 📥 [PDF](https://arxiv.org/pdf/2612.33252.pdf)

---

### 15. TerraPlan: An Agentic Terrain Adaptation Framework for Robot Navigation Across Platforms
- **SOP Score:** 17
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +15 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** quadruped, robot navigation, reinforcement learning, terrain, robot
- **Zotero:** 待入库
- **Abstract:** Planners often use LiDAR elevation maps to assess terrain. A shrub can look as tall as a rock, yet pushing through flexible branches may cost less energy than a detour. TerraPlan learns crossing costs from experience, preserves local slopes and can replan after probing uncertain ground. We test this framework on a wheeled vehicle, a quadruped and an Articulate Tracked Robot (ATR).
- 📄 [arXiv](https://arxiv.org/abs/2612.34900) | 📥 [PDF](https://arxiv.org/pdf/2612.34900.pdf)

---

### 16. What goals are ahead? Kerl: Kernel Mean Embedding to scale RL
- **SOP Score:** 16
- **SOP 评分证据:** Venue +5 | Institution +0 | Keywords +8 | Hardware +0 | Code +3 | cs.RO +0
- **Venue:** ICLR
- **Keywords:** humanoid, reinforcement learning
- **Zotero:** 待入库
- **Abstract:** Goal-conditioned reinforcement learning commonly uses hindsight relabeling to connect state-action pairs in a replay buffer with goals reached later in the same trajectory. By mixing experience from different commanded goals, this implicitly samples from a distribution over goals that is rarely made explicit. We formalize it as the posterior-averaged goal occupancy measure and introduce Kerl, an actor-critic method grounded in its kernel mean embedding.
- 📄 [arXiv](https://arxiv.org/abs/2612.31531) | 📥 [PDF](https://arxiv.org/pdf/2612.31531.pdf)

---

### 17. AfterImage: Object-Grounded Attention for Vision-Language-Action Policies
- **SOP Score:** 15
- **SOP 评分证据:** Venue +5 | Institution +0 | Keywords +8 | Hardware +0 | Code +0 | cs.RO +2
- **Venue:** ICLR
- **Keywords:** dexterous manipulation, manipulation
- **Zotero:** 待入库
- **Abstract:** Vision-language-action policies rely on positional encoding both to construct visual representations and to retrieve visual evidence for control. We uncover a cross-modal positional asymmetry in these two processes. Removing rotary position embeddings from image queries and keys can severely impair manipulation, even when removing them exclusively from action-to-image attention has little effect.
- 📄 [arXiv](https://arxiv.org/abs/2612.34384) | 📥 [PDF](https://arxiv.org/pdf/2612.34384.pdf)

---

### 18. CoSiT: Construct, Simulate, and Transfer for Real-to-Sim-to-Real Robot Manipulation
- **SOP Score:** 15
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +9 | Hardware +4 | Code +0 | cs.RO +2
- **Keywords:** sim-to-real, manipulation, robot
- **Zotero:** 待入库
- **Abstract:** Real-world trial and error is costly, limiting opportunities for robots to acquire experience. We present CoSiT, a real-to-sim-to-real framework in which an agent policy evolves through varied simulated trials and uses the resulting trial record to act on the real robot. At the core of CoSiT is a simulation system that combines physical fidelity with photorealistic rendering. A vision-language agent writes code to construct a 3D scene from a visual observation of the real world.
- 📄 [arXiv](https://arxiv.org/abs/2612.34071) | 📥 [PDF](https://arxiv.org/pdf/2612.34071.pdf)

---

### 19. EvUBody: Resolving Kinematic Ambiguity in Event-Assisted Joint Upper-Body and Hand Reconstruction
- **SOP Score:** 15
- **SOP 评分证据:** Venue +5 | Institution +0 | Keywords +10 | Hardware +0 | Code +0 | cs.RO +0
- **Venue:** ICLR
- **Keywords:** robot learning, manipulation, robot, embodied
- **Zotero:** 待入库
- **Abstract:** Extracting precise human manipulation trajectories from video is critical for scaling embodied robot learning. While sparse RGB frames frequently miss high-frequency kinematics and suffer from motion blur, event streams have emerged as a powerful modality to capture asynchronous dynamic changes. However, existing event-based paradigms are overwhelmingly restricted to isolated hand motion, failing to account for the macro upper-body movements that induce complex, ambiguous event patterns across t...
- 📄 [arXiv](https://arxiv.org/abs/2612.33069) | 📥 [PDF](https://arxiv.org/pdf/2612.33069.pdf)

---

### 20. Inspect-IL: Memory-Augmented Imitation Learning for Autonomous Infrastructure Inspection
- **SOP Score:** 15
- **SOP 评分证据:** Venue +10 | Institution +0 | Keywords +3 | Hardware +0 | Code +0 | cs.RO +2
- **Venue:** ICRA
- **Keywords:** imitation learning
- **Zotero:** 待入库
- **Abstract:** Civil infrastructure requires frequent visual inspection to identify surface defects such as cracks and spalling. Autonomous platforms typically plan for geometric coverage and treat every surface as equally worth scanning, whereas a human inspector concentrates on the load-bearing members where damage is consequential. We present Inspect-IL, a multimodal imitation learning policy that acquires this targeting behavior from expert teleoperated demonstrations.
- 📄 [arXiv](https://arxiv.org/abs/2612.32036) | 📥 [PDF](https://arxiv.org/pdf/2612.32036.pdf)

---

### 21. RF-DROPO: Data-Efficient Adaptive Domain Randomization for Zero-Shot Sim-to-Real Transfer of Soft Robot Control Policies
- **SOP Score:** 15
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +9 | Hardware +4 | Code +0 | cs.RO +2
- **Keywords:** sim-to-real, reinforcement learning, robot
- **Zotero:** 待入库
- **Abstract:** Soft robots offer many advantages over their rigid counterparts, including safer interaction, better adaptability to the environment, and greater resilience to deformation. However, a major challenge limiting their wide applicability is the difficulty of providing accurate modeling of their infinite-DoFs dynamics.
- 📄 [arXiv](https://arxiv.org/abs/2612.34831) | 📥 [PDF](https://arxiv.org/pdf/2612.34831.pdf)

---

### 22. Targeted Trajectory Repair for Failure-Aware Demonstration Augmentation
- **SOP Score:** 15
- **SOP 评分证据:** Venue +5 | Institution +0 | Keywords +4 | Hardware +4 | Code +0 | cs.RO +2
- **Venue:** AAAI
- **Keywords:** manipulation, robot
- **Zotero:** 待入库
- **Abstract:** Demonstration augmentation supports learning robot manipulation policies from a small set of successful demonstrations. These methods transfer complete trajectories to new object poses or scene configurations, improving spatial generalization while reducing data collection cost. However, existing augmentation methods generate additional data independently of the policy's learning progress, leading much of the added data to repeat behaviors the policy has already learned while adding little data...
- 📄 [arXiv](https://arxiv.org/abs/2612.32777) | 📥 [PDF](https://arxiv.org/pdf/2612.32777.pdf)

---

### 23. Act by Drawing: Robot Actions as Pixels for World Action Models
- **SOP Score:** 14
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +8 | Hardware +4 | Code +0 | cs.RO +2
- **Keywords:** manipulation, VLA, robot, embodied
- **Zotero:** 待入库
- **Abstract:** Existing World Action Models (WAMs) adapt pretrained video generators to robot control by attaching separate action modules or action tokens during embodied post-training. Because low-level states and actions lie outside the pixel space, these designs break modality consistency with video pretraining, introduce unpretrained parameters, and tie the policy to a specific embodiment.
- 📄 [arXiv](https://arxiv.org/abs/2612.32223) | 📥 [PDF](https://arxiv.org/pdf/2612.32223.pdf)

---

### 24. CoLM: Controllable Generation for Text-Driven Humanoid Loco-Manipulation
- **SOP Score:** 14
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +8 | Hardware +4 | Code +0 | cs.RO +2
- **Keywords:** humanoid, manipulation
- **Zotero:** 待入库
- **Abstract:** Humanoid loco-manipulation requires coordinated whole-body motion that is semantically aligned, contact-consistent, spatially controllable, and physically executable. However, collecting such motion data through teleoperation or motion capture is costly, while existing generative approaches do not model or control the manipulated object. To this end, we present CoLM, a framework for generating and executing humanoid loco-manipulation from language and explicit object-level spatial constraints.
- 📄 [arXiv](https://arxiv.org/abs/2612.35354) | 📥 [PDF](https://arxiv.org/pdf/2612.35354.pdf)

---

### 25. Embodied Visuo-Tactile Intelligence in Robotics: From Predictive Perception and Active Learning to Robust Grasping and Manipulation
- **SOP Score:** 14
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +12 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** dexterous manipulation, manipulation, grasping, embodied
- **Zotero:** 待入库
- **Abstract:** Robust robotic grasping and manipulation in unstructured environments require more than passive perception of object geometry. While vision provides global information about objects and their surroundings, physical properties such as friction, compliance, mass distribution and contact dynamics often become observable only through purposeful physical interaction.
- 📄 [arXiv](https://arxiv.org/abs/2612.32233) | 📥 [PDF](https://arxiv.org/pdf/2612.32233.pdf)

---

### 26. REARVIEW: A Memory-Augmented World-Action Model with Key-Moment Lookahead for Humanoid Whole-Body Manipulation
- **SOP Score:** 14
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +12 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** humanoid, manipulation, world model, robot
- **Zotero:** 待入库
- **Abstract:** World-action models (WAMs) generate robot actions from predictions of how a scene will evolve. Most WAMs condition on only a short window of recent frames, which is insufficient for long-horizon humanoid whole-body manipulation. As a humanoid turns its torso, task-relevant cues leave the head-camera view, and similar views recur at different task stages.
- 📄 [arXiv](https://arxiv.org/abs/2612.35153) | 📥 [PDF](https://arxiv.org/pdf/2612.35153.pdf)

---

### 27. Rehearsal: Scalable World Model-Based Reinforcement Learning for Embodied Intelligence
- **SOP Score:** 14
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +14 | Hardware +0 | Code +0 | cs.RO +0
- **Keywords:** manipulation, VLA, world model, reinforcement learning, robot, embodied
- **Zotero:** 待入库
- **Abstract:** Developing general-purpose robots calls for scalable learning systems that can translate diverse experience and additional computation into continual improvements in capability. Offline world model-based reinforcement learning (MBRL) offers a promising path toward this goal by allowing vision-language-action (VLA) models to learn from imagined interactions grounded in past robot experience.
- 📄 [arXiv](https://arxiv.org/abs/2612.34257) | 📥 [PDF](https://arxiv.org/pdf/2612.34257.pdf)

---

### 28. StateVLA: Persistent 3D State Learning for Geometry-Grounded Vision-Language-Action Models
- **SOP Score:** 14
- **SOP 评分证据:** Venue +5 | Institution +0 | Keywords +4 | Hardware +0 | Code +3 | cs.RO +2
- **Venue:** AAAI
- **Keywords:** VLA, robot
- **Zotero:** 待入库
- **Abstract:** Recent advances in Vision-Language-Action (VLA) models have enabled robotic agents to integrate multimodal understanding with precise action execution. However, existing 3D VLA models rarely preserve metric geometry throughout policy inference. Point clouds serve mainly to render multi-view images, after which reasoning proceeds over RGB tokens, leaving a geometry bottleneck between 3D perception and action prediction.
- 📄 [arXiv](https://arxiv.org/abs/2612.34336) | 📥 [PDF](https://arxiv.org/pdf/2612.34336.pdf)

---

### 29. Twin-DAgger: Synergizing Digital Twins and Human Corrections for Efficient Robot Manipulation
- **SOP Score:** 14
- **SOP 评分证据:** Venue +5 | Institution +0 | Keywords +7 | Hardware +0 | Code +0 | cs.RO +2
- **Venue:** ECCV
- **Keywords:** manipulation, imitation learning, robot
- **Zotero:** 待入库
- **Abstract:** Imitation learning enables robots to acquire complex manipulation skills from expert demonstrations, but offline-trained policies struggle to generalize beyond their training distribution, where small errors compound into severe distribution shift. Dataset Aggregation (DAgger) mitigates this by collecting human corrections during deployment, yet conventional DAgger operates entirely in the real world with a one-to-one ratio between expert effort and training trajectories makes comprehensive out-...
- 📄 [arXiv](https://arxiv.org/abs/2612.33920) | 📥 [PDF](https://arxiv.org/pdf/2612.33920.pdf)

---

### 30. CPAR: Current-Anchored Future Prediction with Progressive Action Refinement for World Action Models
- **SOP Score:** 13
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +11 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** flow matching, manipulation, VLA
- **Zotero:** 待入库
- **Abstract:** World Action Models (WAMs) have emerged as a promising alternative to Vision--Language--Action (VLA) models by leveraging future evolution information for action generation. However, existing WAMs typically couple the iterative video generation models with a deep action expert, incurring prohibitive denoising costs during inference despite improving action robustness.
- 📄 [arXiv](https://arxiv.org/abs/2612.35237) | 📥 [PDF](https://arxiv.org/pdf/2612.35237.pdf)

---

### 31. DANCER: Learning Agile Visual Flight through Clutter
- **SOP Score:** 13
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +11 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** sim-to-real, reinforcement learning, agile
- **Zotero:** 待入库
- **Abstract:** Maintaining dynamically feasible high-speed flight with reliable obstacle avoidance remains challenging for vision-based quadrotor navigation under limited onboard sensing. We present DANCER, a single-stage differentiable reinforcement learning framework for agile flight in clutter. A multimodal context estimator jointly estimates velocity and infers latent context from state and depth-image histories, helping the actor mitigate local trapping under partial observability.
- 📄 [arXiv](https://arxiv.org/abs/2612.32090) | 📥 [PDF](https://arxiv.org/pdf/2612.32090.pdf)

---

### 32. DyFlow: Learning Motion-aware Representations for Vision-Language-Action Flow Policies
- **SOP Score:** 13
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +11 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** flow policy, manipulation, VLA
- **Zotero:** 待入库
- **Abstract:** Vision-Language-Action (VLA) models have recently achieved remarkable success in robotic manipulation. However, most existing methods either ignore explicit manipulation dynamics or require adjacent observations to learn motion representations during training, which are unavailable at inference time, resulting in a train--inference mismatch and suboptimal policy learning.
- 📄 [arXiv](https://arxiv.org/abs/2612.35065) | 📥 [PDF](https://arxiv.org/pdf/2612.35065.pdf)

---

### 33. An Empirical Study of Nonparametric Replay for Few-Shot Robot Manipulation
- **SOP Score:** 12
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +10 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** manipulation, imitation learning, VLA, robot
- **Zotero:** 待入库
- **Abstract:** Despite recent advances in vision-language-action (VLA) models and world action models (WAMs), generalization to unseen tasks and environments remains challenging. In-context imitation learning (ICIL) addresses this limitation by leveraging demonstrations at test time without updating model parameters. In this work, we investigate how effectively new tasks can be performed through action retrieval and replay alone.
- 📄 [arXiv](https://arxiv.org/abs/2612.33305) | 📥 [PDF](https://arxiv.org/pdf/2612.33305.pdf)

---

### 34. Density-Aware Policy Adaptation for Reference-Guided Whole-Body Loco-Manipulation
- **SOP Score:** 12
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +10 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** humanoid, manipulation, embodied, control policy
- **Zotero:** 待入库
- **Abstract:** Whole-body loco-manipulation represents a core capability of embodied agents, particularly for humanoid robots across diverse real-world applications. Existing approaches that leverage human-object interaction (HOI) data as motion priors or references primarily rely on observed human and object motions, while physical object properties that are critical to manipulation, such as density, are typically not directly observable from the data.
- 📄 [arXiv](https://arxiv.org/abs/2612.32859) | 📥 [PDF](https://arxiv.org/pdf/2612.32859.pdf)

---

### 35. DexWLA: Scaling Embodied Foundation Models for Agentic Dexterous Manipulation
- **SOP Score:** 12
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +10 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** dexterous manipulation, manipulation, robot, embodied
- **Zotero:** 待入库
- **Abstract:** Agentic robotics extends the capabilities of vision-language models (VLMs) from the digital realm to the physical world. However, directly relying on VLMs for physical execution often incurs high computational overhead and leads to open-loop control, which is particularly problematic in dexterous manipulation.
- 📄 [arXiv](https://arxiv.org/abs/2612.35449) | 📥 [PDF](https://arxiv.org/pdf/2612.35449.pdf)

---

### 36. DR-JEPA: Dead Reckoning with JEPA World Models for Long-Horizon Manipulation under Unreliable Vision
- **SOP Score:** 12
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +10 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** manipulation, behavior cloning, world model, robot
- **Zotero:** 待入库
- **Abstract:** JEPA world models learn to predict the consequences of actions in a compact latent space. However, most existing methods focus on short-horizon visual goal reaching. Recent methods combine JEPA with behavior cloning to solve more complex tasks, making it difficult to isolate the contribution of the world model itself. Moreover, the predictive ability of JEPA remains underused during execution, which still relies heavily on the latest observation.
- 📄 [arXiv](https://arxiv.org/abs/2612.35193) | 📥 [PDF](https://arxiv.org/pdf/2612.35193.pdf)

---

### 37. Embodied Interaction Harness: A Real-Time Runtime for Multimodal Human-Robot Interaction
- **SOP Score:** 12
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +10 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** humanoid, manipulation, robot, embodied
- **Zotero:** 待入库
- **Abstract:** Real-world social robotics is inherently multimodal, asynchronous, and interruptible. Robots must be capable of perceiving and interpreting human behaviors through visual and auditory channels, promptly providing appropriate verbal and physical feedback. On the human side, users can speak over the robot, reference new objects, or trigger safety protocols at any time, and these interactions may occur in multiple iterative loops.
- 📄 [arXiv](https://arxiv.org/abs/2612.34237) | 📥 [PDF](https://arxiv.org/pdf/2612.34237.pdf)

---

### 38. HATSUNE: Human-Reset-Aware Temporally Local Residual Policy for Online VLA Adaptation
- **SOP Score:** 12
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +10 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** manipulation, VLA, reinforcement learning, robot
- **Zotero:** 待入库
- **Abstract:** Vision-language-action (VLA) models provide a promising foundation for generalist robotic manipulation, yet their adaptation through online reinforcement learning remains costly in robot interactions and human resets. Existing approaches typically optimize policies at the episode level, although failures of pretrained policies often arise within short, temporally localized segments of otherwise successful behaviors.
- 📄 [arXiv](https://arxiv.org/abs/2612.34118) | 📥 [PDF](https://arxiv.org/pdf/2612.34118.pdf)

---

### 39. MiroHOI: From Multi-View Human-Object Interaction to Cross-Embodiment Robot Learning
- **SOP Score:** 12
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +10 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** robot learning, VLA, robot, embodied
- **Zotero:** 待入库
- **Abstract:** Learning from human behavior is a scalable route toward dexterous, general-purpose embodied intelligence. However, turning human demonstrations into cross-embodiment robot policies requires capturing the full human-object-scene interaction in a unified metric frame and transferring it across morphologies, which remains challenging with a portable, marker-free setup.
- 📄 [arXiv](https://arxiv.org/abs/2612.32280) | 📥 [PDF](https://arxiv.org/pdf/2612.32280.pdf)

---

### 40. ShiftBack: Coordinated Spatial and Visual Correction for Imitation-Learned Robot Manipulation
- **SOP Score:** 12
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +7 | Hardware +0 | Code +3 | cs.RO +2
- **Keywords:** manipulation, grasping, robot
- **Zotero:** 待入库
- **Abstract:** In robotic manipulation, imitation-learned policies typically perform well in in-distribution (ID) layouts but struggle with out-of-distribution (OOD) object configurations. Adapting these policies to new layouts often requires substantial additional data collection and policy retraining, even when the manipulation task remains unchanged.
- 📄 [arXiv](https://arxiv.org/abs/2612.32225) | 📥 [PDF](https://arxiv.org/pdf/2612.32225.pdf)

---

### 41. A Crane-Suspended Endpoint Robot for Stabilized Bimanual Physical Interaction
- **SOP Score:** 11
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +9 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** humanoid, manipulation, robot
- **Zotero:** 待入库
- **Abstract:** Industrial cranes provide large workspaces and high load capacity, but they offer limited capability for dexterous endpoint interaction. This paper presents a crane-suspended aerial manipulation system that combines an industrial crane, a multirotor stabilization module, and a compliant humanoid upper body.
- 📄 [arXiv](https://arxiv.org/abs/2612.33612) | 📥 [PDF](https://arxiv.org/pdf/2612.33612.pdf)

---

### 42. Autonomous Agentic Learning of Manipulation Skills from a Single Teleoperation Demonstration
- **SOP Score:** 11
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +9 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** humanoid, manipulation, robot
- **Zotero:** 待入库
- **Abstract:** Agentic manipulation policies (AMP), in which a frontier model stays in the control loop and commands the robot through code and tools, have recently achieved strong results, and with a persistent memory they can learn from experience without weight updates. We applied such agents to a humanoid task: rotating a face-down tabletop on a bench while keeping it flat and supported.
- 📄 [arXiv](https://arxiv.org/abs/2612.35284) | 📥 [PDF](https://arxiv.org/pdf/2612.35284.pdf)

---

### 43. Beyond Nominal Payload: Flow-Matching based Robotic Trajectory Generation with Payload Conditioning
- **SOP Score:** 11
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +9 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** flow matching, manipulation, robot
- **Zotero:** 待入库
- **Abstract:** The dogma of robotic design and application is to select hardware based on the payload rating. However, nominal payload ratings characterize static actuator limits but ignore the profound influence of trajectory geometry on dynamic torque demand. We analyze how trajectory geometric and dynamic properties such as the joint coordination patterns, velocity scheduling, and posture sequencing encoded in a joint-space trajectory collectively determine the distribution of torque demands across actuator...
- 📄 [arXiv](https://arxiv.org/abs/2612.33783) | 📥 [PDF](https://arxiv.org/pdf/2612.33783.pdf)

---

### 44. Caladan: Multimodal 3D World Generation
- **SOP Score:** 11
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +11 | Hardware +0 | Code +0 | cs.RO +0
- **Keywords:** robot learning, flow matching, robot
- **Zotero:** 待入库
- **Abstract:** Realistic 3D world simulation is essential for scalable, closed-loop robot learning. We present Caladan, a multimodal 3D world generator which unifies 3D generation and native sensor rendering in unbounded environments. Caladan generates a coarse scene representation composed of geometry and sensor attributes via latent-free flow matching, then lifts this into 3D Gaussians in a single feed-forward pass, trained adversarially in the union of all sensor domains.
- 📄 [arXiv](https://arxiv.org/abs/2612.32502) | 📥 [PDF](https://arxiv.org/pdf/2612.32502.pdf)

---

### 45. Canonical Observation Pretraining for Visuomotor Control
- **SOP Score:** 11
- **SOP 评分证据:** Venue +5 | Institution +0 | Keywords +4 | Hardware +0 | Code +0 | cs.RO +2
- **Venue:** ICLR
- **Keywords:** behavior cloning, robot
- **Zotero:** 待入库
- **Abstract:** Visuomotor policies learned from human demonstrations are brittle to camera viewpoint changes. Existing remedies each make a different assumption: novel-view synthesis requires a rendering pipeline, equivariant architectures require 3D inputs or symmetry hard-coded into the network, and view-invariant pretraining requires only multi-view RGB but does not model how a viewpoint change acts on the features.
- 📄 [arXiv](https://arxiv.org/abs/2612.31736) | 📥 [PDF](https://arxiv.org/pdf/2612.31736.pdf)

---

### 46. CASTOR: Collision-Aware Sampling-based Trajectory Optimization with Replanning
- **SOP Score:** 11
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +9 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** humanoid, motion planning, robot
- **Zotero:** 待入库
- **Abstract:** Real-time motion planning for high-degree-of-freedom manipulators in changing environments requires collision avoidance, dynamic feasibility, and computational efficiency simultaneously. This paper presents \emph{CASTOR}, a CPU-based motion planning framework that couples vector-accelerated sampling-based global planning (VAMP), {which checks collisions directly against point clouds,} with a {receding-horizon} jerk-constrained trajectory optimization (TO).
- 📄 [arXiv](https://arxiv.org/abs/2612.34405) | 📥 [PDF](https://arxiv.org/pdf/2612.34405.pdf)

---

### 47. CodeMotion: Agentic, Teleop-Free Humanoid Loco-Manipulation Data Generation with Human Motion Priors
- **SOP Score:** 11
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +9 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** humanoid, manipulation, robot
- **Zotero:** 待入库
- **Abstract:** Humanoid visuomotor policies still learn each new loco-manipulation task from teleoperated demonstrations. Automatic data generators aim to remove this cost. They adapt a few teleoperated source demonstrations to new scenes, compose motions along a plan written by hand for each task, or execute human-motion clips through a motion tracker, and they typically need a seed demonstration or a per-task plan.
- 📄 [arXiv](https://arxiv.org/abs/2612.32134) | 📥 [PDF](https://arxiv.org/pdf/2612.32134.pdf)

---

### 48. Demo2Eval: From a Single Demonstration to Faithful Real-World Robot Policy Evaluation
- **SOP Score:** 11
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +6 | Hardware +0 | Code +3 | cs.RO +2
- **Keywords:** robot policy, robot
- **Zotero:** 待入库
- **Abstract:** The high cost of real-world robot evaluation motivates simulation as a scalable proxy for assessing policy performance. While recent advances in real-to-sim reconstruction have narrowed visual and physical gaps between simulation and reality, faithfully reproducing how robots sense, compute, and act as the physical world continues to evolve remains a major challenge.
- 📄 [arXiv](https://arxiv.org/abs/2612.33436) | 📥 [PDF](https://arxiv.org/pdf/2612.33436.pdf)

---

### 49. FlowCloth: Real-Time Cloth State Estimation for Robotic Manipulation via Conditional Flow Matching
- **SOP Score:** 11
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +9 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** flow matching, manipulation, robot
- **Zotero:** 待入库
- **Abstract:** Closed-loop cloth manipulation needs the full 3D state of the cloth, including its self-occluded layers, from a single depth view at camera rate. Diffusion-based estimators can represent this ambiguity, but their iterative sampling is too slow for control. We present FlowCloth, a 4-step conditional flow-matching estimator that predicts the full cloth mesh from a partial point cloud.
- 📄 [arXiv](https://arxiv.org/abs/2612.35292) | 📥 [PDF](https://arxiv.org/pdf/2612.35292.pdf)

---

### 50. I Feel How You See: A Dynamics Model for Predicting Forces and Kinematics for High-Touch Robotic Manipulation
- **SOP Score:** 11
- **SOP 评分证据:** Venue +5 | Institution +0 | Keywords +4 | Hardware +0 | Code +0 | cs.RO +2
- **Venue:** ICLR
- **Keywords:** manipulation, robot
- **Zotero:** 待入库
- **Abstract:** In contact-rich manipulation, forces and torques are the fundamental drivers of contact dynamics, dictating how objects move and react to manipulation. Yet most world models today forgo the grounding that comes from predicting plausible force/torque (F/T) traces alongside their predicted robot trajectories. Addressing this gap, we present a Bin Dynamics Model, BDM, for robotic bin stowing via different space-creating sweep motions.
- 📄 [arXiv](https://arxiv.org/abs/2612.31969) | 📥 [PDF](https://arxiv.org/pdf/2612.31969.pdf)

---

### 51. MirrorMan: Closing the Loop from Monocular Video to Real-Time Humanoid Imitation
- **SOP Score:** 11
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +9 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** humanoid, world model, robot
- **Zotero:** 待入库
- **Abstract:** Monocular video-driven humanoid imitation typically chains human pose estimation, motion retargeting, and motion tracking. Because the first two stages optimize separate objectives open-loop and only the tracker observes robot execution, estimation and retargeting errors compound along the chain and cap physical stability, while multi-frame optimization over future video adds seconds of latency.
- 📄 [arXiv](https://arxiv.org/abs/2612.34555) | 📥 [PDF](https://arxiv.org/pdf/2612.34555.pdf)

---

### 52. Reliability-Aware Foundation-Model Supervision for Label-Efficient Robotic Perception
- **SOP Score:** 11
- **SOP 评分证据:** Venue +5 | Institution +0 | Keywords +6 | Hardware +0 | Code +0 | cs.RO +0
- **Venue:** NeurIPS
- **Keywords:** robot learning, robot
- **Zotero:** 待入库
- **Abstract:** Foundation models are pretrained predominantly on RGB imagery available online, and rarely see the sensing conditions autonomous robots and systems encounter in deployment, such as thermal imaging. We investigate whether off-the-shelf foundation models, such as SAM3, Grounded-SAM2, and YOLO-World, can act as effective automatic annotators for task-specific object detectors, reducing the annotation burden.
- 📄 [arXiv](https://arxiv.org/abs/2612.32462) | 📥 [PDF](https://arxiv.org/pdf/2612.32462.pdf)

---

### 53. Tactile World Models for Robotic Grasping and Manipulation
- **SOP Score:** 11
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +9 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** manipulation, grasping, world model
- **Zotero:** 待入库
- **Abstract:** The value of a tactile world model lies in its ability to anticipate the physical consequences of an action while those consequences can still be altered. This review examines action-conditioned contact prediction in robotic grasping and manipulation, relating the prediction problem to mechanical observability, interactive estimation, sensor dynamics and feedback control.
- 📄 [arXiv](https://arxiv.org/abs/2612.32297) | 📥 [PDF](https://arxiv.org/pdf/2612.32297.pdf)

---

### 54. Teleoperate What You See through Everyday Screens for Robot Manipulators
- **SOP Score:** 11
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +9 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** robot learning, manipulation, robot
- **Zotero:** 待入库
- **Abstract:** Human teleoperation is widely used to collect demonstrations for robot learning, but many existing systems rely on specialized input hardware, such as an extra leader arm or VR controllers. This increases the cost and setup complexity of data collection and limits participation by non-expert users. In this paper, we present a view-aligned teleoperation framework that enables 6-DoF end-effector control using everyday devices, including computers and smartphones.
- 📄 [arXiv](https://arxiv.org/abs/2612.33465) | 📥 [PDF](https://arxiv.org/pdf/2612.33465.pdf)

---

### 55. Tell Me What You See: AR-enhanced Quadruped Load-Aware Transportation System
- **SOP Score:** 11
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +9 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** quadruped, reinforcement learning, robot
- **Zotero:** 待入库
- **Abstract:** Quadruped robots are promising solutions for payload transportation tasks. However, varying oversized payloads could dynamically change the robot's geometric boundary and challenge existing payload navigation methods that assume a fixed robot footprint. To address this challenge, we propose an AR-enhanced load-aware quadruped transportation system in which a novel load-aware navigation policy is trained through reinforcement learning that uses the estimated geometry to autonomously navigate with...
- 📄 [arXiv](https://arxiv.org/abs/2612.33957) | 📥 [PDF](https://arxiv.org/pdf/2612.33957.pdf)

---

### 56. The Geometry of Identity: Geometry-Anchored Instance Segmentation for Every Gaussian
- **SOP Score:** 11
- **SOP 评分证据:** Venue +5 | Institution +0 | Keywords +3 | Hardware +0 | Code +3 | cs.RO +0
- **Venue:** AAAI
- **Keywords:** manipulation
- **Zotero:** 待入库
- **Abstract:** 3D Gaussian Splatting delivers real-time, high-fidelity view synthesis but lacks explicit object-level decomposition, limiting its use in interactive applications requiring object manipulation. Existing methods address this by attaching learnable identity features to Gaussians and optimizing them through rendered 2D masks.
- 📄 [arXiv](https://arxiv.org/abs/2612.33904) | 📥 [PDF](https://arxiv.org/pdf/2612.33904.pdf)

---

### 57. Train Harder, Transfer Easier: Hidden Force-Regime Coverage in Contact-Rich Bimanual Extraction
- **SOP Score:** 11
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +9 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** robot learning, manipulation, robot
- **Zotero:** 待入库
- **Abstract:** Robot learning datasets are often curated for visual and semantic diversity, but contact-rich manipulation can also depend on coverage over physical regimes that are not visually indicated by object appearance. We study this issue through bimanual stopper removal using a programmable bottle-like platform that varies nominal motor-referenced pulling resistance while preserving external appearance and task geometry.
- 📄 [arXiv](https://arxiv.org/abs/2612.32913) | 📥 [PDF](https://arxiv.org/pdf/2612.32913.pdf)

---

### 58. Embodied Studio: Benchmarking Robot-Use Agents with Agent-Driven Task Generation
- **SOP Score:** 10
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +5 | Hardware +0 | Code +3 | cs.RO +2
- **Keywords:** manipulation, robot, embodied
- **Zotero:** 待入库
- **Abstract:** Frontier multimodal large language models (MLLMs) are increasingly used as robot-use agents (RUAs), and their rapid progress quickly saturates fixed evaluation suites. Keeping evaluation ahead of these policies requires a steady supply of new tasks, but existing simulation benchmarks are confined to what their asset and component libraries support.
- 📄 [arXiv](https://arxiv.org/abs/2612.33569) | 📥 [PDF](https://arxiv.org/pdf/2612.33569.pdf)

---

### 59. EvoDex: Unlocking Complex Dexterous Manipulation with Self-Evolving Agents
- **SOP Score:** 10
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +8 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** dexterous manipulation, manipulation
- **Zotero:** 待入库
- **Abstract:** Despite recent advances in multimodal large language models (MLLMs) and coding agents, complex dexterous manipulation remains challenging due to intricate contact dynamics and multi-finger coordination. We introduce EvoDex, a self-evolving agent framework that integrates within-task refinement and across-task capability evolution. Within tasks, EvoDex leverages contact-grounded dexterous reasoning and physics-guided action imagination to plan and refine manipulation strategies.
- 📄 [arXiv](https://arxiv.org/abs/2612.32395) | 📥 [PDF](https://arxiv.org/pdf/2612.32395.pdf)

---

### 60. HoloAgent-1 Technical Report
- **SOP Score:** 10
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +4 | Hardware +4 | Code +0 | cs.RO +2
- **Keywords:** manipulation, robot
- **Zotero:** 待入库
- **Abstract:** HoloAgent-0 demonstrated how large language models can orchestrate expert skills and learned policies for long-horizon robotic tasks. However, the model focused on initial planning, leaving most subsequent decisions to predefined workflows. We introduce HoloAgent-1, a unified Robot-Use Agent (RUA) framework for navigation and manipulation.
- 📄 [arXiv](https://arxiv.org/abs/2612.35204) | 📥 [PDF](https://arxiv.org/pdf/2612.35204.pdf)

---

### 61. Observing and Steering Affordance in VLA Hidden States for Spatial Robustness
- **SOP Score:** 10
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +6 | Hardware +4 | Code +0 | cs.RO +0
- **Keywords:** manipulation, VLA
- **Zotero:** 待入库
- **Abstract:** Vision-language-action (VLA) policies achieve strong performance on manipulation benchmarks, but their success rate degrades sharply once object positions drift outside the training distribution, limiting real-world deployment. We ask whether a VLA's internal representations already encode a high-level semantic feature that reflects task progress, and whether this feature can be observed and controlled at inference time, without retraining the policy.
- 📄 [arXiv](https://arxiv.org/abs/2612.35018) | 📥 [PDF](https://arxiv.org/pdf/2612.35018.pdf)

---

### 62. RITE: Reference Interrupts for Time-Critical Evasion in Humanoids
- **SOP Score:** 10
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +8 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** humanoid, manipulation
- **Zotero:** 待入库
- **Abstract:** Animals can interrupt ongoing activity with an innate protective reflex when danger appears. A humanoid facing an incoming threat must detect it, choose an escape, and move clear within the available warning time, while making protection reusable across ongoing tasks without retraining task policies or whole-body controllers. We propose Reference Interrupts for Time-Critical Evasion (RITE), a reflex layer between a high-level task source and a frozen whole-body tracker.
- 📄 [arXiv](https://arxiv.org/abs/2612.33269) | 📥 [PDF](https://arxiv.org/pdf/2612.33269.pdf)

---

### 63. Think Slow, Act Fast: Distilling Slow Frontier Agents for Dynamic Manipulation
- **SOP Score:** 10
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +8 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** sim-to-real, manipulation
- **Zotero:** 待入库
- **Abstract:** Frontier agents can solve manipulation tasks without task-specific training, but their inference latency prevents them from handling moving objects. We introduce \ours{} (TSAF): a real-to-sim-to-real framework that distills frontier agents into real-time visuomotor policies for dynamic manipulation. Our key insight is that pausing the simulation while the agent reasons lets it demonstrate dynamic tasks regardless of its latency.
- 📄 [arXiv](https://arxiv.org/abs/2612.32909) | 📥 [PDF](https://arxiv.org/pdf/2612.32909.pdf)

---

### 64. UDA: Universal Dynamics Alignment for Humanoid Loco-Manipulation
- **SOP Score:** 10
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +8 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** humanoid, manipulation
- **Zotero:** 待入库
- **Abstract:** Humanoid loco-manipulation policy learning faces a dynamics alignment problem: recovering the commands from heterogeneous demonstrations, that make a behavior foundation model (BFM) physically reproduce paired vision-motion data is hard. Because a floating-base humanoid is governed by its BFM's closed-loop dynamics rather than kinematic targets, centimeter-scale drift breaks world-frame visual-contact consistency, and each BFM upgrade strands prior teleoperation commands.
- 📄 [arXiv](https://arxiv.org/abs/2612.34636) | 📥 [PDF](https://arxiv.org/pdf/2612.34636.pdf)

---

### 65. WeavePace: Multiscale Wavelet Flow for Adaptive Action Pacing in Vision-Language-Action Models
- **SOP Score:** 10
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +8 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** manipulation, VLA, robot, MuJoCo
- **Zotero:** 待入库
- **Abstract:** Vision-language-action models trained on human demonstrations inevitably inherit human execution timing, creating a timing gap between demonstrated trajectories and robot capabilities. Existing methods either decouple timing adaptation from policy learning or restrict every action within a chunk to a fixed time interval, hindering the balance between execution efficiency and interaction precision.
- 📄 [arXiv](https://arxiv.org/abs/2612.33332) | 📥 [PDF](https://arxiv.org/pdf/2612.33332.pdf)

---

### 66. A2-VLA: Ambiguity-Awareness for Vision-Language-Action Policies
- **SOP Score:** 9
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +7 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** manipulation, VLA, robot
- **Zotero:** 待入库
- **Abstract:** Vision-Language-Action (VLA) policies allow for robot manipulation using natural-language instructions and visual observations. However, ambiguous instructions may not provide the needed task information, making multiple objects plausible as manipulation targets. In this paper, we introduce Ambiguity-Aware Vision-Language-Action (A2-VLA), a zero-shot architecture for ambiguity-aware robot manipulation using frozen VLA policies.
- 📄 [arXiv](https://arxiv.org/abs/2612.32655) | 📥 [PDF](https://arxiv.org/pdf/2612.32655.pdf)

---

### 67. DRIBench: A Benchmark for Distributed Robot Interaction in Manipulation
- **SOP Score:** 9
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +7 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** manipulation, motion planning, robot
- **Zotero:** 待入库
- **Abstract:** Many real-world scenarios involve multiple robots operating in a shared workspace. Most manipulation benchmarks focus on single-robot tasks, while multi-robot benchmarks tend to use centralized task allocation or motion planning. When robots control their own actions, each robot uses its own observations to infer what its partner has done and how far the task has progressed, then decide what to do and when to act.
- 📄 [arXiv](https://arxiv.org/abs/2612.34176) | 📥 [PDF](https://arxiv.org/pdf/2612.34176.pdf)

---

### 68. Ego-LAM: Learning Action-Grounded Latent Actions from Egocentric Human Videos for Robot Manipulation
- **SOP Score:** 9
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +7 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** manipulation, VLA, robot
- **Zotero:** 待入库
- **Abstract:** Vision-language-action (VLA) models are limited by the scarcity of robot action labels, while egocentric human videos offer manipulation experience at a scale that teleoperation cannot match. Latent action models (LAMs) bridge this gap, but for human videos--which carry no action labels--existing contrastive recipes align visual latents with an exponential moving average (EMA) teacher copy of the visual encoder, so human-derived latent actions are never directly grounded in an executable action...
- 📄 [arXiv](https://arxiv.org/abs/2612.32128) | 📥 [PDF](https://arxiv.org/pdf/2612.32128.pdf)

---

### 69. From Data to Physics to Emergence: A Three-Tier Taxonomy of Artificial Intelligence
- **SOP Score:** 9
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +9 | Hardware +0 | Code +0 | cs.RO +0
- **Keywords:** locomotion, reinforcement learning, embodied
- **Zotero:** 待入库
- **Abstract:** Contemporary artificial intelligence (AI) spans distinct paradigms -- large language models learning statistical patterns from data, physics-guided systems embedding natural laws, and whole-brain emulations replicating biological neural architecture -- yet existing taxonomies classify systems by capability, mechanism, or domain, overlooking the ontological source of intelligence.
- 📄 [arXiv](https://arxiv.org/abs/2612.34982) | 📥 [PDF](https://arxiv.org/pdf/2612.34982.pdf)

---

### 70. LiveRUA: Towards Real-Time, Physically Interactive Robot-Use Agents
- **SOP Score:** 9
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +4 | Hardware +0 | Code +3 | cs.RO +2
- **Keywords:** manipulation, robot
- **Zotero:** 待入库
- **Abstract:** Robot-use agents (RUAs) use vision-language models (VLMs) to write manipulation code, but run open-loop once motion starts, leaving robots blind to disturbances and deaf to speech. Existing work leaves this gap open: faster planners stay open-loop, prior monitors emit bare stops or couple to VLAs, and reactive policies need end-to-end retraining instead of wrapping modular planners.
- 📄 [arXiv](https://arxiv.org/abs/2612.34811) | 📥 [PDF](https://arxiv.org/pdf/2612.34811.pdf)

---

### 71. PLATO: A Unified World-State Representation for VLA Perception and Prediction
- **SOP Score:** 9
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +7 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** manipulation, VLA, robot
- **Zotero:** 待入库
- **Abstract:** As in Plato's allegory of the cave, vision-language-action (VLA) models learn from 2D visual projections, while the underlying physical world state remains implicit. We introduce PLATO (Physical Language for Action through Tokenized Observations), a unified world-state representation for VLA perception and prediction.
- 📄 [arXiv](https://arxiv.org/abs/2612.34276) | 📥 [PDF](https://arxiv.org/pdf/2612.34276.pdf)

---

### 72. Project MoMaInf: Towards Scaling and Standardizing Sandbox Infrastructure for Embodied Agents
- **SOP Score:** 9
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +7 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** manipulation, reinforcement learning, embodied
- **Zotero:** 待入库
- **Abstract:** Advances in foundation models show that embodied agents can move beyond tabletop manipulation to reason and act as a scene-level intelligence. Realizing this potential requires infrastructure that supports large-scale interaction with diverse environments and consistent evaluation across them. We present MoMaInf, a platform for building and running standardized simulation sandboxes for embodied agents.
- 📄 [arXiv](https://arxiv.org/abs/2612.35350) | 📥 [PDF](https://arxiv.org/pdf/2612.35350.pdf)

---

### 73. Same Policy, Better View: Uncertainty-Guided Viewpoint Search for Manipulation Recovery
- **SOP Score:** 9
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +7 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** manipulation, VLA, robot
- **Zotero:** 待入库
- **Abstract:** Given a familiar task in an unfamiliar view, humans typically seek a better viewpoint before acting, moving the head until the scene looks familiar or occluded regions become visible. Robot policies, in contrast, act on whatever the camera provides. Rotating the head camera shifts the input distribution of a vision-language-action (VLA) policy. In matched LIBERO evaluations, success across three backbones falls from 94-97% at the reference view to 38-67% at perturbed views.
- 📄 [arXiv](https://arxiv.org/abs/2612.34207) | 📥 [PDF](https://arxiv.org/pdf/2612.34207.pdf)

---

### 74. Scaling Robotic Problem Solving Agents through RL in Programmable Physical Worlds
- **SOP Score:** 9
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +7 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** manipulation, reinforcement learning, robot
- **Zotero:** 待入库
- **Abstract:** In the digital world, general-purpose coding agents devise, execute, and refine their own solutions over multiple turns. To bring that same flexibility to robot control, we introduce PRIME, a framework for multi-turn reinforcement learning (RL) in programmable physical worlds where both tasks and actions are programs. At each turn, the agent writes and executes Python to decide what to measure from raw RGB-D observations, how to compute a trajectory, and when to act.
- 📄 [arXiv](https://arxiv.org/abs/2612.33800) | 📥 [PDF](https://arxiv.org/pdf/2612.33800.pdf)

---

### 75. VLA-PIM: LPDDR-PIM Architecture-Dataflow Co-Design for Heterogeneous Acceleration of Edge VLA Inference
- **SOP Score:** 9
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +9 | Hardware +0 | Code +0 | cs.RO +0
- **Keywords:** embodied AI, VLA, embodied
- **Zotero:** 待入库
- **Abstract:** Vision-Language-Action (VLA) models are central to embodied AI, but strict real-time inference on resource-constrained edge platforms remains challenging. A typical VLA model cascades a relatively compute-intensive Vision-Language Model (VLM) and a memory-bound Action Expert (AE). While VLM and AE support asynchronous parallelism algorithmically, running them concurrently via dual streams on a single GPU yields negligible speedup, motivating heterogeneous hardware.
- 📄 [arXiv](https://arxiv.org/abs/2612.34230) | 📥 [PDF](https://arxiv.org/pdf/2612.34230.pdf)

---

### 76. WeaveMem: Scalable Streaming Memory with Interval Dynamics
- **SOP Score:** 9
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +7 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** manipulation, VLA, robot
- **Zotero:** 待入库
- **Abstract:** Memory is essential for long-horizon manipulation, where past observations help vision-language-action (VLA) models distinguish visually similar situations that require different actions. Existing designs face a trade-off between preserving temporal detail and keeping visual history efficient to access. Sparse keyframes can miss intervening events, while dense video histories accumulate redundant frames and become costly to process.
- 📄 [arXiv](https://arxiv.org/abs/2612.34096) | 📥 [PDF](https://arxiv.org/pdf/2612.34096.pdf)

---

### 77. "Iron Buddies": Embedding, Resisting, and Extending Robot Imaginaries at China's Spring Festival Gala
- **SOP Score:** 8
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +6 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** humanoid, robot
- **Zotero:** 待入库
- **Abstract:** China's Spring Festival Gala in 2025 and 2026, a nationally televised variety show, presents a state-sponsored vision of humanoid robots in three roles, as symbols of national capability, household workers, and family companions. Prior work investigates Chinese sociotechnical imaginaries from official texts but says less about how audiences interpret such visions on screen. We examine three layers of public response to all four acts featuring full-size humanoid robots in the 2025 and 2026 Galas.
- 📄 [arXiv](https://arxiv.org/abs/2612.31958) | 📥 [PDF](https://arxiv.org/pdf/2612.31958.pdf)

---

### 78. Adaptability-Aware Task and Motion Planning for Reliable Execution under Uncertainty
- **SOP Score:** 8
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +6 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** manipulation, motion planning
- **Zotero:** 待入库
- **Abstract:** We consider task and motion planning (TAMP) under uncertain state estimates and action outcomes. Nominal feasibility alone does not predict closed-loop performance when execution involves sensing and repair. We propose adaptability-aware TAMP as a new formulation to find nominally feasible plans with low expected execution costs under a fixed sensing-and-repair strategy.
- 📄 [arXiv](https://arxiv.org/abs/2612.35510) | 📥 [PDF](https://arxiv.org/pdf/2612.35510.pdf)

---

### 79. ChangeJEPA: Learning and Planning in the Space of Changes
- **SOP Score:** 8
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +3 | Hardware +0 | Code +3 | cs.RO +2
- **Keywords:** world model
- **Zotero:** 待入库
- **Abstract:** A world model for planning should focus its predictive capacity on the changes that determine whether an agent reaches its goal. Joint-embedding predictive architectures (JEPAs) abstract away pixel-level detail, yet predicting future embeddings can still reward a model for reproducing static scene features that do little to distinguish the outcomes of different actions.
- 📄 [arXiv](https://arxiv.org/abs/2612.32781) | 📥 [PDF](https://arxiv.org/pdf/2612.32781.pdf)

---

### 80. Continuous Syndrome Forensics for Proactive Image Manipulation Localization and Reconstruction
- **SOP Score:** 8
- **SOP 评分证据:** Venue +5 | Institution +0 | Keywords +3 | Hardware +0 | Code +0 | cs.RO +0
- **Venue:** ICLR
- **Keywords:** manipulation
- **Zotero:** 待入库
- **Abstract:** The proliferation of generative AI motivates proactive image forensics capable of accurately localizing manipulations and reconstructing visually plausible semantic content. However, existing proactive defenses primarily rely on empirical deep learning, lacking principled algebraic foundations and remaining fragile under global distortions.
- 📄 [arXiv](https://arxiv.org/abs/2612.33163) | 📥 [PDF](https://arxiv.org/pdf/2612.33163.pdf)

---

### 81. FLaME: Grounding Large Language Models for Embodied Reasoning of Spatial Processes
- **SOP Score:** 8
- **SOP 评分证据:** Venue +5 | Institution +0 | Keywords +1 | Hardware +0 | Code +0 | cs.RO +2
- **Venue:** AAAI
- **Keywords:** embodied
- **Zotero:** 待入库
- **Abstract:** AI foundation models have significantly improved spatial reasoning over qualitative and quantitative relationships among physical objects, but many applications in robotics and sensing require reasoning about continuous spatial processes, such as temperature, gas, and radio propagation. These processes vary across space, are only partially observed through sparse measurements, and are shaped by physical structure and objects.
- 📄 [arXiv](https://arxiv.org/abs/2612.31692) | 📥 [PDF](https://arxiv.org/pdf/2612.31692.pdf)

---

### 82. Form closure beyond rigid objects
- **SOP Score:** 8
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +6 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** manipulation, grasping
- **Zotero:** 待入库
- **Abstract:** Robotic manipulation in human environments requires interaction with objects whose shape may vary significantly. While classical grasping theory provides powerful tools for rigid body manipulation, extending these concepts to deformable objects remains challenging because of internal compliance. This paper investigates how grasp immobilization by form closure can be generalized beyond rigid bodies.
- 📄 [arXiv](https://arxiv.org/abs/2612.32067) | 📥 [PDF](https://arxiv.org/pdf/2612.32067.pdf)

---

### 83. From Dive to Rise: Motion-Driven Humanoid Goalkeeping with Diving Saves and Whole-Body Recovery
- **SOP Score:** 8
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +6 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** humanoid, robot
- **Zotero:** 待入库
- **Abstract:** Humanoid goalkeeping needs fast ball prediction, dynamic whole-body saves that may end on the ground, and a way back up for the next shot. We present a goalkeeping system for the Booster K1 humanoid that dives for hand-thrown balls, gets up after the dive, and hands over to walking, without motion capture and without a camera in the loop. A LiDAR behind the goal tracks the ball and three markers on the robot.
- 📄 [arXiv](https://arxiv.org/abs/2612.35238) | 📥 [PDF](https://arxiv.org/pdf/2612.35238.pdf)

---

### 84. Measuring progress in embodied AI for autonomous scientific experimentation
- **SOP Score:** 8
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +6 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** embodied AI, embodied
- **Zotero:** 待入库
- **Abstract:** Artificial intelligence advances scientific discovery along two disconnected tracks: computational AI scientists reasoning over literature and code, and self-driving laboratories built on bespoke automation. Can embodied agents execute a prescribed experiment and produce the evidence needed to answer its scientific question? Here we introduce LabAtlas, a physics-grounded benchmark of 45 reproducible simulated experiments across eight disciplines, pairing functional instruments, physical-chemical...
- 📄 [arXiv](https://arxiv.org/abs/2612.35038) | 📥 [PDF](https://arxiv.org/pdf/2612.35038.pdf)

---

### 85. PARIS: A Physical Agent-in-the-Loop Recursive Improvement System for High-Precision Robotic Manipulation
- **SOP Score:** 8
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +6 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** manipulation, VLA
- **Zotero:** 待入库
- **Abstract:** Pretrained vision-language-action (VLA) policies handle routine manipulation, while precision-critical stages often require corrective experience. We introduce PARIS, a physical agent-in-the-loop recursive improvement system that connects on-demand teaching to teacher-free deployment. A phase classifier trained on human warmup annotations switches between the VLA and a lightweight RL Token (RLT) policy during online training and deployment.
- 📄 [arXiv](https://arxiv.org/abs/2612.34830) | 📥 [PDF](https://arxiv.org/pdf/2612.34830.pdf)

---

### 86. Preparing for Humanoid Robot Integration in Construction Sites: Autonomy, Operational Integration, and Safety Management
- **SOP Score:** 8
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +6 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** humanoid, robot
- **Zotero:** 待入库
- **Abstract:** Rapid advances in physical AI and humanoid robotics are opening new possibilities for construction automation. Their integration into construction sites raises fundamental questions about industry preparedness. While previous studies have examined construction robot adoption and technical capabilities, limited evidence is available on how expectations regarding humanoid robots translate into site management arrangements.
- 📄 [arXiv](https://arxiv.org/abs/2612.35051) | 📥 [PDF](https://arxiv.org/pdf/2612.35051.pdf)

---

### 87. SemMimic: Language as the Reference for Humanoid Control
- **SOP Score:** 8
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +6 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** humanoid, robot
- **Zotero:** 待入库
- **Abstract:** Natural language lets people direct a humanoid without having to demonstrate how each movement should be performed. Many systems first generate a reference motion from text, yet even an accurate reference can lose a requested detail when the robot tracks it. Since different movements can satisfy the same request, we use the instruction itself as the reference for learning control. We introduce SemMimic, a policy that maps language directly to continuous control codes.
- 📄 [arXiv](https://arxiv.org/abs/2612.34482) | 📥 [PDF](https://arxiv.org/pdf/2612.34482.pdf)

---

### 88. STORM: Semantic Topological Object Retrieval and Mapping using Vision-Language Models
- **SOP Score:** 8
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +6 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** embodied AI, embodied
- **Zotero:** 待入库
- **Abstract:** Open-vocabulary 3D scene graphs enable rich semantic querying, yet while they excel in simulation, they remain fragile in physical deployments. Dense geometric-semantic fusion tightly couples open-set features with metric geometry, leaving representations vulnerable to real-world localization noise, depth artifacts, and segmentation errors.
- 📄 [arXiv](https://arxiv.org/abs/2612.35226) | 📥 [PDF](https://arxiv.org/pdf/2612.35226.pdf)

---

### 89. Understanding Learnable Structure in Robot Learning with Epiplexity
- **SOP Score:** 8
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +6 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** robot learning, robot
- **Zotero:** 待入库
- **Abstract:** We often want to measure the amount of useful structural information a model can capture or extract from data. Current methods like Shannon information or Kolmogorov complexity assume that the observer or model looking at the data has infinite time and compute. Classical theory also suggests that information cannot be increased by deterministic algorithms, order does not matter, and a model cannot learn more structure or complexity than the source of the data itself.
- 📄 [arXiv](https://arxiv.org/abs/2612.31631) | 📥 [PDF](https://arxiv.org/pdf/2612.31631.pdf)

---

### 90. When Visual Signals Fade: Detecting Failures in Vision-Language-Action Models
- **SOP Score:** 8
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +6 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** manipulation, VLA
- **Zotero:** 待入库
- **Abstract:** Vision-language-action (VLA) models demonstrate promising capabilities in robotic manipulation, but their actions can still lead to failures that are difficult to recover from. Timely failure detection in VLAs is therefore crucial for supporting prompt intervention and recovery. In this paper, we observe that failed executions tend to exhibit weaker visual signals and reduced directional alignment between visual-token updates and the architecture-specific overall attention update.
- 📄 [arXiv](https://arxiv.org/abs/2612.35168) | 📥 [PDF](https://arxiv.org/pdf/2612.35168.pdf)

---

## 👀 SOP 关注论文 (5–7.99 分)

- **Become a MindReadAR: Improving Shared Mental Models during AR-HRC through Epistemically Informed AR Guidance** (SOP: 7) [Link](https://arxiv.org/abs/2612.33090)
- **Distilling World Understanding from Video Generators for Robot Control** (SOP: 7) [Link](https://arxiv.org/abs/2612.34092)
- **Movens-Live: Humanoid Full-Duplex Interaction with Concurrent Speech and Whole-Body Motion** (SOP: 7) [Link](https://arxiv.org/abs/2612.33213)
- **MXI-RoboICL: Geometry-Aware Embodied In-Context Learning** (SOP: 7) [Link](https://arxiv.org/abs/2612.31854)
- **PACEM: A Policy-Aware Coverage Expansion Method for Iterative Self-Augmentation of Humanoid Motion Libraries** (SOP: 7) [Link](https://arxiv.org/abs/2612.32191)
- **PRIME: Predictive Real-Time Inertial Motion Estimation** (SOP: 7) [Link](https://arxiv.org/abs/2612.34875)
- **RoboVIF: Do Robots Follow What They Are Shown?** (SOP: 7) [Link](https://arxiv.org/abs/2612.35352)
- **SafeRobo: Real-World Data for Training Generalist Robots in Safe Manipulation** (SOP: 7) [Link](https://arxiv.org/abs/2612.35137)
- **Stable but Wrong: Revisiting Flow Matching Uncertainty in Autonomous Driving** (SOP: 7) [Link](https://arxiv.org/abs/2612.34088)
- **TARGET-VLA: Mask-Guided Visual Retrieval for Robotic Manipulation** (SOP: 7) [Link](https://arxiv.org/abs/2612.32937)
- **Tesseract Mindflow: Synthaesthetic Robotic Painting via Shared Autonomy to Restore Creative Agency for Diverse Abilities** (SOP: 7) [Link](https://arxiv.org/abs/2612.31897)
- **Third-Person Imitation without Paired Data via Grounded Subtasks and a Stage-Level World Model** (SOP: 7) [Link](https://arxiv.org/abs/2612.34746)
- **Unisis: AI Agent for Embodied Intelligence that Enables Simulation, Rendering, Synthesis, Learning, Validation, and Deployment** (SOP: 7) [Link](https://arxiv.org/abs/2612.34431)
- **Vision-Language Judges Prevent Reward Hacking in Robot Manipulation RL** (SOP: 7) [Link](https://arxiv.org/abs/2612.33811)
- **Bidirectional Latent World Models** (SOP: 6) [Link](https://arxiv.org/abs/2612.34388)
- **Counterfactual Recoverability of Frozen Vision-Language-Action Policies under Delayed Language Instructions** (SOP: 6) [Link](https://arxiv.org/abs/2612.32650)
- **Datum: A Simple yet Surprisingly Strong Baseline for Native Robot-Use Agents** (SOP: 6) [Link](https://arxiv.org/abs/2612.35146)
- **Democritus: Hierarchical Semantic Post-Training for World-Action Models** (SOP: 6) [Link](https://arxiv.org/abs/2612.33364)
- **Equivariance Begins at the Source: Characterizing Compatible Sources for Generative Robot Policies** (SOP: 6) [Link](https://arxiv.org/abs/2612.35371)
- **FoCo-WAM: Force-Enhanced Counterfactual World Action Models for LLM-Based Robot Agents** (SOP: 6) [Link](https://arxiv.org/abs/2612.34891)
- **Free-RUA: Training-Free Robotic Manipulation via Action-Conditioned 3D Grounding** (SOP: 6) [Link](https://arxiv.org/abs/2612.32974)
- **Hidden Solver Dependencies in LLM-Generated Manipulation Controllers** (SOP: 6) [Link](https://arxiv.org/abs/2612.32182)
- **Hy World 3: Towards High-Resolution, Large-Scale, and Editable 3D Worlds Generation** (SOP: 6) [Link](https://arxiv.org/abs/2612.34622)
- **Learning Action-Conditioned World Model through Point Trajectory Forecasting** (SOP: 6) [Link](https://arxiv.org/abs/2612.31674)
- **Motion Planning Before Pixel Synthesis in Image-to-Video Generation** (SOP: 6) [Link](https://arxiv.org/abs/2612.34189)
- **NeSyKC: Neurosymbolic Knowledge Compilation For Lifelong Learning Embodied Agents** (SOP: 6) [Link](https://arxiv.org/abs/2612.32773)
- **NoteVLA: Vision Language Models That Take Notes for Non-Markovian Manipulation Tasks** (SOP: 6) [Link](https://arxiv.org/abs/2612.33253)
- **PILOT: Parallel Domain Critics for Efficient Online Multitask Reinforcement Learning across Robots** (SOP: 6) [Link](https://arxiv.org/abs/2612.34892)
- **QH Align: Pre-Adaptation Selection of Vision Language Action Models via First-Step Noise-Representation Alignment** (SOP: 6) [Link](https://arxiv.org/abs/2612.34418)
- **Scaling Embodiments for Robot Manipulation** (SOP: 6) [Link](https://arxiv.org/abs/2612.31577)
- **Sense What You Can't See: Learning Whole-Body Representations for Collision-Aware Manipulation** (SOP: 6) [Link](https://arxiv.org/abs/2612.32543)
- **VibeArena: Self-Evolving Executable Worlds for Embodied Agents** (SOP: 6) [Link](https://arxiv.org/abs/2612.32424)
- **An Open-Source Simulator of Random Noise Attacks on Velodyne VLP-16 and VLP-32C LiDARs** (SOP: 5) [Link](https://arxiv.org/abs/2612.33147)
- **Angular Low-Frequency Modeling and Action Refinement for General Vision-and-Language Navigation** (SOP: 5) [Link](https://arxiv.org/abs/2612.34667)
- **Boosting Compositional Generalization in VLAs with World Understanding from JEPA** (SOP: 5) [Link](https://arxiv.org/abs/2612.33834)
- **Driving-LRM: 4D Large Reconstruction Model for Driving Scenes** (SOP: 5) [Link](https://arxiv.org/abs/2612.35513)
- **EndoNav-RSI: Decision-Level Attribution of Autonomy in Self-Improving Robotic Endoscopy** (SOP: 5) [Link](https://arxiv.org/abs/2612.33033)
- **Instruction Following or Behavior Selection? An Empirical Study of $π_{0.5}$ on LIBERO** (SOP: 5) [Link](https://arxiv.org/abs/2612.32277)
- **Intent-Aware Selective Correction for Frozen Vision-Language-Action Policies** (SOP: 5) [Link](https://arxiv.org/abs/2612.32977)
- **Magnetization as a control variable: visual feedback manipulation of soft magnetic structures** (SOP: 5) [Link](https://arxiv.org/abs/2612.34932)
- **MatVLA: Material Knowledge to Action in Vision-Language-Action Models** (SOP: 5) [Link](https://arxiv.org/abs/2612.33271)
- **No Single Recipe: Agentic Configuration Selection for Post-Training Vision-Language-Action Policies** (SOP: 5) [Link](https://arxiv.org/abs/2612.33472)
- **OmniCone: Beyond Dense Depth with Compact Panoramic Geometry for Lightweight Omnidirectional Autonomous Flight** (SOP: 5) [Link](https://arxiv.org/abs/2612.33360)
- **RTSP-Net: RL-Based Robotic Task Sequencing for Manipulators in Obstacle-rich Environments** (SOP: 5) [Link](https://arxiv.org/abs/2612.34494)
- **Same Objective, Different Moments: Residual-Guided Temporal Resampling for VLA Continuation** (SOP: 5) [Link](https://arxiv.org/abs/2612.32184)
- **ScenePress: Fast, Low-Cost, Simulation-Ready Indoor Worlds from Lightweight LLMs** (SOP: 5) [Link](https://arxiv.org/abs/2612.33100)
- **TI-MPC: Tension-Implicit Model Predictive Control for Agile Aerial Transportation Across Slack-Taut Transitions** (SOP: 5) [Link](https://arxiv.org/abs/2612.32671)
- **TreeHarness: Verified Task-Decomposed Search Trees for Experience Retrieval and a Causal Data Engine toward Recursive Self-Improvement** (SOP: 5) [Link](https://arxiv.org/abs/2612.34417)
- **ViGen: Learning to Navigate Generated Video Trajectories for Dynamic Image Editing** (SOP: 5) [Link](https://arxiv.org/abs/2612.34284)
- **WalkHazard: A Benchmark for Sidewalk Hazard Reconstruction from Consumer Phone Captures** (SOP: 5) [Link](https://arxiv.org/abs/2612.33755)

## 📊 今日统计
- 评分机制: `paper-evaluation-sop-v1`
- 总抓取: 1403 篇 | 精选: 90 篇 | 关注: 50 篇 | 过滤: 1263 篇
