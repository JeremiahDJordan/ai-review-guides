# rattlesandra: design and data paths

Read it as a web page: <https://jeremiahdjordan.github.io/ai-review-guides/rattlesandra-design/>

rattlesandra is a port of Apache Cassandra 6.0 to Rattle, a language close to Rust. It is a node written anew that is
meant to join a real 6.0 cluster, so that peers, drivers and operators can't tell it from Java's node. The page is for
readers who know Cassandra but neither this code nor Rattle. State of the source on 24 December 2026.

- **Architecture:** a diagram of the whole node. Each box says what the part does, which crate has it, what it is in
  Cassandra, and what is different from Java.
- **The way of a write and of a read,** step by step from the client to the disk and back, with the thread, the memory
  and the file at each step. The consistency level, the node's role, the commit log's mode, where the row is, and
  replicas that are down, slow or differ can be chosen.
- **Decisions** with their reasons and what was given up, the threads of a node, and how it is tested against Java.
- **What is the same as Java** in messages and files, and what is different on purpose.

It is work in progress and not ready for production. The page has no figures for its speed, since that is still being
measured. The source isn't public yet. The project is independent, neither connected with the Apache Software Foundation
nor endorsed by it. Apache Cassandra is a trademark of the Foundation.
