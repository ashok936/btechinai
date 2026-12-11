---
layout: default
title: "1.2 Database System, Types and Characteristics"
course_code: BT201CO
permalink: /syllabus/bt201co/database-system-types-characteristics/
---
{% raw %}
<div class="syllabus-header">
  <h1>1.2 Database System, Types and Characteristics <small>(BT201CO)</small></h1>
</div>

<div class="syllabus-section">
  <h2>Database System and Its Components</h2>
  <div class="unit">
    <p>A <strong>database system</strong> is the whole package: the database itself, the DBMS software that manages it, the application programs, the hardware it runs on, the people who use and run it, and the procedures governing its operation.</p>
    <ul>
      <li><strong>Elmasri:</strong> The database and the DBMS software together (plus application programs in the full environment).</li>
      <li><strong>Date:</strong> A <strong>computerised record-keeping system</strong> whose overall purpose is to store information and let users retrieve and update it on demand.</li>
      <li><strong>Silberschatz:</strong> Interrelated data plus programs to access and modify it, giving users an <strong>abstract view</strong> of the data.</li>
    </ul>

    <h3>Five Major Components</h3>
    <ol>
      <li><strong>Data:</strong> stored data (integrated and shared) plus metadata in the system catalog.</li>
      <li><strong>Hardware:</strong> secondary storage (HDD, SSD, SAN), I/O devices, processors, RAM and networking.</li>
      <li><strong>Software:</strong> the DBMS (query processor, storage manager, transaction manager), OS, network software, application programs, report writers and GUI tools.</li>
      <li><strong>Users / people:</strong> everyone who designs, builds, administers or uses the database.</li>
      <li><strong>Procedures:</strong> written rules for login, backup, crash recovery, schema changes, access requests and archiving.</li>
    </ol>

    <h3>People in a Database System (Elmasri)</h3>
    <p><strong>Actors on the scene</strong> (use the database daily):</p>
    <ul>
      <li><strong>Database Administrator (DBA):</strong> chief authority — defines schema and storage structures, grants/revokes authorisation, monitors performance, plans backup/recovery and handles upgrades.</li>
      <li><strong>Database designers:</strong> identify data to store and build conceptual and logical designs with users.</li>
      <li><strong>End users:</strong>
        <ul>
          <li><em>Casual users:</em> occasional access with varying ad-hoc queries (e.g. managers).</li>
          <li><em>Naive / parametric users:</em> largest group; run canned transactions through forms (bank tellers, NIET admission staff).</li>
          <li><em>Sophisticated users:</em> engineers, scientists, analysts writing complex queries.</li>
          <li><em>Standalone users:</em> personal databases with ready-made packages (e.g. MS Access).</li>
        </ul>
      </li>
      <li><strong>System analysts &amp; application programmers:</strong> gather requirements, specify canned transactions, and build/maintain applications.</li>
    </ul>
    <p><strong>Workers behind the scene:</strong> DBMS system designers and implementers (e.g. PostgreSQL/Oracle engineers), tool developers, and operators/maintenance personnel.</p>

    <h3>Schema, Instance, Three-Schema Architecture and Data Independence</h3>
    <ul>
      <li><strong>Schema:</strong> description (structure) of the database, specified during design and changed rarely.</li>
      <li><strong>Instance (state / snapshot):</strong> the actual data stored at a particular moment.</li>
      <li><strong>Data model:</strong> concepts for describing database structure, relationships, semantics and constraints (conceptual, representational, physical).</li>
    </ul>

    <div class="diagram-box">
      <svg viewBox="0 0 760 320" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="ANSI/SPARC Three-Schema Architecture">
        <defs>
          <marker id="arrow1" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
            <path d="M 0 1 L 10 5 L 0 9 z" fill="#64748b"/>
          </marker>
        </defs>
        <text x="20" y="55" font-size="13" font-weight="700" fill="currentColor">External level</text>
        <text x="20" y="72" font-size="11" fill="#64748b">many user views</text>

        <rect x="190" y="25" width="155" height="58" rx="8" fill="#f8fafc" stroke="#94a3b8" stroke-width="1.5"/>
        <text x="267" y="48" text-anchor="middle" font-size="13" font-weight="700" fill="#0f172a">Student view</text>
        <text x="267" y="66" text-anchor="middle" font-size="11" fill="#475569">roll, name, marks</text>

        <rect x="370" y="25" width="165" height="58" rx="8" fill="#f8fafc" stroke="#94a3b8" stroke-width="1.5"/>
        <text x="452" y="48" text-anchor="middle" font-size="13" font-weight="700" fill="#0f172a">Exam section view</text>
        <text x="452" y="66" text-anchor="middle" font-size="11" fill="#475569">roll, course, marks</text>

        <rect x="560" y="25" width="165" height="58" rx="8" fill="#f8fafc" stroke="#94a3b8" stroke-width="1.5"/>
        <text x="642" y="48" text-anchor="middle" font-size="13" font-weight="700" fill="#0f172a">Accounts view</text>
        <text x="642" y="66" text-anchor="middle" font-size="11" fill="#475569">roll, name, fees due</text>

        <line x1="267" y1="83" x2="267" y2="122" stroke="#64748b" stroke-width="1.5" marker-end="url(#arrow1)"/>
        <line x1="452" y1="83" x2="452" y2="122" stroke="#64748b" stroke-width="1.5" marker-end="url(#arrow1)"/>
        <line x1="642" y1="83" x2="642" y2="122" stroke="#64748b" stroke-width="1.5" marker-end="url(#arrow1)"/>
        <text x="20" y="106" font-size="11" fill="#475569">external/conceptual mapping</text>
        <text x="20" y="119" font-size="11" fill="#2563eb" font-weight="600">→ logical data independence</text>

        <text x="20" y="156" font-size="13" font-weight="700" fill="currentColor">Conceptual level</text>
        <rect x="190" y="128" width="535" height="54" rx="8" fill="#eff6ff" stroke="#2563eb" stroke-width="2"/>
        <text x="457" y="150" text-anchor="middle" font-size="13" font-weight="700" fill="#1e3a8a">Conceptual schema (one for the whole college)</text>
        <text x="457" y="168" text-anchor="middle" font-size="11" fill="#1e40af">STUDENT, COURSE, ENROLMENT, FEE tables, relationships and constraints</text>

        <line x1="457" y1="182" x2="457" y2="216" stroke="#64748b" stroke-width="1.5" marker-end="url(#arrow1)"/>
        <text x="20" y="200" font-size="11" fill="#475569">conceptual/internal mapping</text>
        <text x="20" y="213" font-size="11" fill="#2563eb" font-weight="600">→ physical data independence</text>

        <text x="20" y="246" font-size="13" font-weight="700" fill="currentColor">Internal level</text>
        <rect x="190" y="222" width="535" height="44" rx="8" fill="#f8fafc" stroke="#94a3b8" stroke-width="1.5"/>
        <text x="457" y="241" text-anchor="middle" font-size="13" font-weight="700" fill="#0f172a">Internal schema</text>
        <text x="457" y="257" text-anchor="middle" font-size="11" fill="#475569">File organisation, record layout, B+-tree index on roll_no, hashing, compression</text>

        <line x1="457" y1="266" x2="457" y2="282" stroke="#64748b" stroke-width="1.5" marker-end="url(#arrow1)"/>
        <rect x="290" y="286" width="335" height="28" rx="14" fill="#e2e8f0" stroke="#64748b" stroke-width="1.2"/>
        <text x="457" y="304" text-anchor="middle" font-size="12" font-weight="600" fill="#334155">Stored database on disk</text>
      </svg>
    </div>

    <table class="exam-table">
      <thead><tr><th>Type</th><th>What can change</th><th>What stays unchanged</th><th>Example</th></tr></thead>
      <tbody>
        <tr><td><strong>Logical data independence</strong></td><td>Conceptual schema (add a column, add/split a table)</td><td>External schemas and application programs</td><td>Add <code>email</code> to <code>STUDENT</code>; Accounts view still works</td></tr>
        <tr><td><strong>Physical data independence</strong></td><td>Internal schema (new index, file organisation, move to SSD)</td><td>Conceptual schema and programs</td><td>Add a B+-tree index on <code>roll_no</code>; queries run faster without code changes</td></tr>
      </tbody>
    </table>
    <p><em>Logical data independence is harder to achieve than physical because applications depend closely on the logical structure.</em></p>

    <h3>Database Languages</h3>
    <ul>
      <li><strong>DDL (Data Definition Language):</strong> defines schemas — <code>CREATE</code>, <code>ALTER</code>, <code>DROP</code>, <code>TRUNCATE</code>. (In SQL, Elmasri's SDL and VDL are folded into DDL.)</li>
      <li><strong>DML (Data Manipulation Language):</strong> retrieves and modifies data — <code>SELECT</code>, <code>INSERT</code>, <code>UPDATE</code>, <code>DELETE</code>. Split into <em>procedural</em> (how to get data) and <em>declarative / non-procedural</em> (only what data, e.g. SQL).</li>
      <li><strong>DCL (Data Control Language):</strong> authorisation — <code>GRANT</code>, <code>REVOKE</code>.</li>
      <li><strong>TCL (Transaction Control Language):</strong> transaction boundaries — <code>COMMIT</code>, <code>ROLLBACK</code>, <code>SAVEPOINT</code>.</li>
    </ul>
  </div>
</div>

<div class="syllabus-section">
  <h2>Types of Databases</h2>
  <div class="unit">
    <p>Databases can be classified along several independent axes (a bank's core database can simultaneously be relational, multi-user, distributed and OLTP):</p>

    <h3>A. Based on Number of Users</h3>
    <ul>
      <li><strong>Single-user:</strong> one user at a time (e.g. MS Access on a PC, SQLite inside a mobile app).</li>
      <li><strong>Multi-user:</strong> many concurrent users — split into <em>Workgroup</em> (&lt;50 users in a department) and <em>Enterprise</em> (hundreds/thousands across an organisation, e.g. Nepal Telecom billing).</li>
    </ul>

    <h3>B. Based on Location (Number of Sites)</h3>
    <ul>
      <li><strong>Centralised:</strong> stored at one site; simple to secure but a single point of failure and bottleneck.</li>
      <li><strong>Distributed (DDB):</strong> spread across networked sites appearing as one database — <em>Homogeneous</em> (same DBMS everywhere) or <em>Heterogeneous / federated</em> (different DBMSs across sites).</li>
      <li><strong>Cloud (DBaaS):</strong> offered as a managed service (Amazon RDS, Azure SQL, Google Cloud SQL, MongoDB Atlas).</li>
    </ul>

    <h3>C. Based on Data Model</h3>
    <table class="exam-table">
      <thead><tr><th>Type</th><th>How data is organised</th><th>Example systems</th></tr></thead>
      <tbody>
        <tr><td>Hierarchical</td><td>Tree: each child has one parent (1:N)</td><td>IBM IMS</td></tr>
        <tr><td>Network</td><td>Graph of records and sets (M:N)</td><td>IDMS, CODASYL DBTG</td></tr>
        <tr><td>Relational</td><td>Tables related by key values</td><td>Oracle, MySQL, PostgreSQL</td></tr>
        <tr><td>Object-oriented</td><td>Objects with attributes, methods, inheritance</td><td>ObjectStore, db4o, Versant</td></tr>
        <tr><td>Object-relational</td><td>Tables + UDTs, inheritance, methods</td><td>PostgreSQL, Oracle, Db2</td></tr>
        <tr><td>Entity-Relationship</td><td>Conceptual design model (not storage)</td><td>Used at design stage</td></tr>
        <tr><td>Document (NoSQL)</td><td>JSON/BSON documents</td><td>MongoDB, CouchDB</td></tr>
        <tr><td>Key-value (NoSQL)</td><td>Key &rarr; value pairs</td><td>Redis, Amazon DynamoDB</td></tr>
        <tr><td>Wide-column (NoSQL)</td><td>Rows with flexible column families</td><td>Apache Cassandra, HBase</td></tr>
        <tr><td>Graph (NoSQL)</td><td>Nodes and edges</td><td>Neo4j, Amazon Neptune</td></tr>
      </tbody>
    </table>

    <h3>D. Based on Workload: OLTP vs OLAP</h3>
    <table class="exam-table">
      <thead><tr><th>Basis</th><th>OLTP (Operational)</th><th>OLAP / Data Warehouse (Analytical)</th></tr></thead>
      <tbody>
        <tr><td>Purpose</td><td>Run the business day to day (ATM, fee payment)</td><td>Analyse the business, support decisions (5-year trends)</td></tr>
        <tr><td>Data</td><td>Current, detailed</td><td>Historical, summarised, integrated</td></tr>
        <tr><td>Operations</td><td>Insert, update, delete, short reads</td><td>Complex read-only queries, aggregation</td></tr>
        <tr><td>Users</td><td>Clerks, customers (many)</td><td>Managers, analysts (few)</td></tr>
        <tr><td>Design</td><td>Normalised</td><td>Denormalised (star / snowflake schema)</td></tr>
      </tbody>
    </table>

    <h3>E. Other Classifications</h3>
    <ul>
      <li><strong>By content / application:</strong> traditional (text/numbers), multimedia, GIS, real-time &amp; active (triggers), spatial &amp; temporal, biological/genome, mobile/embedded (SQLite), in-memory (SAP HANA, Redis).</li>
      <li><strong>By cost &amp; licence:</strong> open-source/free (PostgreSQL, MySQL, SQLite, MariaDB) vs commercial/proprietary (Oracle, SQL Server, IBM Db2).</li>
      <li><strong>By purpose:</strong> general-purpose DBMS vs special-purpose DBMS (e.g. dedicated airline reservation systems).</li>
    </ul>
  </div>
</div>

<div class="syllabus-section">
  <h2>Characteristics of the Database Approach</h2>
  <div class="unit">
    <p>Elmasri identifies <strong>four main characteristics</strong> that distinguish the database approach from file processing:</p>
    <ol>
      <li><strong>Self-describing nature of a database system:</strong> the database stores both data and its complete schema/constraints (metadata) in the DBMS catalog, so the same DBMS software works for any domain.</li>
      <li><strong>Insulation between programs and data, and data abstraction:</strong>
        <ul>
          <li><em>Program-data independence:</em> file structures live in the catalog, not inside application code.</li>
          <li><em>Program-operation independence:</em> in object-based systems, a method's interface is separated from its implementation.</li>
          <li><em>Data abstraction:</em> users work with a conceptual data model hiding storage details.</li>
        </ul>
      </li>
      <li><strong>Support of multiple views of the data:</strong> a <strong>view</strong> is a virtual table showing only the subset or derived data a user group needs:
        <pre><code class="language-sql">CREATE VIEW accounts_view AS
SELECT roll_no, name, fees_due FROM student;</code></pre>
      </li>
      <li><strong>Sharing of data and multi-user transaction processing:</strong> concurrency control ensures simultaneous users (e.g. two clerks booking seats) never cause lost updates or double bookings.</li>
    </ol>

    <h3>Transaction Properties: ACID</h3>
    <p>A <strong>transaction</strong> is a logical unit of work containing one or more database reads/writes. The DBMS guarantees four <strong>ACID</strong> properties:</p>
    <table class="exam-table">
      <thead><tr><th>Property</th><th>Meaning</th><th>Example: transfer Rs. 5,000 from A to B</th></tr></thead>
      <tbody>
        <tr><td><strong>Atomicity</strong></td><td>All operations happen, or none do.</td><td>If the system crashes after debiting A, the debit is rolled back.</td></tr>
        <tr><td><strong>Consistency</strong></td><td>Moves the database from one valid state to another, obeying all constraints.</td><td>Total of A + B is the same before and after.</td></tr>
        <tr><td><strong>Isolation</strong></td><td>Concurrent transactions do not see each other's partial results.</td><td>Another user never sees A debited before B is credited.</td></tr>
        <tr><td><strong>Durability</strong></td><td>Once committed, changes survive later failures.</td><td>After "Transfer successful", a power cut does not undo it.</td></tr>
      </tbody>
    </table>

    <h3>Additional Characteristics</h3>
    <p>Persistence, integration with controlled redundancy, centrally enforced integrity constraints, fine-grained security/authorisation, declarative query language (SQL), backup and recovery, faithful representation of the miniworld, and support for large volumes over a long lifetime.</p>
  </div>
</div>

<div class="syllabus-section" style="margin-top: 50px;">
  <div class="topic-navigation">
    <div class="prev-topic">
      <a href="/syllabus/bt201co/database-dbms-rdbms-ordbms/">← Previous: 1.1 Database, DBMS, RDBMS, ORDBMS</a>
    </div>
    <div class="next-topic">
      <a href="/syllabus/bt201co/advantages-disadvantages-dbms/">Next: 1.3 Advantages and Disadvantages of DBMS →</a>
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
.diagram-box { background: var(--bg-secondary); padding: 16px; border-radius: 8px; margin: 18px 0; overflow-x: auto; }
.diagram-box svg { width: 100%; max-width: 760px; height: auto; display: block; margin: 0 auto; }
pre { background: var(--bg-secondary); padding: 15px; border-radius: 6px; overflow-x: auto; }
code { font-family: 'Courier New', Courier, monospace; }
</style>
