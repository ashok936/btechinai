---
layout: default
title: "2.3 Database Languages and Interfaces"
course_code: BT201CO
permalink: /syllabus/bt201co/database-languages-interfaces/
---
{% raw %}
<div class="syllabus-header">
  <h1>2.3 Database Languages and Interfaces <small>(BT201CO)</small></h1>
</div>

<div class="syllabus-section">
  <h2>Database Languages</h2>
  <div class="unit">
    <p>SQL is one unified language, but its statements fall into four main groups based on what they do:</p>
    <table class="exam-table">
      <thead><tr><th>Group</th><th>Full name</th><th>Purpose</th><th>Commands</th><th>NIET example</th></tr></thead>
      <tbody>
        <tr>
          <td><strong>DDL</strong></td>
          <td>Data Definition Language</td>
          <td>Define and change the <strong>schema</strong></td>
          <td><code>CREATE</code>, <code>ALTER</code>, <code>DROP</code>, <code>TRUNCATE</code>, <code>RENAME</code></td>
          <td><code>CREATE TABLE course (...)</code></td>
        </tr>
        <tr>
          <td><strong>DML</strong></td>
          <td>Data Manipulation Language</td>
          <td>Read and change the <strong>data (instance)</strong></td>
          <td><code>SELECT</code>, <code>INSERT</code>, <code>UPDATE</code>, <code>DELETE</code></td>
          <td><code>UPDATE student SET phone = '9800000000' WHERE roll_no = 'AI-01';</code></td>
        </tr>
        <tr>
          <td><strong>DCL</strong></td>
          <td>Data Control Language</td>
          <td>Give and take away <strong>permissions</strong></td>
          <td><code>GRANT</code>, <code>REVOKE</code></td>
          <td><code>GRANT SELECT ON marks TO exam_staff;</code></td>
        </tr>
        <tr>
          <td><strong>TCL</strong></td>
          <td>Transaction Control Language</td>
          <td>Group changes into a <strong>transaction</strong></td>
          <td><code>COMMIT</code>, <code>ROLLBACK</code>, <code>SAVEPOINT</code></td>
          <td>Fee payment: insert receipt &amp; update dues, then <code>COMMIT</code></td>
        </tr>
      </tbody>
    </table>

    <p>Some textbooks also list <strong>DQL (Data Query Language)</strong> containing only <code>SELECT</code>, and divide DML into <strong>procedural DML</strong> (specifies <em>how</em> to retrieve records one by one, as in the network model) and <strong>non-procedural / declarative DML</strong> (specifies only <em>what</em> data is wanted, as in SQL).</p>
    <p><em>Common exam trap:</em> <code>TRUNCATE</code> is <strong>DDL</strong> (it resets the table structure/storage quickly without row-by-row logging), whereas <code>DELETE</code> is <strong>DML</strong>.</p>

    <h3>Worked Transaction (TCL) in PostgreSQL</h3>
    <pre><code class="language-sql">BEGIN;
INSERT INTO fee_payment (receipt_no, roll_no, amount) VALUES ('R-1024', 'AI-01', 45000);
UPDATE student_due SET due = due - 45000 WHERE roll_no = 'AI-01';
COMMIT;      -- both changes saved together
-- if anything fails before COMMIT: ROLLBACK; and neither change is saved</code></pre>
  </div>
</div>

<div class="syllabus-section">
  <h2>Database Interfaces</h2>
  <div class="unit">
    <p>A <strong>database interface</strong> is how a user or program communicates with the DBMS. Different user groups rely on different interfaces:</p>
    <table class="exam-table">
      <thead><tr><th>Interface</th><th>Who uses it</th><th>Example</th></tr></thead>
      <tbody>
        <tr><td><strong>Command-line / query interface</strong></td><td>DBAs, developers</td><td><code>psql</code>, <code>mysql</code> shell, SQL*Plus</td></tr>
        <tr><td><strong>GUI / graphical tools</strong></td><td>Developers, analysts</td><td>pgAdmin, DBeaver, MySQL Workbench</td></tr>
        <tr><td><strong>Menu-based</strong></td><td>Casual users</td><td>Bank teller screen: pick "Deposit" from a menu</td></tr>
        <tr><td><strong>Forms-based</strong></td><td>Data entry staff</td><td>Online admission form that inserts a row</td></tr>
        <tr><td><strong>Natural language / voice</strong></td><td>Casual users</td><td>"Show my last 5 transactions" in a bank chatbot; text-to-SQL with an LLM</td></tr>
        <tr><td><strong>Application programming interface (API)</strong></td><td>Programs</td><td>JDBC, ODBC, Python <code>psycopg2</code>, ORMs like Django</td></tr>
        <tr><td><strong>Interfaces for the DBA</strong></td><td>DBA</td><td>Commands for creating users, backups, tuning</td></tr>
      </tbody>
    </table>
  </div>
</div>

<div class="syllabus-section" style="margin-top: 50px;">
  <div class="topic-navigation">
    <div class="prev-topic">
      <a href="/syllabus/bt201co/dbms-architecture-data-independence/">← Previous: 2.2 DBMS Architecture and Data Independence</a>
    </div>
    <div class="next-topic">
      <a href="/syllabus/bt201co/relationships-cardinality-data-dictionary/">Next: 2.4 Degree of Relationship, Cardinality and Data Dictionary →</a>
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
