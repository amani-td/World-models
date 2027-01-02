# World Models: JEPA paper collection

This is a collection of JEPA papers and the latent world models built on them, together with closely related non-JEPA world models. Each entry links to the paper, to its published version where one exists, and to its code where code is available.

## How the list is arranged

Papers are grouped by topic. Within each group they are ordered by arXiv identifier, so older work comes first.

| Group | What it contains |
|---|---|
| [Surveys and position papers](#surveys-and-position-papers) | Surveys of world models, JEPA and physical AI, plus position papers. |
| [JEPA foundations](#jepa-foundations) | The core joint-embedding predictive architectures and their training objectives and theory: I-JEPA, MC-JEPA, IWM, V-JEPA, V-JEPA 2 / 2.1, LeJEPA, EB-JEPA and follow-ups. |
| [Robotics and aerial applications](#robotics-and-aerial-applications) | World models used on robots, drones, underwater vehicles and in driving, e.g. DINO-WM, SkyJEPA, DroneWAM, AquaJEPA. |
| [Action-conditioned models and planning](#action-conditioned-models-and-planning) | Models that predict the effect of actions and are used for planning or policy learning: LeWorldModel, PLDM, hierarchical and goal-conditioned planners, VLA models, evaluation and robustness studies. |
| [Latent dynamics, physics structure and theory](#latent-dynamics-physics-structure-and-theory) | Structured latent dynamics (Hamiltonian, symplectic, Koopman, bilinear, semigroup), probabilistic JEPAs, collapse and identifiability analyses. |
| [3D, spatial and object-centric models](#3d-spatial-and-object-centric-models) | Point-cloud, depth, LiDAR, 3D-scene, object-centric and graph-structured predictive models. |
| [Related non-JEPA world models](#related-non-jepa-world-models) | Reconstruction-based and Dreamer-style latent world models (World Models, Dreamer V1–V4, DayDreamer), including physics-structured variants, kept for comparison. |

**Columns**

- **Paper** links to the arXiv abstract page.
- **Published** gives the journal or conference version, with its DOI or proceedings link. An empty cell means no peer-reviewed version was found. "(accepted)" marks papers accepted at a venue whose proceedings had not appeared yet.
- **Code** gives the authors' repository, taken from the paper itself, its Hugging Face page, or the authors' own GitHub project. "(announced, not public yet)" means the paper names a repository that is not online yet. Repositories marked *(unofficial)* are by other people and cite the paper in their README; they have not been checked for correctness. An empty cell means no code was found.

Last updated: 2 January 2027.

## Surveys and position papers

Surveys of world models, JEPA and physical AI, plus position papers.

| Paper | arXiv | Published | Code |
|---|---|---|---|
| [A survey of world models for physical AI with uncertainty representation and control](https://doi.org/10.1007/s44163-026-02122-1) | — | [Discover Artificial Intelligence 2026](https://doi.org/10.1007/s44163-026-02122-1) |  |
| [Understanding World or Predicting Future? A Comprehensive Survey of World Models](https://arxiv.org/abs/2411.14499) | 2411.14499 | [ACM Computing Surveys 2025](https://doi.org/10.1145/3746449) | [tsinghua-fib-lab/World-Model](https://github.com/tsinghua-fib-lab/World-Model) |
| [Critique of World Model](https://arxiv.org/abs/2507.05169) | 2507.05169 |  |  |
| [A Comprehensive Survey on World Models for Embodied AI](https://arxiv.org/abs/2510.16732) | 2510.16732 |  | [Li-Zn-H/AwesomeWorldModels](https://github.com/Li-Zn-H/AwesomeWorldModels) |
| [Robotic Video World Models: A Survey of Applications, Research Challenges, Future Directions](https://arxiv.org/abs/2601.07823) | 2601.07823 |  | [irom-princeton/awesome-robotics-video-world-model-papers](https://github.com/irom-princeton/awesome-robotics-video-world-model-papers) |
| [From Alignment to Prediction: A Study of Self-Supervised Learning and Predictive Representation Learning](https://arxiv.org/abs/2604.13518) | 2604.13518 |  |  |
| [World Model for Robot Learning: A Comprehensive Survey](https://arxiv.org/abs/2605.00080) | 2605.00080 | [IJRR 2026](https://doi.org/10.1177/02783649261488980) | [NTUMARS/Awesome-World-Model-for-Robotics-Policy](https://github.com/NTUMARS/Awesome-World-Model-for-Robotics-Policy) |
| [Physically Native World Models: A Hamiltonian Perspective on Generative World Modeling](https://arxiv.org/abs/2605.00412) | 2605.00412 |  |  |
| [World Models for Robotic Manipulation: A Survey](https://arxiv.org/abs/2606.00113) | 2606.00113 | [SmartBot 2026](https://doi.org/10.1002/smb2.70053) |  |
| [World Models: A Comprehensive Survey of Architectures, Methodologies, Reasoning Paradigms, and Applications](https://arxiv.org/abs/2606.00133) | 2606.00133 |  |  |
| [A Tutorial on World Models and Physical AI](https://arxiv.org/abs/2606.12783) | 2606.12783 |  |  |
| [World-Action Models for Robot Learning and Control: A Survey](https://arxiv.org/abs/2609.16074) | 2609.16074 |  |  |
| [Do World Models Make Better Robots? A Survey of Evaluation Benchmarks for Predictive Embodied Intelligence](https://arxiv.org/abs/2609.29669) | 2609.29669 |  |  |
| [Physical AI: A Survey of Models, Learning, Systems, and Open Challenges](https://arxiv.org/abs/2610.21171) | 2610.21171 |  |  |

## JEPA foundations

The core joint-embedding predictive architectures and their training objectives and theory: I-JEPA, MC-JEPA, IWM, V-JEPA, V-JEPA 2 / 2.1, LeJEPA, EB-JEPA and follow-ups.

| Paper | arXiv | Published | Code |
|---|---|---|---|
| [Bootstrap your own latent: A new approach to self-supervised Learning](https://arxiv.org/abs/2006.07733) | 2006.07733 | NeurIPS 2020 | [google-deepmind/deepmind-research](https://github.com/google-deepmind/deepmind-research)<br>[lucidrains/byol-pytorch](https://github.com/lucidrains/byol-pytorch) (unofficial) |
| [VICReg: Variance-Invariance-Covariance Regularization for Self-Supervised Learning](https://arxiv.org/abs/2105.04906) | 2105.04906 | ICLR 2022 | [facebookresearch/vicreg](https://github.com/facebookresearch/vicreg)<br>[jolibrain/vicreg-loss](https://github.com/jolibrain/vicreg-loss) (unofficial) |
| [Self-Supervised Learning from Images with a Joint-Embedding Predictive Architecture](https://arxiv.org/abs/2301.08243) | 2301.08243 | [CVPR 2023](https://doi.org/10.1109/CVPR52729.2023.01499) | [facebookresearch/ijepa](https://github.com/facebookresearch/ijepa)<br>[gaasher/I-JEPA](https://github.com/gaasher/I-JEPA) (unofficial) |
| [DINOv2: Learning Robust Visual Features without Supervision](https://arxiv.org/abs/2304.07193) | 2304.07193 | TMLR 2024 | [facebookresearch/dinov2](https://github.com/facebookresearch/dinov2) |
| [MC-JEPA: A Joint-Embedding Predictive Architecture for Self-Supervised Learning of Motion and Content Features](https://arxiv.org/abs/2307.12698) | 2307.12698 |  |  |
| [Learning and Leveraging World Models in Visual Representation Learning](https://arxiv.org/abs/2403.00504) | 2403.00504 |  | [garrettallen14/JEPA-Image-World-Model](https://github.com/garrettallen14/JEPA-Image-World-Model) (unofficial)<br>[Sosolalt/Billard-VJEPA](https://github.com/Sosolalt/Billard-VJEPA) (unofficial) |
| [Revisiting Feature Prediction for Learning Visual Representations from Video](https://arxiv.org/abs/2404.08471) | 2404.08471 | TMLR 2024 | [facebookresearch/jepa](https://github.com/facebookresearch/jepa) |
| [Intuitive physics understanding emerges from self-supervised pretraining on natural videos](https://arxiv.org/abs/2502.11831) | 2502.11831 |  | [facebookresearch/jepa-intuitive-physics](https://github.com/facebookresearch/jepa-intuitive-physics) |
| [V-JEPA 2: Self-Supervised Video Models Enable Understanding, Prediction and Planning](https://arxiv.org/abs/2506.09985) | 2506.09985 |  | [facebookresearch/vjepa2](https://github.com/facebookresearch/vjepa2) |
| [LeJEPA: Provable and Scalable Self-Supervised Learning Without the Heuristics](https://arxiv.org/abs/2511.08544) | 2511.08544 |  | [galilai-group/lejepa](https://github.com/galilai-group/lejepa)<br>[lucidrains/vit-pytorch](https://github.com/lucidrains/vit-pytorch) (unofficial)<br>[lucidrains/dreamer4](https://github.com/lucidrains/dreamer4) (unofficial) |
| [A Lightweight Library for Energy-Based Joint-Embedding Predictive Architectures](https://arxiv.org/abs/2602.03604) | 2602.03604 | ICLR 2026 Workshop on World Models | [facebookresearch/eb_jepa](https://github.com/facebookresearch/eb_jepa) |
| [V-JEPA 2.1: Unlocking Dense Features in Video Self-Supervised Learning](https://arxiv.org/abs/2603.14482) | 2603.14482 | [ECCV 2026](https://doi.org/10.1007/978-3-032-37369-4_36) | [facebookresearch/vjepa2](https://github.com/facebookresearch/vjepa2) |
| [Beyond Isotropy in JEPAs: Hamiltonian Geometry and Symplectic Prediction](https://arxiv.org/abs/2605.20107) | 2605.20107 |  | [R02AJ/HamJEPA-HamSIGReg](https://github.com/R02AJ/HamJEPA-HamSIGReg) |
| [A Generalization Theory for JEPA-Based World Models](https://arxiv.org/abs/2606.27014) | 2606.27014 |  |  |
| [Your Probabilistic JEPA Is Secretly a Hidden Markov Model: A State-Space Interpretation of Joint-Embedding Predictive Learning](https://arxiv.org/abs/2608.13621) | 2608.13621 |  | YongchaoHuang/HMM-JEPA (announced, not public yet) |
| [World Model for Energy Efficiency Maximization in Dynamic Metasurface Antennas](https://arxiv.org/abs/2610.35813) | 2610.35813 |  |  |
| [SuperJEPA: Pretraining with a Supervision-Augmented Joint-Embedding Predictive Architecture for High Energy Physics](https://arxiv.org/abs/2610.36121) | 2610.36121 |  |  |
| [Readout and Operating-Point Sensitivity in Event-Stream Candidate Selection](https://arxiv.org/abs/2610.36743) | 2610.36743 |  |  |
| [GUI-JEPA: Candidate-Conditioned JEPA Latents as a Fast Action Policy for Mobile GUI Agents](https://arxiv.org/abs/2610.36877) | 2610.36877 |  | [bcwang-sjtu/GUI-JEPA](https://github.com/bcwang-sjtu/GUI-JEPA) |
| [Vision-Language Agents Can Learn in Their Own Latent Worlds](https://arxiv.org/abs/2610.36925) | 2610.36925 |  | [Tom111-lhx/Dwell](https://github.com/Tom111-lhx/Dwell) |
| [Self-Supervised Latent Action-Conditioned World Modeling for Time Series](https://arxiv.org/abs/2610.37963) | 2610.37963 |  |  |
| [DES-JEPA: Learning a Shared Vocabulary for High-Dimensional Discrete Event Sequences](https://arxiv.org/abs/2610.38445) | 2610.38445 |  |  |
| [Explore Where It Matters: Targeted Exploration for Efficient Rover Adaptation](https://arxiv.org/abs/2610.38657) | 2610.38657 |  |  |
| [Generating Critic-Guided Synthetic Experience in Latent World Models](https://arxiv.org/abs/2610.39100) | 2610.39100 |  |  |
| [Proving and Improving the Platonic Representation Hypothesis with JEPAs](https://arxiv.org/abs/2610.39302) | 2610.39302 |  | [galilai-group/prh-proof](https://github.com/galilai-group/prh-proof)<br>[kmsmohamedansar/prh-jepa](https://github.com/kmsmohamedansar/prh-jepa) (unofficial)<br>[ansarbuilds/prh-jepa](https://github.com/ansarbuilds/prh-jepa) (unofficial) |
| [Cheap Retrieval and Observation Credit Assignment from One Quantity: The Value of Information](https://arxiv.org/abs/2610.40030) | 2610.40030 |  |  |
| [Latent Prediction Yields Cross-Subject Alignable Representations in Sensory-Evoked fMRI](https://arxiv.org/abs/2610.40280) | 2610.40280 |  |  |
| [JEDI: Joint-Embedding Demonstration Compression for In-Context Imitation Learning](https://arxiv.org/abs/2610.40356) | 2610.40356 |  |  |
| [Hierarchical World Models with Implicit Dynamics](https://arxiv.org/abs/2610.42146) | 2610.42146 |  | [gaoyuezhou/id_wm](https://github.com/gaoyuezhou/id_wm) |
| [Cross-Domain Joint-Embedding Pretraining For Heterogeneous Industrial Time Series](https://arxiv.org/abs/2611.02489) | 2611.02489 |  |  |
| [Computer-Use Agents Gain Little Benefit from a World Model When Conditioned on Tutorials](https://arxiv.org/abs/2611.04073) | 2611.04073 |  | [realjoenguyen/RAGPJ-official](https://github.com/realjoenguyen/RAGPJ-official) |
| [Ground-Wing: A Parametric 3D Wing-in-Ground-Effect Dataset for Benchmarking Neural Surrogate Models](https://arxiv.org/abs/2611.04571) | 2611.04571 |  |  |
| [Stabilizing Neural Emulation of Spatiotemporal Physical Dynamics through Denoising Koopman Latent Dynamics](https://arxiv.org/abs/2611.04642) | 2611.04642 |  |  |
| [ChangeJEPA: Predict Before You Compare for Remote Sensing Change Detection](https://arxiv.org/abs/2611.05570) | 2611.05570 |  | Buddhi19/ChangeJEPA (announced, not public yet) |
| [Translate, then decide: asymptotic optimality of latent-space control in bistable systems](https://arxiv.org/abs/2611.05736) | 2611.05736 |  |  |
| [Drift-adaptive Representation Preservation for Domain-Incremental Learning](https://arxiv.org/abs/2611.06093) | 2611.06093 |  |  |
| [CAPE-JEPA - Cross-modal Adversarial Probabilistic Embedding JEPA](https://arxiv.org/abs/2611.06247) | 2611.06247 | [Proceedings of the British Machine Vision Conference 2026 2026](https://doi.org/10.5244/c.40.174) |  |
| [GuidedWAM: Training-Free Energy Guidance for World Action Models in Autonomous Driving](https://arxiv.org/abs/2611.07912) | 2611.07912 |  |  |
| [A Stochastic Latent Variable Generalization of Joint-Embedding Predictive Architectures](https://arxiv.org/abs/2611.09302) | 2611.09302 |  | [giakoumoglou/sjepa](https://github.com/giakoumoglou/sjepa) |
| [LO-World: Unified BEV Latent Modeling for Joint 4D Occupancy and LiDAR Forecasting](https://arxiv.org/abs/2611.11912) | 2611.11912 |  | [lzzzzzm/LO-World](https://github.com/lzzzzzm/LO-World) |
| [Benchmarking language models and agents for scientific reasoning in evolving materials laboratories](https://arxiv.org/abs/2611.12014) | 2611.12014 |  |  |
| [Market-Conditioned JEPA: Learning from Unpredictable Market Shocks](https://arxiv.org/abs/2611.13572) | 2611.13572 |  | [OpenFinMind/MC-JEPA](https://github.com/OpenFinMind/MC-JEPA) |
| [An Energy-Based Perspective on Machine Learning](https://arxiv.org/abs/2611.14383) | 2611.14383 |  |  |
| [OnlyAct: Extracting Action Representations from Foundation Models for World Models](https://arxiv.org/abs/2611.14420) | 2611.14420 |  | [runjiali-rl/onlyact](https://github.com/runjiali-rl/onlyact) |
| [RS-JEPA: Remote Sensing Joint-Embedding Predictive Architecture with Scan-Path Views for Cross-Sensor Image Retrieval](https://arxiv.org/abs/2611.14496) | 2611.14496 |  | [Tanishq251/RSJEPA](https://github.com/Tanishq251/RSJEPA) |
| [The Posterior-Prior Epistemic Gap: When World Model Imagination Fails to Carry Task-Relevant Signals](https://arxiv.org/abs/2611.14955) | 2611.14955 |  |  |
| [Same-State Pairs Make One JEPA Proof of the Platonic Representation Hypothesis Vacuous](https://arxiv.org/abs/2611.16182) | 2611.16182 |  |  |
| [Context-Predictive Low-Rank Adaptation for Face Presentation Attack Detection](https://arxiv.org/abs/2611.16534) | 2611.16534 |  | [aminuyusufmr/cp_jepa](https://github.com/aminuyusufmr/cp_jepa) |
| [ActWorld-JEPA: Action-Conditioned JEPA World Models Meet Latent Planning for End-to-End Autonomous Driving](https://arxiv.org/abs/2611.16579) | 2611.16579 |  | [adept-thu/ActWorld-JEPA](https://github.com/adept-thu/ActWorld-JEPA) |
| [Your Vision Foundation Model Is Secretly an EEG Foundation Model](https://arxiv.org/abs/2611.17031) | 2611.17031 |  |  |
| [HiVE-VQA: Hierarchical Interaction via Volumetric Embedding for Video Quality Assessment](https://arxiv.org/abs/2611.17146) | 2611.17146 |  | [RobHam99/HiVE-VQA](https://github.com/RobHam99/HiVE-VQA) |
| [Successive Convexification in Learned World Models for Safe Offline Planning](https://arxiv.org/abs/2611.19466) | 2611.19466 |  | [youngers2006/scwm](https://github.com/youngers2006/scwm) |
| [Func-JEPA: Learning a Sobolev Space of Functions as Latent Vectors](https://arxiv.org/abs/2611.19542) | 2611.19542 |  |  |
| [JEPA4R: Embodied JEPA World Models with 4D Point Planning](https://arxiv.org/abs/2611.19771) | 2611.19771 |  | [AIGeeksGroup/JEPA4R](https://github.com/AIGeeksGroup/JEPA4R) |
| [The Sense Paradigm for World Models](https://arxiv.org/abs/2611.19796) | 2611.19796 |  |  |
| [VISTA: A Framework for Vision-Informed Semantic Traffic Awareness](https://arxiv.org/abs/2611.20458) | 2611.20458 |  |  |
| [WTR-Drive: World-Task Decomposition with Structured Risk Supervision for End-to-End Driving](https://arxiv.org/abs/2611.20510) | 2611.20510 |  | [xingxing9013605/WTR-Drive](https://github.com/xingxing9013605/WTR-Drive) |
| [EviBridge: Encoding Predictive Visual Evidence for Proactive Interaction](https://arxiv.org/abs/2611.20916) | 2611.20916 |  |  |
| [Can a World Model Predict a Deepfake Video? A Consistency Margin Prior for Deepfake Detection](https://arxiv.org/abs/2611.21846) | 2611.21846 |  |  |
| [Escaping Latent Traps by Remembering: Training-Free Episodic Kernel Repulsion for World-Model Planning](https://arxiv.org/abs/2611.22470) | 2611.22470 |  |  |
| [Testing World Models on Actions They Have Never Seen: Held-Out Plans, Forecast Accuracy and Price Rules in Retail](https://arxiv.org/abs/2611.22537) | 2611.22537 |  | [karthik-iyer-au/M-JEPA](https://github.com/karthik-iyer-au/M-JEPA) |
| [Evolve in Panorama, Render in View: Panoramic World State Evolution for Video World Models](https://arxiv.org/abs/2611.22733) | 2611.22733 |  |  |
| [DOCK: Dual-Stream-Inspired Self-Supervised Object-Centric Representations Grounded in Robot Kinematics](https://arxiv.org/abs/2611.23578) | 2611.23578 |  |  |
| [Embodied Graph: A Relational World Model for Long-Horizon Tasks](https://arxiv.org/abs/2611.24115) | 2611.24115 |  |  |
| [Counterfactual World Models: JEPAs That Reason About "What If"](https://arxiv.org/abs/2611.24778) | 2611.24778 |  | [galilai-group/counterfactual-WM](https://github.com/galilai-group/counterfactual-WM)<br>[saikumaresh/counterfactual-world-model-lab](https://github.com/saikumaresh/counterfactual-world-model-lab) (unofficial)<br>[ozayyyy/ai-agent-security-evaluation-framework](https://github.com/ozayyyy/ai-agent-security-evaluation-framework) (unofficial) |
| [MV-JEPA: Post-Training Video Encoders for Cross-View Understanding](https://arxiv.org/abs/2611.25172) | 2611.25172 |  |  |
| [Search or Scoring? Diagnosing Why Visual World-Model Planners Fail](https://arxiv.org/abs/2611.25347) | 2611.25347 |  |  |
| [Stuck in Place: Stall Diagnosis and Remedies for JEPA Planners](https://arxiv.org/abs/2611.25415) | 2611.25415 |  | [jhlee0619/unstick](https://github.com/jhlee0619/unstick) |
| [LATER: Learning Action-Conditioned Temporal Evidence Retrieval for Predictive World Models](https://arxiv.org/abs/2611.25671) | 2611.25671 |  |  |
| [How to Effectively Manage the Energy in Residential Systems: Development and Comparison of Methods](https://arxiv.org/abs/2611.26412) | 2611.26412 |  | [EVERGi/treec-paper-results](https://github.com/EVERGi/treec-paper-results) |
| [Seeing Is Not Steering: Where Verifiable Reasoning Can Enter an End-to-End Driving Planner](https://arxiv.org/abs/2611.27638) | 2611.27638 |  |  |
| [What Test-Time Training Corrects in Latent World Models? A Slow-Fast Approach](https://arxiv.org/abs/2611.29453) | 2611.29453 |  |  |
| [From States to Dynamics: Detecting Rule Violations in OthelloGPT](https://arxiv.org/abs/2611.29715) | 2611.29715 |  | [dcowdcao/states-to-dynamics](https://github.com/dcowdcao/states-to-dynamics) |
| [World Models and the Law](https://arxiv.org/abs/2611.29899) | 2611.29899 |  |  |
| [JEPA-ICL: Progress-Aligned Latent Plans for In-Context Robotic Manipulation](https://arxiv.org/abs/2611.30516) | 2611.30516 |  |  |
| [Assembly-JEPA: Using World Models for Fine-Grained Industrial Image Verification](https://arxiv.org/abs/2611.30530) | 2611.30530 |  | [Michael-Hollmer/Assembly-JEPA](https://github.com/Michael-Hollmer/Assembly-JEPA) |
| [World Models as Native Latent Action Models](https://arxiv.org/abs/2611.30898) | 2611.30898 |  |  |
| [LeCellModel: Interpretable Density Estimation over the Gene Expression Manifold](https://arxiv.org/abs/2611.30955) | 2611.30955 |  | [gilk717/lecellmodel_paper](https://github.com/gilk717/lecellmodel_paper) |
| [Gaze World Model](https://arxiv.org/abs/2611.31836) | 2611.31836 |  |  |
| [JECT: Addressing the Context Shortcut in Joint-Embedding Predictive Learning for Chest CT](https://arxiv.org/abs/2611.31849) | 2611.31849 |  | [lukeingawesome/JECT](https://github.com/lukeingawesome/JECT) |
| [Interactive Neural Computers](https://arxiv.org/abs/2611.32811) | 2611.32811 |  |  |
| [Hybrid AI for AI-Native RAN Control: A Functional Perspective](https://arxiv.org/abs/2611.33035) | 2611.33035 |  | [pegahani/Hybrid-AI-RAN-Survey](https://github.com/pegahani/Hybrid-AI-RAN-Survey) |
| [SE-JEPA: Self-Evolving Latent World Models](https://arxiv.org/abs/2611.39434) | 2611.39434 |  | [Celveen/SE-JEPA](https://github.com/Celveen/SE-JEPA) |
| [Persistence Floors: What Copying the Last Frame Already Scores in World-Model Evaluation](https://arxiv.org/abs/2611.39709) | 2611.39709 |  |  |
| [Heart-JEPA:Learning Cross-View Representations for Cardiac MRI with Joint-Embedding Predictive Architectures](https://arxiv.org/abs/2611.40012) | 2611.40012 |  |  |
| [SupplyChain-JEPA: Pretraining a Predictive World Model for Supply Chain Operations](https://arxiv.org/abs/2611.40608) | 2611.40608 |  |  |
| [FlowOpt Policy: Learning to Optimize Actions with Flows](https://arxiv.org/abs/2611.40804) | 2611.40804 |  |  |
| [EchoWM: Learning Application Feedback for Rate-Preserving Carrier Sleep Control](https://arxiv.org/abs/2611.40939) | 2611.40939 |  |  |
| [Measuring the Planner in Latent World Model Evaluation](https://arxiv.org/abs/2611.41001) | 2611.41001 |  | [HCPLab-SYSU/RM-CEM](https://github.com/HCPLab-SYSU/RM-CEM) |
| [Four Logged Interactions for Control of New Shapes: A Frozen Vision-Language Model Meets Latent World Models](https://arxiv.org/abs/2611.41017) | 2611.41017 |  | [HCPLab-SYSU/PREP](https://github.com/HCPLab-SYSU/PREP) |
| [U-JEPA: A Predictive Framework for Multimodal Alignment and Pretraining](https://arxiv.org/abs/2611.41048) | 2611.41048 |  |  |
| [ForeSay: Reading World-Model Predictions with Language](https://arxiv.org/abs/2611.41120) | 2611.41120 |  | [HCPLab-SYSU/ForeSay](https://github.com/HCPLab-SYSU/ForeSay) |
| [EO-JEPA: Learning Long-Horizon Dynamics of Earth Observation](https://arxiv.org/abs/2611.41220) | 2611.41220 |  |  |
| [Ref-Renderer: Beyond Geometric Proxies for Appearance-Aware Video Worlds](https://arxiv.org/abs/2611.41277) | 2611.41277 |  | [Aawangas/ref-renderer](https://github.com/Aawangas/ref-renderer) |
| [Sparse Autoencoders Reveal Interpretable Egocentric State-Change Features in Frozen V-JEPA Representations](https://arxiv.org/abs/2611.41299) | 2611.41299 |  |  |
| [Masking by Design: Component-Conditioned Pretraining for User Interfaces](https://arxiv.org/abs/2611.41319) | 2611.41319 |  |  |
| [Blur2Dynamics: Adapting Video Encoders to Infer Latent-Video Features from a Single Blurred Image](https://arxiv.org/abs/2611.41561) | 2611.41561 |  |  |
| [Large Language and Vision-Language Models as World Models: A Survey](https://arxiv.org/abs/2612.00190) | 2612.00190 | [Findings of the Association for Computational Linguistics: IJCNLP-AACL 2026 2026](https://doi.org/10.18653/2026.findings-aacl.80) |  |
| [WM-TRUST: Beyond Perceptual Fidelity, Auditing World Model Trustworthiness and Causal Consistency](https://arxiv.org/abs/2612.00270) | 2612.00270 |  | [yagmurtrkmn/WM-Trust](https://github.com/yagmurtrkmn/WM-Trust) |
| [EvoGauss: A Multimodal Structured Gaussian Evolution World Model For Occupancy Forecasting and Planning](https://arxiv.org/abs/2612.00716) | 2612.00716 |  | [EmiyaNing/EvoGauss](https://github.com/EmiyaNing/EvoGauss) |
| [Video-PiD: One-Step High Resolution Streaming Pixel Diffusion Renderer for Video World Models](https://arxiv.org/abs/2612.01206) | 2612.01206 |  |  |
| [CardiacJEPA: Structure-Aware Joint Embedding Prediction for Cardiac Representation Learning](https://arxiv.org/abs/2612.01209) | 2612.01209 |  |  |
| [Model Predictive Control with Spatial Semantic Pointers](https://arxiv.org/abs/2612.02137) | 2612.02137 |  |  |
| [PILOT: Privileged-Information Learning Over Textual Simulation for Video Moment Retrieval](https://arxiv.org/abs/2612.03618) | 2612.03618 |  |  |
| [The Inactivity Shortcut: Improving Physics Rewards and Metrics in Inference-Time Scaling for Video Generation](https://arxiv.org/abs/2612.04640) | 2612.04640 |  |  |
| [HiDi: Long-Horizon World Model Pretraining in High-Dimensional Semantic Space](https://arxiv.org/abs/2612.04834) | 2612.04834 |  | TODO/hidi (announced, not public yet) |
| [PhotonJEPA: Self-Supervised Learning in Low Light with Single-Photon Cameras](https://arxiv.org/abs/2612.04983) | 2612.04983 |  |  |
| [Localizing Temporal Errors in AI-Generated Videos via JEPA Predictive Inconsistency](https://arxiv.org/abs/2612.05238) | 2612.05238 |  |  |
| [HieraJEPA: Hierarchical Joint-Embedding Predictive Architecture for Domain-Adaptive Object Detection](https://arxiv.org/abs/2612.05262) | 2612.05262 |  |  |
| [Biomedical Self-Supervised Learning using Sequential and Action-Conditioned Prediction: A Proof of Concept in Histopathology](https://arxiv.org/abs/2612.05651) | 2612.05651 |  | [lischilpp/seq-jepa-dense](https://github.com/lischilpp/seq-jepa-dense) |
| [Scaling Laws for End-to-End LeVJEPA Pretraining: Compute- and Data-Efficient Representation Learning](https://arxiv.org/abs/2612.06223) | 2612.06223 |  |  |
| [Training Expressive Video Diffusion World Models from Scratch in Under 50 GPU Hours](https://arxiv.org/abs/2612.06312) | 2612.06312 |  | [PLAN-Lab/WDDQ](https://github.com/PLAN-Lab/WDDQ) |
| [THING: Driving Frozen Vision-Based Robot Policies by Active Touch](https://arxiv.org/abs/2612.09138) | 2612.09138 |  |  |
| [Out of Sight, Out of Place: Colour Survives Occlusion in Video-Language Models, Location Does Not](https://arxiv.org/abs/2612.09192) | 2612.09192 |  | [GiulioTrovato/OutOfSightOutOfPlace](https://github.com/GiulioTrovato/OutOfSightOutOfPlace) |
| [Upshot: Measuring and Repairing Action Consequences in Game World Models](https://arxiv.org/abs/2612.09260) | 2612.09260 |  |  |
| [LURIA: Cognition-Aware Anatomy-Guided JEPA for Neurodegenerative Representation Learning](https://arxiv.org/abs/2612.09329) | 2612.09329 |  |  |
| [Acting Without Knowing: Multimodal Models Do Not Yet Understand the Consequences of Their Actions](https://arxiv.org/abs/2612.10187) | 2612.10187 |  | [vp-2026/virtual_physics](https://github.com/vp-2026/virtual_physics) |
| [Bridge-WAM: Bridging Predictive World Modeling and One-Step Vision-Language-Action Control](https://arxiv.org/abs/2612.10340) | 2612.10340 |  |  |
| [Realistic but Not Reactive? Decomposing How Learned World Models Predict the Effects of an Agent's Actions on Other Actors](https://arxiv.org/abs/2612.11367) | 2612.11367 |  | [gensyn-ai/realistic-not-reactive](https://github.com/gensyn-ai/realistic-not-reactive) |
| [Rethinking Tabular Foundation Models for Decision Making with Enterprise Data: Ontology Renormalization for Transferable Representations](https://arxiv.org/abs/2612.11450) | 2612.11450 |  |  |
| [LLMs Hallucinate by Construction: The Neuroscience of Confabulation, Cortical Mitosis and Strange Dreams](https://arxiv.org/abs/2612.11563) | 2612.11563 |  |  |
| [One Touch, Two Futures: Counterfactual Evaluation and Calibration for Contact World Models](https://arxiv.org/abs/2612.11970) | 2612.11970 |  |  |
| [RoboAct-WorldVLA: Reinforcing Action Generation with a Latent Action-Understanding World Model](https://arxiv.org/abs/2612.12818) | 2612.12818 |  |  |
| [MoBridge: Learning Transferable Latent Actions for Cross-Embodiment World Modeling](https://arxiv.org/abs/2612.13011) | 2612.13011 |  | [sagileo/MoBridge](https://github.com/sagileo/MoBridge) |
| [vla-hip: Real-Time Vision-Language-Action Inference on an AMD APU with HIP Kernels and Reference-Gated Numerics](https://arxiv.org/abs/2612.13120) | 2612.13120 |  | [rocPAI-Forge/vla-hip](https://github.com/rocPAI-Forge/vla-hip) |
| [JanusWorld: Your World Generator is Also a World Memorizer](https://arxiv.org/abs/2612.13205) | 2612.13205 |  |  |
| [Height-Aware World Modeling for Continuous Vision-and-Language Navigation](https://arxiv.org/abs/2612.13264) | 2612.13264 |  |  |
| [Learning Generalist CT Representations through Heterogeneous Multi-Model Distillation](https://arxiv.org/abs/2612.13337) | 2612.13337 |  |  |
| [GAIT: Verifying AI Agents' Conduct Against Their Declared Intent with Goal-Conditioned World Models and Anytime-Valid Tests](https://arxiv.org/abs/2612.14080) | 2612.14080 |  | [comidan/agent-gait](https://github.com/comidan/agent-gait) |
| [Replacing QKV with a Comparison Operator](https://arxiv.org/abs/2612.14672) | 2612.14672 |  |  |
| [Running a Lap Until LLMs Output the Same Word: Language Models Converge Faster and More Directly Than Humans in As One](https://arxiv.org/abs/2612.15785) | 2612.15785 |  |  |
| [QuadGlyph-JEPA: Visual Market Encodings, Matched Pretraining Controls, and an Empirical Test of Target Alignment on Listed Equities](https://arxiv.org/abs/2612.16795) | 2612.16795 |  | [mohankreddy/quadglyph-jepa](https://github.com/mohankreddy/quadglyph-jepa) |
| [Planning Far by Imagining Near: Long-Horizon Control with Short-Horizon World Models](https://arxiv.org/abs/2612.20149) | 2612.20149 |  |  |
| [JEPO: Preference Optimization for the Latent Ranking of Joint-Embedding Predictive Architectures](https://arxiv.org/abs/2612.21055) | 2612.21055 |  | [baoware/jepo](https://github.com/baoware/jepo) |
| [Don't Shoot from One End: A Preplay Planner for Frozen JEPA World Models](https://arxiv.org/abs/2612.21260) | 2612.21260 |  | [Zihan-Zoe/PreplayWM](https://github.com/Zihan-Zoe/PreplayWM) |
| [Physics-Aware World Model and Grouped MPPI Control for Product Firing Quality in a Roller Kiln Physics Twin](https://arxiv.org/abs/2612.21472) | 2612.21472 |  |  |
| [ReWAM: A Unified Framework for Representation-Centric Analysis of World-Action Modeling](https://arxiv.org/abs/2612.22746) | 2612.22746 |  | [AFARI-Research/ReWAM](https://github.com/AFARI-Research/ReWAM) |
| [Human, Meta-Human, Humanoid: One Small Step Toward Scaling Whole-Body Dexterous Humanoid Data from Third-Person Videos](https://arxiv.org/abs/2612.23185) | 2612.23185 |  |  |
| [From Offline Trajectories to Online Adaptation: A Multimodal JEPA Pretraining Study on Pokemon Red](https://arxiv.org/abs/2612.24160) | 2612.24160 |  | [sirCamp/jepa-pokemon-red](https://github.com/sirCamp/jepa-pokemon-red) |
| [Internalizing Sensorimotor Foresight Without Goal Images: Brain-Inspired Goal-Free Predictive JEPA Approaches Calibrated Visual Subgoal Ceilings](https://arxiv.org/abs/2612.24257) | 2612.24257 |  |  |
| [Action as anchor: Constructing global structure through closed loops from the inside-out](https://arxiv.org/abs/2612.24276) | 2612.24276 |  | [0AegisShield0/Action-anchored-code-from-inside-out](https://github.com/0AegisShield0/Action-anchored-code-from-inside-out) |
| [Orderbench: A Unified Benchmark for Temporal and Causal Reasoning Across Multimodal, World-Model, and Embodied AI Systems](https://arxiv.org/abs/2612.24283) | 2612.24283 |  |  |
| [BADAS-3-Edge: A Driving World Model That Runs on the Dashcam](https://arxiv.org/abs/2612.25011) | 2612.25011 |  |  |
| [Beyond Token Counts: Efficient Video Encoding Across Tasks](https://arxiv.org/abs/2612.26345) | 2612.26345 |  |  |
| [Low-Rank Camera Removal for Foundation-Model Gait Recognition](https://arxiv.org/abs/2612.26682) | 2612.26682 |  |  |
| [Compress the Observation, Not the Representation: Context-Level Information Bottleneck for JEPA](https://arxiv.org/abs/2612.26729) | 2612.26729 |  |  |
| [PAWM+: A Policy-Agnostic Plug-in World Model for Generalist Production Scheduling via Latent Action Imagination](https://arxiv.org/abs/2612.26977) | 2612.26977 |  | [archerlzy123/PAWM-plus](https://github.com/archerlzy123/PAWM-plus) |
| [HandLoop: A Vision-in-the-Loop Trajectory World Model for 3D Hand Motion Reconstruction](https://arxiv.org/abs/2612.27022) | 2612.27022 |  |  |
| [JEPA-SIM: Render-Free Closed-Loop Driving Simulation](https://arxiv.org/abs/2612.27831) | 2612.27831 |  | [ZYT-AIM/jepa-sim](https://github.com/ZYT-AIM/jepa-sim) |
| [Pose-JEPA: Learning Pose-Grounded Representation for Latent World Models](https://arxiv.org/abs/2612.27869) | 2612.27869 |  |  |
| [UX-JEPA: Dense Features and World Modeling for Variable-Rate User Web Sessions](https://arxiv.org/abs/2612.28897) | 2612.28897 |  |  |
| [Training Thermodynamic Language Models for Code by Semantic Mutational Learning](https://arxiv.org/abs/2612.29391) | 2612.29391 |  |  |
| [Self-Sparsifying Representations in Joint-Embedding Predictive Architectures](https://arxiv.org/abs/2612.29447) | 2612.29447 |  | [mbzuai-oryx/S2-JEPA](https://github.com/mbzuai-oryx/S2-JEPA) |
| [How World Models Misjudge Actions: A Case Study of LeWM](https://arxiv.org/abs/2612.32755) | 2612.32755 |  |  |
| [ChangeJEPA: Learning and Planning in the Space of Changes](https://arxiv.org/abs/2612.32781) | 2612.32781 |  | 1e12Leon/ChangeJEPA (announced, not public yet) |
| [ALWM: Accessible Latent World Modeling for Video Event Prediction](https://arxiv.org/abs/2612.32982) | 2612.32982 |  | [wdqqdw/ALWM](https://github.com/wdqqdw/ALWM) |
| [Diving in Pairs: Probing-Driven Injection for Difference Perception in MLLMs](https://arxiv.org/abs/2612.33419) | 2612.33419 |  | [zhengrongz/DAVEI](https://github.com/zhengrongz/DAVEI) |
| [MedDriftWM: One-Step Medical World Models via Multi-Positive Drifting for Treatment Planning](https://arxiv.org/abs/2612.33778) | 2612.33778 |  |  |
| [Do World Models Help Vision Language Models Anticipate Driving Risks](https://arxiv.org/abs/2612.34715) | 2612.34715 |  |  |
| [Closer is not always better: evaluating latent predictions for video world models](https://arxiv.org/abs/2612.35131) | 2612.35131 |  |  |
| [Evaluating Direct and Latent Fallback Predictors in Budget-Constrained, Anticipatory Tool-Based Simulation Question Answering](https://arxiv.org/abs/2612.35256) | 2612.35256 |  | [kauroy1994/anticipatory-simulation-qa](https://github.com/kauroy1994/anticipatory-simulation-qa) |
| [One Object, Many Forms: Equivariant Object Representations in Vision Foundation Models via Post-Training](https://arxiv.org/abs/2612.35491) | 2612.35491 |  |  |
| [Scaling Reinforcement Learning in World Models for Generalist Embodied Agents](https://arxiv.org/abs/2612.35592) | 2612.35592 |  |  |
| [Deconstructing Time-Series Foundation Model: From Architecture to Attribution](https://arxiv.org/abs/2612.35789) | 2612.35789 |  |  |
| [Self-Persisting Prompt Injection and Suffix-Cache Staleness in Context Language Models](https://arxiv.org/abs/2612.36131) | 2612.36131 |  |  |
| [Mira-Action: Canonical Visual Action Maps for Robotic World Models](https://arxiv.org/abs/2612.36781) | 2612.36781 |  |  |
| [MemReVeil: Agentic Predictive Multimodal Memory with Recursive Self-Improvement for Out-of-Sight Video Generation](https://arxiv.org/abs/2612.38307) | 2612.38307 |  |  |
| [ERP-JEPA: A Latent World Model for Planning in Enterprise Software](https://arxiv.org/abs/2612.38630) | 2612.38630 |  | RuntimeAgentlabs/ERP-JEPA (announced, not public yet) |
| [SAIL-JEPA: Bounded Latent Cost Augmentation for Nonlinear Predictive Control of Autonomous Sailboats under Plant Mismatch](https://arxiv.org/abs/2612.39384) | 2612.39384 |  | [cdistante/sail-jepa](https://github.com/cdistante/sail-jepa) |
| [H&E Meets IHC: A Registered Breast Cancer Dataset and Correspondence-Guided Multi-Stain Learning](https://arxiv.org/abs/2612.41145) | 2612.41145 |  |  |
| [Beyond Full Rank: Jacobian Volume Inversion in Gaussianized JEPAs](https://arxiv.org/abs/2612.41268) | 2612.41268 |  | [cango91/beyond-full-rank](https://github.com/cango91/beyond-full-rank) |
| [Learning to Trade Efficiently with Financial World Models](https://arxiv.org/abs/2612.41421) | 2612.41421 |  |  |
| [DopplerJEPA: Doppler-Informed Joint-Embedding Predictive Architecture for mmWave-Based Human Pose Estimation](https://arxiv.org/abs/2612.43888) | 2612.43888 |  |  |
| [TabJEPA: Learning Whom to Match for Synthetic Tabular Generation](https://arxiv.org/abs/2612.44082) | 2612.44082 |  | [samfallahian/tab-jepa](https://github.com/samfallahian/tab-jepa) |
| [JEPA's Last Exam: Benchmarking Decision-Relevant Distinctions in World Models](https://arxiv.org/abs/2612.45727) | 2612.45727 |  | [openhe-hub/jepa-le](https://github.com/openhe-hub/jepa-le) |
| [vNeuro: Foundation for EEG Vision Models](https://arxiv.org/abs/2612.46051) | 2612.46051 |  |  |
| [BAAI REAL: A Unified Evaluation Framework for Physical AI in Real-World Applications](https://arxiv.org/abs/2612.46224) | 2612.46224 |  |  |
| [Task-Oriented Cross-Layer Adaptive Residual Enhancement for EEG Foundation Models](https://arxiv.org/abs/2612.46309) | 2612.46309 |  |  |
| [Cross-Patient Concept Views for Surgical Vision Encode](https://arxiv.org/abs/2612.46327) | 2612.46327 |  |  |
| [More Information Can Worsen Alignment in Spectral JEPAs](https://arxiv.org/abs/2612.46358) | 2612.46358 |  |  |
| [On JEPA Isotropy](https://arxiv.org/abs/2612.47036) | 2612.47036 |  | [thermau5/on-jepa-isotropy](https://github.com/thermau5/on-jepa-isotropy) |
| [ATLAS: Per-Terminal Agentic Uplink Scheduling for LEO Direct-to-Satellite IoT](https://arxiv.org/abs/2612.47128) | 2612.47128 |  |  |
| [Learning the dynamics of clinical trajectories during hospitalization](https://arxiv.org/abs/2612.47620) | 2612.47620 |  |  |
| [Prediction Error Is Not Change: What Teaches a World Model to Notice That the World Changed](https://arxiv.org/abs/2612.48619) | 2612.48619 |  |  |
| [HEP-JEPA2: Dissecting Self-supervised Latent Prediction for Collider Physics](https://arxiv.org/abs/2612.48890) | 2612.48890 |  | [Jai2500/hep-jepa2](https://github.com/Jai2500/hep-jepa2) |
| [FR-Score: The Context-Dependent Decision Value of Prediction-Error Interactions in Visual World-Model Planning](https://arxiv.org/abs/2612.49636) | 2612.49636 |  |  |
| [One Objective Is Not Enough: Benchmarking Complementary Learning Objectives for Robust World Models](https://arxiv.org/abs/2612.49893) | 2612.49893 |  |  |
| [From Sparse Physical Labels to Dense Latent Distance Geometry: Calibrating JEPA with Internal Relation Sources](https://arxiv.org/abs/2612.50135) | 2612.50135 |  | alueas42-oss/jepa-relation-geometry (announced, not public yet) |
| [OROS-3D: Adapting a Forest Foundation Model to Sparse Airborne LiDAR on Steep Terrain](https://arxiv.org/abs/2612.50326) | 2612.50326 |  |  |
| [NYU-FrodoBots-27K: A Large-Scale Dataset and Benchmark for Critical Events in Sidewalk Navigation](https://arxiv.org/abs/2612.50803) | 2612.50803 |  |  |
| [LaFree World Model: Label-Free Pretraining for Action-Conditioned JEPA World Models](https://arxiv.org/abs/2612.51122) | 2612.51122 |  |  |

## Robotics and aerial applications

World models used on robots, drones, underwater vehicles and in driving, e.g. DINO-WM, SkyJEPA, DroneWAM, AquaJEPA.

| Paper | arXiv | Published | Code |
|---|---|---|---|
| [NeuroBEM: Hybrid Aerodynamic Quadrotor Model](https://arxiv.org/abs/2106.08015) | 2106.08015 | [RSS 2021](https://doi.org/10.15607/RSS.2021.XVII.042) |  |
| [KNODE-MPC: A Knowledge-based Data-driven Predictive Control Framework for Aerial Robots](https://arxiv.org/abs/2109.04821) | 2109.04821 | [IEEE RA-L 2022](https://doi.org/10.1109/LRA.2022.3144787) |  |
| [Neural-Fly Enables Rapid Learning for Agile Flight in Strong Winds](https://arxiv.org/abs/2205.06908) | 2205.06908 | [Science Robotics 2022](https://doi.org/10.1126/scirobotics.abm6597) | [aerorobotics/neural-fly](https://github.com/aerorobotics/neural-fly) |
| [DINO-WM: World Models on Pre-trained Visual Features enable Zero-shot Planning](https://arxiv.org/abs/2411.04983) | 2411.04983 | [ICML 2025](https://proceedings.mlr.press/v267/zhou25t.html) | [gaoyuezhou/dino_wm](https://github.com/gaoyuezhou/dino_wm)<br>[liuchangjie7/DINO-WM-Metadrive](https://github.com/liuchangjie7/DINO-WM-Metadrive) (unofficial) |
| [Dream to Fly: Model-Based Reinforcement Learning for Vision-Based Drone Flight](https://arxiv.org/abs/2501.14377) | 2501.14377 | [ICRA 2026](https://doi.org/10.1109/ICRA57385.2026.11695931) |  |
| [Active Inference-Driven World Modeling for Adaptive UAV Swarm Trajectory Design](https://arxiv.org/abs/2601.12939) | 2601.12939 | [ICASSP 2026 - 2026 IEEE International Conference on Acoustics, Speech and Signal Processing (ICASSP) 2026](https://doi.org/10.1109/icassp55912.2026.11465094) |  |
| [Flying by Inference: Active Inference World Models for Adaptive UAV Swarms](https://arxiv.org/abs/2604.27935) | 2604.27935 |  |  |
| [SkyJEPA: Learning Long-Horizon World Models for Zero-Shot Sim-to-Real Control of Quadrotors](https://arxiv.org/abs/2606.23444) | 2606.23444 |  |  |
| [AquaJEPA: An Action-Conditioned Multimodal JEPA Family for Underwater Robot Dynamics](https://arxiv.org/abs/2607.29393) | 2607.29393 |  |  |
| [JEPLO: Joint-Embedding Predictive Learning for LiDAR-Based Legged Locomotion](https://arxiv.org/abs/2609.15770) | 2609.15770 |  | [ASIG-X/JEPLO](https://github.com/ASIG-X/JEPLO) |
| [DroneWAM: Efficient World Action Model for Drone Visual Navigation](https://arxiv.org/abs/2609.33148) | 2609.33148 |  | [1e12Leon/DroneWAM](https://github.com/1e12Leon/DroneWAM) |
| [AD-E2E-JEPA: A Joint-Embedding Predictive Architecture For End-to-End Autonomous Driving](https://arxiv.org/abs/2609.34085) | 2609.34085 |  | [HaoranZhuExplorer/AD-E2E-JEPA](https://github.com/HaoranZhuExplorer/AD-E2E-JEPA) |
| [RoboJEPA: Scaling Robotic Latent World Models](https://arxiv.org/abs/2610.10515) | 2610.10515 |  | [facebookresearch/robo_jepa](https://github.com/facebookresearch/robo_jepa) |
| [RynnWorld-Latent: A Cross-Embodiment World Model Conditioned on Universal Latent Actions](https://arxiv.org/abs/2610.36791) | 2610.36791 |  | [alibaba-damo-academy/RynnWorld-Latent](https://github.com/alibaba-damo-academy/RynnWorld-Latent) |
| [Neural Compression of Long ADMM Trajectory for Multiparametric Quadratic Program](https://arxiv.org/abs/2610.38079) | 2610.38079 |  | [SOLARIS-JHU/TQPNet](https://github.com/SOLARIS-JHU/TQPNet) |
| [SaiVLA-JEPA: Evaluating Future Latent Prediction in JEPA-Conditioned VLA Control](https://arxiv.org/abs/2610.38508) | 2610.38508 |  |  |
| [OpenFlyV2: An onboard vision-language-action model for aerial perception and navigation](https://arxiv.org/abs/2610.39287) | 2610.39287 |  | [Ideal-ljl/AeroBrain](https://github.com/Ideal-ljl/AeroBrain) |
| [Continuous-Action World Models: Learning Cross-Embodiment Spatiotemporal Dynamics Priors](https://arxiv.org/abs/2610.40401) | 2610.40401 |  |  |
| [OpenNWM: A Generalist Navigation World Model with Latent Action Pretraining](https://arxiv.org/abs/2611.01844) | 2611.01844 |  | [OpenSpace-Lab/OpenNWM](https://github.com/OpenSpace-Lab/OpenNWM) |
| [MKD2World: A Typed Spatial MarkDown World Model For Web Agents](https://arxiv.org/abs/2611.06544) | 2611.06544 |  | [OmniAI-Lab-CUHKSZ/MKD2World](https://github.com/OmniAI-Lab-CUHKSZ/MKD2World) |
| [Motion-guided Contrastive Regularization For Latent World Models](https://arxiv.org/abs/2611.06901) | 2611.06901 |  |  |
| [PlayGen2: Learning Real-Time Playable Worlds with Explicit 3D State](https://arxiv.org/abs/2611.07867) | 2611.07867 |  | [MajorDavidZhang/PlayGen-2](https://github.com/MajorDavidZhang/PlayGen-2) |
| [GPWM: Modeling the World as 3D Particle Motion](https://arxiv.org/abs/2611.08338) | 2611.08338 |  |  |
| [Extended Model-Based Learned Inertial Odometry](https://arxiv.org/abs/2611.09584) | 2611.09584 | [ICUAS 2026](https://doi.org/10.1109/ICUAS69441.2026.11598619) | [SasaKuruppuarachchi/Ex-IMO](https://github.com/SasaKuruppuarachchi/Ex-IMO) |
| [WorldFoundry: Towards Unified Infrastructure for World Intelligence](https://arxiv.org/abs/2611.10771) | 2611.10771 |  | [OpenEnvision/WorldFoundry](https://github.com/OpenEnvision/WorldFoundry) |
| [ScanDreamer: A Map-Grounded World Model for Quadrotor Navigation](https://arxiv.org/abs/2611.11605) | 2611.11605 |  | [WANGSHUAIzzzz/ScanDreamer](https://github.com/WANGSHUAIzzzz/ScanDreamer) |
| [Action Representation for Spatial Generalization in Robot World Models](https://arxiv.org/abs/2611.11869) | 2611.11869 |  |  |
| [Compass 1: Towards Open-World and Persistent Embodied Navigation from Monocular RGB Videos](https://arxiv.org/abs/2611.12087) | 2611.12087 |  | [OpenDriveLab/Compass](https://github.com/OpenDriveLab/Compass) |
| [DeRep: Learning Depth Representations for End-to-End Navigation in Cluttered Environments](https://arxiv.org/abs/2611.13499) | 2611.13499 |  |  |
| [CommJEPA: When Predictive Representation Learning Meets Wireless Intelligence](https://arxiv.org/abs/2611.14961) | 2611.14961 |  |  |
| [Test-Time Selective Adaptation for Cross-Modal UAV Object Tracking with Token Shift](https://arxiv.org/abs/2611.15059) | 2611.15059 |  |  |
| [APG-Planner: Learning Vision-Based High-Speed Trajectory Planning via Analytic Policy Gradient](https://arxiv.org/abs/2611.15296) | 2611.15296 |  |  |
| [Empowering AI towards 6G: Realistic UAV Channel Data Acquisition using Open-Source Solutions](https://arxiv.org/abs/2611.16644) | 2611.16644 | [2026 IEEE 103rd Vehicular Technology Conference (VTC2026-Spring) 2026](https://doi.org/10.1109/vtc2026-spring68026.2026.11756739) |  |
| [Policy-Conditioned Koopman Representations for Parameterized Closed-Loop Systems](https://arxiv.org/abs/2611.18451) | 2611.18451 |  | [kirangkrishnan/Parameterized-Koopman](https://github.com/kirangkrishnan/Parameterized-Koopman) |
| [Real-Time Air Pollution Monitoring and Tracking via Adaptive Density-Driven Multi-UAV Coordination](https://arxiv.org/abs/2611.19703) | 2611.19703 |  |  |
| [JEPTERA: A Platform Agnostic JEPA-Assisted Model Predictive Planner for Urban UAV Navigation](https://arxiv.org/abs/2611.20593) | 2611.20593 |  |  |
| [Hierarchical Regime-Conditioned Dynamics for Spatiotemporal Graphs](https://arxiv.org/abs/2611.20835) | 2611.20835 |  | [JerBaf/HERON](https://github.com/JerBaf/HERON) |
| [JointGV: Structure-Aware Correction of Visual World Models with Parallel Graph Dynamics for Long-Horizon Modeling](https://arxiv.org/abs/2611.22543) | 2611.22543 |  | JasonLvernex/Joint_Graph_Vedio_Latent_Dynamic_World_Model (announced, not public yet) |
| [Fly as Instructed: Refining World-Action Policies for UAV Vision-Language Navigation](https://arxiv.org/abs/2611.22883) | 2611.22883 |  |  |
| [A Hierarchical Onboard Vision-Language-Navigation Framework for Aerial Robots in Complex Environments](https://arxiv.org/abs/2611.23930) | 2611.23930 | [IEEE T-RO 2026](https://doi.org/10.1109/tro.2026.3754505) |  |
| [JEPA Dots: Dual-Latent World Model for Language-Guided Robot Control](https://arxiv.org/abs/2611.24062) | 2611.24062 |  |  |
| [CommDreamer: Radio-Geometric World Models for Mapless Cellular-Connected UAV Trajectory Planning](https://arxiv.org/abs/2611.24244) | 2611.24244 |  |  |
| [PsyWorld: Profile-Conditioned World Modeling for Human Behavior Prediction](https://arxiv.org/abs/2611.24999) | 2611.24999 |  |  |
| [DeoPC: Data-Enabled Output-Feedback Predictive Control for State Regulation](https://arxiv.org/abs/2611.25465) | 2611.25465 |  |  |
| [LeCompass: Task-Level Execution through State-Indexed Interfaces](https://arxiv.org/abs/2611.25679) | 2611.25679 |  |  |
| [SenseAlign: Learning Decision-Aligned Predictive Representations for Active Urban Sensing with UAVs](https://arxiv.org/abs/2611.26109) | 2611.26109 |  |  |
| [One Prior, Two Dynamics: Repurposing Video Diffusion Transformers for Self-Supervised Latent Action Learning](https://arxiv.org/abs/2611.26617) | 2611.26617 |  | [showlab/o2laf](https://github.com/showlab/o2laf) |
| [Prompt-Consistent Cross-View Object Geo-Localization](https://arxiv.org/abs/2611.29312) | 2611.29312 |  | [Sunny-Fresher/CVOGL-MO](https://github.com/Sunny-Fresher/CVOGL-MO) |
| [Can Multimodal Fusion MakeSense for Embodied Vision in Degraded Sensing?](https://arxiv.org/abs/2611.30836) | 2611.30836 |  |  |
| [Learning Agent States for Latent Action Modeling](https://arxiv.org/abs/2611.32017) | 2611.32017 |  | [Mid-Push/Agent-State-LAM](https://github.com/Mid-Push/Agent-State-LAM) |
| [PhysRF-WorldJEPA: Transforming Heterogeneous Large Language Models into Manifold-Decoupled Millimeter-Wave Radar World Models](https://arxiv.org/abs/2611.32113) | 2611.32113 |  |  |
| [Relation Before Action: Explicit Relation Modeling for Latent Action Pretraining](https://arxiv.org/abs/2611.32226) | 2611.32226 |  |  |
| [DexWAC: A Unified World-Actor-Critic Model for Dexterous Robot Manipulation](https://arxiv.org/abs/2611.32654) | 2611.32654 |  |  |
| [Learning World Models through Contrastive Identification of Actions](https://arxiv.org/abs/2611.32776) | 2611.32776 |  |  |
| [Model Predictive Control of a Multirotor UAV with a Cable-Suspended Payload: A Comparison of Shifted and Transformer-Based Warm Starts](https://arxiv.org/abs/2611.33514) | 2611.33514 |  |  |
| [Normalizing Flows are Capable World Models](https://arxiv.org/abs/2611.33872) | 2611.33872 |  | [GMLR-Penn/nfwm](https://github.com/GMLR-Penn/nfwm) |
| [Ask to Land: Learning a Mask-Conditioned Open-Vocabulary Landing Policy via Differentiable Physics](https://arxiv.org/abs/2611.34020) | 2611.34020 | [IEEE RA-L 2026](https://doi.org/10.1109/lra.2026.3742269) |  |
| [A Simple Yet Effective Agent for Open-World Aerial Object Search](https://arxiv.org/abs/2611.34115) | 2611.34115 |  | [beilu-zhuma/SimpleUAV](https://github.com/beilu-zhuma/SimpleUAV) |
| [RTWM: Real-Trace World Models for Multi-UAV Edge Computing Networks](https://arxiv.org/abs/2611.39025) | 2611.39025 |  |  |
| [Neural Differential Flatness with Learned Inverse Mappings for Feasible Trajectory Optimization](https://arxiv.org/abs/2611.39391) | 2611.39391 |  |  |
| [Encoder-only Efficient UAV Control and Obstacle Avoidance through Environmental Dynamics and Epistemic Surprisal](https://arxiv.org/abs/2611.40010) | 2611.40010 |  |  |
| [AeroSkill: From Composable Skills to Long-Horizon Aerial Autonomy](https://arxiv.org/abs/2611.40566) | 2611.40566 |  |  |
| [EZCAM: Data, Benchmark, and Policy for Embodied Photography](https://arxiv.org/abs/2611.40699) | 2611.40699 |  | [SHAILAB-IPEC/EZCAM](https://github.com/SHAILAB-IPEC/EZCAM) |
| [FaB-Fly: Foresight and Backtracking for Aerial Vision-and-Language Navigation](https://arxiv.org/abs/2612.01211) | 2612.01211 |  |  |
| [AeroOcc: Geometry-Aware 4D Occupancy Generation for Aerial World Modeling](https://arxiv.org/abs/2612.01672) | 2612.01672 |  |  |
| [WAVE-Nav: Weather-Aware Visual Forecasting for UAV Object Navigation](https://arxiv.org/abs/2612.03100) | 2612.03100 |  |  |
| [Mid-JEPA: Learning Representations and Control through Multiscale Goal Decomposition](https://arxiv.org/abs/2612.03235) | 2612.03235 |  |  |
| [T2S-MPC: Real-Time Online Adaptive Model Predictive Control for Continuously Changing Dynamics](https://arxiv.org/abs/2612.03242) | 2612.03242 |  |  |
| [AeroChrono: A Geometry-Guided Temporal Vision-Language-Action Model for Fine-Grained UAV Flight](https://arxiv.org/abs/2612.03337) | 2612.03337 |  |  |
| [CasCE: Modeling Event-Controlled Community Evolution for Information Popularity Prediction](https://arxiv.org/abs/2612.03879) | 2612.03879 |  |  |
| [SpatioSight: From Motion Intent to Spatially Informed Flight Actions for Aerial Vision-Language Navigation](https://arxiv.org/abs/2612.04110) | 2612.04110 |  |  |
| [JudgeJEPA: Outcome-Aware Latent World Modeling via Group-Relative Feedback](https://arxiv.org/abs/2612.04116) | 2612.04116 |  |  |
| [GeXCo: Geometry-Aware World Model Conditioning for Biplanar X-ray-to-CT Reconstruction](https://arxiv.org/abs/2612.05724) | 2612.05724 | [IEEE Transactions on Medical Imaging 2026](https://doi.org/10.1109/tmi.2026.3768080) | [danielemolino/GeXCo](https://github.com/danielemolino/GeXCo) |
| [Beyond Joint Generation: Learning Visual--Action Consistency in World Action Models for Cross-Embodiment Navigation](https://arxiv.org/abs/2612.05977) | 2612.05977 |  |  |
| [RoboMo: Bridging Humanoid Motion Generation and Whole-Body Dynamics via a Motion-Tracker-Guided Differentiable World Model](https://arxiv.org/abs/2612.06159) | 2612.06159 |  |  |
| [Invariance Is Not Enough: Action-Grounding for Distractor-Robust Planning with JEPA World Models](https://arxiv.org/abs/2612.07779) | 2612.07779 |  |  |
| [Operon-aware graph models for bacterial stress dynamics, epistasis, and cross-species benchmarking](https://arxiv.org/abs/2612.07818) | 2612.07818 |  |  |
| [EVA: Geometry-Grounded Sparse Planning for Robotic Manipulation](https://arxiv.org/abs/2612.09399) | 2612.09399 |  |  |
| [Single-Image Avatars as Neural Dynamical Systems](https://arxiv.org/abs/2612.10476) | 2612.10476 |  |  |
| [R-HDLO: Routing Hoses and Tubing Using Learned Predictive Dynamics for Hollow Deformable Linear Objects](https://arxiv.org/abs/2612.11634) | 2612.11634 |  |  |
| [UniWAVE: Unifying World as Video for Embodied Intelligence](https://arxiv.org/abs/2612.11656) | 2612.11656 |  | [joshmiao/UniWAVE](https://github.com/joshmiao/UniWAVE) |
| [PIC-VAE: A Physics-Informed Causal Variational Autoencoder for Real-Time Anomaly Detection](https://arxiv.org/abs/2612.11664) | 2612.11664 |  |  |
| [DuoWAM: Dual-Level Predictive Representation Learning for Robot Manipulation](https://arxiv.org/abs/2612.12636) | 2612.12636 |  |  |
| [AeroWAM: Progress-Aware World Action Model for Long-Horizon Aerial Vision-Language Navigation](https://arxiv.org/abs/2612.12981) | 2612.12981 |  |  |
| [GeoSurprise: Geometry-Aware Spatial Surprise Diffusion for Low-Altitude Remote Sensing Shadow Removal](https://arxiv.org/abs/2612.14367) | 2612.14367 |  |  |
| [AMODE: Action-Grounded Motion Decomposition for Efficient Visual World Models](https://arxiv.org/abs/2612.15008) | 2612.15008 |  |  |
| [MoLaW: Motion-Aligned Laplace-Pole Memory with Wavelet Refinement for All-in-One Video Restoration](https://arxiv.org/abs/2612.15315) | 2612.15315 |  | [theflash987/MoLaW](https://github.com/theflash987/MoLaW) |
| [Prompt2Fly: An LLM and Vision-Language Behavior Tree Framework for Autonomous Aerial Transportation](https://arxiv.org/abs/2612.15907) | 2612.15907 |  |  |
| [Vfly: Learning Visual Dynamics for Drone Flight](https://arxiv.org/abs/2612.16377) | 2612.16377 |  |  |
| [Warp Your View, Rethink Your Action: Geometry-Predictive VLA for Fine-Grained UAV Navigation](https://arxiv.org/abs/2612.17206) | 2612.17206 |  |  |
| [GeoBanana: Unified Generative Learning for Remote Sensing Perception](https://arxiv.org/abs/2612.20380) | 2612.20380 |  |  |
| [TokenGeo: Dense Differential Token Matching for Zero-Shot UAV-Satellite Geo-Localization](https://arxiv.org/abs/2612.25006) | 2612.25006 |  |  |
| [Context as Action: Composable Language Interventions for Time-Series World Models](https://arxiv.org/abs/2612.26681) | 2612.26681 |  |  |
| [Why JEPA and LeJEPA Can Fail at Every Global Optimum: A Mathematical Impossibility Result for Predictive Representation Learning](https://arxiv.org/abs/2612.26987) | 2612.26987 |  |  |
| [DA-PHNO: Disturbance-Aware Port-Hamiltonian Neural ODE for Quadrotor Dynamics Modeling under Wind](https://arxiv.org/abs/2612.28078) | 2612.28078 |  |  |
| [Connecting the Points: Trajectory-Constrained Inference for Event-Based Tiny Object Detection](https://arxiv.org/abs/2612.28083) | 2612.28083 |  |  |
| [CrossViewReasoner: Spatial Reasoning for Active Perception](https://arxiv.org/abs/2612.28172) | 2612.28172 |  | [ZhongyaoTuo/CrossViewReasoner](https://github.com/ZhongyaoTuo/CrossViewReasoner) |
| [CoWM: Budget-Adaptive Latent Planning with Action-Coherent World Model](https://arxiv.org/abs/2612.28519) | 2612.28519 |  |  |
| [Designing JEPAs for Control: Spectral Geometry and Controllable Affine Dynamics](https://arxiv.org/abs/2612.31136) | 2612.31136 |  |  |
| [Tactile World Models for Robotic Grasping and Manipulation](https://arxiv.org/abs/2612.32297) | 2612.32297 |  |  |
| [Deep Bayesian Tracking of UAVs in Uplink User-Cooperative ISAC Systems](https://arxiv.org/abs/2612.32740) | 2612.32740 |  |  |
| [Boosting Compositional Generalization in VLAs with World Understanding from JEPA](https://arxiv.org/abs/2612.33834) | 2612.33834 |  |  |
| [Communication and Control Co-Design for Nonlinear Control-Non-Affine Wireless Systems with Limited Resources](https://arxiv.org/abs/2612.34456) | 2612.34456 |  |  |
| [Exploration of a New Inter-Limb Coordination Training Paradigm using Socially Assistive Aerial Robots and Humanoid Synthetic Agents](https://arxiv.org/abs/2612.35882) | 2612.35882 | [IEEE Transactions on Cognitive and Developmental Systems 2026](https://doi.org/10.1109/tcds.2026.3767549) |  |
| [EARMS: Exploring Unknown Radio Fields via 3DGS-Guided Active Data Acquisition](https://arxiv.org/abs/2612.36877) | 2612.36877 |  |  |
| [Roll-JEPA: Compressing the World Without Losing Control](https://arxiv.org/abs/2612.37438) | 2612.37438 |  | [teee000/Roll-JEPA](https://github.com/teee000/Roll-JEPA) |
| [Wasserstein-Barycenter Parts for Robust Visual Retrieval](https://arxiv.org/abs/2612.37547) | 2612.37547 |  | [technoob05/WBPrior](https://github.com/technoob05/WBPrior) |
| [Anytime Spatio-Semantic 3D Grounding for Online Navigation](https://arxiv.org/abs/2612.38041) | 2612.38041 |  |  |
| [UAV-MapVQA: Evaluating Foundation Models on Instance-to-Entity Grounding Question Answering across UAV Imagery and Vector Maps](https://arxiv.org/abs/2612.38404) | 2612.38404 |  |  |
| [Beyond Representation Collapse: How Action Learning Reshapes JEPA Features for Robot Manipulation](https://arxiv.org/abs/2612.39328) | 2612.39328 |  |  |
| [Interpretable Speaker Verification via a Structured Speaker World Model](https://arxiv.org/abs/2612.39660) | 2612.39660 |  |  |
| [TriCycleJEPA: Committing Skeleton Tokens to a Recurrent Tri-Modal Human State](https://arxiv.org/abs/2612.39669) | 2612.39669 |  |  |
| [Maps as Claims: OpenMapTrust for Verifying Open Vector Maps Against Earth Observation Evidence](https://arxiv.org/abs/2612.40468) | 2612.40468 |  |  |
| [JASPER: Joint Action-State Prediction with Embedding Regularization](https://arxiv.org/abs/2612.40588) | 2612.40588 |  |  |
| [GRAM: Geometric Relational Action Model for Robotic Manipulation](https://arxiv.org/abs/2612.40603) | 2612.40603 |  |  |
| [LS-JEPA: Learning Long Short-Term Dynamics for Fast Latent Planning](https://arxiv.org/abs/2612.40732) | 2612.40732 |  | [danmo497/LS-JEPA](https://github.com/danmo497/LS-JEPA) |
| [ForeGuard: Task-Grounded Predictive Multimodal Safety for Embodied Agents](https://arxiv.org/abs/2612.41074) | 2612.41074 |  |  |
| [AerialWAM: Reconstructive Aerial World Action Model for Open-world Semantic-level Object-goal Search](https://arxiv.org/abs/2612.42894) | 2612.42894 |  |  |
| [Training Action-Chunked Policies for Variable Replanning Horizons](https://arxiv.org/abs/2612.43891) | 2612.43891 |  |  |
| [JEPGeR: Joint-Embedding Prediction for 3D Fetal Brain MRI Generation from Radiology Reports](https://arxiv.org/abs/2612.44194) | 2612.44194 |  |  |
| [Two Birds, One Token: A Shared Representation for Unified World Modeling and Policy Learning in Minecraft](https://arxiv.org/abs/2612.46165) | 2612.46165 |  |  |
| [Mackey-SE(3)-RoPE: A Unitary Geometric Encoding for 3D Attention](https://arxiv.org/abs/2612.46967) | 2612.46967 |  |  |
| [Toward Faithful Surgical World Models: Co-Evolving State and Video via Bidirectional Coupling](https://arxiv.org/abs/2612.48626) | 2612.48626 |  |  |
| [Guarantees for Receding-Horizon Logical Planning Integrated with Model Predictive Control](https://arxiv.org/abs/2612.48647) | 2612.48647 |  |  |
| [Towards Consistent Joint Visual-Trajectory Prediction for Surgical World Modeling](https://arxiv.org/abs/2612.48805) | 2612.48805 |  |  |
| [PolarFlow: World-Guided Reinforcement Learning via Attraction and Repulsion for One-Step Driving Policies](https://arxiv.org/abs/2612.50734) | 2612.50734 |  | [wyh-autonomy/PolarFlow](https://github.com/wyh-autonomy/PolarFlow) |

## Action-conditioned models and planning

Models that predict the effect of actions and are used for planning or policy learning: LeWorldModel, PLDM, hierarchical and goal-conditioned planners, VLA models, evaluation and robustness studies.

| Paper | arXiv | Published | Code |
|---|---|---|---|
| [Navigation World Models](https://arxiv.org/abs/2412.03572) | 2412.03572 | [CVPR 2025](https://doi.org/10.1109/cvpr52734.2025.01472) | [facebookresearch/nwm](https://github.com/facebookresearch/nwm) |
| [ACT-JEPA: Novel Joint-Embedding Predictive Architecture for Efficient Policy Representation Learning](https://arxiv.org/abs/2501.14622) | 2501.14622 | [IEEE Access 2026](https://doi.org/10.1109/ACCESS.2026.3696039) | [act-jepa/act-jepa](https://github.com/act-jepa/act-jepa) |
| [Generalizing Safety Beyond Collision-Avoidance via Latent-Space Reachability Analysis](https://arxiv.org/abs/2502.00935) | 2502.00935 | [RSS 2025](https://doi.org/10.15607/rss.2025.xxi.113) |  |
| [Learning from Reward-Free Offline Data: A Case for Planning with Latent Dynamics Models](https://arxiv.org/abs/2502.14819) | 2502.14819 | [NeurIPS 2025](https://doi.org/10.52202/085713-1465) | [vladisai/PLDM](https://github.com/vladisai/PLDM) |
| [AdaWorld: Learning Adaptable World Models with Latent Actions](https://arxiv.org/abs/2503.18938) | 2503.18938 |  | [Little-Podi/AdaWorld](https://github.com/Little-Podi/AdaWorld) |
| [Uncertainty-aware Latent Safety Filters for Avoiding Out-of-Distribution Failures](https://arxiv.org/abs/2505.00779) | 2505.00779 |  |  |
| [Back to the Features: DINO as a Foundation for Video World Models](https://arxiv.org/abs/2507.19468) | 2507.19468 |  |  |
| [AnySafe: Adapting Latent Safety Filters at Runtime via Safety Constraint Parameterization in the Latent Space](https://arxiv.org/abs/2509.19555) | 2509.19555 | [ICRA 2026](https://doi.org/10.1109/icra57385.2026.11696562) |  |
| [How Well Do Latent World Models Understand Partially Observable Safety Constraints?](https://arxiv.org/abs/2510.06492) | 2510.06492 | CoRL 2026 (accepted) |  |
| [What Drives Success in Physical Planning with Joint-Embedding Predictive World Models?](https://arxiv.org/abs/2512.24497) | 2512.24497 | TMLR 2025 | [facebookresearch/jepa-wms](https://github.com/facebookresearch/jepa-wms) |
| [Value-guided action planning with JEPA world models](https://arxiv.org/abs/2601.00844) | 2601.00844 |  | [ArthurVigier/hjepa-moe](https://github.com/ArthurVigier/hjepa-moe) (unofficial) |
| [VLA-JEPA: Enhancing Vision-Language-Action Model with Latent World Model](https://arxiv.org/abs/2602.10098) | 2602.10098 | [ECCV 2026](https://doi.org/10.1007/978-3-032-37196-6_26) | [ginwind/VLA-JEPA](https://github.com/ginwind/VLA-JEPA)<br>[AmoghShrivastava/vlaJEPA](https://github.com/AmoghShrivastava/vlaJEPA) (unofficial) |
| [JEPA-Bisim: Learning Robust Visual Representations for Planning with Joint-Embedding Predictive World Models](https://arxiv.org/abs/2602.18639) | 2602.18639 |  | [jd-anderson/dino_bsmpc](https://github.com/jd-anderson/dino_bsmpc) |
| [LeWorldModel: Stable End-to-End Joint-Embedding Predictive Architecture from Pixels](https://arxiv.org/abs/2603.19312) | 2603.19312 |  | [lucas-maes/le-wm](https://github.com/lucas-maes/le-wm)<br>[gandhiashutosh14/lewm-t4](https://github.com/gandhiashutosh14/lewm-t4) (unofficial)<br>[lucidrains/dreamer4](https://github.com/lucidrains/dreamer4) (unofficial)<br>[zyh571/minLeWM](https://github.com/zyh571/minLeWM) (unofficial) |
| [Hierarchical Planning with Latent World Models](https://arxiv.org/abs/2604.03208) | 2604.03208 | CoRL 2026 (accepted) | [kevinghst/HWM_PLDM](https://github.com/kevinghst/HWM_PLDM)<br>[lonerapier/wm](https://github.com/lonerapier/wm) (unofficial) |
| [ELVIS: Ensemble-Calibrated Latent Imagination for Long-Horizon Visual MPC](https://arxiv.org/abs/2605.04709) | 2605.04709 | [RSS 2026](https://doi.org/10.15607/rss.2026.xxii.182) |  |
| [PLUME: Probabilistic Latent Unified World Modeling and Parameter Estimation for Multi-Finger Manipulation](https://arxiv.org/abs/2606.11396) | 2606.11396 |  |  |
| [Delta-JEPA: Learning Action-Sensitive World Models via Latent Difference Decoding](https://arxiv.org/abs/2606.31232) | 2606.31232 |  | [abhayrokkam/unofficial-delta-jepa](https://github.com/abhayrokkam/unofficial-delta-jepa) (unofficial) |
| [Temporal-Distance JEPA: Plan-Aware Representation Learning for Latent World Model Predictive Control](https://arxiv.org/abs/2607.25337) | 2607.25337 |  | [HKBU-KnowComp/Temporal-Distance-JEPA](https://github.com/HKBU-KnowComp/Temporal-Distance-JEPA)<br>[omelas-tech/wm-eval](https://github.com/omelas-tech/wm-eval) (unofficial)<br>[lonerapier/wm](https://github.com/lonerapier/wm) (unofficial) |
| [JEPA-WAM: Learning Vision-Language-Action Policies with Joint-Embedding World Modeling](https://arxiv.org/abs/2608.09381) | 2608.09381 |  | [SpriteWithoutIce/JEPA_WAM](https://github.com/SpriteWithoutIce/JEPA_WAM) |
| [StageWAM: Joint-Embedding Stage Prediction for World-Action Models in Robot Manipulation](https://arxiv.org/abs/2608.10780) | 2608.10780 |  |  |
| [Diagnosing JEPA World Models with Action-Conditioned Predictive Consistency](https://arxiv.org/abs/2608.12939) | 2608.12939 |  | [Anguo-star/acpc-diagnostics](https://github.com/Anguo-star/acpc-diagnostics) |
| [SCALE: State-Calibrated Latent Embeddings for JEPA Planning in the Right Geometry](https://arxiv.org/abs/2608.16287) | 2608.16287 |  |  |
| [No Gaussian Required: Contrastive Inverse Dynamics for JEPA World Models](https://arxiv.org/abs/2608.17542) | 2608.17542 |  | [jackboyla/action-contrastive-jepa](https://github.com/jackboyla/action-contrastive-jepa) |
| [Toward Physically Grounded JEPA World Models for Goal-Conditioned Robotic Planning](https://arxiv.org/abs/2609.03565) | 2609.03565 | IROS 2026 Workshop | [zsibot/gawm](https://github.com/zsibot/gawm) |
| [D-JEPA: A Decision-Aligned Latent World Model](https://arxiv.org/abs/2609.24749) | 2609.24749 |  | [NEBULIS-Lab/D-JEPA](https://github.com/NEBULIS-Lab/D-JEPA) |
| [CF-JEPA: Improving Robustness of JEPA World Models via Controllability Factorization](https://arxiv.org/abs/2610.00727) | 2610.00727 |  |  |
| [TwinJEPA: Action-Preferred Predictive Representations for Goal-Conditioned Control](https://arxiv.org/abs/2610.02922) | 2610.02922 |  | [NICE-HKU/Twin-JEPA](https://github.com/NICE-HKU/Twin-JEPA) |
| [H-JEPA: End-to-End Learning of Hierarchical World Models for Visual Planning](https://arxiv.org/abs/2610.06805) | 2610.06805 |  | [kevinghst/H-JEPA](https://github.com/kevinghst/H-JEPA)<br>[zuiailaoyouji/H-JEPA-reproduction](https://github.com/zuiailaoyouji/H-JEPA-reproduction) (unofficial)<br>[beck83879-bit/H-JEPA](https://github.com/beck83879-bit/H-JEPA) (unofficial)<br>[500mhzClub/Go2-JEPA-Navigation](https://github.com/500mhzClub/Go2-JEPA-Navigation) (unofficial) |
| [A Belief-State World Model for Catheter Navigation under Sparse Fluoroscopy: A Planar Proof of Concept](https://arxiv.org/abs/2610.08469) | 2610.08469 |  |  |
| [LeWAM: End-to-End World and Action Modeling with JEPAs](https://arxiv.org/abs/2610.12818) | 2610.12818 |  | [MinghaoFu/lewam](https://github.com/MinghaoFu/lewam)<br>[lonerapier/wm](https://github.com/lonerapier/wm) (unofficial)<br>[WayneJin0918/LatentLab](https://github.com/WayneJin0918/LatentLab) (unofficial) |
| [Adapt for Planning, Not just Prediction: Optimistic Test-Time World Model Adaptation](https://arxiv.org/abs/2610.35636) | 2610.35636 | CoRL 2026 Workshop | [akshaymete/optta](https://github.com/akshaymete/optta) |
| [Cinematize from Unreal: Agentic Choreography for Controllable World Simulation](https://arxiv.org/abs/2610.38468) | 2610.38468 |  |  |
| [Structural-Test Geometry as an Inductive Bias for Partially Observable World Models](https://arxiv.org/abs/2610.38903) | 2610.38903 |  |  |
| [Agentic LinkDreamer: Adaptive Neuro-Fuzzy World-Model Decision Making for Intermittent V2X Cooperative Perception](https://arxiv.org/abs/2610.39258) | 2610.39258 |  |  |
| [PRIME W0: Physical Priors from World Models for Embodied Manipulation](https://arxiv.org/abs/2610.39528) | 2610.39528 |  |  |
| [world2vec: Mechanistic world models through latent dynamics learning](https://arxiv.org/abs/2610.40637) | 2610.40637 |  |  |
| [One Verdict Is Not Enough: Regression Testing Learned World Models and Their Test Harnesses](https://arxiv.org/abs/2610.41130) | 2610.41130 |  |  |
| [Online Learning of Heterogeneous Locomotion Dynamics under Reinforcement Learning Policies for Precise Loco-Manipulation](https://arxiv.org/abs/2610.41892) | 2610.41892 |  |  |
| [Spoofing the Latent State: Imperceptible Goal-Image Attacks Derail Planning in LeWorldModel](https://arxiv.org/abs/2611.00427) | 2611.00427 |  |  |
| [SCOUT: Planning under Occlusion via Object-Centric World Model Rollouts](https://arxiv.org/abs/2611.01600) | 2611.01600 |  |  |
| [Compression Forcing: Hierarchical History Tokenization Enables Flexible World Models](https://arxiv.org/abs/2611.04028) | 2611.04028 |  |  |
| [Time-to-Goal: Learned Temporal Metrics for Long-Horizon Planning with JEPA World Models](https://arxiv.org/abs/2611.05847) | 2611.05847 |  | [yrluestc/T2G-JEPA](https://github.com/yrluestc/T2G-JEPA) |
| [MAC-v2: Long-horizon model-based value expansion from pixels](https://arxiv.org/abs/2611.07245) | 2611.07245 |  |  |
| [Learning Robotic World Models with Semantic and Visual Feedback](https://arxiv.org/abs/2611.07850) | 2611.07850 |  | [Alexander-wu/RoboImagine](https://github.com/Alexander-wu/RoboImagine) |
| [La-JEPA: Compact Robot Policies with Latent World Modeling](https://arxiv.org/abs/2611.08156) | 2611.08156 |  | [mt-clemente/lajepa](https://github.com/mt-clemente/lajepa)<br>[weibinlee2024/LA-JEPA-LI](https://github.com/weibinlee2024/LA-JEPA-LI) (unofficial) |
| [Dynamics-Informed Action Learning for Goal-Conditioned Latent Planning](https://arxiv.org/abs/2611.10660) | 2611.10660 |  |  |
| [WARP-JEPA: World-Model-in-the-Loop Amortized Rollout Planning for Frozen Hierarchical Joint-Embedding Predictive Architectures](https://arxiv.org/abs/2611.10806) | 2611.10806 |  | [hideinsewer/WARP-JEPA](https://github.com/hideinsewer/WARP-JEPA) |
| [K-PWM: Control-Oriented Structured Bilinear World Models under Partial Observation](https://arxiv.org/abs/2611.11521) | 2611.11521 | NeurIPS 2026 (accepted) | [santoshrajkumar/k-pwm-world-model-control](https://github.com/santoshrajkumar/k-pwm-world-model-control) |
| [Planners Exploit Deterministic Error: Dithered Low-Bit World Models](https://arxiv.org/abs/2611.11780) | 2611.11780 |  |  |
| [How Many Candidates Does a One-Step World Model Need? A Random-Codebook Account of Nearest-of-m Training on Frozen DINO Tokens](https://arxiv.org/abs/2611.11887) | 2611.11887 |  |  |
| [An Evaluation of Tabular Foundation Models as Training-Free World Models](https://arxiv.org/abs/2611.11921) | 2611.11921 |  |  |
| [Σ-LeWM: Learning World Models via S-Information for Robot Control](https://arxiv.org/abs/2611.12732) | 2611.12732 |  | [zuxinrui/sigma-lewm](https://github.com/zuxinrui/sigma-lewm) |
| [Building World Models from Intrinsic Motivation](https://arxiv.org/abs/2611.13113) | 2611.13113 |  |  |
| [Few-Shot Residual Adaptation of Pretrained Latent World Models](https://arxiv.org/abs/2611.13592) | 2611.13592 |  |  |
| [Prediction or Persistence? What Future-Prediction Scores Miss About World Models](https://arxiv.org/abs/2611.15082) | 2611.15082 |  |  |
| [PerturbJEPA: Joint-Embedding Predictive Learning of Cellular Perturbation Responses](https://arxiv.org/abs/2611.20575) | 2611.20575 |  | [BGI-Hangzhou-OmicsAI/PerturbJEPA](https://github.com/BGI-Hangzhou-OmicsAI/PerturbJEPA) |
| [Lazy-MOSAIC: Accelerating Skill-Centric Manipulation Planning with Learned Skill-Effect World Models](https://arxiv.org/abs/2611.21517) | 2611.21517 |  |  |
| [WM-Quant: Rollout-Aware Post-Training Quantization for JEPA-Style World Models](https://arxiv.org/abs/2611.21882) | 2611.21882 |  |  |
| [ReLAP: Latent Action Pretraining through Recurrent Video Prediction in JEPA Space](https://arxiv.org/abs/2611.22077) | 2611.22077 |  |  |
| [Perception into Imagination: Executable Memory for World Models](https://arxiv.org/abs/2611.22294) | 2611.22294 |  |  |
| [Manufacturing Differential Sparsity: Planner-Hardware Co-Design for Efficient World Model Planning](https://arxiv.org/abs/2611.22483) | 2611.22483 |  |  |
| [Progress Predicts Policy](https://arxiv.org/abs/2611.22491) | 2611.22491 |  |  |
| [JEPA as a Transferable Optimizer: Learning and Understanding Black-Box Optimization from Reward-Agnostic Pretraining](https://arxiv.org/abs/2611.23608) | 2611.23608 |  | [mdebnath22/jepa-props](https://github.com/mdebnath22/jepa-props) |
| [How Uncertain Is My Action? Self-Correcting Visual Planning with Frozen World Models](https://arxiv.org/abs/2611.23620) | 2611.23620 |  |  |
| [MitoWorld: A Stochastic World Model of the Single-Cell Cycle under Genetic Perturbation](https://arxiv.org/abs/2611.23953) | 2611.23953 |  |  |
| [LaST1.0: A Unified Latent World-Action Model with Control-Centric SpatioTemporal Reasoning](https://arxiv.org/abs/2611.23974) | 2611.23974 |  |  |
| [Worth Another Look:Constrained World-Model Planning for Visual Inspection](https://arxiv.org/abs/2611.24187) | 2611.24187 |  |  |
| [Target-Consistent Action Guidance via Semi-Unbalanced Optimal Transport for Drifting World Models](https://arxiv.org/abs/2611.24222) | 2611.24222 |  |  |
| [ProbeShare: Probing a Few, Sharing Across Many for Fast World-Model Planning](https://arxiv.org/abs/2611.24229) | 2611.24229 |  |  |
| [GEMS: Generation and Experience Memory for Subgoal-Guided Long-Horizon World Model Planning](https://arxiv.org/abs/2611.25134) | 2611.25134 |  |  |
| [Verify2Act: Critic-Guided Latent World Models for Verifying Language-Conditioned Manipulation Plans](https://arxiv.org/abs/2611.25243) | 2611.25243 |  |  |
| [CauSyncVLA: Causal Latent World Modeling for Asynchronous Robot Control](https://arxiv.org/abs/2611.25667) | 2611.25667 |  |  |
| [Fast-JEPA: Advancing the Success-Latency Frontier for Latent World Models](https://arxiv.org/abs/2611.25927) | 2611.25927 |  | [Sofilyzia/Fast-JEPA](https://github.com/Sofilyzia/Fast-JEPA) |
| [Learning What Actions Change: Action Effect Matching for Dynamics-Faithful World Models](https://arxiv.org/abs/2611.25980) | 2611.25980 |  |  |
| [Efficient VLA Reinforcement Learning via Subchunk Rollouts in Latent World Models](https://arxiv.org/abs/2611.27645) | 2611.27645 |  |  |
| [Learning How a Body Moves: Few-Shot Body Inference for Visual World Models of Animated Characters](https://arxiv.org/abs/2611.28842) | 2611.28842 |  |  |
| [When Do Better Visual World Models Make Better Plans? Decision-Aligned Selection for Latent Planning](https://arxiv.org/abs/2611.28919) | 2611.28919 |  |  |
| [Decoupling Perception from Generation for Agentic 3D CT Report Generation](https://arxiv.org/abs/2611.29167) | 2611.29167 |  |  |
| [ClothCast: Generative Cloth World Modeling under Partial Observability](https://arxiv.org/abs/2611.29369) | 2611.29369 |  |  |
| [JEPA-Shield: Safe Diffusion Planning with Latent World Models via Conformal Shielding](https://arxiv.org/abs/2611.29609) | 2611.29609 |  |  |
| [CarlHOI: Counterfactual Predictive Imagination for Generalizable Multi-Humanoid Object Interaction under Constrained Environments](https://arxiv.org/abs/2611.29749) | 2611.29749 |  |  |
| [World Models Are the Right Foundation for Simulating Mars Terraforming](https://arxiv.org/abs/2611.29856) | 2611.29856 |  |  |
| [How Latent Transition Geometry Matters for Planning in World Models](https://arxiv.org/abs/2611.30064) | 2611.30064 |  |  |
| [Zhengrong: World Models with Pole-Based Action-Response Factorization for Direct Visual Planning](https://arxiv.org/abs/2611.30666) | 2611.30666 |  |  |
| [DexLatentWorld: 3D Cross-Embodiment Latent Action World Models for Zero-Shot Robotic Manipulation](https://arxiv.org/abs/2611.30907) | 2611.30907 |  |  |
| [RoboProbe: Benchmarking Physical Plausibility of Robot World Models](https://arxiv.org/abs/2611.32152) | 2611.32152 |  |  |
| [Disentangling Visual Dynamics for World Model Planning](https://arxiv.org/abs/2611.32228) | 2611.32228 |  |  |
| [CriticJEPA: World Models Are Better Critics Than Optimizers](https://arxiv.org/abs/2611.32357) | 2611.32357 |  | daybraeklaxry/CriticJEPA-code (announced, not public yet) |
| [EEG-World: Context-Conditioned Dynamics of the Watching Brain](https://arxiv.org/abs/2611.32825) | 2611.32825 |  |  |
| [iWAM: Efficient Action Prediction from World Models without Explicit Future Prediction](https://arxiv.org/abs/2611.33141) | 2611.33141 |  |  |
| [Improving Building Energy Efficiency with an Indoor Environmental World Model and Counterfactual Adaptive Learning](https://arxiv.org/abs/2611.33764) | 2611.33764 |  |  |
| [Beyond the Happy Path: Generalizing Robot World Models from Simulated Failures](https://arxiv.org/abs/2611.33925) | 2611.33925 |  | [aim-uofa/WorldReforge](https://github.com/aim-uofa/WorldReforge) |
| [CARE-WM: Same-Horizon Self-Conditioning with Constraint-Adaptive Regularization for Latent World Models](https://arxiv.org/abs/2611.34054) | 2611.34054 |  | KaidRommel/CARE-WM (announced, not public yet) |
| [Co-World Model for Human-Video-to-Robot Transfer via Co-Constructed Shared Latent Dynamics](https://arxiv.org/abs/2611.34302) | 2611.34302 |  |  |
| [Long-Horizon Planning with Latent World Models via Graph Anchors](https://arxiv.org/abs/2611.34509) | 2611.34509 |  | [syed-nazmus-sakib/graph-anchors](https://github.com/syed-nazmus-sakib/graph-anchors) |
| [Not all world models can doubt: how training objective and architecture shape epistemic uncertainty in JEPA and RSSM world models](https://arxiv.org/abs/2611.34830) | 2611.34830 |  |  |
| [LaGarNet: Latent World Models for Quasi-Static Pick-and-Place Garment Flattening](https://arxiv.org/abs/2611.37632) | 2611.37632 |  |  |
| [From Robot Execution Traces to Monitoring Graphs: Combining VLMs and LLMs for Interpretable Skill Monitoring](https://arxiv.org/abs/2611.39018) | 2611.39018 |  | [alex-mitrevski/robot-semantic-envelope-generation](https://github.com/alex-mitrevski/robot-semantic-envelope-generation) |
| [Fast Plasticity Recalibrates a Frozen World Model](https://arxiv.org/abs/2611.39073) | 2611.39073 |  | [SunwooHong/fast-plasticity](https://github.com/SunwooHong/fast-plasticity) |
| [Recursive Self-Models for Efficient and Long-Horizon JEPA Planning](https://arxiv.org/abs/2611.39342) | 2611.39342 |  |  |
| [Online World-Model-Boosted Planning for Multi-Agent Quadruped Soccer](https://arxiv.org/abs/2611.39423) | 2611.39423 |  |  |
| [Behavior Generation for the Real World: A Tutorial on AICON](https://arxiv.org/abs/2611.39746) | 2611.39746 |  | [tu-rbo/aicon](https://github.com/tu-rbo/aicon) |
| [Planning as Likelihood Evaluation: A Score-Based Theory of Joint-Embedding World Models](https://arxiv.org/abs/2611.39990) | 2611.39990 |  |  |
| [Rethinking Planning Recovery in Quantized Latent World Models](https://arxiv.org/abs/2611.40265) | 2611.40265 |  |  |
| [Slow-Feature Goal Scoring for Planning and Steering Manipulation Policies with World Models](https://arxiv.org/abs/2611.40497) | 2611.40497 |  |  |
| [LiND-JEPA: Structured Linear-Nonlinear Dynamics for Latent World Models](https://arxiv.org/abs/2611.40543) | 2611.40543 |  | [shenhongxu123/LiND-JEPA](https://github.com/shenhongxu123/LiND-JEPA) |
| [WB-RSI: Recursive Self-Improvement for Humanoid Whole-Body Manipulation through World-Model Planning and Active Perception](https://arxiv.org/abs/2611.41697) | 2611.41697 |  | [Ytydt-Reuz/WB-RSI](https://github.com/Ytydt-Reuz/WB-RSI) |
| [A Vision for Hierarchical World Models for City-Scale Intelligence](https://arxiv.org/abs/2612.00420) | 2612.00420 |  |  |
| [Tactile-Based Robotic Object Manipulation: From Contact Perception and Sensorimotor Learning to Embodied Tactile Intelligence](https://arxiv.org/abs/2612.00432) | 2612.00432 |  |  |
| [Linearize the World: A Linear-Quadratic Control Framework for World Models](https://arxiv.org/abs/2612.00552) | 2612.00552 |  |  |
| [Physical AI through Touch: From Embodied Perception and Learning to Foundation and World Models for Robotic Manipulation](https://arxiv.org/abs/2612.00636) | 2612.00636 |  |  |
| [Same Goal, Wrong Plan-Goal-Image Attacks on World-Model Planning](https://arxiv.org/abs/2612.00695) | 2612.00695 |  |  |
| [ReKAP: Residual Koopman Adaptation of Pretrained World Models](https://arxiv.org/abs/2612.00711) | 2612.00711 |  |  |
| [Kairos3.2: Steerability-Centric Scaling of World-Action Pretraining for Reliable Embodied Agents](https://arxiv.org/abs/2612.00978) | 2612.00978 |  | [kairos-agi/kairos32](https://github.com/kairos-agi/kairos32) |
| [ShiftWM-Bench: Planning with Frozen Latent World Models under Hidden Within-Episode Dynamics Shifts](https://arxiv.org/abs/2612.01237) | 2612.01237 |  |  |
| [Imagine, Don't Narrate: The Generative Bottleneck in World Models of Interaction Dynamics](https://arxiv.org/abs/2612.01242) | 2612.01242 |  | [flybits/social-jepa](https://github.com/flybits/social-jepa) |
| [DexUnity: Towards Unified Cross-Embodiment World Models for Dexterous Manipulation](https://arxiv.org/abs/2612.01411) | 2612.01411 |  |  |
| [World Models on Segmentation Features enable Mask-Guided Planning](https://arxiv.org/abs/2612.01651) | 2612.01651 |  |  |
| [Beyond Single Goal Images: Learning Goal Metrics for LeWorldModel Planning](https://arxiv.org/abs/2612.01869) | 2612.01869 |  |  |
| [Data-driven nonlinear model predictive control of a cylinder wake via manifold learning and sparse identification](https://arxiv.org/abs/2612.02953) | 2612.02953 |  |  |
| [To Imagine Is to Decide: Post-Training World-Action Models with Hierarchical Credit Assignment](https://arxiv.org/abs/2612.03011) | 2612.03011 |  |  |
| [Learning over Imagined Observations for N-Agent Ad Hoc Teamwork](https://arxiv.org/abs/2612.03884) | 2612.03884 |  |  |
| [Plan Where You Land: Closed-Loop Adaptation for Hierarchical World Models](https://arxiv.org/abs/2612.04158) | 2612.04158 |  |  |
| [Exploration through Splicing](https://arxiv.org/abs/2612.06076) | 2612.06076 |  |  |
| [Decodable, Not Transferable: Latent Actions Across Worlds](https://arxiv.org/abs/2612.06101) | 2612.06101 |  |  |
| [Detection Is Free, Diagnosis Is Not:Externally Validated Failure Characterization for Latent World Models](https://arxiv.org/abs/2612.07580) | 2612.07580 |  |  |
| [Beyond Pixels: Grounding Video World Models with State-Centric Information](https://arxiv.org/abs/2612.07837) | 2612.07837 |  | [kyutai-labs/beyondpixels](https://github.com/kyutai-labs/beyondpixels) |
| [Denoising Predictive Coding: End-to-End Generative World Models](https://arxiv.org/abs/2612.07941) | 2612.07941 |  | [kdwonn/DPC](https://github.com/kdwonn/DPC) |
| [Δ-Plan: World-Model Planning Before the Next Frame via Differential Solution Tracking](https://arxiv.org/abs/2612.08946) | 2612.08946 |  |  |
| [Hear the Contact: Retargeting Human Hand Motion and Sound to a Dexterous Robot Hand with an Acoustic World Model](https://arxiv.org/abs/2612.09437) | 2612.09437 |  |  |
| [SoundMimic: Tracking Hand Motion and Contact Sound through a Differentiable Acoustic World Model](https://arxiv.org/abs/2612.09444) | 2612.09444 |  | [leandrerutz/math-preprints](https://github.com/leandrerutz/math-preprints) (unofficial) |
| [Learning First-Order Symbolic Visual World Models for Multi-Skill Robot Manipulation](https://arxiv.org/abs/2612.09464) | 2612.09464 |  |  |
| [Zero-Shot Control from Latent World Models via Compiled Transition Memory](https://arxiv.org/abs/2612.09657) | 2612.09657 |  | [fndrkanlayte/jepa_cts](https://github.com/fndrkanlayte/jepa_cts) |
| [W-MoE: Predictive World-Model-Grounded Routing for Residual Flow Skill Experts](https://arxiv.org/abs/2612.11015) | 2612.11015 |  |  |
| [WorldTruth: Benchmarking Failure Fidelity in Robotic World Models](https://arxiv.org/abs/2612.11851) | 2612.11851 |  |  |
| [Kinodynamic Motion Diffusion via Temporal-Difference Learning](https://arxiv.org/abs/2612.12040) | 2612.12040 |  |  |
| [Integrating Symbolic and World Model Planning via Learned Abstraction and Concretization](https://arxiv.org/abs/2612.12812) | 2612.12812 |  |  |
| [GraphGit: A Robotic Manipulation System with Scene-Graph Memory and Checkable World Modeling](https://arxiv.org/abs/2612.13192) | 2612.13192 |  |  |
| [VAGA: Towards Scalable Subtask Supervision for Robot Foundation Models](https://arxiv.org/abs/2612.13611) | 2612.13611 |  | [hu-zijing/VAGA](https://github.com/hu-zijing/VAGA) |
| [Back to Structure: Refining Object State Predictions in World Models with Latent Graph Representations](https://arxiv.org/abs/2612.14321) | 2612.14321 |  |  |
| [Conditioning on Control: A Latent World Model for Cross-Plant Anomaly Detection](https://arxiv.org/abs/2612.14630) | 2612.14630 |  |  |
| [MT-RWM: A Multi-Terrain Robotic World Model for Sample-Efficient Training of Quadrupedal Locomotion Policies](https://arxiv.org/abs/2612.14899) | 2612.14899 |  |  |
| [RoboExam: A Shared-Task Benchmark for Robotic Components and Systems](https://arxiv.org/abs/2612.15228) | 2612.15228 |  |  |
| [BodyHarness: An Efficient Path Toward General-Purpose Humanoid Autonomy](https://arxiv.org/abs/2612.16041) | 2612.16041 |  |  |
| [ExFlow: Learning Executable Control Plans through Rollout-Grounded Training across Diverse World Models](https://arxiv.org/abs/2612.16079) | 2612.16079 |  |  |
| [Transfer Learning of Plasma Dynamics Models across Tokamaks via Explicit-Latent Representations](https://arxiv.org/abs/2612.16452) | 2612.16452 |  |  |
| [Think Like Doctor Strange: Marginalizing over Imagined Futures in Latent World-Action Models](https://arxiv.org/abs/2612.16972) | 2612.16972 |  | [HKBURobot/MIRAI](https://github.com/HKBURobot/MIRAI) |
| [Real-Time VLAs with World Model Foresight](https://arxiv.org/abs/2612.17132) | 2612.17132 |  | [ky-ji/WM4VLA](https://github.com/ky-ji/WM4VLA) |
| [Hierarchical Reinforcement Learning with Temporally-extended Latent Action World Models](https://arxiv.org/abs/2612.20272) | 2612.20272 |  | [DanHrmti/TeLAWM](https://github.com/DanHrmti/TeLAWM) |
| [Planning from Imitation: Slow Features and On-Policy Data for JEPA World Models](https://arxiv.org/abs/2612.22322) | 2612.22322 |  | [rzh-98/planning-from-imitation](https://github.com/rzh-98/planning-from-imitation) |
| [Drift-JEPA: Drift-Aware Joint-Embedding Predictive World Models for Long-Horizon Visual Planning](https://arxiv.org/abs/2612.22331) | 2612.22331 |  |  |
| [Rollout or Routine? A Frozen V-JEPA Predictor versus Workflow Priors for Surgical Step Anticipation](https://arxiv.org/abs/2612.23371) | 2612.23371 |  |  |
| [Dream Exploitation in World-Model Controllers: A Controlled Study of Recurrent and Continuous-Time Memories on CarRacing](https://arxiv.org/abs/2612.24269) | 2612.24269 |  | [arpittkhandelwal/time-warped-dreams](https://github.com/arpittkhandelwal/time-warped-dreams) |
| [LARO: Look-Ahead and Roll-Out with a Dual-Mode World-Action Model for Visual Navigation](https://arxiv.org/abs/2612.26008) | 2612.26008 |  |  |
| [Sampling-based Model Predictive Control over Latent World Models for Interaction-Aware Planning](https://arxiv.org/abs/2612.26579) | 2612.26579 |  |  |
| [Time Is a Rotation: JEPA with Unitary Spectral Dynamics for Multivariate Time Series](https://arxiv.org/abs/2612.26644) | 2612.26644 |  |  |
| [Autonomous Multi-Agent Collaboration for Healthcare IoT Service Loops](https://arxiv.org/abs/2612.26944) | 2612.26944 |  |  |
| [LeShell: Planning on the Gaussian Shell of LeWorldModel](https://arxiv.org/abs/2612.27309) | 2612.27309 |  | [JohnnyBoy1013/LeShell](https://github.com/JohnnyBoy1013/LeShell) |
| [ToyBlocks: A Simulation Framework for Scalable, Controlled Experiments in Robot Manipulation](https://arxiv.org/abs/2612.27334) | 2612.27334 |  | [allenai/ToyBlocks](https://github.com/allenai/ToyBlocks) |
| [Control-Aware Tokenization for Video World Models of Physical Interaction](https://arxiv.org/abs/2612.28335) | 2612.28335 |  | [xavihart/CAT](https://github.com/xavihart/CAT) |
| [A^2-JEPA: From Continuation to Consequences, Learning Action Dynamics in JEPA World Models](https://arxiv.org/abs/2612.28528) | 2612.28528 |  | [lijin686686/a2-jepa](https://github.com/lijin686686/a2-jepa) |
| [RoboForcing: Streaming Action-Conditioned World Models across Embodiments](https://arxiv.org/abs/2612.28590) | 2612.28590 |  | [UNIA0735/roboforcing-code](https://github.com/UNIA0735/roboforcing-code) |
| [SpikeWAM: Spiking World-Action Model for Efficient Closed-Loop Planning](https://arxiv.org/abs/2612.28804) | 2612.28804 |  |  |
| [PhyState: From RGB to Physics-Grounded 4D Latent World Models](https://arxiv.org/abs/2612.28870) | 2612.28870 |  | [yuqunw/PhyState](https://github.com/yuqunw/PhyState) |
| [DualWM: Feature-Space Planning and Video Generation from a Single Diffusion Network](https://arxiv.org/abs/2612.29191) | 2612.29191 |  |  |
| [MEO-WM: Multi-view Efficiency-Oriented World Model for Better Zero-Shot Robotic Planning](https://arxiv.org/abs/2612.29441) | 2612.29441 |  |  |
| [Accelerating Video World Models at the Edge via Defect-Adaptive Reanchoring](https://arxiv.org/abs/2612.29444) | 2612.29444 |  | [umair1221/DARC](https://github.com/umair1221/DARC) |
| [Embodied Visuo-Tactile Intelligence in Robotics: From Predictive Perception and Active Learning to Robust Grasping and Manipulation](https://arxiv.org/abs/2612.32233) | 2612.32233 |  |  |
| [Counterfactual Residual Learning for Arm-Induced Dynamic Coupling in Wheeled Bipedal Robots](https://arxiv.org/abs/2612.34182) | 2612.34182 |  |  |
| [Moonwalk: Recursive Backward Suffix Grafting in a Frozen Visual World Model](https://arxiv.org/abs/2612.34362) | 2612.34362 |  |  |
| [Third-Person Imitation without Paired Data via Grounded Subtasks and a Stage-Level World Model](https://arxiv.org/abs/2612.34746) | 2612.34746 |  |  |
| [REARVIEW: A Memory-Augmented World-Action Model with Key-Moment Lookahead for Humanoid Whole-Body Manipulation](https://arxiv.org/abs/2612.35153) | 2612.35153 |  |  |
| [DR-JEPA: Dead Reckoning with JEPA World Models for Long-Horizon Manipulation under Unreliable Vision](https://arxiv.org/abs/2612.35193) | 2612.35193 |  |  |
| [Language-Reasoning JEPA: A Latent World Model for Planning over Language](https://arxiv.org/abs/2612.35332) | 2612.35332 |  |  |
| [You Only Dream Once: Checking Where Imagination Errors Differ in World-Model Planning](https://arxiv.org/abs/2612.35444) | 2612.35444 |  |  |
| [Interaction-Aware Diffusion for Safety-Critical Scenario Generation via Latent World Models](https://arxiv.org/abs/2612.36025) | 2612.36025 |  | [yagol2020/DiffScenario](https://github.com/yagol2020/DiffScenario) |
| [GP-JEPA: Learning Distributional World Models under Partial Observability with Gaussian Processes](https://arxiv.org/abs/2612.36031) | 2612.36031 |  |  |
| [BTS-Flow:Modeling Multimodal Sequences as Heterogeneous Observations of Continuous Latent Dynamics](https://arxiv.org/abs/2612.36274) | 2612.36274 |  |  |
| [HA-WAM: Hierarchical and Asymmetric Representation Supervision for V-JEPA World-Action Models](https://arxiv.org/abs/2612.36753) | 2612.36753 |  |  |
| [Certified Directional Re-Screening for Real-Time Planning With Learned World Models](https://arxiv.org/abs/2612.36767) | 2612.36767 |  |  |
| [When World Models Stall: Execution-Conditioned Planning in Latent Space](https://arxiv.org/abs/2612.37206) | 2612.37206 |  | [Celveen/ECP-JEPA](https://github.com/Celveen/ECP-JEPA) |
| [Decouple to Plan, Recouple to Control: Long Horizon Goal Reaching using a World Model](https://arxiv.org/abs/2612.37544) | 2612.37544 |  |  |
| [RAP: Resolution-Aware World-Model Planning via Error-Guided Early Stopping](https://arxiv.org/abs/2612.37619) | 2612.37619 |  |  |
| [Out of View, Still in Motion: Dynamic Entity Re-entry in Video World Models](https://arxiv.org/abs/2612.37707) | 2612.37707 |  | [LynnReal-AI/ReentryMem](https://github.com/LynnReal-AI/ReentryMem) |
| [Spectral Latent World Models for Cadence-Flexible Planning](https://arxiv.org/abs/2612.37900) | 2612.37900 |  |  |
| [WorldRUA: Zero-Shot Robot-Use Agents with a Built-in World Model](https://arxiv.org/abs/2612.38306) | 2612.38306 |  |  |
| [Control Delayed, Not Denied: Low-Latency Video World Models with Speculative Camera Conditioning and Late-Arrival Correction](https://arxiv.org/abs/2612.38546) | 2612.38546 |  |  |
| [SunyaWM: Dissolving Platonic Forms into Co-Arising State-Action Flow](https://arxiv.org/abs/2612.38982) | 2612.38982 |  | [Thrillcrazyer/SunyaWM](https://github.com/Thrillcrazyer/SunyaWM) |
| [LatentBFM: A Latent-Predictive Behavioral Foundation Model for Zero-Shot Humanoid Whole-Body Control](https://arxiv.org/abs/2612.39159) | 2612.39159 |  |  |
| [DreamTamer: From Lucky Samples to Reliable Futures in Action Conditioned World Models](https://arxiv.org/abs/2612.39173) | 2612.39173 |  | [robbyant-research/DreamTamer](https://github.com/robbyant-research/DreamTamer) |
| [MV-JEPA: A World Model for Planning across Observation Conditions](https://arxiv.org/abs/2612.39254) | 2612.39254 |  | [Qingfeng-Liu/MV-JEPA](https://github.com/Qingfeng-Liu/MV-JEPA) |
| [Neural ODE-Based Economic Model Predictive Control for Greenhouse Climate Optimization](https://arxiv.org/abs/2612.39285) | 2612.39285 |  |  |
| [The Geometry of Action-Induced Change in World Models](https://arxiv.org/abs/2612.39633) | 2612.39633 |  | [yupuyao/l2wm](https://github.com/yupuyao/l2wm) |
| [Everett: Exact and Efficient State Restoration for Autoregressive World Models](https://arxiv.org/abs/2612.40198) | 2612.40198 |  |  |
| [DexTacMimic: Toward Long-Horizon Dexterous Manipulation via Touch World Modeling](https://arxiv.org/abs/2612.43260) | 2612.43260 |  |  |
| [Knowing Without Expecting: V-JEPA 2 Encodes What Agents Believe but Does Not Predict With It](https://arxiv.org/abs/2612.44217) | 2612.44217 |  |  |
| [ST-JEPA: JEPA-Enhanced Temporal Scene-Trajectory Representation Learning for End-to-End Autonomous Driving](https://arxiv.org/abs/2612.45081) | 2612.45081 |  | [OpenDriveLab/OpenScene](https://github.com/OpenDriveLab/OpenScene) |
| [OmniNWM-fast: Real-Time Interactive 4D World Modeling for Autonomous Driving](https://arxiv.org/abs/2612.46525) | 2612.46525 |  |  |
| [SHSE: Short-Horizon Planning with Long-Horizon Guidance in Hierarchical World Models](https://arxiv.org/abs/2612.47561) | 2612.47561 |  | [suooous/SHSE](https://github.com/suooous/SHSE) |
| [Entity-Centric Exploration through Latent Dynamics for Visual Reinforcement Learning](https://arxiv.org/abs/2612.47771) | 2612.47771 |  |  |
| [Test-Time Morphology Adaptation for Shared Model-Based Control](https://arxiv.org/abs/2612.48252) | 2612.48252 |  |  |
| [Successor Targets for Representation Alignment in Decoder-Free World Models](https://arxiv.org/abs/2612.48464) | 2612.48464 |  |  |
| [Frozen Reflexes and Episodic Subgoals: Zero-Shot Hierarchical Control with a Compact JEPA](https://arxiv.org/abs/2612.49238) | 2612.49238 |  |  |
| [OpenLAM: A Latent Action Foundation Model for World Modeling and Robot Control](https://arxiv.org/abs/2612.49308) | 2612.49308 |  | [primotion-ai/OpenLAM](https://github.com/primotion-ai/OpenLAM) |
| [JEPA-Loc: Learning to Track with Fewer Wireless Resources via World Models](https://arxiv.org/abs/2612.50227) | 2612.50227 |  |  |

## Latent dynamics, physics structure and theory

Structured latent dynamics (Hamiltonian, symplectic, Koopman, bilinear, semigroup), probabilistic JEPAs, collapse and identifiability analyses.

| Paper | arXiv | Published | Code |
|---|---|---|---|
| [Hamiltonian Neural Networks](https://arxiv.org/abs/1906.01563) | 1906.01563 | NeurIPS 2019 | [greydanus/hamiltonian-nn](https://github.com/greydanus/hamiltonian-nn)<br>[DarioPenagos/Hamiltonian-Neural-Networks](https://github.com/DarioPenagos/Hamiltonian-Neural-Networks) (unofficial)<br>[a-b-h-a-y-s-h-i-n-d-e/Hamiltonian_Neural_Network](https://github.com/a-b-h-a-y-s-h-i-n-d-e/Hamiltonian_Neural_Network) (unofficial) |
| [LagNetViP: A Lagrangian Neural Network for Video Prediction](https://arxiv.org/abs/2010.12932) | 2010.12932 |  |  |
| [Robust and Safe Autonomous Navigation for Systems with Learned SE(3) Hamiltonian Dynamics](https://arxiv.org/abs/2207.10840) | 2207.10840 | [IEEE Open Journal of Control Systems 2022](https://doi.org/10.1109/OJCSYS.2022.3201554) |  |
| [Uncertainty Representations in State-Space Layers for Deep Reinforcement Learning under Partial Observability](https://arxiv.org/abs/2409.16824) | 2409.16824 |  |  |
| [Learning Hamiltonian Dynamics with Bayesian Data Assimilation](https://arxiv.org/abs/2501.18808) | 2501.18808 |  |  |
| [KILO-EKF: Koopman-Inspired Learned Observations Extended Kalman Filter](https://arxiv.org/abs/2601.12463) | 2601.12463 | [IROS 2026](https://doi.org/10.1109/iros61738.2026.11777421) |  |
| [VJEPA: Variational Joint Embedding Predictive Architectures as Probabilistic World Models](https://arxiv.org/abs/2601.14354) | 2601.14354 | [ICML 2026](https://icml.cc/virtual/2026/poster/61579) | [YongchaoHuang/VJEPA](https://github.com/YongchaoHuang/VJEPA) |
| [From Gradients to Riccati Geometry: Kalman World Models for Single-Pass Learning](https://arxiv.org/abs/2603.13423) | 2603.13423 |  | [andrew-jeremy/Data-Driven-Variational-Basis-Learning](https://github.com/andrew-jeremy/Data-Driven-Variational-Basis-Learning) (unofficial) |
| [Latent State Design for World Models under Sufficiency Constraints](https://arxiv.org/abs/2605.01694) | 2605.01694 |  |  |
| [HaM-World: Soft-Hamiltonian World Models with Selective Memory for Planning](https://arxiv.org/abs/2605.05951) | 2605.05951 | NeurIPS 2026 (accepted) | [HaoyunT/HaM_World](https://github.com/HaoyunT/HaM_World) |
| [Phys-JEPA: Physics-Informed Latent World Models for Multivariate Time-Series Forecasting](https://arxiv.org/abs/2606.16076) | 2606.16076 |  |  |
| [A Control Theory of Predictability in Latent World Models](https://arxiv.org/abs/2607.10362) | 2607.10362 |  |  |
| [Toward Goal-Agnostic Joint-Embedding Predictive Control of Partial Differential Equations](https://arxiv.org/abs/2607.21644) | 2607.21644 |  |  |
| [SJEPA: Learning Elegant Latent Dynamics with Hybrid Symbolic-Neural Predictors](https://arxiv.org/abs/2608.04060) | 2608.04060 |  |  |
| [PhyLatent: Learning Dynamics-Relevant Representations for JEPA World Models](https://arxiv.org/abs/2608.05720) | 2608.05720 |  | [Cherishings/PhyLatent](https://github.com/Cherishings/PhyLatent)<br>[lonerapier/wm](https://github.com/lonerapier/wm) (unofficial) |
| [Is Forward Prediction Enough? Physical State Grounding for JEPA World Models](https://arxiv.org/abs/2608.06799) | 2608.06799 |  | [Haodong-Yan/PSG-JEPA](https://github.com/Haodong-Yan/PSG-JEPA) |
| [JEPA-x: Cross-Predictive Physics Grounding for Forecastable Latent Dynamics](https://arxiv.org/abs/2608.24044) | 2608.24044 |  | [wkh923/jepa-x](https://github.com/wkh923/jepa-x) |
| [Flow-JEPA: Robust Latent Dynamics for JEPA World Models via Flow Matching](https://arxiv.org/abs/2608.29029) | 2608.29029 |  | [HuoYanchen/Flow-JEPA](https://github.com/HuoYanchen/Flow-JEPA)<br>[lonerapier/wm](https://github.com/lonerapier/wm) (unofficial) |
| [Semigroup-JEPA: Latent Dynamics Consistency for Zero-Shot Physics Generalization](https://arxiv.org/abs/2609.10464) | 2609.10464 |  |  |
| [I Act Therefore I Am: When Is JEPA's Action-Conditioning Enough to Learn Causal Mechanisms?](https://arxiv.org/abs/2609.31161) | 2609.31161 |  |  |
| [D-JEPA: Design-Recoverable JEPA Representation with Swappable Physics Decoders](https://arxiv.org/abs/2609.33110) | 2609.33110 |  |  |
| [Hamiltonian JEPA: Action-Conditioned World Models with an Inherited Control State](https://arxiv.org/abs/2609.33497) | 2609.33497 |  | [tmz-lab/hjepa](https://github.com/tmz-lab/hjepa) |
| [Bilinear World Models: Learning Representations with Structured Dynamics for Efficient Control](https://arxiv.org/abs/2609.36305) | 2609.36305 |  |  |
| [JEPA-TTT: Persistent Test-Time Training of Latent World Models for Planning under Dynamics Shifts](https://arxiv.org/abs/2610.00722) | 2610.00722 | NeurIPS 2026 Workshop on World Models in Physical AI | [ZhengQingJing/jepa-ttt-reproduction](https://github.com/ZhengQingJing/jepa-ttt-reproduction) (unofficial)<br>[mst-design2020/pbit-local-world-model](https://github.com/mst-design2020/pbit-local-world-model) (unofficial) |
| [AVL-JEPA: Preventing Causal Dynamics Information Collapse In Joint Embedding Predictive Architecture World Models](https://arxiv.org/abs/2610.03587) | 2610.03587 |  |  |
| [Frozen in a Frame: The Velocity Blind Spot in JEPA World Models](https://arxiv.org/abs/2610.04585) | 2610.04585 |  | [OliverZ-dot/TI-JEPA](https://github.com/OliverZ-dot/TI-JEPA) |
| [Preserving Unstable Modes Through Inverse Dynamics in JEPA World Models](https://arxiv.org/abs/2610.07540) | 2610.07540 |  | [LeoToso/JEPA_control](https://github.com/LeoToso/JEPA_control) |
| [MDN-VJEPA: Multimodal Probabilistic Joint-Embedding World Models](https://arxiv.org/abs/2610.13956) | 2610.13956 |  |  |
| [LeHami: Symplectic Latent Dynamics for World Models](https://arxiv.org/abs/2610.15267) | 2610.15267 |  | [rominay/LeHami](https://github.com/rominay/LeHami) |
| [DriveUniTok: A Unified Multimodal Tokenizer for Driving World-Action Models](https://arxiv.org/abs/2610.35044) | 2610.35044 |  |  |
| [Multi-Horizon Future Discovery for Physics-Informed Exploration](https://arxiv.org/abs/2610.35468) | 2610.35468 |  |  |
| [E0.5: From Reconstructive to Future-Predictive 3D Foundations for Robotic World-Action Modeling](https://arxiv.org/abs/2610.36011) | 2610.36011 |  |  |
| [AC-JEPA: Anchored Cross-Modal Joint Embedding Predictive Architecture for Visual-to-Symbolic Translation](https://arxiv.org/abs/2610.36493) | 2610.36493 |  |  |
| [SWIM: Learning What Matters from Behaviors for JEPA World Models](https://arxiv.org/abs/2610.36662) | 2610.36662 |  |  |
| [WorldFlow: Joint Video and 3D Motion Prediction via Large-Scale Pretraining](https://arxiv.org/abs/2610.39278) | 2610.39278 |  | [worldflow-rbs/worldflow](https://github.com/worldflow-rbs/worldflow) |
| [Bayesian Offline Multi-Agent Reinforcement Learning with Latent World Models](https://arxiv.org/abs/2610.39576) | 2610.39576 |  |  |
| [Learning momenta for Hamiltonian-based models](https://arxiv.org/abs/2611.01269) | 2611.01269 |  |  |
| [Identifiable Signed Causal Learning via Latent Stochastic Differential Equations for Inferring Brain Dynamic Effective Connectivity](https://arxiv.org/abs/2611.02876) | 2611.02876 |  | [Yiding00/ISCL](https://github.com/Yiding00/ISCL) |
| [ForceLDM: A Force-aware Latent Dynamics Model for Contact-Rich Manipulation](https://arxiv.org/abs/2611.03294) | 2611.03294 |  |  |
| [Embodied AI for Scientific Discovery: From Physical Action to Scientific Evidence](https://arxiv.org/abs/2611.04371) | 2611.04371 |  |  |
| [Comparing model representations and fitting methods for port-Hamiltonian system identification](https://arxiv.org/abs/2611.05031) | 2611.05031 |  | [SINTEF/PHSI](https://github.com/SINTEF/PHSI) |
| [SO(3)-Equivariant Learning on CAD Boundary Representations](https://arxiv.org/abs/2611.05449) | 2611.05449 |  | [UGent-CVAMO/so3brep](https://github.com/UGent-CVAMO/so3brep) |
| [Readable Is Not Steerable: Pre-Registered Tests of Physical Structure in Learned Fluid Representations](https://arxiv.org/abs/2611.05577) | 2611.05577 |  | [2025eb1100268-tech/readable-not-steerable](https://github.com/2025eb1100268-tech/readable-not-steerable) |
| [Dynamic Watermarking and Action-Conditioned Latent Dynamics for Secure Vision-Based Controllers](https://arxiv.org/abs/2611.07403) | 2611.07403 |  |  |
| [Equivariant Deep Learning in Direct-Product Space for Electronic-Structure Hamiltonian Prediction](https://arxiv.org/abs/2611.07695) | 2611.07695 |  |  |
| [Learning a patient world model for health system simulation in intensive care](https://arxiv.org/abs/2611.08392) | 2611.08392 |  |  |
| [Stochastic Port-Hamiltonian Gaussian Processes for Learning from Noisy Dynamics on Lie Groups](https://arxiv.org/abs/2611.10864) | 2611.10864 |  | [CVC-Lab/LieSPHGP](https://github.com/CVC-Lab/LieSPHGP) |
| [SurgWorld: Learning Surgical Representations Beyond Observation via Latent Prediction](https://arxiv.org/abs/2611.11140) | 2611.11140 |  |  |
| [DeepSoMo: Deformable Object Motion Estimation under Proprioceptive Partial Observability via Predictive Latent Dynamics](https://arxiv.org/abs/2611.11242) | 2611.11242 |  |  |
| [Good Views Are Not Enough: Global Counterexamples for Gaussian-Regularized JEPAs](https://arxiv.org/abs/2611.12137) | 2611.12137 |  |  |
| [ProTEUS: A mutation-resolved world model for closed-loop protein evolution](https://arxiv.org/abs/2611.13348) | 2611.13348 |  | [yikunpku/ProTEUS](https://github.com/yikunpku/ProTEUS) |
| [Evaluating LLM-Generated World Models for Neuro-Symbolic Reasoning](https://arxiv.org/abs/2611.14419) | 2611.14419 |  |  |
| [FOE-Dreamer: Deployment-Efficient Learning of Cyber Defense Policies in Operational Networks](https://arxiv.org/abs/2611.14880) | 2611.14880 |  |  |
| [Relative-energy stabilization of an irreversible port-Hamiltonian tubular reactor](https://arxiv.org/abs/2611.15088) | 2611.15088 |  |  |
| [Interactive Perception of Granular Materials via Robotic Scooping and Force-Torque Sensing](https://arxiv.org/abs/2611.15339) | 2611.15339 |  |  |
| [Asymmetric Multimodal Learning with Decomposed JEPAs](https://arxiv.org/abs/2611.16639) | 2611.16639 |  | [Vixel2006/D-JEPA](https://github.com/Vixel2006/D-JEPA) |
| [InertiaMPDD: Multimodal Personalized Depression Detection via Emotional Inertia-Inspired Dynamics Modeling](https://arxiv.org/abs/2611.16647) | 2611.16647 |  |  |
| [BoBDeLaN: Bounded-Bandwidth Context Adaptation for Deep Lagrangian Robot Control](https://arxiv.org/abs/2611.21209) | 2611.21209 |  |  |
| [SADL: On the Demand-Supply Geometry of Representation Collapse](https://arxiv.org/abs/2611.21596) | 2611.21596 |  | [zju3dv/SADL](https://github.com/zju3dv/SADL)<br>[jhairgallardo/minimal-sadl-lejepa](https://github.com/jhairgallardo/minimal-sadl-lejepa) (unofficial)<br>[followhll520-dev/jepa-sadl-intact-opt](https://github.com/followhll520-dev/jepa-sadl-intact-opt) (unofficial) |
| [Inertial Video World Models](https://arxiv.org/abs/2611.22314) | 2611.22314 |  |  |
| [Learning Agent-Centric Vision-Language-Action World Models for Autonomous Driving](https://arxiv.org/abs/2611.22880) | 2611.22880 |  |  |
| [SpikWM: Efficient End-to-End Spiking World Modeling for Visual Planning](https://arxiv.org/abs/2611.22981) | 2611.22981 |  | ShawnYE618/SpikWM (announced, not public yet) |
| [JEPA for astronomy: multi-survey spectral alignment puts stellar parameters on the leading principal axes](https://arxiv.org/abs/2611.23492) | 2611.23492 |  | Xiaosheng-Zhao/Multi-survey-Spectral-Alignment-with-JEPA (announced, not public yet) |
| [Risk-Triggered Search: Behavior-Preserving Safe Control](https://arxiv.org/abs/2611.24409) | 2611.24409 |  |  |
| [Reconstruction vs. Prediction Pre-Training of Discrete Video Representations for Continuous Control](https://arxiv.org/abs/2611.24781) | 2611.24781 |  | [rkosova/reprod_vs_semantic](https://github.com/rkosova/reprod_vs_semantic) (unofficial) |
| [MADJEPA: Enhanced Multi-Stage Joint-Embedding Predictive Architecture for Medical Anomaly Detection](https://arxiv.org/abs/2611.25194) | 2611.25194 |  | [Sabina085/madjepa](https://github.com/Sabina085/madjepa) |
| [DS3M: Deep structured state space models for nonlinear system identification on modern hardware](https://arxiv.org/abs/2611.25274) | 2611.25274 |  |  |
| [PRIO: Pre-trained Representation for Interactive Objects in 4D Worlds](https://arxiv.org/abs/2611.25500) | 2611.25500 |  |  |
| [PSM-WSM: Predictively Sufficient Multimodal World Social Modeling](https://arxiv.org/abs/2611.25835) | 2611.25835 |  |  |
| [World Models for Ocean Engineering: A Critical Review of Maritime Autonomy, Adaptive Latent Prediction, Digital Twins, and Biodiversity Monitoring](https://arxiv.org/abs/2611.28978) | 2611.28978 |  |  |
| [JEPA-Tuner: From Predictive Fine-Tuning to Asynchronous Execution of Vision-Language-Action Models](https://arxiv.org/abs/2611.29096) | 2611.29096 |  |  |
| [SilentWAM: Planning in the Masked State of a Diffusion World Model](https://arxiv.org/abs/2611.29125) | 2611.29125 |  |  |
| [Learning-Augmented QUBO for Time-Expanded Multi-Commodity Flow](https://arxiv.org/abs/2611.29711) | 2611.29711 |  |  |
| [What Should World Models Plan Over? Learning Geometry-Aligned Representations of Body Motion](https://arxiv.org/abs/2611.29759) | 2611.29759 |  |  |
| [Topology-Prior-Guided Regional Latent Dynamics for Transient Structural Response Prediction](https://arxiv.org/abs/2611.30293) | 2611.30293 |  |  |
| [Seeing Together, Acting Apart: Shared Environmental Understanding for Multi-Robot Navigation](https://arxiv.org/abs/2611.30310) | 2611.30310 |  |  |
| [ActField: Learning Action Effects as Continuous-Time Latent Dynamics](https://arxiv.org/abs/2611.30659) | 2611.30659 |  |  |
| [AeroJEPA: A Two-Stage Framework for Aerosol Forecasting with Joint-Embedding Predictive Learning](https://arxiv.org/abs/2611.30891) | 2611.30891 |  |  |
| [ReJEPA: Bounded Predictive Regulation for Latent World Models](https://arxiv.org/abs/2611.31910) | 2611.31910 |  |  |
| [VivaWorld: Long-Horizon Video World Model With Compositional 3D Priors](https://arxiv.org/abs/2611.33591) | 2611.33591 |  |  |
| [SCO-Hyper-Meta-Double-GroupNN: A Double-Group SU(2) Hyper-/Meta-Graph Neural Network for Cooperative Spin-Crossover Potential Energy Surfaces](https://arxiv.org/abs/2611.34547) | 2611.34547 |  |  |
| [Predicting Sight and Sound for Audio-Visual Perception, World Modeling and Intuitive Physics](https://arxiv.org/abs/2611.37579) | 2611.37579 |  |  |
| [Direct gradient modelling for efficient port-Hamiltonian neural networks](https://arxiv.org/abs/2611.39631) | 2611.39631 |  | [jsarkilahti/direct_gradient_modelling](https://github.com/jsarkilahti/direct_gradient_modelling) |
| [Hamilton-Jacobi Networks: Unifying Conserved-Quantity Discovery and Symplectic Trajectory Prediction](https://arxiv.org/abs/2611.40029) | 2611.40029 |  | [thomasGR9/Hamilton_Jacobi_NN](https://github.com/thomasGR9/Hamilton_Jacobi_NN) |
| [StepJEPA: Step-Level Joint-Embedding Prediction as a Paradigm for Latent Reasoning in Language Models](https://arxiv.org/abs/2611.40377) | 2611.40377 |  | [afz225/stepjepa](https://github.com/afz225/stepjepa) |
| [FreeAct: Demonstration-Free Robot Adaptation via Action-Grounded Generated Videos](https://arxiv.org/abs/2611.40406) | 2611.40406 |  |  |
| [Platonic Reasoning: Open-World Multimodal Reasoning Without Training on Paired Data](https://arxiv.org/abs/2611.41696) | 2611.41696 |  | [galilai-group/platonic-reasoning](https://github.com/galilai-group/platonic-reasoning) |
| [From World Dynamics to Task Progress: Task-State World Models for Embodied Decision-Making](https://arxiv.org/abs/2612.03548) | 2612.03548 |  |  |
| [Spectral Bias in Linear Port-Hamiltonian System Identification](https://arxiv.org/abs/2612.03655) | 2612.03655 |  |  |
| [Neural Energy Pumping-Damping: Underactuated Orbital Stabilisation With Approximate Matching](https://arxiv.org/abs/2612.03669) | 2612.03669 |  | [ombrook/Neural-Energy-Pumping-Damping](https://github.com/ombrook/Neural-Energy-Pumping-Damping) |
| [C-PHAST: Compositional Port-Hamiltonian World Models for Structured Dynamics Transfer](https://arxiv.org/abs/2612.03677) | 2612.03677 |  |  |
| [Behavioral Hijacking of World Models](https://arxiv.org/abs/2612.04135) | 2612.04135 |  | [OnionGreen123/SPiCA-prerelease](https://github.com/OnionGreen123/SPiCA-prerelease) |
| [Scholarly Communication Should Employ World Models to Make Implicit Knowledge Explicit](https://arxiv.org/abs/2612.04593) | 2612.04593 |  |  |
| [Continual Imitation Learning in World Action Models: Understanding Forgetting Across Modules](https://arxiv.org/abs/2612.04886) | 2612.04886 |  |  |
| [WiFo-MiWorld: Multimodal Sensing and Communication World Model with Wireless Foundation Model](https://arxiv.org/abs/2612.04901) | 2612.04901 |  |  |
| [ABot-World-0.5: Reliable Physical Intelligence via Scaling](https://arxiv.org/abs/2612.05986) | 2612.05986 |  |  |
| [LinearEWM: Linear-Time Action-Conditioned Embodied World Model as Robot Simulator](https://arxiv.org/abs/2612.10559) | 2612.10559 |  |  |
| [NFL-World: A Multimodal World Model for Understanding American Football Plays](https://arxiv.org/abs/2612.10827) | 2612.10827 |  |  |
| [Short Hops, Long Plans: Training-Free Long-Horizon Planning with JEPA World Models](https://arxiv.org/abs/2612.11606) | 2612.11606 |  | [TalOved1/Short_Hops_WM](https://github.com/TalOved1/Short_Hops_WM) |
| [Contact as a Unified World-Model Interface for Humanoid Whole-Body Interaction](https://arxiv.org/abs/2612.12429) | 2612.12429 |  |  |
| [QuMUSE: Generative Pretraining from Local Measurements for Characterizing Quantum Many-Body Ground States](https://arxiv.org/abs/2612.14451) | 2612.14451 |  |  |
| [Wireless World Model Toward AI-Native Air Interfaces: A Multimodal Foundation Model forGeneralizable Physical-Layer Intelligence](https://arxiv.org/abs/2612.14476) | 2612.14476 |  | [Yuhangnudt/Wireless-World-Model](https://github.com/Yuhangnudt/Wireless-World-Model) |
| [Differentiable renewal networks for learning interpretable non-Markovian dynamics](https://arxiv.org/abs/2612.16195) | 2612.16195 |  | [AI-MathPhys/diff-renewal-network](https://github.com/AI-MathPhys/diff-renewal-network) |
| [Mitigating Feature Suppression in JEPA through Temporal Discrimination and Difficulty Prediction](https://arxiv.org/abs/2612.16728) | 2612.16728 |  |  |
| [Asymptotically Optimal Sampling Grids for Bilinear Control Systems with Application to Open Quantum Systems](https://arxiv.org/abs/2612.16753) | 2612.16753 |  |  |
| [Decoding JEPAs in Ultrasound Imaging](https://arxiv.org/abs/2612.18609) | 2612.18609 |  | [mcrespo-a/DecJEPA](https://github.com/mcrespo-a/DecJEPA) |
| [Topology Governs Steerability: Geometry and Causal Control of Physical Variables in V-JEPA 2](https://arxiv.org/abs/2612.18975) | 2612.18975 |  |  |
| [From Pixels to Structure: Compact State-Space Memory for Video World Models](https://arxiv.org/abs/2612.21326) | 2612.21326 |  |  |
| [PWM: Supply--Demand-Informed Conditional Koopman World Model for Probabilistic Electricity Forecasting](https://arxiv.org/abs/2612.21397) | 2612.21397 |  |  |
| [I-HWM: Identifiable Phase Space for Hamiltonian World Models](https://arxiv.org/abs/2612.22529) | 2612.22529 |  | [Stellaris167/I-HWM](https://github.com/Stellaris167/I-HWM) |
| [Operator Language Model: a world model of PDEs with the precision of numerical solvers](https://arxiv.org/abs/2612.22806) | 2612.22806 |  |  |
| [SolarJEPA: Multimodal Self-Supervision for Solar Forecasting with Transition Alignment](https://arxiv.org/abs/2612.24096) | 2612.24096 |  |  |
| [World Models for Visual Fusion: Persistent Scene Estimation under Sensor Degradation](https://arxiv.org/abs/2612.24587) | 2612.24587 |  |  |
| [Resolving Rotational Ambiguity in JEPA World Models with Anisotropic Predictors](https://arxiv.org/abs/2612.24874) | 2612.24874 |  | [Carmenwang0724/ap-jepa](https://github.com/Carmenwang0724/ap-jepa) |
| [Don't Open the Box: Evolving Matter in Latent Space with Self-Consistent Electro-Atomic World Models](https://arxiv.org/abs/2612.24987) | 2612.24987 |  |  |
| [World Model Planning for Autonomous Mobile Energy Storage in Distribution Network Restoration](https://arxiv.org/abs/2612.25117) | 2612.25117 |  |  |
| [Inertial-JEPA: Efficient Object-Centric World Modeling Based on Inertial Residuals](https://arxiv.org/abs/2612.26477) | 2612.26477 |  |  |
| [Inside the Maze: Explicit Planning Costs for Navigation Latent World Models](https://arxiv.org/abs/2612.27870) | 2612.27870 |  |  |
| [Multiple Shooting for Gradient-Based Planning with World Models](https://arxiv.org/abs/2612.27954) | 2612.27954 |  |  |
| [Nambu World Model with Volume Preservation](https://arxiv.org/abs/2612.28314) | 2612.28314 |  |  |
| [DyNeCo: Dynamics-Guided Predictive Compression of Neural Population Activity](https://arxiv.org/abs/2612.28624) | 2612.28624 |  |  |
| [MosaicPFN: Behavioral Operator Tables for Agent World Modeling](https://arxiv.org/abs/2612.28765) | 2612.28765 |  | HKBU-KnowComp/MosaicPFN (announced, not public yet) |
| [Topology Is All You Need in Latent Spaces: Exact Predictive Shape from Hamiltonian Rollouts to Zeta Arithmetic](https://arxiv.org/abs/2612.32411) | 2612.32411 |  |  |
| [Minimally Intrusive Distribution Regularization for End-to-End Latent World Models](https://arxiv.org/abs/2612.32733) | 2612.32733 |  |  |
| [Quantize Dynamics, Not States: Tangent-Preserving Quantization for Video Diffusion Transformers](https://arxiv.org/abs/2612.32942) | 2612.32942 |  |  |
| [New General Maximum Principles for Optimal Control of Stochastic Differential Equations with Random Jumps --- A Random Field Approach](https://arxiv.org/abs/2612.33013) | 2612.33013 |  |  |
| [An autoregressive latent world model for forecasting three-dimensional CO2 storage states between monitoring surveys](https://arxiv.org/abs/2612.33459) | 2612.33459 |  |  |
| [States Before Pixels: Large-scale Text-to-Video Generation in Representation Space](https://arxiv.org/abs/2612.35523) | 2612.35523 |  |  |
| [Atlas: Persistent Spatial Memory for Map-Grounded World Generation](https://arxiv.org/abs/2612.35528) | 2612.35528 |  |  |
| [Quiet Multi-Agent Systems via Predictive World Modeling and Selective Communications](https://arxiv.org/abs/2612.35942) | 2612.35942 |  |  |
| [Behavior-Aligned Causal Transformer for Real-Time Neural Population Decoding](https://arxiv.org/abs/2612.36515) | 2612.36515 |  |  |
| [JEPA Dots 2: Toward General Physical Intelligence](https://arxiv.org/abs/2612.36972) | 2612.36972 |  |  |
| [PINT-JEPA: Spatiotemporal Physics-Informed Joint-Embedding Predictive Architectures for Scientific Forecasting](https://arxiv.org/abs/2612.37399) | 2612.37399 |  |  |
| [Geometric Memory Thresholds and Hidden Bias in Learning Equilibrium States](https://arxiv.org/abs/2612.40083) | 2612.40083 |  |  |
| [MemAnchor: Memory-Anchored Denoising for Video World Models](https://arxiv.org/abs/2612.40151) | 2612.40151 |  |  |
| [Do Embeddings Know the Physical States? A Benchmark for Representations of Environmental Ecosystems](https://arxiv.org/abs/2612.40380) | 2612.40380 |  |  |
| [EquiKey: Object-Centric SE(3)-Equivariant Keypose Guidance for One-Shot VLA Adaptation](https://arxiv.org/abs/2612.40587) | 2612.40587 |  |  |
| [ORIGIN-0: Embracing Action-Centric Physical AI Pretraining](https://arxiv.org/abs/2612.40796) | 2612.40796 |  | [your-org/your-repo](https://github.com/your-org/your-repo) |
| [Applications of world models in autonomous driving](https://arxiv.org/abs/2612.40879) | 2612.40879 |  |  |
| [Acquisition-Physics-Defined Joint-Embedding Multi-View Learning for 3D Computed Tomography](https://arxiv.org/abs/2612.41174) | 2612.41174 |  |  |
| [Does Representation Alignment Make Video Diffusion Models Understand Intuitive Physics Better?](https://arxiv.org/abs/2612.44044) | 2612.44044 |  | [detsubh/CS7170-Project](https://github.com/detsubh/CS7170-Project) |
| [Learning Fermion-to-Qubit Mappings with Stochastic Invertible Circuits](https://arxiv.org/abs/2612.44958) | 2612.44958 |  |  |
| [Learning to Drive from the Future, Planning Trajectories in One Forward Pass](https://arxiv.org/abs/2612.45006) | 2612.45006 |  |  |
| [From Goal Competence to Predictive World Models in POMDPs](https://arxiv.org/abs/2612.45693) | 2612.45693 |  |  |
| [S^2-JEPA: Self-Indexed Slots for Reconstruction-Free Structured World Models](https://arxiv.org/abs/2612.48468) | 2612.48468 |  |  |
| [Modeling Longitudinal Patient States with an EHR World Model](https://arxiv.org/abs/2612.51114) | 2612.51114 |  | [MAGIC-AI4Med/EHR-State](https://github.com/MAGIC-AI4Med/EHR-State) |

## 3D, spatial and object-centric models

Point-cloud, depth, LiDAR, 3D-scene, object-centric and graph-structured predictive models.

| Paper | arXiv | Published | Code |
|---|---|---|---|
| [Structured World Belief for Reinforcement Learning in POMDP](https://arxiv.org/abs/2107.08577) | 2107.08577 |  |  |
| [Point-JEPA: A Joint Embedding Predictive Architecture for Self-Supervised Learning on Point Cloud](https://arxiv.org/abs/2404.16432) | 2404.16432 | [WACV 2025](https://doi.org/10.1109/WACV61041.2025.00714) | [Ayumu-J-S/Point-JEPA](https://github.com/Ayumu-J-S/Point-JEPA) |
| [3D-JEPA: A Joint Embedding Predictive Architecture for 3D Self-Supervised Representation Learning](https://arxiv.org/abs/2409.15803) | 2409.15803 |  |  |
| [PlaySlot: Learning Inverse Latent Dynamics for Controllable Object-Centric Video Prediction and Planning](https://arxiv.org/abs/2502.07600) | 2502.07600 |  |  |
| [POMA-3D: The Point Map Way to 3D Scene Understanding](https://arxiv.org/abs/2511.16567) | 2511.16567 | [CVPR Findings 2026](https://doi.org/10.1109/CVPRF71909.2026.00699) |  |
| [CrossJEPA: Cross-Modal Joint-Embedding Predictive Architecture for Efficient 3D Representation Learning from 2D Images](https://arxiv.org/abs/2511.18424) | 2511.18424 |  |  |
| [Semantic Belief-State World Model for 3D Human Motion Prediction](https://arxiv.org/abs/2601.03517) | 2601.03517 |  |  |
| [Causal-JEPA: Learning World Models through Object-Level Latent Masking](https://arxiv.org/abs/2602.11389) | 2602.11389 | ICML 2026 | [galilai-group/cjepa](https://github.com/galilai-group/cjepa)<br>[Maverick-Ansh/causal-jepa-repro](https://github.com/Maverick-Ansh/causal-jepa-repro) (unofficial) |
| [Self-Supervised JEPA-based World Models for LiDAR Occupancy Completion and Forecasting](https://arxiv.org/abs/2602.12540) | 2602.12540 |  |  |
| [UWM-JEPA: Predictive World Models That Imagine in Belief Space](https://arxiv.org/abs/2605.25313) | 2605.25313 |  | [santoshkumarradha/uwm-jepa](https://github.com/santoshkumarradha/uwm-jepa) |
| [Neural Voxel Dynamics: Learning Volumetric Feature Advection for 3D Physics in V-JEPA Latent Space](https://arxiv.org/abs/2606.26410) | 2606.26410 |  |  |
| [J-LAW: Joint Localization and Action-Conditioned World Modeling via Coupled Latent Factor Graphs](https://arxiv.org/abs/2606.28712) | 2606.28712 |  |  |
| [JEPADepth: Masked Predictive Representation Learning for Self-Supervised Monocular Depth Estimation](https://arxiv.org/abs/2607.26600) | 2607.26600 |  | [ionut-grigore99/JEPADepth](https://github.com/ionut-grigore99/JEPADepth) |
| [SR-JEPA: Learning Predictive Latent State in 3D Scenes](https://arxiv.org/abs/2608.05774) | 2608.05774 |  |  |
| [Does Latent Planning Survive Point Clouds? Action-Conditioned JEPA World Models for Geometric Observations and Goals](https://arxiv.org/abs/2608.29434) | 2608.29434 |  | [fafraob/point-lewm](https://github.com/fafraob/point-lewm) |
| [MotionJEPA: Preventing Temporal Feature Collapse by Capturing Visual Changes in Latent Space](https://arxiv.org/abs/2609.23881) | 2609.23881 |  | [mkarmann/motion-jepa](https://github.com/mkarmann/motion-jepa) |
| [4DGS-JEPA: Temporally Compositional Joint-Embedding Prediction for Dynamic Gaussian Splatting](https://arxiv.org/abs/2609.25036) | 2609.25036 |  | [Hongyang-Du/4DGS-JEPA](https://github.com/Hongyang-Du/4DGS-JEPA) (unofficial) |
| [BeliefGraph-JEPA: Structured Latent World Models for Action-Conditioned Time Series](https://arxiv.org/abs/2610.05409) | 2610.05409 |  |  |
| [GAWM: A Compact Latent World-Action Model for Multi-Task Robot Manipulation](https://arxiv.org/abs/2610.37091) | 2610.37091 |  | [gaoxiang12/ga-wm](https://github.com/gaoxiang12/ga-wm) |
| [JEPA-Inspired Latent Field Prediction for Sparse-Pilot MIMO-OFDM Channel Reconstruction](https://arxiv.org/abs/2610.37391) | 2610.37391 |  |  |
| [Representing the Unseen: Rethinking Visual Imagination for Spatial Reasoning](https://arxiv.org/abs/2610.37437) | 2610.37437 |  |  |
| [Understanding the limits of latent world models](https://arxiv.org/abs/2610.37588) | 2610.37588 |  | [dynamical-inference/faithful-world-models](https://github.com/dynamical-inference/faithful-world-models) |
| [Seeing and Imagining as One: Unified Video Generation and 4D Perception for Embodied World Modeling](https://arxiv.org/abs/2610.39232) | 2610.39232 |  | [gensight-rbs/gensight](https://github.com/gensight-rbs/gensight) |
| [GROME: GROunding Factorized MEmory into Video World Models](https://arxiv.org/abs/2610.39812) | 2610.39812 |  |  |
| [HiFOR: Hierarchical Foresight with Action-Guided World Grounding for Vision-Language-Action Model](https://arxiv.org/abs/2610.40373) | 2610.40373 |  |  |
| [Fight World Model: Customizable Combat through Visual Interaction Proxies](https://arxiv.org/abs/2610.40607) | 2610.40607 |  | [fight-world-model/FWM](https://github.com/fight-world-model/FWM) |
| [L3G-World: Real-Time Infinite World Generation with Latent 3D Gaussian Memory](https://arxiv.org/abs/2610.40614) | 2610.40614 |  | [cvlab-kaist/L3G-World](https://github.com/cvlab-kaist/L3G-World) |
| [Xiaomi Auto World Model 2.0: Causal World Models for Real-World Driving and Embodied Intelligence](https://arxiv.org/abs/2611.01677) | 2611.01677 |  |  |
| [AgiWorld: An Agentic Video World Model for Building Persistent Worlds](https://arxiv.org/abs/2611.02341) | 2611.02341 |  |  |
| [INTERACT: Learning Interaction-Aware World Dynamics from Driving Videos for Autonomous Driving](https://arxiv.org/abs/2611.02526) | 2611.02526 |  |  |
| [FlowBench: Counterfactual Imagination Training for Spatial Intelligence](https://arxiv.org/abs/2611.03937) | 2611.03937 |  | [liuyifan22/FlowBench](https://github.com/liuyifan22/FlowBench) |
| [Physical Experience Builds Continual Spatial World Models](https://arxiv.org/abs/2611.04016) | 2611.04016 |  |  |
| [Hybrid Particle-Voxel Dynamics for Multimodal 3D World Simulation](https://arxiv.org/abs/2611.04492) | 2611.04492 |  |  |
| [Trajectory Evaluation via Rollout-Free World Model for End-to-end Autonomous Driving](https://arxiv.org/abs/2611.05072) | 2611.05072 |  | [Rupertail/RFWorld](https://github.com/Rupertail/RFWorld) |
| [TouchéWorld tech report : Towards Online Unified Camera--Hand Exploration in Generative Worlds](https://arxiv.org/abs/2611.06061) | 2611.06061 |  | [yjainqdc/ToucheWorld](https://github.com/yjainqdc/ToucheWorld) |
| [GEKey: Learning Geodesic Eccentric 3D Keypoints via Self-Supervision](https://arxiv.org/abs/2611.07677) | 2611.07677 | [Proceedings of the British Machine Vision Conference 2026 2026](https://doi.org/10.5244/c.40.167) | [Pierreoo/GEKey](https://github.com/Pierreoo/GEKey) |
| [ObjectWorld: Scaling Object-Centric World Models with A Large-Scale 3D Full-Object Flow Dataset](https://arxiv.org/abs/2611.11085) | 2611.11085 |  |  |
| [DexForesight: Grounding Dexterous Policies with Implicit Spatial Foresight](https://arxiv.org/abs/2611.11166) | 2611.11166 |  |  |
| [ForeAct: Geometry-Guided Action Learning from World Representations](https://arxiv.org/abs/2611.11500) | 2611.11500 |  | [Bulrush666/ForeAct](https://github.com/Bulrush666/ForeAct) |
| [QCC-WM: Linking Macro-State Dynamics and Visual Generation via Quotient Causal Construction](https://arxiv.org/abs/2611.12353) | 2611.12353 |  |  |
| [LaST0.5: A Generalist World Action Model with Interaction-Centric Latent Reasoning](https://arxiv.org/abs/2611.14048) | 2611.14048 |  |  |
| [From Video Frames to Robot Meta-Frames: A Unified Latent Interface for World Action Models](https://arxiv.org/abs/2611.14365) | 2611.14365 |  | [showlab/MetaWAM](https://github.com/showlab/MetaWAM) |
| [CoCode-World: Shared 3D Proxy Representation for Multi-Player World Models](https://arxiv.org/abs/2611.15602) | 2611.15602 |  |  |
| [Spatial Foundry: A Multimodal Dataset for Spatial Intelligence](https://arxiv.org/abs/2611.17318) | 2611.17318 |  |  |
| [ResWAM: Learning What Changes, Not What Stays, for World-Action Models](https://arxiv.org/abs/2611.19559) | 2611.19559 |  | [OPTML-Group/ResWAM](https://github.com/OPTML-Group/ResWAM) |
| [FailureGen: Scalable Robot Failure Data Generation with World Models](https://arxiv.org/abs/2611.22367) | 2611.22367 |  |  |
| [CascadeJEPA: Enhancing 3D Geometric Representations via Spatially Coupled Cascaded Prediction](https://arxiv.org/abs/2611.22686) | 2611.22686 |  |  |
| [Z-sight: Unifying Vision-Language-Action and Latent World Modeling](https://arxiv.org/abs/2611.24940) | 2611.24940 |  |  |
| [Hierarchical Spatiotemporal World Modeling with Content-Adaptive Spatial Addressing](https://arxiv.org/abs/2611.25610) | 2611.25610 |  |  |
| [Point Dynamics as Proxy for Robotic World Models](https://arxiv.org/abs/2611.25946) | 2611.25946 |  |  |
| [Plan4D: Generative Plannable 4D Worlds](https://arxiv.org/abs/2611.26516) | 2611.26516 |  | [AMAP-ML/plan4d](https://github.com/AMAP-ML/plan4d) |
| [SOAR: Training-Free Rank-Consistent Rollout Compression for Latent World Model Planning](https://arxiv.org/abs/2611.27639) | 2611.27639 |  | [starrywiki/SOAR](https://github.com/starrywiki/SOAR) |
| [KineState-SWAM: A Surgical World Action Model with Explicit Kinematics and Causal Interaction Dynamics](https://arxiv.org/abs/2611.28871) | 2611.28871 |  |  |
| [Detecting Is Not Choosing: What a World Model Needs to Keep a VLA Policy Safe](https://arxiv.org/abs/2611.29553) | 2611.29553 |  |  |
| [EnvTrap: Revealing the Environment-Only Attack Surface in Embodied AI via Consequence-Blind Action Execution](https://arxiv.org/abs/2611.30004) | 2611.30004 |  | [INKSIR/Envtrap](https://github.com/INKSIR/Envtrap) |
| [One Latent World for Heterogeneous LiDARs: A Scan Pattern Agnostic 4D World Model via Direct Ray Decoding](https://arxiv.org/abs/2611.30007) | 2611.30007 |  |  |
| [MOVER: Planning Beyond Motion](https://arxiv.org/abs/2611.30022) | 2611.30022 |  |  |
| [SWAM: State-aware World Action Model for Multi-Agent 3D Environments](https://arxiv.org/abs/2611.30042) | 2611.30042 |  |  |
| [FoveaWAM: Role-Aware 4D World-Action Modeling for Dynamic Manipulation](https://arxiv.org/abs/2611.31705) | 2611.31705 |  |  |
| [Dreamcatcher: Remembering What Surprises a World Model in Video Streams](https://arxiv.org/abs/2611.31765) | 2611.31765 |  |  |
| [DraftKV: Protecting Persistent Worlds through Hierarchical Streaming Retrieval](https://arxiv.org/abs/2611.31944) | 2611.31944 |  | [TillyEndless/DraftKV](https://github.com/TillyEndless/DraftKV) |
| [SPAR: Self-Referenced World-Model Rewards for Physical Alignment in Video Generation](https://arxiv.org/abs/2611.31958) | 2611.31958 |  |  |
| [Do Occupancy World Models Really Follow Actions?](https://arxiv.org/abs/2611.32029) | 2611.32029 |  |  |
| [SurgGenesis: A Generative Surgical World Model for Future-Aware Surgical Understanding](https://arxiv.org/abs/2611.32054) | 2611.32054 |  |  |
| [OmniPersist: Persistent Dynamic World Modeling via Coupled Panoramic Evolution](https://arxiv.org/abs/2611.32473) | 2611.32473 |  | [cszhilu1998/OmniPersist](https://github.com/cszhilu1998/OmniPersist) |
| [MemAnchorWorld: A Sparse World Model with Horizon-Conditioned Memory Retrieval for Autonomous Driving](https://arxiv.org/abs/2611.32745) | 2611.32745 |  |  |
| [DreamTour: Layout Steering for Training-Free World Exploration](https://arxiv.org/abs/2611.33378) | 2611.33378 |  |  |
| [SplatWAM: Splatting World Action Models for Real-Time 3D Imagination](https://arxiv.org/abs/2611.33467) | 2611.33467 |  |  |
| [Aegis-VLA: Reliability-Gated Action Refinement via a Trajectory World Model for Dynamic Object Manipulation](https://arxiv.org/abs/2611.33993) | 2611.33993 |  |  |
| [Motion Beyond Pixels: Learning Future Visual Representations for Object-Centric Dynamics](https://arxiv.org/abs/2611.34644) | 2611.34644 |  |  |
| [Mundo: Towards Customizable World Models](https://arxiv.org/abs/2611.37932) | 2611.37932 |  | [Luo-Yihang/Mundo](https://github.com/Luo-Yihang/Mundo) |
| [GenLPO: Generation-Informed Local Preference Optimization for Driving World Models](https://arxiv.org/abs/2611.38965) | 2611.38965 |  |  |
| [ActTrail: Action-Faithful Video World Modeling with Predicted Point Trajectories](https://arxiv.org/abs/2611.40621) | 2611.40621 |  |  |
| [Supervise Relations, Not Answers: Relational State Identification for Spatial World Models](https://arxiv.org/abs/2611.41228) | 2611.41228 |  |  |
| [Interpreting Driving World Models with Spatial Block-Sparse Features](https://arxiv.org/abs/2611.41523) | 2611.41523 |  |  |
| [GOLeWM: Learning Object-Centric World Models with Joint Global and Slot Prediction](https://arxiv.org/abs/2611.41536) | 2611.41536 |  |  |
| [HoloMotion-2 Technical Report](https://arxiv.org/abs/2611.41643) | 2611.41643 |  | [HorizonRobotics/HoloMotion](https://github.com/HorizonRobotics/HoloMotion) |
| [Navigation Code World Model: Decoupling Semantic Path Planning from Visual Rendering](https://arxiv.org/abs/2611.41729) | 2611.41729 |  | [chenhongjin811/NavCWM-Code](https://github.com/chenhongjin811/NavCWM-Code) |
| [RoMA: VLM as Universal Robot Policy via Environment Scaling](https://arxiv.org/abs/2611.41797) | 2611.41797 |  | [vlm-as-policy/RoMA](https://github.com/vlm-as-policy/RoMA)<br>[tzhazuma/agentic-sim2real-repro](https://github.com/tzhazuma/agentic-sim2real-repro) (unofficial) |
| [World Turing Machine: Learning Read-Write Memory for 3D Worlds](https://arxiv.org/abs/2612.00140) | 2612.00140 |  |  |
| [Anticipating Physical Consequences: Skill-Conditioned World Tokens for Robotic Manipulation](https://arxiv.org/abs/2612.01845) | 2612.01845 |  |  |
| [CohereWorld: Reinforcing Spatial and Long-Horizon Consistency in Interactive World Models](https://arxiv.org/abs/2612.02452) | 2612.02452 |  |  |
| [Wander-VAG: Unified Video-Action-Geometry World Modeling for Causal Panoramic Exploration](https://arxiv.org/abs/2612.03099) | 2612.03099 |  |  |
| [PhysVerse: Deformable Simulation-Ready 4D World Modeling from Monocular Videos](https://arxiv.org/abs/2612.04049) | 2612.04049 |  |  |
| [Fast and Adaptive Visual Memory for Video and World Models](https://arxiv.org/abs/2612.04174) | 2612.04174 |  |  |
| [WorldPrism: 3D Consistency for Video World Models via Bidirectional Cross-Space Verification](https://arxiv.org/abs/2612.04777) | 2612.04777 |  |  |
| [UA-WMP: Uncertainty-Aware World Models toward Robust Perceptive Legged Locomotion over Challenging Terrains](https://arxiv.org/abs/2612.04822) | 2612.04822 |  |  |
| [A Generalist World Model of Human Anatomy from Sparse Medical Observations](https://arxiv.org/abs/2612.04833) | 2612.04833 |  |  |
| [GRIPWorld: Interaction-Aware Robot World Modeling with Single-Pass Geometric Guidance](https://arxiv.org/abs/2612.04926) | 2612.04926 |  |  |
| [Why Reconstruction Hurts Driving: Minimal Sufficient World-Action Models via Action-Sensitive Bisimulation Flow Matching](https://arxiv.org/abs/2612.05187) | 2612.05187 |  | [cuijianxun/MinSu-WAM](https://github.com/cuijianxun/MinSu-WAM) |
| [WBench-Long: Benchmarking Interactive World Models from Minute to Hour](https://arxiv.org/abs/2612.05396) | 2612.05396 |  | [meituan-longcat/WBench](https://github.com/meituan-longcat/WBench) |
| [Worlds at Anchor: Consistent Multi-Agent World Generation with 3D Anchors](https://arxiv.org/abs/2612.09618) | 2612.09618 |  | [kowoonho/Worlds-at-Anchor](https://github.com/kowoonho/Worlds-at-Anchor) |
| [Decoupling Spatial Memory in Navigation World Models](https://arxiv.org/abs/2612.09794) | 2612.09794 |  |  |
| [From Editable Task Rules to Robot Videos: A Spatiotemporal Code World Model](https://arxiv.org/abs/2612.10326) | 2612.10326 |  | [AricLau07/ST-CWM-A-Spatiotemporal-Code-World-Mode](https://github.com/AricLau07/ST-CWM-A-Spatiotemporal-Code-World-Mode) |
| [Placing the Bottleneck: Spatial Latent Scene Representations for World Models](https://arxiv.org/abs/2612.11483) | 2612.11483 |  |  |
| [Precision As You Need: A Stochastic-Computing Mixture-of-Precision Neural Network Accelerator](https://arxiv.org/abs/2612.12358) | 2612.12358 |  | [CrucibleComputingGroup/scmp_kernels](https://github.com/CrucibleComputingGroup/scmp_kernels) |
| [Journey Dataset: Connecting Scenes and Motion Along a 400km Walk](https://arxiv.org/abs/2612.12714) | 2612.12714 |  |  |
| [HS-CVR: Test-Time Scaling with World Models for Spatial Reasoning](https://arxiv.org/abs/2612.13006) | 2612.13006 |  |  |
| [ExoRoute: Activity-Aware Exocentric Conditioning for Exocentric-to-Egocentric Video Generation](https://arxiv.org/abs/2612.13049) | 2612.13049 |  |  |
| [ActRefiner: Spatially Grounded Action Conditioning for Precise Action Following in World Models](https://arxiv.org/abs/2612.13170) | 2612.13170 |  | [ActRefiner/actrefiner.github.io](https://github.com/ActRefiner/actrefiner.github.io) |
| [What Memory Do World Models Need?](https://arxiv.org/abs/2612.13504) | 2612.13504 |  | [Aswhalefall/AptMem](https://github.com/Aswhalefall/AptMem) |
| [WorldScape 3.0: Reality-Grounded Agentic World Models for Open-Ended Interaction](https://arxiv.org/abs/2612.15307) | 2612.15307 |  |  |
| [Film2World: Reconstructing Worlds from Edited Films through Semantic and Geometric Reasoning](https://arxiv.org/abs/2612.16144) | 2612.16144 |  |  |
| [PersistentMem: Continual 3D Memory for Long-Horizon Video World Models](https://arxiv.org/abs/2612.16990) | 2612.16990 |  |  |
| [Boosting Driving World Models with LiDAR Supervision](https://arxiv.org/abs/2612.17126) | 2612.17126 |  | [valeoai/JoLI](https://github.com/valeoai/JoLI) |
| [3D Coding: Foundations, Representations, Methods, Benchmarks, and Applications](https://arxiv.org/abs/2612.17181) | 2612.17181 |  | [Halley-Lab/Awesome-3D-Coding](https://github.com/Halley-Lab/Awesome-3D-Coding) |
| [RingMo-World: A World Modeling Framework for Dynamic Remote Sensing Perception, Understanding, Prediction, and Generation](https://arxiv.org/abs/2612.20098) | 2612.20098 | [IEEE Transactions on Geoscience and Remote Sensing 2026](https://doi.org/10.1109/tgrs.2026.3762890) |  |
| [World Models as Non-Fading Diversity: Probabilistic 3D JEPA for Hybrid Digital-Analog Semantic Communication](https://arxiv.org/abs/2612.20446) | 2612.20446 |  |  |
| [Fast World Models Without Losing Sight of Objects](https://arxiv.org/abs/2612.20875) | 2612.20875 |  |  |
| [360°-JEPA: Latent Prediction Is All You Need](https://arxiv.org/abs/2612.22573) | 2612.22573 |  | [DeepCybo-PhysAI/360-JEPA](https://github.com/DeepCybo-PhysAI/360-JEPA) |
| [Just-in-Time Worlds: An Agentic World Model That Grows Where You Go](https://arxiv.org/abs/2612.22951) | 2612.22951 |  | [TencentARC/JiT-World](https://github.com/TencentARC/JiT-World) |
| [Cosmos-Latent-Policy: Video Foundation Model is Action Policy Learner in Latent Space](https://arxiv.org/abs/2612.23913) | 2612.23913 |  |  |
| [SphereShift-JEPA: Difficulty-Guided Spherical Mask Shifting for Panoramic Representation Learning](https://arxiv.org/abs/2612.24306) | 2612.24306 |  |  |
| [Film World Model: Films as Observations of Executable Worlds](https://arxiv.org/abs/2612.24488) | 2612.24488 |  |  |
| [Tour the World Using Internet Photos](https://arxiv.org/abs/2612.25140) | 2612.25140 |  |  |
| [MoWorld-1.5: A Reconstruction-Native World Model for Navigable 3D Worlds](https://arxiv.org/abs/2612.27264) | 2612.27264 |  |  |
| [COMET: Compositional Memory for Temporally Consistent World Models](https://arxiv.org/abs/2612.28018) | 2612.28018 |  |  |
| [Decoupled Latent Dynamics for Reconstruction-Free World Models](https://arxiv.org/abs/2612.28582) | 2612.28582 |  |  |
| [LotusTea-Bench: Benchmarking Interaction-Induced State Memory in Video World Models](https://arxiv.org/abs/2612.28941) | 2612.28941 |  | [EvoPhys-AI/LotusTea](https://github.com/EvoPhys-AI/LotusTea) |
| [Embodied Services: A Critical Review of Commitments, Computation, and Verification in Physical Space](https://arxiv.org/abs/2612.30828) | 2612.30828 |  |  |
| [Res-JEPA: Residual Prediction for Latent World Modeling](https://arxiv.org/abs/2612.30832) | 2612.30832 |  |  |
| [Spatial Intelligence: Foundations, Architectures, Methodologies, Applications and Challenges](https://arxiv.org/abs/2612.31362) | 2612.31362 |  |  |
| [SlotWorld: A Fast Object-Centric World Model for Robot Learning](https://arxiv.org/abs/2612.32619) | 2612.32619 |  |  |
| [Mind the Space: Benchmarking Spatial State Evolution in Video World Models](https://arxiv.org/abs/2612.32905) | 2612.32905 |  | [XinyunLiu123/MTS-Bench](https://github.com/XinyunLiu123/MTS-Bench) |
| [WorldState: Scalable Implicit Memory for Interactive Video World Models](https://arxiv.org/abs/2612.34122) | 2612.34122 |  |  |
| [Hy World 3: Towards High-Resolution, Large-Scale, and Editable 3D Worlds Generation](https://arxiv.org/abs/2612.34622) | 2612.34622 |  |  |
| [Angular Low-Frequency Modeling and Action Refinement for General Vision-and-Language Navigation](https://arxiv.org/abs/2612.34667) | 2612.34667 |  |  |
| [Learning a Spatial Memory Codec for Video World Models](https://arxiv.org/abs/2612.36761) | 2612.36761 |  |  |
| [World Representation Policy: Predictive World Modeling for Scalable Robot Learning Beyond Visual Reconstruction](https://arxiv.org/abs/2612.36783) | 2612.36783 |  |  |
| [VoxWM: A Self-Evolving Voxel World Model](https://arxiv.org/abs/2612.37697) | 2612.37697 |  | [MengmaoR/VoxWM](https://github.com/MengmaoR/VoxWM) |
| [Emergence of a minimal world model in model-free agents -- shaped by the body it helps regulate](https://arxiv.org/abs/2612.37772) | 2612.37772 |  | [MathisImm/world-models-in-rl-agents](https://github.com/MathisImm/world-models-in-rl-agents) |
| [PAVE: Prompt-Aligned Video Exploration via Training-Free Inpainting-to-Video World Model](https://arxiv.org/abs/2612.37847) | 2612.37847 |  |  |
| [DreamJEPA: Scaling Observation Fidelity from Traffic Maps to Cameras](https://arxiv.org/abs/2612.37926) | 2612.37926 |  |  |
| [Deep Reinforcement Learning for Planetary Exploration: Deploying IoT Networks During Descent to Titan](https://arxiv.org/abs/2612.37969) | 2612.37969 |  |  |
| [Re3D: Towards Agentic Spatial Reasoning via Recursive 3D-Guided Evolution from Videos](https://arxiv.org/abs/2612.39166) | 2612.39166 |  | Hefeng13/RE3D (announced, not public yet) |
| [WorldVerse: Any Views To Compose, One World To Traverse](https://arxiv.org/abs/2612.39578) | 2612.39578 |  |  |
| [UniTWM: Unified Target-Centric World Modeling for Embodied Visual Tracking](https://arxiv.org/abs/2612.40159) | 2612.40159 |  |  |
| [Prototype-Grounded World Model for Tooth Alignment with Joint-Embedding Predictive Architecture](https://arxiv.org/abs/2612.40207) | 2612.40207 |  |  |
| [PNEO: Pairwise Neural Energy Operators for Scalable Collision Dynamics of 3D Deformable Objects](https://arxiv.org/abs/2612.40383) | 2612.40383 |  |  |
| [WorldPACE: Physically Aligned Post-Training for Reliable World Modeling](https://arxiv.org/abs/2612.40834) | 2612.40834 |  |  |
| [Spatial World Model: Spatially Structured Latent Dynamics and Planning](https://arxiv.org/abs/2612.41156) | 2612.41156 |  | huang-chiyao/swm (announced, not public yet) |
| [VILM: Voxel-Indexed Latent Memory for Video World Models](https://arxiv.org/abs/2612.43557) | 2612.43557 |  |  |
| [The Shipwrecked Sailor's Challenge: 15 Questions that Spatial Mapping Theories Should Support](https://arxiv.org/abs/2612.44923) | 2612.44923 |  |  |
| [GWM-Elysium-v1: Towards Agent-Driven World Models for Real-Time Omni Streaming Interaction](https://arxiv.org/abs/2612.45408) | 2612.45408 |  | [OpenGWM/GWM-Elysium](https://github.com/OpenGWM/GWM-Elysium) |
| [VividWorld: Agentic Generation of Explorable and Dynamic 3D Worlds](https://arxiv.org/abs/2612.46643) | 2612.46643 |  |  |
| [Do Successful World Model Rollouts Survive Action Replay? A Paired Analysis of Vision-Language-Action Policies in LIBERO](https://arxiv.org/abs/2612.47436) | 2612.47436 |  |  |
| [ESD: Beyond Data and Model Scaling for Embodied Self-Driving](https://arxiv.org/abs/2612.48132) | 2612.48132 |  |  |
| [CodeDrive: An Agentic Code World Model for Autonomous Driving](https://arxiv.org/abs/2612.48247) | 2612.48247 |  |  |

## Related non-JEPA world models

Reconstruction-based and Dreamer-style latent world models (World Models, Dreamer V1–V4, DayDreamer), including physics-structured variants, kept for comparison.

| Paper | arXiv | Published | Code |
|---|---|---|---|
| [World Models](https://arxiv.org/abs/1803.10122) | 1803.10122 |  | [hardmaru/WorldModelsExperiments](https://github.com/hardmaru/WorldModelsExperiments)<br>[AppliedDataSciencePartners/WorldModels](https://github.com/AppliedDataSciencePartners/WorldModels) (unofficial) |
| [Recurrent World Models Facilitate Policy Evolution](https://arxiv.org/abs/1809.01999) | 1809.01999 | NeurIPS 2018 | [hardmaru/WorldModelsExperiments](https://github.com/hardmaru/WorldModelsExperiments) |
| [Learning Latent Dynamics for Planning from Pixels](https://arxiv.org/abs/1811.04551) | 1811.04551 | [ICML 2019](https://proceedings.mlr.press/v97/hafner19a.html) | [google-research/planet](https://github.com/google-research/planet)<br>[cross32768/PlaNet_PyTorch](https://github.com/cross32768/PlaNet_PyTorch) (unofficial) |
| [Dream to Control: Learning Behaviors by Latent Imagination](https://arxiv.org/abs/1912.01603) | 1912.01603 | ICLR 2020 | [danijar/dreamer](https://github.com/danijar/dreamer)<br>[cross32768/Dreamer_PyTorch](https://github.com/cross32768/Dreamer_PyTorch) (unofficial)<br>[minhphd/PyDreamerV1](https://github.com/minhphd/PyDreamerV1) (unofficial) |
| [PlaNet of the Bayesians: Reconsidering and Improving Deep Planning Network by Incorporating Bayesian Inference](https://arxiv.org/abs/2003.00370) | 2003.00370 | [IROS 2020](https://doi.org/10.1109/iros45743.2020.9340873) | [google-research/planet](https://github.com/google-research/planet) |
| [Mastering Atari with Discrete World Models](https://arxiv.org/abs/2010.02193) | 2010.02193 | ICLR 2021 | [danijar/dreamerv2](https://github.com/danijar/dreamerv2)<br>[sai-prasanna/dreamerv2_torch](https://github.com/sai-prasanna/dreamerv2_torch) (unofficial) |
| [DayDreamer: World Models for Physical Robot Learning](https://arxiv.org/abs/2206.14176) | 2206.14176 | CoRL 2022 | [danijar/daydreamer](https://github.com/danijar/daydreamer) |
| [Mastering Diverse Domains through World Models](https://arxiv.org/abs/2301.04104) | 2301.04104 | [Nature 2025](https://doi.org/10.1038/s41586-025-08744-2) | [danijar/dreamerv3](https://github.com/danijar/dreamerv3)<br>[NM512/dreamerv3-torch](https://github.com/NM512/dreamerv3-torch) (unofficial) |
| [TD-MPC2: Scalable, Robust World Models for Continuous Control](https://arxiv.org/abs/2310.16828) | 2310.16828 | ICLR 2024 | [nicklashansen/tdmpc2](https://github.com/nicklashansen/tdmpc2) |
| [Port-Hamiltonian Neural ODE Networks on Lie Groups For Robot Dynamics Learning and Control](https://arxiv.org/abs/2401.09520) | 2401.09520 | [IEEE Transactions on Robotics 2024](https://doi.org/10.1109/TRO.2024.3428433) | [thaipduong/LieGroupHamDL](https://github.com/thaipduong/LieGroupHamDL) |
| [Robotic World Model: A Neural Network Simulator for Robust Policy Optimization in Robotics](https://arxiv.org/abs/2501.10100) | 2501.10100 |  | [leggedrobotics/robotic_world_model](https://github.com/leggedrobotics/robotic_world_model)<br>[leggedrobotics/robotic_world_model_lite](https://github.com/leggedrobotics/robotic_world_model_lite) (unofficial) |
| [Training Agents Inside of Scalable World Models](https://arxiv.org/abs/2509.24527) | 2509.24527 |  | [nicklashansen/dreamer4](https://github.com/nicklashansen/dreamer4) (unofficial)<br>[lucidrains/dreamer4](https://github.com/lucidrains/dreamer4) (unofficial) |
| [PH-Dreamer: A Physics-Driven World Model via Port-Hamiltonian Generative Dynamics](https://arxiv.org/abs/2605.18303) | 2605.18303 |  |  |
| [Koopman Dreamer: Spectrally Constrained Latent Dynamics for Stable World-Model Imagination](https://arxiv.org/abs/2607.19719) | 2607.19719 |  |  |
| [Conservation Buys Stability and Factoring Buys Counterfactuals in Physical World Models](https://arxiv.org/abs/2609.19674) | 2609.19674 |  |  |
