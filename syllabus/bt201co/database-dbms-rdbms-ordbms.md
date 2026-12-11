---
layout: default
title: "1.1 Definition of Database, DBMS, RDBMS, ORDBMS"
course_code: BT201CO
permalink: /syllabus/bt201co/database-dbms-rdbms-ordbms/
---
{% raw %}
<div class="syllabus-header">
  <h1>1.1 Definition of Database, DBMS, RDBMS, ORDBMS <small>(BT201CO)</small></h1>
</div>

<div class="syllabus-section">
  <h2>Data, Information, Metadata and the Database</h2>
  <div class="unit">
    <p>A <strong>database</strong> is an organised, persistent collection of related data that represents part of the real world and is shared by many users and programs. Throughout this unit, we use <strong>NIET's student information system</strong> (students, programs, courses, enrolments and marks) as a running example.</p>

    <h3>Data</h3>
    <p><strong>Data</strong> are known facts that can be recorded and that have implicit meaning (Elmasri). Examples: <code>Ram Sharma</code>, <code>9841XXXXXX</code>, <code>78</code>, <code>2026-11-18</code>. On its own, <code>78</code> means nothing; we do not know if it is marks, weight or a room number.</p>
    <ul>
      <li><strong>Structured:</strong> fits a fixed format of rows and columns (student records, bank transactions).</li>
      <li><strong>Semi-structured:</strong> has tags or keys but no rigid schema (JSON, XML, email headers).</li>
      <li><strong>Unstructured:</strong> no predefined model (images, audio, scanned answer sheets, free text).</li>
    </ul>

    <h3>Information</h3>
    <p><strong>Information</strong> is data that has been processed, organised or put in context so that it is useful for decision-making. Data is the raw input; information is the meaningful output.</p>
    <table class="exam-table">
      <thead><tr><th>Data</th><th>Information</th></tr></thead>
      <tbody>
        <tr><td>Raw, unprocessed facts</td><td>Processed, organised facts</td></tr>
        <tr><td>No context on its own</td><td>Has context and meaning</td></tr>
        <tr><td>e.g. 78, 65, 82, 40</td><td>e.g. "Average DBMS mark of Section A is 66.25; one student is at risk of failing"</td></tr>
        <tr><td>Input to processing</td><td>Output of processing; basis for decisions</td></tr>
      </tbody>
    </table>

    <h3>Metadata</h3>
    <p><strong>Metadata</strong> is "data about data": the description of the structure, types, constraints and meaning of the stored data. Example: "Table <code>Student</code> has columns <code>roll_no</code> (integer, primary key), <code>name</code> (varchar 50), <code>program</code> (one of BEX, BEB, BTAI)". In a DBMS the metadata is stored in the <strong>system catalog</strong> or <strong>data dictionary</strong> (the <em>self-describing</em> nature of a database).</p>

    <h3>Definitions of a Database</h3>
    <ul>
      <li><strong>Elmasri &amp; Navathe:</strong> A database is a <em>collection of related data</em> with three implicit properties: (1) it represents some aspect of the real world, called the <strong>miniworld</strong> or <strong>Universe of Discourse (UoD)</strong>; (2) it is a <strong>logically coherent</strong> collection of data with inherent meaning; (3) it is <strong>designed, built and populated for a specific purpose</strong> with an intended group of users and applications.</li>
      <li><strong>C. J. Date:</strong> A database is a collection of <strong>persistent data</strong> used by the application systems of some given enterprise. <em>Persistent</em> means the data stays after the program that created it ends, until explicitly removed.</li>
      <li><strong>Silberschatz, Korth &amp; Sudarshan:</strong> The collection of data, usually referred to as the database, contains information relevant to an enterprise.</li>
      <li><strong>Working definition for exams:</strong> A database is a shared, integrated, persistent collection of logically related data, together with its description (metadata), designed to meet the information needs of an organisation.</li>
    </ul>

    <h3>Real-world Examples</h3>
    <ul>
      <li><strong>College:</strong> students, teachers, courses, enrolment, attendance, exam results (NIET / Purbanchal University).</li>
      <li><strong>Bank:</strong> customers, accounts, loans, transactions (ATM withdrawals).</li>
      <li><strong>Airline / bus booking:</strong> flights, seats, reservations, payments.</li>
      <li><strong>Hospital:</strong> patients, doctors, appointments, prescriptions, lab results.</li>
      <li><strong>E-commerce:</strong> products, inventory, carts, orders, deliveries (Daraz, Amazon).</li>
      <li><strong>Telecom &amp; Social media:</strong> subscribers, call detail records, recharges, users, posts, likes, friend graphs.</li>
    </ul>
  </div>
