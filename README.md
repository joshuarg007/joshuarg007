# Joshua R. Gutierrez

Full stack engineer working across Python, FastAPI, TypeScript, React, PostgreSQL, and AWS. I have been building professionally since 2013, starting in Laravel and PHP and working mostly in Python and React now.

My work falls into four areas: production SaaS, machine learning research, technical SEO, and games.

Based in New Mexico, at [Axion Deep Labs](https://github.com/Axion-Deep-Labs).

[Portfolio](https://joshuarg007.github.io/portfolio/) · [Research profile (ORCID)](https://orcid.org/0009-0008-2595-9484) · [LinkedIn](https://linkedin.com/in/joshua-gutierrez-b198117a) · [Longer bio](https://www.axiondeepdigital.com/team/joshua-gutierrez)

**Jump to:** [Highlights](#highlights) · [Products](#products) · [AI and machine learning](#ai-and-machine-learning) · [SEO and web research](#seo-and-web-research) · [Games](#games) · [Open source and tools](#open-source-and-tools) · [Stack](#stack) · [Education](#education)

---

## Highlights

| Project | What it is | Status |
| --- | --- | --- |
| [Poker Decision Support](https://github.com/joshuarg007/csc510-poker-decision-support) | Explainable AI that analyzes Texas Hold'em decisions and shows its reasoning | Public, in active development |
| [PERSIST](https://github.com/Axion-Deep-Labs/persist-topological-forgetting) | Does loss landscape topology predict how neural networks forget? | Preprint in preparation |
| [EMERGE](https://github.com/Axion-Deep-Labs/emerge-icl) | When does in-context learning emerge in transformers? | Pilot complete |
| [rendergap](https://github.com/Axion-Deep-Labs/rendergap) | Shows what AI crawlers miss on JavaScript-heavy pages | Public |
| [DeepAudit](https://www.axiondeepdigital.com/free-seo-audit) | Free SEO audit that renders pages in a real browser | Live |
| [Made4Founders](https://made4founders.com) | Command center for people running small companies | Live |
| [Site2CRM](https://site2crm.io) | Website lead capture, AI lead scoring, and CRM sync | Live |
| [Glyphstorm: Hero Survival](https://glyphstormgame.com) | Survival roguelite for Android | [On Google Play](https://play.google.com/store/apps/details?id=com.axiondeeplabs.glyphstorm) |

---

## Products

**[Made4Founders](https://made4founders.com)**
A command center for people running small companies. Task and deadline tracking, document management, an encrypted credential vault, cap table and investor updates, and social publishing that adapts one post across platforms.
`FastAPI` `React` `TypeScript` `PostgreSQL` `Docker`

**[Site2CRM](https://site2crm.io)**
Captures leads from website forms and chat, scores them with AI, and syncs them to a CRM. The [WordPress plugin](https://wordpress.org/plugins/site2crm-ai-lead-operations/) works alongside WPForms, Gravity Forms, Elementor Forms, and Contact Form 7, so sites keep the forms they already have.
`FastAPI` `React` `PostgreSQL` `PHP`

**[DeepAudit](https://www.axiondeepdigital.com/free-seo-audit)**
A free technical SEO audit that runs 60+ checks against a real browser render rather than raw HTML, so content built by JavaScript is measured too.
`Puppeteer` `Chromium` `AWS Lambda` `Next.js`

**Vesper**
A security testing platform for authorized environments, pairing AI agents with established scanning tools and mandatory scope enforcement. In beta, private repository.
`Python` `FastAPI` `PostgreSQL` `PyQt6`

---

## AI and machine learning

### Applied AI

**[Explainable Texas Hold'em Decision Support](https://github.com/joshuarg007/csc510-poker-decision-support)**
A desktop app that analyzes no-limit hold'em decisions and explains how it reached each conclusion. It runs fully offline, uses practice chips only, and calls no external AI service.

- **Opponent modeling:** Gaussian Naive Bayes classifies playing style, with uncertainty shrinkage when few hands have been seen
- **Range estimation:** Bayesian inference over all 1,326 starting hand combinations, updated with every action
- **Equity:** seeded Monte Carlo simulation, checked against exhaustive enumeration
- **Decisions:** bounded expectimax search over chip expected value
- **Explanations:** a forward-chaining rule engine that records the proof behind each derived conclusion

The analysis sees only what the player could see, and a test confirms that changing hidden cards leaves the output identical. A browser-based trainer with graded feedback and progress tracking is in active development.
`Python` `NumPy` `scikit-learn`

**[JudgeStack](https://github.com/joshuarg007/judgestack)**
An agent that answers Magic: The Gathering rules questions by reconstructing the chain of authority behind the answer: current card wording, the applicable rule, dated rulings, and format announcements. Built for the DEV x Sanity Challenge.
`TypeScript` `Sanity` `GROQ` `Ollama`

### Research

Neural network research with open code. Cluster compute runs on the NMSU Discovery HPC.

**[PERSIST](https://github.com/Axion-Deep-Labs/persist-topological-forgetting)** asks whether the topology of a loss landscape predicts how well a model resists catastrophic forgetting. It computes persistent homology over loss landscape slices and tests whether those features predict forgetting, and how much a mitigation such as EWC will help.

- **Scope:** 57 configurations, 19 architectures from 0.3M to 44.7M parameters, across CIFAR-100, CUB-200-2011, and NWPU-RESISC45, plus a scale validation on ImageNet-100
- **Strongest result:** H0, the count of connected components, tracks how much a model benefits from EWC on two of three datasets (rho = 0.76 on CIFAR-100 and 0.86 on RESISC-45)
- **At scale:** across eight ImageNet-100 models, H1 becomes the dominant signal instead
- **What did not hold:** topology is not a universal predictor of forgetting. It added nothing on RESISC-45, and the CUB-200 effect does not survive multiple comparison correction

A follow-on study applies the same framework to grokking. Its pilot did not support the primary endpoint, though several secondary measures did show a signal, and a larger replication is designed with the endpoints frozen.
`PyTorch` `Ripser` `SLURM` `SciPy`

**[EMERGE](https://github.com/Axion-Deep-Labs/emerge-icl)** asks when in-context learning emerges in transformers trained from scratch, and how the task diversity that triggers it scales with model capacity. The setting is noisy linear regression, which has exact baselines on both sides: ridge regression for genuine in-context learning, and dMMSE for memorization. All data is synthetic and seeded.

The plan was committed before any training, with every amendment logged. The 28-cell pilot is complete. It exposed a weakness in the original measure, so the current phase validates a replacement before the main study begins.
`PyTorch` `SLURM` `NumPy`

**Early stage programs**

| Program | Question |
| --- | --- |
| [SDI](https://github.com/Axion-Deep-Labs/structural-divergence-index) | Can structural changes in a model's weights predict fine-tuning regressions without running benchmarks? |
| [GENESIS](https://github.com/Axion-Deep-Labs/genesis-capacity-scaling) | Does network memorization capacity scale with boundary parameters rather than total parameters? |
| [PHI](https://github.com/Axion-Deep-Labs/phi-integrated-information) | How does integrated information vary across neural network architecture families? |
| [DRIFT](https://github.com/Axion-Deep-Labs/drift-quantum-degradation) | How do operator ordering and gate diversity affect quantum circuit stability under iteration? |

---

## SEO and web research

### Tools

**[rendergap](https://github.com/Axion-Deep-Labs/rendergap)**
A command line tool and GitHub Action that compares what a crawler receives, what a browser receives, and what appears only after rendering. It separates problems caused by JavaScript from problems caused by the server treating crawlers differently.
`Node.js` `Puppeteer`

**SEO Workbench**
A local-first command center for running SEO across many sites. It syncs Search Console, Analytics 4, and PageSpeed data, flags problems automatically, and turns them into a prioritized queue. Private repository.
`Python`

### Published studies

Sole author. Published on SSRN or on the Axion Deep Digital [research page](https://www.axiondeepdigital.com/research).

| Study | Sample | Key finding |
| --- | --- | --- |
| **The State of AI-Readiness on Business Websites** ([paper](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=7057078), [study](https://www.axiondeepdigital.com/research/ai-readiness-business-websites-2026), [data](https://github.com/Axion-Deep-Labs/ai-readiness-2026), [preregistration](https://doi.org/10.17605/OSF.IO/2Q5ER)) | 1,629 sites | Only 5% block AI crawlers, yet 40% score exactly 2 out of 10 for readiness |
| **AI Crawler Visibility and JavaScript Rendering Gaps** ([paper](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=6915818), [study](https://www.axiondeepdigital.com/research/ai-visibility-study), [data](https://www.axiondeepdigital.com/research/ai-visibility-2026/dataset.csv)) | 368 sites | One in four hides an answer-critical element from crawlers that do not render JavaScript |
| **State of CPA Websites 2026** ([study](https://www.axiondeepdigital.com/research/state-of-cpa-websites-2026)) | 556 sites | 94.2% publish no structured data naming a person |
| **State of Small Business Websites 2026** ([paper](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=6719299), [study](https://www.axiondeepdigital.com/research/state-of-small-business-websites-2026)) | 292 sites | 185 of the 191 scored sites (96.9%) missed at least one mobile performance threshold |

**In progress**

- **Entity Evidence Framework:** measures how completely and consistently a small firm represents itself as a machine-readable entity, with the extraction validated against human annotation.
- **[AI Crawler Diff](https://github.com/Axion-Deep-Labs/ai-crawler-diff):** a draft protocol for testing whether sites serve different content to AI crawlers, Googlebot, and ordinary browsers.

### Client work

Technical SEO, local SEO, and site rebuilds through [Axion Deep Digital](https://www.axiondeepdigital.com).

**[Case study: Iron Horse Welding](https://www.axiondeepdigital.com/case-studies/iron-horse-welding)**, Albuquerque. Traced a months-long "SSL error" to a carrier security filter that was blocking the site, got the block lifted, and rebuilt the site. PageSpeed went from 52 to 86 on mobile and from 68 to 89 on desktop.

---

## Games

**[Glyphstorm: Hero Survival](https://glyphstormgame.com)**
A survival roguelite, free on [Google Play](https://play.google.com/store/apps/details?id=com.axiondeeplabs.glyphstorm). Draft a build across 25 rounds, duel a rival hero every fifth round, and climb five Ascension tiers. Underneath is a reusable shell that handles economy, progression, and rewards, with the boundary between shell and game enforced by the compiler.
`Unity` `C#`

**Runemaul: Legacy of the Duke**
A hero-based tower defense game where players shape the enemy's path. Private repository.
`C#`

---

## Open source and tools

| Project | Description | Built with |
| --- | --- | --- |
| [QUANTA](https://github.com/joshuarg007/quanta) | Quantum computing education platform with a visual circuit builder, Bloch sphere visualization, and a 17-lesson curriculum | FastAPI, Qiskit, React |
| [Forma](https://github.com/joshuarg007/forma) | Full stack React app platform pairing a visual builder with a schema-driven backend | FastAPI, SQLAlchemy, Next.js |
| [Parsonic](https://github.com/joshuarg007/parsonic) | Visual web scraper that detects fields using a local language model | Python, Ollama |
| [Cortex](https://github.com/joshuarg007/cortex) | Persistent memory for Claude Code with semantic search and an MCP server | Python |
| [Continuous](https://github.com/joshuarg007/continuous) | Semantic memory system for Claude | Python, FAISS |
| [Quantum Gallery](https://github.com/joshuarg007/jrg_arc) | Framework for interactive, AI-driven 3D scenes | TypeScript, React Three Fiber |
| [Axion Deep Labs site](https://github.com/joshuarg007/axiondeep) | Company website | TypeScript, React |
| [Las Cruces Cleaning site](https://github.com/joshuarg007/lascrucescleaning) | Static business site on AWS Amplify | Next.js, TypeScript |

<details>
<summary><strong>Earlier and academic work</strong></summary>

<br>

- **Neural networks:** [HandmadeANN](https://github.com/joshuarg007/HandmadeANN), a shallow network written by hand in NumPy
- **Computer graphics:** [Painter's algorithm](https://github.com/joshuarg007/PaintersAlgorithm), [recursive sphere](https://github.com/joshuarg007/RecursiveSphere), and [rotating cube](https://github.com/joshuarg007/rotating_cube) in WebGL, plus a [colored cube](https://github.com/joshuarg007/ColoredCube) and [Sierpinski gasket](https://github.com/joshuarg007/SierpinskiGasket) in Python
- **Android, Kotlin:** [chores organizer](https://github.com/joshuarg007/CleanItUp_ChoresOrganizer2), [photo gallery](https://github.com/joshuarg007/PhotoGallery_AndroidKotlin), [unit converter](https://github.com/joshuarg007/UnitConverterApp), and [to-do list with SQLite](https://github.com/joshuarg007/AndroidKotlinToDoList_CSC475_Module3)
- **Java:** [linked list](https://github.com/joshuarg007/MyLinkedList), [generic bag](https://github.com/joshuarg007/Bag), [postfix calculator](https://github.com/joshuarg007/PostfixCalculator), [student sorting](https://github.com/joshuarg007/Students), and a [Swing banking app](https://github.com/joshuarg007/Bank-Balance-App)
- **C++:** [threaded counting](https://github.com/joshuarg007/threaded-counting), [dynamic memory](https://github.com/joshuarg007/DynamicMemoryManager), and [text file processing](https://github.com/joshuarg007/TextFileProcessor)
- **PHP:** [NutshellCRM lead form](https://github.com/joshuarg007/NutshellCRM-lead-generator-with-form), from 2018

</details>

---

## Stack

| Area | Tools |
| --- | --- |
| Languages | Python, TypeScript, JavaScript, SQL, C#, Kotlin, PHP |
| Backend | FastAPI, SQLAlchemy, Alembic, Node.js, REST APIs |
| Frontend | React, Next.js, Vite, Tailwind CSS, Three.js |
| Data | PostgreSQL, SQLite, Redis |
| Machine learning | PyTorch, scikit-learn, persistent homology, continual learning, Bayesian inference, Monte Carlo methods |
| SEO | Core Web Vitals, structured data, JavaScript rendering, AI crawler visibility, Search Console, GA4 |
| Infrastructure | Docker, AWS (Lambda, S3, SES, SNS, Route 53, Amplify), Nginx, GitHub Actions, SLURM |
| Security | JWT, OAuth 2.0, AES-256 at rest, SSRF-safe fetching, webhook signature verification |
| Games | Unity |

---

## Education

- **MS, Artificial Intelligence and Data Science**, CSU Global. Expected December 2026.
- **BS, Computer Science**, Colorado State University. Completed May 2025.

---

## Contact

[LinkedIn](https://linkedin.com/in/joshua-gutierrez-b198117a) · [ORCID](https://orcid.org/0009-0008-2595-9484) · [CoderLegion](https://coderlegion.com/user/Joshua+R.+Gutierrez)
