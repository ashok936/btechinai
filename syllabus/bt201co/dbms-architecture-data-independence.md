---
layout: default
title: "2.2 DBMS Architecture and Data Independence"
course_code: BT201CO
permalink: /syllabus/bt201co/dbms-architecture-data-independence/
---
{% raw %}
<div class="syllabus-header">
  <h1>2.2 DBMS Architecture and Data Independence <small>(BT201CO)</small></h1>
</div>

<div class="syllabus-section">
  <h2>The Three-Schema (ANSI/SPARC) Architecture</h2>
  <div class="unit">
    <p>Proposed by <strong>ANSI/SPARC in 1975</strong>, the three-schema architecture splits a database description into three levels to <strong>separate how users see the data from how it is stored</strong>, so each can change without breaking the other.</p>

    <div class="diagram-box">
      <svg viewBox="0 0 780 330" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Three-schema architecture for NIET student database">
        <defs>
          <marker id="arr2" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
            <path d="M 0 1 L 10 5 L 0 9 z" fill="#64748b"/>
          </marker>
        </defs>
        <text x="15" y="48" font-size="13" font-weight="700" fill="currentColor">External level</text>
        <text x="15" y="64" font-size="11" fill="#64748b">many views</text>

        <rect x="165" y="20" width="145" height="56" rx="8" fill="#f8fafc" stroke="#94a3b8" stroke-width="1.5"/>
        <text x="237" y="43" text-anchor="middle" font-size="12" font-weight="700" fill="#0f172a">Accounts view</text>
        <text x="237" y="61" text-anchor="middle" font-size="11" fill="#475569">name, fee due</text>

        <rect x="330" y="20" width="145" height="56" rx="8" fill="#f8fafc" stroke="#94a3b8" stroke-width="1.5"/>
        <text x="402" y="43" text-anchor="middle" font-size="12" font-weight="700" fill="#0f172a">Exam view</text>
        <text x="402" y="61" text-anchor="middle" font-size="11" fill="#475569">course, marks</text>

        <rect x="495" y="20" width="145" height="56" rx="8" fill="#f8fafc" stroke="#94a3b8" stroke-width="1.5"/>
        <text x="567" y="43" text-anchor="middle" font-size="12" font-weight="700" fill="#0f172a">Student portal</text>
        <text x="567" y="61" text-anchor="middle" font-size="11" fill="#475569">own marks, dues</text>

        <line x1="237" y1="76" x2="237" y2="118" stroke="#64748b" stroke-width="1.5" marker-end="url(#arr2)"/>
        <line x1="402" y1="76" x2="402" y2="118" stroke="#64748b" stroke-width="1.5" marker-end="url(#arr2)"/>
        <line x1="567" y1="76" x2="567" y2="118" stroke="#64748b" stroke-width="1.5" marker-end="url(#arr2)"/>
        <text x="15" y="98" font-size="11" fill="#475569">external/conceptual</text>
        <text x="15" y="112" font-size="11" fill="#475569">mapping</text>

        <text x="15" y="148" font-size="13" font-weight="700" fill="currentColor">Conceptual level</text>
        <text x="15" y="164" font-size="11" fill="#64748b">one schema</text>
        <rect x="165" y="122" width="475" height="54" rx="8" fill="#eff6ff" stroke="#2563eb" stroke-width="2"/>
        <text x="402" y="144" text-anchor="middle" font-size="13" font-weight="700" fill="#1e3a8a">Conceptual schema</text>
        <text x="402" y="162" text-anchor="middle" font-size="11" fill="#1e40af">STUDENT, COURSE, ENROLLS, FEE + all keys and constraints</text>

        <line x1="402" y1="176" x2="402" y2="216" stroke="#64748b" stroke-width="1.5" marker-end="url(#arr2)"/>
        <text x="15" y="198" font-size="11" fill="#475569">conceptual/internal</text>
        <text x="15" y="212" font-size="11" fill="#475569">mapping</text>

        <text x="15" y="244" font-size="13" font-weight="700" fill="currentColor">Internal level</text>
        <text x="15" y="260" font-size="11" fill="#64748b">storage on disk</text>
        <rect x="165" y="220" width="475" height="48" rx="8" fill="#f8fafc" stroke="#94a3b8" stroke-width="1.5"/>
        <text x="402" y="241" text-anchor="middle" font-size="13" font-weight="700" fill="#0f172a">Internal schema</text>
        <text x="402" y="258" text-anchor="middle" font-size="11" fill="#475569">Heap files in 8 KB pages, B+ tree index on roll_no</text>

        <line x1="402" y1="268" x2="402" y2="290" stroke="#64748b" stroke-width="1.5" marker-end="url(#arr2)"/>
        <rect x="275" y="294" width="255" height="28" rx="14" fill="#e2e8f0" stroke="#64748b" stroke-width="1.2"/>
        <text x="402" y="312" text-anchor="middle" font-size="12" font-weight="600" fill="#334155">Stored database (disk)</text>

        <!-- Brackets on right for data independence -->
        <path d="M 655 48 L 668 48 L 668 148 L 655 148" fill="none" stroke="#2563eb" stroke-width="1.5"/>
        <text x="676" y="95" font-size="11" font-weight="700" fill="#2563eb">Logical data</text>
        <text x="676" y="110" font-size="11" font-weight="700" fill="#2563eb">independence</text>

        <path d="M 655 154 L 668 154 L 668 244 L 655 244" fill="none" stroke="#0f766e" stroke-width="1.5"/>
        <text x="676" y="196" font-size="11" font-weight="700" fill="#0f766e">Physical data</text>
        <text x="676" y="211" font-size="11" font-weight="700" fill="#0f766e">independence</text>
      </svg>
    </div>

    <ol>
      <li><strong>Internal level (internal / physical schema):</strong> how data is physically stored — file organisation, record layout, indexes, compression, disks. Seen only by the DBMS and DBA. <em>NIET example:</em> <code>STUDENT</code> stored as a heap file in 8 KB pages with a B+ tree index on <code>roll_no</code>.</li>
      <li><strong>Conceptual level (conceptual / logical schema):</strong> the whole database for the entire organisation — all entities, attributes, relationships and constraints, with no storage detail. Exactly <strong>one</strong> conceptual schema.</li>
      <li><strong>External level (external schemas / views):</strong> the slice of the database one user group needs. There are <strong>many</strong> external schemas (Accounts sees fee due, Exam sees marks, Student portal sees only the logged-in student's own data). Also acts as a security barrier.</li>
    </ol>
    <p><strong>Mappings</strong> translate requests down from external &rarr; conceptual (<em>external/conceptual mapping</em>) &rarr; internal (<em>conceptual/internal mapping</em>) and translate results back up.</p>
  </div>
</div>

<div class="syllabus-section">
  <h2>Data Independence</h2>
  <div class="unit">
    <p><strong>Data independence</strong> is the ability to change the schema at one level without having to change the schema at the next higher level. When one level changes, only the mapping is updated.</p>

    <table class="exam-table">
      <thead><tr><th></th><th>Logical data independence</th><th>Physical data independence</th></tr></thead>
      <tbody>
        <tr><td><strong>Change made at</strong></td><td>Conceptual schema</td><td>Internal schema</td></tr>
        <tr><td><strong>Protected level</strong></td><td>External schemas (views) and application programs</td><td>Conceptual schema</td></tr>
        <tr><td><strong>Mapping updated</strong></td><td>External/conceptual</td><td>Conceptual/internal</td></tr>
        <tr><td><strong>Example change</strong></td><td>Add <code>email</code> to <code>STUDENT</code>; split <code>ADDRESS</code> into district &amp; municipality</td><td>Add an index on <code>name</code>; move tables to an SSD; change file organisation</td></tr>
        <tr><td><strong>Effect on users</strong></td><td>Accounts view still works unchanged</td><td>Queries run faster, nobody rewrites SQL</td></tr>
        <tr><td><strong>Difficulty</strong></td><td>Harder to achieve</td><td>Easier, supported by almost every DBMS</td></tr>
      </tbody>
    </table>

    <h3>Worked Example 1: Classify the Change</h3>
    <p>For each change at NIET, identify which schema level changes and which type of data independence protects users:</p>
    <table class="exam-table">
      <thead><tr><th>#</th><th>Change</th><th>Level changed</th><th>Independence</th><th>Who is protected</th></tr></thead>
      <tbody>
        <tr><td>a</td><td>Add an index on <code>STUDENT.name</code> to speed up search</td><td>Internal</td><td>Physical</td><td>Conceptual schema and all apps</td></tr>
        <tr><td>b</td><td>Add column <code>blood_group</code> to <code>STUDENT</code></td><td>Conceptual</td><td>Logical</td><td>Accounts and exam views</td></tr>
        <tr><td>c</td><td>Move the database from HDD to SSD</td><td>Internal</td><td>Physical</td><td>Everyone</td></tr>
        <tr><td>d</td><td>Split <code>ADDRESS</code> into district, municipality, ward</td><td>Conceptual</td><td>Logical</td><td>Views showing only <code>roll_no</code> and <code>name</code></td></tr>
        <tr><td>e</td><td>Create a new view for the library section</td><td>External</td><td>— (no lower level changes)</td><td>—</td></tr>
        <tr><td>f</td><td>Compress the <code>FEE</code> table to save space</td><td>Internal</td><td>Physical</td><td>Fee software</td></tr>
      </tbody>
    </table>
    <p><strong>Rule to remember:</strong> change at <em>internal</em> level &rarr; <strong>physical</strong> independence; change at <em>conceptual</em> level &rarr; <strong>logical</strong> independence.</p>
  </div>
</div>

<div class="syllabus-section">
  <h2>DBMS Architecture: 1-Tier, 2-Tier, 3-Tier</h2>
  <div class="unit">
    <p>A <strong>tier</strong> is a separate layer that does one job: presentation (UI), application/business logic (rules and processing), or data (DBMS). The architecture describes how many machines or layers sit between the user and the database.</p>

    <div class="diagram-box">
      <svg viewBox="0 0 760 280" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="1-tier, 2-tier and 3-tier DBMS architectures">
        <defs>
          <marker id="arr3" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
            <path d="M 0 1 L 10 5 L 0 9 z" fill="#64748b"/>
          </marker>
        </defs>
        <!-- 1-tier -->
        <text x="125" y="22" text-anchor="middle" font-size="13" font-weight="700" fill="currentColor">1-tier</text>
        <text x="125" y="38" text-anchor="middle" font-size="10.5" fill="#64748b">psql on laptop, SQLite in app</text>
        <rect x="25" y="48" width="200" height="200" rx="10" fill="none" stroke="#94a3b8" stroke-dasharray="5,4" stroke-width="1.5"/>
        <text x="36" y="64" font-size="10" fill="#64748b">One machine</text>
        <rect x="42" y="72" width="166" height="32" rx="6" fill="#f8fafc" stroke="#94a3b8"/>
        <text x="125" y="92" text-anchor="middle" font-size="12" fill="#0f172a">User interface</text>
        <line x1="125" y1="104" x2="125" y2="126" stroke="#64748b" stroke-width="1.4" marker-end="url(#arr3)"/>
        <rect x="42" y="130" width="166" height="32" rx="6" fill="#f8fafc" stroke="#94a3b8"/>
        <text x="125" y="150" text-anchor="middle" font-size="12" fill="#0f172a">Business logic</text>
        <line x1="125" y1="162" x2="125" y2="196" stroke="#64748b" stroke-width="1.4" marker-end="url(#arr3)"/>
        <rect x="42" y="200" width="166" height="34" rx="6" fill="#f8fafc" stroke="#94a3b8"/>
        <text x="125" y="221" text-anchor="middle" font-size="12" fill="#0f172a">DBMS + data</text>
        <text x="125" y="268" text-anchor="middle" font-size="10.5" fill="#475569">Users: one</text>

        <!-- 2-tier -->
        <text x="380" y="22" text-anchor="middle" font-size="13" font-weight="700" fill="currentColor">2-tier (client/server)</text>
        <text x="380" y="38" text-anchor="middle" font-size="10.5" fill="#64748b">Shop billing on a LAN</text>
        <rect x="280" y="48" width="200" height="122" rx="10" fill="none" stroke="#94a3b8" stroke-dasharray="5,4" stroke-width="1.5"/>
        <text x="291" y="64" font-size="10" fill="#64748b">Client PC</text>
        <rect x="297" y="72" width="166" height="32" rx="6" fill="#f8fafc" stroke="#94a3b8"/>
        <text x="380" y="92" text-anchor="middle" font-size="12" fill="#0f172a">User interface</text>
        <line x1="380" y1="104" x2="380" y2="126" stroke="#64748b" stroke-width="1.4" marker-end="url(#arr3)"/>
        <rect x="297" y="130" width="166" height="32" rx="6" fill="#f8fafc" stroke="#94a3b8"/>
        <text x="380" y="150" text-anchor="middle" font-size="12" fill="#0f172a">Business logic</text>
        <line x1="380" y1="162" x2="380" y2="196" stroke="#64748b" stroke-width="1.4" marker-end="url(#arr3)"/>
        <text x="390" y="184" font-size="9.5" fill="#475569">LAN, ODBC/JDBC</text>
        <rect x="280" y="190" width="200" height="58" rx="10" fill="none" stroke="#94a3b8" stroke-dasharray="5,4" stroke-width="1.5"/>
        <text x="291" y="203" font-size="9.5" fill="#64748b">DB server</text>
        <rect x="297" y="207" width="166" height="32" rx="6" fill="#f8fafc" stroke="#94a3b8"/>
        <text x="380" y="227" text-anchor="middle" font-size="12" fill="#0f172a">DBMS + data</text>
        <text x="380" y="268" text-anchor="middle" font-size="10.5" fill="#475569">Users: tens (LAN)</text>

        <!-- 3-tier -->
        <text x="635" y="22" text-anchor="middle" font-size="13" font-weight="700" fill="currentColor">3-tier</text>
        <text x="635" y="38" text-anchor="middle" font-size="10.5" fill="#64748b">eSewa, Daraz, PU result portal</text>
        <rect x="535" y="48" width="200" height="62" rx="10" fill="none" stroke="#94a3b8" stroke-dasharray="5,4" stroke-width="1.5"/>
        <text x="546" y="63" font-size="10" fill="#64748b">Browser or mobile app</text>
        <rect x="552" y="70" width="166" height="32" rx="6" fill="#f8fafc" stroke="#94a3b8"/>
        <text x="635" y="90" text-anchor="middle" font-size="12" fill="#0f172a">User interface</text>
        <line x1="635" y1="102" x2="635" y2="128" stroke="#64748b" stroke-width="1.4" marker-end="url(#arr3)"/>
        <text x="645" y="120" font-size="9.5" fill="#475569">internet, HTTPS</text>
        <rect x="535" y="122" width="200" height="54" rx="10" fill="none" stroke="#2563eb" stroke-dasharray="5,4" stroke-width="1.5"/>
        <text x="546" y="135" font-size="9.5" fill="#2563eb">App server</text>
        <rect x="552" y="139" width="166" height="30" rx="6" fill="#eff6ff" stroke="#2563eb" stroke-width="1.8"/>
        <text x="635" y="158" text-anchor="middle" font-size="12" font-weight="700" fill="#1e3a8a">Business logic</text>
        <line x1="635" y1="169" x2="635" y2="203" stroke="#64748b" stroke-width="1.4" marker-end="url(#arr3)"/>
        <text x="645" y="187" font-size="9.5" fill="#475569">private network</text>
        <rect x="535" y="190" width="200" height="58" rx="10" fill="none" stroke="#94a3b8" stroke-dasharray="5,4" stroke-width="1.5"/>
        <text x="546" y="203" font-size="9.5" fill="#64748b">DB server</text>
        <rect x="552" y="207" width="166" height="32" rx="6" fill="#f8fafc" stroke="#94a3b8"/>
        <text x="635" y="227" text-anchor="middle" font-size="12" fill="#0f172a">DBMS + data</text>
        <text x="635" y="268" text-anchor="middle" font-size="10.5" fill="#475569">Users: millions (internet)</text>
      </svg>
    </div>

    <ul>
      <li><strong>1-tier (single-tier):</strong> user, application and database all live on one machine (e.g. practising SQL in <code>psql</code> on a laptop, MS Access, SQLite inside a mobile app). Good for learning/single-user tools; bad for multi-user sharing.</li>
      <li><strong>2-tier (client/server):</strong> client PC (UI + business logic) talks directly to the DB server over a LAN via ODBC/JDBC (e.g. NIET accounts desktop app &rarr; MySQL server; shop billing system). Quick to build for small LANs, but weak security (clients hold DB credentials) and hard to scale or update on every PC.</li>
      <li><strong>3-tier:</strong> an <strong>application server</strong> sits between the client (browser/mobile app) and the database. The client never connects directly to the DB — it calls the app server's API (e.g. eSewa, Khalti, Daraz, Purbanchal University result portal). Strong security, scales horizontally, updates logic in one place.</li>
    </ul>

    <table class="exam-table">
      <thead><tr><th></th><th>1-tier</th><th>2-tier</th><th>3-tier</th></tr></thead>
      <tbody>
        <tr><td><strong>Layers</strong></td><td>User + DB on one machine</td><td>Client &harr; DB server</td><td>Client &harr; App server &harr; DB server</td></tr>
        <tr><td><strong>Business logic</strong></td><td>Same program</td><td>Client app</td><td>Application server</td></tr>
        <tr><td><strong>Users</strong></td><td>One</td><td>Tens (LAN)</td><td>Thousands to millions (internet)</td></tr>
        <tr><td><strong>Security</strong></td><td>Local only</td><td>Weak: clients hold DB login</td><td>Strong: DB not exposed</td></tr>
        <tr><td><strong>Example</strong></td><td>SQLite in a phone app</td><td>Shop billing on LAN</td><td>eSewa, Daraz, PU results</td></tr>
      </tbody>
    </table>
  </div>
</div>

<div class="syllabus-section" style="margin-top: 50px;">
  <div class="topic-navigation">
    <div class="prev-topic">
      <a href="/syllabus/bt201co/data-models-schemas-instances/">← Previous: 2.1 Data Models, Schemas and Instances</a>
    </div>
    <div class="next-topic">
      <a href="/syllabus/bt201co/database-languages-interfaces/">Next: 2.3 Database Languages and Interfaces →</a>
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
.diagram-box svg { width: 100%; max-width: 780px; height: auto; display: block; margin: 0 auto; }
code { font-family: 'Courier New', Courier, monospace; }
</style>