</div>

<div class="syllabus-section">
  <h2>Database Management System (DBMS)</h2>
  <div class="unit">
    <p>A <strong>DBMS</strong> is the general-purpose software that sits between users/programs and the stored data, and handles defining, storing, retrieving, updating, sharing and protecting that data.</p>
    <ul>
      <li><strong>Silberschatz:</strong> A collection of interrelated data and a set of programs to access those data, aiming to store and retrieve database information in a way that is both <strong>convenient</strong> and <strong>efficient</strong>.</li>
      <li><strong>Elmasri:</strong> A <strong>general-purpose software system</strong> that facilitates <em>defining, constructing, manipulating</em> and <em>sharing</em> databases among various users and applications.</li>
      <li><strong>Date:</strong> A layer of software between the physical database and users that <strong>shields users from hardware-level details</strong>.</li>
    </ul>

    <h3>Functions of a DBMS</h3>
    <ol>
      <li><strong>Defining:</strong> specifying data types, structures and constraints (stored in the catalog) using DDL, e.g. <code>CREATE TABLE</code>.</li>
      <li><strong>Constructing:</strong> storing the initial data on a storage medium controlled by the DBMS.</li>
      <li><strong>Manipulating:</strong> querying, updating and generating reports using DML, e.g. <code>SELECT</code>, <code>INSERT</code>, <code>UPDATE</code>, <code>DELETE</code>.</li>
      <li><strong>Sharing:</strong> letting many users and programs access the database concurrently (concurrency control).</li>
      <li><strong>Protecting:</strong> <em>system protection</em> against hardware/software failure (backup &amp; recovery) and <em>security protection</em> against unauthorised access.</li>
      <li><strong>Maintaining:</strong> allowing the system to evolve as requirements change over a long life.</li>
    </ol>
    <p>Additional DBMS services include ACID transaction management, integrity enforcement, query processing and optimisation, data dictionary management, authorisation, and data independence.</p>

    <h3>Popular DBMS Products</h3>
    <table class="exam-table">
      <thead><tr><th>Category</th><th>Examples</th></tr></thead>
      <tbody>
        <tr><td>Commercial relational</td><td>Oracle Database, Microsoft SQL Server, IBM Db2</td></tr>
        <tr><td>Open-source relational</td><td>MySQL, MariaDB, PostgreSQL, SQLite</td></tr>
        <tr><td>Desktop</td><td>Microsoft Access, LibreOffice Base</td></tr>
        <tr><td>NoSQL</td><td>MongoDB (document), Redis (key-value), Cassandra (wide-column), Neo4j (graph)</td></tr>
      </tbody>
    </table>

    <h3>Before the DBMS: File-Processing System Problems</h3>
    <p>In a traditional <strong>file-processing system</strong>, each department keeps its own files and programs (e.g. separate admission, exam and accounts files). Silberschatz highlights seven major drawbacks:</p>
    <ol>
      <li><strong>Data redundancy and inconsistency:</strong> duplicating student records wastes storage and causes copies to disagree when only one is updated.</li>
      <li><strong>Difficulty in accessing data:</strong> every new ad-hoc question requires writing a new program.</li>
      <li><strong>Data isolation:</strong> data is scattered across different files and formats, making combination hard.</li>
      <li><strong>Integrity problems:</strong> rules like "marks between 0 and 100" are buried in program code rather than declared once.</li>
      <li><strong>Atomicity problems:</strong> crashes mid-transfer (e.g. debiting account A without crediting B) leave partial updates.</li>
      <li><strong>Concurrent-access anomalies:</strong> two simultaneous withdrawals can overwrite each other (lost update).</li>
      <li><strong>Security problems:</strong> hard to grant fine-grained access (e.g. accounts sees fees but not marks).</li>
    </ol>

    <h3>File System vs DBMS</h3>
    <table class="exam-table">
      <thead><tr><th>Basis</th><th>File-processing system</th><th>DBMS</th></tr></thead>
      <tbody>
        <tr><td>Data storage</td><td>Separate files per application</td><td>One integrated, shared database</td></tr>
        <tr><td>Redundancy</td><td>High, uncontrolled</td><td>Controlled and minimised</td></tr>
        <tr><td>Consistency</td><td>Copies drift apart</td><td>Maintained by integrity rules</td></tr>
        <tr><td>Data access</td><td>New program per query</td><td>Ad-hoc queries with SQL</td></tr>
        <tr><td>Data description</td><td>Inside each program</td><td>Stored once in the catalog (metadata)</td></tr>
        <tr><td>Program-data independence</td><td>None: change the file, change the program</td><td>Yes: logical and physical independence</td></tr>
        <tr><td>Concurrency</td><td>Not handled, anomalies occur</td><td>Concurrency control (locking, timestamps)</td></tr>
        <tr><td>Crash recovery</td><td>Little or none</td><td>Logs, backup and recovery</td></tr>
        <tr><td>Security</td><td>Only OS file permissions</td><td>Fine-grained authorisation (GRANT/REVOKE, views)</td></tr>
        <tr><td>Integrity constraints</td><td>Hard-coded in programs</td><td>Declared once, enforced by DBMS</td></tr>
        <tr><td>Cost and complexity</td><td>Low</td><td>Higher (software, hardware, trained staff)</td></tr>
        <tr><td>Best for</td><td>Small, simple, single-user data</td><td>Large, shared, long-lived data</td></tr>
      </tbody>
    </table>
  </div>
