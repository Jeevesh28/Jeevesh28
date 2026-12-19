# Hi, I'm Jeevesh Mahajan 👋

I'm a computer science master's student at **UW–Madison**, graduating in May 2027. I earned my bachelor's degree at **IIT Kharagpur** in 2023. My interests span software engineering, distributed systems, and AI infrastructure.

I spent over two years building backend services at **Oracle**. During my data science internship at **Cloudflare**, I built and deployed an ML pipeline that enriched data for 1.84 million accounts.

**I'm looking for new-grad and early-career software engineering and ML engineering roles starting June 2027.**

## Selected Work

### [Budget Beam — Adaptive Vector Search](https://github.com/Jeevesh28/Adaptive-Vector-Search)

`Python` `Vector Search` `Approximate Nearest Neighbors` `Information Retrieval` `Gradient Boosting`

Budget Beam uses a learned stopping rule to decide when a query needs more search. On one million MS MARCO passages, it increased HNSW throughput by 59% over fixed-width search at a 97% recall@10 target.

### [Adaptive GPU Graph Traversal](https://github.com/Jeevesh28/Adaptive-CUDA-BFS)

`C++` `CUDA` `OpenMP` `Graph Algorithms` `Parallel Computing` `NVIDIA Nsight`

I led development of a CUDA breadth-first search engine that switches traversal direction and assigns work by vertex degree. It was fastest on 8 of 9 benchmark graphs, with 2.2–13.2× speedups over 16-thread GAPBS.

### [RSEM — Open-Source Contributions](https://github.com/deweylab/RSEM)

`C++` `Python` `CMake` `GitHub Actions` `Cross-Platform CI` `Regression Testing`

I migrated RSEM, an RNA-seq analysis tool, to C++17 and removed Boost while preserving bit-for-bit reproducibility. The maintainers merged that work and my regression suite covering four aligners. I also submitted a Python 3 port of the Perl drivers.

[C++ modernization #233](https://github.com/deweylab/RSEM/pull/233) · [Regression tests #234](https://github.com/deweylab/RSEM/pull/234) · [Python migration #235](https://github.com/deweylab/RSEM/pull/235)

### [GraphRAG-MCP — Hybrid Retrieval for AI Agents](https://github.com/Jeevesh28/GraphRAG-MCP)

`Python` `MCP` `RAG` `Knowledge Graphs` `Sentence Transformers` `SQLite`

I built an MCP server that combines vector search with knowledge graph traversal. On 100 held-out synthetic multi-hop questions, it retrieved all supporting evidence in the top 10 results for 86% of questions, up from 22% with vector search alone.

### [Low-Latency Limit Order Book & Matching Engine](https://github.com/Jeevesh28/Limit-Order-Book)

`C++` `Multithreading` `TCP Sockets` `Concurrency` `Low-Latency Systems`

I built a price-time priority matching engine with separate threads for networking, matching, and snapshots. Median submit-to-match latency ranged from 12 to 32 µs across five runs of 1,000 orders from 50 concurrent clients.

### [Intelligent Bistro — AI-Powered Restaurant Ordering](https://github.com/Jeevesh28/Intelligent-Bistro)

`TypeScript` `React Native` `Node.js` `Express` `LLM Tool Calling` `Zod`

I built a mobile ordering app where screen taps and Claude tool calls update the same server-side cart. The backend validates requests and calculates prices. 45 automated tests cover pricing, cart operations, and tool inputs.

## Technical Skills

- **Languages:** C · C++ · Python · Java · JavaScript · TypeScript · SQL · MATLAB
- **Systems & Parallel Computing:** Linux · Multithreading · TCP Sockets · CUDA · OpenMP · NVIDIA Nsight
- **Backend & Distributed Systems:** Spring Boot · FastAPI · Node.js · Express.js · Zod · REST APIs · gRPC · Microservices · Kafka · Redis
- **Web & Mobile:** HTML/CSS · Next.js · React Native · Expo · Zustand
- **Machine Learning:** PyTorch · PyTorch Geometric · TensorFlow · Keras · scikit-learn · XGBoost · LightGBM · NumPy · pandas · SciPy
- **LLMs & Agents:** Hugging Face Transformers · PEFT (LoRA) · AI Agents · Tool Calling · MCP · LangChain
- **Search & Retrieval:** RAG · Hybrid Search · Knowledge Graphs · Sentence Transformers · Vector Search (HNSW, Faiss) · Elasticsearch
- **MLOps, Evaluation & Privacy:** MLflow · Braintrust · nDCG · Differential Privacy (Opacus)
- **Data Systems & Storage:** Oracle Database · Spark · HDFS · BigQuery · Cassandra · MongoDB · SQLite
- **Cloud & DevOps:** AWS · GCP · OCI · Google Cloud Run · Docker · Kubernetes · Jenkins (CI/CD) · GitHub Actions
- **Testing & Developer Tools:** Git · CMake · pytest · Vitest · Claude Code · Cursor · Codex

## Experience

- **Cloudflare** — Data Science Intern · Jun–Aug 2026
- **UW–Madison Data Science Institute** — Open Source Developer · Feb–Jun 2026
- **Oracle** — Applications Developer · Jun 2023–Aug 2025
- **Oracle** — Software Developer Intern · May–Jul 2022

## Education

- **University of Wisconsin–Madison** — MS in Computer Science · May 2027
- **IIT Kharagpur** — B.Tech. (Honours) in Mechanical Engineering, Minor in Mathematics and Computing · 2023

## Publication

**DARSI: A deep auto-regressive time series inference architecture for forecasting of aerodynamic parameters**  
*Journal of Computational Science*, Vol. 82, 2024 · Article 102401

https://doi.org/10.1016/j.jocs.2024.102401

## Connect

- **Email** — jmahajan2@wisc.edu
- **Personal email** — jeevesh28mahajan@outlook.com
- **LinkedIn** — https://www.linkedin.com/in/jeevesh28
- **GitHub** — https://github.com/Jeevesh28
