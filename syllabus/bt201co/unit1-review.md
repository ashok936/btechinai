---
layout: default
title: "Unit 1 Review: Summary, Key Terms and Exam Questions"
course_code: BT201CO
permalink: /syllabus/bt201co/unit1-review/
---
{% raw %}
<div class="syllabus-header">
  <h1>Unit 1 Review: Summary, Key Terms and Exam Questions <small>(BT201CO)</small></h1>
</div>

<div class="syllabus-section">
  <h2>Unit Summary</h2>
  <div class="unit">
    <ul>
      <li>A <strong>database</strong> is a persistent, logically coherent collection of related data representing a miniworld, built for a purpose. A <strong>DBMS</strong> is the general-purpose software that defines, constructs, manipulates, shares and protects it. The <strong>database system</strong> is the database plus DBMS plus applications, hardware, people and procedures.</li>
      <li>File-processing systems suffer from redundancy, inconsistency, difficult access, data isolation, integrity, atomicity, concurrency and security problems; a DBMS solves these.</li>
      <li>An <strong>RDBMS</strong> stores everything as relations and follows (most of) <strong>Codd's rules</strong>; an <strong>ORDBMS</strong> adds user-defined types, inheritance, methods, collections and LOBs on top of the relational model (SQL:1999).</li>
      <li>The <strong>three-schema architecture</strong> (external, conceptual, internal) gives <strong>logical</strong> and <strong>physical data independence</strong>.</li>
      <li>The four main <strong>characteristics</strong> of the database approach: self-describing nature, program-data insulation and abstraction, multiple views, and shared multi-user transaction processing (with ACID).</li>
      <li>Databases are classified by users, location, data model, workload (OLTP vs OLAP), content, cost and purpose.</li>
      <li>DBMS advantages outweigh disadvantages for large, shared, long-lived data; for small, simple, real-time or embedded cases a file system may be better.</li>
    </ul>
  </div>
</div>

<div class="syllabus-section">
  <h2>Key Terms</h2>
  <div class="unit">
    <table class="exam-table">
      <thead><tr><th>Term</th><th>Short definition</th></tr></thead>
      <tbody>
        <tr><td><strong>Data</strong></td><td>Raw recorded facts with implicit meaning</td></tr>
        <tr><td><strong>Information</strong></td><td>Processed data with context, useful for decisions</td></tr>
        <tr><td><strong>Metadata</strong></td><td>Data about data: structure, types, constraints</td></tr>
        <tr><td><strong>Miniworld / UoD</strong></td><td>The part of the real world a database represents</td></tr>
        <tr><td><strong>Catalog / data dictionary</strong></td><td>Where the DBMS stores metadata</td></tr>
        <tr><td><strong>Schema</strong></td><td>Description of the database structure; changes rarely</td></tr>
        <tr><td><strong>Instance / state</strong></td><td>Data in the database at a given moment</td></tr>
        <tr><td><strong>View</strong></td><td>Virtual table derived from base tables, not stored</td></tr>
        <tr><td><strong>Data independence</strong></td><td>Changing one schema level without changing the level above</td></tr>
        <tr><td><strong>Transaction</strong></td><td>Logical unit of work of one or more database operations</td></tr>
        <tr><td><strong>ACID</strong></td><td>Atomicity, Consistency, Isolation, Durability</td></tr>
        <tr><td><strong>DBA</strong></td><td>Person responsible for authorising access, coordinating and monitoring use of the database</td></tr>
        <tr><td><strong>DDL / DML / DCL / TCL</strong></td><td>Languages to define / manipulate / control access to / control transactions on data</td></tr>
        <tr><td><strong>Relation, tuple, attribute</strong></td><td>Table, row, column</td></tr>
        <tr><td><strong>Primary key / foreign key</strong></td><td>Unique row identifier / reference to another table's key</td></tr>
        <tr><td><strong>UDT</strong></td><td>User-defined type in an ORDBMS</td></tr>
        <tr><td><strong>OLTP / OLAP</strong></td><td>Transaction processing / analytical processing</td></tr>
      </tbody>
    </table>
  </div>
</div>

<div class="syllabus-section">
  <h2>Exam-style Questions</h2>
  <div class="unit">
    <h3>Short-answer questions (2–4 marks)</h3>
    <ol>
      <li>Define database. State the three implicit properties of a database given by Elmasri and Navathe.</li>
      <li>Differentiate between data and information with an example.</li>
      <li>What is metadata? Where is it stored in a DBMS?</li>
      <li>Define DBMS. List any four functions of a DBMS.</li>
      <li>What is a database system? Name its components.</li>
      <li>Differentiate between schema and instance.</li>
      <li>Define degree and cardinality of a relation with an example.</li>
      <li>What is an ORDBMS? Give two examples.</li>
      <li>What is data independence? Name its types.</li>
      <li>Write any four responsibilities of a DBA.</li>
      <li>Differentiate OLTP and OLAP.</li>
      <li>Expand ACID and explain atomicity with an example.</li>
      <li>Who are naive (parametric) users? Give an example.</li>
      <li>List any four situations where a DBMS should not be used.</li>
    </ol>

    <h3>Long-answer questions (6–12 marks)</h3>
    <ol>
      <li>What are the drawbacks of the file-processing system? Explain how a DBMS overcomes each of them.</li>
      <li>Compare file-processing system and DBMS on at least eight points.</li>
      <li>Explain the characteristics of the database approach.</li>
      <li>Explain Codd's 12 rules for a relational database management system.</li>
      <li>Differentiate between DBMS and RDBMS. Why is RDBMS the most widely used today?</li>
      <li>What is an ORDBMS? Explain its features with suitable SQL examples. Compare RDBMS, ORDBMS and OODBMS.</li>
      <li>Explain the three-schema architecture with a neat diagram. How does it achieve data independence?</li>
      <li>Classify databases on different bases with examples.</li>
      <li>Explain the advantages and disadvantages of using a DBMS.</li>
      <li>Describe the different types of database users and their roles.</li>
      <li>A college currently keeps admission, exam and accounts records in separate spreadsheet files. Identify the problems this causes and propose a DBMS-based design, stating the benefits.</li>
    </ol>
  </div>