</div>

<div class="syllabus-section">
  <h2>Relational DBMS (RDBMS)</h2>
  <div class="unit">
    <p>An <strong>RDBMS</strong> is a DBMS based on <strong>E. F. Codd's relational model (1970)</strong>, in which all data is stored and seen as <strong>relations (tables)</strong> and manipulated with set-based, <strong>declarative</strong> queries (say <em>what</em> you want, not <em>how</em> to navigate pointers), usually through SQL. IBM's System R and UC Berkeley's Ingres were the first prototypes; Oracle released the first commercial SQL RDBMS in 1979.</p>

    <h3>Relational Terminology</h3>
    <table class="exam-table">
      <thead><tr><th>Formal term</th><th>Informal (SQL) term</th><th>Meaning</th></tr></thead>
      <tbody>
        <tr><td>Relation</td><td>Table</td><td>A set of tuples with the same attributes</td></tr>
        <tr><td>Tuple</td><td>Row / record</td><td>One fact, e.g. one student</td></tr>
        <tr><td>Attribute</td><td>Column / field</td><td>A named property, e.g. <code>name</code></td></tr>
        <tr><td>Domain</td><td>Data type + allowed values</td><td>Set of atomic values an attribute may take, e.g. marks 0–100</td></tr>
        <tr><td>Degree (arity)</td><td>Number of columns</td><td>e.g. <code>STUDENT</code> has degree 4</td></tr>
        <tr><td>Cardinality</td><td>Number of rows</td><td>e.g. 480 students</td></tr>
        <tr><td>Relation schema</td><td>Table definition</td><td><code>STUDENT(roll_no, name, program, city)</code></td></tr>
        <tr><td>Relation instance (state)</td><td>Table contents at a moment</td><td>The rows stored right now</td></tr>
      </tbody>
    </table>

    <p><strong>Example relation <code>STUDENT</code></strong> (degree 4, cardinality 3):</p>
    <table class="exam-table">
      <thead><tr><th>roll_no</th><th>name</th><th>program</th><th>city</th></tr></thead>
      <tbody>
        <tr><td>101</td><td>Sita Karki</td><td>BEX</td><td>Lalitpur</td></tr>
        <tr><td>102</td><td>Hari Thapa</td><td>BEB</td><td>Kathmandu</td></tr>
        <tr><td>103</td><td>Anju Rai</td><td>BTAI</td><td>Bhaktapur</td></tr>
      </tbody>
    </table>

    <h3>Properties of a Relation &amp; Keys</h3>
    <ol>
      <li>Each cell holds a single <strong>atomic</strong> value (First Normal Form).</li>
      <li>Each attribute has a distinct name, and all values in a column come from the same domain.</li>
      <li>Row order and column order do not matter in theory, and no two rows are identical (a relation is a <em>set</em>).</li>
    </ol>
    <ul>
      <li><strong>Super key:</strong> any set of attributes that uniquely identifies a tuple, e.g. <code>{roll_no}</code>, <code>{roll_no, name}</code>.</li>
      <li><strong>Candidate key:</strong> a <em>minimal</em> super key (no attribute can be removed), e.g. <code>{roll_no}</code>, <code>{email}</code>.</li>
      <li><strong>Primary key:</strong> the candidate key chosen by the designer; cannot be NULL.</li>
      <li><strong>Alternate key:</strong> a candidate key not chosen as primary.</li>
      <li><strong>Foreign key:</strong> an attribute referencing the primary key of another relation (enforces <strong>referential integrity</strong>).</li>
    </ul>

    <h3>Codd's 12 Rules (1985)</h3>
    <p>Numbered 0 to 12 (13 rules in total), these form a yardstick for a <em>fully relational</em> system:</p>
    <table class="exam-table">
      <thead><tr><th>#</th><th>Rule</th><th>Meaning in plain words</th></tr></thead>
      <tbody>
        <tr><td>0</td><td>Foundation rule</td><td>The system must manage its databases entirely through its relational capabilities.</td></tr>
        <tr><td>1</td><td>Information rule</td><td>All information, including metadata, is represented explicitly as values in tables.</td></tr>
        <tr><td>2</td><td>Guaranteed access rule</td><td>Every value is reachable by table name + primary key value + column name.</td></tr>
        <tr><td>3</td><td>Systematic treatment of NULLs</td><td>NULL represents missing or inapplicable data, distinct from zero or blank, handled uniformly.</td></tr>
        <tr><td>4</td><td>Dynamic online catalog</td><td>The catalog (metadata) is itself stored as tables and queried with the same language as user data.</td></tr>
        <tr><td>5</td><td>Comprehensive data sublanguage</td><td>At least one language (e.g. SQL) supports DDL, DML, views, integrity, authorisation and transactions.</td></tr>
        <tr><td>6</td><td>View updating rule</td><td>All views that are theoretically updatable must be updatable by the system.</td></tr>
        <tr><td>7</td><td>High-level insert, update, delete</td><td>Insert, update and delete work on <em>sets</em> of rows, not only one row at a time.</td></tr>
        <tr><td>8</td><td>Physical data independence</td><td>Changes in storage structures or access methods do not require changes to applications.</td></tr>
        <tr><td>9</td><td>Logical data independence</td><td>Information-preserving changes to tables (e.g. splitting a table) do not break applications.</td></tr>
        <tr><td>10</td><td>Integrity independence</td><td>Integrity constraints are defined in the catalog, not in application programs.</td></tr>
        <tr><td>11</td><td>Distribution independence</td><td>Users need not know whether data is stored in one place or distributed.</td></tr>
        <tr><td>12</td><td>Non-subversion rule</td><td>A low-level (record-at-a-time) interface cannot bypass integrity rules or security.</td></tr>
      </tbody>
    </table>

    <h3>DBMS vs RDBMS</h3>
    <table class="exam-table">
      <thead><tr><th>Basis</th><th>DBMS (general / early)</th><th>RDBMS</th></tr></thead>
      <tbody>
        <tr><td>Data storage</td><td>Files, hierarchical or network structures</td><td>Tables (relations)</td></tr>
        <tr><td>Relationships</td><td>Pointers or none</td><td>Through keys (primary/foreign)</td></tr>
        <tr><td>Normalisation</td><td>Not supported</td><td>Supported</td></tr>
        <tr><td>Integrity constraints</td><td>Limited</td><td>Entity, referential, domain constraints enforced</td></tr>
        <tr><td>Users</td><td>Often single user</td><td>Multi-user, client-server</td></tr>
        <tr><td>Query language</td><td>Navigational or proprietary</td><td>Declarative SQL</td></tr>
        <tr><td>Codd's rules</td><td>Not followed</td><td>Follows most of them</td></tr>
        <tr><td>Examples</td><td>File systems, early IMS, dBase</td><td>Oracle, MySQL, PostgreSQL, SQL Server</td></tr>
      </tbody>
    </table>
    <p><em>Note: every RDBMS is a DBMS, but not every DBMS is relational.</em></p>
  </div>
