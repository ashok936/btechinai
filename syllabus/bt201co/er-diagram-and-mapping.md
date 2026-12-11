---
layout: default
title: "2.6 E-R Diagram and ER-to-Relational Mapping"
course_code: BT201CO
permalink: /syllabus/bt201co/er-diagram-and-mapping/
---
{% raw %}
<div class="syllabus-header">
  <h1>2.6 E-R Diagram and ER-to-Relational Mapping <small>(BT201CO)</small></h1>
</div>

<div class="syllabus-section">
  <h2>Complete Chen ER Notation (15 Symbols)</h2>
  <div class="unit">
    <p>Purbanchal University exams use <strong>Chen notation</strong> (as in Silberschatz/Korth) unless otherwise stated. Master all 15 symbols:</p>
    <table class="exam-table">
      <thead><tr><th>#</th><th>Component</th><th>Chen symbol</th><th>Meaning</th><th>Example</th></tr></thead>
      <tbody>
        <tr><td>1</td><td>Strong entity</td><td>Rectangle</td><td>Thing with its own key</td><td><code>STUDENT</code></td></tr>
        <tr><td>2</td><td>Weak entity</td><td>Double rectangle</td><td>Identified through an owner</td><td><code>DEPENDENT</code></td></tr>
        <tr><td>3</td><td>Relationship</td><td>Diamond</td><td>Association between entities</td><td><code>ENROLLS</code></td></tr>
        <tr><td>4</td><td>Identifying relationship</td><td>Double diamond</td><td>Links weak entity to owner</td><td><code>HAS (EMPLOYEE–DEPENDENT)</code></td></tr>
        <tr><td>5</td><td>Attribute</td><td>Oval</td><td>Property of entity or relationship</td><td><code>name</code></td></tr>
        <tr><td>6</td><td>Key attribute</td><td>Oval, name underlined</td><td>Primary key</td><td><u><code>roll_no</code></u></td></tr>
        <tr><td>7</td><td>Partial key</td><td>Oval, dashed underline</td><td>Discriminator of a weak entity</td><td><code>dependent_name</code></td></tr>
        <tr><td>8</td><td>Multi-valued attribute</td><td>Double oval</td><td>Several values per entity</td><td><code>phone_no</code></td></tr>
        <tr><td>9</td><td>Derived attribute</td><td>Dashed oval</td><td>Computed from other attributes</td><td><code>age</code></td></tr>
        <tr><td>10</td><td>Composite attribute</td><td>Oval with child ovals</td><td>Made of smaller parts</td><td><code>name &rarr; first, middle, last</code></td></tr>
        <tr><td>11</td><td>Partial participation</td><td>Single line</td><td>Optional (min 0)</td><td><code>EMPLOYEE — MANAGES</code></td></tr>
        <tr><td>12</td><td>Total participation</td><td>Double line</td><td>Mandatory (min &ge; 1)</td><td><code>STUDENT ═ BELONGS_TO</code></td></tr>
        <tr><td>13</td><td>Cardinality</td><td>1, N, M on lines</td><td>Maximum count</td><td><code>DEPARTMENT 1 — N STUDENT</code></td></tr>
        <tr><td>14</td><td>Role name</td><td>Label on line</td><td>Part played in recursive link</td><td><code>supervisor / supervisee</code></td></tr>
        <tr><td>15</td><td>Relationship attribute</td><td>Oval attached to diamond</td><td>Fact about the link itself</td><td><code>marks</code> on <code>ENROLLS</code></td></tr>
      </tbody>
    </table>

    <h3>Chen vs Crow's Foot</h3>
    <p>Tools like MySQL Workbench, draw.io, dbdiagram.io and Lucidchart use <strong>Crow's foot</strong> notation (attributes listed inside entity boxes, end symbols on lines instead of diamonds):</p>
    <table class="exam-table">
      <thead><tr><th>Meaning</th><th>Chen</th><th>Crow's foot end symbol</th></tr></thead>
      <tbody>
        <tr><td>Exactly one (1, mandatory)</td><td><code>1</code> + double line</td><td><code>──││</code> (two bars)</td></tr>
        <tr><td>Zero or one (1, optional)</td><td><code>1</code> + single line</td><td><code>──o│</code> (circle + bar)</td></tr>
        <tr><td>One or many (N, mandatory)</td><td><code>N</code> + double line</td><td><code>──│&lt;</code> (bar + crow's foot)</td></tr>
        <tr><td>Zero or many (N, optional)</td><td><code>N</code> + single line</td><td><code>──o&lt;</code> (circle + crow's foot)</td></tr>
        <tr><td>Relationship</td><td>Diamond</td><td>Plain line with verb</td></tr>
        <tr><td>Attributes</td><td>Ovals around entity</td><td>Listed inside box, PK marked</td></tr>
      </tbody>
    </table>
  </div>
</div>

<div class="syllabus-section">
  <h2>How to Draw an ER Diagram: The 7-Step Method</h2>
  <div class="unit">
    <ol>
      <li><strong>Read the problem and underline nouns and verbs.</strong> Nouns &rarr; candidate entities/attributes; verbs &rarr; candidate relationships.</li>
      <li><strong>Pick the entities.</strong> Keep a noun as an entity if you store several facts about it; drop nouns that are the system itself ("the college") or a single value.</li>
      <li><strong>List attributes</strong> for each entity and mark types (key, composite, multi-valued, derived).</li>
      <li><strong>Find relationships</strong> from verbs and determine their degree.</li>
      <li><strong>Set cardinality</strong> with the two-question method.</li>
      <li><strong>Set participation:</strong> ask "must every X take part?" Yes &rarr; double line.</li>
      <li><strong>Check for weak entities</strong> and <strong>relationship attributes</strong>, then draw and verify every entity has a key.</li>
    </ol>

    <h3>Common Mistakes to Avoid</h3>
    <ul>
      <li>Drawing a relationship between an entity and an attribute.</li>
      <li>Putting <code>marks</code> on <code>STUDENT</code> or <code>COURSE</code> instead of on <code>ENROLLS</code>.</li>
      <li>Putting foreign keys as attributes in the ER diagram (foreign keys appear only after mapping to tables).</li>
      <li>Drawing a weak entity without a double diamond or without total participation.</li>
      <li>Turning verbs into both an entity and a relationship (e.g. both <code>ENROLLMENT</code> and <code>ENROLLS</code>).</li>
    </ul>
  </div>
</div>

<div class="syllabus-section">
  <h2>ER-to-Relational Mapping (7 Rules)</h2>
  <div class="unit">
    <p>Apply the standard <strong>Elmasri–Navathe 7 rules in order</strong> (later rules depend on keys created by earlier ones). Derived attributes are <strong>not stored</strong>; composite attributes are flattened into their simple parts.</p>
    <table class="exam-table">
      <thead><tr><th>Rule</th><th>ER construct</th><th>What becomes a table</th><th>Key of the new table</th></tr></thead>
      <tbody>
        <tr><td>1</td><td><strong>Strong entity</strong></td><td>One table per entity; simple parts of composite attributes as columns</td><td>Entity's key</td></tr>
        <tr><td>2</td><td><strong>Weak entity</strong></td><td>One table, plus owner's key as FK (<code>ON DELETE CASCADE</code>)</td><td>Owner key + partial key</td></tr>
        <tr><td>3</td><td><strong>1:1 relationship</strong></td><td>No new table: add FK to one side (prefer total-participation side; merge if both total)</td><td>—</td></tr>
        <tr><td>4</td><td><strong>1:N relationship</strong></td><td>No new table: add FK (plus relationship attributes) on the <strong>N</strong> side</td><td>—</td></tr>
        <tr><td>5</td><td><strong>M:N relationship</strong></td><td>New junction (bridge) table holding both keys + relationship attributes</td><td>Both FKs together</td></tr>
        <tr><td>6</td><td><strong>Multi-valued attribute</strong></td><td>New table: owner key + the value</td><td>Owner key + value</td></tr>
        <tr><td>7</td><td><strong>n-ary relationship (n &ge; 3)</strong></td><td>New table holding all participating keys + relationship attributes</td><td>Usually all FKs together</td></tr>
      </tbody>
    </table>

    <h3>Examples of Each Rule</h3>
    <ul>
      <li><strong>Rule 1 (Strong):</strong> <code>STUDENT(<strong>roll_no</strong>, first_name, middle_name, last_name, dob)</code> — <code>age</code> (derived) dropped; <code>phone</code> handled by Rule 6.</li>
      <li><strong>Rule 2 (Weak):</strong> <code>DEPENDENT(<strong>emp_id</strong>, <strong>dependent_name</strong>, relation, dob)</code> — <code>emp_id</code> FK &rarr; <code>EMPLOYEE</code>, <code>ON DELETE CASCADE</code>.</li>
      <li><strong>Rule 3 (1:1):</strong> <code>DEPARTMENT(<strong>dept_id</strong>, dept_name, mgr_emp_id FK, mgr_start_date)</code> — FK placed on total side so it is never NULL.</li>
      <li><strong>Rule 4 (1:N):</strong> <code>STUDENT(<strong>roll_no</strong>, ..., dept_id FK)</code> — key of "1" side goes into "N" side (a department row cannot hold a list of roll numbers without breaking 1NF).</li>
      <li><strong>Rule 5 (M:N):</strong> <code>ENROLLS(<strong>roll_no</strong>, <strong>course_code</strong>, marks)</code> — both FKs form the composite PK.</li>
      <li><strong>Rule 6 (Multi-valued):</strong> <code>STUDENT_PHONE(<strong>roll_no</strong>, <strong>phone_no</strong>)</code> — <code>roll_no</code> FK &rarr; <code>STUDENT</code>.</li>
      <li><strong>Rule 7 (Ternary):</strong> <code>PRESCRIPTION(<strong>doctor_id</strong>, <strong>patient_id</strong>, <strong>medicine_code</strong>, <strong>date</strong>, dosage)</code>.</li>
      <li><strong>Recursive:</strong> 1:N <code>EMPLOYEE(<strong>emp_id</strong>, name, supervisor_id FK &rarr; EMPLOYEE)</code> (Rule 4); M:N <code>PREREQUISITE(<strong>course_code</strong>, <strong>prereq_code</strong>)</code> (Rule 5).</li>
    </ul>

    <p><strong>Quick table-count formula (exam shortcut):</strong><br>
    <code>Tables = strong entities + weak entities + M:N relationships + multi-valued attributes + n-ary relationships</code>.<br>
    (1:1 and 1:N relationships add a foreign-key column, not a new table.)</p>
  </div>
</div>

<div class="syllabus-section">
  <h2>Worked Examples</h2>
  <div class="unit">
    <h3>Worked Example 4: Full ER Design — NIET Library</h3>
    <p><strong>Problem:</strong> The NIET library keeps books (ISBN, title, publisher, year, one or more authors) and holds several copies numbered 1, 2, 3 per ISBN (shelf). Members (member ID, first/last name, phone numbers, member type) can borrow many copies; a copy is with at most one member at a time. Record issue date and due date; fine is calculated from due date.</p>
    <ul>
      <li><strong>Entities:</strong> <code>BOOK</code> (strong: <u>isbn</u>, title, publisher, year, {author}), <code>COPY</code> (weak, owner <code>BOOK</code>: partial key <code>copy_no</code>, shelf), <code>MEMBER</code> (strong: <u>member_id</u>, name{first, last}, {phone}, member_type).</li>
      <li><strong>Relationships:</strong> <code>BOOK HAS COPY</code> (identifying, 1:N, both total); <code>MEMBER BORROWS COPY</code> (1:N, both partial, attributes <code>issue_date</code>, <code>due_date</code>, derived <code>fine</code>).</li>
    </ul>
    <p><strong>Mapped Tables (5 tables):</strong></p>
    <ol>
      <li><code>BOOK(<strong>isbn</strong>, title, publisher, year)</code> — Rule 1</li>
      <li><code>BOOK_AUTHOR(<strong>isbn</strong>, <strong>author_name</strong>)</code> — Rule 6</li>
      <li><code>MEMBER(<strong>member_id</strong>, first_name, last_name, member_type)</code> — Rule 1</li>
      <li><code>MEMBER_PHONE(<strong>member_id</strong>, <strong>phone_no</strong>)</code> — Rule 6</li>
      <li><code>COPY(<strong>isbn</strong>, <strong>copy_no</strong>, shelf, member_id FK, issue_date, due_date)</code> — Rules 2 &amp; 4 (<code>fine</code> not stored)</li>
    </ol>
    <p><em>Design check:</em> Rule 4 keeps only the <em>current</em> loan. If loan history is required, <code>BORROWS</code> becomes M:N over time &rarr; create <code>LOAN(<strong>isbn</strong>, <strong>copy_no</strong>, <strong>issue_date</strong>, member_id FK, due_date, return_date)</code>.</p>

    <h3>Worked Example 5: Count the Tables</h3>
    <p><strong>Problem:</strong> An ER diagram has 4 strong entities, 1 weak entity, 2 one-to-many relationships, 1 one-to-one, 2 many-to-many (one with an attribute), 1 ternary relationship and 2 multi-valued attributes. Minimum number of tables?</p>
    <p><strong>Solution:</strong> 4 (strong) + 1 (weak) + 2 (M:N) + 1 (ternary) + 2 (multi-valued) = <strong>10 tables</strong>. (1:N and 1:1 add FK columns only.)</p>
  </div>
</div>

<div class="syllabus-section" style="margin-top: 50px;">
  <div class="topic-navigation">
    <div class="prev-topic">
      <a href="/syllabus/bt201co/er-model-entities-attributes-keys/">← Previous: 2.5 E-R Model: Entities, Attributes and Keys</a>
    </div>
    <div class="next-topic">
      <a href="/syllabus/bt201co/unit2-review/">Next: Unit 2 Review &amp; Case Studies →</a>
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
