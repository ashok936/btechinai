---
layout: default
title: "2.1 Data Models, Schemas and Instances"
course_code: BT201CO
permalink: /syllabus/bt201co/data-models-schemas-instances/
---
{% raw %}
<div class="syllabus-header">
  <h1>2.1 Data Models, Schemas and Instances <small>(BT201CO)</small></h1>
</div>

<div class="syllabus-section">
  <h2>Data Models</h2>
  <div class="unit">
    <p>A <strong>data model</strong> is a set of concepts for describing the structure of a database: what data is stored, how pieces of data relate, and what rules (constraints) the data must obey. It is the "language" a designer uses to describe a database, just as a floor plan is the language an architect uses to describe a building.</p>
    <p>Every data model provides three things:</p>
    <ul>
      <li><strong>Structures:</strong> how data is organised (records, tables, trees, documents).</li>
      <li><strong>Operations:</strong> how data is read and changed (navigate a tree, run a SQL query, fetch a document).</li>
      <li><strong>Constraints:</strong> rules that must always hold (every student has a roll number; marks are between 0 and 100).</li>
    </ul>

    <table class="exam-table">
      <thead><tr><th>Category</th><th>Describes</th><th>Example</th></tr></thead>
      <tbody>
        <tr><td><strong>High-level (conceptual)</strong></td><td>Data as users see it: entities, attributes, relationships</td><td>ER model</td></tr>
        <tr><td><strong>Representational (implementation)</strong></td><td>Data as the DBMS stores it logically</td><td>Relational, network, hierarchical</td></tr>
        <tr><td><strong>Low-level (physical)</strong></td><td>How data sits on disk: files, blocks, indexes</td><td>B+ tree index, heap file</td></tr>
      </tbody>
    </table>

    <h3>One Dataset, Six Models</h3>
    <p>To compare the models side by side, consider one small dataset from NIET:</p>
    <ul>
      <li>Department <strong>Computer Engg</strong> has students <strong>Sita Sharma (CE-01)</strong> and <strong>Ram Thapa (CE-02)</strong>.</li>
      <li>Department <strong>Biomedical Engg</strong> has student <strong>Hari KC (BM-01)</strong>.</li>
      <li>Sita and Hari both take <strong>BT201CO DBMS</strong>; Ram takes <strong>BT202CO Data Structures</strong>.</li>
    </ul>

    <h4>1. Hierarchical Model</h4>
    <p>Data is stored as a <strong>tree</strong>: every child record has exactly one parent (1:N). Used by IBM's IMS (1960s) for the Apollo programme, and still seen in the Windows Registry, XML documents and file-system folders.</p>
    <pre><code>NIET
├── Computer Engg
│   ├── Sita Sharma (CE-01)
│   │   └── BT201CO DBMS
│   └── Ram Thapa (CE-02)
│       └── BT202CO Data Structures
└── Biomedical Engg
    └── Hari KC (BM-01)
        └── BT201CO DBMS        &lt;-- stored a second time</code></pre>
    <ul>
      <li><strong>Strength:</strong> fast for fixed, top-down queries ("list all students of Computer Engg").</li>
      <li><strong>Weakness:</strong> many-to-many is impossible without duplicating data (<code>BT201CO</code> is stored twice &rarr; redundancy &amp; inconsistency risk); answering "which students take BT201CO?" requires walking the whole tree.</li>
    </ul>

    <h4>2. Network Model</h4>
    <p>Data is a <strong>graph</strong>: a record can have multiple parents, linked by pointers (called <em>sets</em> in the CODASYL standard, 1971). Fixes the many-to-many problem of the hierarchical model.</p>
    <pre><code>[Computer Engg] ──────► [Sita] ──┐
       │                         ├──► [BT201CO DBMS]
       └─────────► [Ram]         │
                     │           │