</div>

<div class="syllabus-section">
  <h2>Object-Relational DBMS (ORDBMS)</h2>
  <div class="unit">
    <p>An <strong>ORDBMS</strong> is a relational DBMS extended with object-oriented features (user-defined types, inheritance, methods, complex and nested values) while keeping tables, SQL and the relational foundation. Standardised in <strong>SQL:1999 (SQL3)</strong>.</p>

    <h3>Why ORDBMS Was Needed</h3>
    <p>Plain relational tables hold only simple atomic values. Modern applications need complex data — CAD/CAM drawings, multimedia (images/audio/video), GIS polygons, medical images/ECG waveforms, and nested records. Forcing complex objects into flat tables causes the <strong>impedance mismatch</strong>. Pure OODBMSs (ObjectStore, Versant, db4o) lacked SQL maturity; ORDBMS is the middle path.</p>

    <h3>Stonebraker's Classification</h3>
    <table class="exam-table">
      <thead><tr><th></th><th>No query needed</th><th>Query needed</th></tr></thead>
      <tbody>
        <tr><td><strong>Simple data</strong></td><td>File system</td><td>RDBMS</td></tr>
        <tr><td><strong>Complex data</strong></td><td>OODBMS</td><td>ORDBMS</td></tr>
      </tbody>
    </table>

    <h3>Key Features of an ORDBMS</h3>
    <ol>
      <li><strong>User-defined types (UDTs) / structured types:</strong> custom composite types such as <code>address_t</code>.</li>
      <li><strong>Type inheritance:</strong> subtypes inherit attributes and methods (<code>Student UNDER Person</code>).</li>
      <li><strong>Table inheritance:</strong> querying a supertable also returns subtable rows.</li>
      <li><strong>Methods / user-defined functions (UDFs):</strong> behaviour attached to types (e.g. <code>age()</code>).</li>
      <li><strong>Collection types:</strong> arrays and multisets (nested, non-first-normal-form attributes).</li>
      <li><strong>Large objects (LOBs):</strong> <code>BLOB</code> for binary media, <code>CLOB</code> for long text.</li>
      <li><strong>Object identity (OID) and reference types (<code>REF</code>):</strong> object pointers between rows.</li>
      <li><strong>Extensible indexing and operators:</strong> e.g. spatial indexes in PostGIS, full-text indexes.</li>
    </ol>

    <h3>SQL Examples</h3>
    <p>Structured type and inheritance (SQL:1999 style):</p>
    <pre><code class="language-sql">CREATE TYPE Person AS (
    name    VARCHAR(30),
    address VARCHAR(50)
) NOT FINAL;

