# Ashmit Rana
 
AI and backend engineer. I build LLM applications and the systems that keep them correct.
 
A model's answer is only as good as the checks around it, so I design for failure first: verify against the source, abstain when evidence is missing, and make retries safe.
 
Open to SDE-1 roles.
 
## Selected work
 
### [Aeqi](https://github.com/ashmitrana24/Contract-Sentinel): contract risk analysis with ML and RAG
 
- Rule-based detectors handle checks that should be deterministic, such as amounts, dates and cross-references. 
- For ML, I trained a scikit-learn classifier for 45 clause types and 8 key-term extractors on the CUAD dataset. Their output, combined with contract diffing, feeds an explainable risk score.
- The RAG assistant uses BM25 retrieval, verifies quotes and abstains when it can't support an answer (98.8% citation validity).
- Background work runs on Redis Streams. Access is session-based with per-user isolation, backed by 500+ automated tests.
 
`ML` `RAG` `Python` `FastAPI` `PostgreSQL` `Redis` `scikit-learn` `Next.js`
 
### [Relay](https://github.com/ashmitrana24/Relay-UPI-without-Internet): offline UPI payments over a simulated mesh
 
- Intermediate devices are untrusted, so payloads are encrypted end to end (RSA-OAEP, AES-256-GCM) and stale or replayed packets are rejected.
- Duplicate uploads are expected. Compare-and-set, optimistic locking and a unique constraint ensure each payment settles exactly once.
 
`Java` `Spring Boot` `Hibernate` `H2` `JUnit`
 
## Stack
 
- **AI:** LLMs, RAG, agents, guardrails
- **ML:** scikit-learn, text classification, information extraction
- **Backend:** Java (Spring Boot), Python (FastAPI), TypeScript (Node.js)
- **System design:** event-driven architecture, idempotency, concurrency control
- **Data and infrastructure:** PostgreSQL, Redis, Kafka, Docker, AWS
 
## Elsewhere
 
[LinkedIn](https://www.linkedin.com/in/ashmit-rana/) · [Email](mailto:ashmit.rana2019@gmail.com) · [LeetCode](https://leetcode.com/u/ashmitrana_2k25/) · [Codeforces](https://codeforces.com/profile/ashmitrana)
 
