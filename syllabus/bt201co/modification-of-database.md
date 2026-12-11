---
layout: default
title: "3.3 Modification of Database"
course_code: BT201CO
permalink: /syllabus/bt201co/modification-of-database/
---
{% raw %}
<div class="syllabus-header">
  <h1>3.3 Modification of Database <small>(BT201CO)</small></h1>
</div>

<div class="syllabus-section">
  <h2>Modifying Relations with Relational Algebra</h2>
  <div class="unit">
    <p>Until now, relational algebra only <em>read</em> data. To change the database instance (add, remove, or update tuples), relational algebra uses the <strong>assignment operator ($\leftarrow$)</strong>, which replaces a relation's contents with the result of an expression.</p>

    <h3>1. Deletion ($r \leftarrow r - E$)</h3>
    <p>Deletion removes whole tuples from $r$ — you can never delete a single column value (to erase one field, you <em>update</em> it to <code>NULL</code>).</p>
    <ul>
      <li><strong>Delete by condition:</strong> remove all enrolments with marks below 40:
        <div class="formula-block">$$\text{ENROLLS} \leftarrow \text{ENROLLS} - \sigma_{\text{marks} < 40}(\text{ENROLLS})$$</div>
      </li>
      <li><strong>Delete using another relation:</strong> remove all students belonging to any department located in <em>Block C</em>:
        <div class="formula-block">$$\begin{aligned}
\text{STUDENT} \leftarrow \text{STUDENT} - \pi_{\text{roll_no, name, dept_id}}\big(&\sigma_{\text{building} = \text{'Block C'}}(\text{STUDENT} \bowtie \text{DEPARTMENT})\big)
\end{aligned}$$</div>
      </li>
    </ul>

    <h3>2. Insertion ($r \leftarrow r \cup E$)</h3>
    <p>Insertion adds tuples from a constant set or a query result $E$ into $r$. The inserted tuples must match the <strong>arity</strong> and <strong>domains</strong> of $r$.</p>
    <ul>
      <li><strong>Insert a constant tuple:</strong>
        <div class="formula-block">$$\text{STUDENT} \leftarrow \text{STUDENT} \cup \{(\text{'AI-05'}, \text{'Maya Lama'}, \text{'AI'}, 85)\}$$</div>
      </li>
      <li><strong>Insert from a query:</strong> copy every student who scored $\ge 90$ into a <code>DEANS_LIST</code> table:
        <div class="formula-block">$$\text{DEANS_LIST} \leftarrow \text{DEANS_LIST} \cup \pi_{\text{roll_no, name}}\big(\sigma_{\text{marks} \ge 90}(\text{STUDENT})\big)$$</div>
      </li>
    </ul>

    <h3>3. Updating (Generalized Projection)</h3>
    <p>To modify an attribute across <strong>all</strong> rows (e.g. give every student +5 grace marks):</p>
    <div class="formula-block">$$\text{STUDENT} \leftarrow \pi_{\text{roll_no, name, dept_id, marks} + 5}(\text{STUDENT})$$</div>
    <p>To modify only rows satisfying predicate $P$ (e.g. give +5 grace marks <em>only</em> to <code>AI</code> students while leaving everyone else untouched), split the table with $\sigma_P$ and union the two halves back together:</p>
    <div class="formula-block">$$\begin{aligned}
\text{STUDENT} \leftarrow \; &\pi_{\text{roll_no, name, dept_id, marks}+5}\big(\sigma_{\text{dept_id}=\text{'AI'}}(\text{STUDENT})\big) \\
&\cup \; \sigma_{\text{dept_id}\neq\text{'AI'}}(\text{STUDENT})
\end{aligned}$$</div>
  </div>
</div>

