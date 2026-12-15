# 🤖 具身智能/机器人学术日报 (2026-12-14)

## 🏆 SOP 精选论文 (≥ 8 分)

### 1. SLEEVE: Robot-Gated Interventions from Critic Value Trends in Reinforcement Learning
- **SOP Score:** 28
- **SOP 评分证据:** Venue +10 | Institution +0 | Keywords +12 | Hardware +4 | Code +0 | cs.RO +2
- **Venue:** CoRL
- **Keywords:** robot learning, imitation learning, reinforcement learning, robot
- **Zotero:** 待入库
- **Abstract:** In reinforcement learning (RL) from demonstrations, training a policy on a real robot often involves unproductive exploration in parts of the state space. One way to mitigate this problem is through human intervention. An operator can take over mid-episode to help the robot make progress, then return control to the policy to complete the task. Such interventions can be human-gated, where the operator decides when to step in, or robot-gated, where the robot decides when to ask for help.
- 📄 [arXiv](https://arxiv.org/abs/2612.18798) | 📥 [PDF](https://arxiv.org/pdf/2612.18798.pdf)

---

### 2. EmbodiChain: Generative Simulation and Model Learning for Physical AI
- **SOP Score:** 18
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +16 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** locomotion, manipulation, imitation learning, reinforcement learning, robot, embodied
- **Zotero:** 待入库
- **Abstract:** Physical AI requires learning both how the physical world evolves and how embodied agents can act within it. Scaling these capabilities calls for diverse, physically grounded experience and computational models that support prediction, interaction, and decision-making. We present EmbodiChain, a unified platform that connects Generative Simulation with neural policy and dynamics model learning.
- 📄 [arXiv](https://arxiv.org/abs/2612.18550) | 📥 [PDF](https://arxiv.org/pdf/2612.18550.pdf)

---

### 3. Sim-to-Real Policy Repair using Weight-Space Programming
- **SOP Score:** 18
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +12 | Hardware +4 | Code +0 | cs.RO +2
- **Keywords:** sim-to-real, manipulation, reinforcement learning, robot
- **Zotero:** 待入库
- **Abstract:** Sim-to-real transfer remains a critical challenge in reinforcement learning for robotics. When policies that perform reliably in simulation fail in the real world, practitioners typically must retrain with modified simulator physics or finetune directly on the robot. Both paths demand heavy engineering effort, and real-world finetuning is often impractical or unsafe.
- 📄 [arXiv](https://arxiv.org/abs/2612.17806) | 📥 [PDF](https://arxiv.org/pdf/2612.17806.pdf)

---

### 4. DexGS: Learning Dynamic Dexterous Grasping via Large-Scale Reverse Trajectory Pre-Training
- **SOP Score:** 17
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +12 | Hardware +0 | Code +3 | cs.RO +2
- **Keywords:** sim-to-real, grasping, reinforcement learning, robot
- **Zotero:** 待入库
- **Abstract:** Dynamic multi-fingered grasping is limited by scarce sequence data and costly planning in high-DoF hand-arm spaces. Synthesizing such data via forward-chaining reinforcement learning often exploits simulation loopholes, yielding unnatural and physically unexecutable hand configurations. To circumvent these limitations, we introduce the Reverse Trajectory Strategy (RTS), an efficient data synthesis framework that generates physically feasible sequences by planning backward from verified, high-qua...
- 📄 [arXiv](https://arxiv.org/abs/2612.18062) | 📥 [PDF](https://arxiv.org/pdf/2612.18062.pdf)

---

### 5. Reinforcement Learning of Reduced-Order Models for Frontal-Plane Stability of Bipedal Systems
- **SOP Score:** 15
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +13 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** bipedal, locomotion, reinforcement learning
- **Zotero:** 待入库
- **Abstract:** Achieving stable bipedal locomotion in the frontal plane at low stride frequencies remains challenging, particularly as the complexity of the model increases. We introduce a reinforcement learning (RL) framework for shaping swing leg length trajectories in actuated spring loaded inverted pendulum (ASLIP) models without reference gaits, while lateral foot placement remains governed by a Raibert style controller. At the evaluated stride duration of T = 0.
- 📄 [arXiv](https://arxiv.org/abs/2612.18815) | 📥 [PDF](https://arxiv.org/pdf/2612.18815.pdf)

---

### 6. RISC-3D: Reconstructing Interactive 3D Scenes from Real-World Captures
- **SOP Score:** 15
- **SOP 评分证据:** Venue +5 | Institution +0 | Keywords +4 | Hardware +4 | Code +0 | cs.RO +2
- **Venue:** AAAI
- **Keywords:** manipulation, robot
- **Zotero:** 待入库
- **Abstract:** 3D Gaussian Splatting (3DGS) enables photorealistic reconstruction of real-world spaces, making it a promising environment for training robot policies in their deployment settings. However, a 3DGS scene is a single static field with no separable objects, collision geometry, or articulated joints; it can be rendered, but not simulated. We present RISC-3D, a framework that converts a metric-scale, multi-room 3DGS reconstruction into an interactive simulation scene.
- 📄 [arXiv](https://arxiv.org/abs/2612.18343) | 📥 [PDF](https://arxiv.org/pdf/2612.18343.pdf)

---

### 7. Dynamic Whole-Body Optimization for Humanoid Heavy Lifting: Real-Time Control and Dynamic Retargeting
- **SOP Score:** 14
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +12 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** humanoid, manipulation, motion planning, robot
- **Zotero:** 待入库
- **Abstract:** Dynamic manipulation of heavy payloads presents a significant challenge for humanoid robots. The large inertia of the object can substantially affect the robot's dynamics and makes it difficult to ensure stability while simultaneously satisfying physical constraints. Using a whole-body model rather than a reduced model during motion planning can greatly improve the solution, but this is difficult because of its high computational demands.
- 📄 [arXiv](https://arxiv.org/abs/2612.18778) | 📥 [PDF](https://arxiv.org/pdf/2612.18778.pdf)

---

### 8. SHADOW: Steering Generalist Humanoid Control through Terrain and Contact Gradients
- **SOP Score:** 14
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +12 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** humanoid, world model, terrain, robot
- **Zotero:** 待入库
- **Abstract:** Imitating human motion helps humanoid robots learn diverse whole-body skills. Most reference motions are recorded on flat ground, but uneven terrain requires adjustments to foot placement and timing. We hypothesize that terrain- and contact-related gradients help the robot make these adjustments. We present SHADOW, a single controller trained through a terrain-grounded differentiable world model using flat-ground references on independently sampled terrains.
- 📄 [arXiv](https://arxiv.org/abs/2612.18505) | 📥 [PDF](https://arxiv.org/pdf/2612.18505.pdf)

---

### 9. LAXE: Learning a Unified Latent Action Space across Embodiments
- **SOP Score:** 13
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +11 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** robot learning, robot policy, robot
- **Zotero:** 待入库
- **Abstract:** Training one robot policy on data from robots with different action spaces and human videos without actions at all is difficult. Prior work keeps a separate action head for each robot, or learns latent actions from video that still need a decoder trained for each robot. We instead learn a cross-embodiment latent action space for all of them by training a latent action encoder and adapting a world action model (WAM) as its decoder.
- 📄 [arXiv](https://arxiv.org/abs/2612.17745) | 📥 [PDF](https://arxiv.org/pdf/2612.17745.pdf)

---

### 10. PINE: Learning Humanoid State Estimation from Collocation Points under Physical Constraints
- **SOP Score:** 12
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +6 | Hardware +4 | Code +0 | cs.RO +2
- **Keywords:** humanoid, robot
- **Zotero:** 待入库
- **Abstract:** Estimating a humanoid robot's orientation, velocity, and position from proprioceptive measurements remains challenging due to accumulated inertial errors and changing contact conditions. Existing learning-based estimators generally require recorded motion data for training, even without ground-truth state supervision.
- 📄 [arXiv](https://arxiv.org/abs/2612.18951) | 📥 [PDF](https://arxiv.org/pdf/2612.18951.pdf)

---

### 11. RPGNav: Reference-Route Progress Guidance for Online Topological Vision-Language Navigation
- **SOP Score:** 12
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +6 | Hardware +4 | Code +0 | cs.RO +2
- **Keywords:** humanoid, robot
- **Zotero:** 待入库
- **Abstract:** Online topological Vision-Language Navigation (VLN) enables long-horizon planning through structured spatial memory, yet its training largely relies on step-wise expert-action supervision. While effective for learning navigation decisions, such supervision underutilizes the rich sequential structure embedded in reference trajectories, which provides valuable cues about the relative stages of different locations along a route.
- 📄 [arXiv](https://arxiv.org/abs/2612.18229) | 📥 [PDF](https://arxiv.org/pdf/2612.18229.pdf)

---

### 12. Sound2Place: Learning Gentle and Stable Robotic Placement from Contact Audio Rewards
- **SOP Score:** 12
- **SOP 评分证据:** Venue +5 | Institution +0 | Keywords +1 | Hardware +4 | Code +0 | cs.RO +2
- **Venue:** AAAI
- **Keywords:** robot
- **Zotero:** 待入库
- **Abstract:** Robotic placement requires not only reaching a feasible pose but also limiting the initial contact impact and suppressing post-release rebound and rocking. These transient contact dynamics are difficult to assess reliably from vision alone. To this end, we propose Sound2Place, a framework that uses contact audio as a shared reward interface for learning gentle and stable placement across simulation and the real world.
- 📄 [arXiv](https://arxiv.org/abs/2612.18391) | 📥 [PDF](https://arxiv.org/pdf/2612.18391.pdf)

---

### 13. Thinker-RSI: A Self-Improving Agentic Harness for Humanoid Robot
- **SOP Score:** 12
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +12 | Hardware +0 | Code +0 | cs.RO +0
- **Keywords:** humanoid, manipulation, motion planning, robot
- **Zotero:** 待入库
- **Abstract:** Building autonomous humanoid robots requires not only diverse motor skills but also the ability to reason, coordinate, and improve through experience. We introduce Thinker-RSI, a self-improving agentic robot harness that unifies high-level reasoning, skill orchestration, and real-time control for tabletop manipulation and whole-body loco-manipulation.
- 📄 [arXiv](https://arxiv.org/abs/2612.18668) | 📥 [PDF](https://arxiv.org/pdf/2612.18668.pdf)

---

### 14. $Σ$-0: Learning Humanoid Dexterous Whole-Body Manipulation from Any Demonstration
- **SOP Score:** 11
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +9 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** humanoid, manipulation, robot
- **Zotero:** 待入库
- **Abstract:** Humanoid demonstrations now come from diverse sources, including teleoperation through different whole-body controllers, wearable human motion capture, and public online datasets. However, existing interfaces tie each demonstration to how it was collected: hardware-matched geometric interfaces such as UMI transfer across robots only when the capture gripper and wrist camera are replicated on the robot, while controller-native interfaces such as SONIC's motion tokens are tied to their source robo...
- 📄 [arXiv](https://arxiv.org/abs/2612.18396) | 📥 [PDF](https://arxiv.org/pdf/2612.18396.pdf)

---

### 15. What Does GPT-6-Astra Score When Nothing Is Tailored to a Benchmark?
- **SOP Score:** 11
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +9 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** whole-body control, manipulation, robot
- **Zotero:** 待入库
- **Abstract:** When a general-purpose model controls a robot in simulation, its score can reflect the model's decisions, the tools supplied by its harness, and access to simulator state that a physical robot would have to infer from sensors. We built starRoboEval to run each benchmark as a service on a separate host. The agent receives task instructions, camera images and robot state. The service executes the agent's actions and evaluates success.
- 📄 [arXiv](https://arxiv.org/abs/2612.17522) | 📥 [PDF](https://arxiv.org/pdf/2612.17522.pdf)

---

### 16. Design, Shape Sensing and Control of an AGF-Integrated Hybrid Robotic Cannula for Neurosurgery
- **SOP Score:** 10
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +8 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** dexterous manipulation, manipulation
- **Zotero:** 待入库
- **Abstract:** Minimally invasive neurosurgery, such as intracerebral hemorrhage (ICH) evacuation, demands slender instruments with distal dexterity, yet few continuum surgical robots (CSRs) combine a millimeter-scale diameter with real-time shape feedback and closed-loop shape control. In this paper, a 2.2 mm hybrid robotic cannula (HRC) with a 0.85 mm working channel is presented, combining a pre-curved tube for follow-the-leader (FTL) motion with a cable-driven notched tip for dexterous manipulation.
- 📄 [arXiv](https://arxiv.org/abs/2612.18126) | 📥 [PDF](https://arxiv.org/pdf/2612.18126.pdf)

---

### 17. SAFARI: Target-Adaptive Search over Functional Regions for Zero-Shot Object Navigation
- **SOP Score:** 10
- **SOP 评分证据:** Venue +5 | Institution +0 | Keywords +0 | Hardware +0 | Code +3 | cs.RO +2
- **Venue:** AAAI
- **Zotero:** 待入库
- **Abstract:** Object-goal navigation (ObjectNav) requires an agent to find a target object in an unknown environment. Existing zero-shot methods primarily guide exploration toward unexplored areas, while viewpoint optimization is typically applied only after a target candidate has been detected. Consequently, a target requiring fine-grained observation can be missed even though its surrounding area has been traversed, and existing methods do not bring the search back to recover it.
- 📄 [arXiv](https://arxiv.org/abs/2612.18237) | 📥 [PDF](https://arxiv.org/pdf/2612.18237.pdf)

---

### 18. A Generalist via Latent Actions for Real-World Robot Manipulation
- **SOP Score:** 9
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +7 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** manipulation, VLA, robot
- **Zotero:** 待入库
- **Abstract:** To assist humans and perform tasks on their behalf, robots must be capable of reliable manipulation across diverse real-world environments. Although vision-language-action (VLA) models have shown promising results toward generalist robot manipulation, they require large-scale action-labeled data, which remain expensive to collect. We introduce GLA, a VLA model pretrained on 14.1k hours of heterogeneous videos using latent action supervision.
- 📄 [arXiv](https://arxiv.org/abs/2612.18079) | 📥 [PDF](https://arxiv.org/pdf/2612.18079.pdf)

---

### 19. EgoREACH: A Real-World Egocentric Dataset of Actions, Camera Trajectories, and 3D Hand Poses at Work
- **SOP Score:** 9
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +9 | Hardware +0 | Code +0 | cs.RO +0
- **Keywords:** robot learning, manipulation, robot
- **Zotero:** 待入库
- **Abstract:** Capturing diverse human manipulation skills in real-world environments is essential for advancing visual understanding and robot learning, yet obtaining accurate 3D motion annotations at scale remains challenging. We introduce EgoREACH, a large-scale egocentric dataset capturing workers performing their everyday jobs, combining diverse real-world manipulation activities with spatially consistent camera trajectories, 3D hand poses, and time-aligned atomic-action descriptions.
- 📄 [arXiv](https://arxiv.org/abs/2612.17667) | 📥 [PDF](https://arxiv.org/pdf/2612.17667.pdf)

---

### 20. Fast-MOSAIC: Parallel Skill-Centric Manipulation Planning via Non-Sequential Search
- **SOP Score:** 9
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +7 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** manipulation, world model, robot
- **Zotero:** 待入库
- **Abstract:** Composing diverse skills enables robots to solve long-horizon manipulation tasks. Yet planning such compositions is computationally expensive, as it requires searching a vast space of parameterized skill sequences while evaluating candidate skills with a high-fidelity world model, such as a physics simulator. This leads to prohibitively long planning times, which limits the use of skill planners in online deployment.
- 📄 [arXiv](https://arxiv.org/abs/2612.17692) | 📥 [PDF](https://arxiv.org/pdf/2612.17692.pdf)

---

### 21. HArMo: Keypose-Guided Hand Articulated Motion Forecasting in Egocentric Views
- **SOP Score:** 9
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +9 | Hardware +0 | Code +0 | cs.RO +0
- **Keywords:** robot learning, manipulation, robot
- **Zotero:** 待入库
- **Abstract:** Forecasting 5 s of bimanual MANO motion from one egocentric frame and a caption supports mixed-reality assistance and robot learning. However, VLM-based forecasters condition motion on VLM features or plan tokens, leaving the target location and scene geometry implicit. Most also train end-to-end, allowing motion gradients to disturb the pretrained VLM. We address these limitations with HArMo, which steers each hand toward image-grounded goal keyposes.
- 📄 [arXiv](https://arxiv.org/abs/2612.17691) | 📥 [PDF](https://arxiv.org/pdf/2612.17691.pdf)

---

### 22. How To Integrate Control Barrier Functions into Reinforcement Learning for Safe Robot Navigation: A Comparative Study
- **SOP Score:** 9
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +7 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** robot navigation, reinforcement learning, robot
- **Zotero:** 待入库
- **Abstract:** Reinforcement learning (RL) provides a flexible framework for robot navigation by learning long-horizon behaviors that balance multiple task objectives. However, goal reaching and collision avoidance are naturally conflicting objectives, and it remains unclear where and how safety constraints should be integrated into the learning process.
- 📄 [arXiv](https://arxiv.org/abs/2612.17736) | 📥 [PDF](https://arxiv.org/pdf/2612.17736.pdf)

---

### 23. Kin-$Π$: Physics-Normalized Policies for Zero-Shot Humanoid Control
- **SOP Score:** 9
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +7 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** humanoid, robot, MuJoCo
- **Zotero:** 待入库
- **Abstract:** Zero-shot motion tracking across unseen humanoids typically relies on randomly generating thousands of synthetic robots on multi-GPU clusters. Much of this gap comes from ar- bitrary robot-file choices: physical units, floating-base placement, and joint-axis signs. Removing these choices by construction lets one 3.25M-parameter Transformer trained on 40 parametric humans and 6 robots (under 6 hours on one RTX 4070) transfer zero-shot to new humanoids without finetuning.
- 📄 [arXiv](https://arxiv.org/abs/2612.18220) | 📥 [PDF](https://arxiv.org/pdf/2612.18220.pdf)

---

### 24. Learning Stable Visual Tokens for Predictive Robot Control
- **SOP Score:** 9
- **SOP 评分证据:** Venue +5 | Institution +0 | Keywords +4 | Hardware +0 | Code +0 | cs.RO +0
- **Venue:** AAAI
- **Keywords:** manipulation, robot
- **Zotero:** 待入库
- **Abstract:** Reliable robot control requires anticipating how a visual scene will evolve following an action. Prior work models this through video prediction in a compact visual token space. However, despite remarkable progress in video prediction, semantically consistent future prediction remains a major challenge. We argue that an important factor underlying this limitation is the instability of visual tokenization.
- 📄 [arXiv](https://arxiv.org/abs/2612.18040) | 📥 [PDF](https://arxiv.org/pdf/2612.18040.pdf)

---

### 25. Mapless Asynchronous Coordination of Heterogeneous Robot Teams via Multi-Agent Reinforcement Learning
- **SOP Score:** 9
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +4 | Hardware +0 | Code +3 | cs.RO +2
- **Keywords:** reinforcement learning, robot
- **Zotero:** 待入库
- **Abstract:** Deploying heterogeneous multi-agent systems in dynamic, unknown environments poses significant coordination challenges, particularly when global state information is unavailable and communication is intermittent. Traditional map-based and synchronous coordination methods are inherently fragile in these settings, often failing when moving obstacles corrupt occupancy grids or variable task execution times disrupt step-by-step planning.
- 📄 [arXiv](https://arxiv.org/abs/2612.17761) | 📥 [PDF](https://arxiv.org/pdf/2612.17761.pdf)

---

### 26. MiroHand: A Unified Multimodal Model for Egocentric Hand Reconstruction
- **SOP Score:** 9
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +6 | Hardware +0 | Code +3 | cs.RO +0
- **Keywords:** embodied AI, embodied
- **Zotero:** 待入库
- **Abstract:** To enable scalable embodied AI and human-centric learning, recent methods increasingly use 3D hands recovered from Internet videos and egocentric capture devices. Since these sources span heterogeneous cameras and sensors, a unified model that can handle all of them is essential. We present MiroHand, a unified multimodal framework for world-space, metric-scale, egocentric hand reconstruction.
- 📄 [arXiv](https://arxiv.org/abs/2612.18207) | 📥 [PDF](https://arxiv.org/pdf/2612.18207.pdf)

---

### 27. NetVLA: Networked Vision-Language-Action Models for Coordinated Multi-Robot Manipulation
- **SOP Score:** 9
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +7 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** manipulation, VLA, robot
- **Zotero:** 待入库
- **Abstract:** Coordinated manipulation among independently controlled robots requires shared task understanding and compatible action execution, under partial observations and evolving workspace dynamics. However, independently executed VLA policies lack a shared reasoning basis for consistent team coordination, whereas centralized joint-action policies make local action updates dependent on varying robot-server communication delays.
- 📄 [arXiv](https://arxiv.org/abs/2612.17748) | 📥 [PDF](https://arxiv.org/pdf/2612.17748.pdf)

---

### 28. Neural Motion Generator: Learning Ordered Multi-Goal Motion without Demonstrations
- **SOP Score:** 9
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +7 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** manipulation, reinforcement learning, robot
- **Zotero:** 待入库
- **Abstract:** Developing robotic controllers for multi-stage manipulation requires both efficient learning and precise, reactive motion execution. Existing neural motion planners rely on imitating costly trajectory datasets from offline solvers, while model-free reinforcement learning methods are sample-intensive and struggle to meet tight position and orientation tolerances across sequential stages.
- 📄 [arXiv](https://arxiv.org/abs/2612.18506) | 📥 [PDF](https://arxiv.org/pdf/2612.18506.pdf)

---

### 29. PLAMI: Efficient Robot Agents for Long-Horizon Manipulation
- **SOP Score:** 9
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +7 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** manipulation, VLA, robot
- **Zotero:** 待入库
- **Abstract:** Vision-language-action models (VLAs) provide efficient action execution but remain limited in long-horizon reasoning and failure recovery. General-purpose agents offer complementary reasoning and adaptation capabilities, yet direct robot control incurs substantial inference overhead. Combining these approaches requires an effective interface for coordinating execution, feedback, and recovery. We introduce PLAMI, an agentic framework that PLAns, Monitors, and Intervenes with a frozen VLA policy.
- 📄 [arXiv](https://arxiv.org/abs/2612.19034) | 📥 [PDF](https://arxiv.org/pdf/2612.19034.pdf)

---

### 30. Practice to Recover, Learn to Practice: Recursive Self-Improvement of Assembly Recovery through Real-to-Sim Practice
- **SOP Score:** 9
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +7 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** sim-to-real, robot, MuJoCo
- **Zotero:** 待入库
- **Abstract:** Precision assembly can leave parts tilted or partially seated even when visual observations suggest success. Learning to recover requires practice that captures these physical failures and adapts to the robot's changing capabilities. We present RePract, a real-to-sim-to-real framework that couples recovery skill learning with adaptive practice generation.
- 📄 [arXiv](https://arxiv.org/abs/2612.18043) | 📥 [PDF](https://arxiv.org/pdf/2612.18043.pdf)

---

### 31. Rethinking Exploration in Online RL with Diffusion-Based Robot Policies
- **SOP Score:** 9
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +7 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** imitation learning, reinforcement learning, robot
- **Zotero:** 待入库
- **Abstract:** Reinforcement learning (RL) offers a promising approach to post-training diffusion-based generalist robot policies through interaction. However, exploration spans a high-dimensional space across denoising steps, action chunks, and task episodes, making useful behavioral variations difficult to discover.
- 📄 [arXiv](https://arxiv.org/abs/2612.17766) | 📥 [PDF](https://arxiv.org/pdf/2612.17766.pdf)

---

### 32. Active Listening: Learning to Move for Embodied Target Speech Extraction
- **SOP Score:** 8
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +8 | Hardware +0 | Code +0 | cs.RO +0
- **Keywords:** behavior cloning, reinforcement learning, robot, embodied
- **Zotero:** 待入库
- **Abstract:** Conventional microphone array processing assumes a fixed sensor configuration and improves signal acquisition primarily by optimizing beamforming coefficients. In embodied perception, the observations of a mobile array depend on its pose. Changing the pose alters the relative contributions of direct sound, reverberation, and spatial interference in the recorded signals.
- 📄 [arXiv](https://arxiv.org/abs/2612.18140) | 📥 [PDF](https://arxiv.org/pdf/2612.18140.pdf)

---

### 33. DexAnchor: Relation-Space Retargeting for Body-Referenced Geometry on Dexterous Humanoids
- **SOP Score:** 8
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +6 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** humanoid, robot
- **Zotero:** 待入库
- **Abstract:** Humanoid motion retargeting often tracks independently mapped body landmarks. This representation is poorly suited to motions where meaning depends on spatial relationships between body parts rather than on individual landmark positions. For instance, in sign language, placing a hand at the chin rather than the chest changes the lexical meaning. We present DexAnchor, a video-to-robot system built around a relation-space retargeter that preserves these interactions across embodiments.
- 📄 [arXiv](https://arxiv.org/abs/2612.18819) | 📥 [PDF](https://arxiv.org/pdf/2612.18819.pdf)

---

### 34. HiPA: History-Aware Policy Adaptation for the NeurIPS 2026 RoboSynChallenge
- **SOP Score:** 8
- **SOP 评分证据:** Venue +5 | Institution +0 | Keywords +3 | Hardware +0 | Code +0 | cs.RO +0
- **Venue:** NeurIPS
- **Keywords:** manipulation
- **Zotero:** 待入库
- **Abstract:** We describe a task-specific policy suite for the ten manipulation tasks of RoboSynChallenge. The suite combines a common data preparation and evaluation workflow with six ACT policies, three LiLa-WAM policies, and one SmolVLA policy. Our adaptations include regenerated demonstrations with wider randomization, task-specific trajectory processing, and history-frame feature gating for item assembly.
- 📄 [arXiv](https://arxiv.org/abs/2612.17883) | 📥 [PDF](https://arxiv.org/pdf/2612.17883.pdf)

---

### 35. Imagine Beyond, Plan the Next: Future-Context Planning with Latent World Models
- **SOP Score:** 8
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +6 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** manipulation, world model
- **Zotero:** 待入库
- **Abstract:** Latent world models support visual planning by predicting action consequences in compact representation spaces. In long-horizon tasks, longer action-conditioned rollouts accumulate model error, while matching a distant goal over a short horizon provides insufficient guidance for intermediate behavior.
- 📄 [arXiv](https://arxiv.org/abs/2612.18243) | 📥 [PDF](https://arxiv.org/pdf/2612.18243.pdf)

---

## 👀 SOP 关注论文 (5–7.99 分)

- **BoCon: An Extremely Low-Cost Universal Robot Teleoperation Framework** (SOP: 7) [Link](https://arxiv.org/abs/2612.17981)
- **BodyFutures: Predictive Interoception for Preserving Future Action Capacity Under Self-Induced Degradation** (SOP: 7) [Link](https://arxiv.org/abs/2612.17733)
- **DASH: Drifting Across SE(3) in a Single sHot** (SOP: 7) [Link](https://arxiv.org/abs/2612.18276)
- **DiffusionPack: Offline Bin Packing with Custom Human Preferences** (SOP: 7) [Link](https://arxiv.org/abs/2612.18077)
- **HeadFreeVLN: Bridging Actuation and Collision Gaps in Panoramic Vision-and-Language Navigation** (SOP: 7) [Link](https://arxiv.org/abs/2612.18017)
- **HumarGen: Human-Like Arm Posture Generation for Long-Horizon Wrist Tracking in Humanoids** (SOP: 7) [Link](https://arxiv.org/abs/2612.17873)
- **Monocular-Inertial Multi-Gate State Estimation for Real-Time Autonomous Drone Racing** (SOP: 7) [Link](https://arxiv.org/abs/2612.19001)
- **Alpaca: An Interactive Platform for Social Robot Navigation** (SOP: 6) [Link](https://arxiv.org/abs/2612.17737)
- **ArcheOne-3D: Grounding Any 3D Object in the Wild** (SOP: 6) [Link](https://arxiv.org/abs/2612.19038)
- **Gesture-in-the-Loop: Continuous and Compositional Human-Robot Interaction with Vision-Language-Action Policies** (SOP: 6) [Link](https://arxiv.org/abs/2612.17870)
- **HistoGym: Benchmarking Whole-Slide Navigation Agents Against Pathologists under an Observation Budget** (SOP: 6) [Link](https://arxiv.org/abs/2612.18471)
- **Lento 1.0: Unlocking Real-time Generalist Robot-Use Agents via Minimal-Complete Interfaces** (SOP: 6) [Link](https://arxiv.org/abs/2612.18627)
- **Man in the Middle of the Robot: Action-in-Transit Attacks on Chunked Remote Vision-Language-Action Inference** (SOP: 6) [Link](https://arxiv.org/abs/2612.17963)
- **MANTA: A Rideable Mobile Manipulator Equipped with a Hyper-Redundant Tail Shared for Manipulation, Transport, and Mobility Assistance** (SOP: 6) [Link](https://arxiv.org/abs/2612.18388)
- **ObsOcc: Observation-Structured Gaussian Occupancy for Embodied Scenes** (SOP: 6) [Link](https://arxiv.org/abs/2612.18211)
- **ReCaP: Resumable Code as Policy with On-Demand LLM Recovery** (SOP: 6) [Link](https://arxiv.org/abs/2612.17848)
- **Residual Velocity Steering: Adapting Frozen Flow VLAs Beyond Demonstrations** (SOP: 6) [Link](https://arxiv.org/abs/2612.18383)
- **Visual Thought Action Model: Grounding Video Foundation Models for Generalizable Robot Manipulation** (SOP: 6) [Link](https://arxiv.org/abs/2612.19032)
- **When Does a Learned Residual Help a Physics-Based EKF? A Leak-Free Study on NCLT** (SOP: 6) [Link](https://arxiv.org/abs/2612.18814)
- **WorldMemory: Unifying Recall and Prediction in World Action Models** (SOP: 6) [Link](https://arxiv.org/abs/2612.18403)
- **Asymptotically Optimal Sampling-Based Motion Planning by Anytime Incremental Lazy Bidirectional Heuristic Search** (SOP: 5) [Link](https://arxiv.org/abs/2612.18940)
- **Closed-Loop Symbolic Cost Learning for Bimanual Trajectory Optimization** (SOP: 5) [Link](https://arxiv.org/abs/2612.18632)
- **CoGrow: Agentic Co-Evolution for Mastering Long-Horizon Tasks** (SOP: 5) [Link](https://arxiv.org/abs/2612.18192)
- **Hide, Erase, or Replace? An Empirical Study of Cross-Gripper Policy Transfer** (SOP: 5) [Link](https://arxiv.org/abs/2612.17795)
- **Learning from Expert Takeovers: Adaptive Single-Stage Post-Training for Closed-Loop Autonomous Driving** (SOP: 5) [Link](https://arxiv.org/abs/2612.17955)
- **One More Look and It'll Explode: LLM-Controlled Robots Lose Reachable Goals Before They Look Again** (SOP: 5) [Link](https://arxiv.org/abs/2612.18240)
- **Simulation and Planning of Soft Growing Robots with Movable Objects** (SOP: 5) [Link](https://arxiv.org/abs/2612.18926)
- **ZETA-NAV: Zero-Shot Traversability-Aware Navigation for Uncertain Off-Road Environments** (SOP: 5) [Link](https://arxiv.org/abs/2612.18174)
- **σ-Shift: Rethinking Flow Initialization for One-Step Action Generation in World-Action Models** (SOP: 5) [Link](https://arxiv.org/abs/2612.18007)

## 📊 今日统计
- 评分机制: `paper-evaluation-sop-v1`
- 总抓取: 619 篇 | 精选: 35 篇 | 关注: 29 篇 | 过滤: 555 篇
