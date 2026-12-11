---
layout: default
title: "2.4 Degree of Relationship, Cardinality and Data Dictionary"
course_code: BT201CO
permalink: /syllabus/bt201co/relationships-cardinality-data-dictionary/
---
{% raw %}
<div class="syllabus-header">
  <h1>2.4 Degree of Relationship, Cardinality and Data Dictionary <small>(BT201CO)</small></h1>
</div>

<div class="syllabus-section">
  <h2>Data Dictionary (System Catalog)</h2>
  <div class="unit">
    <p>The <strong>data dictionary</strong> is a database <em>about</em> the database: it stores <strong>metadata</strong> (data about data). The DBMS reads it on every query to verify that tables and columns exist, check user permissions, and choose an index.</p>
    <p><strong>What it stores:</strong></p>
    <ul>
      <li>Names of tables, views and indexes; columns, their data types and sizes.</li>
      <li>Constraints: primary keys, foreign keys, <code>NOT NULL</code>, <code>CHECK</code>.</li>
      <li>Users, roles and their privileges.</li>
      <li>Storage details and statistics (row counts used for query optimisation).</li>
    </ul>

    <h3>Try It in the Lab (PostgreSQL)</h3>
    <pre><code class="language-sql">-- columns of the student table, read from the catalog
SELECT column_name, data_type, is_nullable
FROM information_schema.columns
WHERE table_name = 'student';

-- in psql the shortcut is:
\d student</code></pre>

    <table class="exam-table">
      <thead><tr><th></th><th>Active data dictionary</th><th>Passive data dictionary</th></tr></thead>
      <tbody>
        <tr><td><strong>Updated</strong></td><td>Automatically by the DBMS on every DDL</td><td>Manually, kept separately</td></tr>
        <tr><td><strong>Always correct?</strong></td><td>Yes</td><td>Can go out of date</td></tr>
        <tr><td><strong>Example</strong></td><td>PostgreSQL <code>pg_catalog</code>, Oracle <code>USER_TABLES</code></td><td>A data-dictionary spreadsheet in a project's design document</td></tr>
      </tbody>
    </table>
  </div>
</div>