<div class="syllabus-section">
  <h2>Interactive Simulator: Database Modification &amp; Cascade Policies</h2>
  <div class="unit">
    <p>What happens when you <code>DELETE</code> a parent department that still has students? Toggle the foreign-key policy below and run live <code>INSERT</code>, <code>UPDATE</code>, and <code>DELETE</code> operations to see how the DBMS protects referential integrity.</p>

    <div class="interactive-card" id="mod-sim">
      <div style="display:flex; justify-content:space-between; align-items:center; flex-wrap:wrap; gap:10px; margin-bottom:12px;">
        <div>
          <span style="font-size:0.82rem; font-weight:700; text-transform:uppercase; color:#475569;">ON DELETE Policy:</span>
          <button class="ic-pill active" id="pol-restrict" onclick="setPolicy('RESTRICT', this)">RESTRICT (Default)</button>
          <button class="ic-pill" id="pol-cascade" onclick="setPolicy('CASCADE', this)">CASCADE</button>
          <button class="ic-pill" id="pol-setnull" onclick="setPolicy('SET NULL', this)">SET NULL</button>
        </div>
        <button class="ic-pill" onclick="resetSim()">Reset Tables</button>
      </div>

      <div class="ic-pill-row">
        <button class="ic-pill" onclick="simInsert()">+ INSERT Student ('AI-03', 'Maya', 'AI', 82)</button>
        <button class="ic-pill" onclick="simUpdate()">~ UPDATE +5 Marks for AI</button>
        <button class="ic-pill" onclick="simDeleteDept('AI')">- DELETE Dept 'AI' (has students)</button>
        <button class="ic-pill" onclick="simDeleteDept('BM')">- DELETE Dept 'BM' (empty)</button>
      </div>

      <div class="ic-result" id="sim-log" style="margin-bottom:14px;">
        Ready. Try deleting department <code>AI</code> under each <code>ON DELETE</code> policy to observe the difference.
      </div>

      <div class="ra-grid">
        <div>
          <div class="ra-subhead">DEPARTMENT (Parent)</div>
          <div class="ic-table-wrap"><table class="ic-table" id="sim-dept"></table></div>
        </div>
        <div>
          <div class="ra-subhead">STUDENT (Child — dept_id FK &rarr; DEPARTMENT)</div>
          <div class="ic-table-wrap"><table class="ic-table" id="sim-stu"></table></div>
        </div>
      </div>
    </div>
  </div>
</div>

