<html><head></head><body><h1>KeystoneDB Wiki</h1>
<h2>Welcome to KeystoneDB!</h2>
<p><strong>KeystoneDB</strong> is a custom relational database management system (DBMS) designed for educational and experimental purposes. This project focuses on SQL parsing, query execution, and persistent storage using <strong>RocksDB</strong>.</p>
<hr>
<h2>📌 Project Overview</h2>
<p>KeystoneDB is a lightweight DBMS built from scratch to understand the internals of database management systems, including:</p>
<ul>
<li><strong>SQL Parsing</strong> using <strong>Flex</strong> (lexical analysis) and <strong>Bison</strong> (syntax analysis).</li>
<li><strong>Execution Engine</strong> to process parsed SQL queries.</li>
<li><strong>Persistent Storage</strong> via <strong>RocksDB</strong> (LSM-tree-based key-value store).</li>
<li><strong>Interactive Shell</strong> for query execution.</li>
<li><strong>Testing &amp; Validation</strong> using <strong>googletest</strong>.</li>
</ul>
<hr>
<h2>🚀 Features</h2>
<ul>
<li><strong>Supports a subset of SQL</strong> (<code inline="">SELECT</code>, <code inline="">INSERT</code>, <code inline="">DELETE</code>, <code inline="">CREATE TABLE</code>)</li>
<li><strong>Key-Value Storage</strong> with RocksDB backend</li>
<li><strong>Nested Expression Evaluation</strong></li>
<li><strong>Multi-Table Selection Queries</strong></li>
<li><strong>Command-Line Interface</strong> with query history</li>
</ul>
<hr>
<h2>🛠 Technologies Used</h2>

Technology | Purpose
-- | --
C++17 | Core programming language
Flex | Lexical analysis (tokenizer)
Bison | SQL syntax parsing
RocksDB | Persistent storage backend
CMake | Build system management
googletest | Unit testing framework
Git & GitHub | Version control & collaboration


<hr>
<h2>📜 Getting Started</h2>
<h3>1️⃣ Prerequisites</h3>
<p>Ensure you have the following installed:</p>
<pre><code class="language-sh">sudo apt-get install -y flex bison librocksdb-dev cmake g++
</code></pre>
<h3>2️⃣ Clone Repository</h3>
<pre><code class="language-sh">git clone https://github.com/SumitKumar-17/KeystoneDB.git
cd KeystoneDB
</code></pre>
<h3>3️⃣ Build &amp; Run</h3>
<pre><code class="language-sh">mkdir build &amp;&amp; cd build
cmake .. &amp;&amp; make
./keystone_shell
</code></pre>
<hr>
<h2>📖 Documentation</h2>
<ul>
<li><a href="https://github.com/SumitKumar-17/KeystoneDB/wiki/Project-Proposal">Project Proposal</a></li>
<li><a href="https://chatgpt.com/c/67cc23a4-fc90-800b-84a3-75a1d3c4dcc5#">Architecture Overview</a></li>
<li><a href="https://chatgpt.com/c/67cc23a4-fc90-800b-84a3-75a1d3c4dcc5#">Installation Guide</a></li>
<li><a href="https://chatgpt.com/c/67cc23a4-fc90-800b-84a3-75a1d3c4dcc5#">Usage Instructions</a></li>
<li><a href="https://chatgpt.com/c/67cc23a4-fc90-800b-84a3-75a1d3c4dcc5#">Testing Suite</a></li>
</ul>
<hr>
<h2>🤝 Contributing</h2>
<p>If you’d like to contribute, fork the repository, create a new branch, and submit a pull request. See the <a href="https://chatgpt.com/c/67cc23a4-fc90-800b-84a3-75a1d3c4dcc5#">Contribution Guide</a>.</p>
<hr>
<h2>📬 Contact</h2>
<p>For any queries, feel free to raise an issue or reach out at <strong>[Your Email/GitHub Discussions]</strong>.</p>
<hr>
<p><em>KeystoneDB - Exploring Database Internals!</em> 🚀</p></body></html># KeystoneDB Wiki

## Welcome to KeystoneDB!
**KeystoneDB** is a custom relational database management system (DBMS) designed for educational and experimental purposes. This project focuses on SQL parsing, query execution, and persistent storage using **RocksDB**.

---

## 📌 Project Overview
KeystoneDB is a lightweight DBMS built from scratch to understand the internals of database management systems, including:
- **SQL Parsing** using **Flex** (lexical analysis) and **Bison** (syntax analysis).
- **Execution Engine** to process parsed SQL queries.
- **Persistent Storage** via **RocksDB** (LSM-tree-based key-value store).
- **Interactive Shell** for query execution.
- **Testing & Validation** using **googletest**.

---

## 🚀 Features
- **Supports a subset of SQL** (`SELECT`, `INSERT`, `DELETE`, `CREATE TABLE`)
- **Key-Value Storage** with RocksDB backend
- **Nested Expression Evaluation**
- **Multi-Table Selection Queries**
- **Command-Line Interface** with query history

---

## 🛠 Technologies Used
| Technology | Purpose |
|------------|---------|
| **C++17** | Core programming language |
| **Flex** | Lexical analysis (tokenizer) |
| **Bison** | SQL syntax parsing |
| **RocksDB** | Persistent storage backend |
| **CMake** | Build system management |
| **googletest** | Unit testing framework |
| **Git & GitHub** | Version control & collaboration |

---

## 📜 Getting Started
### 1️⃣ Prerequisites
Ensure you have the following installed:
```sh
sudo apt-get install -y flex bison librocksdb-dev cmake g++
```

### 2️⃣ Clone Repository
```sh
git clone https://github.com/SumitKumar-17/KeystoneDB.git
cd KeystoneDB
```

### 3️⃣ Build & Run
```sh
./keystoneDB
```

---

## 📖 Documentation
- [[Project Proposal](https://github.com/SumitKumar-17/KeystoneDB/wiki/Project-Proposal)](https://github.com/SumitKumar-17/KeystoneDB/wiki/Project-Proposal)
- [[Architecture Overview]()](#)
- [[Installation Guide]()](#)
- [[Usage Instructions]()](#)
- [[Testing Suite]()](#)

---

## 🤝 Contributing
If you’d like to contribute, fork the repository, create a new branch, and submit a pull request. See the [[Contribution Guide]()].

---

## 📬 Contact
For any queries, feel free to raise an issue or reach out at **[sumitkanpur2005@gmail.com]**.

---

_KeystoneDB - Exploring Database Internals!_ 🚀