</div>

<div class="syllabus-section">
  <h2>Basic Lab Tasks (Environment Setup — Gentle Start)</h2>
  <div class="unit">
    <p><em>Full SQL labs begin from Unit 4. In Unit 1, focus only on getting your PostgreSQL + DBeaver environment running and seeing a real DBMS in action.</em></p>
    <ol>
      <li><strong>Option A — Native Installation (PostgreSQL &amp; DBeaver):</strong>
        <ul>
          <li>Install <strong>PostgreSQL</strong> (remember the <code>postgres</code> superuser password you set during installation) and <strong>DBeaver Community Edition</strong>.</li>
          <li>Open DBeaver &rarr; <em>New Database Connection</em> &rarr; select <strong>PostgreSQL</strong> &rarr; connect to <code>localhost:5432</code> with username <code>postgres</code> and your password.</li>
        </ul>
      </li>
      <li><strong>Option B — Installation via Docker (Recommended for a clean setup):</strong>
        <pre><code class="language-bash"># Pull and start PostgreSQL 16 in a container on port 5432
docker run --name niet-pg \
  -e POSTGRES_PASSWORD=nietpass \
  -e POSTGRES_DB=niet_db \
  -p 5432:5432 \
  -d postgres:16

# Verify the container is running
docker ps

# Open an interactive psql shell inside the container (optional)
docker exec -it niet-pg psql -U postgres -d niet_db</code></pre>
        <p>Then connect <strong>DBeaver</strong> to <code>localhost</code>, port <code>5432</code>, database <code>niet_db</code>, user <code>postgres</code>, password <code>nietpass</code>.</p>
      </li>
      <li><strong>First Sanity Check:</strong> Run <code>SELECT version();</code> in DBeaver's SQL Editor (or <code>\l</code> in <code>psql</code>) to confirm your DBMS is alive and list existing databases.</li>
    </ol>
  </div>
</div>

<div class="syllabus-section">
  <h2>Reading Map</h2>
  <div class="unit">
    <table class="exam-table">
      <thead><tr><th>Topic</th><th>Silberschatz</th><th>Date</th><th>Elmasri &amp; Navathe</th></tr></thead>
      <tbody>
        <tr><td>Database, DBMS, applications</td><td>Ch. 1 Introduction</td><td>Ch. 1 Overview of Database Management</td><td>Ch. 1 Databases and Database Users</td></tr>
        <tr><td>File system vs DBMS</td><td>Ch. 1 (Purpose of Database Systems)</td><td>Ch. 1 (Why database?)</td><td>Ch. 1 (Characteristics of the Database Approach)</td></tr>
        <tr><td>Users and DBA</td><td>Ch. 1 (Database Users and Administrators)</td><td>Ch. 1, Ch. 2</td><td>Ch. 1 (Actors on the Scene, Workers behind the Scene)</td></tr>
        <tr><td>Three-schema architecture, data independence</td><td>Ch. 1 (View of Data)</td><td>Ch. 2 Database System Architecture</td><td>Ch. 2 Database System Concepts and Architecture</td></tr>
        <tr><td>Relational model, keys</td><td>Ch. 2 Introduction to the Relational Model</td><td>Ch. 3, Ch. 6</td><td>Ch. 5 The Relational Data Model</td></tr>
        <tr><td>ORDBMS</td><td>Object-Based Databases chapter</td><td>Object/Relational Databases chapter</td><td>Object and Object-Relational Databases chapter</td></tr>
      </tbody>
    </table>
    <p><em>Note: chapter numbers vary between editions; check chapter titles against the edition in the library.</em></p>
  </div>
</div>

<div class="syllabus-section" style="margin-top: 50px;">
  <div class="topic-navigation">
    <div class="prev-topic">
      <a href="/syllabus/bt201co/advantages-disadvantages-dbms/">← Previous: 1.3 Advantages and Disadvantages of DBMS</a>
    </div>
    <div class="next-topic">
      <a href="/syllabus/bt201co/data-models-schemas-instances/">Next: 2.1 Data Models, Schemas and Instances →</a>
    </div>
  </div>
  <div style="text-align: center; margin-top: 30px;">
    <a href="/syllabus/bt201co/" class="back-link">Back to Course Syllabus</a>
  </div>
</div>
{% endraw %}

<style>
.back-link { font-size: 0.9rem; font-weight: 600; text-decoration: none; color: var(--text-muted); border-bottom: 1px solid var(--border-color); padding-bottom: 4px; transition: all 0.2s ease; }
.back-link:hover { color: var(--text-main); border-color: var(--text-main); }
.topic-navigation { display: flex; justify-content: space-between; gap: 20px; border-top: 1px solid var(--border-color); padding-top: 25px; }
.topic-navigation a { text-decoration: none; font-weight: 700; color: var(--text-main); font-size: 0.95rem; }
.topic-navigation a:hover { color: var(--secondary); }
</style>
