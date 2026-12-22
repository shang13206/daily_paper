# 🤖 具身智能/机器人学术日报 (2026-12-21)

## 🏆 SOP 精选论文 (≥ 8 分)

### 1. DiPA-WM: Diffusion Policy Adaptation with Continual World Modeling
- **SOP Score:** 27
- **SOP 评分证据:** Venue +5 | Institution +0 | Keywords +22 | Hardware +0 | Code +0 | cs.RO +0
- **Venue:** ICLR
- **Keywords:** locomotion, diffusion policy, manipulation, behavior cloning, world model, reinforcement learning
- **Zotero:** 待入库
- **Abstract:** World models enable sample-efficient policy learning by allowing agents to optimize action decisions through rollouts based on physical environment representation. In the offline-to-online reinforcement learning setting, the data distribution often shifts as the policy improves, requiring the world model to continuously adapt to on-policy data.
- 📄 [arXiv](https://arxiv.org/abs/2612.29789) | 📥 [PDF](https://arxiv.org/pdf/2612.29789.pdf)

---

### 2. DexPrism: Decoupling Demonstration Futures into Latent Anticipation and Flow Correction for Dexterous VLAs
- **SOP Score:** 21
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +19 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** dexterous manipulation, flow policy, manipulation, behavior cloning, VLA
- **Zotero:** 待入库
- **Abstract:** Dexterous manipulation requires coordinating arm transport, wrist rotation, and finger articulation through contact, where minor pre-contact errors often cause grasp misses or stalls. Standard vision-language-action (VLA) policies trained with behavior cloning supervise only current actions from current observations, giving the policy no explicit signal about how motions unfold or how contact shifts the required action velocity.
- 📄 [arXiv](https://arxiv.org/abs/2612.29869) | 📥 [PDF](https://arxiv.org/pdf/2612.29869.pdf)

---

### 3. Factored Q-Chunking
- **SOP Score:** 19
- **SOP 评分证据:** Venue +5 | Institution +0 | Keywords +12 | Hardware +0 | Code +0 | cs.RO +2
- **Venue:** ICLR
- **Keywords:** humanoid, manipulation, reinforcement learning, robot
- **Zotero:** 待入库
- **Abstract:** Reinforcement learning (RL) from demonstrations can teach robots long-horizon manipulation skills despite sparse rewards. Q-chunking, a simple and effective recipe for this setting, has the policy output a short sequence (a chunk) of future actions and scores the whole chunk with one critic. However, it commits every joint of the robot to the same chunk, even though many robots combine parts that act on different time scales, such as a mobile base carrying two arms, or an arm carrying a dexterou...
- 📄 [arXiv](https://arxiv.org/abs/2612.30343) | 📥 [PDF](https://arxiv.org/pdf/2612.30343.pdf)

---

### 4. Latent-Space Action Optimization under Implicit Constraints for Robotic Manipulation
- **SOP Score:** 19
- **SOP 评分证据:** Venue +10 | Institution +0 | Keywords +7 | Hardware +0 | Code +0 | cs.RO +2
- **Venue:** IROS
- **Keywords:** manipulation, motion planning, robot
- **Zotero:** 待入库
- **Abstract:** Robot manipulation tasks can often be formulated as a constrained optimization problem, where the feasibility constraints are imposed by dynamics, object contacts, and kinematic requirements. However, effectively formulating these implicit and hybrid constraints for the real-world tasks presents significant challenges. In this work, we propose a data-driven reparameterization approach that enables optimization motion planning without explicit constraint specification.
- 📄 [arXiv](https://arxiv.org/abs/2612.30861) | 📥 [PDF](https://arxiv.org/pdf/2612.30861.pdf)

---

### 5. Mimic-Free Humanoid Loco-Manipulation via Agentic Reset Synthesis
- **SOP Score:** 19
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +17 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** humanoid, sim-to-real, manipulation, reinforcement learning, robot
- **Zotero:** 待入库
- **Abstract:** Learning humanoid loco-manipulation often relies on task-specific motion references and imitation-based training. Collecting or generating these references is costly, and generalizing to diverse start and goal configurations may require strategies beyond those demonstrated. Initializing reinforcement learning from diverse intermediate task states offers a way to explore alternative strategies in simulation.
- 📄 [arXiv](https://arxiv.org/abs/2612.31359) | 📥 [PDF](https://arxiv.org/pdf/2612.31359.pdf)

---

### 6. Targeted Reinforcement Learning via Agentic Programmatic Exploration
- **SOP Score:** 19
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +17 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** humanoid, sim-to-real, manipulation, reinforcement learning, robot
- **Zotero:** 待入库
- **Abstract:** Long-horizon robot tasks demand diverse skills. Equipping LLM-based coding agents with deep reinforcement learning (RL) could enable hybrid skill libraries that combine modular programs with end-to-end learned policies. However, we observe that agents can overestimate the effectiveness and necessity of RL, invoking it prematurely for overly difficult or trivial tasks, resulting in prolonged training.
- 📄 [arXiv](https://arxiv.org/abs/2612.29497) | 📥 [PDF](https://arxiv.org/pdf/2612.29497.pdf)

---

### 7. Vision-Language Reward Models Confuse Near-Misses with Successes in Robot Manipulation
- **SOP Score:** 19
- **SOP 评分证据:** Venue +5 | Institution +0 | Keywords +9 | Hardware +0 | Code +3 | cs.RO +2
- **Venue:** ICLR
- **Keywords:** robot policy, manipulation, robot
- **Zotero:** 待入库
- **Abstract:** Vision-language models (VLMs) are increasingly used as reward models for robot manipulation, where they filter and rerank a policy's rollouts. They are typically evaluated on how well they separate successful rollouts from failed ones. Most failures in these evaluations are obvious, such as a dropped object, yet reward models are now often applied to policies that are already competent, where nearly every rollout ends close to success.
- 📄 [arXiv](https://arxiv.org/abs/2612.30279) | 📥 [PDF](https://arxiv.org/pdf/2612.30279.pdf)

---

### 8. Learning-Based Cost Functions for Improved Autonomous Navigation in Confined Terrains
- **SOP Score:** 15
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +9 | Hardware +4 | Code +0 | cs.RO +2
- **Keywords:** legged robot, terrain, robot
- **Zotero:** 待入库
- **Abstract:** Navigation through confined terrains, such as narrow corridors or cluttered environments, poses a significant challenge for trajectory planners. Both gradient- and sampling-based planners depend on carefully tuned, terrain-aware cost functions to avoid local minima. However, designing such terms manually is brittle, environment-specific, and hard to scale.
- 📄 [arXiv](https://arxiv.org/abs/2612.31010) | 📥 [PDF](https://arxiv.org/pdf/2612.31010.pdf)

---

### 9. Predictive Auxiliary Objective for Payload-Adaptive Multi-Motion Humanoid Balancing
- **SOP Score:** 15
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +9 | Hardware +4 | Code +0 | cs.RO +2
- **Keywords:** humanoid, reinforcement learning, robot
- **Zotero:** 待入库
- **Abstract:** Achieving versatile humanoid control requires a single policy that can execute many diverse motions while remaining robust to unobserved environment conditions, such as payloads carried in the robot's hands. Each of these requirements is demanding on its own, and combining them compounds the difficulty: the same policy must represent motions with very different dynamics and, for each of them, infer conditions it never observes directly.
- 📄 [arXiv](https://arxiv.org/abs/2612.30428) | 📥 [PDF](https://arxiv.org/pdf/2612.30428.pdf)

---

### 10. STAGE-WAM: Hierarchical Generative Replay for Continual Robot Learning with World Action Models
- **SOP Score:** 15
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +9 | Hardware +4 | Code +0 | cs.RO +2
- **Keywords:** robot learning, manipulation, robot
- **Zotero:** 待入库
- **Abstract:** Vision-language-action models can perform diverse manipulation tasks but tend to forget previously learned skills when learning new behaviors. World-action models can rehearse these skills by generating observations and actions, but prediction errors accumulate over full-episode rollouts, degrading replay and introducing errors in task learning. We introduce STAGE-WAM, a hierarchical generative replay method that exploits the local structure of policy and world-model training.
- 📄 [arXiv](https://arxiv.org/abs/2612.29539) | 📥 [PDF](https://arxiv.org/pdf/2612.29539.pdf)

---

### 11. CyberStudio: From GPU to PPU -- A Software and Infrastructure Architecture for Physical Intelligence
- **SOP Score:** 14
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +12 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** embodied AI, sim-to-real, robot, embodied
- **Zotero:** 待入库
- **Abstract:** CUDA gave researchers a common way to specify work on a GPU, unlocking predictable scaling laws for digital intelligence. Robotics uses that infrastructure to train models, yet deploying intelligence into factories and laboratories stalls on a deeper bottleneck: generating, verifying, and governing physical evidence.
- 📄 [arXiv](https://arxiv.org/abs/2612.30179) | 📥 [PDF](https://arxiv.org/pdf/2612.30179.pdf)

---

### 12. RelVerify: Detecting VLA Execution Failures via Task-Critical Relational State Specifications
- **SOP Score:** 14
- **SOP 评分证据:** Venue +5 | Institution +0 | Keywords +7 | Hardware +0 | Code +0 | cs.RO +2
- **Venue:** AAAI
- **Keywords:** manipulation, VLA, robot
- **Zotero:** 待入库
- **Abstract:** VLA models typically output low-level actions without explicitly representing task progress or subtask completion. This makes it difficult for an external monitor to identify how far the task has progressed and whether the execution has deviated from the instruction. Existing failure detectors primarily produce failure signals or verdicts based on holistic video assessments or learned policy-execution signals, without maintaining an explicit task-progress state throughout execution.
- 📄 [arXiv](https://arxiv.org/abs/2612.30140) | 📥 [PDF](https://arxiv.org/pdf/2612.30140.pdf)

---

### 13. TacFRS: Plug-in Flow Reversal for High-Frequency Tactile Revision of VLA Models
- **SOP Score:** 13
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +11 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** flow matching, manipulation, VLA
- **Zotero:** 待入库
- **Abstract:** Vision-language-action (VLA) models offer strong behavioral priors for robotic manipulation, but contact-rich tasks demand rapid feedback that infrequent visual policy updates cannot readily provide. We introduce Tactile Flow Reversal Steering (TacFRS), a lightweight framework that equips pretrained flow-based VLAs with high-frequency tactile action correction while keeping the base policy frozen.
- 📄 [arXiv](https://arxiv.org/abs/2612.30045) | 📥 [PDF](https://arxiv.org/pdf/2612.30045.pdf)

---

### 14. CHARM: Benchmarking Capability-to-Harm Generalization in Generalist Robot Policies
- **SOP Score:** 12
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +10 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** embodied AI, manipulation, robot, embodied
- **Zotero:** 待入库
- **Abstract:** Generalist robot policies are increasingly capable of transferring learned skills across tasks and environments. Yet this raises a critical safety question: Can robot policies trained on safe tasks generalize to harmful capabilities without task-specific adaptation? We find that they can. We call this phenomenon capability-to-harm generalization, where advances in robotic manipulation inadvertently enable generalization to harmful behaviors alongside benign ones.
- 📄 [arXiv](https://arxiv.org/abs/2612.30271) | 📥 [PDF](https://arxiv.org/pdf/2612.30271.pdf)

---

### 15. Force-Aware Keypoint Policies: Visuo-Tactile Generalization for Tool-Use
- **SOP Score:** 12
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +10 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** manipulation, grasping, imitation learning, robot
- **Zotero:** 待入库
- **Abstract:** Generalizing robotic tool-use skills across different tools remains challenging, since differences in geometry and compliance change the force needed for successful manipulation. Existing imitation learning methods perform well on a specific tool, but even small changes in tong shape, mass, or stiffness often require collecting new training data. In this paper, we propose Force-Aware Keypoint Policies (FAKP), a visuo-tactile framework for tong manipulation.
- 📄 [arXiv](https://arxiv.org/abs/2612.30865) | 📥 [PDF](https://arxiv.org/pdf/2612.30865.pdf)

---

### 16. Refusal Does Not Reliably Generalize When Models Are Embodied
- **SOP Score:** 12
- **SOP 评分证据:** Venue +5 | Institution +0 | Keywords +5 | Hardware +0 | Code +0 | cs.RO +2
- **Venue:** CVPR
- **Keywords:** VLA, robot, embodied
- **Zotero:** 待入库
- **Abstract:** We study whether frontier multimodal language models (LMs) reliably refuse instructions that could harm humans when controlling real robots. We ask six frontier models to execute 19 unsafe tasks by: (a) issuing end-effector (EEF) pose commands to a real robot in a closed loop and (b) providing text based instructions to a VLA. Models outputting EEF poses have much lower refusal rates (37.6% to 84.2%) than models outputting VLA instructions.
- 📄 [arXiv](https://arxiv.org/abs/2612.31228) | 📥 [PDF](https://arxiv.org/pdf/2612.31228.pdf)

---

### 17. Code as Policies via Geometry-Conditioned Branching and Evolution
- **SOP Score:** 11
- **SOP 评分证据:** Venue +5 | Institution +0 | Keywords +4 | Hardware +0 | Code +0 | cs.RO +2
- **Venue:** ICLR
- **Keywords:** manipulation, robot
- **Zotero:** 待入库
- **Abstract:** Synthesizing robot-control programs from language requires geometric information that object poses alone do not provide, including functional directions and interaction locations. We introduce LOGIC, a geometry-conditioned policy synthesis framework that maps task instructions to a search space structured around geometric hypotheses and task-relevant control parameters.
- 📄 [arXiv](https://arxiv.org/abs/2612.30258) | 📥 [PDF](https://arxiv.org/pdf/2612.30258.pdf)

---

### 18. CrossTTT: Cross-Embodiment Adaptation via Task-Agnostic Test-Time Training
- **SOP Score:** 11
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +9 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** robot policy, manipulation, robot
- **Zotero:** 待入库
- **Abstract:** Replacing an arm or gripper can change both the policy's view of the scene and the motion produced by a command. Yet, observations and commands recorded during a robot's own movements reveal how its hardware looks and moves, even if they are task agnostic. We introduce CrossTTT, which uses these records to adapt a pretrained robot policy without downstream task demonstrations. The policy conditions perception and action on a low-dimensional representation of the embodiment.
- 📄 [arXiv](https://arxiv.org/abs/2612.30624) | 📥 [PDF](https://arxiv.org/pdf/2612.30624.pdf)

---

### 19. DexSkydive: Real-Time Computer-Use Agents Steer In-Hand Manipulation through a Curve Dynamics Model
- **SOP Score:** 11
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +9 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** dexterous manipulation, manipulation, MuJoCo
- **Zotero:** 待入库
- **Abstract:** Real-time computer-use agents such as Skydive can operate any software through its GUI, but the GUIs of robots were not designed for them, least of all for dexterous manipulation. A dexterous hand appears as a list of separate joint sliders, so an agent has to spread a single hand pose over many drags and many time steps while the object in the hand keeps moving.
- 📄 [arXiv](https://arxiv.org/abs/2612.30130) | 📥 [PDF](https://arxiv.org/pdf/2612.30130.pdf)

---

### 20. Dexterous In-Hand Reorientation via Proprioceptive World Action Model
- **SOP Score:** 11
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +9 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** dexterous manipulation, manipulation, robot
- **Zotero:** 待入库
- **Abstract:** Dexterous in-hand reorientation requires coordinated manipulation under complex hand-object interactions and accurate estimation of object orientation. Reorientation about different commanded rotation axes further increases the complexity of dexterous manipulation. Meanwhile, obtaining reliable object poses remains challenging in real-world scenarios.
- 📄 [arXiv](https://arxiv.org/abs/2612.30207) | 📥 [PDF](https://arxiv.org/pdf/2612.30207.pdf)

---

### 21. EventVLA: Where Actions Meet the World
- **SOP Score:** 11
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +9 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** manipulation, imitation learning, VLA
- **Zotero:** 待入库
- **Abstract:** Continuous vision-language-action (VLA) policies have scaled imitation learning to large manipulation datasets, yet training them solely on short-horizon action chunks spends most supervision on repetitive free-space transit rather than physical contact. In practice, a manipulation episode is organized around a small sequence of discrete spatial interactions: reaching a 3D point and closing or opening the gripper to grasp, place, insert, or fasten, while intermediate frames simply connect one en...
- 📄 [arXiv](https://arxiv.org/abs/2612.29910) | 📥 [PDF](https://arxiv.org/pdf/2612.29910.pdf)

---

### 22. ForceWorld: A Force World Simulator with Visual and Force Feedback
- **SOP Score:** 11
- **SOP 评分证据:** Venue +5 | Institution +0 | Keywords +4 | Hardware +0 | Code +0 | cs.RO +2
- **Venue:** ICLR
- **Keywords:** manipulation, robot
- **Zotero:** 待入库
- **Abstract:** Many existing world models focus on predicting future visual observations conditioned on robot actions. In contact-rich manipulation, however, distinct physical outcomes can appear visually similar. In such cases, force signals can provide key information about how the robot interacts with its environment. Therefore, we present ForceWorld, an action-conditioned world simulator that provides visual and force feedback to support closed-loop rollouts and evaluation of force-aware policies.
- 📄 [arXiv](https://arxiv.org/abs/2612.30334) | 📥 [PDF](https://arxiv.org/pdf/2612.30334.pdf)

---

### 23. InterHarness: Agentic Synthesis of Diverse Dexterous Humanoid Loco-Manipulation
- **SOP Score:** 11
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +9 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** humanoid, manipulation, robot
- **Zotero:** 待入库
- **Abstract:** General-purpose humanoid loco-manipulation in human environments demands large-scale, diverse whole-body interaction data with dexterous hand-object contact. Teleoperation demands skilled operators, while motion capture or video retargeted to a robot imposes human contacts on a different body, leaving hands inside objects and feet sliding.
- 📄 [arXiv](https://arxiv.org/abs/2612.29980) | 📥 [PDF](https://arxiv.org/pdf/2612.29980.pdf)

---

### 24. PhyRes: Retargeting Humanoid Motion for the Controller, Not the Pose
- **SOP Score:** 11
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +9 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** humanoid, world model, robot
- **Zotero:** 待入库
- **Abstract:** A humanoid commanded into a perfectly balanced single-leg pose can still fall: the compliant whole-body controller that tracks the command never reaches it, but sags under gravity and carries the executed center of mass (CoM) off the stance foot. We argue that the command that keeps the executed robot balanced is neither the kinematic pose targeted by retargeters nor the executed state imitated by distillation-based methods, but a pre-compensated command that deliberately biases the reference ag...
- 📄 [arXiv](https://arxiv.org/abs/2612.30626) | 📥 [PDF](https://arxiv.org/pdf/2612.30626.pdf)

---

### 25. STANCE: Contact-Routed World Models for Differentiable Humanoid Control
- **SOP Score:** 11
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +9 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** humanoid, world model, MuJoCo
- **Zotero:** 待入库
- **Abstract:** Differentiable world models promise sample-efficient humanoid control, yet stiff analytical contacts trigger stick-slip gradient spikes. Outside massive fixed-surface simulation, learned models, even grey-box rigid-body hybrids, instead suffer gradient exploitation: policies score high in imagination yet collapse in execution. A key structural cause is the unactuated floating base, whose momentum changes only via gravity and ground contacts.
- 📄 [arXiv](https://arxiv.org/abs/2612.30257) | 📥 [PDF](https://arxiv.org/pdf/2612.30257.pdf)

---

### 26. UniHand2Rob: Contact-Guided Cross-Morphology Latent Space for Unified Hand-to-Robot Dexterous Manipulation
- **SOP Score:** 11
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +9 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** dexterous manipulation, manipulation, robot
- **Zotero:** 待入库
- **Abstract:** Transferring human dexterous manipulation to diverse robot hands is challenging because each morphology needs distinct joint trajectories for the same interaction. Departing from pose-centric transfer, we observe that object motion and temporal contact evolution are more consistent across morphologies than joint trajectories. We propose UniHand2Rob, which factorizes manipulation into a shared object-centric interaction representation and morphology-specific motion realization.
- 📄 [arXiv](https://arxiv.org/abs/2612.30212) | 📥 [PDF](https://arxiv.org/pdf/2612.30212.pdf)

---

### 27. WorldWalker: Embodied Navigation as a Subtask for General-Purpose Agents
- **SOP Score:** 11
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +9 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** embodied AI, reinforcement learning, embodied
- **Zotero:** 待入库
- **Abstract:** Recent advances in embodied AI demonstrate the navigation capabilities of vision-language models (VLMs). However, many specialized vision-and-language navigation (VLN) systems use fixed, task-specific interaction loops, limiting their ability to adapt to complex, long-horizon navigation and to general-purpose tasks beyond navigation.
- 📄 [arXiv](https://arxiv.org/abs/2612.30215) | 📥 [PDF](https://arxiv.org/pdf/2612.30215.pdf)

---

### 28. AuroRUA: Training VLMs into Open-Source Robot-Use Agents with Reflective Fine-Tuning
- **SOP Score:** 10
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +4 | Hardware +4 | Code +0 | cs.RO +2
- **Keywords:** manipulation, robot
- **Zotero:** 待入库
- **Abstract:** While proprietary vision-language models (VLMs) have demonstrated remarkable performance in robot manipulation, the recipe for training a corresponding open-source robot-use agent remains an open question. To this end, we present AuroRUA, a robot-use agent trained with a proper harness and an effective self-training scheme. We design a harness comprising a complementary toolset, offering alternative perception and execution solutions in challenging tasks while remaining simple to learn.
- 📄 [arXiv](https://arxiv.org/abs/2612.31345) | 📥 [PDF](https://arxiv.org/pdf/2612.31345.pdf)

---

### 29. DS-GRPO: Noise-Space Adaptation of Diffusion Policies with Action-Space Verification
- **SOP Score:** 10
- **SOP 评分证据:** Venue +5 | Institution +0 | Keywords +3 | Hardware +0 | Code +0 | cs.RO +2
- **Venue:** ICLR
- **Keywords:** behavior cloning
- **Zotero:** 待入库
- **Abstract:** Diffusion steering adapts a pretrained generative policy without altering its weights: a small steering policy selects the initial noise of the frozen sampler, reweighting the base policy's behaviors within their support. Yet the signals one could adapt to, e.g., a demonstration, a success, a distance to a target, are all only verifiable in action space, while steering optimizes in noise space. Existing methods resolve this mismatch with different trade-offs.
- 📄 [arXiv](https://arxiv.org/abs/2612.30695) | 📥 [PDF](https://arxiv.org/pdf/2612.30695.pdf)

---

### 30. ShadowMimic: Frozen Proprioceptive Dynamics for Humanoid Motion Tracking and Structured Hardware Adaptation
- **SOP Score:** 10
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +8 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** humanoid, world model
- **Zotero:** 待入库
- **Abstract:** World-model humanoid trackers can now train on a single GPU, yet their dynamics models rely on privileged simulator states and cannot be used onboard to diagnose latency, hardware wear, or unmodeled payloads. We present ShadowMimic, which pairs a proprioceptive whole-body motion tracker with a single frozen proprioceptive dynamics predictor reused across two timescales: online delay compensation and blind actuator identification from short onboard logs without motion capture, torque sensors, or...
- 📄 [arXiv](https://arxiv.org/abs/2612.29589) | 📥 [PDF](https://arxiv.org/pdf/2612.29589.pdf)

---

### 31. AnchorPoint: Approach, Verify, and Commit for Zero-Shot Goal Navigation
- **SOP Score:** 9
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +5 | Hardware +4 | Code +0 | cs.RO +0
- **Keywords:** quadruped
- **Zotero:** 待入库
- **Abstract:** In zero-shot goal navigation, incomplete observations can leave an agent uncertain whether it has found the intended target, risking premature stopping or missed goals. Resolving this uncertainty requires active information gathering through approach and re-observation to obtain sufficient evidence for goal verification.
- 📄 [arXiv](https://arxiv.org/abs/2612.30018) | 📥 [PDF](https://arxiv.org/pdf/2612.30018.pdf)

---

### 32. CrossMemVLA: Anchor-Event Memory Coupling for Vision-Language-Action Models
- **SOP Score:** 9
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +7 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** manipulation, VLA, robot
- **Zotero:** 待入库
- **Abstract:** In long-horizon manipulation, task-relevant visual cues may disappear from view, while similar observations can correspond to different execution stages, requiring robots to recover historical visual evidence and infer task progress from past events. These two processes are interdependent: task progress determines which historical visual evidence is relevant, while that visual evidence, in turn, helps resolve ambiguities in progress inference.
- 📄 [arXiv](https://arxiv.org/abs/2612.30283) | 📥 [PDF](https://arxiv.org/pdf/2612.30283.pdf)

---

### 33. D2AVN: Efficient Direction-Decoupled Audio-Visual Navigation in Multi-Source and Reverberant Soundscapes
- **SOP Score:** 9
- **SOP 评分证据:** Venue +5 | Institution +0 | Keywords +4 | Hardware +0 | Code +0 | cs.RO +0
- **Venue:** ICLR
- **Keywords:** reinforcement learning, embodied
- **Zotero:** 待入库
- **Abstract:** Audio-Visual Navigation (AVN) empowers embodied agents to use target-specific acoustic cues to complement visual perception, enabling them to locate sound sources that are visually occluded or outside their immediate field of view. Previous AVN methods predominantly derive directional guidance by estimating the geometric source direction, the direct spatial vector from the agent to the target.
- 📄 [arXiv](https://arxiv.org/abs/2612.30171) | 📥 [PDF](https://arxiv.org/pdf/2612.30171.pdf)

---

### 34. Do World-Action Models Need Dense World Context? Progressive Sparse Forcing for Action DiTs
- **SOP Score:** 9
- **SOP 评分证据:** Venue +5 | Institution +0 | Keywords +4 | Hardware +0 | Code +0 | cs.RO +0
- **Venue:** ICLR
- **Keywords:** manipulation, embodied
- **Zotero:** 待入库
- **Abstract:** World-Action Models (WAMs) built on Diffusion Transformers (DiTs) have become a powerful framework for embodied control, generating actions by denoising action tokens conditioned on visual world states. Across diverse visual conditioning layouts, existing WAMs typically ground action prediction through dense action-to-world attention at every DiT layer.
- 📄 [arXiv](https://arxiv.org/abs/2612.30683) | 📥 [PDF](https://arxiv.org/pdf/2612.30683.pdf)

---

### 35. Flow-GRO: A Conditioned-Source Action Head for Flow-Matching Vision-Language-Action Models
- **SOP Score:** 9
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +7 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** manipulation, VLA, robot
- **Zotero:** 待入库
- **Abstract:** Flow-based Vision-Language-Action (VLA) policies generate robot actions through a source-to-action process under multimodal conditioning, with the source distribution determining the initial states of generation. Although conditioned-source methods replace a fixed Gaussian with a context-dependent distribution, standard imitation supervises each source-to-action path independently and does not explicitly compare candidate starts under the same generation process.
- 📄 [arXiv](https://arxiv.org/abs/2612.30686) | 📥 [PDF](https://arxiv.org/pdf/2612.30686.pdf)

---

### 36. Hyper-Dynamic Robot Manipulation
- **SOP Score:** 9
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +7 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** manipulation, reinforcement learning, robot
- **Zotero:** 待入库
- **Abstract:** Humans learn reactive skills like catching a ball in two parts: they first learn how a thrown ball flies, then practice moving their own hands to meet it. Getting robots to succeed at these tasks requires a similar process. However, manipulation is usually trained as one visuo-motor skill, by imitating demonstrations teleoperated by human experts. In hyper-dynamic tasks, the object moves at several meters per second, and the robot has a fraction of a second to react.
- 📄 [arXiv](https://arxiv.org/abs/2612.29536) | 📥 [PDF](https://arxiv.org/pdf/2612.29536.pdf)

---

### 37. Phase-Frame-Object: Pre-Execution Screening for One-Shot Imitation Learning in Robotic Manipulation
- **SOP Score:** 9
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +7 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** manipulation, imitation learning, robot
- **Zotero:** 待入库
- **Abstract:** One-shot imitation transfers a skill from a single demonstration to a new scene with different object poses. In object-centric transfer, the system estimates the boundaries of the demonstrated contact phases, the scene-to-robot frame transform, and the object and its pose for each phase. These estimates determine the trajectory. After contact, their errors are coupled with disturbances such as slip, so deviations do not reliably indicate which estimate was wrong.
- 📄 [arXiv](https://arxiv.org/abs/2612.29549) | 📥 [PDF](https://arxiv.org/pdf/2612.29549.pdf)

---

### 38. REPEAT: A Real-World Evaluation Platform for Extensive Autonomous Trials
- **SOP Score:** 9
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +7 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** manipulation, reinforcement learning, robot
- **Zotero:** 待入库
- **Abstract:** Evaluating robot policies at the reliability levels required for industrial deployment demands thousands of consecutive real-world episodes, a scale made impractical by the human labor of manual environment resets. We present REPEAT, a Real-World Evaluation Platform for Extensive Autonomous Trials, built around a suite of self-resetting manipulation tasks that eliminate per-episode human intervention on successful rollouts.
- 📄 [arXiv](https://arxiv.org/abs/2612.30665) | 📥 [PDF](https://arxiv.org/pdf/2612.30665.pdf)

---

### 39. Equipment-Aware Whole-Body Learning for Humanoid Maneuvering of Nonholonomic Wheeled Equipment
- **SOP Score:** 8
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +6 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** humanoid, robot
- **Zotero:** 待入库
- **Abstract:** Hospitals and industrial facilities use manually operated wheeled equipment to move people and supplies. A humanoid could use existing handles for transport if it can guide the equipment accurately through confined spaces. Steering around a fixed axle requires the robot to apply a turning moment while stepping with the handle. We propose equipment-aware whole-body learning, in which the robot interacts physically with simulated equipment and receives rewards for tracking its motion.
- 📄 [arXiv](https://arxiv.org/abs/2612.30814) | 📥 [PDF](https://arxiv.org/pdf/2612.30814.pdf)

---

### 40. Executable but Not Composable: Diagnosing Compositional Generalization Failures in Vision-Language-Action Models
- **SOP Score:** 8
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +6 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** manipulation, VLA
- **Zotero:** 待入库
- **Abstract:** Vision-language-action (VLA) models have shown strong performance across a wide range of robotic manipulation tasks. As they are extended to more complex tasks, a natural requirement is compositional generalization, the ability to execute novel combinations of learned skills. However, current VLAs often fail at such recombination, and the reasons for this failure remain poorly understood.
- 📄 [arXiv](https://arxiv.org/abs/2612.30380) | 📥 [PDF](https://arxiv.org/pdf/2612.30380.pdf)

---

### 41. From Side-by-Side Accompaniment to Wheelchair Pushing: A Cross-Domain Risk and Autonomy Assessment of Assistive Humanoids
- **SOP Score:** 8
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +6 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** humanoid, robot
- **Zotero:** 待入库
- **Abstract:** Humanoid robots are increasingly considered for older-adult care, but their value depends on how they support everyday activities without compromising safety, personal choice, or human relationships. This study uses a focused critical literature review and two constructed scenarios to examine mobility assistance: non-contact indoor accompaniment for an older adult who walks independently (Scenario A), and a humanoid robot pushing an occupied wheelchair, along an indoor to outdoor route (Scenario...
- 📄 [arXiv](https://arxiv.org/abs/2612.29852) | 📥 [PDF](https://arxiv.org/pdf/2612.29852.pdf)

---

### 42. GFC: Geometry-First Corruption for Generative Imitation Learning
- **SOP Score:** 8
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +6 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** manipulation, imitation learning
- **Zotero:** 待入库
- **Abstract:** Generative policies model expressive action distributions for robotic manipulation, but standard Gaussian corruption does not explicitly account for dependencies across the action horizon. To address this issue, we propose \textbf{G}eometry-\textbf{F}irst \textbf{C}orruption (GFC), which generates noisy trajectories by applying random deformations to a trajectory-level Riemannian metric.
- 📄 [arXiv](https://arxiv.org/abs/2612.31145) | 📥 [PDF](https://arxiv.org/pdf/2612.31145.pdf)

---

### 43. Res-JEPA: Residual Prediction for Latent World Modeling
- **SOP Score:** 8
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +6 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** manipulation, world model
- **Zotero:** 待入库
- **Abstract:** Latent world models enable visual goal-conditioned planning by predicting future latent representations conditioned on candidate action sequences. Existing latent world models typically predict complete future latent representations entangling persistent scene content with action-induced changes and making it less direct to focus on the changes that determine task progress.
- 📄 [arXiv](https://arxiv.org/abs/2612.30832) | 📥 [PDF](https://arxiv.org/pdf/2612.30832.pdf)

---

### 44. RoLT: Robot Learning with Text
- **SOP Score:** 8
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +6 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** robot learning, robot
- **Zotero:** 待入库
- **Abstract:** Language models achieve impressive general intelligence leveraging universal text supervisions and large scale training. However, direct robot learning with text is still considered sub-optimal. State-of-the-art (SOTA) relies on vision language action models (VLAs) with extra architectures/losses not compatible with standard vision language model (VLM) training. This work rethinks the necessity of VLAs and proposes RoLT, a surprisingly simple and strong method for robot learning with text.
- 📄 [arXiv](https://arxiv.org/abs/2612.30082) | 📥 [PDF](https://arxiv.org/pdf/2612.30082.pdf)

---

## 👀 SOP 关注论文 (5–7.99 分)

- **Etak: General Embodied Navigation with Evolving Associative Memory and Agentic Harness** (SOP: 7) [Link](https://arxiv.org/abs/2612.30218)
- **GeoFirst: Learning World-Consistent Geometry for Robust Robot Manipulation** (SOP: 7) [Link](https://arxiv.org/abs/2612.29886)
- **PIONEER: Panoramic Imagined Occupancy-guided Active Mapping for Efficient Aerial Exploration** (SOP: 7) [Link](https://arxiv.org/abs/2612.30857)
- **PolicyProbe: Using Robot Policies to Prioritize and Evaluate Explanations of Embodied Skill** (SOP: 7) [Link](https://arxiv.org/abs/2612.30529)
- **Robot Design-and-Use Agent: Towards Autonomous Embodied Morphology-Control Co-Design for Modular Manipulators** (SOP: 7) [Link](https://arxiv.org/abs/2612.30328)
- **Admissible Over Winning: Rational Reactive Synthesis in Robotics** (SOP: 6) [Link](https://arxiv.org/abs/2612.29641)
- **AeroDive: Skydive as a Zero-Shot Pilot for Aerial Vision-Language Navigation** (SOP: 6) [Link](https://arxiv.org/abs/2612.30655)
- **AstraBrain-Agent: Real-Time Agentic Robotics for Concurrent Human Interaction and Standing Roles** (SOP: 6) [Link](https://arxiv.org/abs/2612.30173)
- **Conscious Frontier Analysis Model: Learning-Based Path Planning for PointGoal Navigation** (SOP: 6) [Link](https://arxiv.org/abs/2612.29779)
- **ExecWorld: Sim-Ready World Modeling from Embodied Videos via Task-Execution Feedback** (SOP: 6) [Link](https://arxiv.org/abs/2612.31059)
- **From Episodic to Continual Robot-Use Agents for Long-Horizon Mobile Manipulation** (SOP: 6) [Link](https://arxiv.org/abs/2612.31068)
- **JEPath: a world model for first-person navigation** (SOP: 6) [Link](https://arxiv.org/abs/2612.29746)
- **Learning from Last-Mile Failures in Fine-Grained Robotic Manipulation** (SOP: 6) [Link](https://arxiv.org/abs/2612.30370)
- **Learning World Dynamics from Deblurring Discrepancy for Hand Trajectory Prediction** (SOP: 6) [Link](https://arxiv.org/abs/2612.30000)
- **PrefNBV: Learning Next-Best-View Policy from Vision-Language Model Preferences for Robotic Grasping** (SOP: 6) [Link](https://arxiv.org/abs/2612.29877)
- **ReCo: Reactivating and Consolidating Skill Engrams for Continual Vision-Language-Action Learning** (SOP: 6) [Link](https://arxiv.org/abs/2612.30528)
- **The Evaluator Within: Uncovering Emergent Self-Evaluation in Embodied Models** (SOP: 6) [Link](https://arxiv.org/abs/2612.30320)
- **ACTS: Controlling Evidence Acquisition Before Writing Questions for Search Agents** (SOP: 5) [Link](https://arxiv.org/abs/2612.30580)
- **Beyond Scene Geometry: Benchmarking and Enhancing Embodied Metric Reasoning** (SOP: 5) [Link](https://arxiv.org/abs/2612.30012)
- **Language-Guided Manipulation Planning with Implicit and Explicit Specifications** (SOP: 5) [Link](https://arxiv.org/abs/2612.27959)
- **ManiCycle: Closing the Loop on Policy Self-Improvement with Weight Editing** (SOP: 5) [Link](https://arxiv.org/abs/2612.30834)
- **Measuring the Model, Not the Drive: How Well Do Open-Loop Metrics Predict Closed-Loop Driving Robustness under Visual Degradations?** (SOP: 5) [Link](https://arxiv.org/abs/2612.29585)
- **SAM-FoundationX: An Open-Source, End-to-End Perception Pipeline for Millimetre-Accurate Zero-Shot 6-DoF Pose Estimation** (SOP: 5) [Link](https://arxiv.org/abs/2612.29622)
- **Solis: Streaming Unified World Models for Robotic Interaction** (SOP: 5) [Link](https://arxiv.org/abs/2612.30630)
- **Spatial Intelligence: Foundations, Architectures, Methodologies, Applications and Challenges** (SOP: 5) [Link](https://arxiv.org/abs/2612.31362)
- **TacMimic: Tactile-Aware World Model Is All You Need for Dexterous Hand-Object Tracking Control** (SOP: 5) [Link](https://arxiv.org/abs/2612.30622)

## 📊 今日统计
- 评分机制: `paper-evaluation-sop-v1`
- 总抓取: 658 篇 | 精选: 44 篇 | 关注: 26 篇 | 过滤: 588 篇
