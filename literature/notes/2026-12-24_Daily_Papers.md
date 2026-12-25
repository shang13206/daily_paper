# 🤖 具身智能/机器人学术日报 (2026-12-24)

## 🏆 SOP 精选论文 (≥ 8 分)

### 1. HumanoidVLN: A Physics-Grounded Simulator and Benchmark for Vision-Language Navigation Across Diverse Humanoid Embodiments
- **SOP Score:** 29
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +23 | Hardware +4 | Code +0 | cs.RO +2
- **Keywords:** humanoid, bipedal, locomotion, sim-to-real, reinforcement learning
- **Zotero:** 待入库
- **Abstract:** Vision-Language Navigation (VLN) for humanoid robots poses challenges existing benchmarks fail to address: bipedal locomotion imposes physical constraints absent from wheeled agents, humanoid morphologies vary across platforms, and egocentric observations are distorted by locomotion-induced camera dynamics. We present HumanoidVLN, a physics-grounded simulator and benchmark for VLN across diverse humanoid embodiments.
- 📄 [arXiv](https://arxiv.org/abs/2608.12860) | 📥 [PDF](https://arxiv.org/pdf/2608.12860.pdf)

---

### 2. LatentBFM: A Latent-Predictive Behavioral Foundation Model for Zero-Shot Humanoid Whole-Body Control
- **SOP Score:** 23
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +21 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** humanoid, whole-body control, robot policy, sim-to-real, robot
- **Zotero:** 待入库
- **Abstract:** Behavioral Foundation Models (BFMs) unify pose goals, motion tracking, and reward-driven humanoid control under one promptable policy. However, existing unsupervised RL BFMs largely rely on Forward-Backward (FB) representations, whose contrastive objective and strong orthonormality constraints can limit latent expressivity in high-DoF whole-body control.
- 📄 [arXiv](https://arxiv.org/abs/2612.39159) | 📥 [PDF](https://arxiv.org/pdf/2612.39159.pdf)

---

### 3. Learning Multi-Style and Terrain-Aware Humanoid Locomotion via Adaptive Imitated Motion Primitives
- **SOP Score:** 18
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +16 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** humanoid, locomotion, reinforcement learning, terrain
- **Zotero:** 待入库
- **Abstract:** Diverse locomotion styles help humanoid robots communicate intent and gain social acceptance. With deep reinforcement learning (DRL), making each style controllable and terrain-adaptive typically requires dedicated rewards, motion data across speeds and terrains, or extra networks and training stages. We present Adaptive Imitated Motion Primitives (AI-MP), a single-stage framework that trains one policy for 12 styles from one flat-ground, single-speed clip each (0.9-8.4 s).
- 📄 [arXiv](https://arxiv.org/abs/2612.39146) | 📥 [PDF](https://arxiv.org/pdf/2612.39146.pdf)

---

### 4. Generalizable Racing at the Limit Directly from Hardware Interaction via Reinforcement Learning
- **SOP Score:** 17
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +12 | Hardware +0 | Code +3 | cs.RO +2
- **Keywords:** sim-to-real, reinforcement learning, agile, robot
- **Zotero:** 待入库
- **Abstract:** Reinforcement learning (RL) is a popular method for pushing agile robots to their performance limits. Most RL approaches train policies in randomized simulation and deploy them on hardware. However, doing so requires substantial engineering to design accurate simulators and domain randomization strategies that capture complex near-limit dynamics.
- 📄 [arXiv](https://arxiv.org/abs/2612.38754) | 📥 [PDF](https://arxiv.org/pdf/2612.38754.pdf)

---

### 5. Terrain-Aware Whole-Body MPC for Agile Quadrupedal Locomotion
- **SOP Score:** 17
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +11 | Hardware +4 | Code +0 | cs.RO +2
- **Keywords:** locomotion, agile, terrain
- **Zotero:** 待入库
- **Abstract:** We present a terrain-aware whole-body model predictive controller (MPC) for agile quadrupedal locomotion that jointly optimizes whole-body motion, contact forces, and continuous foothold placement under explicit physical bounds. To run full rigid-body dynamics in real time, we introduce a reduced inverse-dynamics formulation that eliminates unactuated base accelerations while preserving exact base-joint inertial coupling and imposing explicit nonlinear bounds on recovered actuator torques.
- 📄 [arXiv](https://arxiv.org/abs/2612.38079) | 📥 [PDF](https://arxiv.org/pdf/2612.38079.pdf)

---

### 6. Fine-Tuning World Models Without Losing Their Sense of External Forces
- **SOP Score:** 16
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +14 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** humanoid, quadruped, world model, robot
- **Zotero:** 待入库
- **Abstract:** World models give gradients for training controllers and learn from a robot's logs what is hard to model by hand, such as wear. Unlike the equations of an analytical model, a world model has no input for an outside force, yet a robot that is led by the hand or carries a load must sense such forces. When such forces act but are not recorded, fine-tuning teaches the model that the pulled motion is the robot's own, a bias that system identification avoids by measuring the force.
- 📄 [arXiv](https://arxiv.org/abs/2612.38820) | 📥 [PDF](https://arxiv.org/pdf/2612.38820.pdf)

---

### 7. Differentiable evolution of agile agents
- **SOP Score:** 15
- **SOP 评分证据:** Venue +5 | Institution +0 | Keywords +8 | Hardware +0 | Code +0 | cs.RO +2
- **Venue:** ICLR
- **Keywords:** locomotion, agile
- **Zotero:** 待入库
- **Abstract:** It is usually much easier to compute meaningful policy gradients than meaningful design gradients, especially in jointed rigid bodies that move quickly and gracefully on land. Whereas soft bodies without bones and joints naturally lend themselves to continuous modeling, they are generally slower, weaker, and less interesting in terrestrial environments. Here we demonstrate end-to-end differentiable evolution of articulated agents capable of agile legged locomotion.
- 📄 [arXiv](https://arxiv.org/abs/2612.39717) | 📥 [PDF](https://arxiv.org/pdf/2612.39717.pdf)

---

### 8. LATCH: Sim-to-Real Visual-Force Learning to Assemble a Terminal into a Connector Housing with Recovery
- **SOP Score:** 15
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +9 | Hardware +4 | Code +0 | cs.RO +2
- **Keywords:** sim-to-real, imitation learning, robot
- **Zotero:** 待入库
- **Abstract:** Inserting a crimped terminal into a connector housing is challenging because the flexible cable deforms and the housing occludes the terminal. A blocked terminal can bend the cable under further pushing. Real-world recovery demonstrations are costly. We present LATCH, a sim-to-real visual-force imitation learning framework for insertion and recovery. We incorporate measured latching force profiles and sensor characteristics into the simulated force signals.
- 📄 [arXiv](https://arxiv.org/abs/2612.38887) | 📥 [PDF](https://arxiv.org/pdf/2612.38887.pdf)

---

### 9. Agent-Guided Reinforcement Learning for Robot Policy Improvement
- **SOP Score:** 14
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +12 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** robot policy, manipulation, reinforcement learning, robot
- **Zotero:** 待入库
- **Abstract:** Reinforcement learning (RL) over generalist robot policies is a promising path to advance robotic manipulation, but it is bottlenecked by low sample efficiency: the RL learner must discover how to correct its own suboptimal behaviors through costly uninformed exploration. Meanwhile, modern foundation models can provide rich priors over both successful behaviors and counterfactual actions, supplying exactly the knowledge that the RL algorithm itself lacks.
- 📄 [arXiv](https://arxiv.org/abs/2612.38679) | 📥 [PDF](https://arxiv.org/pdf/2612.38679.pdf)

---

### 10. DexGauge: Benchmarking Dexterous Manipulation Beyond Task Success
- **SOP Score:** 14
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +12 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** dexterous manipulation, manipulation, grasping, robot
- **Zotero:** 待入库
- **Abstract:** A robot can prevent an object from falling either by gripping it tightly from the start or by tightening its grip when tactile sensors detect slippage. Task success alone cannot distinguish between these strategies. We introduce DexGauge, a simulation benchmark for evaluating vision-tactile-language-action policies in dexterous manipulation. Seven tasks cover single-hand control, bimanual coordination, and manipulation of deformable objects.
- 📄 [arXiv](https://arxiv.org/abs/2612.38303) | 📥 [PDF](https://arxiv.org/pdf/2612.38303.pdf)

---

### 11. PrintTac: Reproducible Tactile Fingertips for Scalable Robot Learning
- **SOP Score:** 14
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +12 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** robot learning, manipulation, grasping, robot
- **Zotero:** 待入库
- **Abstract:** While tactile feedback is critical for contact-rich manipulation, scaling tactile robot learning remains bottlenecked by hardware costs, fabrication complexity, and sensor-to-sensor domain gaps that hinder data reuse. We present PrintTac, a low-cost (under USD 35), DIY-reproducible tactile fingertip designed for consistent, scalable multimodal data collection.
- 📄 [arXiv](https://arxiv.org/abs/2612.39576) | 📥 [PDF](https://arxiv.org/pdf/2612.39576.pdf)

---

### 12. Analytical Differentiation of Rigid-Body Dynamics: A Tutorial with Articulus
- **SOP Score:** 13
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +11 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** humanoid, robot learning, robot
- **Zotero:** 待入库
- **Abstract:** Differentiating articulated rigid-body dynamics is essential in trajectory optimization, robot learning, and system identification. Depending on the application, one needs explicit Jacobians, directional sensitivities (Jacobian-vector products, JVPs), or scalar-objective gradients (vector-Jacobian products, VJPs). This tutorial explains how to compute all three analytically while preserving the recursive structure of rigid-body dynamics.
- 📄 [arXiv](https://arxiv.org/abs/2612.38728) | 📥 [PDF](https://arxiv.org/pdf/2612.38728.pdf)

---

### 13. Belief in Hand: Purely Tactile Object Reorientation from Unknown Initial Poses
- **SOP Score:** 13
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +11 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** humanoid, manipulation, reinforcement learning
- **Zotero:** 待入库
- **Abstract:** We study purely tactile, goal-conditioned in-hand reorientation: a multi-fingered robotic hand manipulates an object to a desired goal pose using only joint position and torque measurements, without vision. Unlike prior work, we give the agent no information about the initial object pose, so it must identify the pose through manipulation before it can reorient the object, all without dropping it.
- 📄 [arXiv](https://arxiv.org/abs/2612.39744) | 📥 [PDF](https://arxiv.org/pdf/2612.39744.pdf)

---

### 14. Spectral Latent World Models for Cadence-Flexible Planning
- **SOP Score:** 13
- **SOP 评分证据:** Venue +5 | Institution +0 | Keywords +6 | Hardware +0 | Code +0 | cs.RO +2
- **Venue:** NeurIPS
- **Keywords:** robot learning, robot
- **Zotero:** 待入库
- **Abstract:** Latent world models for planning are grid-locked in time: an autoregressive predictor trained at frameskip 5 emits latents only on its 5-frame grid, and predicting all action-prefix latents in one parallel pass lands them on the same block boundaries, so a controller replanning on a finer clock must round or interpolate.
- 📄 [arXiv](https://arxiv.org/abs/2612.37900) | 📥 [PDF](https://arxiv.org/pdf/2612.37900.pdf)

---

### 15. Stable Wheel Gait Generation for Planar X-shaped Walker with Telescopic Legs Based on Asymmetric Impact Posture
- **SOP Score:** 13
- **SOP 评分证据:** Venue +10 | Institution +0 | Keywords +1 | Hardware +0 | Code +0 | cs.RO +2
- **Venue:** IROS
- **Keywords:** robot
- **Zotero:** 待入库
- **Abstract:** This paper introduces a novel X-shaped walker with telescopic legs and investigates its control method with the aim of generating a stable wheel gait on a horizontal plane without using a reaction wheel. First, we outline a planar 6-DOF robot model with three control inputs, and describe the equations of motion and inelastic collision.
- 📄 [arXiv](https://arxiv.org/abs/2612.38645) | 📥 [PDF](https://arxiv.org/pdf/2612.38645.pdf)

---

### 16. DashFORL: Stabilizing and Accelerating Contact-Rich First-Order Reinforcement Learning
- **SOP Score:** 12
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +12 | Hardware +0 | Code +0 | cs.RO +0
- **Keywords:** locomotion, manipulation, reinforcement learning, MuJoCo
- **Zotero:** 待入库
- **Abstract:** Zeroth-order reinforcement learning (ZORL) algorithms such as Proximal Policy Optimization (PPO) treat simulators as black boxes. First-order reinforcement learning (FORL) methods instead backpropagate through differentiable simulators to obtain low-variance analytic policy gradients. However, FORL has historically struggled with stability, scalability, and training speed, especially on contact-rich tasks.
- 📄 [arXiv](https://arxiv.org/abs/2612.39249) | 📥 [PDF](https://arxiv.org/pdf/2612.39249.pdf)

---

### 17. Generation of Steady Wheel Gait for Planar X-shaped Walker with Reaction Wheel
- **SOP Score:** 12
- **SOP 评分证据:** Venue +10 | Institution +0 | Keywords +0 | Hardware +0 | Code +0 | cs.RO +2
- **Venue:** ICRA
- **Zotero:** 待入库
- **Abstract:** This paper addresses the problem of generating a steady wheel gait, which is achieved by rotating the stance and swing legs in the same direction. First, a model of a planar 3-DOF X-shaped walker with a reaction wheel is introduced, and the mathematical equations are described. Second, the condition for achieving periodic angular velocity of the reaction wheel is formulated by setting the time integral of the net control torque over one step to zero, and the control system for achieving this is...
- 📄 [arXiv](https://arxiv.org/abs/2612.38419) | 📥 [PDF](https://arxiv.org/pdf/2612.38419.pdf)

---

### 18. Litchi: A Multiscale Agentic Simulator for Physical AI
- **SOP Score:** 12
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +10 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** embodied AI, manipulation, robot, embodied
- **Zotero:** 待入库
- **Abstract:** Simulation is to physical AI what a coding environment is to software agents: the place where ideas are run, checked, and improved. Simulators for embodied AI have gone through three generations (hand-crafted physics engines, GPU-parallel and photorealistic platforms, and data-grounded or generative simulation), and we argue a fourth has begun.
- 📄 [arXiv](https://arxiv.org/abs/2612.38163) | 📥 [PDF](https://arxiv.org/pdf/2612.38163.pdf)

---

### 19. Predicting What Matters: Calibrated Action Risk for Accepting Latent Forecasts in Dynamic Robot Manipulation
- **SOP Score:** 12
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +10 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** manipulation, VLA, world model, robot
- **Zotero:** 待入库
- **Abstract:** A robot that grasps a moving object must act on where the object will be when the gripper arrives, not where the camera last saw it. A recent latent world model for vision-language-action (VLA) policies forecasts the visual tokens that a frozen policy consumes and stops forecasting further ahead when the variance across sampled forecasts crosses a threshold.
- 📄 [arXiv](https://arxiv.org/abs/2612.38688) | 📥 [PDF](https://arxiv.org/pdf/2612.38688.pdf)

---

### 20. Anytime Spatio-Semantic 3D Grounding for Online Navigation
- **SOP Score:** 11
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +9 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** quadruped, robot navigation, robot
- **Zotero:** 待入库
- **Abstract:** Safe robot navigation often requires satisfying semantic and spatial constraints disclosed via natural language, beyond the capabilities of existing works that focus on collision avoidance and goal reaching. A quadrotor told not to fly under a bridge or a quadruped instructed to avoid coned-off regions must be able to reason about spatially referenced regions.
- 📄 [arXiv](https://arxiv.org/abs/2612.38041) | 📥 [PDF](https://arxiv.org/pdf/2612.38041.pdf)

---

### 21. Beyond Representation Collapse: How Action Learning Reshapes JEPA Features for Robot Manipulation
- **SOP Score:** 11
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +9 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** flow matching, manipulation, robot
- **Zotero:** 待入库
- **Abstract:** Representation collapse is a central challenge in training joint-embedding predictive architectures (JEPAs). LeWorldModel (LeWM) uses sketched isotropic Gaussian regularization (SIGReg) to prevent collapse. Whether a closer Gaussian match yields more useful visual features for manipulation remains unclear. We study a compact LeWM variant pretrained on robot demonstrations.
- 📄 [arXiv](https://arxiv.org/abs/2612.39328) | 📥 [PDF](https://arxiv.org/pdf/2612.39328.pdf)

---

### 22. Ego2Dex: Learning Dexterous Manipulation through Shared Human-Robot Hand Latents
- **SOP Score:** 11
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +9 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** dexterous manipulation, manipulation, robot
- **Zotero:** 待入库
- **Abstract:** Collecting robot demonstrations for dexterous manipulation at scale is costly. Egocentric human demonstrations capture diverse hand-object interactions and provide scalable supervision for policy pretraining. However, transferring human hand-motion supervision to multiple robot hands requires an action interface that connects human poses with robot-specific control spaces.
- 📄 [arXiv](https://arxiv.org/abs/2612.39252) | 📥 [PDF](https://arxiv.org/pdf/2612.39252.pdf)

---

### 23. FastWhirl: Accelerating and Stabilizing Policy Learning for In-Hand Manipulation
- **SOP Score:** 11
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +9 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** manipulation, world model, reinforcement learning
- **Zotero:** 待入库
- **Abstract:** Dexterous in-hand manipulation policies enable robots to reorient objects without setting them down, a skill needed in everyday tasks such as flipping a pencil to use its eraser. Many existing methods rely on model-free reinforcement learning, but training a policy this way can take hours even for a single object.
- 📄 [arXiv](https://arxiv.org/abs/2612.39492) | 📥 [PDF](https://arxiv.org/pdf/2612.39492.pdf)

---

### 24. Learning to Dynamically Ground Human Demonstrations for In-Context Robot Learning
- **SOP Score:** 11
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +9 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** robot learning, manipulation, robot
- **Zotero:** 待入库
- **Abstract:** Enabling robots to acquire new skills without extensive task-specific data collection and retraining is a central goal of general-purpose robotic manipulation. In-context robot learning from a single human video offers a promising approach, but inadequate human-robot correspondences and redundant demonstration context limit its effectiveness. To address these challenges, we propose Dynamic In-Context Grounding (DIG), a framework that grounds human demonstrations in robot execution.
- 📄 [arXiv](https://arxiv.org/abs/2612.39232) | 📥 [PDF](https://arxiv.org/pdf/2612.39232.pdf)

---

### 25. MARPLE: Large Language Models Are Scalable Robot Policy Learners
- **SOP Score:** 11
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +9 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** robot policy, manipulation, robot
- **Zotero:** 待入库
- **Abstract:** Multimodal large language models (MLLMs) have shown great potential for learning robot manipulation skills directly from expert demonstrations. However, scaling this approach across embodiments presents several challenges, including heterogeneous action spaces, redundant supervision in dense trajectories, and the computational cost of autoregressive action generation. We introduce MARPLE, a unified framework for learning robot policies through next-waypoint prediction.
- 📄 [arXiv](https://arxiv.org/abs/2612.39169) | 📥 [PDF](https://arxiv.org/pdf/2612.39169.pdf)

---

### 26. MimicNow: Full-Coverage, Large-Scale Motion Tracking in Minutes via World-Model Curricula
- **SOP Score:** 11
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +9 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** humanoid, world model, robot
- **Zotero:** 待入库
- **Abstract:** We present MimicNow, a humanoid motion-tracking framework that trains in 15 minutes on one consumer GPU and tracks all 129,514 BONES-SEED clips in simulation with zero failures. While recent trackers cover most motions, full coverage remains costly: SuperMimic requires 19.6 GPU-hours for zero failures, whereas existing methods trained for 15 minutes still fail on 18 to 496 clips on average.
- 📄 [arXiv](https://arxiv.org/abs/2612.39768) | 📥 [PDF](https://arxiv.org/pdf/2612.39768.pdf)

---

### 27. RISE: Reconstructing Interactive 3D Scene from a Single Image
- **SOP Score:** 11
- **SOP 评分证据:** Venue +5 | Institution +0 | Keywords +6 | Hardware +0 | Code +0 | cs.RO +0
- **Venue:** SIGGRAPH
- **Keywords:** embodied AI, embodied
- **Zotero:** 待入库
- **Abstract:** Interactive 3D scenes serve as the foundational infrastructure for embodied AI, digital twins, and immersive metaverses. Existing methods still fail to directly reconstruct interactive scenes with part-level articulated structures for fine-grained physical interactions. The primary challenges lie in integrating fine-grained, interactable object modeling with holistic scene layouts, and in recovering detailed interactive properties from limited supervision.
- 📄 [arXiv](https://arxiv.org/abs/2612.38588) | 📥 [PDF](https://arxiv.org/pdf/2612.38588.pdf)

---

### 28. Safety and KV Compression Do Not Couple: Harmfulness-Refusal-Guided Token Deletion against Jailbreaks
- **SOP Score:** 11
- **SOP 评分证据:** Venue +5 | Institution +0 | Keywords +3 | Hardware +0 | Code +3 | cs.RO +0
- **Venue:** ICLR
- **Keywords:** manipulation
- **Zotero:** 待入库
- **Abstract:** KV-cache compression has recently been repurposed as a training-free, input-level jailbreak defense, on the assumption that attention-importance rankings (RobustKV) and key-space geometry (AnchorKV) can contribute to a safety decision. We show that safety and KV compression do not couple on the models we test.
- 📄 [arXiv](https://arxiv.org/abs/2612.37759) | 📥 [PDF](https://arxiv.org/pdf/2612.37759.pdf)

---

### 29. TacSpace: Kinematic Hand-Cloud Querying with Spatial Tactile-Geometric Fusion for Contact-Rich Dexterous Manipulation
- **SOP Score:** 11
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +9 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** dexterous manipulation, manipulation, robot
- **Zotero:** 待入库
- **Abstract:** Contact-rich dexterous manipulation requires accurate geometric alignment and fine-grained multi-finger force regulation, yet single-view 3D policies suffer from hand self-occlusion and lack direct contact feedback. Existing visual-tactile methods often omit full 3D hand morphology or pool visual and tactile features globally, failing to link fingertip forces with local object geometry. We present TacSpace, a language-conditioned, hand-anchored 3D visual-tactile policy framework.
- 📄 [arXiv](https://arxiv.org/abs/2612.39639) | 📥 [PDF](https://arxiv.org/pdf/2612.39639.pdf)

---

### 30. Transductive Generative Modeling: Learning Robot Policies that can Extend to Unseen Conditions
- **SOP Score:** 11
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +9 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** flow matching, manipulation, robot
- **Zotero:** 待入库
- **Abstract:** Conditional generative modeling enables learning multimodal robotic behaviors from demonstrations, while robust generalization to unseen conditions outside the training distribution remains a challenge. In this work, we propose Transductive Generative Modeling (TGM), an algorithm that leverages a transductive reparameterization of conditional generative models for Out-of-Support (OOS) generalization.
- 📄 [arXiv](https://arxiv.org/abs/2612.38386) | 📥 [PDF](https://arxiv.org/pdf/2612.38386.pdf)

---

### 31. WAM-Guard: Three Weak Signals Make a Stronger Failure Monitor for World Action Models
- **SOP Score:** 11
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +9 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** robot policy, manipulation, robot
- **Zotero:** 待入库
- **Abstract:** A robot that acts on its own should notice when it is about to fail. World action models are a new kind of robot policy that, along with each action, also imagines what the robot will see next and estimates how well the task is going. We ask whether these by-products can warn us of failure. Each one alone is a weak warning sign.
- 📄 [arXiv](https://arxiv.org/abs/2612.38068) | 📥 [PDF](https://arxiv.org/pdf/2612.38068.pdf)

---

### 32. JevBot: Embodied Decision Models as Efficient Robot-Use Agents
- **SOP Score:** 10
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +5 | Hardware +0 | Code +3 | cs.RO +2
- **Keywords:** reinforcement learning, robot, embodied
- **Zotero:** 待入库
- **Abstract:** Robot-use agents (RUAs) operate a robot in the way that computer-use agents operate a computer: a vision-language model observes the camera images and decides the next move. However, recent RUAs reason for thousands of tokens before every move, so a single round takes seconds even on a datacenter GPU.
- 📄 [arXiv](https://arxiv.org/abs/2612.38446) | 📥 [PDF](https://arxiv.org/pdf/2612.38446.pdf)

---

### 33. DCC-WM: Demasking Causal Construction for Image-Guided Action Planning in Medical Robotics
- **SOP Score:** 9
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +3 | Hardware +4 | Code +0 | cs.RO +2
- **Keywords:** world model
- **Zotero:** 待入库
- **Abstract:** The effect of an action on task progress depends heavily on the conditions under which it is executed. Rather than treating unfavorable conditions as fixed constraints, we propose Demasking Causal Construction (DCC), a framework that actively reshapes execution conditions through preparatory actions to unlock the causal efficacy of subsequent target actions. To plan this process, DCC employs an action-conditioned world model that forecasts complete preparation-and-execution trajectories.
- 📄 [arXiv](https://arxiv.org/abs/2612.38998) | 📥 [PDF](https://arxiv.org/pdf/2612.38998.pdf)

---

### 34. DreamTamer: From Lucky Samples to Reliable Futures in Action Conditioned World Models
- **SOP Score:** 9
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +4 | Hardware +0 | Code +3 | cs.RO +2
- **Keywords:** reinforcement learning, robot
- **Zotero:** 待入库
- **Abstract:** Action-conditioned world models (ACWMs) predict future observations from past frames and robot actions, and are increasingly used in place of real-world interaction for policy learning, planning, and evaluation. In these settings, a prediction is useful only if it faithfully reflects the consequences of the given actions.
- 📄 [arXiv](https://arxiv.org/abs/2612.39173) | 📥 [PDF](https://arxiv.org/pdf/2612.39173.pdf)

---

### 35. MARLIN-VLA: Motion-Aware Representation Learning with Intermediate-Layer Networks for Disturbed Docking
- **SOP Score:** 9
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +7 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** manipulation, VLA, robot
- **Zotero:** 待入库
- **Abstract:** Vision-language-action models show strong capabilities in manipulation tasks, but they struggle with fine manipulation when targets undergo wind disturbances. Docking manipulation is a representative and challenging task. This paper introduces MARLIN-VLA to address this challenge through two complementary mechanisms. A simulated event-like motion map injects temporal motion cues from causal RGB inputs. Intermediate hidden-layer auxiliary supervision anchors physical docking geometry.
- 📄 [arXiv](https://arxiv.org/abs/2612.39048) | 📥 [PDF](https://arxiv.org/pdf/2612.39048.pdf)

---

### 36. Memory as Program: Should Agents Run Their Experience Instead of Rereading It?
- **SOP Score:** 9
- **SOP 评分证据:** Venue +5 | Institution +0 | Keywords +1 | Hardware +0 | Code +3 | cs.RO +0
- **Venue:** ICLR
- **Keywords:** control policy
- **Zotero:** 待入库
- **Abstract:** Memory allows LLM agents to carry experience from past interactions into new situations, where earlier successes and failures can inform their decisions. Yet many systems supply retrieved memories as context, leaving their influence on action selection to the model's interpretation. Memory used this way remains advisory, suggesting what to do without explicitly determining action admissibility or candidate values.
- 📄 [arXiv](https://arxiv.org/abs/2612.38570) | 📥 [PDF](https://arxiv.org/pdf/2612.38570.pdf)

---

### 37. NUDGE: Efficient Structured Action Correction for Vision-Language-Action Models under Latency
- **SOP Score:** 9
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +4 | Hardware +0 | Code +3 | cs.RO +2
- **Keywords:** VLA, robot
- **Zotero:** 待入库
- **Abstract:** Vision-language-action models bring about inference delays that can leave commands based on earlier observations, which leads to a temporal mismatch with the current robot state. We present NUDGE, an efficient per-step action corrector that adjusts delayed VLA commands using current robot state, visual feedback, and recent action history, without any language or VLA hidden features. Rather than predicting an arbitrary action offset, it learns a bounded transform around the VLA's nominal action.
- 📄 [arXiv](https://arxiv.org/abs/2612.38437) | 📥 [PDF](https://arxiv.org/pdf/2612.38437.pdf)

---

### 38. Selection, Not Compression: Adaptive Context Management for Embodied Agents in Long-Horizon Manipulation
- **SOP Score:** 9
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +7 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** manipulation, reinforcement learning, embodied
- **Zotero:** 待入库
- **Abstract:** Embodied agents powered by foundation models have become a mainstream paradigm for generalizable robotic manipulation. However, long-horizon manipulation accumulates redundant multimodal context, causing prohibitive token costs, high latency, and degraded task performance. Existing context management methods for LLM agents rely on compression to preserve broad history for open-ended future requests.
- 📄 [arXiv](https://arxiv.org/abs/2612.39037) | 📥 [PDF](https://arxiv.org/pdf/2612.39037.pdf)

---

### 39. Spatially Grounded Affordance Conditioning for Instruction-Guided 6-DoF Grasping
- **SOP Score:** 9
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +7 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** manipulation, grasping, robot
- **Zotero:** 待入库
- **Abstract:** Instruction-guided 6-DoF grasping requires translating task-level intent into grasps that are geometrically feasible and functionally appropriate. A task instruction states what the user wants, but does not necessarily specify the functional interaction or object part that a grasp generator must realize. We study spatially grounded affordance conditioning, which resolves image-instruction evidence into a compact, action-resolvable condition before geometric realization.
- 📄 [arXiv](https://arxiv.org/abs/2612.38184) | 📥 [PDF](https://arxiv.org/pdf/2612.38184.pdf)

---

### 40. Driving-OPD: Learning Complementary Driving Experts with Reward Variance-Aware RL and On-Policy Distillation
- **SOP Score:** 8
- **SOP 评分证据:** Venue +5 | Institution +0 | Keywords +3 | Hardware +0 | Code +0 | cs.RO +0
- **Venue:** ICLR
- **Keywords:** VLA
- **Zotero:** 待入库
- **Abstract:** Reinforcement learning (RL) is increasingly adopted for post-training of Vision-Language-Action (VLA) models in end-to-end autonomous driving. However, existing approaches mainly optimize a single policy, leaving the effect of different RL treatments on driving capabilities underexplored. Under structured driving rewards, we find that GRPO's variance-dependent scaling changes the relative optimization emphasis across rollout groups.
- 📄 [arXiv](https://arxiv.org/abs/2612.38396) | 📥 [PDF](https://arxiv.org/pdf/2612.38396.pdf)

---

### 41. From Robot Data to a Lightweight Structure: Dimensioning and Optimizing a Quadruped Robot
- **SOP Score:** 8
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +6 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** quadruped, robot
- **Zotero:** 待入库
- **Abstract:** The principal dimensions of a quadruped robot are usually chosen by intuition or copied from an existing platform, and its structure is then sized by trial and error. This paper presents a design method that begins with data from existing robots and ends with an optimized structure. We compiled the dimensions of 22 quadrupeds: 12 from robot-description files and 10 from published sources. The robot-description data give design equations with prediction intervals.
- 📄 [arXiv](https://arxiv.org/abs/2612.39072) | 📥 [PDF](https://arxiv.org/pdf/2612.39072.pdf)

---

### 42. IC$^2$: Imagine-Compare-Correct Planning with World Models for Aerial Image-Goal Navigation
- **SOP Score:** 8
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +3 | Hardware +0 | Code +3 | cs.RO +2
- **Keywords:** world model
- **Zotero:** 待入库
- **Abstract:** Aerial image-goal navigation requires a drone to fly to the location where a single goal image was taken. Existing world-model-based methods imagine the future views of many candidate trajectories, score each one against the goal image, and select the best. However, this score compresses the visual discrepancy between the imagined view and the goal image into a scalar, discarding the direction in which the trajectory should be corrected.
- 📄 [arXiv](https://arxiv.org/abs/2612.38689) | 📥 [PDF](https://arxiv.org/pdf/2612.38689.pdf)

---

### 43. Not Your Average Joe: Role-Guided Robot Acclimation at Deployment
- **SOP Score:** 8
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +2 | Hardware +4 | Code +0 | cs.RO +2
- **Keywords:** robot, embodied
- **Zotero:** 待入库
- **Abstract:** Generalist robot policies transfer skills across environments, but effective deployment requires site-specific knowledge, such as where things are kept, that can only be acquired by physically exploring the site. Exploration before any task is given is typically task-agnostic and aims at coverage, which spends a limited budget on knowledge no future decision will use.
- 📄 [arXiv](https://arxiv.org/abs/2612.38641) | 📥 [PDF](https://arxiv.org/pdf/2612.38641.pdf)

---

### 44. ReTone: Adapting Joint Impedance Beneath Frozen Humanoid Motion Trackers
- **SOP Score:** 8
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +6 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** humanoid, robot
- **Zotero:** 待入库
- **Abstract:** Pretrained humanoid motion trackers run frozen on robots that drift from their training hardware, as when actuators weaken, gains are retuned, payloads change, or delay grows. A fixed gain table cannot serve them all, since weak joints and loads need a stiffer servo whereas delay requires a softer one. Held over each control period, a target or torque residual shifts only the torque offset and cannot restore the inner-loop stiffness and damping.
- 📄 [arXiv](https://arxiv.org/abs/2612.38709) | 📥 [PDF](https://arxiv.org/pdf/2612.38709.pdf)

---

### 45. ReTranDrive: A Reinforced Transition-Aware Framework for Vision-Language-Action Autonomous Driving
- **SOP Score:** 8
- **SOP 评分证据:** Venue +5 | Institution +0 | Keywords +0 | Hardware +0 | Code +3 | cs.RO +0
- **Venue:** ICLR
- **Zotero:** 待入库
- **Abstract:** Autonomous driving policies are commonly optimized by evaluating the quality of each predicted plan in isolation, despite being executed through continuous replanning. This formulation overlooks a distinct aspect of sequential decision-making: the quality of transitions between consecutive plans. As a result, a planner can produce individually high-quality trajectories while exhibiting unstable behavior over time, repeatedly altering its intended motion without a corresponding change in the scen...
- 📄 [arXiv](https://arxiv.org/abs/2612.38559) | 📥 [PDF](https://arxiv.org/pdf/2612.38559.pdf)

---

### 46. Towards Generalist 6-DoF Grasp Quality Estimation via Equivariant Heterogeneous Graph Networks
- **SOP Score:** 8
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +3 | Hardware +0 | Code +3 | cs.RO +2
- **Keywords:** grasping
- **Zotero:** 待入库
- **Abstract:** 6-DoF grasping in clutter requires both pose generation and quality estimation. Modern detectors achieve strong pose generation, yet inaccurate quality estimation remains the primary bottleneck to reliable execution. While post-hoc re-ranking alleviates this bottleneck, existing methods rely on detector-specific pose distributions, which limits generalization. We develop GENRE, an efficient, scalable multi-detector training and benchmarking framework.
- 📄 [arXiv](https://arxiv.org/abs/2612.38039) | 📥 [PDF](https://arxiv.org/pdf/2612.38039.pdf)

---

## 👀 SOP 关注论文 (5–7.99 分)

- **SPM-Nav: Persistent Space--Portal Memory for Zero-Shot Object Navigation** (SOP: 7) [Link](https://arxiv.org/abs/2612.39390)
- **Code of Conduct: Code-Only Policies for Embodied Urban Navigation** (SOP: 6) [Link](https://arxiv.org/abs/2612.38342)
- **CrossFunGrasp: Cross-Embodiment Functional Grasp Synthesis via Coordinated Optimization of Functional Contacts and Grasp Stability** (SOP: 6) [Link](https://arxiv.org/abs/2612.38805)
- **Exo-UMI: An In-the-Wild Robot Teaching System with Exoskeleton Tracking and the Action-Conditioned Tactile Expert** (SOP: 6) [Link](https://arxiv.org/abs/2612.38187)
- **Exploiting Continuous and Morphological Symmetries for Learning Quadrotor Dynamics** (SOP: 6) [Link](https://arxiv.org/abs/2612.39153)
- **IFRoboEval: Compositional Evaluation of Fine-Grained Instruction Following in Robotic Manipulation** (SOP: 6) [Link](https://arxiv.org/abs/2612.38776)
- **LLaVA-OneVision-2.5: Towards Codec-Native Full-Frame-Rate Streaming Intelligence** (SOP: 6) [Link](https://arxiv.org/abs/2612.38897)
- **Re3D: Towards Agentic Spatial Reasoning via Recursive 3D-Guided Evolution from Videos** (SOP: 6) [Link](https://arxiv.org/abs/2612.39166)
- **RoboChief: A Highly Dynamic Holonomic Robot Platform for Logistics and Multi-Robot Research** (SOP: 6) [Link](https://arxiv.org/abs/2612.38854)
- **Upside-Down Craters and Inverted Mountains: A Light-from-Above Prior in Monocular Depth Foundation Models** (SOP: 6) [Link](https://arxiv.org/abs/2612.39485)
- **WorldRUA: Zero-Shot Robot-Use Agents with a Built-in World Model** (SOP: 6) [Link](https://arxiv.org/abs/2612.38306)
- **4D Radar Scan-to-Scan Registration using Doppler Translation Fusion** (SOP: 5) [Link](https://arxiv.org/abs/2612.38055)
- **AnticipSteer: Closed-Loop Anticipatory Steering of Motion Diffusion in Real Crowds** (SOP: 5) [Link](https://arxiv.org/abs/2612.38400)
- **Deep Reinforcement Learning for Planetary Exploration: Deploying IoT Networks During Descent to Titan** (SOP: 5) [Link](https://arxiv.org/abs/2612.37969)
- **Generative Co-Design for Soft-Body Locomotion** (SOP: 5) [Link](https://arxiv.org/abs/2612.38439)
- **HIVE: History-Initialized Visuomotor Evolution with a Compact Visual Bottleneck for Robotic Manipulation** (SOP: 5) [Link](https://arxiv.org/abs/2612.38369)
- **Propose, then Execute: A Fine-Tuned VLM Navigator with a Lattice Map Executor for Human-Aware VLN** (SOP: 5) [Link](https://arxiv.org/abs/2612.38127)
- **RoboWeave: A Probabilistic Neural Skill Graph for Continual Decoupled Manipulation** (SOP: 5) [Link](https://arxiv.org/abs/2612.38929)
- **Task and Motion Planning on Scene Graphs for Long-Horizon Object Rearrangement** (SOP: 5) [Link](https://arxiv.org/abs/2612.38731)
- **Trust Region Q-Adjoint Matching on Product Manifolds for Genarative Reinforcement Learning** (SOP: 5) [Link](https://arxiv.org/abs/2612.38580)
- **VALID: Validation Aware Leaf Influence-weighted Data Mixing for Physical AI Fine-tuning** (SOP: 5) [Link](https://arxiv.org/abs/2612.38122)

## 📊 今日统计
- 评分机制: `paper-evaluation-sop-v1`
- 总抓取: 600 篇 | 精选: 46 篇 | 关注: 21 篇 | 过滤: 533 篇