[Biomedical Engg] ──► [Hari] ────┘
                     └──► [BT202CO Data Structures]  (from Ram)</code></pre>
    <ul>
      <li><strong>Strength:</strong> <code>BT201CO</code> is stored once; many-to-many is natural; pointer navigation is fast.</li>
      <li><strong>Weakness:</strong> programs must follow pointer paths — changing the structure breaks programs (no data independence).</li>
    </ul>

    <h4>3. Relational Model</h4>
    <p>Data is stored in <strong>tables (relations)</strong> of rows and columns, linked by matching key values rather than pointers. Proposed by E. F. Codd in 1970; used by PostgreSQL, MySQL, Oracle, SQL Server and core banking systems.</p>
    <p><strong>DEPARTMENT</strong></p>
    <table class="exam-table">
      <thead><tr><th>dept_id</th><th>dept_name</th></tr></thead>
      <tbody>
        <tr><td>CE</td><td>Computer Engg</td></tr>
        <tr><td>BM</td><td>Biomedical Engg</td></tr>
      </tbody>
    </table>
    <p><strong>STUDENT</strong></p>
    <table class="exam-table">
      <thead><tr><th>roll_no</th><th>name</th><th>dept_id</th></tr></thead>
      <tbody>
        <tr><td>CE-01</td><td>Sita Sharma</td><td>CE</td></tr>
        <tr><td>CE-02</td><td>Ram Thapa</td><td>CE</td></tr>
        <tr><td>BM-01</td><td>Hari KC</td><td>BM</td></tr>
      </tbody>
    </table>
    <p><strong>ENROLLS</strong></p>
    <table class="exam-table">
      <thead><tr><th>roll_no</th><th>course_code</th></tr></thead>
      <tbody>
        <tr><td>CE-01</td><td>BT201CO</td></tr>
        <tr><td>CE-02</td><td>BT202CO</td></tr>
        <tr><td>BM-01</td><td>BT201CO</td></tr>
      </tbody>
    </table>
    <ul>
      <li><strong>Strength:</strong> simple, based on set theory, declarative SQL queries, high data independence.</li>
      <li><strong>Weakness:</strong> joins across many tables have overhead; awkward for deeply nested or rapidly changing shapes.</li>
    </ul>

    <h4>4. Entity-Relationship (ER) Model</h4>
    <p>A <strong>conceptual</strong> model for design, not storage (Peter Chen, 1976). Represents the real world as entities (rectangles), attributes (ovals) and relationships (diamonds), then maps to relational tables:</p>
    <pre><code>[DEPARTMENT] —1— &lt;HAS&gt; —N— [STUDENT] —M— &lt;ENROLLS&gt; —N— [COURSE]</code></pre>

    <h4>5. Object-Based Model</h4>
    <p>Stores data as <strong>objects</strong> with attributes and methods (classes, inheritance, encapsulation). Object-relational DBMSs like PostgreSQL add user-defined types, arrays and table inheritance to tables.</p>
    <pre><code class="language-python">class Student:
    roll_no: str
    name: str
    department: Department       # reference to another object
    courses: list[Course]        # collection, no join table needed
    def cgpa(self) -&gt; float: ... # behaviour stored with the data</code></pre>
    <p><strong>Used in:</strong> CAD/CAM, multimedia, GIS, and ORMs like Django and SQLAlchemy.</p>

    <h4>6. Document Model (NoSQL)</h4>
    <p>Stores self-describing JSON documents in collections where each document can have a different shape (MongoDB, Firebase Firestore, CouchDB; great for product catalogues like Daraz).</p>
    <pre><code class="language-json">{
  "roll_no": "CE-01",
  "name": "Sita Sharma",
  "department": { "id": "CE", "name": "Computer Engg" },
  "courses": [ { "code": "BT201CO", "title": "DBMS" } ]
}</code></pre>
    <ul>
      <li><strong>Strength:</strong> flexible schema, single read fetches everything about a student, scales horizontally.</li>
      <li><strong>Weakness:</strong> department name is duplicated in every student document; weaker multi-document consistency.</li>
    </ul>

    <h3>Comparison at a Glance</h3>
    <table class="exam-table">
      <thead><tr><th>Model</th><th>Structure</th><th>Links by</th><th>Many-to-many</th><th>Real-world use</th></tr></thead>
      <tbody>
        <tr><td>Hierarchical</td><td>Tree</td><td>Parent pointer</td><td>No (duplicates)</td><td>IBM IMS, Windows Registry, XML</td></tr>
        <tr><td>Network</td><td>Graph</td><td>Pointers (sets)</td><td>Yes</td><td>IDMS, legacy airline/bank systems</td></tr>
        <tr><td>Relational</td><td>Tables</td><td>Key values</td><td>Yes (via a table)</td><td>PostgreSQL, Oracle, bank core systems</td></tr>
        <tr><td>ER</td><td>Diagram</td><td>Relationships</td><td>Yes</td><td>Design stage of any project</td></tr>
        <tr><td>Object-based</td><td>Objects + methods</td><td>References</td><td>Yes</td><td>CAD, GIS, ORMs, PostgreSQL types</td></tr>
        <tr><td>Document</td><td>JSON documents</td><td>Embedding / IDs</td><td>Partly</td><td>MongoDB, Firebase, catalogues</td></tr>
      </tbody>
    </table>
  </div>
