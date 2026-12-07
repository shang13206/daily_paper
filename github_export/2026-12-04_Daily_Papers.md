# 🤖 具身智能/机器人学术日报 (2026-12-04)

## 🏆 SOP 精选论文 (≥ 8 分)

### 1. QLIMB: End-to-End Whole-Body Control for Quadruped Loco-Manipulation and Balance on Complex Terrains
- **SOP Score:** 28
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +26 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** quadruped, locomotion, agile locomotion, whole-body control, manipulation, agile
- **Zotero:** 待入库
- **Abstract:** Equipping quadruped robots with manipulators significantly expands their operational workspace. However, for small-scale systems constrained by limited joint torques, achieving robust whole-body control on unstructured terrains remains a substantial challenge. Existing learning-based methods often face an inherent trade-off between locomotion stability and manipulation dexterity: traversing terrains introduces continuous base perturbations that constantly disturb state observations, significantl...
- 📄 [arXiv](https://arxiv.org/abs/2612.04860) | 📥 [PDF](https://arxiv.org/pdf/2612.04860.pdf)

---

### 2. Thor2: Force-Aware Humanoid Whole-Body Control from Aligned Motion-Force Priors
- **SOP Score:** 26
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +20 | Hardware +4 | Code +0 | cs.RO +2
- **Keywords:** humanoid, whole-body control, manipulation, imitation learning, VLA, robot
- **Zotero:** 待入库
- **Abstract:** Humanoid robots performing contact-rich tasks must maintain motion tracking accuracy and whole-body balance under external loads. However, conventional imitation learning relies on kinematic-only demonstrations lacking synchronized forces, whereas heuristic synthetic forces in simulation fail to capture realistic motion-force phase coupling and often degrade unloaded tracking fidelity.
- 📄 [arXiv](https://arxiv.org/abs/2612.05666) | 📥 [PDF](https://arxiv.org/pdf/2612.05666.pdf)

---

### 3. AEGIS: Almost Surely Safe Offline Reinforcement Learning
- **SOP Score:** 23
- **SOP 评分证据:** Venue +5 | Institution +0 | Keywords +18 | Hardware +0 | Code +0 | cs.RO +0
- **Venue:** NeurIPS
- **Keywords:** humanoid, locomotion, diffusion policy, reinforcement learning
- **Zotero:** 待入库
- **Abstract:** Ensuring safety guarantees in offline reinforcement learning remains challenging, especially when safety constraints must hold almost surely. Moreover, as pre-specifying a single safety budget (constraint threshold) is often challenging, it is desirable to learn a foundation policy that can be deployed across a broad range of budgets.
- 📄 [arXiv](https://arxiv.org/abs/2612.04716) | 📥 [PDF](https://arxiv.org/pdf/2612.04716.pdf)

---

### 4. Cosmos as a Few-Shot Robot Learner
- **SOP Score:** 21
- **SOP 评分证据:** Venue +10 | Institution +0 | Keywords +6 | Hardware +0 | Code +3 | cs.RO +2
- **Venue:** CoRL
- **Keywords:** robot learning, robot
- **Zotero:** 待入库
- **Abstract:** Pretrained world models offer a potential foundation for data-efficient robot learning, yet the best way to extract useful representations for control is unclear. We investigate Cosmos3-Nano-16B as a few-shot robot learner, freezing its weights and training only a lightweight behavior-cloning head. We evaluate ten tasks across MetaWorld, Franka Kitchen, and Adroit with 5, 10, or 25 demonstrations per task.
- 📄 [arXiv](https://arxiv.org/abs/2612.05803) | 📥 [PDF](https://arxiv.org/pdf/2612.05803.pdf)

---

### 5. FlowForce: Hand Contact Force Estimation from Surface Electromyography via Conditional Flow Matching
- **SOP Score:** 20
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +17 | Hardware +0 | Code +3 | cs.RO +0
- **Keywords:** robot learning, flow matching, manipulation, grasping, robot
- **Zotero:** 待入库
- **Abstract:** Hand contact force is fundamental to grasping and manipulation, and its estimation supports prosthetic control, immersive interaction, and robot learning. Forearm surface electromyography (sEMG) offers a non-invasive alternative to instrumented gloves and force plates. However, surface electrodes record mixed motor-unit activity and only partially observe the physiological state that generates force.
- 📄 [arXiv](https://arxiv.org/abs/2612.05279) | 📥 [PDF](https://arxiv.org/pdf/2612.05279.pdf)

---

### 6. Learning Visual Navigation Policies through Differentiable Motion Prediction
- **SOP Score:** 20
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +14 | Hardware +4 | Code +0 | cs.RO +2
- **Keywords:** quadruped, locomotion, imitation learning, robot
- **Zotero:** 待入库
- **Abstract:** Quadruped navigation requires velocity commands that account for the execution response of the robot and its locomotion controller. We learn compact visual navigation policies through a differentiable motion predictor trained on recorded execution. The predictor maps measured states and candidate commands to future planar poses and body velocities.
- 📄 [arXiv](https://arxiv.org/abs/2612.04842) | 📥 [PDF](https://arxiv.org/pdf/2612.04842.pdf)

---

### 7. What Should an Embodied Policy Model Remember? Learning Policy-Sufficient Memory for Non-Markovian Robotic Control
- **SOP Score:** 20
- **SOP 评分证据:** Venue +5 | Institution +0 | Keywords +10 | Hardware +0 | Code +3 | cs.RO +2
- **Venue:** AAAI
- **Keywords:** diffusion policy, manipulation, robot, embodied
- **Zotero:** 待入库
- **Abstract:** Robotic manipulation often requires acting on information no longer visible in the current observation, such as object-state changes, failed attempts, or completed subtasks. Existing policies approximate this dependence with short histories, fixed action chunks, or retrieved episodes, but do not directly learn a fixed-capacity online state optimized for action prediction.
- 📄 [arXiv](https://arxiv.org/abs/2612.05151) | 📥 [PDF](https://arxiv.org/pdf/2612.05151.pdf)

---

### 8. StyleWarp: Phase-Aligned Gait Models for Stylized, Velocity-Controllable Robot Locomotion
- **SOP Score:** 19
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +17 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** humanoid, locomotion, imitation learning, reinforcement learning, robot
- **Zotero:** 待入库
- **Abstract:** Robotic characters require believable, stylized locomotion under precise velocity control. Their style is usually defined by animators, who can typically author only a few gait cycles per character, and these often differ in period, phase, and contact timing. Existing approaches struggle in this sparse setting: motion blending degrades when clips are misaligned, procedural gait generators are tailored to specific morphologies, and adversarial imitation learning suffers from style degradation und...
- 📄 [arXiv](https://arxiv.org/abs/2612.06111) | 📥 [PDF](https://arxiv.org/pdf/2612.06111.pdf)

---

### 9. DexNDF: Object-Aware Geometric Dexterous Hand Priors
- **SOP Score:** 17
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +15 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** dexterous manipulation, manipulation, grasping, imitation learning, robot
- **Zotero:** 待入库
- **Abstract:** Learning dexterous manipulation priors requires modeling object-dependent robot-hand configuration spaces from sparse demonstrations. We introduce DexNDF, a cross-embodiment, object-aware geometric neural distance field. We represent revolute joints on a product of circles via our TorusHand. Through embodiment-specific embeddings, object-aware grasp pooling, and negative sampling, we learn a shared conditional field, which is formulated as an energy-based model, that connects distance-field grad...
- 📄 [arXiv](https://arxiv.org/abs/2612.06306) | 📥 [PDF](https://arxiv.org/pdf/2612.06306.pdf)

---

### 10. PEACH: Grasping Fast, Accelerating Objects with a VLA and High-Speed Vision
- **SOP Score:** 16
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +10 | Hardware +4 | Code +0 | cs.RO +2
- **Keywords:** grasping, VLA, agile, robot
- **Zotero:** 待入库
- **Abstract:** Vision-language-action (VLA) models have recently been applied to moving objects, but they have mostly been evaluated at up to about 1 m/s, and faster objects have mainly been struck or caught in flight, which tolerates larger errors than grasping. Prior work reduces or compensates for inference latency; we hypothesize that perception remains the bottleneck: (H1) explicitly estimating the object's motion, which most VLAs and world action models (WAMs) lack, lets a policy match it despite latency...
- 📄 [arXiv](https://arxiv.org/abs/2612.05027) | 📥 [PDF](https://arxiv.org/pdf/2612.05027.pdf)

---

### 11. UniKey: Keypoints as a Unified Interface for Scalable Data Generation and Policy Learning
- **SOP Score:** 16
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +14 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** sim-to-real, manipulation, imitation learning, motion planning
- **Zotero:** 待入库
- **Abstract:** Imitation learning policies are prone to compounding errors during rollout. Improving robustness typically requires multiple iterations of policy evaluation and human corrective demonstrations around failure regions, which is costly and difficult to scale. In this work, we introduce UniKey that uses keypoints as a unified interface for policy monitoring and motion planning, which automates corrective data collection, enabling robust policy performance.
- 📄 [arXiv](https://arxiv.org/abs/2612.05265) | 📥 [PDF](https://arxiv.org/pdf/2612.05265.pdf)

---

### 12. LoopEngine: Recursive Self-Improvement of Generalist Robot Policies from Deployment Rollouts
- **SOP Score:** 14
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +9 | Hardware +0 | Code +3 | cs.RO +2
- **Keywords:** robot policy, manipulation, robot
- **Zotero:** 待入库
- **Abstract:** A deployed generalist robot policy continually produces rollouts that can be used to improve its performance. The key question is how to train on these rollouts when they mix successes and failures. Imitating only the successful rollouts gives limited gain because they reflect behavior the policy already performs, whereas failed rollouts reveal where the policy still needs to improve.
- 📄 [arXiv](https://arxiv.org/abs/2612.06147) | 📥 [PDF](https://arxiv.org/pdf/2612.06147.pdf)

---

### 13. Pass-Critic: A Phase-Semantic Critic with Online-to-Offline Memory for Deployed Vision-Language-Action Policies
- **SOP Score:** 14
- **SOP 评分证据:** Venue +5 | Institution +0 | Keywords +6 | Hardware +0 | Code +3 | cs.RO +0
- **Venue:** AAAI
- **Keywords:** manipulation, VLA
- **Zotero:** 待入库
- **Abstract:** Vision-Language-Action (VLA) policies usually execute whatever a single decode proposes, so one out-of-phase action chunk can sink a long-horizon episode. Test-time selection over sampled candidate chunks offers a promising way to address this issue. However, most existing selectors compress every judgment into a single scalar score, making it difficult to determine whether a candidate should be delayed, skipped, or resampled.
- 📄 [arXiv](https://arxiv.org/abs/2612.05317) | 📥 [PDF](https://arxiv.org/pdf/2612.05317.pdf)

---

### 14. The Camera Changes the Image, Not the Physics: Learning Robot Policies from View-Independent Consequences
- **SOP Score:** 14
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +14 | Hardware +0 | Code +0 | cs.RO +0
- **Keywords:** robot policy, diffusion policy, world model, robot
- **Zotero:** 待入库
- **Abstract:** Move the camera away from its training view, and a robot policy often fails, although the task has not changed. The move changes what the policy sees, not what its actions do to the scene. Existing methods treat this failure as a problem of perception. They imitate rendered views, re-render the test image, or align features and actions across views or with 3D geometry, but none judges whether the policy's own action is still correct under a novel view.
- 📄 [arXiv](https://arxiv.org/abs/2612.05956) | 📥 [PDF](https://arxiv.org/pdf/2612.05956.pdf)

---

### 15. Agentic Hill Climbing: Test-Time Policy Optimization for Robot Learning
- **SOP Score:** 13
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +11 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** robot learning, robot policy, robot
- **Zotero:** 待入库
- **Abstract:** Must a robot reason at every step to benefit from a general-purpose agent's capabilities? We investigate a different paradigm: using agent computation to improve a robot policy rather than requiring the agent to control the robot at deployment. The central question is how external knowledge can become behavior that a foundation policy can execute on its own.
- 📄 [arXiv](https://arxiv.org/abs/2612.05579) | 📥 [PDF](https://arxiv.org/pdf/2612.05579.pdf)

---

### 16. MotionRelay: Real-Time Generation and Continuous Execution of Long-Horizon Humanoid Motions
- **SOP Score:** 13
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +11 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** humanoid, whole-body control, robot
- **Zotero:** 待入库
- **Abstract:** Recent advances in multimodal motion generation and whole-body control have enabled humanoid robots to perform expressive motions conditioned on text or music. However, generating an entire reference trajectory before execution delays motion onset and prevents the robot from responding to new commands mid-motion.
- 📄 [arXiv](https://arxiv.org/abs/2612.05191) | 📥 [PDF](https://arxiv.org/pdf/2612.05191.pdf)

---

### 17. Taming First-Order Gradients in Differentiable World Models for Agile Humanoid Control
- **SOP Score:** 13
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +11 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** humanoid, reinforcement learning, agile
- **Zotero:** 待入库
- **Abstract:** Unlike model-free reinforcement learning, which relies on scalar returns, differentiable world-model control learns exclusively via first-order pathwise gradients through imagined dynamics. While systems such as SuperMimic enable fast whole-body humanoid tracking, scaling to agile skills exposes three coupled sources of gradient distortion: pathwise rollout gradients truncated by short horizons and corrupted by contact spikes; terminal value derivatives left unconstrained by scalar regression, c...
- 📄 [arXiv](https://arxiv.org/abs/2612.05318) | 📥 [PDF](https://arxiv.org/pdf/2612.05318.pdf)

---

### 18. Lower Cost, Better Actions: ManipISA for Open-Weight Robot Agents
- **SOP Score:** 12
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +7 | Hardware +0 | Code +3 | cs.RO +2
- **Keywords:** manipulation, VLA, robot
- **Zotero:** 待入库
- **Abstract:** Robot-use agents (RUAs) built on large language models (LLMs) now compete with vision-language-action (VLA) models and world action models (WAMs) on robot manipulation leaderboards. We ask how far agents can go when their advances depend entirely on frontier proprietary models, where it stops, and whether the token costs of repeated LLM calls are acceptable for practical deployment.
- 📄 [arXiv](https://arxiv.org/abs/2612.05002) | 📥 [PDF](https://arxiv.org/pdf/2612.05002.pdf)

---

### 19. StriPE: A Phase-Aware Two-Stage Training Framework for Effective and Efficient Robotic Manipulation
- **SOP Score:** 12
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +10 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** manipulation, VLA, reinforcement learning, robot
- **Zotero:** 待入库
- **Abstract:** Vision-language-action (VLA) models enable generalist robotic manipulation, yet every action carries a dual cost: invoking a multi-billion-parameter backbone per policy call and consuming physical time per control step. VLAs are commonly adapted via supervised fine-tuning (SFT) followed by reinforcement learning (RL) post-training, yet existing methods fail to couple both stages around trajectory phases: prior phase-aware acceleration is confined to offline SFT, whereas two-stage pipelines imita...
- 📄 [arXiv](https://arxiv.org/abs/2612.05221) | 📥 [PDF](https://arxiv.org/pdf/2612.05221.pdf)

---

### 20. When Does a Small VLA Pay Off? A Controlled Study of SmolVLA and Diffusion Policy on PushT
- **SOP Score:** 12
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +9 | Hardware +0 | Code +3 | cs.RO +0
- **Keywords:** diffusion policy, VLA, robot
- **Zotero:** 待入库
- **Abstract:** Vision-language-action (VLA) models promise general robot policies built on pretrained vision-language models, but most results come from large GPUs, large datasets and multi-task benchmarks. We ask what a small pretrained VLA is worth on a single narrow task with a consumer GPU. We compare SmolVLA (450M parameters) with Diffusion Policy trained from scratch on PushT, using 100 evaluation episodes on fixed start positions, three training seeds for every headline configuration and paired signific...
- 📄 [arXiv](https://arxiv.org/abs/2612.05650) | 📥 [PDF](https://arxiv.org/pdf/2612.05650.pdf)

---

### 21. A Scoping Review of State-of-the-Art Industrial Use Cases, Hardware Platforms, and Reproducibility of Quadruped Robots
- **SOP Score:** 11
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +5 | Hardware +4 | Code +0 | cs.RO +2
- **Keywords:** quadruped
- **Zotero:** 待入库
- **Abstract:** Quadruped robots are rapidly transitioning from research prototypes to deployable autonomous platforms in complex industrial environments. However, their technological maturity and operational bottlenecks remain fragmented across the literature. This paper presents a systematic scoping review, following the PRISMA-ScR guidelines, to evaluate 88 recent publications, screened and charted through an LLM-assisted pipeline under human verification. The final search was conducted on 4 June 2026.
- 📄 [arXiv](https://arxiv.org/abs/2612.05736) | 📥 [PDF](https://arxiv.org/pdf/2612.05736.pdf)

---

### 22. ADLIB: Agentic Motion Adaptation on Demand for Humanoid Loco-Manipulation with Improvised Behaviors
- **SOP Score:** 11
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +9 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** humanoid, manipulation, robot
- **Zotero:** 待入库
- **Abstract:** A humanoid working among people must adjust its motion as the scene changes and reconsider what to do only when adjustment fails. Language models reason slowly, so agentic robot policies either follow a program written in advance or consult the model at every step. Neither decides when to reason: whether a change requires a new decision or only an adjustment of the running motion. We present ADLIB, a humanoid loco-manipulation system with on-demand reasoning.
- 📄 [arXiv](https://arxiv.org/abs/2612.05833) | 📥 [PDF](https://arxiv.org/pdf/2612.05833.pdf)

---

### 23. Agentic Data Curation: Coding Agents Can Train Policies to Privileged-Code Success Rates
- **SOP Score:** 11
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +9 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** robot policy, imitation learning, robot
- **Zotero:** 待入库
- **Abstract:** Many imitation learning robot policies are trained in simulation on demonstrations from a teacher, privileged code that reads ground-truth object states and contacts. However, these policies can perform poorly and substantially underperform the privileged code that generated their data. We call the gap between the success of privileged code and that of the policies trained on its data the teacher-student performance gap.
- 📄 [arXiv](https://arxiv.org/abs/2612.06252) | 📥 [PDF](https://arxiv.org/pdf/2612.06252.pdf)

---

### 24. Coarse-to-Refine: Trajectory Self-Refinement in Single Autoregressive Pass for Driving VLA
- **SOP Score:** 11
- **SOP 评分证据:** Venue +5 | Institution +0 | Keywords +6 | Hardware +0 | Code +0 | cs.RO +0
- **Venue:** NeurIPS
- **Keywords:** imitation learning, VLA
- **Zotero:** 待入库
- **Abstract:** Vision-language-action (VLA) models have emerged as a promising paradigm for autonomous driving trajectory planning. While explicit test-time thinking has driven mainstream progress in Large Language Models (LLMs), how to effectively utilize reasoning in driving VLA remains unsettled. We revisit this gap through Coarse-to-Refine (C2R), a trajectory self-refinement framework for driving VLA that completes refinement in a single autoregressive pass.
- 📄 [arXiv](https://arxiv.org/abs/2612.04922) | 📥 [PDF](https://arxiv.org/pdf/2612.04922.pdf)

---

### 25. Dual-Channel Human Intervention Learning and Variable Residual Authority for Frozen-VLA Residual RL
- **SOP Score:** 11
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +9 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** manipulation, VLA, reinforcement learning
- **Zotero:** 待入库
- **Abstract:** Pretrained vision-language-action (VLA) models can be adapted to a target environment with online reinforcement learning, but updating the large model during training is costly. Where inference and learning share a single GPU, a practical alternative is to finetune the VLA once, freeze it, and leave the remaining adaptation to two small learned components: a residual policy that proposes bounded edits to the frozen model's actions, and a critic that ranks the resulting candidates.
- 📄 [arXiv](https://arxiv.org/abs/2612.05206) | 📥 [PDF](https://arxiv.org/pdf/2612.05206.pdf)

---

### 26. Flow Once, Act Many: Towards Zero-Step Flow Policies for Robot Manipulation
- **SOP Score:** 11
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +9 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** flow policy, manipulation, robot
- **Zotero:** 待入库
- **Abstract:** Generative policies have become a leading approach to robot manipulation, but larger models increase inference costs on compute-limited platforms. One-step flow policies reduce sampling cost but still repeat visual encoding and flow prediction at every policy query. In this paper, we ask whether the flow vector must be recomputed for every action chunk. We propose 0-step Flow policy (0-Flow), which computes the flow once and reuses it for several subsequent chunks.
- 📄 [arXiv](https://arxiv.org/abs/2612.04832) | 📥 [PDF](https://arxiv.org/pdf/2612.04832.pdf)

---

### 27. HuGEM: A Humanoid Manipulation Dataset with Paired Goal- and Execution-Level Instructions
- **SOP Score:** 11
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +9 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** humanoid, manipulation, robot
- **Zotero:** 待入库
- **Abstract:** Natural-language instructions for robot manipulation can vary in behavioral specificity, from specifying only a task goal to additionally describing execution details such as hand choice or handover. This raises two questions: how well does a policy transfer across instruction granularities, and how reliably does it follow specified execution details? We introduce HuGEM, a real-world humanoid manipulation dataset containing 33,365 demonstrations across four task families.
- 📄 [arXiv](https://arxiv.org/abs/2612.05026) | 📥 [PDF](https://arxiv.org/pdf/2612.05026.pdf)

---

### 28. Post-Grasp Retrieval in Cluttered Scenes via Zero-Shot VLM-guided Spatial Reasoning and Active Perception
- **SOP Score:** 11
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +6 | Hardware +0 | Code +3 | cs.RO +2
- **Keywords:** manipulation, imitation learning
- **Zotero:** 待入库
- **Abstract:** Safe manipulation in cluttered scenes requires robots to retrieve grasped objects while limiting unintended disturbance to surrounding objects that may be in contact with, supporting, or constraining the target. Conventional planners can fail or become overly conservative when the grasped object is already touching nearby objects, while most learning-based policies do not account for disturbance during the retrieval stage.
- 📄 [arXiv](https://arxiv.org/abs/2612.04919) | 📥 [PDF](https://arxiv.org/pdf/2612.04919.pdf)

---

### 29. RoboIntervene: A Dataset for Learning When to Step In and How to Recover Robot Policy Execution
- **SOP Score:** 11
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +9 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** robot policy, VLA, robot
- **Zotero:** 待入库
- **Abstract:** Robot policies such as vision--language--action (VLA) and world-action models (WAMs) can deviate from task goals without recognizing it. Effective intervention requires deciding when to step in and how to recover from the resulting state. Existing failure and recovery datasets offer limited data from multiple policies pairing intervention points with successful correction trajectories.
- 📄 [arXiv](https://arxiv.org/abs/2612.05133) | 📥 [PDF](https://arxiv.org/pdf/2612.05133.pdf)

---

### 30. RoboLINE: Learning Interaction-Aware Navigation from Egocentric Human Videos
- **SOP Score:** 11
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +9 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** humanoid, reinforcement learning, robot
- **Zotero:** 待入库
- **Abstract:** For general-purpose and humanoid robots to be useful in human-centric worlds (e.g., homes, clinics, and offices), they must be able to navigate safely in dynamic, multi-person environments and interact with people during an ongoing task. While existing works study social navigation or conversational interaction in isolation, we address both together and formulate this fundamental capability as interaction-aware navigation, pursuing a destination while orienting toward live speakers within a natu...
- 📄 [arXiv](https://arxiv.org/abs/2612.06297) | 📥 [PDF](https://arxiv.org/pdf/2612.06297.pdf)

---

### 31. RoboMo: Bridging Humanoid Motion Generation and Whole-Body Dynamics via a Motion-Tracker-Guided Differentiable World Model
- **SOP Score:** 11
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +9 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** humanoid, world model, robot
- **Zotero:** 待入库
- **Abstract:** Humanoid robots have made significant progress in motion control and whole-body motion tracking. However, existing systems predominantly rely on preplanned trajectories or teleoperation. Enabling autonomous and stable whole-body motion control from high-level task instructions remains a key challenge. This paper presents RoboMo, a condition-driven framework for whole-body motion generation and control.
- 📄 [arXiv](https://arxiv.org/abs/2612.06159) | 📥 [PDF](https://arxiv.org/pdf/2612.06159.pdf)

---

### 32. SuGA: Surgical Gradient Alignment for Multi-Task Robot Learning
- **SOP Score:** 11
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +9 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** robot learning, manipulation, robot
- **Zotero:** 待入库
- **Abstract:** Robotic foundation models require post-training for contact-rich manipulation, ideally in one multi-task policy instead of per-task specialists. Yet simply pooling task data often collapses precision skills and leaves positive transfer unrealized. Analyzing how cross-task gradients interact during post-training reveals two properties. First, transfer flips sign across action-denoising noise levels: tasks that aid coarse motion at high noise can interfere with fine control at low noise.
- 📄 [arXiv](https://arxiv.org/abs/2612.06289) | 📥 [PDF](https://arxiv.org/pdf/2612.06289.pdf)

---

### 33. UA-WMP: Uncertainty-Aware World Models toward Robust Perceptive Legged Locomotion over Challenging Terrains
- **SOP Score:** 11
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +9 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** locomotion, world model, robot
- **Zotero:** 待入库
- **Abstract:** Legged robots require accurate perception of both their internal states and surrounding environments to traverse challenging terrains. Recent end-to-end perceptive locomotion approaches leverage world models to encode high-dimensional visual observations into compact latent representations. However, these latent representations are incorporated into the policy input without an explicit estimate of perceptual reliability, which may degrade locomotion performance under ambiguous or temporally inco...
- 📄 [arXiv](https://arxiv.org/abs/2612.04822) | 📥 [PDF](https://arxiv.org/pdf/2612.04822.pdf)

---

### 34. WAX: Grounding World-Action Representation for Cross-Embodiment Robot Learning
- **SOP Score:** 11
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +9 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** robot learning, manipulation, robot
- **Zotero:** 待入库
- **Abstract:** Cross-embodiment learning enables robot models to benefit from a broader range of manipulation experience from humans and diverse robots. However, differences in action spaces and motion patterns make it challenging to learn shared representations across embodiments. Grounding shared world-action representations therefore requires establishing comparable motion semantics while accounting for embodiment-related differences in visual dynamics.
- 📄 [arXiv](https://arxiv.org/abs/2612.06185) | 📥 [PDF](https://arxiv.org/pdf/2612.06185.pdf)

---

### 35. Zero-Tracker: Enabling Zero-Shot Cross-Embodiment Whole-Body Tracking via Dual-Space Jacobian Transformers
- **SOP Score:** 11
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +9 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** humanoid, agile, robot
- **Zotero:** 待入库
- **Abstract:** Prevailing cross-embodiment humanoid trackers directly predict black-box joint-position setpoints, entangling motion intent with robot-specific joint layouts and servo inertias. On unseen morphologies, chasing unreachable targets, ignoring posture-dependent lever-arm coupling, and relying on unadapted joint setpoints trigger torque chatter or impact collapse across mass scales.
- 📄 [arXiv](https://arxiv.org/abs/2612.05294) | 📥 [PDF](https://arxiv.org/pdf/2612.05294.pdf)

---

### 36. Beyond Joint Generation: Learning Visual--Action Consistency in World Action Models for Cross-Embodiment Navigation
- **SOP Score:** 10
- **SOP 评分证据:** Venue +5 | Institution +0 | Keywords +5 | Hardware +0 | Code +0 | cs.RO +0
- **Venue:** AAAI
- **Keywords:** locomotion
- **Zotero:** 待入库
- **Abstract:** World action models (WAMs) jointly generate future observations and actions, yet individually plausible outputs may not describe the same physical transition. Existing consistency objectives mainly compare predicted transitions with externally specified or executed actions, leaving mismatches within freely generated visual--action pairs without a direct training objective.
- 📄 [arXiv](https://arxiv.org/abs/2612.05977) | 📥 [PDF](https://arxiv.org/pdf/2612.05977.pdf)

---

### 37. Next-WAM: Any-to-any World Action Model for Robotic Manipulation
- **SOP Score:** 10
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +8 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** manipulation, VLA, robot, embodied
- **Zotero:** 待入库
- **Abstract:** Vision-Language-Action (VLA) models and World-Action Models (WAMs) have advanced robot manipulation by leveraging multimodal understanding and predictive modeling, respectively. Nevertheless, both paradigms struggle to jointly reason over task intent, forecast visual outcomes, and output precise actions. In this work, we introduce Next-WAM, an any-to-any World-Action Model that unifies these capabilities within a single multimodal framework.
- 📄 [arXiv](https://arxiv.org/abs/2612.05971) | 📥 [PDF](https://arxiv.org/pdf/2612.05971.pdf)

---

### 38. Repair2Skill: A Vision-Language-Action Framework for Robotic Furniture Repair
- **SOP Score:** 10
- **SOP 评分证据:** Venue +5 | Institution +0 | Keywords +3 | Hardware +0 | Code +0 | cs.RO +2
- **Venue:** AAAI
- **Keywords:** manipulation
- **Zotero:** 待入库
- **Abstract:** Repair tasks differ fundamentally from robotic assembly, requiring fault localization, reverse dependency reasoning, and safe interaction with structurally degraded objects. While recent vision-language models have shown promise for high-level task reasoning, applying them to repair scenarios demands careful integration with perception, dependency modeling, and execution constraints.
- 📄 [arXiv](https://arxiv.org/abs/2612.04796) | 📥 [PDF](https://arxiv.org/pdf/2612.04796.pdf)

---

### 39. Think Less, Act Better: Adaptive Reasoning for Vision-Language-Action Models
- **SOP Score:** 10
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +8 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** manipulation, VLA, robot, embodied
- **Zotero:** 待入库
- **Abstract:** Robot chain-of-thought (CoT) reasoning can improve the performance and generalization of Vision-Language-Action (VLA) policies by generating intermediate reasoning before predicting actions. However, embodied CoT policies typically produce long, structured reasoning traces at every control step, substantially increasing inference latency even when many reasoning primitives are not relevant to the current state.
- 📄 [arXiv](https://arxiv.org/abs/2612.05733) | 📥 [PDF](https://arxiv.org/pdf/2612.05733.pdf)

---

### 40. Act with Sight, Verify by Touch: Adapting VLAs to Object Insertion via Tactile Memory Retrieval
- **SOP Score:** 9
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +7 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** manipulation, VLA, robot
- **Zotero:** 待入库
- **Abstract:** Vision-language-action (VLA) models remain brittle on contact-rich manipulation. Object insertion requires force and tactile feedback, which is absent from the image-action corpora that pretrain VLA models. We ask how to supply force and tactile modality to a pretrained VLA from tens of demonstrations.
- 📄 [arXiv](https://arxiv.org/abs/2612.05625) | 📥 [PDF](https://arxiv.org/pdf/2612.05625.pdf)

---

### 41. Behavior-aware Hybrid Planning and Control Method for Space Robot-Structure Systems with Vibration Suppression
- **SOP Score:** 9
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +7 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** reinforcement learning, agile, robot
- **Zotero:** 待入库
- **Abstract:** Large-scale on-orbit assembly tasks present significant challenges for space robot-structure systems (SRSS) due to the inherent strong coupling between rigid manipulator motion and flexible structural dynamics. Conventional decoupled strategies often struggle to reconcile the conflict between agile maneuvering and vibration suppression. To address this, this paper proposes a unified behavior-aware hybrid framework that seamlessly integrates intelligent planning with robust control.
- 📄 [arXiv](https://arxiv.org/abs/2612.05098) | 📥 [PDF](https://arxiv.org/pdf/2612.05098.pdf)

---

### 42. CrossWAM: Imagine, Execute, Refine for Zero-Shot Cross-Embodiment Manipulation
- **SOP Score:** 9
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +7 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** manipulation, VLA, robot
- **Zotero:** 待入库
- **Abstract:** Generalist robot policies, including vision-language-action (VLA) models and world-action models (WAMs), are typically pre-trained on data from many embodiments and then fine-tuned for one fixed robot, camera, and control interface. This coupling makes a trained policy difficult to reuse once the robot morphology or the camera configuration changes, even when the task and the underlying object dynamics are unchanged.
- 📄 [arXiv](https://arxiv.org/abs/2612.05268) | 📥 [PDF](https://arxiv.org/pdf/2612.05268.pdf)

---

### 43. DemoPrior: Learning a One-Shot Demo-to-Action Policy for Unseen Robot Tasks
- **SOP Score:** 9
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +7 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** manipulation, VLA, robot
- **Zotero:** 待入库
- **Abstract:** We propose DemoPrior, a one-shot video-to-action approach that learns a vision-language-action (VLA) policy to imitate unseen manipulation tasks from a single demonstration video. Existing approaches either learn adaptation mechanisms whose generalization remains tied to the tasks and variations covered during training, or use a test-time demonstration mainly as a weak conditioning signal or trajectory initialization.
- 📄 [arXiv](https://arxiv.org/abs/2612.06043) | 📥 [PDF](https://arxiv.org/pdf/2612.06043.pdf)

---

### 44. Efficient Online Robotic Reinforcement Learning with Explicit Manifold Alignment
- **SOP Score:** 9
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +7 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** manipulation, reinforcement learning, robot
- **Zotero:** 待入库
- **Abstract:** Online reinforcement learning (RL) enables robots to continuously improve through real-world interaction, yet achieving high success rates in contact-rich manipulation remains challenging due to sparse binary rewards. Conventional reward-shaping methods rely on hand-designed goal-proximity heuristics and seldom differentiate informative near-success failures from uninformative divergent trials, leading to inefficient exploration and potential reward hacking.
- 📄 [arXiv](https://arxiv.org/abs/2612.05844) | 📥 [PDF](https://arxiv.org/pdf/2612.05844.pdf)

---

### 45. Fast-RUA: Post-Training a Real-Time Robot-Use Agent
- **SOP Score:** 9
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +7 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** manipulation, reinforcement learning, robot
- **Zotero:** 待入库
- **Abstract:** Robot-use agents (RUAs) have demonstrated strong capabilities in robotic manipulation, yet two major barriers hinder their practical deployment: strong performance often relies on frontier proprietary models, and high inference latency can stretch the completion time of a single task to tens of minutes. As an initial effort toward locally deployable, real-time robot-use agents, we introduce Fast-RUA, an agent based on an open-source model. Our approach makes two key design choices.
- 📄 [arXiv](https://arxiv.org/abs/2612.06021) | 📥 [PDF](https://arxiv.org/pdf/2612.06021.pdf)

---

### 46. GRIPWorld: Interaction-Aware Robot World Modeling with Single-Pass Geometric Guidance
- **SOP Score:** 9
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +7 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** manipulation, world model, robot
- **Zotero:** 待入库
- **Abstract:** Action-conditioned world models offer a promising route to simulating robot interactions for policy evaluation and learning. However, RGB-centric prediction learns spatial structure implicitly, while explicit geometry generation introduces additional denoising, and scene-wide objectives do not explicitly prioritize manipulation-critical regions. To address these challenges, we propose GRIPWorld, an interaction-aware robot world model with single-pass geometric guidance.
- 📄 [arXiv](https://arxiv.org/abs/2612.04926) | 📥 [PDF](https://arxiv.org/pdf/2612.04926.pdf)

---

### 47. GuidedVTLA: Where Proactive Tactile Guidance Meets Reactive Tactile Refinement
- **SOP Score:** 9
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +4 | Hardware +0 | Code +3 | cs.RO +2
- **Keywords:** manipulation, robot
- **Zotero:** 待入库
- **Abstract:** Multi-stage contact-rich manipulation requires robots to dynamically adapt global execution strategies across contact stages while responding to local contact changes in real time. However, existing methods primarily use touch as reactive feedback, leaving its potential for contact-stage guidance underexplored.
- 📄 [arXiv](https://arxiv.org/abs/2612.05631) | 📥 [PDF](https://arxiv.org/pdf/2612.05631.pdf)

---

### 48. HandoffSelect: External Skill Retrieval and World-Model-Guided Selection for Robotic Manipulation
- **SOP Score:** 9
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +7 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** manipulation, world model, robot
- **Zotero:** 待入库
- **Abstract:** When a robot agent reviews its execution history, it may find that its existing skills cannot meet a task requirement. It can import established skills from the web to fill the gap. As the library grows, however, several skills may serve the same purpose, leaving the agent to decide which one suits the scene. We introduce HandoffSelect to address this choice. An outer agent retrieves, adapts, and tests external skills when it identifies a capability gap.
- 📄 [arXiv](https://arxiv.org/abs/2612.05107) | 📥 [PDF](https://arxiv.org/pdf/2612.05107.pdf)

---

### 49. LangSteer: Inference-Time Steering of Generative Policies with Language-Derived Value Maps
- **SOP Score:** 9
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +4 | Hardware +0 | Code +3 | cs.RO +2
- **Keywords:** manipulation, robot
- **Zotero:** 待入库
- **Abstract:** A robot helping a person in unstructured environments must adapt the same skill to many situations to align with the person's directed preference. Natural language is an intuitive interface for this kind of guidance, yet the dominant approach to language-conditioned manipulation fuses semantic interpretation with motion generation into a single learned model.
- 📄 [arXiv](https://arxiv.org/abs/2612.04646) | 📥 [PDF](https://arxiv.org/pdf/2612.04646.pdf)

---

### 50. Toccata: Scaling Dexterous Hand-Object Tracking with Physics Simulation Gradients
- **SOP Score:** 9
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +7 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** world model, reinforcement learning, robot
- **Zotero:** 待入库
- **Abstract:** Learning robot dexterity from human hand-object interaction remains a central challenge. Physics-based tracking makes human demonstrations executable, yet most trackers rely on reinforcement learning, whose compute grows with data, while exact simulator gradients vanish or explode at contact. We introduce Toccata, a generalist dexterous hand-object tracking policy learned through world-model gradients.
- 📄 [arXiv](https://arxiv.org/abs/2612.06199) | 📥 [PDF](https://arxiv.org/pdf/2612.06199.pdf)

---

### 51. Aligning Imagination to Action: Self-Imagination Post-Training for World Action Models
- **SOP Score:** 8
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +3 | Hardware +0 | Code +3 | cs.RO +2
- **Keywords:** world model
- **Zotero:** 待入库
- **Abstract:** World Action Models (WAMs) scale well because their world model learns future prediction from large video corpora and an inverse dynamics action expert turns the imagined future into actions. Every action is decoded from the imagined future, so the world model must imagine futures that the action expert can execute. We refer to this as aligning imagination to action.
- 📄 [arXiv](https://arxiv.org/abs/2612.06153) | 📥 [PDF](https://arxiv.org/pdf/2612.06153.pdf)

---

### 52. Autonomous Archery with a Humanoid Robot
- **SOP Score:** 8
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +6 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** humanoid, robot
- **Zotero:** 待入库
- **Abstract:** This paper presents the development and evaluation of an autonomous archery system for humanoid robots. The purpose of the project was to evaluate how effectively a humanoid robot can perform a precision sports task that requires coordinated biomechanics, reliable perception, and consistent autonomous decision-making. Archery was selected because it integrates key components of humanoid robotics, such as kinematics, balance, vision, and timing, within a single repeatable activity.
- 📄 [arXiv](https://arxiv.org/abs/2612.06032) | 📥 [PDF](https://arxiv.org/pdf/2612.06032.pdf)

---

### 53. CoKIO: Command-Conditioned Kinematic-Inertial Odometry with Visual Fusion for Quadruped Robots
- **SOP Score:** 8
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +6 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** quadruped, robot
- **Zotero:** 待入库
- **Abstract:** Reliable odometry for quadruped robots remains challenging under unreliable contact and degraded visual observations. Motion commands provide useful priors, while the actual motion of the robot would differ from its intended motion. The key challenge is to exploit these priors while accounting for execution-dependent deviations through proprioceptive feedback.
- 📄 [arXiv](https://arxiv.org/abs/2612.04854) | 📥 [PDF](https://arxiv.org/pdf/2612.04854.pdf)

---

### 54. Continual Imitation Learning in World Action Models: Understanding Forgetting Across Modules
- **SOP Score:** 8
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +6 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** imitation learning, world model
- **Zotero:** 待入库
- **Abstract:** Continual Imitation Learning (CIL) studies how a policy can learn successive tasks while retaining previous skills, yet World Action Models (WAMs) remain susceptible to catastrophic forgetting during sequential adaptation. Replay-free CIL for WAMs remains underexplored. Many WAMs use interconnected modules to interpret observations and instructions, predict future states, and generate actions.
- 📄 [arXiv](https://arxiv.org/abs/2612.04886) | 📥 [PDF](https://arxiv.org/pdf/2612.04886.pdf)

---

### 55. DexTacHIL-RL: Task-Constrained Human Intervention for Visuo-Tactile Dexterous Reinforcement Learning
- **SOP Score:** 8
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +6 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** manipulation, reinforcement learning
- **Zotero:** 待入库
- **Abstract:** Human-in-the-loop (HIL) reinforcement learning is promising for robotic manipulation, but applying it to dexterous hands remains difficult due to high-dimensional hand control and limited contact-state observability. We propose DexTacHIL-RL, a real-world visuo-tactile HIL-RL framework that represents task-relevant dexterity as progress along a task-specific path of semantic 16-DoF hand configurations.
- 📄 [arXiv](https://arxiv.org/abs/2612.05756) | 📥 [PDF](https://arxiv.org/pdf/2612.05756.pdf)

---

### 56. Imitation Policies Fail Between Contacts: From Target Capability to Data Requirements
- **SOP Score:** 8
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +6 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** manipulation, imitation learning
- **Zotero:** 待入库
- **Abstract:** Demonstrations are a major recurring cost of imitation learning, yet the data a manipulation skill needs is still found by trial, through repeated rounds of collection, training and evaluation that focus on contacts. We find that most failed rollouts of imitation policies terminate between contacts, not at them.
- 📄 [arXiv](https://arxiv.org/abs/2612.05635) | 📥 [PDF](https://arxiv.org/pdf/2612.05635.pdf)

---

### 57. OrganizeIt: Compiling Generated Images into Tidy Tabletop Arrangements
- **SOP Score:** 8
- **SOP 评分证据:** Venue +5 | Institution +0 | Keywords +1 | Hardware +0 | Code +0 | cs.RO +2
- **Venue:** AAAI
- **Keywords:** robot
- **Zotero:** 待入库
- **Abstract:** We present OrganizeIt, a framework that uses visual and commonsense priors for open-ended tabletop organization. Given an RGB-D observation of a cluttered scene and a brief instruction (e.g., "organize it"), a vision-language model (VLM) infers the intent as an object-wise organization plan, which an image generator renders as a tidy preview; OrganizeIt then carries out the arrangement. The preview, however, commits in pixels rather than in directly usable poses.
- 📄 [arXiv](https://arxiv.org/abs/2612.04581) | 📥 [PDF](https://arxiv.org/pdf/2612.04581.pdf)

---

### 58. Quantity-Aware Planning and Grasping for Efficient Multi-Food Packing
- **SOP Score:** 8
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +6 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** manipulation, grasping
- **Zotero:** 待入库
- **Abstract:** Robotic food packaging requires efficient handling of multiple soft and irregular food items while satisfying quantity constraints imposed by packaging tasks. Existing approaches primarily focus on single-object manipulation or multi-object grasping strategies that maximize retrieval efficiency without explicitly con- sidering target quantities, task-level optimization, or execution uncertainty. This paper presents a quantity-aware multi-object picking framework for food packaging applications.
- 📄 [arXiv](https://arxiv.org/abs/2612.05857) | 📥 [PDF](https://arxiv.org/pdf/2612.05857.pdf)

---

### 59. QUEST: Q-Learning for Uncertainty-Guided Efficient Search Teams
- **SOP Score:** 8
- **SOP 评分证据:** Venue +5 | Institution +0 | Keywords +1 | Hardware +0 | Code +0 | cs.RO +2
- **Venue:** NeurIPS
- **Keywords:** robot
- **Zotero:** 待入库
- **Abstract:** Robot teams searching large outdoor areas must make online decisions about where each robot should sense next, with the goal of locating all objects in as little time as possible. Searching efficiently requires the robots to spread across different regions and to weigh long-term benefit over immediate gain, for example clearing a small unsearched area nearby before departing for a distant part of the map.
- 📄 [arXiv](https://arxiv.org/abs/2612.04948) | 📥 [PDF](https://arxiv.org/pdf/2612.04948.pdf)

---

### 60. Similarity Is Not Recurrence: Self-Normalized Occupancy Routing for Continual Offline Navigation
- **SOP Score:** 8
- **SOP 评分证据:** Venue +5 | Institution +0 | Keywords +3 | Hardware +0 | Code +0 | cs.RO +0
- **Venue:** AAAI
- **Keywords:** reinforcement learning
- **Zotero:** 待入库
- **Abstract:** Continual offline reinforcement learning needs to address whether an incoming dataset should reuse protected policy capacity or receive a new allocation, without online interaction or trajectory replay. Behavioral affinity can guide this decision, but a shared similarity scale often conflates transferable behavior with task recurrence.
- 📄 [arXiv](https://arxiv.org/abs/2612.05201) | 📥 [PDF](https://arxiv.org/pdf/2612.05201.pdf)

---

### 61. What Transfers to Action: Linking VLM Capabilities to VLA Performance
- **SOP Score:** 8
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +6 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** manipulation, VLA
- **Zotero:** 待入库
- **Abstract:** Robotic manipulation requires generalization across diverse tasks, objects, and scenes. To develop policies that generalize across these settings, researchers have sought to leverage world priors learned by vision-language models (VLMs) during pretraining, giving rise to the vision-language-action (VLA) paradigm.
- 📄 [arXiv](https://arxiv.org/abs/2612.05699) | 📥 [PDF](https://arxiv.org/pdf/2612.05699.pdf)

---

## 👀 SOP 关注论文 (5–7.99 分)

- **Gait Synthesis for Bioinspired Soft Slender Robotic Locomotion** (SOP: 7) [Link](https://arxiv.org/abs/2612.06272)
- **Levels of Embodied Intelligence: A Vision and Roadmap toward Self-Evolving Robots** (SOP: 7) [Link](https://arxiv.org/abs/2612.05701)
- **SageVLA-A2: Zero-Shot Instruction Following with Unified Autoregressive Reasoning** (SOP: 7) [Link](https://arxiv.org/abs/2612.06090)
- **A Shared Control Architecture for In-Space Satellite Servicing** (SOP: 6) [Link](https://arxiv.org/abs/2612.05862)
- **Beyond Motion Execution: Benchmarking Embodied Agents on Wet-Lab Operations and Procedures** (SOP: 6) [Link](https://arxiv.org/abs/2612.05836)
- **CLOSURE-VLA: Narrow Visual States for Efficient Robot Policies** (SOP: 6) [Link](https://arxiv.org/abs/2612.05230)
- **Diagnosis-Guided Recovery from Curriculum Stalls in Agentic Robot Reinforcement Learning** (SOP: 6) [Link](https://arxiv.org/abs/2612.05022)
- **Evidence-Grounded Trajectory Diagnosis for Robot Harness Improvement** (SOP: 6) [Link](https://arxiv.org/abs/2612.05648)
- **Exploration through Splicing** (SOP: 6) [Link](https://arxiv.org/abs/2612.06076)
- **FWC-WAM: Learning Action-Relevant Perception from Future World Changes** (SOP: 6) [Link](https://arxiv.org/abs/2612.05117)
- **In4Graph: Incremental Global-Temporal 4D Scene Graph Generation for Dynamic Human Environments** (SOP: 6) [Link](https://arxiv.org/abs/2612.04994)
- **Learning Reusable Actions from Demonstrations via Sparse Coding** (SOP: 6) [Link](https://arxiv.org/abs/2612.05023)
- **Learning Task Completion: Unified Training for VLA and Egocentric Video** (SOP: 6) [Link](https://arxiv.org/abs/2612.05789)
- **NavBrain-VLN: A Self-Evolving and Collaborative System for Vision-Language Navigation** (SOP: 6) [Link](https://arxiv.org/abs/2612.05398)
- **S$^2$Mem: From Sparse Cues to Decision-Relevant Memory in Vision-Language-Action Models** (SOP: 6) [Link](https://arxiv.org/abs/2612.06133)
- **SeeingTouch: Grounding Touch in Vision for Contact-Rich Manipulation** (SOP: 6) [Link](https://arxiv.org/abs/2612.06044)
- **Seoul World Model 2: Agentic Simulation of a Real City from Ground to Sky** (SOP: 6) [Link](https://arxiv.org/abs/2612.05086)
- **Teaching Robots to Grasp Unknown Objects using Foundation Models and Quality-Diversity Algorithms** (SOP: 6) [Link](https://arxiv.org/abs/2612.04702)
- **ToolCraft: Learning State-Changing Manipulation Skills For Robotic Tool Use** (SOP: 6) [Link](https://arxiv.org/abs/2612.04995)
- **Wand3D: Arm-as-Wand Calibration and Canonical 3D Lifting for Camera-Transferable Robot Manipulation** (SOP: 6) [Link](https://arxiv.org/abs/2612.04817)
- **CAMEO: Context-Aware Multimodal End-to-End Optimal Control** (SOP: 5) [Link](https://arxiv.org/abs/2612.05069)
- **CARE-VLA: Context-Aware Retrieval of Execution Experience for Agentic VLA Planning** (SOP: 5) [Link](https://arxiv.org/abs/2612.05148)
- **CASC: Cross-Attention Safety Critic for Failure Prediction and Mitigation** (SOP: 5) [Link](https://arxiv.org/abs/2612.04466)
- **FSC-PPO: Multi-Agent Reinforcement Learning on ORCA Feasible Velocity Sets for Safe Navigation** (SOP: 5) [Link](https://arxiv.org/abs/2612.05478)
- **Introspective Features for Failure Prediction in Vision-Language-Action Models** (SOP: 5) [Link](https://arxiv.org/abs/2612.06308)
- **Offline to Online: Real time Speed and Traversability adaptation for Global Costmaps** (SOP: 5) [Link](https://arxiv.org/abs/2612.04979)
- **PAT: A Local Physical Agent That Teaches Its Own VLA** (SOP: 5) [Link](https://arxiv.org/abs/2612.04896)

## 📊 今日统计
- 评分机制: `paper-evaluation-sop-v1`
- 总抓取: 723 篇 | 精选: 61 篇 | 关注: 27 篇 | 过滤: 635 篇
