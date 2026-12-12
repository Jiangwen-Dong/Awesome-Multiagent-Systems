# Awesome Multiagent Systems

A survey-style reading list of 2025–2026 research on how multiple agents coordinate, learn, and act. The list prioritizes major conference proceedings and includes selected peer-reviewed journal articles. Each research entry lists the venue, summarizes the main contribution, and links to code or data released by the authors when available.

This list will continue to be updated with new papers, surveys, and refinements to the framework. See [Contributing](#contributing) to suggest an addition.

*Catalogue updated 12 December 2026.* The NeurIPS 2026 entries link to the official conference program.

## Framework

1. [Methods and Foundations](#1-methods-and-foundations)
   - [LLM-Based Multi-Agent Systems](#11-llm-based-multi-agent-systems)
     - [System Design and Orchestration](#111-system-design-and-orchestration)
     - [Inference-Time Communication and Debate](#112-inference-time-communication-and-debate)
     - [Learning and Optimization for Collaboration](#113-learning-and-optimization-for-collaboration)
   - [Multi-Agent Reinforcement Learning](#12-multi-agent-reinforcement-learning)
     - [Policy Learning and Credit Assignment](#121-policy-learning-and-credit-assignment)
     - [Coordination and Generalization](#122-coordination-and-generalization)
   - [Planning, Search, and Task Allocation](#13-planning-search-and-task-allocation)
   - [Games, Incentives, and Mechanism Design](#14-games-incentives-and-mechanism-design)
2. [Application Domains](#2-application-domains)
   - [Software Engineering](#21-software-engineering)
   - [Scientific Discovery](#22-scientific-discovery)
   - [Information Retrieval and Evidence Synthesis](#23-information-retrieval-and-evidence-synthesis)
   - [Social Simulation and Strategic Interaction](#24-social-simulation-and-strategic-interaction)
   - [Transportation and Energy Systems](#25-transportation-and-energy-systems)
   - [Robotics and Cooperative Perception](#26-robotics-and-cooperative-perception)
     - [Multi-Robot Coordination](#261-multi-robot-coordination)
     - [Cooperative Perception](#262-cooperative-perception)
3. [Evaluation and Reliability](#3-evaluation-and-reliability)
   - [Benchmarks and Datasets](#31-benchmarks-and-datasets)
   - [Metrics and Failure Analysis](#32-metrics-and-failure-analysis)

### Scope and classification

The catalogue covers studies in which two or more agents exchange information, divide interdependent work, or make coupled decisions under shared constraints. Agents can be language-model instances, learned controllers, robots, or sensing nodes. They may share model weights and differ in state, role, or observations. Each paper appears once under its main contribution.

| Branch | Classification criterion | Example |
| --- | --- | --- |
| Methods and foundations | A coordination, learning, or planning mechanism whose formulation applies across tasks or domains. | MasRouter designs a general mechanism for assigning roles and routing models. |
| Application domains | A system designed around a domain task, with evidence tied to that task's outputs or constraints. | ChemGraph coordinates specialized agents around atomistic simulation workflows. |
| Evaluation and reliability | A shared environment, dataset, metric, or empirical finding about how interacting agents perform or fail. | V2U4Real provides data and evaluation tasks for cooperative perception. |

Paper titles link to publication records or accessible author copies. When the title links to an author copy, the venue entry links to the official record. The venue column uses the conference or journal publication year.

Four attributes describe how a system coordinates and what evidence supports it.

- **Interaction objective.** Agents may cooperate toward a shared goal, compete, or operate under mixed incentives.
- **Information and control.** Agents may coordinate through a central controller, peer communication, shared artifacts, or observations of the environment.
- **Adaptation.** Coordination can come from fixed protocols, search and optimization at inference time, or policies and prompts learned from prior experience.
- **Evidence.** Results can rest on formal guarantees, controlled simulation, task benchmarks, or deployment in physical or operational settings.

### Survey foundations

| Survey | Venue | Basis for the framework |
| --- | --- | --- |
| [Multi-Agent Systems: From Classical Paradigms to Large Foundation Model-Enabled Futures](https://www.ieee-jas.net/en/article/doi/10.1109/JAS.2026.126113) | IEEE/CAA Journal of Automatica Sinica 2026 | Connects classical and foundation-model systems through perception, communication, decision-making, and control. |
| [From Language Models to Agentic AI: A Survey of Autonomous, Action-Enabled, and Collaborative LLM Agents](https://link.springer.com/article/10.1007/s12559-026-10619-1) | Cognitive Computation 2026 | Examines architecture, collaboration, and deployment. The methods branch distinguishes team design, inference-time interaction, and collaboration optimization. |
| [From individual decisions to team emergence: a survey on explainable cooperative multi-agent reinforcement learning](https://link.springer.com/article/10.1007/s10462-026-11598-3) | Artificial Intelligence Review 2026 | Traces how individual policies give rise to team behavior, linking policy learning to coordination. |
| [Multi-agent task and motion planning trends analysis: a survey](https://link.springer.com/article/10.1007/s10462-026-11588-5) | Artificial Intelligence Review 2026 | Treats allocation, motion feasibility, and execution constraints as linked planning problems. |
| [From Individual to Society: A Survey on Social Simulation Driven by Large Language Model-based Agents](https://arxiv.org/abs/2412.03563) | [ACM Computing Surveys 2026](https://doi.org/10.1145/3800683) | Distinguishes scenario-level interaction from society-level dynamics, both of which appear in the social simulation section. |
| [A Survey on Evaluation of LLM-based Agents](https://aclanthology.org/2026.findings-acl.1330/) | ACL 2026 (Findings) | Reviews benchmarks and highlights gaps in cost, safety, robustness, and fine-grained evaluation. |
| [Vehicle-to-Everything Cooperative Perception for Autonomous Driving](https://arxiv.org/abs/2310.03525) | [Proceedings of the IEEE 2025](https://doi.org/10.1109/JPROC.2025.3600903) | Establishes sensing, communication, and fusion as design concerns in cooperative perception. |

## 1. Methods and Foundations

### 1.1 LLM-Based Multi-Agent Systems

These papers study how language-model agents form teams, exchange information, and improve their collaboration.

#### 1.1.1 System Design and Orchestration

| Paper | Authors | Venue | Code / Data | Main contribution |
| --- | --- | --- | --- | --- |
| [Multi-Agent Design: Optimizing Agents with Better Prompts and Topologies](https://iclr.cc/virtual/2026/poster/10010348) | Zhou et al. | ICLR 2026 | | MASS searches over agent prompts and communication topologies in three stages. |
| [MAS-Orchestra: Understanding and Improving Multi-Agent Reasoning Through Holistic Orchestration and Controlled Benchmarks](https://proceedings.mlr.press/v306/ke26c.html) | Ke et al. | ICML 2026 | [MAS-Orchestra](https://github.com/SalesforceAIResearch/MAS-Orchestra) | Trains an orchestrator to compose a team of callable subagents and uses MASBENCH to test where teams help. |
| [FlowMAS: Learning Multi-Agent Workflow Topology via Information-guided Generative Flow Network](https://neurips.cc/virtual/2026/poster/152834) | Wang et al. | NeurIPS 2026 | | Uses generative flow networks to search for agent workflow topologies that balance information contribution and communication cost. |
| [S-DAG: A Subject-Based Directed Acyclic Graph for Multi-Agent Heterogeneous Reasoning](https://ojs.aaai.org/index.php/AAAI/article/view/40180) | Dong et al. | AAAI 2026 | [S-DAG](https://github.com/WanyuGroup/AAAI2026_S-DAG) | Builds a dependency graph over the subjects in a query and assigns each subject to an LLM with matching expertise. |
| [HybridFlow: Resource-Adaptive Subtask Routing for Efficient Edge-Cloud LLM Inference](https://proceedings.mlr.press/v306/dong26g.html) | Dong et al. | ICML 2026 | [HybridFlow](https://github.com/WanyuGroup/ICML2026_HybridFlow) | Runs ready subtasks in parallel and routes them between edge and cloud models based on expected accuracy, latency, and API cost. |
| [Multi-Agent Collaboration via Evolving Orchestration](https://proceedings.neurips.cc/paper_files/paper/2025/hash/f1320d2e2842169c6fc89dcbd80e94d0-Abstract-Conference.html) | Dang et al. | NeurIPS 2025 | [ChatDev](https://github.com/OpenBMB/ChatDev/tree/puppeteer) | Learns a central orchestrator that selects which agent acts next as the task state changes. |
| [AgentNet: Decentralized Evolutionary Coordination for LLM-based Multi-Agent Systems](https://proceedings.neurips.cc/paper_files/paper/2025/hash/9a379c1b05793d1c42dc832269834515-Abstract-Conference.html) | Yang et al. | NeurIPS 2025 | [AgentNet](https://github.com/zoe-yyx/AgentNet/tree/main/AgentNet_Code) | Lets agents adapt task routing and communication links through a decentralized graph and retrieval-based memory. |
| [MasRouter: Learning to Route LLMs for Multi-Agent Systems](https://aclanthology.org/2025.acl-long.757/) | Yue et al. | ACL 2025 | [MasRouter](https://github.com/yanweiyue/masrouter) | Selects a collaboration mode, assigns roles, and routes each role to an LLM for a given query. |

#### 1.1.2 Inference-Time Communication and Debate

| Paper | Authors | Venue | Code / Data | Main contribution |
| --- | --- | --- | --- | --- |
| [OrchDebate: Adaptive Orchestration for Multi-Agent Debate via Self-Evolving Skills](https://aclanthology.org/2026.emnlp-main.2078/) | Zhou et al. | EMNLP 2026 | | Adapts who participates, what agents see, and when debate stops based on the current debate state. |
| [Overcoming Attention Distraction: Training-Free Latent Communication for Multi-Agent Systems](https://neurips.cc/virtual/2026/poster/150982) | Zhou et al. | NeurIPS 2026 | | Projects agents' latent messages onto shared semantic directions to filter irrelevant signals during collaboration. |
| [Breaking Mental Set to Improve Reasoning through Diverse Multi-Agent Debate](https://proceedings.iclr.cc/paper_files/paper/2025/hash/3de667dab3b3d812583abc0a786139a0-Abstract-Conference.html) | Liu et al. | ICLR 2025 | [DMAD](https://github.com/MraDonkey/DMAD) | Gives agents distinct reasoning strategies and lets them revise their solutions through debate. |

See [Metrics and Failure Analysis](#32-metrics-and-failure-analysis) for comparisons of debate and voting, and for studies of how agents reach decisions.

#### 1.1.3 Learning and Optimization for Collaboration

| Paper | Authors | Venue | Code / Data | Main contribution |
| --- | --- | --- | --- | --- |
| [Stronger-MAS: Multi-Agent Reinforcement Learning for Collaborative LLMs](https://iclr.cc/virtual/2026/poster/10010282) | Zhao et al. | ICLR 2026 | [PettingLLMs](https://github.com/pettingllms-ai/PettingLLMs) | Groups trajectories by agent and turn to train role-specialized LLMs with on-policy reinforcement learning. |
| [From Interaction Trajectories to Prompt Rules: Credit Assignment for Multi-Agent Prompt Optimization](https://proceedings.mlr.press/v306/wu26bp.html) | Wu et al. | ICML 2026 | [TRUCE](https://github.com/Bingo-W/TRUCE) | Connects outcomes to segments of agent interaction and revises the prompt rules responsible for those behaviors. |
| [Learning Decentralized LLM Collaboration with Multi-Agent Actor Critic](https://proceedings.mlr.press/v306/liu26k.html) | Liu et al. | ICML 2026 | [CoMLRL](https://github.com/OpenMLRL/CoMLRL/releases/tag/v1.3.2) | Trains LLMs for decentralized execution and compares centralized and decentralized critics across reward settings. |
| [NeuroMAS: Multi-Agent Systems as Neural Networks with Joint Reinforcement Learning](https://arxiv.org/abs/2605.16757) | Lu et al. | [STAI-X 2026](https://statsupai.org/STAIX2026/proceedings) ([Paper Honorable Mention](https://statsupai.org/STAIX2026/awards.html)) | [NeuroMAS](https://github.com/haoranlustat/NeuroMAS) | Jointly trains separate LoRA adapters for text-connected LLM agents using a shared reward on the final answer. |
| [ACC-Collab: An Actor-Critic Approach to Multi-Agent LLM Collaboration](https://proceedings.iclr.cc/paper_files/paper/2025/hash/e187897ed7780a579a0d76fd4a35d107-Abstract-Conference.html) | Estornell et al. | ICLR 2025 | [ACC-Collab](https://github.com/LlenRotse/ACC-Collab) | Trains an actor and a critic as a team that iteratively proposes and revises solutions. |

### 1.2 Multi-Agent Reinforcement Learning

The focus here is learning and deploying policies in an environment with interacting agents.

#### 1.2.1 Policy Learning and Credit Assignment

| Paper | Authors | Venue | Code / Data | Main contribution |
| --- | --- | --- | --- | --- |
| [Automata-Conditioned Cooperative Multi-Agent Reinforcement Learning](https://proceedings.mlr.press/v306/yalcinkaya26a.html) | Yalcinkaya et al. | ICML 2026 | [ACC-MARL](https://github.com/rad-dfa/acc-marl) | Uses automata to represent temporal objectives and learns decentralized policies that support task assignment at test time. |
| [Multi-Agent Guided Policy Optimization](https://iclr.cc/virtual/2026/poster/10009778) | Li et al. | ICLR 2026 | [MAGPO](https://github.com/liyheng/MAGPO) | Uses a centralized joint policy to guide exploration and aligns the resulting decentralized policies for execution. |
| [SamaDICE: Safe Multi-Agent Reinforcement Learning with Stationary Distribution Correction Estimation](https://neurips.cc/virtual/2026/poster/150278) | Bui et al. | NeurIPS 2026 | | Corrects for distribution shift when estimating safety costs in offline multi-agent reinforcement learning. |
| [Semantic-level Exploration for Multi-Agent Reinforcement Learning](https://neurips.cc/virtual/2026/poster/152298) | Yin et al. | NeurIPS 2026 | | Quantizes observation–action pairs into prototypes so agents can reuse exploration counts across similar situations. |
| [Oryx: a Scalable Sequence Model for Many-Agent Coordination in Offline MARL](https://proceedings.neurips.cc/paper_files/paper/2025/hash/efc12560842b25037c6d2d77754239f5-Abstract-Conference.html) | Formanek et al. | NeurIPS 2025 | [Oryx](https://github.com/instadeepai/og-marl#oryx-a-scalable-sequence-model-for-offline-marl) | Combines a sequence model with implicit constraint Q-learning to learn long-horizon coordination from offline trajectories. |
| [Multi-Agent Credit Assignment with Pretrained Language Models](https://proceedings.mlr.press/v258/li25e.html) | Li et al. | AISTATS 2025 | [SAMA](https://github.com/ewanlee/SAMA) | Uses a pretrained model to decompose sparse-reward tasks into subgoals for agent policies. |

#### 1.2.2 Coordination and Generalization

| Paper | Authors | Venue | Code / Data | Main contribution |
| --- | --- | --- | --- | --- |
| [GRDC: A Unified Graph-Driven Framework for Role Discovery and Communication in Multi-Agent Reinforcement Learning](https://ojs.aaai.org/index.php/AAAI/article/view/40185) | Gao et al. | AAAI 2026 | | Builds interaction graphs from local trajectories to discover roles and guide communication under partial observability. |
| [LLM-Guided Communication for Cooperative Multi-Agent Reinforcement Learning](https://proceedings.mlr.press/v306/bae26c.html) | Bae et al. | ICML 2026 | [LMAC](https://github.com/SaaangJun/LMAC) | Uses an LLM to refine communication rules that help agents reconstruct the state from partial observations. |
| [Events as Triggers for Behavioral Diversity in Multi-Agent Reinforcement Learning](https://neurips.cc/virtual/2026/poster/153421) | Büchi et al. | NeurIPS 2026 | [Events-MARL](https://github.com/proroklab/Events-MARL) | Adapts a shared policy in response to events so agents can take on different behaviors as the task changes. |
| [Cross-environment Cooperation Enables Zero-shot Multi-agent Coordination](https://proceedings.mlr.press/v267/jha25b.html) | Jha et al. | ICML 2025 (Oral) | [CEC](https://github.com/KJha02/crossEnvCooperation) | Trains policies across procedurally generated tasks to coordinate with unfamiliar human or AI partners. |
| [Self-Play Q-Learners Can Provably Collude in the Iterated Prisoner’s Dilemma](https://proceedings.mlr.press/v267/bertrand25a.html) | Bertrand et al. | ICML 2025 | [Code](https://github.com/QB3/cooperation-prisoners-dilemma) | Proves conditions under which self-play Q-learners converge to win-stay, lose-shift in a mixed-motive game. |

### 1.3 Planning, Search, and Task Allocation

These methods compute compatible plans, paths, or assignments under shared constraints.

| Paper | Authors | Venue | Code / Data | Main contribution |
| --- | --- | --- | --- | --- |
| [A Lightweight Traffic Map for Efficient Anytime LaCAM*](https://ijcai.org/proceedings/2026/38) | Shen et al. | IJCAI 2026 | [LaCAM-LTM](https://github.com/bshen95/lacam-ltm) | Updates a traffic map during search to steer agents away from congested paths. |
| [Graph Attention-Guided Search for Dense Multi-Agent Pathfinding](https://ojs.aaai.org/index.php/AAAI/article/view/40192) | Jain et al. | AAAI 2026 | [LaGAT](https://github.com/proroklab/lagat) | Uses a learned graph-attention heuristic to guide search for collision-free paths in dense settings. |
| [Multi-Agent Cooperative Transportation: Optimal and Efficient Task Allocation and Path Finding](https://www.ifaamas.org/Proceedings/aamas2026/pdfs/WZSB2882.pdf) | Zhou et al. | AAMAS 2026 | [CTAPF](https://github.com/BlankNing/CTAPF_CT_TCBS) | Jointly allocates cooperative transport tasks and computes collision-free paths for agents that must move loads together. |

### 1.4 Games, Incentives, and Mechanism Design

These papers study how strategic behavior, incentives, and equilibrium constraints shape coordination. The central question is what agents choose when their interests differ.

| Paper | Authors | Venue | Code / Data | Main contribution |
| --- | --- | --- | --- | --- |
| [Scaling Inference-Time Computation via Opponent Simulation: Enabling Online Strategic Adaptation in Repeated Negotiation](https://proceedings.mlr.press/v306/liu26ef.html) | Liu et al. | ICML 2026 | | Adapts to unknown opponents in repeated negotiation by simulating their behavior during inference. |
| [Market-Based Runtime Resource Allocation for LLM Multi-Agent Systems](https://neurips.cc/virtual/2026/poster/155373) | Huang et al. | NeurIPS 2026 | | Uses budget-constrained bids to allocate scarce runtime resources among agents with competing requests. |
| [Everyone Contributes! Incentivizing Strategic Cooperation in Multi-LLM Systems via Sequential Public Goods Games](https://www.ifaamas.org/Proceedings/aamas2026/pdfs/SJPO2377.pdf) | Liang et al. | AAMAS 2026 | [MAC-SPGG](https://github.com/YunhaoLiang/MAC-SPGG) | Designs incentives that make costly contributions an equilibrium outcome in sequential multi-agent generation. |
| [Fair Coordination in Strategic Scheduling](https://www.ifaamas.org/Proceedings/aamas2026/pdfs/BOCM2167.pdf) | Lee et al. | AAMAS 2026 | | Characterizes the computational complexity of scheduling rules that combine equilibrium and fairness requirements. |
| [The Multi-Agent Off-Switch Game](https://www.ifaamas.org/Proceedings/aamas2026/pdfs/HQQZ1937.pdf) | Agrawal et al. | AAMAS 2026 | | Gives formal conditions under which strategic interactions undermine a team's willingness to defer to human intervention. |

## 2. Application Domains

Application domains are defined by their task and the evidence used to assess it. Software repair produces patches and tests. Scientific workflows generate and test hypotheses or numerical methods, and retrieval systems produce answers grounded in sources. Social simulations study patterns in a population. Transportation, energy, and robotics research measures outcomes in physical or operational systems.

### 2.1 Software Engineering

Agents work on shared artifacts such as code, tests, execution traces, and reproducible development environments.

| Paper | Authors | Venue | Code / Data | Main contribution |
| --- | --- | --- | --- | --- |
| [MEnvAgent: Scalable Polyglot Environment Construction for Verifiable Software Engineering](https://proceedings.mlr.press/v306/guo26aa.html) | Guo et al. | ICML 2026 | [MEnvAgent](https://github.com/ernie-research/MEnvAgent) | Uses planning, execution, and verification agents to build reproducible environments and recover from setup failures. |
| [Agent-Based Ensemble Reasoning for Repository-Level Issue Resolution](https://conf.researchr.org/details/icse-2026/icse-2026-research-track/233/Agent-Based-Ensemble-Reasoning-for-Repository-Level-Issue-Resolution) | Tian et al. | ICSE 2026 | | Divides repository-level repair among agents that generate, prune, and select candidate patches. |
| [Automated Software Test Generation at Industry Scale Using a Multi-Agent Architecture and Workflow Integration](https://conf.researchr.org/details/icse-2026/icse-2026-software-engineering-in-practice/58/Automated-Software-Test-Generation-at-Industry-Scale-Using-a-Multi-Agent-Architecture) | Rastenis et al. | ICSE 2026 (SEIP, Distinguished Paper) | | Coordinates test generation, execution, and repair in an industrial development workflow. |
| [AgentExecutor: Partial Code Execution via Agentic Context Generation](https://conf.researchr.org/details/ase-2026/ase-2026-research-track/25/AgentExecutor-Partial-Code-Execution-via-Agentic-Context-Generation) | Chen et al. | ASE 2026 | [Replication package](https://zenodo.org/records/19247590) | Uses agents to construct and refine the execution context needed to run isolated code fragments. |
| [AgentRoom: Concurrent Multi-Agent Coding in a CRDT-Backed Shared Workspace](https://neurips.cc/virtual/2026/poster/148882) | Cho and Lee | NeurIPS 2026 | | Lets coding agents claim files and share progress while editing concurrently in a workspace backed by conflict-free replicated data types. |
| [Lessons Learned: A Multi-Agent Framework for Code LLMs to Learn and Improve](https://proceedings.neurips.cc/paper_files/paper/2025/hash/9d5d8162d91727959aa1a47e5d15dd50-Abstract-Conference.html) | Liu et al. | NeurIPS 2025 | [LessonL](https://github.com/MITIBM-FastCoder/LessonL) | Shares lessons from successful and failed attempts so code agents can reuse one another's optimization strategies. |

### 2.2 Scientific Discovery

Agents divide work across hypothesis generation, critique, experimentation, or interpretation. The scientific task determines how the resulting claims or artifacts are evaluated.

| Paper | Authors | Venue | Code / Data | Main contribution |
| --- | --- | --- | --- | --- |
| [Accelerating scientific discovery with Co-Scientist](https://www.nature.com/articles/s41586-026-10644-y) | Gottweis et al. | Nature 2026 | | Specialist agents generate, critique, and refine scientific hypotheses through repeated rounds of review and ranking. |
| [AgenticSciML: collaborative multi-agent systems for emergent discovery in scientific machine learning](https://www.nature.com/articles/s44387-026-00102-5) | Jiang and Karniadakis | npj Artificial Intelligence 2026 | [AgenticSciML](https://github.com/Qile-J/AgenticSciML) | Uses agents with different specialties to propose and test methods for physics-informed learning and operator learning. |
| [ChemGraph as an agentic framework for computational chemistry workflows](https://www.nature.com/articles/s42004-025-01776-9) | Pham et al. | Communications Chemistry 2026 | [ChemGraph](https://github.com/argonne-lcf/ChemGraph) | Assigns specialized agents to subtasks in atomistic simulation workflows and evaluates their handling of multistep requests. |
| [SCHOLARPEER: A Multi-Agent Framework for Automated Peer Review](https://neurips.cc/virtual/2026/poster/152167) | Goyal et al. | NeurIPS 2026 | | Coordinates literature search, baseline checking, and technical critique to support review of machine learning submissions. |
| [Agent Laboratory: Using LLM Agents as Research Assistants](https://aclanthology.org/2025.findings-emnlp.320/) | Schmidgall et al. | EMNLP 2025 (Findings) | [Agent Laboratory](https://github.com/SamuelSchmidgall/AgentLaboratory) | Uses research roles to hand off literature review, experimentation, and manuscript preparation with optional human feedback. |

### 2.3 Information Retrieval and Evidence Synthesis

The output is an answer or research synthesis grounded in retrieved material. Coordination covers query decomposition, retrieval, filtering, and verification.

| Paper | Authors | Venue | Code / Data | Main contribution |
| --- | --- | --- | --- | --- |
| [FlowSearch: Advancing Deep Research with Dynamic Structured Knowledge Flow](https://aclanthology.org/2026.acl-long.971/) | Hu et al. | ACL 2026 | [FlowSearch](https://github.com/InternScience/SageAgent/tree/main/internagent/mas/agents/dr_agents) | Organizes parallel research subtasks in a graph that changes in response to intermediate evidence. |
| [LegalGraphRAG: Multi-Agent Graph Retrieval-Augmented Generation for Reliable Legal Reasoning](https://aclanthology.org/2026.acl-long.1738/) | Chen et al. | ACL 2026 | [LegalGraphRAG](https://github.com/XMUDeepLIT/LegalGraphRAG) | Divides legal evidence retrieval, source verification, and synthesis among three agents. |
| [Improving Retrieval-Augmented Generation through Multi-Agent Reinforcement Learning](https://proceedings.neurips.cc/paper_files/paper/2025/hash/af88968c84990a352cedf922b635b140-Abstract-Conference.html) | Chen et al. | NeurIPS 2025 | [MMOA-RAG](https://github.com/chenyiqun/MMOA-RAG) | Trains the query rewriting, retrieval, filtering, and generation components as agents with a shared answer-quality reward. |
| [TALON: A Multi-Agent Framework for Long-Table Exploration and Question Answering](https://aclanthology.org/2025.emnlp-main.1393/) | Jin et al. | EMNLP 2025 | [TALON](https://github.com/Wwestmoon/TALON) | Uses a planner, a table-operation agent, and a critic to gather evidence from large tables. |
| [MAIN-RAG: Multi-Agent Filtering Retrieval-Augmented Generation](https://aclanthology.org/2025.acl-long.131/) | Chang et al. | ACL 2025 | | Combines agents' relevance judgments to filter noisy documents before answering a question. |
| [ManuSearch: Democratizing Deep Search in Large Language Models with a Transparent and Open Multi-Agent Framework](https://aclanthology.org/2025.findings-emnlp.130/) | Huang et al. | EMNLP 2025 (Findings) | [ManuSearch](https://github.com/RUCAIBox/ManuSearch) | Separates query planning, web search, and evidence extraction into collaborating agents. |

### 2.4 Social Simulation and Strategic Interaction

Agents represent participants in a social, economic, or game setting. The outcomes of interest include collective behavior, negotiation, and the spread of information or norms.

| Paper | Authors | Venue | Code / Data | Main contribution |
| --- | --- | --- | --- | --- |
| [GASim: A Graph-Accelerated Hybrid Framework for Social Simulation](https://aclanthology.org/2026.acl-long.569/) | Zhou et al. | ACL 2026 | | Uses a social graph to combine a small set of LLM agents with a larger population of numerical agents. |
| [The Role of Social Learning and Collective Norm Formation in Fostering Cooperation in LLM Multi-Agent Systems](https://www.ifaamas.org/Proceedings/aamas2026/pdfs/CZDC3237.pdf) | Gupta et al. | AAMAS 2026 | | Studies how social learning and norm enforcement affect cooperation in a simulated shared-resource setting. |
| [TwinMarket: A Scalable Behavioral and Social Simulation for Financial Markets](https://proceedings.neurips.cc/paper_files/paper/2025/hash/5bf234ecf83cd77bc5b77a24ba9338b0-Abstract-Conference.html) | Yang et al. | NeurIPS 2025 | [TwinMarket](https://github.com/FreedomIntelligence/TwinMarket) | Simulates how interactions among investors with different beliefs produce collective market behavior. |
| [MOSAIC: Modeling Social AI for Content Dissemination and Regulation in Multi-Agent Simulations](https://aclanthology.org/2025.emnlp-main.325/) | Liu et al. | EMNLP 2025 | [MOSAIC](https://github.com/genglinliu/MOSAIC) | Models sharing and flagging on a social network to compare content moderation strategies in simulation. |

### 2.5 Transportation and Energy Systems

Agents coordinate decisions across intersections, vehicles, or energy assets. The domain supplies explicit objectives and constraints, such as travel delays, charging limits, and user flexibility. See [Benchmarks and Datasets](#31-benchmarks-and-datasets) for MARL2Grid-TR.

| Paper | Authors | Venue | Code / Data | Main contribution |
| --- | --- | --- | --- | --- |
| [CoLLMLight: Cooperative Large Language Model Agents for Network-Wide Traffic Signal Control](https://iclr.cc/virtual/2026/poster/10010107) | Yuan et al. | ICLR 2026 | [CoLLMLight](https://github.com/zirui-yuan/CoLLMLight) | Coordinates traffic signal decisions by caching and sharing asynchronous reasoning about neighboring intersections. |
| [CONSENT: A Negotiation Framework for Leveraging User Flexibility in Vehicle-to-Building Charging under Uncertainty](https://www.ifaamas.org/Proceedings/aamas2026/pdfs/ODFH4798.pdf) | Sen et al. | AAMAS 2026 | | Negotiates charging schedules with drivers based on their flexibility in departure times and required charge. |
| [KAN-Enhanced Graph Learning for Active Voltage Control in Dynamic Power Systems](https://www.ifaamas.org/Proceedings/aamas2026/pdfs/WDUC5953.pdf) | Sun et al. | AAMAS 2026 | | Uses topology-aware multi-agent reinforcement learning to regulate voltages as distribution grids are reconfigured. |
| [MAPLE: Latent Multi-Agent Play for End-to-End Autonomous Driving](https://neurips.cc/virtual/2026/poster/156060) | Yasarla et al. | NeurIPS 2026 | | Trains a driving policy with latent rollouts in which the ego vehicle and nearby traffic agents react to one another. |
| [Role-aware Multi-agent Reinforcement Learning for Coordinated Emergency Traffic Control](https://proceedings.neurips.cc/paper_files/paper/2025/hash/cb22704ebc9bc4e0ef875d1959651012-Abstract-Conference.html) | Cheng et al. | NeurIPS 2025 | [RMTC](https://github.com/mingchenghexi/RMTC) | Assigns roles to traffic lights and vehicles to coordinate navigation and signaling around emergency traffic. |

### 2.6 Robotics and Cooperative Perception

Robot teams coordinate physical action or combine observations from different viewpoints.

#### 2.6.1 Multi-Robot Coordination

| Paper | Authors | Venue | Code / Data | Main contribution |
| --- | --- | --- | --- | --- |
| [Empowering Multi-Robot Cooperation via Sequential World Models](https://iclr.cc/virtual/2026/poster/10010251) | Zhao et al. | ICLR 2026 | [SeqWM](https://github.com/zhaozijie2022/seqwm) | Lets each robot plan using predicted trajectories from robots earlier in the planning sequence. |
| [Latent Theory of Mind: A Decentralized Diffusion Architecture for Cooperative Manipulation](https://proceedings.mlr.press/v305/he25a.html) | He et al. | CoRL 2025 (Oral) | [LatentToM](https://github.com/StanfordMSL/LatentToM) | Uses decentralized diffusion policies to coordinate robot manipulators with or without explicit communication. |
| [Capability-Aware Shared Hypernetworks for Flexible Heterogeneous Multi-Robot Coordination](https://proceedings.mlr.press/v305/fu25a.html) | Fu et al. | CoRL 2025 | [CASH](https://github.com/GT-STAR-Lab/CASH) | Adapts a shared policy to different robot capabilities and tests generalization to unseen team compositions. |

#### 2.6.2 Cooperative Perception

See [Benchmarks and Datasets](#31-benchmarks-and-datasets) for evaluation resources covering corruptions and vehicle-to-drone sensing.

| Paper | Authors | Venue | Code / Data | Main contribution |
| --- | --- | --- | --- | --- |
| [Unsupervised Multi-agent and Single-agent Perception from Cooperative Views](https://openaccess.thecvf.com/content/CVPR2026/html/Yang_Unsupervised_Multi-agent_and_Single-agent_Perception_from_Cooperative_Views_CVPR_2026_paper.html) | Yang et al. | CVPR 2026 | | Uses shared LiDAR views as supervision for 3D object detection with individual and cooperating agents. |
| [Long-SCOPE: Fully Sparse Long-Range Cooperative 3D Perception](https://openaccess.thecvf.com/content/CVPR2026/html/Wang_Long-SCOPE_Fully_Sparse_Long-Range_Cooperative_3D_Perception_CVPR_2026_paper.html) | Wang et al. | CVPR 2026 | | Matches sparse detection queries across vehicles to improve long-range perception under localization error. |
| [TraF-Align: Trajectory-aware Feature Alignment for Asynchronous Multi-agent Perception](https://openaccess.thecvf.com/content/CVPR2025/html/Song_TraF-Align_Trajectory-aware_Feature_Alignment_for_Asynchronous_Multi-agent_Perception_CVPR_2025_paper.html) | Song et al. | CVPR 2025 | [TraF-Align](https://github.com/zhyingS/TraF-Align) | Predicts object feature trajectories to align delayed observations across vehicles. |

## 3. Evaluation and Reliability

### 3.1 Benchmarks and Datasets

| Paper | Authors | Venue | Code / Data | Main contribution |
| --- | --- | --- | --- | --- |
| [MARL2Grid-TR: A Multi-Agent RL Benchmark in Power Grid Operations](https://iclr.cc/virtual/2026/poster/10007538) | Marchesini et al. | ICLR 2026 | | Provides a simulator for decentralized control across substations and generators, developed with transmission system operators. |
| [PAC-BENCH: Evaluating Multi-Agent Collaboration under Privacy Constraints](https://aclanthology.org/2026.findings-acl.1552/) | Park et al. | ACL 2026 (Findings) | [PAC-BENCH](https://github.com/PAC-Bench/PAC-Bench) | Evaluates how agents balance collaboration with limits on sharing private information. |
| [V2U4Real: A Real-world Large-scale Dataset for Vehicle-to-UAV Cooperative Perception](https://openaccess.thecvf.com/content/CVPR2026/html/Li_V2U4Real_A_Real-world_Large-scale_Dataset_for_Vehicle-to-UAV_Cooperative_Perception_CVPR_2026_paper.html) | Li et al. | CVPR 2026 | [V2U4Real](https://github.com/VjiaLi/V2U4Real) | Pairs vehicle and drone sensor data for benchmarks in cooperative 3D detection and tracking. |
| [ProtocolBench: Which LLM MultiAgent Protocol to Choose?](https://proceedings.mlr.press/v306/du26l.html) | Du et al. | ICML 2026 | [AgentProtocols](https://github.com/ulab-uiuc/AgentProtocols) | Compares agent protocols on task success, latency, messaging overhead, and resilience to failures. |
| [AgentCollabBench: Diagnosing When Good Agents Make Bad Collaborators](https://neurips.cc/virtual/2026/poster/139450) | Mazumder et al. | NeurIPS 2026 | [Code](https://github.com/aritra741/AgentCollabBench) · [Data](https://huggingface.co/datasets/AgentCollabBench/AgentCollabBench) | Uses process-level tests to detect dropped constraints, propagated errors, and context leakage across agent handoffs. |
| [MultiAgentBench: Evaluating the Collaboration and Competition of LLM agents](https://aclanthology.org/2025.acl-long.421/) | Zhu et al. | ACL 2025 | [MARBLE](https://github.com/ulab-uiuc/MARBLE) | Tests LLM teams in collaborative and competitive scenarios using task scores and coordination milestones. |
| [RCP-Bench: Benchmarking Robustness for Collaborative Perception Under Diverse Corruptions](https://openaccess.thecvf.com/content/CVPR2025/html/Du_RCP-Bench_Benchmarking_Robustness_for_Collaborative_Perception_Under_Diverse_Corruptions_CVPR_2025_paper.html) | Du et al. | CVPR 2025 | [RCP-Bench](https://github.com/LuckyDush/RCP-Bench) | Benchmarks collaborative detection under sensor failures, environmental corruptions, and temporal misalignment. |

### 3.2 Metrics and Failure Analysis

| Paper | Authors | Venue | Code / Data | Main contribution |
| --- | --- | --- | --- | --- |
| [A Diagnostic Study of Multi-Agent LLMs for Real-World Debates](https://proceedings.mlr.press/v306/pitre26a.html) | Pitre et al. | ICML 2026 | | Measures engagement, responsiveness, and influence during debate alongside final outcomes. |
| [Multi-Agent Teams Hold Experts Back](https://proceedings.mlr.press/v306/pappu26a.html) | Pappu et al. | ICML 2026 | [Code](https://github.com/apappu97/multi-agent-teams-hold-experts-back) | Finds that self-organizing LLM teams can underperform their strongest member when consensus dilutes expert judgments. |
| [AgentForesight: Online Auditing for Early Failure Prediction in Multi-Agent Systems](https://neurips.cc/virtual/2026/poster/151949) | Zhang et al. | NeurIPS 2026 | [AgentForesight](https://github.com/ZBox1005/AgentForesight) | Trains an auditor to identify decisive errors from partial execution traces while a team is still working. |
| [The Ringelmann Effect in Multi-Agent LLM Systems: A Scaling Law for Effective Team Size](https://neurips.cc/virtual/2026/poster/154852) | Bertalanič and Fortuna | NeurIPS 2026 | | Proposes and tests a scaling law for the effective team size of LLM agents whose answers are correlated. |
| [Debate or Vote: Which Yields Better Decisions in Multi-Agent Large Language Models?](https://proceedings.neurips.cc/paper_files/paper/2025/hash/934252acd87f254d5d4672fbde283bd2-Abstract-Conference.html) | Choi et al. | NeurIPS 2025 | [Debate or Vote](https://github.com/deeplearning-wisc/debate-or-vote) | Finds that majority voting accounts for most measured gains attributed to debate across seven NLP benchmarks. |
| [Why Do Multi-Agent LLM Systems Fail?](https://proceedings.neurips.cc/paper_files/paper/2025/hash/b1041e52d3be19f0a9bc491657488e4a-Abstract-Datasets_and_Benchmarks_Track.html) | Cemri et al. | NeurIPS 2025 (Datasets and Benchmarks) | [MAST](https://github.com/multi-agent-systems-failure-taxonomy/MAST) | Identifies 14 failure modes in LLM teams and releases annotated execution traces. |
| [On the Resilience of LLM-Based Multi-Agent Collaboration with Faulty Agents](https://proceedings.mlr.press/v267/huang25ay.html) | Huang et al. | ICML 2025 | [MAS-Resilience](https://github.com/CUHK-ARISE/MAS-Resilience) | Compares how team structures tolerate faulty agents and tests review mechanisms that correct their outputs. |
| [Empirical Study on Robustness and Resilience in Cooperative Multi-Agent Reinforcement Learning](https://proceedings.neurips.cc/paper_files/paper/2025/hash/3e8d9bf1dd1eb9d3d9d500fb3543c87b-Abstract-Conference.html) | Li et al. | NeurIPS 2025 | [Benchmark code](https://github.com/BUAA-TrustworthyMARL/adv_marl_benchmark) | Studies how disturbances and training choices affect the stability and recovery of cooperative policies. |

## Contributing

[Suggest a paper](https://github.com/Jiangwen-Dong/Awesome-Multiagent-Systems/issues/new?template=suggest-paper.yml) or [edit the README](https://github.com/Jiangwen-Dong/Awesome-Multiagent-Systems/edit/main/README.md) to open a pull request.

Include the paper title in the issue or pull request title. Provide the official paper link, venue, publication year, and track if applicable. Choose the most specific [section](#framework) that fits the main contribution. Briefly explain how the agents interact and what evidence supports the contribution. Link to code or data released by the authors when available.

README layout inspired by [Awesome-Knowledge-Fusion](https://github.com/duguodong7/Awesome-Knowledge-Fusion).

## License

The original catalogue text and organization are licensed under [Creative Commons Attribution 4.0 International](LICENSE). See the linked sources for the terms covering individual papers, code, and datasets.