</div>

<div class="syllabus-section">
  <h2>Schemas and Instances</h2>
  <div class="unit">
    <ul>
      <li><strong>Schema:</strong> the <em>design</em> of the database — table names, column names, data types and constraints. Decided once and changes rarely. Also called the <strong>intension</strong>.</li>
      <li><strong>Instance (state):</strong> the <em>actual data</em> stored at one moment. Changes every time a row is inserted, updated or deleted. Also called the <strong>extension</strong> or <strong>snapshot</strong>.</li>
    </ul>
    <p><strong>Analogy:</strong> a schema is the blank admission form printed by NIET (Name, Roll No, Program, Phone). An instance is the pile of filled forms in the office today. Tomorrow the pile is different; the form is the same.</p>

    <h3>Schema of <code>STUDENT</code> (SQL)</h3>
    <pre><code class="language-sql">CREATE TABLE student (
    roll_no VARCHAR(10) PRIMARY KEY,
    name    VARCHAR(60) NOT NULL,
    program VARCHAR(20),
    phone   CHAR(10)
);</code></pre>

    <h3>Instance of <code>STUDENT</code> on Mangsir 7</h3>
    <table class="exam-table">
      <thead><tr><th>roll_no</th><th>name</th><th>program</th><th>phone</th></tr></thead>
      <tbody>
        <tr><td>AI-01</td><td>Sita Sharma</td><td>BTech AI</td><td>9841000001</td></tr>
        <tr><td>AI-02</td><td>Ram Thapa</td><td>BTech AI</td><td>9851000002</td></tr>
      </tbody>
    </table>
    <p>Admitting a third student on Mangsir 8 changes the <em>instance</em>, not the schema. Adding an <code>email</code> column with <code>ALTER TABLE</code> is a <strong>schema change (schema evolution)</strong>.</p>

    <table class="exam-table">
      <thead><tr><th></th><th>Schema</th><th>Instance</th></tr></thead>
      <tbody>
        <tr><td><strong>What it is</strong></td><td>Structure / design</td><td>Data at a point in time</td></tr>
        <tr><td><strong>Changes</strong></td><td>Rarely, by <code>ALTER</code></td><td>Constantly, by <code>INSERT</code> / <code>UPDATE</code> / <code>DELETE</code></td></tr>
        <tr><td><strong>Defined by</strong></td><td>DDL</td><td>DML</td></tr>
        <tr><td><strong>Other name</strong></td><td>Intension</td><td>Extension, state, snapshot</td></tr>
        <tr><td><strong>Analogy</strong></td><td>Blank form, class in OOP</td><td>Filled forms, objects in OOP</td></tr>
      </tbody>
    </table>
  </div>
</div>

<div class="syllabus-section" style="margin-top: 50px;">
  <div class="topic-navigation">
    <div class="prev-topic">
      <a href="/syllabus/bt201co/unit1-review/">← Previous: Unit 1 Review</a>
    </div>
    <div class="next-topic">
      <a href="/syllabus/bt201co/dbms-architecture-data-independence/">Next: 2.2 DBMS Architecture and Data Independence →</a>
    </div>
  </div>
  <div style="text-align: center; margin-top: 30px;">
    <a href="/syllabus/bt201co/" class="back-link">Back to Course Syllabus</a>
  </div>
</div>
{% endraw %}

<style>
.unit h3 { display: block; }
.back-link { font-size: 0.9rem; font-weight: 600; text-decoration: none; color: var(--text-muted); border-bottom: 1px solid var(--border-color); padding-bottom: 4px; transition: all 0.2s ease; }
.back-link:hover { color: var(--text-main); border-color: var(--text-main); }
.topic-navigation { display: flex; justify-content: space-between; gap: 20px; border-top: 1px solid var(--border-color); padding-top: 25px; }
.topic-navigation a { text-decoration: none; font-weight: 700; color: var(--text-main); font-size: 0.95rem; }
.topic-navigation a:hover { color: var(--secondary); }
pre { background: var(--bg-secondary); padding: 15px; border-radius: 6px; overflow-x: auto; }
code { font-family: 'Courier New', Courier, monospace; }
</style>
