---
layout: default
title: "1.3 Advantages and Disadvantages of Using DBMS"
course_code: BT201CO
permalink: /syllabus/bt201co/advantages-disadvantages-dbms/
---
{% raw %}
<div class="syllabus-header">
  <h1>1.3 Advantages and Disadvantages of Using DBMS <small>(BT201CO)</small></h1>
</div>

<div class="syllabus-section">
  <h2>Advantages of Using a DBMS</h2>
  <div class="unit">
    <p>A DBMS eliminates the core problems of file-processing systems by bringing data definition, storage, access, sharing and protection under one controlled system (Elmasri Sec. 1.6 &amp; Date Ch. 1):</p>
    <ol>
      <li><strong>Controlling redundancy:</strong> each logical fact (student name, address) is stored once, saving space and duplicate update effort. Any deliberate <em>controlled redundancy</em> for performance is kept consistent by the DBMS.</li>
      <li><strong>Avoiding inconsistency:</strong> an update made once is immediately visible to every user, preventing conflicting copies.</li>
      <li><strong>Sharing of data:</strong> existing and new applications share the same repository without creating new files.</li>
      <li><strong>Restricting unauthorised access (security):</strong> the DBA creates accounts and grants fine-grained privileges (e.g. students see only their own marks; only exam staff edit marks).</li>
      <li><strong>Providing persistent storage for program objects:</strong> OODBMSs and ORDBMSs store complex objects directly, reducing the impedance mismatch.</li>
      <li><strong>Efficient query processing:</strong> indexes (B+-trees, hashing), buffering, caching and a query optimiser choose fast execution plans.</li>
      <li><strong>Backup and recovery:</strong> logs and backups restore the database after hardware or software failures, guaranteeing atomicity and durability.</li>
      <li><strong>Multiple user interfaces:</strong> SQL for casual/technical users, APIs (JDBC, ODBC, Python DB-API) for programmers, menus/forms for naive users, and web/natural-language interfaces.</li>
      <li><strong>Representing complex relationships:</strong> naturally models many-to-many and multi-entity links (students, courses, teachers, sections).</li>
      <li><strong>Enforcing integrity constraints:</strong> data types, primary/foreign keys, <code>NOT NULL</code> and <code>CHECK</code> rules are declared once and enforced on every update.</li>
      <li><strong>Inferencing and actions with rules and triggers:</strong> triggers fire automatically on events (e.g. alerting when attendance drops below 80%) and stored procedures centralise business logic.</li>
      <li><strong>Concurrency control:</strong> many users work simultaneously without lost updates or inconsistent reads.</li>
      <li><strong>Enforcing standards:</strong> the DBA can enforce naming conventions, data formats and documentation standards across departments.</li>
      <li><strong>Reduced application development time:</strong> data definition, storage and access are already handled, so new reports and apps are built much faster.</li>
      <li><strong>Flexibility:</strong> schemas can evolve (adding columns or tables) without breaking existing applications thanks to data independence.</li>
      <li><strong>Availability of up-to-date information:</strong> updates become visible immediately — essential for banking and reservations.</li>
      <li><strong>Economies of scale:</strong> consolidating data into one well-managed server avoids duplicated effort across departments.</li>
      <li><strong>Balancing conflicting requirements (Date):</strong> the DBA can tune the system to give the best overall service across competing departmental needs.</li>
    </ol>
  </div>
</div>

<div class="syllabus-section">
  <h2>Disadvantages of Using a DBMS</h2>
  <div class="unit">
    <p>The generality and protection of a DBMS come at the price of cost, complexity and runtime overhead:</p>
    <ol>
      <li><strong>High initial investment:</strong> costs for commercial licences (Oracle, SQL Server), powerful server hardware, storage, networking and training.</li>
      <li><strong>Complexity:</strong> a DBMS is complex software; poor design can cause severe performance or reliability failures.</li>
      <li><strong>Size:</strong> requires substantial disk space and RAM to run efficiently.</li>
      <li><strong>Cost of staff:</strong> hiring and retaining skilled DBAs and database developers.</li>
      <li><strong>Cost of conversion:</strong> migrating legacy files and rewriting applications takes time and money.</li>
      <li><strong>Generality overhead (performance):</strong> a general-purpose DBMS may run slower on a single narrow task than a custom file program.</li>
      <li><strong>Overhead of protection features:</strong> logging, locking, security checks and integrity validation consume CPU and storage on every update.</li>
      <li><strong>Higher impact of failure:</strong> centralisation means a database server outage can halt every dependent application; replication and recovery planning become critical.</li>
      <li><strong>Vendor dependence:</strong> proprietary SQL extensions and features can lock an organisation into one vendor.</li>
    </ol>
  </div>
</div>

<div class="syllabus-section">
  <h2>When NOT to Use a DBMS (Elmasri Sec. 1.7)</h2>
  <div class="unit">
    <p>A conventional file system or custom program is often better when:</p>
    <ul>
      <li>The database and applications are <strong>simple, well defined and not expected to change</strong>.</li>
      <li>There are <strong>stringent real-time requirements</strong> that DBMS overhead cannot meet (e.g. industrial control systems).</li>
      <li>The system is <strong>embedded with limited storage</strong> where a full DBMS will not fit (lightweight engines like SQLite are often used instead).</li>
      <li>There is <strong>no multi-user access</strong> to the data.</li>
      <li>The data has a <strong>special structure</strong> that the DBMS data model cannot represent well.</li>
    </ul>

    <h3>Advantages vs Disadvantages at a Glance</h3>
    <table class="exam-table">
      <thead><tr><th>Advantages</th><th>Disadvantages</th></tr></thead>
      <tbody>
        <tr><td>Controlled redundancy and consistency</td><td>High cost of software, hardware, training</td></tr>
        <tr><td>Data sharing and concurrency</td><td>Complexity of design and administration</td></tr>
        <tr><td>Security and authorisation</td><td>Large size, needs more resources</td></tr>
        <tr><td>Integrity constraints enforced</td><td>Generality and protection overhead</td></tr>
        <tr><td>Backup and recovery</td><td>Cost of converting from file systems</td></tr>
        <tr><td>Data independence, flexibility</td><td>Failure of the central database affects everyone</td></tr>
        <tr><td>Fast development with SQL</td><td>Skilled staff needed (DBA)</td></tr>
      </tbody>
    </table>
  </div>
</div>

<div class="syllabus-section" style="margin-top: 50px;">
  <div class="topic-navigation">
    <div class="prev-topic">
      <a href="/syllabus/bt201co/database-system-types-characteristics/">← Previous: 1.2 Database System, Types and Characteristics</a>
    </div>
    <div class="next-topic">
      <a href="/syllabus/bt201co/unit1-review/">Next: Unit 1 Review →</a>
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
