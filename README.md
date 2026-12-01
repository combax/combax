<h1 align="center">Kharanshu Naghera</h1>

<p align="center">Machine learning engineer, Toronto. Risk and fraud models at RBC. The nine badges on the card are measured results; the index below has one entry per project and shows the badge it earned. Two pull requests merged into open-thought/reasoning-gym are under Open source contributions.</p>

<p align="center">
  <img src="assets/trainer-card.svg" width="760" alt="A trainer card: name, id, class, city, repo count, two merged upstream pull requests, start date, and nine badges named silence, ground, cite, sold, serve, balance, brief, lease and legal">
</p>

<p align="center">The ID number is the GitHub user id of this account (57245614); the start date is when the account was opened.</p>

<h2 align="center">Projects</h2>

<p align="center">
  <img src="assets/pokedex.svg" width="760" alt="A red handheld index cycling through seven entries: DeadReckon, social distance, regcite, iPhone pricer, data to justice, an unreleased agents project, and the legal LLM, each with its type, badge and the tech it is built with">
</p>

- 001 [DeadReckon](https://github.com/combax/DeadReckon), Silence badge. Finds ships hiding from
  AIS (silence, meetings at sea, wrong declared type) on ScyllaDB, Redis and Kafka, with a transformer
  that scores tracks. Per-cell coverage weights cut rendezvous alerts from 2,485 to 384 on three
  replayed hours; 5-minute position error 0.146 km against 0.189 km for dead reckoning; vessel type
  from motion F1 0.411 against 0.091; 608 tests at 100% line and branch coverage. Built with Python,
  ScyllaDB, Redis, Kafka (Redpanda), PyTorch, ONNX, Docker Compose and H3.
- 002 [Social-Distance-Analyzer](https://github.com/combax/Social-Distance-Analyzer), Ground badge.
  Pair F1 0.99 at 2 m against 0.50 for the pixel rule; 11 YOLO detectors benchmarked. Built with
  Python, Ultralytics YOLO, OpenCV, PyTorch, BoT-SORT and TrackEval.
- 003 [regcite-mcp](https://github.com/combax/regcite-mcp), Cite badge. RP2040 parsed 949/949 registers
  against the vendor's SVD; Qwen2.5-7B goes from 2/30 to 29/30 questions with the lookup tools.
  Built with Python, SQLite, MCP, Ollama for the vision pass, and pytest gates in CI.
- 004 [eBay-iPhone-Price-Prediction](https://github.com/combax/eBay-iPhone-Price-Prediction), Sold
  and Serve badges. MAE C$62, R² 0.94 on 30k sold listings; a Go + ONNX server that exits when its
  output drifts from the Python model. Built with Python, LightGBM, FastAPI, Go, ONNX, Docker,
  AWS App Runner and Kubernetes.
- 005 [From-Data-to-Justice](https://github.com/combax/From-Data-to-Justice), Balance badge.
  Held-out macro-F1 0.635 against 0.469 for always Male, on 573k solved homicides. Built with
  Python, R, XGBoost, SMOTEENN, FastAPI, Docker and AWS App Runner.
- 006 Agent coordination for Claude Code, not yet public, Brief and Lease badges. Written briefs
  landed 20 of 20 runs clean against 2 of 3 slices for the vague prompt; one GPU job at a time gave
  0 overlaps against 3. Built with Python, Claude Code hooks and agents, git worktrees and CUDA.
- 007 [Fine-tuning-and-Benchmarking-legal-LLMs](https://github.com/combax/Fine-tuning-and-Benchmarking-legal-LLMs),
  Legal badge. Qwen2.5-3B with 4-bit QLoRA beats the base model on 10 of 15 LegalBench tasks and
  full LoRA on 11. Built with Python, Unsloth, QLoRA, LegalBench and CUDA on a laptop GPU.

<h2 align="center">Open source contributions</h2>

<p align="center">
  <img src="assets/upstream.svg" width="760" alt="Two merged pull requests travelling along a cable from combax to open-thought/reasoning-gym. PR 591, merged 2026-11-29, 51 lines added and 5 removed: four scorers ran the model's answer through eval, and ast.literal_eval now parses it. PR 605, merged 2026-11-30, 6 lines added and 6 removed: six knight_swap tests now pass seed=42.">
</p>

<p align="center">Both pull requests are in <a href="https://github.com/open-thought/reasoning-gym">open-thought/reasoning-gym</a> (NeurIPS 2025 Spotlight), which generates reasoning tasks and scores a model's answers to them in code.</p>

- [#591](https://github.com/open-thought/reasoning-gym/pull/591), merged 2026-11-29. Four scorers
  (`binary_matrix`, `spiral_matrix`, `string_insertion`, `n_queens`) parsed the model's answer with
  `eval`, so an answer could run code inside the training process. `ast.literal_eval` now parses it
  at the four sites. 8 new tests, 4 of which fail on main; the suite went from 795 passed to 803.
- [#605](https://github.com/open-thought/reasoning-gym/pull/605), merged 2026-11-30. A `knight_swap`
  test built its dataset with no seed and failed CI on Python 3.10; seeds 34 and 71, of 0 to 131,
  cannot produce a puzzle. The six unseeded tests now pass `seed=42`; 12 passed on Python 3.10 and
  3.12.

<h2 align="center">Experience and education</h2>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/timeline-dark.svg">
    <img src="assets/timeline-light.svg" width="760" alt="Timeline, newest first. Jan 2025 to present: Software Engineer, AI/ML at RBC, Toronto; risk and fraud models, NLP automation and real-time model serving in Python, Airflow, PyTorch and Azure. Sep 2023 to Jan 2025: MSc Big Data Analytics, Trent University, Peterborough, GPA 3.7 of 4.0. Aug 2021 to Jul 2023: Software Engineer, Applied ML at Apex Infolab, Bengaluru; personalization and NLP systems over 100M+ records, real-time ML APIs serving 2M+ users on AWS. Jun 2018 to Jun 2022: BE Computer Engineering, Gujarat Technological University, GPA 3.2 of 4.0.">
  </picture>
</p>

<h2 align="center">CouchDB vs MongoDB</h2>

<p align="center">
  <img src="assets/couch-vs-mongo.svg" width="760" alt="Three timed races where MongoDB finishes 9, 5 and 32 times sooner than CouchDB, and a memory lane where CouchDB uses a third of the memory">
</p>

<p align="center">The page replays each of the six experiments at the speed it ran, with a continent picker and the raw numbers: <a href="https://couch-vs-mongo.realknaghera1.workers.dev/">couch-vs-mongo.realknaghera1.workers.dev</a>.</p>

<h2 align="center">Older repos</h2>

<p align="center"><a href="https://github.com/combax/Global-Power-Plant-Database-Analysis">Global-Power-Plant-Database-Analysis</a> (SQL, Power BI), <a href="https://github.com/combax/Domestic-Violence-EDA">Domestic-Violence-EDA</a> (Python), <a href="https://github.com/combax/EDA-of-US-baby-names">EDA-of-US-baby-names</a> (MongoDB, Python).</p>

<h2 align="center">Contact</h2>

<p align="center"><a href="mailto:realknaghera1@gmail.com">realknaghera1@gmail.com</a> and <a href="https://www.linkedin.com/in/knaghera">linkedin.com/in/knaghera</a>.</p>