<div class="syllabus-section">
  <h2>Going Beyond: Integrity Cascades, View Updates &amp; Safe Transactions</h2>
  <div class="unit">
    <h3>Referential Integrity Actions on <code>DELETE</code> / <code>UPDATE</code></h3>
    <table class="exam-table">
      <thead><tr><th>Policy</th><th>What happens when a parent row is deleted</th><th>Best used for</th></tr></thead>
      <tbody>
        <tr><td><code>ON DELETE RESTRICT</code> (or <code>NO ACTION</code>)</td><td>Blocks deletion if any child row references it</td><td>Departments with students, accounts with transactions</td></tr>
        <tr><td><code>ON DELETE CASCADE</code></td><td>Automatically deletes all referencing child rows</td><td>Weak entities (deleting an <code>ORDER</code> deletes its <code>ORDER_ITEM</code>s)</td></tr>
        <tr><td><code>ON DELETE SET NULL</code></td><td>Sets child FK column to <code>NULL</code> (if nullable)</td><td>Deleting an advisor leaves students unassigned</td></tr>
      </tbody>
    </table>

    <h3>Updating Through Views (Codd's Rule 6)</h3>
    <p>A view is a virtual table defined by a query. Updating a view is straightforward when it projects columns from a <strong>single base table</strong> including its primary key. However, a view is generally <strong>not updatable</strong> if it contains:</p>
    <ul>
      <li>A <strong>join</strong> across multiple tables (the DBMS may not know which base table to update),</li>
      <li><strong>Aggregates</strong> (<code>SUM</code>, <code>AVG</code>, <code>GROUP BY</code>) or <code>DISTINCT</code> (you cannot reverse an average back into individual rows), or</li>
      <li>A missing <code>NOT NULL</code> / primary key column with no default value.</li>
    </ul>

    <h3>Real-World Safety Tip: Always Guard <code>UPDATE</code> &amp; <code>DELETE</code></h3>
    <p>Forgetting a <code>WHERE</code> clause in <code>DELETE FROM student;</code> wipes the entire table! In PostgreSQL, wrap risky edits in a transaction so you can inspect the result before making it permanent:</p>
    <pre><code class="language-sql">BEGIN;
UPDATE student SET marks = marks + 5 WHERE dept_id = 'AI';
SELECT * FROM student WHERE dept_id = 'AI';   -- verify!
COMMIT;     -- or ROLLBACK; if something looks wrong</code></pre>
  </div>
</div>

<div class="syllabus-section" style="margin-top: 50px;">
  <div class="topic-navigation">
    <div class="prev-topic">
      <a href="/syllabus/bt201co/relational-algebra/">← Previous: 3.2 Relational Algebra</a>
    </div>
    <div class="next-topic">
      <a href="/syllabus/bt201co/unit3-review/">Next: Unit 3 Review &amp; Lab Tasks →</a>
    </div>
  </div>
  <div style="text-align: center; margin-top: 30px;">
    <a href="/syllabus/bt201co/" class="back-link">Back to Course Syllabus</a>
  </div>
</div>

<script>
let simPolicy = 'RESTRICT';
let simDepts = [];
let simStus = [];

function resetSim() {
  simDepts = [
    { dept_id: 'AI', dept_name: 'BTech AI' },
    { dept_id: 'CE', dept_name: 'Computer Engg' },
    { dept_id: 'BM', dept_name: 'Biomedical Engg' }
  ];
  simStus = [
    { roll_no: 'AI-01', name: 'Sita', dept_id: 'AI', marks: 88 },
    { roll_no: 'AI-02', name: 'Ram',  dept_id: 'AI', marks: 74 },
    { roll_no: 'CE-01', name: 'Nabin', dept_id: 'CE', marks: 91 }
  ];
  renderSim();
  const log = document.getElementById('sim-log');
  log.className = 'ic-result';
  log.innerHTML = 'Tables reset. Active policy: <strong>ON DELETE ' + simPolicy + '</strong>.';
}

function setPolicy(p, btn) {
  simPolicy = p;
  document.querySelectorAll('#pol-restrict, #pol-cascade, #pol-setnull').forEach(b => b.classList.remove('active'));
  btn.classList.add('active');
  const log = document.getElementById('sim-log');
  log.className = 'ic-result';
  log.innerHTML = 'Policy switched to <strong>ON DELETE ' + simPolicy + '</strong>. Try deleting department <code>AI</code>.';
}

function renderSim() {
  const dEl = document.getElementById('sim-dept');
  dEl.innerHTML = '<thead><tr><th>dept_id (PK)</th><th>dept_name</th></tr></thead><tbody>' +
    simDepts.map(d => '<tr><td>' + d.dept_id + '</td><td>' + d.dept_name + '</td></tr>').join('') + '</tbody>';
  const sEl = document.getElementById('sim-stu');
  sEl.innerHTML = '<thead><tr><th>roll_no (PK)</th><th>name</th><th>dept_id (FK)</th><th>marks</th></tr></thead><tbody>' +
    simStus.map(s => '<tr><td>' + s.roll_no + '</td><td>' + s.name + '</td><td>' + (s.dept_id === null ? '<em>NULL</em>' : s.dept_id) + '</td><td>' + s.marks + '</td></tr>').join('') + '</tbody>';
}

function simInsert() {
  const log = document.getElementById('sim-log');
  if (simStus.some(s => s.roll_no === 'AI-03')) {
    log.className = 'ic-result ic-err';
    log.innerHTML = '<strong>REJECTED (Key Constraint):</strong> <code>AI-03</code> already exists in <code>STUDENT</code>.';
    return;
  }
  if (!simDepts.some(d => d.dept_id === 'AI')) {
    log.className = 'ic-result ic-err';
    log.innerHTML = '<strong>REJECTED (Referential Integrity):</strong> Department <code>AI</code> no longer exists in <code>DEPARTMENT</code>! Reset tables first.';
    return;
  }
  simStus.push({ roll_no: 'AI-03', name: 'Maya', dept_id: 'AI', marks: 82 });
  renderSim();
  log.className = 'ic-result ic-ok';
  log.innerHTML = '<strong>INSERTED:</strong> <code>STUDENT &larr; STUDENT &cup; {(\'AI-03\', \'Maya\', \'AI\', 82)}</code><br><code>INSERT INTO student VALUES (\'AI-03\', \'Maya\', \'AI\', 82);</code>';
}

function simUpdate() {
  const log = document.getElementById('sim-log');
  let count = 0;
  simStus.forEach(s => { if (s.dept_id === 'AI') { s.marks = Math.min(100, s.marks + 5); count++; } });
  renderSim();
  log.className = 'ic-result ic-ok';
  log.innerHTML = '<strong>UPDATED ' + count + ' row(s):</strong> <code>UPDATE student SET marks = marks + 5 WHERE dept_id = \'AI\';</code> (capped at 100 to respect domain constraint).';
}

function simDeleteDept(deptId) {
  const log = document.getElementById('sim-log');
  if (!simDepts.some(d => d.dept_id === deptId)) {
    log.className = 'ic-result';
    log.innerHTML = 'Department <code>' + deptId + '</code> is already deleted.';
    return;
  }
  const children = simStus.filter(s => s.dept_id === deptId);
  if (children.length > 0 && simPolicy === 'RESTRICT') {
    log.className = 'ic-result ic-err';
    log.innerHTML = '<strong>BLOCKED by ON DELETE RESTRICT:</strong> ' + children.length + ' student(s) still reference <code>dept_id = \'' + deptId + '\'</code>. Delete or reassign them first!';
    return;
  }
  simDepts = simDepts.filter(d => d.dept_id !== deptId);
  if (children.length > 0 && simPolicy === 'CASCADE') {
    simStus = simStus.filter(s => s.dept_id !== deptId);
    renderSim();
    log.className = 'ic-result ic-ok';
    log.innerHTML = '<strong>CASCADED DELETE:</strong> Deleted <code>DEPARTMENT(\'' + deptId + '\')</code> and automatically deleted ' + children.length + ' referencing student row(s).';
  } else if (children.length > 0 && simPolicy === 'SET NULL') {
    simStus.forEach(s => { if (s.dept_id === deptId) s.dept_id = null; });
    renderSim();
    log.className = 'ic-result ic-ok';
    log.innerHTML = '<strong>SET NULL DELETE:</strong> Deleted <code>DEPARTMENT(\'' + deptId + '\')</code> and set <code>dept_id = NULL</code> on ' + children.length + ' student row(s).';
  } else {
    renderSim();
    log.className = 'ic-result ic-ok';
    log.innerHTML = '<strong>DELETED:</strong> <code>DEPARTMENT &larr; DEPARTMENT &minus; &sigma;<sub>dept_id=\'' + deptId + '\'</sub>(DEPARTMENT)</code> (no child rows referenced it).';
  }
}
resetSim();
</script>
{% endraw %}

<style>
.unit h3 { display: block; }
.formula-block { background: #f8fafc; border: 1px solid #e2e8f0; border-left: 3px solid #111; border-radius: 6px; padding: 10px 14px; margin: 10px 0 14px; overflow-x: auto; }
.formula-block mjx-container { margin: 4px 0 !important; }
.back-link { font-size: 0.9rem; font-weight: 600; text-decoration: none; color: var(--text-muted); border-bottom: 1px solid var(--border-color); padding-bottom: 4px; transition: all 0.2s ease; }
.back-link:hover { color: var(--text-main); border-color: var(--text-main); }
.topic-navigation { display: flex; justify-content: space-between; gap: 20px; border-top: 1px solid var(--border-color); padding-top: 25px; }
.topic-navigation a { text-decoration: none; font-weight: 700; color: var(--text-main); font-size: 0.95rem; }
.topic-navigation a:hover { color: var(--secondary); }
.interactive-card { background: #fff; border: 1px solid #e2e8f0; border-radius: 10px; padding: 18px; margin: 16px 0; box-shadow: 0 1px 3px rgba(0,0,0,0.04); }
.ic-pill-row { display: flex; flex-wrap: wrap; gap: 8px; margin-bottom: 14px; }
.ic-pill { background: #f8fafc; border: 1px solid #cbd5e1; color: #1e293b; padding: 5px 11px; border-radius: 999px; font-size: 0.82rem; font-weight: 600; cursor: pointer; transition: all 0.15s; }
.ic-pill:hover { border-color: #111; }
.ic-pill.active { background: #111; color: #fff; border-color: #111; }
.ra-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(260px, 1fr)); gap: 14px; }
.ra-subhead { font-size: 0.8rem; font-weight: 700; text-transform: uppercase; letter-spacing: 0.5px; color: #475569; margin-bottom: 6px; }
.ic-table-wrap { overflow-x: auto; }
.ic-table { width: 100%; border-collapse: collapse; font-size: 0.86rem; }
.ic-table th, .ic-table td { border: 1px solid #e2e8f0; padding: 6px 10px; text-align: left; }
.ic-table th { background: #f8fafc; font-weight: 700; }
.ic-result { padding: 12px 14px; border-radius: 6px; font-size: 0.9rem; background: #f8fafc; border: 1px solid #e2e8f0; }
.ic-result.ic-ok { background: #f0fdf4; border-color: #86efac; color: #166534; }
.ic-result.ic-err { background: #fef2f2; border-color: #fca5a5; color: #991b1b; }
pre { background: var(--bg-secondary); padding: 15px; border-radius: 6px; overflow-x: auto; }
code { font-family: 'Courier New', Courier, monospace; }
</style>
