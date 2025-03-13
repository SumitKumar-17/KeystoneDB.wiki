## Project Proposal: Implementation of playDB – A Distributed SQL Database

### Introduction
This proposal outlines the complete development of **playDB**, a distributed SQL database built.
### Project Objectives
- Implement a distributed SQL database system from scratch.
- Demonstrate key database concepts including distributed consensus, ACID transactions, MVCC isolation, and query optimization.

### Features to be Implemented

1. **Raft Distributed Consensus Engine**(https://raft.github.io)
   - Linearizable state machine replication ensuring consistency across nodes.
   - Leader election and log replication mechanisms.

2. **ACID Transaction Engine**
   - Multi-Version Concurrency Control (MVCC)-based snapshot isolation.
   - Transaction management including begin, commit, and rollback operations.

3. **Pluggable Storage Engine**
   - BitCask backend for persistent disk storage.
   - In-memory backend for faster operations without disk persistence.

4. **Iterator-based SQL Query Engine**
   - Heuristic-based query optimization.
   - Support for advanced query features such as joins, aggregates, sorting, grouping, and filtering.
   - Time-travel queries allowing historical data retrieval.

5. **Comprehensive SQL Interface**
   - Full support for common SQL operations including CRUD (Create, Read, Update, Delete).
   - Complex queries involving multiple tables with joins and aggregations.
   - Transactional SQL commands ensuring data integrity.

7. **Benchmarking Tool**
   - Workload benchmarking tool to evaluate system behavior under various scenarios (read-heavy workloads, write-heavy workloads, transactional workloads).
   - Performance comparison between storage engines (BitCask vs in-memory).

### Implementation Timeline
| Phase | Tasks | Duration |
|-------|-------|----------|
| 1 | Project Setup & Raft Consensus Engine implementation | Weeks 1-4 |
| 2 | ACID Transaction Engine with MVCC isolation | Weeks 5-7 |
| 3 | Pluggable Storage Engines (BitCask & in-memory) | Weeks 8-10 |
| 4 | Iterator-based SQL Query Engine & Optimization | Weeks 11-14 |
| 5 | Comprehensive SQL Interface implementation | Weeks 15-17 |
| 6 | Testing Infrastructure & Debugging Setup | Weeks 18-19 |
| 7 | Benchmarking Tool Implementation & Documentation | Weeks 20 |

### Expected Outcomes
- A fully functional distributed SQL database.
- Detailed documentation including architecture guides, SQL examples, reference manuals, and test cases.

### Tools & Technologies
- Consensus Protocol: Raft
- Storage Engines: BitCask (persistent), In-memory (volatile)
- Benchmarking: Custom workload benchmarking tool
