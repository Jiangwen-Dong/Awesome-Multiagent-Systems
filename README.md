# Awesome Multiagent Systems

A survey-style reading list of 2025–2027 research on how multiple agents coordinate, learn, and act. The list prioritizes major conference proceedings and includes selected peer-reviewed journal articles. Each research entry lists the venue, summarizes the main contribution, and links to code or data released by the authors when available.

We regularly update the list with new papers and surveys.

*Catalogue updated 29 December 2026.* The **2027 (online 2026)** label identifies articles already published online and assigned to a 2027 journal issue. For conference papers awaiting publication, **accepted** links to an author announcement. We replace these links with proceedings records when available.

## Framework

[Survey foundations](#survey-foundations) · [Scope and classification](#scope-and-classification) · [Contributing](#contributing)

1. [Methods and Foundations](#1-methods-and-foundations)
   - [LLM-Based Multi-Agent Systems](#11-llm-based-multi-agent-systems)
     - [System Design and Orchestration](#111-system-design-and-orchestration)
     - [Inference-Time Communication and Debate](#112-inference-time-communication-and-debate)
     - [Learning and Optimization for Collaboration](#113-learning-and-optimization-for-collaboration)
       - [Co-evolution and self-improvement](#co-evolution-and-self-improvement)
     - [Graph-Based Collaboration](#114-graph-based-collaboration)
   - [Multi-Agent Reinforcement Learning](#12-multi-agent-reinforcement-learning)
     - [Policy Learning and Credit Assignment](#121-policy-learning-and-credit-assignment)
     - [Coordination and Generalization](#122-coordination-and-generalization)
     - [Coordination Graphs and Message Passing](#123-coordination-graphs-and-message-passing)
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
   - [Clinical Reasoning](#27-clinical-reasoning)
3. [Evaluation and Reliability](#3-evaluation-and-reliability)
   - [Benchmarks and Datasets](#31-benchmarks-and-datasets)
   - [Metrics and Failure Analysis](#32-metrics-and-failure-analysis)
   - [When Communication Helps](#33-when-communication-helps)
   - [Failure Attribution and Repair](#34-failure-attribution-and-repair)
   - [Evaluation with Unfamiliar Teammates](#35-evaluation-with-unfamiliar-teammates)

### Scope and classification

The catalogue covers studies in which two or more agents exchange information, divide interdependent work, or make coupled decisions under shared constraints. Agents can be language-model instances, learned controllers, robots, or sensing nodes. They may share model weights and differ in state, role, or observations. Each paper appears once under its main contribution.

| Branch | Classification criterion | Example |
| --- | --- | --- |
| Methods and foundations | A coordination, learning, or planning mechanism whose formulation applies across tasks or domains. | MasRouter designs a general mechanism for assigning roles and routing models. |
| Application domains | A system designed around a domain task, with evidence tied to that task's outputs or constraints. | ChemGraph coordinates specialized agents around atomistic simulation workflows. |
| Evaluation and reliability | A shared environment, dataset, metric, or empirical finding about how interacting agents perform or fail. | V2U4Real provides data and evaluation tasks for cooperative perception. |

Paper titles link to publication records or accessible author copies. For author copies, the venue entry links to the official record or an explicit acceptance announcement. The venue column uses the conference year or journal issue year. NeurIPS 2026 entries link to the official conference program.

Four attributes describe how a system coordinates and what evidence supports it.

- **Interaction objective.** Agents may cooperate toward a shared goal, compete, or operate under mixed incentives.
- **Information and control.** Agents may coordinate through a central controller, peer communication, shared artifacts, or observations of the environment.
- **Adaptation.** Coordination can come from fixed protocols, search and optimization at inference time, or policies and prompts learned from prior experience.
- **Evidence.** Results can rest on formal guarantees, controlled simulation, task benchmarks, or deployment in physical or operational settings.

### Survey foundations

#### Agent design and communication

| Survey | Venue | Basis for the framework |
| --- | --- | --- |
| [Beyond self-talk: a communication-centric survey of LLM-based multi-agent systems](https://journal.hep.com.cn/fcs/EN/10.1007/s11704-026-50857-y) | Frontiers of Computer Science 2027 (online 2026) | Separates system-wide communication rules from decisions about which agents exchange messages and what they send. |
| [LLM-enabled multi-agent social interaction, collaboration and competition: a survey](https://journal.hep.com.cn/fcs/EN/10.1007/s11704-026-51881-8) | Frontiers of Computer Science 2027 (online 2026) | Connects models of social behavior to the design of cooperating and competing agents in simulated societies. |
| [The Five Ws of Multi-Agent Communication: Who Talks to Whom, When, What, and Why - A Survey from MARL to Emergent Language and LLMs](https://arxiv.org/abs/2602.11583) | [TMLR 2026](https://openreview.net/forum?id=LGsed0QQVq) | Compares the participants, content, timing, and purpose of communication across reinforcement learning, emergent languages, and LLM teams. |
| [Multi-Agent Systems: From Classical Paradigms to Large Foundation Model-Enabled Futures](https://www.ieee-jas.net/en/article/doi/10.1109/JAS.2026.126113) | IEEE/CAA Journal of Automatica Sinica 2026 | Connects classical and foundation-model systems through perception, communication, decision-making, and control. |
| [From Language Models to Agentic AI: A Survey of Autonomous, Action-Enabled, and Collaborative LLM Agents](https://link.springer.com/article/10.1007/s12559-026-10619-1) | Cognitive Computation 2026 | Examines architecture, collaboration, and deployment. The methods branch distinguishes team design, inference-time interaction, and collaboration optimization. |
| [Communication Alignment in Multi-Agent Systems: From MARL to LLM Agent Communication](https://aclanthology.org/2026.findings-emnlp.332/) | EMNLP 2026 (Findings) | Examines whether agents preserve meaning and use consistent conventions, from learned signals in reinforcement learning to latent messages in LLM teams. |
| [Creativity in LLM-based Multi-Agent Systems: A Survey](https://aclanthology.org/2025.emnlp-main.1403/) | EMNLP 2025 | Compares how agent personas, idea generation, and iterative critique shape creative work in text and image tasks. |

#### Learning, planning, and resource allocation

| Survey | Venue | Basis for the framework |
| --- | --- | --- |
| [Toward evolutionary intelligence: A survey of LLM-based agentic systems with multi-agent reinforcement learning](https://doi.org/10.1016/j.aiopen.2026.09.001) | AI Open 2026 | Connects multi-agent reinforcement learning to the evolution of LLM teams, from feedback during collaboration to policy updates. |
| [A Survey on the Optimization of Large Language Model-based Agents](https://arxiv.org/abs/2503.12434) | [ACM Computing Surveys 2026](https://doi.org/10.1145/3789261) | Distinguishes changes to model parameters from changes to prompts, memory and workflows, a useful distinction when several agents share a model. |
| [A Survey of Self-Evolving Agents: What, When, How, and Where to Evolve on the Path to Artificial Super Intelligence](https://arxiv.org/abs/2507.21046) | [TMLR 2026](https://openreview.net/forum?id=CTr3bovS5F) | Compares which agent components evolve, when updates occur and how experience changes individual agents and teams. |
| [A Review on Test-Time Scaling for Agentic Large Language Models](https://ijcai.org/proceedings/2026/859) | IJCAI 2026 (Survey Track) | Compares how agents spend inference resources on reasoning, tool use, interaction and changes to memory or strategy. |
| [Beyond Scaling: A Survey of Data-Efficient Learning for LLM Agents](https://ijcai.org/proceedings/2026/893) | IJCAI 2026 (Survey Track) | Examines how agents learn from demonstrations, feedback and execution traces when supervision and environment interactions are costly. |
| [A systematic survey on large-scale multi-agent reinforcement learning: Abstraction, decomposition, and evolution](https://doi.org/10.1016/j.swevo.2026.102529) | Swarm and Evolutionary Computation 2026 | Groups approaches to scaling teams by how they simplify the state space, decompose tasks, or increase task difficulty during training. |
| [From individual decisions to team emergence: a survey on explainable cooperative multi-agent reinforcement learning](https://link.springer.com/article/10.1007/s10462-026-11598-3) | Artificial Intelligence Review 2026 | Traces how individual policies give rise to team behavior, linking policy learning to coordination. |
| [Multi-agent task and motion planning trends analysis: a survey](https://link.springer.com/article/10.1007/s10462-026-11588-5) | Artificial Intelligence Review 2026 | Treats allocation, motion feasibility, and execution constraints as linked planning problems. |
| [Multi-agent reinforcement learning for resources allocation optimization: a survey](https://link.springer.com/article/10.1007/s10462-025-11340-5) | Artificial Intelligence Review 2025 | Reviews how agents share limited resources under changing demand and compares approaches to designing and benchmarking allocation policies. |

#### Applications and evaluation

| Survey | Venue | Basis for the framework |
| --- | --- | --- |
| [Generalizability of Large Language Model-Based Agents: A Comprehensive Survey](https://arxiv.org/abs/2509.16330) | [ACM Computing Surveys 2026](https://doi.org/10.1145/3794858) | Organizes generalization by domain, task and agent component, helping separate a change in task from a change in teammate. |
| [A Survey on Large Language Model-Based Game Agents](https://arxiv.org/abs/2404.02039) | [ACM Computing Surveys 2026 (online)](https://doi.org/10.1145/3863973) | Relates communication protocols and team organization to the different coordination demands of game genres. |
| [The Evolutionary Trajectory of Medical Multi-Agent Systems: A Survey](https://aclanthology.org/2026.findings-emnlp.1210/) | EMNLP 2026 (Findings) | Traces how clinical teams move from predefined roles to adaptive collaboration and examines how responsibility and oversight change. |
| [LLM-Based Multi-Agent Systems for Clinical Workflows: A Survey of AI Hospitals](https://aclanthology.org/2026.acl-long.2123/) | ACL 2026 | Organizes clinical workflows by roles, handoffs, and evidence sharing, with separate measures for safety, process, outcomes, and operations. |
| [From Individual to Society: A Survey on Social Simulation Driven by Large Language Model-based Agents](https://arxiv.org/abs/2412.03563) | [ACM Computing Surveys 2026](https://doi.org/10.1145/3800683) | Distinguishes scenario-level interaction from society-level dynamics, both of which appear in the social simulation section. |
| [A Survey on Evaluation of LLM-based Agents](https://aclanthology.org/2026.findings-acl.1330/) | ACL 2026 (Findings) | Reviews benchmarks and highlights gaps in cost, safety, robustness, and fine-grained evaluation. |
| [A Survey for LLM Agent Trajectory Analysis: From Failure Attribution to Enhancement](https://arxiv.org/abs/2612.05702) | [IEEE Transactions on Software Engineering 2026](https://doi.org/10.1109/TSE.2026.3717765) | Distinguishes classifying failures, locating the responsible step, and using traces to monitor or improve a system. |
| [A comparative review of implemented explainable AI techniques in multi-agent systems](https://link.springer.com/article/10.1007/s10458-026-09783-3) | Autonomous Agents and Multi-Agent Systems 2026 | Compares what explanations target, who uses them, and how studies test explanations of individual decisions and team outcomes. |
| [Generative Multi-Agent Collaboration in Embodied AI: A Systematic Review](https://ijcai.org/proceedings/2025/1190) | IJCAI 2025 (Survey Track) | Compares physical and virtual teams by how agents perceive their environment, plan, communicate, and respond to feedback. |
| [Vehicle-to-Everything Cooperative Perception for Autonomous Driving](https://arxiv.org/abs/2310.03525) | [Proceedings of the IEEE 2025](https://doi.org/10.1109/JPROC.2025.3600903) | Establishes sensing, communication, and fusion as design concerns in cooperative perception. |

## 1. Methods and Foundations

### 1.1 LLM-Based Multi-Agent Systems

These papers study how language-model agents form teams, exchange information, and improve their collaboration.

#### 1.1.1 System Design and Orchestration

These systems select roles, models, or the next agent to act. For methods that explicitly design the connections between agents, see [Graph-Based Collaboration](#114-graph-based-collaboration).

| Paper | Authors | Venue | Code / Data | Main contribution |
| --- | --- | --- | --- | --- |
| [NeuralFSM: Adaptive Multi-Agent Coordination via Learning Finite-State Execution Policy](https://aclanthology.org/2026.acl-long.1543/) | Wang et al. | ACL 2026 | [NeuralFSM](https://github.com/DisseverYOLO/NeuralFSM) | Learns when to change execution state and how much information to pass between agents from their interaction traces. |
| [ReSo: A Reward-driven Self-organizing LLM-based Multi-Agent System for Reasoning Tasks](https://aclanthology.org/2025.emnlp-main.808/) | Zhou et al. | EMNLP 2025 | [Code](https://github.com/hengzzzhou/ReSo) · [Data](https://huggingface.co/datasets/henggg/ReSo-MAS) | Builds a task graph and uses a learned measure of collaboration quality to select agents in two stages. |
| [MAS-Orchestra: Understanding and Improving Multi-Agent Reasoning Through Holistic Orchestration and Controlled Benchmarks](https://proceedings.mlr.press/v306/ke26c.html) | Ke et al. | ICML 2026 | [MAS-Orchestra](https://github.com/SalesforceAIResearch/MAS-Orchestra) | Trains an orchestrator to compose a team of callable subagents and uses MASBENCH to test where teams help. |
| [HybridFlow: Resource-Adaptive Subtask Routing for Efficient Edge-Cloud LLM Inference](https://proceedings.mlr.press/v306/dong26g.html) | Dong et al. | ICML 2026 | [HybridFlow](https://github.com/WanyuGroup/ICML2026_HybridFlow) | Runs ready subtasks in parallel and routes them between edge and cloud models based on expected accuracy, latency, and API cost. |
| [BAMAS: Structuring Budget-Aware Multi-Agent Systems](https://ojs.aaai.org/index.php/AAAI/article/view/40226) | Yang et al. | AAAI 2026 | [BAMAS](https://github.com/chunfenri/BAMAS) | Selects models under a cost constraint with integer programming, then learns which communication topology to use for the selected team. |
| [Causal Abstention for Cost-Aware Language-Agent Collaboration](https://aclanthology.org/2026.emnlp-main.2214/) | Wei et al. | EMNLP 2026 | | CARL combines routing logs with randomized trials to estimate when the gains from collaboration justify its extra cost over a single agent. |
| [MonoScale: Scaling Multi-Agent System with Monotonic Improvement](https://proceedings.mlr.press/v306/shao26e.html) | Shao et al. | ICML 2026 | [MonoScale](https://github.com/ShaoShuai0605/MonoScale) | Tests new agents on practice tasks and records successes and failures in a memory that guides routing as the team grows. |
| [Multi-Agent Collaboration via Evolving Orchestration](https://proceedings.neurips.cc/paper_files/paper/2025/hash/f1320d2e2842169c6fc89dcbd80e94d0-Abstract-Conference.html) | Dang et al. | NeurIPS 2025 | [ChatDev](https://github.com/OpenBMB/ChatDev/tree/puppeteer) | Learns a central orchestrator that selects which agent acts next as the task state changes. |
| [MasRouter: Learning to Route LLMs for Multi-Agent Systems](https://aclanthology.org/2025.acl-long.757/) | Yue et al. | ACL 2025 | [MasRouter](https://github.com/yanweiyue/masrouter) | Selects a collaboration mode, assigns roles, and routes each role to an LLM for a given query. |

#### 1.1.2 Inference-Time Communication and Debate

| Paper | Authors | Venue | Code / Data | Main contribution |
| --- | --- | --- | --- | --- |
| [Demystifying Multi-Agent Debate: The Role of Confidence and Diversity](https://aclanthology.org/2026.findings-acl.1694/) | Zhu et al. | ACL 2026 (Findings) | [DMAD](https://github.com/SpaceHunterInf/DMAD) | Separates the effect of choosing diverse starting answers from the effect of using confidence to decide which answers to revise. |
| [TUMIX: Multi-Agent Test-Time Scaling with Tool-Use Mixture](https://proceedings.iclr.cc/paper_files/paper/2026/hash/5b755cf5598a4324d253025e1fbbba52-Abstract-Conference.html) | Chen et al. | ICLR 2026 | | Runs agents with different tool strategies in parallel and stops refinement when a confidence test suggests further rounds are unnecessary. |
| [Overcoming Attention Distraction: Training-Free Latent Communication for Multi-Agent Systems](https://neurips.cc/virtual/2026/poster/150982) | Zhou et al. | NeurIPS 2026 | | Projects agents' latent messages onto shared semantic directions to filter irrelevant signals during collaboration. |
| [Benefits and Limitations of Communication in Multi-Agent Reasoning](https://proceedings.iclr.cc/paper_files/paper/2026/hash/e9372abc370b8302459abdce4bdce5a5-Abstract-Conference.html) | Rizvi-Martel et al. | ICLR 2026 | [Code](https://github.com/michaelrizvi/coa-algorithmic) | Derives trade-offs between team size and communication bandwidth for state tracking, recall, and multi-hop reasoning. |
| [MOC: Multi-Order Communication in LLM-based Multi-Agent Systems](https://proceedings.mlr.press/v306/guan26i.html) | Guan et al. | ICML 2026 | [MOC](https://github.com/yao-guan/MOC) | Collects evidence from agents several hops away and merges related messages to keep communication within a token budget. |
| [HyLaT: Efficient Multi-Agent Communication via Hybrid Latent–Text Protocol](https://aclanthology.org/2026.emnlp-main.181/) | Mou et al. | EMNLP 2026 | [HyLaT](https://github.com/xymou/hylat) | Trains agents to exchange latent representations alongside short text messages that make key information readable across rounds. |
| [Multi-Agent Debate with Memory Masking](https://proceedings.iclr.cc/paper_files/paper/2026/hash/09425891e393e64b0535194a81ba15b7-Abstract-Conference.html) | Tian et al. | ICLR 2026 | [MAD-MM](https://github.com/tmlr-group/MAD-MM) | Masks earlier responses that an agent judges erroneous before the next round of debate. |
| [When Identity Skews Debate: Anonymization for Bias-Reduced Multi-Agent Reasoning](https://aclanthology.org/2026.acl-long.650/) | Choi et al. | ACL 2026 | [Code](https://github.com/deeplearning-wisc/MAD-identity-bias) | Removes speaker identities from debate prompts to test how much agents favor their own answers or defer to peers. |
| [Augmenting Multi-Agent Communication with State Delta Trajectory](https://aclanthology.org/2025.emnlp-main.518/) | Tang et al. | EMNLP 2025 | [StateDelta](https://github.com/LittleDinoC/StateDelta) | Sends changes in hidden states alongside text so agents using the same base model can share information lost during token generation. |
| [Communicating Activations Between Language Model Agents](https://proceedings.mlr.press/v267/ramesh25a.html) | Ramesh and Li | ICML 2025 | | Lets one language model pass intermediate activations to another during decoding and tests how the choice of layer affects collaboration. |
| [Breaking Mental Set to Improve Reasoning through Diverse Multi-Agent Debate](https://proceedings.iclr.cc/paper_files/paper/2025/hash/3de667dab3b3d812583abc0a786139a0-Abstract-Conference.html) | Liu et al. | ICLR 2025 | [DMAD](https://github.com/MraDonkey/DMAD) | Gives agents distinct reasoning strategies and lets them revise their solutions through debate. |

See [When Communication Helps](#33-when-communication-helps) for comparisons with independent voting and studies of how agents respond to peer feedback.

#### 1.1.3 Learning and Optimization for Collaboration

What does the system carry into the next task? Compare the feedback it receives, the component it updates and how the authors test reuse. For improvements within a single run, see [Inference-Time Communication and Debate](#112-inference-time-communication-and-debate).

- [Experience and team composition](#experience-and-team-composition) covers how agents store, retrieve and share past experience.
- [Reusable skills](#reusable-skills) covers how teams revise procedures for use on later tasks.
- [Prompts and workflows](#prompts-and-workflows) covers changes to instructions, roles and execution plans.
- [Co-evolution and self-improvement](#co-evolution-and-self-improvement) covers how agents choose practice, revise feedback and improve the rules for building teams.
- [Agent policies](#agent-policies) covers how feedback updates one or more models.
- [Distillation and independent execution](#distillation-and-independent-execution) covers what can run with fewer or different agents after training.

##### Experience and team composition

| Paper | Authors | Venue | Code / Data | Main contribution |
| --- | --- | --- | --- | --- |
| [RoMem: Role-Owned Memory with Collaboration Traces for Multi-Agent Systems](https://arxiv.org/abs/2612.17124v1) | Liu et al. | AAAI 2027 ([accepted](https://fzb0316.github.io/publications)) | | Keeps complete records with the role that produced them and uses a graph of handoffs to retrieve lessons for individuals, pairs and subteams. |
| [LatentMem: Customizing Latent Memory for Multi-Agent Systems](https://aclanthology.org/2026.emnlp-main.457/) | Fu et al. | EMNLP 2026 | [Code](https://github.com/KANABOON1/LatentMem) · [Data](https://huggingface.co/datasets/KANABOON1/LatentMem-Qwen3-4B-Trajectory) | Learns to compress earlier team trajectories into role-specific representations and tests their reuse across agent frameworks. |
| [Automated Stateful Specialization for Adaptive Agent Systems](https://proceedings.iclr.cc/paper_files/paper/2026/hash/9230cf96fb02545f83e34dfe2810e204-Abstract-Conference.html) | Vu et al. | ICLR 2026 | [ASpec](https://github.com/myanvoos/ASpec) | ASpec keeps a team of specialists across related requests, updates their expertise through practice and changes the team when the existing specialists struggle. |
| [Learning What to Retain: Gated-Memory Routing for Efficient Collaboration in Multi-Agent LLM Systems](https://aclanthology.org/2026.emnlp-main.1735/) | Rajib et al. | EMNLP 2026 | [Code](https://github.com/rajibrhasan/gated-memory-routing) | Trains a router to decide which responses to store, which records each role can read and when to stop, balancing accuracy against inference cost. |
| [Remember and Reweight: Enhancing Multi-Agent Debate with Experience Memory and Confidence Estimation](https://aclanthology.org/2026.findings-emnlp.1753/) | Jin et al. | EMNLP 2026 (Findings) | [R2-MAD](https://github.com/KylJin/R2-MAD) | Retrieves evidence from earlier debates according to the current level of agreement and uses past reliability to weight each agent’s contribution. |
| [MemMA: Coordinating the Memory Cycle through Multi-Agent Reasoning and In-Situ Self-Evolution](https://aclanthology.org/2026.emnlp-main.2339/) | Lin et al. | EMNLP 2026 | [MemMA](https://github.com/ventr1c/memma) | MemMA coordinates agents that write and retrieve memories. It tests the stored information with generated questions and repairs gaps revealed by incorrect answers. |
| [MemEvolve: Meta-Evolution of Agent Memory Systems](https://proceedings.mlr.press/v306/zhang26fa.html) | Zhang et al. | ICML 2026 | [MemEvolve](https://github.com/bingreeky/MemEvolve) | Evolves how agents write, update and retrieve memories, then transfers a memory architecture to two multi-agent systems, OWL Workforce and CK-Pro. |
| [MAGE: Multi-Agent Self-Evolution with Co-Evolutionary Knowledge Graphs](https://neurips.cc/virtual/2026/poster/150998) | Yang et al. | NeurIPS 2026 | | MAGE stores teacher corrections and successful attempts in a knowledge graph and updates retrieval and task selection while keeping the execution model frozen. |
| [EVOCHAMBER: Test-Time Co-evolution of Multi-Agent System at Individual, Team, and Population Scales](https://neurips.cc/virtual/2026/poster/150274) | Zhang et al. | NeurIPS 2026 | [EvoChamber](https://github.com/Mercury7353/EvoChamber) | Routes lessons from failed tasks to agents with different strengths and changes the team and agent pool as new tasks arrive. |

##### Reusable skills

Check what stays fixed at evaluation. A skill can work on a new task, transfer to a different executor or help an agent work with a new partner. Each claim needs a different test.

| Paper | Authors | Venue | Code / Data | Main contribution |
| --- | --- | --- | --- | --- |
| [EvoSkill: Automated Skill Discovery for Multi-Agent Systems](https://proceedings.colm.cc/paper_files/paper/2026/hash/2d9a0718883f4a2eecee3c69c7213b05-Abstract-Conference.html) | Alzubi et al. | COLM 2026 | [EvoSkill](https://github.com/sentient-agi/EvoSkill) | Uses execution failures to propose and refine skills, then tests how the same skills affect different executor models without further optimization. |
| [OrchDebate: Adaptive Orchestration for Multi-Agent Debate via Self-Evolving Skills](https://aclanthology.org/2026.emnlp-main.2078/) | Zhou et al. | EMNLP 2026 | | Revises orchestration skills across debates and freezes them on held-out questions, where the controller still chooses who speaks and when to stop. |
| [MASkills: Continual Skills Optimization for Multi-Agent LLM Systems](https://aclanthology.org/2026.findings-emnlp.1453/) | Yao et al. | EMNLP 2026 (Findings) | [MASkills](https://github.com/DaRL-GenAI/MASkills) | Traces team outcomes back to individual skills and uses the resulting feedback to refine procedures across tasks. |
| [Skill-MAS: Evolving Meta-Skill for Automatic Multi-Agent Systems](https://aclanthology.org/2026.findings-emnlp.1582/) | Lin et al. | EMNLP 2026 (Findings) | [Skill-MAS](https://github.com/linhh29/Skill_MAS) | Compares multiple team trajectories to revise a reusable procedure for designing and orchestrating the next team. |

##### Prompts and workflows

| Paper | Authors | Venue | Code / Data | Main contribution |
| --- | --- | --- | --- | --- |
| [BID-SPO: Rethinking Multi-Agent Prompt Optimization as Information Contracting via Bidding-based Shapley Values](https://aclanthology.org/2026.findings-emnlp.239/) | Jin et al. | EMNLP 2026 (Findings) | | Uses estimates of each agent’s task contribution and the compatibility of adjacent roles to revise prompts and specify what information agents should exchange. |
| [Roles with Rails: Contract-Preserving Role Evolution in Multi-Agent Structured Reasoning](https://aclanthology.org/2026.findings-emnlp.290/) | Ge and Guo | EMNLP 2026 (Findings) | [SERO](https://github.com/artificialintelligenc/Roles-with-Rails) | Updates a pool of roles while preserving required capabilities, message formats, validation steps and final answer rules. |
| [Control-Data Flow Separation: Stable Prompt Optimization in Multi-Agent LLMs](https://aclanthology.org/2026.findings-emnlp.2198/) | Zhang et al. | EMNLP 2026 (Findings) | [Code](https://github.com/yuntian-group/cdsep) | Separates editable instructions from program rules for routing and termination, then measures how often prompt updates break execution. |
| [Self-Evolving Multi-Agent Systems via Textual Backpropagation](https://aclanthology.org/2026.findings-acl.483/) | Ma et al. | ACL 2026 (Findings) | | Builds teams layer by layer and sends textual feedback backward to revise roles, prompts and coordination across layers. |
| [From Interaction Trajectories to Prompt Rules: Credit Assignment for Multi-Agent Prompt Optimization](https://proceedings.mlr.press/v306/wu26bp.html) | Wu et al. | ICML 2026 | [TRUCE](https://github.com/Bingo-W/TRUCE) | Connects outcomes to segments of agent interaction and revises the prompt rules responsible for those behaviors. |
| [MASPOB: Bandit-Based Prompt Optimization for Multi-Agent Systems with Graph Neural Networks](https://proceedings.mlr.press/v306/hong26l.html) | Hong et al. | ICML 2026 | [MASPOB](https://github.com/HZ1008/MASPOB) | Uses a graph neural network to model how agents’ prompts interact and a bandit algorithm to choose which prompt combinations to test. |
| [HiveMind: Contribution-Guided Online Prompt Optimization of LLM Multi-Agent Systems](https://ojs.aaai.org/index.php/AAAI/article/view/40222) | Xia et al. | AAAI 2026 | | HiveMind estimates each agent’s contribution from the workflow graph and uses those estimates to choose whose prompt to revise. |
| [OMAC: A Holistic Optimization Framework for LLM-Based Multi-Agent Collaboration](https://proceedings.mlr.press/v306/li26bf.html) | Li et al. | ICML 2026 | [OMAC](https://github.com/xiwenchao/OMAC) | OMAC jointly optimizes agent instructions, the choice of participants and the routing of messages, and compares joint changes with tuning one component at a time. |
| [Learning to Evolve: A Self-Improving Framework for Multi-Agent Systems via Textual Parameter Graph Optimization](https://aclanthology.org/2026.findings-acl.1534/) | He et al. | ACL 2026 (Findings) | | TPGO uses the outcomes of earlier edits to guide changes to agent instructions, tools and workflows. |
| [EvoMAS: Evolutionary Generation of Multi-Agent Systems](https://proceedings.mlr.press/v306/hu26bg.html) | Hu et al. | ICML 2026 | [EvoMAS](https://github.com/amazon-science/EvoMAS) | Uses feedback from execution traces to mutate and recombine team configurations, retaining useful changes for later rounds of search. |
| [MAS-GPT: Training LLMs to Build LLM-based Multi-Agent Systems](https://proceedings.mlr.press/v267/ye25g.html) | Ye et al. | ICML 2025 | [MAS-GPT](https://github.com/rui-ye/MAS-GPT) | Trains a model on pairs of queries and executable agent systems so it can generate a team configuration for a new request. |
| [Weak-for-Strong: Training Weak Meta-Agent to Harness Strong Executors](https://proceedings.colm.cc/paper_files/paper/2025/hash/654f61ecd998c9095d30d42c03b832aa-Abstract-Conference.html) | Nie et al. | COLM 2025 | [W4S](https://github.com/fannie1208/W4S) | W4S trains a smaller model to design workflows for stronger executors, including parallel agents whose answers are combined. |

##### Co-evolution and self-improvement

A proposer and a solver **co-evolve** when each shapes what the other learns. In **recursive self-improvement (RSI)**, a system revises a rule it uses to produce or select later improvements. To test whether that revision helps collaboration, give each version the same starting team and compare how the resulting agents use one another’s contributions.

Read Agent0 alongside Vocabulary Dropout to distinguish a learned teacher from the questions it produces. The two ICML papers named EvoMAS offer another comparison. [Hu et al.](#prompts-and-workflows) evolve team configurations. Wei et al. also revise rules that guide the search for new configurations. [CORAL](#13-planning-search-and-task-allocation) tests a related question about whether sharing discoveries helps the agents doing the search.

| Paper | Authors | Venue | Code / Data | Main contribution |
| --- | --- | --- | --- | --- |
| [Agent0: Unleashing Self-Evolving Agents from Zero Data via Tool-Integrated Reasoning](https://proceedings.colm.cc/paper_files/paper/2026/hash/01977a08d8e76cf4df40b5b57407c9eb-Abstract-Conference.html) | Xia et al. | COLM 2026 | [Agent0](https://github.com/aiming-lab/Agent0) | Agent0 alternates training a curriculum agent to propose tool-based tasks and an executor to solve them. Executor uncertainty helps determine which problems earn a reward. |
| [Vocabulary Dropout for Curriculum Diversity in LLM Co-Evolution](https://proceedings.colm.cc/paper_files/paper/2026/hash/d16152d53088ad779ffa634e7bf66166-Abstract-Conference.html) | Dineen et al. | COLM 2026 | [Vocabulary Dropout](https://github.com/ARC-ASU/vocab_dropout) | Masks part of the proposer’s vocabulary to diversify practice. A separate experiment trains a fresh solver on verified problems saved from different runs. |
| [EvoCurr: Self-evolving Curriculum with Behavior Code Generation for Complex Decision-making](https://aclanthology.org/2026.findings-emnlp.1649/) | Cheng et al. | EMNLP 2026 (Findings) | | EvoCurr uses feedback on agent behavior to choose the next practice task and compares curriculum training with direct training for cooperative cooking. |
| [No More Stale Feedback: Co-Evolving Critics for Open-World Agent Learning](https://aclanthology.org/2026.acl-long.576/) | Li et al. | ACL 2026 | | ECHO trains a critic on how much an actor improves after feedback and tests the effect of freezing the critic as the actor learns. |
| [EvoRubrics: Dynamic Rubrics as Rewards via Adversarial Co-Evolution for LLM Reinforcement Learning](https://aclanthology.org/2026.findings-emnlp.2273/) | Ding et al. | EMNLP 2026 (Findings) | [EvoRubrics](https://github.com/huangbaixiang100/EvoRubrics) | EvoRubrics trains a rubric generator alongside the answering policy and separately tests whether the resulting criteria help judge or guide answers. |
| [CoEvoSkills: Self-Evolving Agent Skills via Co-Evolutionary Verification](https://proceedings.colm.cc/paper_files/paper/2026/hash/68bad5506f0f9eea7ae75f01ae00d5e2-Abstract-Conference.html) | Zhang et al. | COLM 2026 | [CoEvoSkills](https://github.com/Zhang-Henry/CoEvoSkills) | A skill generator revises instructions while a verifier updates its tests. An ablation replaces detailed diagnostics with a pass or fail signal. |
| [EvoMAS: Heuristics in the Loop—Evolving Smarter Agentic Workflows](https://proceedings.mlr.press/v306/wei26m.html) | Wei et al. | ICML 2026 | | A controller infers and revises constraints on team designs from earlier runs. Removing it tests the combined contribution of its rules and search strategies. |

##### Agent policies

Count trainable models separately from roles. AgentPO updates one collaborator alongside a fixed actor. [DECOR](#23-information-retrieval-and-evidence-synthesis) and Multi-Agent Evolve each train a shared model across three roles. TeamTR studies changes to individual members of a heterogeneous team.

**Learning from traces and feedback**

| Paper | Authors | Venue | Code / Data | Main contribution |
| --- | --- | --- | --- | --- |
| [Efficient Multi-Agent System Training with Data Influence-Oriented Tree Search](https://aclanthology.org/2026.acl-long.296/) | Shi et al. | ACL 2026 | [DITS](https://github.com/swt-user/DITS) | Estimates how training examples affect validation performance and uses this information to guide tree search and select team trajectories. |
| [Optima: Optimizing Effectiveness and Efficiency for LLM-Based Multi-Agent System](https://aclanthology.org/2025.findings-acl.601/) | Chen et al. | ACL 2025 (Findings) | [Optima](https://github.com/thunlp/Optima) | Ranks multi-agent conversations by task quality, length and readability, then compares supervised and preference training on the selected traces. |
| [AgentPO: Enhancing Multi-Agent Collaboration via Reinforcement Learning](https://proceedings.iclr.cc/paper_files/paper/2026/hash/e79a54e19892f7a0b21aa5af3f52b882-Abstract-Conference.html) | Sun et al. | ICLR 2026 | [AgentPO](https://github.com/sunlin-ai/agentpo) | Trains a collaborator against a fixed actor to improve joint decisions while holding the interaction structure constant. |
| [Adaptive Collaboration with Humans: Metacognitive Policy Optimization for Multi-Agent LLMs with Continual Learning](https://proceedings.iclr.cc/paper_files/paper/2026/hash/688964ef60e83fb3c3efebdffe2f06f7-Abstract-Conference.html) | Yang et al. | ICLR 2026 | [HILA](https://github.com/USC-Melady/HILA) | Trains agents to decide when to consult a human and uses the resulting expert feedback for continual learning. |
| [Multi-Agent Evolve: LLM Self-Improve through Co-evolution](https://aclanthology.org/2026.emnlp-main.1734/) | Chen et al. | EMNLP 2026 | [MAE](https://github.com/ulab-uiuc/Multi-agent-evolve) | Uses one model as proposer, solver and judge in a self-play loop, then updates the shared weights from all three roles. |
| [CoVerRL: Breaking the Consensus Trap in Label-Free Reasoning via Generator-Verifier Co-Evolution](https://aclanthology.org/2026.acl-long.1376/) | Pan et al. | ACL 2026 | | CoVerRL alternates a shared model between generator and verifier roles. Votes supervise the verifier, which filters errors from the labels used for training. |
| [CoMAS: Co-Evolving Multi-Agent Systems via Interaction Rewards](https://proceedings.iclr.cc/paper_files/paper/2026/hash/372593bd318ad8b34b3a8da77e20272b-Abstract-Conference.html) | Xue et al. | ICLR 2026 | [CoMAS](https://github.com/xxyQwQ/CoMAS) | Uses a language model to judge interactions and turn discussion into rewards for updating each agent’s policy. |
| [Multiagent Finetuning: Self Improvement with Diverse Reasoning Chains](https://proceedings.iclr.cc/paper_files/paper/2025/hash/1d50221b03ced7152d8750c9d1e66cba-Abstract-Conference.html) | Subramaniam et al. | ICLR 2025 | [Code](https://github.com/vsubramaniam851/multiagent-ft) | Fine-tunes copies of a base model on different reasoning traces from team interactions, encouraging specialization across repeated training rounds. |
| [SiriuS: Self-improving Multi-agent Systems via Bootstrapped Reasoning](https://proceedings.neurips.cc/paper_files/paper/2025/hash/b45279ac82cb017a5f55ea7d3653193a-Abstract-Conference.html) | Zhao et al. | NeurIPS 2025 | [SiriuS](https://github.com/zou-group/sirius) | Collects successful reasoning traces, revises failed attempts and uses the resulting examples to fine-tune agents for another round. |
| [MAPoRL2: Multi-Agent Post-Co-Training for Collaborative Large Language Models with Reinforcement Learning](https://aclanthology.org/2025.acl-long.1459/) | Park et al. | ACL 2025 | [MAPoRL](https://github.com/chanwoo-park-official/MAPoRL) | Uses verifier rewards to train agents together and tests whether the resulting collaboration gains carry over to tasks from another dataset. |

**Training specialized roles**

| Paper | Authors | Venue | Code / Data | Main contribution |
| --- | --- | --- | --- | --- |
| [CoopAgent: Training Multi-Agent Cooperation from Single-Agent Execution Trajectories](https://aclanthology.org/2026.findings-emnlp.892/) | Pan et al. | EMNLP 2026 (Findings) | [CoopAgent](https://github.com/hlpzz/CoopAgent) | Trains on individual execution traces with perturbed observations and tests whether the resulting policy can cooperate in games and coding tasks. |
| [Debate-aware Learning Makes LLMs Genuine Debaters](https://aclanthology.org/2026.emnlp-main.1907/) | Zhang et al. | EMNLP 2026 | [Code](https://github.com/celtics07836/Debate-Aware-Learning) | Trains a debater against a fixed opponent and measures how it engages with rebuttals, revises beliefs and answers questions. |
| [Learning to Deliberate: Meta-policy Collaboration for Agentic LLMs with Multi-agent Reinforcement Learning](https://ojs.aaai.org/index.php/AAAI/article/view/40228) | Yang and Thomason | AAAI 2026 | | Trains each participant to choose whether to defend its answer, revise it or yield to a peer during deliberation. |
| [MALT: Improving Reasoning with Multi-Agent LLM Training](https://proceedings.colm.cc/paper_files/paper/2025/hash/70270a1bc28ecb2a2aefad566c5e556b-Abstract-Conference.html) | Motwani et al. | COLM 2025 | | Propagates final correctness through generation, verification and refinement, then tests the effects of restoring the base verifier and removing the verifier entirely. |
| [Advancing Collaborative Debates with Role Differentiation through Multi-Agent Reinforcement Learning](https://aclanthology.org/2025.acl-long.1105/) | Li et al. | ACL 2025 | | Learns complementary roles through multi-agent reinforcement learning and tests whether debaters retain distinct behavior on shared tasks. |
| [Teaching Models to Balance Resisting and Accepting Persuasion](https://aclanthology.org/2025.naacl-long.412/) | Stengel-Eskin et al. | NAACL 2025 | [Code](https://github.com/esteng/persuasion_balanced_training) | Trains listeners to accept sound corrections and resist misleading ones, then tests both controlled persuasion and live two-model discussions. |

**Credit assignment and training stability**

| Paper | Authors | Venue | Code / Data | Main contribution |
| --- | --- | --- | --- | --- |
| [Who Should Evolve? Uncertainty-Aware Role Bottleneck Inference for Multi-Agent LLM Training](https://neurips.cc/virtual/2026/poster/151857) | Qin et al. | NeurIPS 2026 | [RISE](https://github.com/QinWHang/RISE) | Estimates which role caused a failed trajectory and uses uncertainty in that estimate to decide which role to update. |
| [LangMARL: Natural Language Multi-Agent Reinforcement Learning via Semantic Credit Assignment](https://aclanthology.org/2026.emnlp-main.1837/) | Yao et al. | EMNLP 2026 | [LangMARL](https://github.com/DaRL-GenAI/LangMARL) | Uses a centralized critic to turn joint trajectories into feedback for each agent and revise policies written in natural language. |
| [Unlocking the Power of Multi-Agent LLM for Reasoning: From Lazy Agents to Deliberation](https://proceedings.iclr.cc/paper_files/paper/2026/hash/62d9ece9e48573b663bc048176cfbff3-Abstract-Conference.html) | Zhang et al. | ICLR 2026 | | Masks intermediate reasoning steps to estimate their influence on later decisions and uses the estimates to train agents to deliberate. |
| [Advancing Language Multi-Agent Learning with Credit Re-Assignment for Interactive Environment Generalization](https://proceedings.colm.cc/paper_files/paper/2025/hash/80e354fdac2c7fbf439a51f4853edbac-Abstract-Conference.html) | He et al. | COLM 2025 | [CollabUIAgents](https://github.com/THUNLP-MT/CollabUIAgents) | Assigns feedback to each agent and interaction round, then tests whether this improves task success in mobile and web interfaces. |
| [Stronger-MAS: Multi-Agent Reinforcement Learning for Collaborative LLMs](https://proceedings.iclr.cc/paper_files/paper/2026/hash/f3da4165893c2465fd7e8df453c41ffa-Abstract-Conference.html) | Zhao et al. | ICLR 2026 | [PettingLLMs](https://github.com/pettingllms-ai/PettingLLMs) | Groups trajectories by agent and turn to train role-specialized LLMs with on-policy reinforcement learning. |
| [Learning Decentralized LLM Collaboration with Multi-Agent Actor Critic](https://proceedings.mlr.press/v306/liu26k.html) | Liu et al. | ICML 2026 | [CoMLRL](https://github.com/OpenMLRL/CoMLRL/releases/tag/v1.3.2) | Trains LLMs for decentralized execution and compares centralized and decentralized critics across reward settings. |
| [NeuroMAS: Multi-Agent Systems as Neural Networks with Joint Reinforcement Learning](https://arxiv.org/abs/2605.16757) | Lu et al. | [STAI-X 2026](https://statsupai.org/STAIX2026/proceedings) ([Paper Honorable Mention](https://statsupai.org/STAIX2026/awards.html)) | [NeuroMAS](https://github.com/haoranlustat/NeuroMAS) | Jointly trains separate LoRA adapters for text-connected LLM agents using a shared reward on the final answer. |
| [Epistemic Gain, Aleatoric Cost: Uncertainty Decomposition in Multi-Agent Debate for Math Reasoning](https://proceedings.mlr.press/v306/qiao26a.html) | Qiao et al. | ICML 2026 | [UMAD](https://github.com/qiaodan-cuhk/UMAD) | Separates disagreement across agents from variability within each agent and uses both signals to train debating agents on math tasks. |
| [Dr. MAS: Stable Reinforcement Learning for Multi-Agent LLM Systems](https://neurips.cc/virtual/2026/poster/151327) | Feng et al. | NeurIPS 2026 | [Dr. MAS](https://github.com/langfengQ/DrMAS) | Normalizes rewards separately for each agent when estimating advantages to stabilize joint training across agents with different reward distributions. |
| [TeamTR: Trust-Region Fine-Tuning for Multi-Agent LLM Coordination](https://proceedings.mlr.press/v306/xie26o.html) | Xie et al. | ICML 2026 | [TeamTR](https://github.com/Yydc/TeamTR) | Limits each agent’s policy change during sequential team updates and tests how alignment affects recovery after replacing a teammate. |
| [MARTI: A Framework for Multi-Agent LLM Systems Reinforced Training and Inference](https://proceedings.iclr.cc/paper_files/paper/2026/hash/e045c55a71fb4fc04d9a20579415247d-Abstract-Conference.html) | Zhang et al. | ICLR 2026 | [MARTI](https://github.com/TsinghuaC3I/MARTI) | Combines asynchronous team interactions with distributed policy training and compares single-agent and team reasoning at matched inference budgets. |
| [ACC-Collab: An Actor-Critic Approach to Multi-Agent LLM Collaboration](https://proceedings.iclr.cc/paper_files/paper/2025/hash/e187897ed7780a579a0d76fd4a35d107-Abstract-Conference.html) | Estornell et al. | ICLR 2025 | [ACC-Collab](https://github.com/LlenRotse/ACC-Collab) | Trains an actor and a critic as a team that iteratively proposes and revises solutions. |

##### Distillation and independent execution

A team can generate training data for one model, several independent models or a smaller team. For the reverse direction, see [CoopAgent](#agent-policies), which trains on individual trajectories and evaluates teamwork. To test whether a trained agent can still coordinate with others, see [Evaluation with Unfamiliar Teammates](#35-evaluation-with-unfamiliar-teammates).

| Paper | Authors | Venue | Code / Data | Main contribution |
| --- | --- | --- | --- | --- |
| [DEBATE, TRAIN, EVOLVE: Self-Evolution of Language Model Reasoning](https://aclanthology.org/2025.emnlp-main.1666/) | Srivastava et al. | EMNLP 2025 | [DTE](https://github.com/ctrl-gaurav/Debate-Train-Evolve) | Consolidates reasoning from multi-agent debates into training examples and evaluates the updated model on its own. |
| [AgentArk: Distilling Multi-Agent Intelligence into a Single LLM Agent](https://neurips.cc/virtual/2026/poster/149790) | Luo et al. | NeurIPS 2026 | [AgentArk](https://github.com/AIFrontierLab/AgentArk) | Compares three ways to teach a single model to reproduce reasoning that originally required a team of agents. |
| [Latent Agents: A Post-Training Procedure for Internalized Multi-Agent Debate](https://aclanthology.org/2026.acl-long.709/) | Yi et al. | ACL 2026 | [Code](https://github.com/johnsk95/latent_agents) | Trains a single model to reproduce debate and then shortens its reasoning, comparing accuracy and token use with explicit multi-agent debate. |
| [Heterogeneous Agent Collaborative Reinforcement Learning](https://neurips.cc/virtual/2026/poster/148552) | Zhang et al. | NeurIPS 2026 | [HACRL](https://github.com/zzx-peter/HACRL-code) | Lets heterogeneous models learn from one another’s verified trajectories during training and evaluates each model working independently. |
| [Distilling Task-Level Coordination Policies for Generalizable Multi-Agent Cooperation](https://proceedings.mlr.press/v306/zhai26c.html) | Zhai et al. | ICML 2026 | | SynCoord trains lightweight policies on task-level coordination traces from reasoning models and tests transfer to new tasks, layouts and team sizes. |

#### 1.1.4 Graph-Based Collaboration

Start with what the graph represents. [Communication graphs](#communication-graph-design) connect agents, [workflow graphs](#workflow-graphs) link dependent tasks, and [memory graphs](#shared-memory-graphs) organize past interactions. [Pruning and reliability](#pruning-and-reliability) covers when to remove connections. For graph-based reinforcement learning, see [Coordination Graphs and Message Passing](#123-coordination-graphs-and-message-passing).

##### Communication graph design

Nodes represent agents or groups of models. Edges determine who can exchange information. For an example of how agents combine messages from several hops away, see MOC in [Inference-Time Communication and Debate](#112-inference-time-communication-and-debate).

| Paper | Authors | Venue | Code / Data | Main contribution |
| --- | --- | --- | --- | --- |
| [Graph-of-Agents: A Graph-based Framework for Multi-Agent LLM Collaboration](https://proceedings.iclr.cc/paper_files/paper/2026/hash/21a87fb07e9ab0ecc4d9d1b940676229-Abstract-Conference.html) | Yun et al. | ICLR 2026 | [GoA](https://github.com/UNITES-Lab/GoA) | Selects agents from model cards, ranks their responses by relevance, and passes messages in both directions along the resulting graph. |
| [Assemble Your Crew: Automatic Multi-agent Communication Topology Design via Autoregressive Graph Generation](https://ojs.aaai.org/index.php/AAAI/article/view/39481) | Li et al. | AAAI 2026 | [ARG-Designer](https://github.com/Shiy-Li/ARG-Designer) | Builds a team one agent at a time, choosing each new role and its communication links from the task description. |
| [HieraMAS: Optimizing Intra-Node LLM Mixtures and Inter-Node Topology for Multi-Agent Systems](https://proceedings.mlr.press/v306/yao26h.html) | Yao et al. | ICML 2026 | [HieraMAS](https://github.com/tianyao-aka/HieraMAS) | Optimizes which models propose and synthesize answers within each role and how the roles communicate with one another. |
| [CARD: Towards Conditional Design of Multi-agent Topological Structures](https://proceedings.iclr.cc/paper_files/paper/2026/hash/fdc05db30de212a4137efd86208b6bf6-Abstract-Conference.html) | Wu et al. | ICLR 2026 | [CARD](https://github.com/ZeroTang05/CARD) | Conditions the communication graph on changes in model capabilities, available tools, and other resources. |
| [Dynamic Generation of Multi LLM Agents Communication Topologies with Graph Diffusion Models](https://aclanthology.org/2026.acl-long.1764/) | Jiang et al. | ACL 2026 | [GTD](https://github.com/ericjiang18/diffusion_agent) | Generates a communication graph by discrete diffusion, using predicted accuracy and cost to guide each step. |
| [RADAR: Redundancy-Aware Diffusion for Multi-Agent Communication Structure Generation](https://proceedings.mlr.press/v306/zhang26ji.html) | Zhang et al. | ICML 2026 | [RADAR](https://github.com/cszhangzhen/RADAR) | Uses the effective size of the agent graph to guide diffusion toward a communication structure with fewer redundant exchanges. |
| [ST-EVO: Towards Generative Spatio-Temporal Evolution of Multi-Agent Communication Topologies](https://aclanthology.org/2026.emnlp-main.223/) | Wu et al. | EMNLP 2026 | [ST-EVO](https://github.com/decisionintelligence/ST-EVO) | Uses a flow-matching model to schedule which agents communicate as uncertainty changes over the course of a dialogue. |
| [Navigating the Energy Landscape of Collaboration: Multi-Agent Communication Graph Generation via Score-Based Diffusion](https://proceedings.mlr.press/v306/zhao26af.html) | Zhao et al. | ICML 2026 | | MAGE starts with a random communication graph and uses gradients to guide successive denoising steps toward a task-specific topology. |
| [Understanding the Information Propagation Effects of Communication Topologies in LLM-based Multi-Agent Systems](https://aclanthology.org/2025.emnlp-main.623/) | Shen et al. | EMNLP 2025 | [EIB-Learner](https://github.com/se7esx/EIB_learner) | Forces one agent to give a correct or incorrect answer, measures how often the team’s answer flips, and learns graphs that balance both effects. |
| [G-Designer: Architecting Multi-agent Communication Topologies via Graph Neural Networks](https://proceedings.mlr.press/v267/zhang25cu.html) | Zhang et al. | ICML 2025 | [G-Designer](https://github.com/yanweiyue/GDesigner) | Encodes a task as a virtual node alongside the agents and uses a graph autoencoder to generate a communication network for that task. |
| [Scaling Large Language Model-based Multi-Agent Collaboration](https://proceedings.iclr.cc/paper_files/paper/2025/hash/66a026c0d17040889b50f0dfa650e5e0-Abstract-Conference.html) | Qian et al. | ICLR 2025 | [MacNet](https://github.com/OpenBMB/ChatDev/tree/macnet) | Organizes agents in directed acyclic graphs and tests how reasoning performance changes with team size and graph structure. |
| [AgentNet: Decentralized Evolutionary Coordination for LLM-based Multi-Agent Systems](https://proceedings.neurips.cc/paper_files/paper/2025/hash/9a379c1b05793d1c42dc832269834515-Abstract-Conference.html) | Yang et al. | NeurIPS 2025 | [AgentNet](https://github.com/zoe-yyx/AgentNet/tree/main/AgentNet_Code) | Lets agents adapt task routing and communication links through a decentralized graph and retrieval-based memory. |

##### Pruning and reliability

These methods filter messages or remove connections to reduce cost or limit the spread of errors. See [When Communication Helps](#33-when-communication-helps) for comparisons with random pruning and [Metrics and Failure Analysis](#32-metrics-and-failure-analysis) for ways to detect redundant exchanges.

| Paper | Authors | Venue | Code / Data | Main contribution |
| --- | --- | --- | --- | --- |
| [RIGOR: Risk-Gated Topology Adaptation for Robust LLM Multi-Agent Reasoning](https://neurips.cc/virtual/2026/poster/155746) | Ran et al. | NeurIPS 2026 | [RIGOR](https://github.com/PeriodBLUE/RIGOR) | Estimates each agent’s reliability during a run and masks communication links to limit the spread of misleading messages. |
| [MessageSieve: Runtime Message Pruning for Accurate and Efficient LLM-Based Multi-Agent Communication](https://aclanthology.org/2026.emnlp-main.2179/) | You et al. | EMNLP 2026 | [MessageSieve](https://github.com/NianhaoYou/MessageSieve) | Keeps, shortens, or omits individual messages before they enter a recipient’s prompt while leaving the communication graph fixed. |
| [AgentDropout: Dynamic Agent Elimination for Token-Efficient and High-Performance LLM-Based Multi-Agent Collaboration](https://aclanthology.org/2025.acl-long.1170/) | Wang et al. | ACL 2025 | [AgentDropout](https://github.com/wangzx1219/AgentDropout) | Learns which agents and connections to drop in each round by optimizing a sequence of adjacency matrices. |
| [Taming "Zombie" Agents: A Markov State-Aware Framework for Resilient Multi-Agent Evolution](https://aclanthology.org/2026.acl-long.373/) | Zhang et al. | ACL 2026 | | AgentRevive puts unreliable agents on standby so they can contribute in later rounds. It prunes connections to agents that leave the team permanently. |
| [Cut the Crap: An Economical Communication Pipeline for LLM-based Multi-Agent Systems](https://proceedings.iclr.cc/paper_files/paper/2025/hash/bbc461518c59a2a8d64e70e2c38c4a0e-Abstract-Conference.html) | Zhang et al. | ICLR 2025 | [AgentPrune](https://github.com/yanweiyue/AgentPrune) | Prunes redundant links in a graph of messages exchanged within and across rounds, reducing the number of tokens agents send. |

##### Workflow graphs

These graphs encode which steps can run in parallel and which must wait for an earlier result. Nodes can represent subtasks, agents, or tools.

| Paper | Authors | Venue | Code / Data | Main contribution |
| --- | --- | --- | --- | --- |
| [Optimizing multi-agent workflows via heterogeneous graph learning](https://doi.org/10.1016/j.ipm.2026.105056) | Guan et al. | Information Processing & Management 2027 (online 2026) | | HeGFlow represents agents and tools as distinct node types, then selects nodes and refines their connections to build a workflow. |
| [Improving the Efficiency of Language Agent Teams with Adaptive Task Graphs](https://neurips.cc/virtual/2026/poster/149121) | Mieczkowski et al. | NeurIPS 2026 | [LATTE](https://github.com/emieczkowski/latte) | Lets teammates update a shared graph of subtask dependencies, assignments, and progress as they discover new work. |
| [Integrating Strengths of Different Multi-Agent Workflows via Step-Aware Hybrid Topology Planning](https://neurips.cc/virtual/2026/poster/153499) | Yu et al. | NeurIPS 2026 | [HTAS](https://github.com/rkxuan/HTAS) | Orders dependent steps sequentially and lets agents exchange ideas in parallel within each step. |
| [FlowMAS: Learning Multi-Agent Workflow Topology via Information-guided Generative Flow Network](https://neurips.cc/virtual/2026/poster/152834) | Wang et al. | NeurIPS 2026 | | Uses generative flow networks to search for agent workflow topologies that balance information contribution and communication cost. |
| [S-DAG: A Subject-Based Directed Acyclic Graph for Multi-Agent Heterogeneous Reasoning](https://ojs.aaai.org/index.php/AAAI/article/view/40180) | Dong et al. | AAAI 2026 | [S-DAG](https://github.com/WanyuGroup/AAAI2026_S-DAG) | Builds a dependency graph over the subjects in a query and assigns each subject to an LLM with matching expertise. |
| [Multi-Agent Design: Optimizing Agents with Better Prompts and Topologies](https://proceedings.iclr.cc/paper_files/paper/2026/hash/1ab4e0e8f35078109bc78d7b465d306f-Abstract-Conference.html) | Zhou et al. | ICLR 2026 | | MASS searches over agent prompts and communication topologies in three stages. |
| [Unified-MAS: Universally Generating Domain-Specific Nodes for Empowering Automatic Multi-Agent Systems](https://aclanthology.org/2026.emnlp-main.1955/) | Lin et al. | EMNLP 2026 | [Unified-MAS](https://github.com/linhh29/Unified-MAS) | Unified-MAS builds a library of domain-specific workflow nodes and uses feedback to revise the internal logic of nodes that limit team performance. |

##### Shared memory graphs

These systems link agents to past queries, responses, or shared evidence. The graph determines what each agent can retrieve and reuse.

| Paper | Authors | Venue | Code / Data | Main contribution |
| --- | --- | --- | --- | --- |
| [GraphPlanner: Graph Memory-Augmented Agentic Routing for Multi-Agent LLMs](https://proceedings.iclr.cc/paper_files/paper/2026/hash/c86ed90b14e55f2ecf838a755e404b06-Abstract-Conference.html) | Feng et al. | ICLR 2026 | [GraphPlanner](https://github.com/ulab-uiuc/GraphPlanner) | Uses a graph of previous queries, agents, and responses to choose a model and role for each step of a new workflow. |
| [EvoHyper: Evolving Hypergraph Topologies for Unified Collaboration in Multi-Agent Communication](https://aclanthology.org/2026.findings-acl.1258/) | Zhang et al. | ACL 2026 (Findings) | | Links groups of agents to shared memory through hyperedges that a controller can create, update, or merge during execution. |
| [G-Memory: Tracing Hierarchical Memory for Multi-Agent Systems](https://proceedings.neurips.cc/paper_files/paper/2025/hash/136a45cd9b841bf785625709a19c6508-Abstract-Conference.html) | Zhang et al. | NeurIPS 2025 | [G-Memory](https://github.com/bingreeky/GMemory) | Connects graphs of insights, queries, and past interactions so each agent can retrieve relevant lessons and examples of teamwork. |

### 1.2 Multi-Agent Reinforcement Learning

The focus here is learning and deploying policies in an environment with interacting agents.

#### 1.2.1 Policy Learning and Credit Assignment

| Paper | Authors | Venue | Code / Data | Main contribution |
| --- | --- | --- | --- | --- |
| [Automata-Conditioned Cooperative Multi-Agent Reinforcement Learning](https://proceedings.mlr.press/v306/yalcinkaya26a.html) | Yalcinkaya et al. | ICML 2026 | [ACC-MARL](https://github.com/rad-dfa/acc-marl) | Uses automata to represent temporal objectives and learns decentralized policies that support task assignment at test time. |
| [Multi-Agent Guided Policy Optimization](https://proceedings.iclr.cc/paper_files/paper/2026/hash/a3769fddee1b20552d2490c4ff18b136-Abstract-Conference.html) | Li et al. | ICLR 2026 | [MAGPO](https://github.com/liyheng/MAGPO) | Uses a centralized joint policy to guide exploration and aligns the resulting decentralized policies for execution. |
| [SamaDICE: Safe Multi-Agent Reinforcement Learning with Stationary Distribution Correction Estimation](https://neurips.cc/virtual/2026/poster/150278) | Bui et al. | NeurIPS 2026 | | Corrects for distribution shift when estimating safety costs in offline multi-agent reinforcement learning. |
| [Semantic-level Exploration for Multi-Agent Reinforcement Learning](https://neurips.cc/virtual/2026/poster/152298) | Yin et al. | NeurIPS 2026 | | Quantizes observation–action pairs into prototypes so agents can reuse exploration counts across similar situations. |
| [Oryx: a Scalable Sequence Model for Many-Agent Coordination in Offline MARL](https://proceedings.neurips.cc/paper_files/paper/2025/hash/efc12560842b25037c6d2d77754239f5-Abstract-Conference.html) | Formanek et al. | NeurIPS 2025 | [Oryx](https://github.com/instadeepai/og-marl#oryx-a-scalable-sequence-model-for-offline-marl) | Combines a sequence model with implicit constraint Q-learning to learn long-horizon coordination from offline trajectories. |
| [Multi-Agent Credit Assignment with Pretrained Language Models](https://proceedings.mlr.press/v258/li25e.html) | Li et al. | AISTATS 2025 | [SAMA](https://github.com/ewanlee/SAMA) | Uses a pretrained model to decompose sparse-reward tasks into subgoals for agent policies. |

#### 1.2.2 Coordination and Generalization

| Paper | Authors | Venue | Code / Data | Main contribution |
| --- | --- | --- | --- | --- |
| [Training Generalizable Collaborative Agents via Strategic Risk Aversion](https://neurips.cc/virtual/2026/oral/151686) | Qu et al. | NeurIPS 2026 | [SRPO](https://github.com/crqu/srpo) | Trains policies to account for unreliable partner behavior and tests cross-play in cooperative environments and two-model mathematical debate. |
| [ROTATE: Regret-driven Open-ended Training for Ad Hoc Teamwork](https://neurips.cc/virtual/2026/poster/150582) | Wang et al. | NeurIPS 2026 | [Code](https://github.com/carolinewang01/rotate) · [Data](https://huggingface.co/datasets/carolinewang01/rotate) | Generates teammates that expose weaknesses in the current learner and measures cooperation with previously unseen partners. |
| [LLM-Guided Communication for Cooperative Multi-Agent Reinforcement Learning](https://proceedings.mlr.press/v306/bae26c.html) | Bae et al. | ICML 2026 | [LMAC](https://github.com/SaaangJun/LMAC) | Uses an LLM to refine communication rules that help agents reconstruct the state from partial observations. |
| [Learning Efficient and Interpretable Multi-Agent Communication](https://proceedings.iclr.cc/paper_files/paper/2026/hash/31c2731c649192db52a29e34f253326f-Abstract-Conference.html) | Du et al. | ICLR 2026 | | GLC trains agents to use compact discrete messages and aligns the symbols with human concepts using language-model examples. |
| [Events as Triggers for Behavioral Diversity in Multi-Agent Reinforcement Learning](https://neurips.cc/virtual/2026/poster/153421) | Büchi et al. | NeurIPS 2026 | [Events-MARL](https://github.com/proroklab/Events-MARL) | Adapts a shared policy in response to events so agents can take on different behaviors as the task changes. |
| [CooT: Learning to Coordinate In-Context with Coordination Transformers](https://proceedings.mlr.press/v306/wang26ag.html) | Wang et al. | ICML 2026 | [CooT](https://github.com/NTURobotLearningLab/Coordination-Transformer) | Trains a transformer on diverse teammate behavior and measures how quickly it adapts from interaction history after a partner switch. |
| [Unsupervised Partner Design Enables Robust Ad-hoc Teamwork](https://proceedings.mlr.press/v306/ruhdorfer26a.html) | Ruhdorfer et al. | ICML 2026 | | Generates training partners on demand and selects those an agent can learn from, then evaluates cooperation with new partners and people. |
| [Offline Multi-agent Continual Cooperation via Skill Partition and Reuse](https://proceedings.mlr.press/v306/xiao26v.html) | Xiao et al. | ICML 2026 | [COMAD](https://github.com/yuchen2003/comad-icml26) | Builds a library of coordination skills from offline trajectories and measures transfer to later tasks and retention on earlier ones. |
| [LLM-Assisted Semantically Diverse Teammate Generation for Efficient Multi-agent Coordination](https://proceedings.mlr.press/v267/li25dq.html) | Li et al. | ICML 2025 | [SemDiv](https://github.com/lilh76/SemDiv) | Translates language descriptions of different coordination strategies into rewards for training a diverse set of teammates. |
| [Cross-environment Cooperation Enables Zero-shot Multi-agent Coordination](https://proceedings.mlr.press/v267/jha25b.html) | Jha et al. | ICML 2025 (Oral) | [CEC](https://github.com/KJha02/crossEnvCooperation) | Trains policies across procedurally generated tasks to coordinate with unfamiliar human or AI partners. |
| [Self-Play Q-Learners Can Provably Collude in the Iterated Prisoner’s Dilemma](https://proceedings.mlr.press/v267/bertrand25a.html) | Bertrand et al. | ICML 2025 | [Code](https://github.com/QB3/cooperation-prisoners-dilemma) | Proves conditions under which self-play Q-learners converge to win-stay, lose-shift in a mixed-motive game. |

#### 1.2.3 Coordination Graphs and Message Passing

The meaning of an edge depends on the learning problem. In ExpoComm, edges carry messages between agents. In TACTIC, they capture how pairs of actions affect the team’s payoff.

| Paper | Authors | Venue | Code / Data | Main contribution |
| --- | --- | --- | --- | --- |
| [L2AF: Graph-attention modulated learning automata for efficient multi-agent cooperation](https://doi.org/10.1016/j.neunet.2026.109676) | Wang et al. | Neural Networks 2027 (online 2026) | | Uses graph attention to model dependencies between agents and adjust how quickly each learning automaton updates its action probabilities. |
| [TACTIC: Task-Aware Sparse Coordination Graphs for Multi-Task Multi-agent Reinforcement Learning](https://proceedings.mlr.press/v306/peng26f.html) | Peng et al. | ICML 2026 | | Infers the task from agent trajectories and prunes pairwise connections according to how strongly they affect the joint payoff. |
| [Factored Value Functions for Graph-Based Multi-Agent Reinforcement Learning](https://proceedings.mlr.press/v306/rashwan26a.html) | Rashwan et al. | ICML 2026 | | Diffuses rewards along an influence graph, discounting them over time and distance to estimate each agent’s contribution to team value. |
| [GRDC: A Unified Graph-Driven Framework for Role Discovery and Communication in Multi-Agent Reinforcement Learning](https://ojs.aaai.org/index.php/AAAI/article/view/40185) | Gao et al. | AAAI 2026 | | Builds interaction graphs from local trajectories to discover roles and guide communication under partial observability. |
| [Exponential Topology-enabled Scalable Communication in Multi-agent Reinforcement Learning](https://proceedings.iclr.cc/paper_files/paper/2025/hash/3514dbacaebf0f38b25adfe59ed81a8a-Abstract-Conference.html) | Li et al. | ICLR 2025 | [ExpoComm](https://github.com/LXXXXR/ExpoComm) | Uses an exponential graph to spread messages across large teams in a few hops while keeping each agent’s communication sparse. |
| [Graph Diffusion for Robust Multi-Agent Coordination](https://proceedings.mlr.press/v267/zeng25f.html) | Zeng et al. | ICML 2025 | | Models which agents coordinate with a graph diffusion process and uses their neighborhood relationships to generate joint actions. |
| [Bayesian Ego-graph Inference for Networked Multi-Agent Reinforcement Learning](https://proceedings.neurips.cc/paper_files/paper/2025/hash/69e68611ec4d8c0ae4a4b2bece165f5f-Abstract-Conference.html) | Duan et al. | NeurIPS 2025 | [BayesG](https://github.com/Wei9711/BayesG) | Learns a distribution over local subgraphs so each agent can select which nearby teammates to consider when acting. |

### 1.3 Planning, Search, and Task Allocation

These methods compute compatible plans, paths, or assignments under shared constraints. For a benchmark that varies warehouse layouts and fleet sizes, see Lay2Graph-MAPD in [Benchmarks and Datasets](#31-benchmarks-and-datasets).

| Paper | Authors | Venue | Code / Data | Main contribution |
| --- | --- | --- | --- | --- |
| [EvoCF: Multi-Agent Collaboration via Agentic Memory-Driven Evolutionary Counterfactual Planning](https://proceedings.mlr.press/v306/chi26b.html) | Chi et al. | ICML 2026 | | Extracts planning constraints from alternative team plans and tests whether the same rules improve performance on new household tasks. |
| [CORAL: Towards Autonomous Multi-Agent Evolution for Open-Ended Discovery](https://proceedings.colm.cc/paper_files/paper/2026/hash/7d4d1ddc0a06af78f40e396f7d92d493-Abstract-Conference.html) | Qu et al. | COLM 2026 | [CORAL](https://github.com/Human-Agent-Society/CORAL) | Lets parallel search agents share discoveries on a single problem and compares the result with the best of several independent searches. |
| [A Lightweight Traffic Map for Efficient Anytime LaCAM*](https://ijcai.org/proceedings/2026/38) | Shen et al. | IJCAI 2026 | [LaCAM-LTM](https://github.com/bshen95/lacam-ltm) | Updates a traffic map during search to steer agents away from congested paths. |
| [Graph Attention-Guided Search for Dense Multi-Agent Pathfinding](https://ojs.aaai.org/index.php/AAAI/article/view/40192) | Jain et al. | AAAI 2026 | [LaGAT](https://github.com/proroklab/lagat) | Uses a learned graph-attention heuristic to guide search for collision-free paths in dense settings. |
| [Pairwise is Not Enough: Hypergraph Neural Networks for Multi-Agent Pathfinding](https://proceedings.iclr.cc/paper_files/paper/2026/hash/d5ae1c5167be330b90f4c0a1eed7f8f0-Abstract-Conference.html) | Jain et al. | ICLR 2026 | [HMAGAT](https://github.com/proroklab/hmagat) | Represents groups of agents with directed hyperedges to help a pathfinding policy anticipate conflicts involving several agents at once. |
| [GRIP: Latent Field-Guided Graph Policy for Budget-Constrained Multi-Agent Routing](https://ojs.aaai.org/index.php/AAAI/article/view/40191) | Hu et al. | AAAI 2026 | | Combines spatial rewards and routing costs to select targets jointly and plan feasible routes for agents with limited travel budgets. |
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

Each application section groups papers by the task the agents perform and the evidence used to evaluate it. For example, software teams produce patches or tests, robot teams coordinate motion, and clinical studies compare model judgments with expert decisions.

### 2.1 Software Engineering

Agents work on shared artifacts such as requirements, code, tests, and execution traces. For a comparison of eight development frameworks, see [Metrics and Failure Analysis](#32-metrics-and-failure-analysis).

| Paper | Authors | Venue | Code / Data | Main contribution |
| --- | --- | --- | --- | --- |
| [Co-Evolving LLM Coder and Unit Tester via Reinforcement Learning](https://proceedings.neurips.cc/paper_files/paper/2025/hash/d38653cdaa8e992549e1e9e1621610d7-Abstract-Conference.html) | Wang et al. | NeurIPS 2025 | [CURE](https://github.com/Gen-Verse/CURE) | Trains a model to write programs and unit tests from execution results, then pairs its learned tester with external coding models. |
| [Self-Evolving Multi-Agent Collaboration Networks for Software Development](https://proceedings.iclr.cc/paper_files/paper/2025/hash/39af4f2f9399122a14ccf95e2d2e7122-Abstract-Conference.html) | Hu et al. | ICLR 2025 | [rSDE-Bench](https://github.com/yuzhu-cai/rSDE-Bench) | EvoMAC uses feedback from checking generated software against requirements to revise how agents collaborate on implementation. |
| [EvoSQL: Memory-Augmented Critic-Generator Co-Evolution for Text-to-SQL](https://aclanthology.org/2026.findings-emnlp.717/) | Zhou et al. | EMNLP 2026 (Findings) | [EvoSQL](https://github.com/valleysprings/EvoSQL) | EvoSQL lets a generator and a critic revisit SQL queries using execution results and a shared record of earlier candidates. |
| [Evaluating multi-LLM pipelines for early-stage software requirements elicitation](https://link.springer.com/article/10.1007/s10664-026-10981-6) | Curto et al. | Empirical Software Engineering 2027 (online 2026) | [Replication package](https://doi.org/10.5281/zenodo.17770884) | Combines requirements proposed by several models and sends the shared list back to each model for revision. |
| [AgentConductor: Topology Evolution for Multi-Agent Competition-Level Code Generation](https://proceedings.mlr.press/v306/wang26fk.html) | Wang et al. | ICML 2026 | | Trains an orchestrator to assign coding roles and vary the density of a layered collaboration graph with problem difficulty. |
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
| [Evolving Idea Graphs with Learnable Edits-and-Commits for Multi-Agent Scientific Ideation](https://arxiv.org/abs/2605.04922) | Dong et al. | [ICLR 2027](https://openreview.net/forum?id=46DrrdpCC5) ([accepted](https://jiangwen-dong.github.io/#news)) | [EIG](https://github.com/Jiangwen-Dong/idea-graph) | Agents refine a shared graph of scientific claims. A learned controller selects which edits to make and when to turn the graph into a final proposal. |
| [EvoSci: A Bio-Inspired Multi-Agent Framework for the Evolution of Scientific Discovery](https://aclanthology.org/2026.acl-long.447/) | Xiong et al. | ACL 2026 | | EvoSci uses a knowledge graph and shared memory to help mentor, researcher and reviewer agents develop and critique successive research ideas. |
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
| [DECOR: Learning to Decompose and Collaborate in Deep Search via Multi-Agent Reinforcement Learning](https://proceedings.mlr.press/v306/chen26gp.html) | Chen et al. | ICML 2026 | | Trains a planner, an evidence filter, and an answer writer together using both role-specific feedback and a shared reward for the final answer. |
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
| [ResearchTown: Simulator of Human Research Community](https://proceedings.mlr.press/v267/yu25i.html) | Yu et al. | ICML 2025 | [ResearchTown](https://github.com/ulab-uiuc/research-town) | Simulates reading, writing, and peer review as messages between researcher agents and papers in a shared graph. |
| [TwinMarket: A Scalable Behavioral and Social Simulation for Financial Markets](https://proceedings.neurips.cc/paper_files/paper/2025/hash/5bf234ecf83cd77bc5b77a24ba9338b0-Abstract-Conference.html) | Yang et al. | NeurIPS 2025 | [TwinMarket](https://github.com/FreedomIntelligence/TwinMarket) | Simulates how interactions among investors with different beliefs produce collective market behavior. |
| [MOSAIC: Modeling Social AI for Content Dissemination and Regulation in Multi-Agent Simulations](https://aclanthology.org/2025.emnlp-main.325/) | Liu et al. | EMNLP 2025 | [MOSAIC](https://github.com/genglinliu/MOSAIC) | Models sharing and flagging on a social network to compare content moderation strategies in simulation. |
| [Implicit Behavioral Alignment of Language Agents in High-Stakes Crowd Simulations](https://aclanthology.org/2025.emnlp-main.1562/) | Wang et al. | EMNLP 2025 | [PersonaEvolve](https://github.com/HATS-ICT/PersonaEvolve) | Iteratively rewrites agent personas so that a crowd's collective behavior in an active shooter simulation matches expert expectations. |

### 2.5 Transportation and Energy Systems

Agents coordinate decisions across intersections, vehicles, or energy assets. The domain supplies explicit objectives and constraints, such as travel delays, charging limits, and user flexibility. See [Benchmarks and Datasets](#31-benchmarks-and-datasets) for MARL2Grid-TR.

| Paper | Authors | Venue | Code / Data | Main contribution |
| --- | --- | --- | --- | --- |
| [CoLLMLight: Cooperative Large Language Model Agents for Network-Wide Traffic Signal Control](https://proceedings.iclr.cc/paper_files/paper/2026/hash/6d7a9f292360193eb530d693f7941c73-Abstract-Conference.html) | Yuan et al. | ICLR 2026 | [CoLLMLight](https://github.com/zirui-yuan/CoLLMLight) | Coordinates traffic signal decisions by caching and sharing asynchronous reasoning about neighboring intersections. |
| [CONSENT: A Negotiation Framework for Leveraging User Flexibility in Vehicle-to-Building Charging under Uncertainty](https://www.ifaamas.org/Proceedings/aamas2026/pdfs/ODFH4798.pdf) | Sen et al. | AAMAS 2026 | | Negotiates charging schedules with drivers based on their flexibility in departure times and required charge. |
| [KAN-Enhanced Graph Learning for Active Voltage Control in Dynamic Power Systems](https://www.ifaamas.org/Proceedings/aamas2026/pdfs/WDUC5953.pdf) | Sun et al. | AAMAS 2026 | | Uses topology-aware multi-agent reinforcement learning to regulate voltages as distribution grids are reconfigured. |
| [MAPLE: Latent Multi-Agent Play for End-to-End Autonomous Driving](https://neurips.cc/virtual/2026/poster/156060) | Yasarla et al. | NeurIPS 2026 | | Trains a driving policy with latent rollouts in which the ego vehicle and nearby traffic agents react to one another. |
| [Role-aware Multi-agent Reinforcement Learning for Coordinated Emergency Traffic Control](https://proceedings.neurips.cc/paper_files/paper/2025/hash/cb22704ebc9bc4e0ef875d1959651012-Abstract-Conference.html) | Cheng et al. | NeurIPS 2025 | [RMTC](https://github.com/mingchenghexi/RMTC) | Assigns roles to traffic lights and vehicles to coordinate navigation and signaling around emergency traffic. |

### 2.6 Robotics and Cooperative Perception

Robot teams coordinate physical action or combine observations from different viewpoints.

#### 2.6.1 Multi-Robot Coordination

| Paper | Authors | Venue | Code / Data | Main contribution |
| --- | --- | --- | --- | --- |
| [Empowering Multi-Robot Cooperation via Sequential World Models](https://proceedings.iclr.cc/paper_files/paper/2026/hash/16415eed5a0a121bfce79924db05d3fe-Abstract-Conference.html) | Zhao et al. | ICLR 2026 | [SeqWM](https://github.com/zhaozijie2022/seqwm) | Lets each robot plan using predicted trajectories from robots earlier in the planning sequence. |
| [Latent Theory of Mind: A Decentralized Diffusion Architecture for Cooperative Manipulation](https://proceedings.mlr.press/v305/he25a.html) | He et al. | CoRL 2025 (Oral) | [LatentToM](https://github.com/StanfordMSL/LatentToM) | Uses decentralized diffusion policies to coordinate robot manipulators with or without explicit communication. |
| [Capability-Aware Shared Hypernetworks for Flexible Heterogeneous Multi-Robot Coordination](https://proceedings.mlr.press/v305/fu25a.html) | Fu et al. | CoRL 2025 | [CASH](https://github.com/GT-STAR-Lab/CASH) | Adapts a shared policy to different robot capabilities and tests generalization to unseen team compositions. |

#### 2.6.2 Cooperative Perception

See [Benchmarks and Datasets](#31-benchmarks-and-datasets) for evaluation resources covering corruptions and vehicle-to-drone sensing.

| Paper | Authors | Venue | Code / Data | Main contribution |
| --- | --- | --- | --- | --- |
| [Unsupervised Multi-agent and Single-agent Perception from Cooperative Views](https://openaccess.thecvf.com/content/CVPR2026/html/Yang_Unsupervised_Multi-agent_and_Single-agent_Perception_from_Cooperative_Views_CVPR_2026_paper.html) | Yang et al. | CVPR 2026 | | Uses shared LiDAR views as supervision for 3D object detection with individual and cooperating agents. |
| [Long-SCOPE: Fully Sparse Long-Range Cooperative 3D Perception](https://openaccess.thecvf.com/content/CVPR2026/html/Wang_Long-SCOPE_Fully_Sparse_Long-Range_Cooperative_3D_Perception_CVPR_2026_paper.html) | Wang et al. | CVPR 2026 | | Matches sparse detection queries across vehicles to improve long-range perception under localization error. |
| [TopoMA: Topology-Guided Multi-Agent Dense RGB 3D Reconstruction via Distributed Inference](https://openaccess.thecvf.com/content/CVPR2026/html/Zhang_TopoMA_Topology-Guided_Multi-Agent_Dense_RGB_3D_Reconstruction_via_Distributed_Inference_CVPR_2026_paper.html) | Zhang et al. | CVPR 2026 | | Lets each agent reconstruct a local 3D map and exchange compact topological information to align maps across viewpoints. |
| [TraF-Align: Trajectory-aware Feature Alignment for Asynchronous Multi-agent Perception](https://openaccess.thecvf.com/content/CVPR2025/html/Song_TraF-Align_Trajectory-aware_Feature_Alignment_for_Asynchronous_Multi-agent_Perception_CVPR_2025_paper.html) | Song et al. | CVPR 2025 | [TraF-Align](https://github.com/zhyingS/TraF-Align) | Predicts object feature trajectories to align delayed observations across vehicles. |

### 2.7 Clinical Reasoning

These studies examine how agents route cases to specialists, combine evidence, and reach decisions. The [survey of AI hospitals](#applications-and-evaluation) places these steps in the wider clinical workflow.

| Paper | Authors | Venue | Code / Data | Main contribution |
| --- | --- | --- | --- | --- |
| [Learning When to Collaborate: Selective Multi-Agent Medical Reasoning via Uncertainty-Aware Routing](https://neurips.cc/virtual/2026/poster/148185) | Hou et al. | NeurIPS 2026 | [Code](https://github.com/JayceonHo/SMART-Med) · [Data](https://huggingface.co/datasets/JayceonHo/MedVR-3K) | Uses uncertainty to decide whether a local model should answer a medical image question directly or consult a subset of specialist agents. |
| [MMedAgent-RL: Optimizing Multi-Agent Collaboration for Multimodal Medical Reasoning](https://proceedings.iclr.cc/paper_files/paper/2026/hash/83e25d16305255ae61e2cfb34639e177-Abstract-Conference.html) | Xia et al. | ICLR 2026 | | Trains one agent to route multimodal cases to specialists and another to integrate the specialists’ judgments. |
| [EMR: Self-Evolving Medical Multi-Agent System via Experience Mining and Reuse](https://aclanthology.org/2026.findings-aacl.188/) | Shi et al. | IJCNLP-AACL 2026 (Findings) | | EMR extracts clinical principles, diagnostic patterns and cases from earlier consultations for a planner, specialists and a summarizer to reuse. |
| [GraphDx: A Cost-Aware Knowledge-Enhanced Multi-Agent Framework for Sequential Diagnosis](https://aclanthology.org/2026.findings-acl.1092/) | Tan et al. | ACL 2026 (Findings) | [GraphDx](https://github.com/ossiver-GEL/GraphDx) | Separates language interpretation, evidence scoring, and decision-making across three agents that weigh the cost of additional diagnostic tests. |
| [Evaluation of Multi-Agent LLMs in Multidisciplinary Team Decision-Making for Challenging Cancer Cases](https://proceedings.mlr.press/v298/kim25a.html) | Kim et al. | MLHC 2025 | [Code](https://github.com/leebyounghan/eval-multi-agent-MDT) | Compares decisions from simulated multidisciplinary teams with expert consensus recorded in cancer case meetings. |

## 3. Evaluation and Reliability

### 3.1 Benchmarks and Datasets

For datasets that label faulty agents or steps in execution traces, see [Failure attribution benchmarks](#failure-attribution-benchmarks).

| Paper | Authors | Venue | Code / Data | Main contribution |
| --- | --- | --- | --- | --- |
| [CooperBench: Why coding agents cannot be your teammates yet](https://proceedings.colm.cc/paper_files/paper/2026/hash/12a986b35a1d331e84caec382b58e329-Abstract-Conference.html) | Khatua et al. | COLM 2026 | [Code](https://github.com/cooperbench/CooperBench) · [Data](https://huggingface.co/datasets/CooperBench/cooperbench-dataset) | Compares solo and cooperative coding on coupled changes to real repositories and tests whether the changes still work when merged. |
| [The Collaboration Gap: Exploration and Benchmarking of Open-World Agentic Cooperation](https://proceedings.colm.cc/paper_files/paper/2026/hash/42806406dd99e30c3796bc98b2670fa2-Abstract-Conference.html) | Davidson et al. | COLM 2026 | [Code](https://github.com/trdavidson/collaboration_gap) | Varies maze complexity and compares solo agents with same-model and mixed-model pairs to identify when cooperation hurts performance. |
| [COLLABMEM: A Diagnostic Benchmark for Collaborative Memory Operations in Multi-Agent LLM Systems](https://aclanthology.org/2026.emnlp-main.1194/) | Wu et al. | EMNLP 2026 | [COLLABMEM](https://github.com/NLPerWS/COLLABMEM) | Holds the interaction trace and target role fixed to isolate memory failures involving access, provenance, routing and updates. |
| [Collab-Overcooked: Benchmarking and Evaluating Large Language Models as Collaborative Agents](https://aclanthology.org/2025.emnlp-main.249/) | Sun et al. | EMNLP 2025 | [Code](https://github.com/YusaeMeow/Collab-Overcooked) | Measures how language agents divide cooking tasks, coordinate actions and complete recipes as task complexity increases. |
| [MARL2Grid-TR: A Multi-Agent RL Benchmark in Power Grid Operations](https://proceedings.iclr.cc/paper_files/paper/2026/hash/d9a7358e7778a9c1facbfe53cb26e459-Abstract-Conference.html) | Marchesini et al. | ICLR 2026 | | Provides a simulator for decentralized control across substations and generators, developed with transmission system operators. |
| [PAC-BENCH: Evaluating Multi-Agent Collaboration under Privacy Constraints](https://aclanthology.org/2026.findings-acl.1552/) | Park et al. | ACL 2026 (Findings) | [PAC-BENCH](https://github.com/PAC-Bench/PAC-Bench) · [Data](https://huggingface.co/datasets/PAC-Bench/PAC-Bench) | Evaluates how agents balance collaboration with limits on sharing private information. |
| [V2U4Real: A Real-world Large-scale Dataset for Vehicle-to-UAV Cooperative Perception](https://openaccess.thecvf.com/content/CVPR2026/html/Li_V2U4Real_A_Real-world_Large-scale_Dataset_for_Vehicle-to-UAV_Cooperative_Perception_CVPR_2026_paper.html) | Li et al. | CVPR 2026 | [V2U4Real](https://github.com/VjiaLi/V2U4Real) | Pairs vehicle and drone sensor data for benchmarks in cooperative 3D detection and tracking. |
| [ProtocolBench: Which LLM MultiAgent Protocol to Choose?](https://proceedings.mlr.press/v306/du26l.html) | Du et al. | ICML 2026 | [AgentProtocols](https://github.com/ulab-uiuc/AgentProtocols) | Compares agent protocols on task success, latency, messaging overhead, and resilience to failures. |
| [AgentCollabBench: Diagnosing When Good Agents Make Bad Collaborators](https://neurips.cc/virtual/2026/poster/139450) | Mazumder et al. | NeurIPS 2026 (Evaluations & Datasets) | [Code](https://github.com/aritra741/AgentCollabBench) · [Data](https://huggingface.co/datasets/AgentCollabBench/AgentCollabBench) | Uses process-level tests to detect dropped constraints, propagated errors, and context leakage across agent handoffs. |
| [Benchmarking Open-Ended Multi-Agent Coordination in Language Agents](https://neurips.cc/virtual/2026/poster/139589) | Tessera et al. | NeurIPS 2026 (Evaluations & Datasets) | [Alem](https://github.com/alem-world/alem-env) | Tests how agents divide labor, communicate, and trade in a survival environment with adjustable coordination difficulty. |
| [AgentWebBench: Benchmarking Multi-Agent Coordination in Agentic Web](https://proceedings.mlr.press/v306/zhong26n.html) | Zhong et al. | ICML 2026 | [AgentWebBench](https://github.com/cxcscmu/AgentWebBench) | Tests whether a user agent can combine answers from website-specific agents and measures how requests are distributed across sites. |
| [When Agents “Misremember” Collectively: Exploring the Mandela Effect in LLM-based Multi-Agent Systems](https://proceedings.iclr.cc/paper_files/paper/2026/hash/531230cfac80c65017ad0f85d3031edc-Abstract-Conference.html) | Xu et al. | ICLR 2026 | [ManBench](https://github.com/bluedream02/Mandela-Effect) | Varies agent roles and memory across five interaction protocols to test when teams converge on a shared false recollection. |
| [Lay2Graph-MAPD: A Modular Framework with Layout-Aware Graph Generation for Multi-agent Pickup and Delivery Problems](https://link.springer.com/chapter/10.1007/978-3-032-39395-1_30) | Knierim et al. | EUMAS 2026 | [Lay2Graph-MAPD](https://doi.org/10.5281/zenodo.21410202) | Turns warehouse layouts into routing graphs to compare task assignment and collision-free path planning across fleet sizes. |
| [SILO-BENCH: A Scalable Environment for Evaluating Distributed Coordination in Multi-Agent LLM Systems](https://aclanthology.org/2026.acl-long.1354/) | Zhang et al. | ACL 2026 | [SILO-BENCH](https://github.com/jwyjohn/acl26-silo-bench) | Distributes information across agents without assigning roles and varies team size and communication rules on 30 tasks with exact answers. |
| [MultiAgentBench: Evaluating the Collaboration and Competition of LLM agents](https://aclanthology.org/2025.acl-long.421/) | Zhu et al. | ACL 2025 | [MARBLE](https://github.com/ulab-uiuc/MARBLE) | Tests LLM teams in collaborative and competitive scenarios using task scores and coordination milestones. |
| [RCP-Bench: Benchmarking Robustness for Collaborative Perception Under Diverse Corruptions](https://openaccess.thecvf.com/content/CVPR2025/html/Du_RCP-Bench_Benchmarking_Robustness_for_Collaborative_Perception_Under_Diverse_Corruptions_CVPR_2025_paper.html) | Du et al. | CVPR 2025 | [RCP-Bench](https://github.com/LuckyDush/RCP-Bench) | Benchmarks collaborative detection under sensor failures, environmental corruptions, and temporal misalignment. |

### 3.2 Metrics and Failure Analysis

These studies measure coordination, track how uncertainty spreads, and classify recurring failures. [Failure Attribution and Repair](#34-failure-attribution-and-repair) covers how to locate and correct a specific error.

| Paper | Authors | Venue | Code / Data | Main contribution |
| --- | --- | --- | --- | --- |
| [DIANOIA: Diagnostic Decomposition and Joint Optimization for Multi-Agent Reasoning](https://aclanthology.org/2026.emnlp-main.1446/) | Yang et al. | EMNLP 2026 | [DIANOIA](https://github.com/amap-mobility-intelligence/DIANOIA4MALLM) | Separates whether a good candidate was generated, whether review recognized it and whether synthesis preserved it in the final answer. |
| [Superficial Success vs. Internal Breakdown: An Empirical Study of Generalization in Adaptive Multi-Agent Systems](https://aclanthology.org/2026.findings-acl.753/) | So et al. | ACL 2026 (Findings) | | Tests how learned collaboration structures transfer across domains and checks whether correct final answers conceal failures in role execution. |
| [Cooperative Profiles Predict Multi-Agent LLM Team Performance in AI for Science Workflows](https://proceedings.colm.cc/paper_files/paper/2026/hash/72a1ec14aed36985ffba175e0bba3fec-Abstract-Conference.html) | Kumar et al. | COLM 2026 | [Code and data](https://github.com/davidjurgens/agent-cooperation) | Tests whether cooperation in games predicts the accuracy, quality and completeness of scientific reports produced under shared budgets. |
| [Developing LLM-based multi-agent systems in software engineering: a mixed-method experience report](https://link.springer.com/article/10.1007/s10664-026-10955-8) | De Oliveira et al. | Empirical Software Engineering 2027 (online 2026) | [Replication package](https://github.com/MDEGroup/LLMs-based-MAS-ReplicationPackage) | Compares eight frameworks for building software engineering agents and measures differences in recommendation quality, token use, and execution time. |
| [Emergent Coordination in Multi-Agent Language Models](https://proceedings.iclr.cc/paper_files/paper/2026/hash/c464fc4516aca4e68f2a14e67c6f0402-Abstract-Conference.html) | Riedl | ICLR 2026 | [Code](https://github.com/riedlc/AI-GBS) | Uses an information-theoretic measure to distinguish correlated behavior from complementary decisions in a group guessing game. |
| [When KV Cache Reuse Fails in Multi-Agent Systems: Cross-Candidate Interaction is Crucial for LLM Judges](https://aclanthology.org/2026.acl-long.327/) | Liang et al. | ACL 2026 | [Code](https://github.com/dbsxfz/kv_reuse_fails) | Measures how often reusing cached states changes a judge’s choice among candidate answers even when overall task accuracy stays stable. |
| [PropUQ-MAS: Propagation-Aware Uncertainty Quantification for LLM Multi-Agent Systems](https://aclanthology.org/2026.emnlp-main.891/) | Liu et al. | EMNLP 2026 | [PropUQ-MAS](https://github.com/yaokunliu/PropUQ-MAS) | Estimates the reliability of each step from an agent’s own uncertainty and the uncertainty it inherits through incoming messages. |
| [Counterfactual Effect Decomposition in Multi-Agent Sequential Decision Making](https://proceedings.mlr.press/v267/triantafyllou25a.html) | Triantafyllou et al. | ICML 2025 | [Code](https://github.com/stelios30/cf-effect-decomposition) | Decomposes the effect of changing one action into effects transmitted through later agent decisions and through changes in the environment. |
| [GEMMAS: Graph-based Evaluation Metrics for Multi Agent Systems](https://aclanthology.org/2025.emnlp-industry.106/) | Lee et al. | EMNLP 2025 (Industry) | | Measures the diversity of messages and the fraction of redundant reasoning paths in a directed graph of agent interactions. |
| [GUARDIAN: Safeguarding LLM Multi-Agent Collaborations with Temporal Graph Modeling](https://proceedings.neurips.cc/paper_files/paper/2025/hash/0bc795afae289ed465a65a3b4b1f4eb7-Abstract-Conference.html) | Zhou et al. | NeurIPS 2025 | [GUARDIAN](https://github.com/JialongZhou666/GUARDIAN) | Models exchanges as a temporal graph and flags anomalous agents and messages by reconstructing node attributes and connections. |
| [Why Do Multi-Agent LLM Systems Fail?](https://proceedings.neurips.cc/paper_files/paper/2025/hash/b1041e52d3be19f0a9bc491657488e4a-Abstract-Datasets_and_Benchmarks_Track.html) | Cemri et al. | NeurIPS 2025 (Datasets and Benchmarks) | [MAST](https://github.com/multi-agent-systems-failure-taxonomy/MAST) | Identifies 14 failure modes in LLM teams and releases annotated execution traces. |
| [On the Resilience of LLM-Based Multi-Agent Collaboration with Faulty Agents](https://proceedings.mlr.press/v267/huang25ay.html) | Huang et al. | ICML 2025 | [MAS-Resilience](https://github.com/CUHK-ARISE/MAS-Resilience) | Compares how team structures tolerate faulty agents and tests review mechanisms that correct their outputs. |
| [Empirical Study on Robustness and Resilience in Cooperative Multi-Agent Reinforcement Learning](https://proceedings.neurips.cc/paper_files/paper/2025/hash/3e8d9bf1dd1eb9d3d9d500fb3543c87b-Abstract-Conference.html) | Li et al. | NeurIPS 2025 | [Benchmark code](https://github.com/BUAA-TrustworthyMARL/adv_marl_benchmark) | Studies how disturbances and training choices affect the stability and recovery of cooperative policies. |

### 3.3 When Communication Helps

A teammate can change an answer without improving it. These studies separate influence on the recipient from gains in team accuracy and savings in computation.

| Question | Papers to compare | What to check |
| --- | --- | --- |
| Did a teammate influence the answer? | CAIR and Beyond Correctness | CAIR changes one agent’s output and tracks the workflow. Beyond Correctness measures whether a revision after peer feedback moves closer to the solution. |
| Did the team use a correct suggestion? | When Debate Helps and Precise but Uncoupled | Check whether anyone proposed the right answer, whether a reviewer noticed the error, and whether the team adopted a correction. |
| Did joint training help beyond the workflow itself? | When Does Multi-Agent RL Improve LLM Workflows? and [CoMAS](#agent-policies) | Compare policies under the same deployment protocol. Check whether the baseline is a single response or a solo-trained model filling every team role. |
| Did exchanging messages beat independent attempts? | Debate or Vote and Multi-Agent Teams Hold Experts Back | Compare the team with a vote over independent answers and with its strongest member. Report how much computation each used. |
| Did training improve the use of peer feedback? | When Debate Messages Help or Hurt and [Teaching Models to Balance Resisting and Accepting Persuasion](#agent-policies) | Compare learning curves with a solo control. Separately test whether the final model accepts useful corrections and resists misleading advice. |
| Did the choice of messages matter? | [MessageSieve](#pruning-and-reliability) and Rethinking the Evaluation of Efficiency Methods | Compare filtering individual messages with changing the graph. Check the starting topology and include random pruning at the same rate. |

| Paper | Authors | Venue | Code / Data | Main contribution |
| --- | --- | --- | --- | --- |
| [When Does Multi-Agent RL Improve LLM Workflows? Workflow, Scale, and Policy-Sharing Tradeoffs](https://arxiv.org/abs/2605.24202v3) | Zeng et al. | ICLR 2027 ([accepted](https://huazhengwang.github.io/)) | [Code](https://github.com/XHMY/marl-llm-workflows) | Compares jointly trained workflows with a solo-trained model deployed in every role and shows how the apparent benefit changes with the workflow and parameter sharing. |
| [When Debate Messages Help or Hurt: Diagnosing Communication in Self-Distillation](https://aclanthology.org/2026.findings-emnlp.873/) | Yao and Tan | EMNLP 2026 (Findings) | [Code](https://github.com/THEKUNzz/multi-agent-may-hurt) | Tracks debate and solo training over successive rounds, then replaces peer messages at inference to separate message dependence from learning gains. |
| [Aligned but Not Partner-Specific: How Multimodal LLM Agents Succeed in Reference Games Without Forming Conceptual Pacts](https://aclanthology.org/2026.emnlp-main.1978/) | Wang et al. | EMNLP 2026 | | Compares real and matched pseudo-pairs in visual reference games to test whether shared wording depends on a particular partner. |
| [Beyond Correctness: Distance-Based Social Dynamics of Multi-Agent Debate](https://proceedings.mlr.press/v306/ha26a.html) | Ha and Mitchell | ICML 2026 | [socialLLM](https://github.com/nokpil/socialLLM) | Varies the peer answers shown to an agent and measures how far its revised grid moves toward the correct solution, including revisions that remain wrong. |
| [Emergence of Biased Consensus in Multi-Agent LLM Debates](https://proceedings.mlr.press/v306/okawa26a.html) | Okawa | ICML 2026 | [Code](https://github.com/phys-ai/llm-biased-consensus) | Varies sampling noise and conformity in debate to test when a small initial bias grows into a shared preference. |
| [A Diagnostic Study of Multi-Agent LLMs for Real-World Debates](https://proceedings.mlr.press/v306/pitre26a.html) | Pitre et al. | ICML 2026 | | Measures engagement, responsiveness, and influence during debate alongside final outcomes. |
| [Precise but Uncoupled: Reviewer Precision Does Not Guarantee Critique Uptake in Multi-Agent Math Reasoning](https://neurips.cc/virtual/2026/poster/152264) | Yang et al. | NeurIPS 2026 | [Code](https://github.com/ChihHsuan-Yang/NeurIPS26_Precise-but-Uncoupled) · [Data](https://huggingface.co/datasets/AgentsSci/NeurIPS26_Precise-but-Uncoupled) | Tracks three stages of mathematical review separately, from detecting an error to revising the answer and reaching a correct solution. |
| [When Debate Helps: Proposal Supply and Verification-Aware Readout in Multi-Agent Reasoning](https://neurips.cc/virtual/2026/poster/154779) | Zhao et al. | NeurIPS 2026 | [Code](https://github.com/Wang-ML-Lab/when-debate-helps) | Tests whether debate gains come from generating more correct minority proposals or from selecting those proposals over a majority answer. |
| [Systematic Failures in Collective Reasoning under Distributed Information in Multi-Agent LLMs](https://proceedings.mlr.press/v306/li26ej.html) | Li et al. | ICML 2026 | [HiddenBench](https://github.com/Yassellee/HiddenBench_ICML) | Distributes clues across team members in 65 tasks to test whether agents recognize gaps in their own information and pool the evidence. |
| [Multi-Agent Teams Hold Experts Back](https://proceedings.mlr.press/v306/pappu26a.html) | Pappu et al. | ICML 2026 | [Code](https://github.com/apappu97/multi-agent-teams-hold-experts-back) | Finds that self-organizing LLM teams can underperform their strongest member when consensus dilutes expert judgments. |
| [The Ringelmann Effect in Multi-Agent LLM Systems: A Scaling Law for Effective Team Size](https://neurips.cc/virtual/2026/poster/154852) | Bertalanič and Fortuna | NeurIPS 2026 | | Proposes and tests a scaling law for the effective team size of LLM agents whose answers are correlated. |
| [Rethinking the Evaluation of Efficiency Methods for Multi-Agent Systems](https://aclanthology.org/2026.emnlp-main.798/) | Zhang et al. | EMNLP 2026 | [Code](https://github.com/chili-lab/rethinking-mas-efficiency-eval) | Compares pruning methods with single agents and random pruning under a common runtime, showing how results depend on the starting graph. |
| [Youdunit: Single-Call Counterfactual Necessity in Multi-Agent LLM Systems](https://neurips.cc/virtual/2026/poster/151652) | Li et al. | NeurIPS 2026 | [Youdunit](https://github.com/marissazli/youdunit-tape) | Replaces one agent call and replays the remaining calls with recorded randomness to test whether that communication was necessary for a harmful outcome. |
| [The Collaboration Tax: How Much LLM Multi-Agent Systems Pay to Coordinate](https://aclanthology.org/2026.emnlp-main.2031/) | Sun et al. | EMNLP 2026 | [Code](https://github.com/Weixiang-Sun/collaboration-tax) | Compares a single solver with a pair that must combine private information on 32 tasks and traces where the pair loses accuracy. |
| [CAIR: Counterfactual-based Agent Influence Ranker for Agentic AI Workflows](https://aclanthology.org/2025.emnlp-main.958/) | Giloni et al. | EMNLP 2025 | [CAIR](https://github.com/FujitsuResearch/CAIR) | Changes individual agent outputs and ranks agents by the resulting changes in the execution path and final response. |
| [Debate or Vote: Which Yields Better Decisions in Multi-Agent Large Language Models?](https://proceedings.neurips.cc/paper_files/paper/2025/hash/934252acd87f254d5d4672fbde283bd2-Abstract-Conference.html) | Choi et al. | NeurIPS 2025 | [Debate or Vote](https://github.com/deeplearning-wisc/debate-or-vote) | Finds that majority voting accounts for most measured gains attributed to debate across seven NLP benchmarks. |

### 3.4 Failure Attribution and Repair

Finding a suspicious step and showing that changing it repairs the run are separate tests. Who&When scores agreement with labeled errors. DoVer measures what happens after a proposed fix.

#### Failure attribution benchmarks

| Paper | Authors | Venue | Code / Data | Main contribution |
| --- | --- | --- | --- | --- |
| [Aegis: Automated Error Generation and Attribution for Multi-Agent Systems](https://proceedings.iclr.cc/paper_files/paper/2026/hash/56e8943ecd44b67bbea2702b9117b858-Abstract-Conference.html) | Kong et al. | ICLR 2026 | [Code](https://github.com/kfq20/AEGIS) · [Data](https://huggingface.co/datasets/Fancylalala/AEGIS) | Injects context-dependent errors into successful runs to create paired traces with labels for the faulty agent and error type. |
| [Seeing the Whole Elephant: A Benchmark for Failure Attribution in LLM-based Multi-Agent Systems](https://aclanthology.org/2026.acl-long.912/) | Chen et al. | ACL 2026 | [Code](https://github.com/TraceElephant/TraceElephant) · [Data](https://huggingface.co/datasets/TraceElephant/TraceElephant) | TraceElephant compares how well debuggers locate failures when given only agent outputs, full execution traces, or access to the running environment. |
| [Who&When Pro: Can LLMs Really Attribute Failures in AI Agents?](https://neurips.cc/virtual/2026/poster/139035) | Liu et al. | NeurIPS 2026 (Evaluations & Datasets) | [Code](https://github.com/ag2ai/whowhen_pro) · [Data](https://huggingface.co/datasets/Leoxx/whowhen_pro) | Replays a successful execution up to a chosen step, then injects a fault to benchmark attribution across three modalities. |
| [Which Agent Causes Task Failures and When? On Automated Failure Attribution of LLM Multi-Agent Systems](https://proceedings.mlr.press/v267/zhang25cq.html) | Zhang et al. | ICML 2025 | [Code](https://github.com/mingyin1/Agents_Failure_Attribution) · [Data](https://huggingface.co/datasets/Kevin355/Who_and_When) | Introduces Who&When and scores whether a debugger identifies the responsible agent and the decisive step in a failed run. |

#### Diagnosis and intervention

| Paper | Authors | Venue | Code / Data | Main contribution |
| --- | --- | --- | --- | --- |
| [Finding Where the Buck Stops: An Automated Failure Attribution-Based Reflection Framework for Multi-Agent Collaboration](https://aclanthology.org/2026.emnlp-main.335/) | Wang et al. | EMNLP 2026 | | Identifies the agent and step implicated in a failure, proposes a corrected action and directs feedback to that agent for the next attempt. |
| [Who Broke the System? Failure Localization in LLM-Based Multi-Agent Systems](https://proceedings.colm.cc/paper_files/paper/2026/hash/8d56025524c9f756689ddfd88a995642-Abstract-Conference.html) | Xia et al. | COLM 2026 | | Combines judgments about the responsible agent and the earliest decisive error, then evaluates both predictions on failure traces. |
| [DCFA: Dual-view Causal-inspired Attribution for Failure Reasoning in LLM-based Multi-agent Systems](https://aclanthology.org/2026.emnlp-main.1887/) | Wang et al. | EMNLP 2026 | [DCFA](https://github.com/wzhSteve/DCFA) | Builds a dependency graph from interaction logs and checks candidate errors against nearby steps to locate the earliest decisive mistake. |
| [VerifyMAS: Hypothesis Verification for Failure Attribution in LLM-based Multi-Agent Systems](https://neurips.cc/virtual/2026/poster/149921) | Qiao et al. | NeurIPS 2026 | [Code](https://github.com/mala-lab/VerifyMAS) · [Data](https://huggingface.co/datasets/hezheqiao/VerifyMAS-SFT) | Checks hypotheses about error types against the full trajectory before identifying the responsible agent. |
| [Towards Self-Improving Error Diagnosis in Multi-Agent Systems](https://aclanthology.org/2026.findings-acl.98/) | Li et al. | ACL 2026 (Findings) | | ErrorProbe tests hypotheses about which agent and step caused a failure. It adds a pattern to memory only after checking it through execution. |
| [CORRECT: COndensed eRror RECognition via knowledge Transfer in multi-agent systems](https://proceedings.mlr.press/v306/yu26x.html) | Yu et al. | ICML 2026 | [Code](https://github.com/UIUC-MLSys/CORRECT) · [Data](https://huggingface.co/datasets/yifanyu/CORRECT-Error) | Caches recurring error patterns from previous runs and reuses them to locate faults in new interactions. |
| [AgentForesight: Online Auditing for Early Failure Prediction in Multi-Agent Systems](https://neurips.cc/virtual/2026/poster/151949) | Zhang et al. | NeurIPS 2026 | [AgentForesight](https://github.com/ZBox1005/AgentForesight) | Trains an auditor to identify decisive errors from partial execution traces while a team is still working. |
| [Stop Wasting Your Tokens: Towards Efficient Runtime Multi-Agent Systems](https://proceedings.iclr.cc/paper_files/paper/2026/hash/b86a195e70f27017c514fa0e5f80595f-Abstract-Conference.html) | Lin et al. | ICLR 2026 | [SupervisorAgent](https://github.com/LINs-lab/SupervisorAgent) | Uses a context filter to decide when a supervisor should step in to correct errors or redirect inefficient actions during execution. |
| [DoVer: Intervention-Driven Auto Debugging for LLM Multi-Agent Systems](https://proceedings.iclr.cc/paper_files/paper/2026/hash/2f5fdce256ff0d7fb774da76e5e63209-Abstract-Conference.html) | Ma et al. | ICLR 2026 | | Tests proposed fixes by editing messages or plans, replaying the rest of the run, and measuring whether the team recovers. |

### 3.5 Evaluation with Unfamiliar Teammates

A team can solve new tasks while still relying on conventions learned with its original partners. In **cross-play**, agents are paired with different partners to test how well they work together. Report whether they can adapt during evaluation and how much feedback or training they receive.

| Paper | Authors | Venue | Code / Data | Main contribution |
| --- | --- | --- | --- | --- |
| [Zero-Shot Coordination among LLM Agents](https://neurips.cc/virtual/2026/poster/149227) | Hayler et al. | NeurIPS 2026 | [Code](https://github.com/ahayler/zsc-llm-agents) | Tests independently developed agents in simple games to isolate failures in understanding the task and reasoning about a partner’s beliefs. |
| [Role-Specific Strengths and Alignment in LLM Cross-Play and Self-Play](https://aclanthology.org/2026.lmplayschool-1.4/) | Naszadi and Monz | LM Playschool 2026 (Workshop) | | Pairs three models in different roles across nine dialogue games and compares each model’s performance with itself and with different partners. |
| [LLM-Coordination: Evaluating and Analyzing Multi-agent Coordination Abilities in Large Language Models](https://aclanthology.org/2025.findings-naacl.448/) | Agashe et al. | NAACL 2025 (Findings) | [Code](https://github.com/UCSB-AI/llm_coordination) | Pairs agents with unfamiliar partners in four games and tests their understanding of the environment, partner beliefs and joint plans. |

Compare [MAPoRL2 and TeamTR](#agent-policies) on task transfer and calibrated teammate replacement. [ROTATE, strategic risk aversion and CooT](#122-coordination-and-generalization) study training for unfamiliar partners and recovery after a switch. Check whether a study scores both agents or just one, and whether partners saw each other before the first scored interaction.

## Contributing

[Suggest a paper](https://github.com/Jiangwen-Dong/Awesome-Multiagent-Systems/issues/new?template=suggest-paper.yml) or [edit the README](https://github.com/Jiangwen-Dong/Awesome-Multiagent-Systems/edit/main/README.md) to open a pull request.

Include the paper title in the issue or pull request title. Provide the official paper link, venue, year, and track if applicable. For an accepted paper awaiting proceedings, include the manuscript and a public announcement that names the paper and venue. Choose the most specific [section](#framework) that fits the main contribution. Briefly explain how the agents interact and what evidence supports the contribution. Link to code or data released by the authors when available.

README layout inspired by [Awesome-Knowledge-Fusion](https://github.com/duguodong7/Awesome-Knowledge-Fusion).

## License

The original catalogue text and organization are licensed under [Creative Commons Attribution 4.0 International](LICENSE). See the linked sources for the terms covering individual papers, code, and datasets.
