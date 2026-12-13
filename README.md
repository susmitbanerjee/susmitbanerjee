# Susmit Banerjee

L5 Engineer(ML & AI) at Target · Bengaluru, India

I build improvements for Target's Ad keyword ESCI classification model(TARDIS-125M) and AI tools for on-call engineers. At Target, I connect alerts with service dependencies, past incidents, and recent code changes to help engineers investigate production failures. Before Target, I built a workflow engine for financial datasets at JPMorgan Chase. Most of my production work is in Java, Kotlin, and Python.

## Selected projects

**[Toron](https://github.com/susmitbanerjee/Toron)** is a 20M decoder only model which specialize in English and Math. I started with a [TF-IDF and logistic regression baseline](https://github.com/susmitbanerjee/Toron/blob/master/src/toron/model/baseline.py) and am building a transformer with a target of fewer than 20 million parameters. [PyTorch attention implementation](https://github.com/susmitbanerjee/Toron/blob/master/src/toron/model/attention.py), then added SwiGLU and RoPE for Loss reductions and improvements.

**[mcpfault](https://github.com/susmitbanerjee/mcpfault)** tests how AI agents recover when a tool call goes wrong. One test lets a payment succeed, drops the response, then checks the ledger to see whether the agent paid twice. [Spring AI test scenario](https://github.com/susmitbanerjee/mcpfault/blob/master/examples/spring-ai-agent/lost-payment.fault.yaml)

**[Vectorbea](https://github.com/susmitbanerjee/vectorbea)** runs long-lived AI workflows. Its Kotlin workers save a checkpoint when a run needs human approval, release the worker slot, and resume after a decision. [How I handled fair scheduling across workflows](https://github.com/susmitbanerjee/vectorbea/blob/master/engineering-vectorbea/content/articles/fair-scheduling-for-a-shared-worker-fleet.mdx)

**[IceBlink](https://github.com/susmitbanerjee/IceBlink)** is a pre-alpha Rust query engine that lets you use `psql` to read Apache Iceberg tables in place. Its test suite sends TPC-H queries over the PostgreSQL wire protocol and compares the answers with DuckDB. [Query correctness tests](https://github.com/susmitbanerjee/IceBlink/blob/main/tests/tpch.rs)

**[RaftKV](https://github.com/susmitbanerjee/RaftKV)** is my Java 21 implementation of Raft leader election and log replication. A seeded simulator lets me replay a network partition or node crash and check whether the cluster can elect a leader and commit again. [Deterministic simulator](https://github.com/susmitbanerjee/RaftKV/blob/main/raft-sim/src/main/java/raftkv/sim/SimRunner.java)

[LinkedIn](https://www.linkedin.com/in/susmit-b-8b0635125/) · [Writing](https://medium.com/@susmit.b1) · [Email](mailto:susmit.b1@gmail.com)