<div class="syllabus-section">
  <h2>Relationships and Degree of a Relationship</h2>
  <div class="unit">
    <ul>
      <li><strong>Relationship:</strong> an association between two or more entities (e.g. <em>Sita enrolls in BT201CO</em>).</li>
      <li><strong>Relationship type:</strong> the general pattern, e.g. <code>STUDENT ENROLLS COURSE</code>, drawn as a <strong>diamond</strong> joined to entity rectangles.</li>
      <li><strong>Relationship set:</strong> all relationships of that type at a given moment.</li>
      <li><strong>Relationship attribute:</strong> a property belonging to the relationship itself, not to either entity — e.g. <code>marks</code> belongs to <code>ENROLLS</code>; <code>date_issued</code> belongs to a library <code>ISSUES</code> relationship.</li>
      <li><strong>Role name:</strong> the part an entity plays in a relationship. Required when the same entity type participates twice (e.g. in <code>SUPERVISES</code>, one <code>EMPLOYEE</code> plays <em>supervisor</em> and another plays <em>supervisee</em>).</li>
    </ul>

    <h3>Degree of a Relationship</h3>
    <p>The <strong>degree</strong> is the number of entity types taking part in a relationship.</p>

    <div class="diagram-box">
      <svg viewBox="0 0 760 270" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Unary, binary and ternary relationships in Chen notation">
        <!-- Unary -->
        <text x="15" y="22" font-size="12.5" font-weight="700" fill="currentColor">Unary (degree 1)</text>
        <rect x="20" y="58" width="110" height="36" fill="#f8fafc" stroke="#64748b" stroke-width="1.5"/>
        <text x="75" y="81" text-anchor="middle" font-size="12" font-weight="700" fill="#0f172a">EMPLOYEE</text>
        <polygon points="245,48 310,76 245,104 180,76" fill="#f8fafc" stroke="#64748b" stroke-width="1.5"/>
        <text x="245" y="80" text-anchor="middle" font-size="11" font-weight="600" fill="#0f172a">SUPERVISES</text>
        <polyline points="75,58 75,38 245,38 245,48" fill="none" stroke="#64748b" stroke-width="1.4"/>
        <text x="160" y="32" text-anchor="middle" font-size="10.5" fill="#475569">supervisor, 1</text>
        <polyline points="75,94 75,114 245,114 245,104" fill="none" stroke="#64748b" stroke-width="1.4"/>
        <text x="160" y="128" text-anchor="middle" font-size="10.5" fill="#475569">supervisee, N</text>

        <!-- Binary -->
        <text x="380" y="22" font-size="12.5" font-weight="700" fill="currentColor">Binary (degree 2)</text>
        <rect x="380" y="58" width="95" height="36" fill="#f8fafc" stroke="#64748b" stroke-width="1.5"/>
        <text x="427" y="81" text-anchor="middle" font-size="12" font-weight="700" fill="#0f172a">STUDENT</text>
        <polygon points="565,50 620,76 565,102 510,76" fill="#f8fafc" stroke="#64748b" stroke-width="1.5"/>
        <text x="565" y="80" text-anchor="middle" font-size="11" font-weight="600" fill="#0f172a">ENROLLS</text>
        <rect x="650" y="58" width="95" height="36" fill="#f8fafc" stroke="#64748b" stroke-width="1.5"/>
        <text x="697" y="81" text-anchor="middle" font-size="12" font-weight="700" fill="#0f172a">COURSE</text>
        <line x1="475" y1="76" x2="510" y2="76" stroke="#64748b" stroke-width="1.4"/>
        <text x="492" y="69" text-anchor="middle" font-size="11" font-weight="700" fill="#0f172a">M</text>
        <line x1="620" y1="76" x2="650" y2="76" stroke="#64748b" stroke-width="1.4"/>
        <text x="635" y="69" text-anchor="middle" font-size="11" font-weight="700" fill="#0f172a">N</text>
        <line x1="565" y1="102" x2="565" y2="122" stroke="#64748b" stroke-width="1.3"/>
        <ellipse cx="565" cy="138" rx="38" ry="16" fill="#f8fafc" stroke="#64748b" stroke-width="1.3"/>
        <text x="565" y="142" text-anchor="middle" font-size="11" fill="#0f172a">marks</text>
        <text x="615" y="142" font-size="10" fill="#475569">relationship attribute</text>

        <!-- Ternary -->
        <text x="15" y="168" font-size="12.5" font-weight="700" fill="currentColor">Ternary (degree 3)</text>
        <rect x="130" y="182" width="105" height="34" fill="#f8fafc" stroke="#64748b" stroke-width="1.5"/>
        <text x="182" y="203" text-anchor="middle" font-size="12" font-weight="700" fill="#0f172a">DOCTOR</text>
        <polygon points="365,172 430,199 365,226 300,199" fill="#f8fafc" stroke="#64748b" stroke-width="1.5"/>
        <text x="365" y="203" text-anchor="middle" font-size="11" font-weight="600" fill="#0f172a">PRESCRIBES</text>
        <rect x="495" y="182" width="105" height="34" fill="#f8fafc" stroke="#64748b" stroke-width="1.5"/>
        <text x="547" y="203" text-anchor="middle" font-size="12" font-weight="700" fill="#0f172a">PATIENT</text>
        <rect x="312" y="236" width="106" height="30" fill="#f8fafc" stroke="#64748b" stroke-width="1.5"/>
        <text x="365" y="255" text-anchor="middle" font-size="12" font-weight="700" fill="#0f172a">MEDICINE</text>
        <line x1="235" y1="199" x2="300" y2="199" stroke="#64748b" stroke-width="1.4"/>
        <line x1="430" y1="199" x2="495" y2="199" stroke="#64748b" stroke-width="1.4"/>
        <line x1="365" y1="226" x2="365" y2="236" stroke="#64748b" stroke-width="1.4"/>
        <text x="435" y="255" font-size="10.5" fill="#475569">one fact needs all three together</text>
      </svg>
    </div>

    <table class="exam-table">
      <thead><tr><th>Degree</th><th>Entity types involved</th><th>Examples</th></tr></thead>
      <tbody>
        <tr><td><strong>Unary (recursive), 1</strong></td><td>One type, related to itself</td><td><code>EMPLOYEE</code> supervises <code>EMPLOYEE</code>; <code>COURSE</code> is prerequisite of <code>COURSE</code>; <code>PERSON</code> is married to <code>PERSON</code></td></tr>
        <tr><td><strong>Binary, 2</strong></td><td>Two types</td><td><code>STUDENT</code> enrolls in <code>COURSE</code>; <code>CUSTOMER</code> holds <code>ACCOUNT</code>; <code>DOCTOR</code> treats <code>PATIENT</code></td></tr>
        <tr><td><strong>Ternary, 3</strong></td><td>Three types at once</td><td><code>DOCTOR</code> prescribes <code>MEDICINE</code> to <code>PATIENT</code>; <code>TEACHER</code> teaches <code>SUBJECT</code> to <code>SECTION</code>; <code>SUPPLIER</code> supplies <code>PART</code> to <code>PROJECT</code></td></tr>
        <tr><td><strong>n-ary</strong></td><td>n types</td><td>Rare; usually broken into binary or ternary</td></tr>
      </tbody>
    </table>
    <p><strong>When is ternary really needed?</strong> Only when the fact requires all three together. "Dr. Koirala prescribed Paracetamol to Hari" cannot be rebuilt from three binary relationships (doctor–patient, doctor–medicine, patient–medicine): Dr. Koirala may treat Hari and may prescribe Paracetamol in general, yet not have prescribed it to Hari.</p>
  </div>
