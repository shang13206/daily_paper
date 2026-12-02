# 🤖 具身智能/机器人学术日报 (2026-12-01)

## 🏆 SOP 精选论文 (≥ 8 分)

### 1. Terrain-Grounded Imagination: A Recipe for Training Perceptive Legged Locomotion through a World Model
- **SOP Score:** 25
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +25 | Hardware +0 | Code +0 | cs.RO +0
- **Keywords:** humanoid, quadruped, locomotion, world model, reinforcement learning, terrain, robot
- **Zotero:** 待入库
- **Abstract:** Model-free reinforcement learning for perceptive legged locomotion queries the simulator up to billions of times to calculate state transitions at every time step. A world model is a learned, differentiable transition function that requires fewer simulator steps to learn, and model-based reinforcement learning uses it to reduce collection time. Typically, such a model would also have to predict the environment that the robot walks on and the resulting perceptive inputs for the policy.
- 📄 [arXiv](https://arxiv.org/abs/2611.41771) | 📥 [PDF](https://arxiv.org/pdf/2611.41771.pdf)

---

### 2. FlowStride: Few-Step Flow Matching Policies for Distilling Multi-Gait Humanoid Locomotion
- **SOP Score:** 21
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +21 | Hardware +0 | Code +0 | cs.RO +0
- **Keywords:** humanoid, bipedal, locomotion, flow matching, MuJoCo
- **Zotero:** 待入库
- **Abstract:** Humanoid robots often come with several locomotion controllers, and distilling them offline into a single policy is attractive. The pooled data are multimodal, however, because different experts respond to the same observation with different gaits. Diffusion policies can represent this multimodality, but they need tens of sequential network evaluations per control step, and their stochastic sampling can switch gaits from one step to the next.
- 📄 [arXiv](https://arxiv.org/abs/2611.41600) | 📥 [PDF](https://arxiv.org/pdf/2611.41600.pdf)

---

### 3. HoloMotion-2 Technical Report
- **SOP Score:** 21
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +17 | Hardware +4 | Code +0 | cs.RO +0
- **Keywords:** humanoid, flow policy, behavior cloning, world model, embodied
- **Zotero:** 待入库
- **Abstract:** Achieving general purpose humanoid control requires moving beyond rigid, single format tracking interfaces to serve diverse upstream systems, from teleoperators and motion planners to high level embodied agents. This calls for a universal wholebody controller capable of executing any command spanning spatially and temporally sparse pose targets, task level goals, and ultimately multimodal instructions such as natural language.
- 📄 [arXiv](https://arxiv.org/abs/2611.41643) | 📥 [PDF](https://arxiv.org/pdf/2611.41643.pdf)

---

### 4. ASAP: Arbitrary-Step Safe Planning with MeanFlow and Control Barrier Functions
- **SOP Score:** 18
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +14 | Hardware +4 | Code +0 | cs.RO +0
- **Keywords:** locomotion, dexterous manipulation, manipulation, robot
- **Zotero:** 待入库
- **Abstract:** Generative models have emerged as a powerful paradigm for data-driven robotic planning. Existing flow-matching planners typically rely on multi-step sampling and lack principled mechanisms for enforcing safety constraints at test time. Bridging these limitations is essential for real-world deployment, where planners must support both fast generation and formal safety guarantees.
- 📄 [arXiv](https://arxiv.org/abs/2611.41794) | 📥 [PDF](https://arxiv.org/pdf/2611.41794.pdf)

---

### 5. RoboPSer: Reliable and Diverse Robotic Pen Spinning via Guided Model-to-Policy Refinement
- **SOP Score:** 16
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +16 | Hardware +0 | Code +0 | cs.RO +0
- **Keywords:** dexterous manipulation, sim-to-real, manipulation, reinforcement learning
- **Zotero:** 待入库
- **Abstract:** Simulation-trained policies can fail entirely on real robots when dexterous manipulation requires precisely timed forces and contact transitions, even after actuator, delay, and contact calibration. We present a three-stage framework that advances such policies from zero success to reliable execution across ten pen-spinning tasks spanning rapid motion, changing frictional contacts, and geometrically constrained finger gaiting.
- 📄 [arXiv](https://arxiv.org/abs/2611.41908) | 📥 [PDF](https://arxiv.org/pdf/2611.41908.pdf)

---

### 6. SkilledVLA: Integrating Classical Skills into Vision-Language-Action Models
- **SOP Score:** 16
- **SOP 评分证据:** Venue +10 | Institution +0 | Keywords +4 | Hardware +0 | Code +0 | cs.RO +2
- **Venue:** ICRA
- **Keywords:** VLA, robot
- **Zotero:** 待入库
- **Abstract:** Vision-language-action models (VLAs) are a powerful tool for robot control, presenting a unified architecture that can learn to solve a wide range of tasks and generalize to novel scenes and instructions without requiring human-engineered controllers. However, by embracing end-to-end learned control, VLAs discard decades of progress in classical robotics, along with the speed, reliability, and efficiency of classical solutions.
- 📄 [arXiv](https://arxiv.org/abs/2611.41634) | 📥 [PDF](https://arxiv.org/pdf/2611.41634.pdf)

---

### 7. RAPID: Architecture-Agnostic Post-Training for Real-World Humanoid Manipulation
- **SOP Score:** 13
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +11 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** humanoid, manipulation, VLA
- **Zotero:** 待入库
- **Abstract:** Humanoid robots promise versatile deployment across domestic and industrial settings by unifying legged mobility with bimanual dexterity. While pretrained vision-language-action (VLA) models, world action models (WAMs), and agentic policies provide broad visuomotor priors, their performance degrades sharply under real-world distribution shifts.
- 📄 [arXiv](https://arxiv.org/abs/2611.41658) | 📥 [PDF](https://arxiv.org/pdf/2611.41658.pdf)

---

### 8. WB-RSI: Recursive Self-Improvement for Humanoid Whole-Body Manipulation through World-Model Planning and Active Perception
- **SOP Score:** 13
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +11 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** humanoid, manipulation, VLA
- **Zotero:** 待入库
- **Abstract:** Humanoid robots deployed for whole-body manipulation should improve from their own experience rather than wait for offline retraining. Achieving such recursive self-improvement (RSI) on humanoids requires accumulating and reusing verified experience across deployments, anticipating the physical consequences of whole-body actions before committing to them, and actively acquiring missing observations before contact.
- 📄 [arXiv](https://arxiv.org/abs/2611.41697) | 📥 [PDF](https://arxiv.org/pdf/2611.41697.pdf)

---

### 9. Harness$^2$: Building Robotic Harnesses with a VLM Harness for Fine-Grained Manipulation
- **SOP Score:** 12
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +10 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** manipulation, VLA, reinforcement learning, robot
- **Zotero:** 待入库
- **Abstract:** Robot agents built on vision-language models (VLMs) now lead general manipulation benchmarks, yet they still fail at fine-grained manipulation, where success depends on millimeter alignment and stable contact. These agents improve by rewriting prompts, programs, and skill libraries around fixed models and generic tools, but what fine-grained tasks lack cannot be written: perception precise to the millimeter, and control fast and reliable enough for contact.
- 📄 [arXiv](https://arxiv.org/abs/2611.41846) | 📥 [PDF](https://arxiv.org/pdf/2611.41846.pdf)

---

### 10. RoMA: VLM as Universal Robot Policy via Environment Scaling
- **SOP Score:** 12
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +12 | Hardware +0 | Code +0 | cs.RO +0
- **Keywords:** robot policy, manipulation, world model, robot
- **Zotero:** 待入库
- **Abstract:** Everyday world knowledge, coding, 2D grounding, and mathematics already give vision-language models (VLMs) the capabilities to model 3D physical scenes in code and infer 3D geometry from RGB images. We introduce RoMA, showing that VLMs can turn these native capabilities into both an agentic world model and an end-to-end robot policy.
- 📄 [arXiv](https://arxiv.org/abs/2611.41797) | 📥 [PDF](https://arxiv.org/pdf/2611.41797.pdf)

---

### 11. Which Configuration Can Do the Job? Certified Capability Prediction for Modular Robots That Split and Merge
- **SOP Score:** 11
- **SOP 评分证据:** Venue +10 | Institution +0 | Keywords +1 | Hardware +0 | Code +0 | cs.RO +0
- **Venue:** IROS
- **Keywords:** robot
- **Zotero:** 待入库
- **Abstract:** A modular robot team that splits and merges must know, before it reconfigures, which of its possible configurations can do a job. This is hard for two reasons. Docking hides weak modules, because healthy neighbours carry them, and a merge with another team creates a configuration that has never been driven. We introduce certified capability prediction: from one 12-s test drive of the current assembly, give a lower bound on how well every possible child or merge can move in each direction.
- 📄 [arXiv](https://arxiv.org/abs/2611.41702) | 📥 [PDF](https://arxiv.org/pdf/2611.41702.pdf)

---

### 12. Checkerboard No More: Camera Self-Calibration from Robot Kinematics
- **SOP Score:** 10
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +4 | Hardware +4 | Code +0 | cs.RO +2
- **Keywords:** reinforcement learning, robot
- **Zotero:** 待入库
- **Abstract:** Robot-to-camera calibration is a prerequisite for relating what a robot sees to how it acts in 3D, yet it still largely relies on a manual checkerboard procedure that cannot be applied to recorded data. We present Hand-Eye Calibration from Kinematics (HECK), a calibration method that requires only depth images, joint configurations, and the robot model.
- 📄 [arXiv](https://arxiv.org/abs/2611.41721) | 📥 [PDF](https://arxiv.org/pdf/2611.41721.pdf)

---

### 13. DiffNeuSim: A Differentiable Neuromechanical Simulator for Full-Body Musculoskeletal Motion
- **SOP Score:** 10
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +8 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** locomotion, reinforcement learning
- **Zotero:** 待入库
- **Abstract:** Neuromechanical simulation can advance research in human biomechanics and motor control, but detailed models remain computationally expensive. We present DiffNeuSim, a GPU-accelerated differentiable simulator of full-body musculoskeletal dynamics with 356 Hill-type muscles, elastic tendons, skeletal dynamics and ground contact. Across 4,096 parallel worlds, one RTX 4090 runs simulations at approximately 8,800 times real time in aggregate, or 3,800 times with gradients.
- 📄 [arXiv](https://arxiv.org/abs/2611.41579) | 📥 [PDF](https://arxiv.org/pdf/2611.41579.pdf)

---

### 14. Robot-to-Robot Transfer of Public VLA Checkpoints: Policy-Specific Failure Modes and Training-Free Corrections
- **SOP Score:** 9
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +7 | Hardware +0 | Code +0 | cs.RO +2
- **Keywords:** manipulation, VLA, robot
- **Zotero:** 待入库
- **Abstract:** Changing a robot's gripper can reduce manipulation success even when the task stays the same. We tested public checkpoints from five vision-language-action (VLA) policies in LIBERO simulation. Swapping the gripper's appearance and its physics separately revealed which change caused the larger loss for each policy. Across 12 original policy-gripper pairs, that comparison identified the better of two corrections: changing the wrist image or adjusting the gripper setup.
- 📄 [arXiv](https://arxiv.org/abs/2611.41730) | 📥 [PDF](https://arxiv.org/pdf/2611.41730.pdf)

---

### 15. Two Bits per Weight, One Demo per Task: Data-Efficient W2A4 Quantization of VLA Models
- **SOP Score:** 9
- **SOP 评分证据:** Venue +0 | Institution +0 | Keywords +4 | Hardware +0 | Code +3 | cs.RO +2
- **Keywords:** VLA, robot
- **Zotero:** 待入库
- **Abstract:** Vision-language-action (VLA) models carry a multi-billion-parameter language backbone onto the robot, where scarce, costly on-board memory limits deployment. Quantizing the backbone to 2-bit weights and 4-bit activations (W2A4) attacks this footprint but breaks closed-loop control: on LIBERO, the strongest W2A4-adapted post-training baseline reaches 36.50% mean success versus 97.33% for BF16 OpenVLA-OFT. We show that W2A4 VLAs can be recovered cheaply and run efficiently.
- 📄 [arXiv](https://arxiv.org/abs/2611.41603) | 📥 [PDF](https://arxiv.org/pdf/2611.41603.pdf)

---

## 👀 SOP 关注论文 (5–7.99 分)

- **Land-Water Co-Simulation of an Amphibious Quadruped Leg: Joint Loads, Speed Effects and Hydrodynamic Sensitivity** (SOP: 7) [Link](https://arxiv.org/abs/2611.41707)
- **MIKASA-Robo-MMM: Evaluating Memory in Mobile Manipulation** (SOP: 7) [Link](https://arxiv.org/abs/2611.41642)
- **RAAG: Training-Free Retrieval-Augmented Action Generation Guided by Gripper--Object Geometry from Successful Experience** (SOP: 7) [Link](https://arxiv.org/abs/2611.41672)
- **Adapting Vision-Language-Action Policies to Moving Objects with Kinematic Residuals** (SOP: 6) [Link](https://arxiv.org/abs/2611.41679)
- **RoboFailAtlas: Structured Reward Learning from Diverse Robot Failures** (SOP: 6) [Link](https://arxiv.org/abs/2611.41560)
- **Rosetta Touch: a force-matched tactile dataset across sensors** (SOP: 6) [Link](https://arxiv.org/abs/2611.41552)

## 📊 今日统计
- 评分机制: `paper-evaluation-sop-v1`
- 总抓取: 1503 篇 | 精选: 15 篇 | 关注: 6 篇 | 过滤: 9 篇
- 元数据不完整: 1473 篇（不参与自动精选）