CREATE TYPE Student UNDER Person (
    program  VARCHAR(10),
    semester INT
) NOT FINAL;

CREATE TABLE people   OF Person;
CREATE TABLE students OF Student UNDER people;</code></pre>

    <p>Composite attribute and array (PostgreSQL syntax):</p>
    <pre><code class="language-sql">CREATE TYPE address_t AS (street VARCHAR(30), city VARCHAR(20), ward INT);

CREATE TABLE teacher (
    tid     INT PRIMARY KEY,
    name    VARCHAR(50),
    address address_t,          -- structured type
    phones  VARCHAR(15)[]       -- array: many phone numbers in one column
);

SELECT name, (address).city, phones[1] FROM teacher;</code></pre>
    <p><code>NOT FINAL</code> allows creating subtypes; <code>(address).city</code> reaches inside the composite value.</p>

    <h3>RDBMS vs ORDBMS vs OODBMS</h3>
    <table class="exam-table">
      <thead><tr><th>Basis</th><th>RDBMS</th><th>ORDBMS</th><th>OODBMS</th></tr></thead>
      <tbody>
        <tr><td>Data model</td><td>Relations of atomic values</td><td>Relations + objects</td><td>Objects and classes</td></tr>
        <tr><td>Data types</td><td>Built-in simple types</td><td>Built-in + user-defined, complex, nested</td><td>Any class</td></tr>
        <tr><td>Inheritance</td><td>No</td><td>Yes (types and tables)</td><td>Yes</td></tr>
        <tr><td>Methods</td><td>Stored procedures only</td><td>Methods on types, UDFs</td><td>Methods in classes</td></tr>
        <tr><td>Query language</td><td>SQL</td><td>Extended SQL (SQL:1999+)</td><td>OQL or programming-language API</td></tr>
        <tr><td>Complex data (images, maps)</td><td>Poor</td><td>Good</td><td>Good</td></tr>
        <tr><td>Maturity and tool support</td><td>Very high</td><td>High</td><td>Lower</td></tr>
        <tr><td>Examples</td><td>MySQL, SQL Server</td><td>PostgreSQL, Oracle, IBM Db2</td><td>ObjectStore, db4o, Versant</td></tr>
      </tbody>
    </table>

    <p><strong>Advantages:</strong> reuse of types and methods; natural modelling of complex entities; preserves SQL and relational tools; fewer joins for nested data.<br>
    <strong>Drawbacks:</strong> more complex to learn and design; vendor differences in object features; nested values can complicate relational simplicity.</p>
  </div>
</div>

<div class="syllabus-section" style="margin-top: 50px;">
  <div class="topic-navigation">
    <div class="prev-topic"></div>
    <div class="next-topic">
      <a href="/syllabus/bt201co/database-system-types-characteristics/">Next: 1.2 Database System, Types and Characteristics →</a>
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
pre { background: var(--bg-secondary); padding: 15px; border-radius: 6px; overflow-x: auto; }
code { font-family: 'Courier New', Courier, monospace; }
</style>