</div>

<div class="syllabus-section">
  <h2>Cardinality Ratio and Participation Constraints</h2>
  <div class="unit">
    <h3>Cardinality Ratio (Mapping Cardinality)</h3>
    <p>Gives the <strong>maximum</strong> number of entities on one side that can be linked to one entity on the other side:</p>
    <table class="exam-table">
      <thead><tr><th>Ratio</th><th>Rule</th><th>Real-world examples</th></tr></thead>
      <tbody>
        <tr><td><strong>One-to-one (1:1)</strong></td><td>Each A linked to at most one B, and each B to at most one A</td><td><code>PERSON</code>–<code>CITIZENSHIP</code>; <code>COLLEGE</code>–<code>PRINCIPAL</code>; <code>DEPARTMENT</code>–<code>HOD</code></td></tr>
        <tr><td><strong>One-to-many (1:N)</strong></td><td>One A to many B, each B to at most one A</td><td><code>DEPARTMENT</code>–<code>STUDENT</code>; <code>CUSTOMER</code>–<code>ORDER</code> (Daraz); <code>MOTHER</code>–<code>CHILD</code></td></tr>
        <tr><td><strong>Many-to-one (N:1)</strong></td><td>Same as 1:N read from the other side</td><td><code>STUDENT</code>–<code>DEPARTMENT</code>; <code>EMPLOYEE</code>–<code>BRANCH</code></td></tr>
        <tr><td><strong>Many-to-many (M:N)</strong></td><td>Many A to many B and vice versa</td><td><code>STUDENT</code>–<code>COURSE</code>; <code>ACTOR</code>–<code>MOVIE</code>; <code>PASSENGER</code>–<code>BUS TRIP</code></td></tr>
      </tbody>
    </table>

    <p><strong>The two-question method (Chen notation):</strong> for <code>DEPARTMENT</code> and <code>STUDENT</code>:</p>
    <ol>
      <li><em>One department can have how many students?</em> &rarr; many &rarr; write <strong>N</strong> next to <code>STUDENT</code>.</li>
      <li><em>One student can belong to how many departments?</em> &rarr; one &rarr; write <strong>1</strong> next to <code>DEPARTMENT</code>.</li>
    </ol>
    <p>Result: <code>DEPARTMENT —1— &lt;HAS&gt; —N— STUDENT</code> (a 1:N relationship).</p>

    <h3>Participation Constraint</h3>
    <p>Gives the <strong>minimum</strong>: must every entity participate in the relationship?</p>
    <ul>
      <li><strong>Total participation (mandatory, existence dependency):</strong> every entity must take part. Drawn as a <strong>double line</strong> (<code>═</code>). Example: every <code>STUDENT</code> must belong to a <code>DEPARTMENT</code>; every <code>LOAN</code> must belong to a <code>CUSTOMER</code>.</li>
      <li><strong>Partial participation (optional):</strong> some entities may not take part. Drawn as a <strong>single line</strong> (<code>—</code>). Example: not every <code>EMPLOYEE</code> manages a <code>DEPARTMENT</code>; not every <code>CUSTOMER</code> has placed an <code>ORDER</code> yet.</li>
    </ul>

    <h3>(min, max) Notation</h3>
    <p>Combines participation (<code>min = 0</code> partial, <code>min &ge; 1</code> total) and cardinality (<code>max = 1</code> or <code>N</code>):</p>
    <table class="exam-table">
      <thead><tr><th>Relationship</th><th>Entity</th><th>(min, max)</th><th>Read as</th></tr></thead>
      <tbody>
        <tr><td><code>EMPLOYEE</code> manages <code>DEPARTMENT</code></td><td><code>EMPLOYEE</code></td><td>(0, 1)</td><td>An employee manages zero or one department</td></tr>
        <tr><td></td><td><code>DEPARTMENT</code></td><td>(1, 1)</td><td>A department has exactly one manager</td></tr>
        <tr><td><code>STUDENT</code> enrolls <code>COURSE</code></td><td><code>STUDENT</code></td><td>(1, 7)</td><td>A student takes 1 to 7 courses a semester</td></tr>
        <tr><td></td><td><code>COURSE</code></td><td>(0, N)</td><td>A course may have no students or many</td></tr>
      </tbody>
    </table>
    <p><em>Exam note:</em> in Elmasri–Navathe's <code>(min, max)</code> notation, the pair sits next to the entity it describes — the opposite side from Chen's <code>1</code>/<code>N</code> labels. Always state which notation you use in the exam.</p>

    <h3>Worked Example 3: Cardinality and Participation</h3>
    <table class="exam-table">
      <thead><tr><th>Pair and rule</th><th>Q1: 1 A &rarr; ? B</th><th>Q2: 1 B &rarr; ? A</th><th>Ratio</th><th>Participation</th><th>Chen form</th></tr></thead>
      <tbody>
        <tr><td><code>CUSTOMER</code> holds <code>ACCOUNT</code> (joint accounts allowed; every account has a holder; customer may have none)</td><td>many</td><td>many</td><td>M:N</td><td>CUSTOMER partial, ACCOUNT total</td><td><code>CUSTOMER —M— &lt;HOLDS&gt; ═N═ ACCOUNT</code></td></tr>
        <tr><td><code>PROVINCE</code> has <code>DISTRICT</code></td><td>many</td><td>one</td><td>1:N</td><td>both total</td><td><code>PROVINCE ═1═ &lt;HAS&gt; ═N═ DISTRICT</code></td></tr>
        <tr><td><code>PERSON</code> has <code>PASSPORT</code> (current)</td><td>one</td><td>one</td><td>1:1</td><td>PERSON partial, PASSPORT total</td><td><code>PERSON —1— &lt;HAS&gt; ═1═ PASSPORT</code></td></tr>
        <tr><td><code>DOCTOR</code> treats <code>PATIENT</code></td><td>many</td><td>many</td><td>M:N</td><td>both partial</td><td><code>DOCTOR —M— &lt;TREATS&gt; —N— PATIENT</code></td></tr>
        <tr><td><code>VEHICLE</code> registered in <code>ZONE OFFICE</code></td><td>one</td><td>many</td><td>N:1</td><td>VEHICLE total, OFFICE partial</td><td><code>VEHICLE ═N═ &lt;REG_IN&gt; —1— OFFICE</code></td></tr>
      </tbody>
    </table>
  </div>
</div>

<div class="syllabus-section" style="margin-top: 50px;">
  <div class="topic-navigation">
    <div class="prev-topic">
      <a href="/syllabus/bt201co/database-languages-interfaces/">← Previous: 2.3 Database Languages and Interfaces</a>
    </div>
    <div class="next-topic">
      <a href="/syllabus/bt201co/er-model-entities-attributes-keys/">Next: 2.5 E-R Model: Entities, Attributes and Keys →</a>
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
