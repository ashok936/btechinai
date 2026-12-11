---
layout: default
title: "3.2 Relational Algebra"
course_code: BT201CO
permalink: /syllabus/bt201co/relational-algebra/
---
{% raw %}
<div class="syllabus-header">
  <h1>3.2 Relational Algebra <small>(BT201CO)</small></h1>
</div>

<div class="syllabus-section">
  <h2>What Is Relational Algebra — and Why Learn It?</h2>
  <div class="unit">
    <p><strong>Relational algebra</strong> is a <em>procedural</em> mathematical query language: it takes one or two relations as input and produces a <strong>new relation</strong> as output. Because the output is always a relation (a property called <strong>closure</strong>), you can chain operators together like Lego bricks or Unix pipes.</p>
    <p><strong>Analogy — Restaurant Order vs. Kitchen Recipe:</strong> SQL is <em>declarative</em> — you tell the waiter "bring me the names of AI students scoring above 80". Relational algebra is the <em>kitchen recipe</em> the DBMS query optimiser actually builds and runs under the hood: first filter rows ($\sigma$), then combine tables ($\bowtie$), then slice out the columns you asked for ($\pi$).</p>
    <p><em>Beyond the syllabus — Algebra vs. Calculus:</em> Relational <strong>algebra</strong> is <em>procedural</em> (specifies the sequence of operations). Relational <strong>calculus</strong> (Tuple Relational Calculus &amp; Domain Relational Calculus) is <em>declarative</em> (specifies a logical formula describing the desired rows). Codd proved they have the exact same expressive power — any language that can express all basic relational algebra queries is called <strong>relationally complete</strong>.</p>
  </div>
</div>

<div class="syllabus-section">
  <h2>Interactive Relational Algebra Playground</h2>
  <div class="unit">
    <p>Click any operator below to execute it live on NIET's <code>STUDENT</code>, <code>DEPARTMENT</code>, <code>ENROLLS</code> and club relations. Watch which input rows contribute (highlighted in green), inspect the formal algebra expression, and compare it side-by-side with PostgreSQL SQL.</p>

    <div class="interactive-card" id="ra-playground">
      <div class="ic-pill-row" id="ra-buttons">
        <button class="ic-pill active" onclick="runRA('select', this)">&sigma; Selection</button>
        <button class="ic-pill" onclick="runRA('project', this)">&pi; Projection</button>
        <button class="ic-pill" onclick="runRA('pipeline', this)">&pi;(&sigma;) Composition</button>
        <button class="ic-pill" onclick="runRA('union', this)">&cup; Union</button>
        <button class="ic-pill" onclick="runRA('diff', this)">&minus; Set Difference</button>
        <button class="ic-pill" onclick="runRA('intersect', this)">&cap; Intersection</button>
        <button class="ic-pill" onclick="runRA('join', this)">&#x22C8; Natural Join</button>
        <button class="ic-pill" onclick="runRA('leftjoin', this)">&#x27D5; Left Outer Join</button>
        <button class="ic-pill" onclick="runRA('group', this)">&#x1D4A2; Group &amp; Avg</button>
        <button class="ic-pill" onclick="runRA('divide', this)">&divide; Division</button>
      </div>

      <div class="ra-expr-box">
        <div><span class="ra-label">Algebra</span> <span id="ra-expr" class="ra-math"></span></div>
        <div style="margin-top:6px;"><span class="ra-label">SQL</span> <code id="ra-sql"></code></div>
        <div id="ra-explain" style="margin-top:8px; font-size:0.88rem; color:#334155;"></div>
      </div>

      <div class="ra-grid">
        <div>
          <div class="ra-subhead" id="ra-in1-title">Input A</div>
          <div class="ic-table-wrap"><table class="ic-table" id="ra-in1"></table></div>
        </div>
        <div id="ra-in2-col">
          <div class="ra-subhead" id="ra-in2-title">Input B</div>
          <div class="ic-table-wrap"><table class="ic-table" id="ra-in2"></table></div>
        </div>
      </div>

      <div style="margin-top:14px;">
        <div class="ra-subhead" id="ra-out-title">Output Relation</div>
        <div class="ic-table-wrap"><table class="ic-table" id="ra-out"></table></div>
      </div>
    </div>
  </div>
</div>

<div class="syllabus-section">
  <h2>The Six Fundamental (Primitive) Operators</h2>
  <div class="unit">
    <p>Every other relational algebra operator can be defined in terms of these six core operations:</p>
    <table class="exam-table">
      <thead><tr><th>Operator</th><th>Symbol</th><th>Type</th><th>What it does (Analogy)</th><th>SQL Equivalent</th></tr></thead>
      <tbody>
        <tr><td><strong>Selection</strong></td><td>$\sigma_P(r)$</td><td>Unary</td><td><strong>Horizontal filter</strong> — keeps rows satisfying predicate $P$</td><td><code>WHERE P</code></td></tr>
        <tr><td><strong>Projection</strong></td><td>$\pi_{A_1,\dots,A_k}(r)$</td><td>Unary</td><td><strong>Vertical slice</strong> — keeps chosen columns, removes duplicates</td><td><code>SELECT DISTINCT A1, ...</code></td></tr>
        <tr><td><strong>Rename</strong></td><td>$\rho_x(E)$</td><td>Unary</td><td>Gives a relation (or its columns) a new name for self-joins</td><td><code>AS x</code></td></tr>
        <tr><td><strong>Union</strong></td><td>$r \cup s$</td><td>Binary</td><td>All tuples in $r$, in $s$, or in both (duplicates removed)</td><td><code>UNION</code></td></tr>
        <tr><td><strong>Set Difference</strong></td><td>$r - s$</td><td>Binary</td><td>Tuples in $r$ that are <em>not</em> in $s$</td><td><code>EXCEPT</code></td></tr>
        <tr><td><strong>Cartesian Product</strong></td><td>$r \times s$</td><td>Binary</td><td>Pairs <em>every</em> row of $r$ with <em>every</em> row of $s$ ($|r| \times |s|$ rows)</td><td><code>CROSS JOIN</code></td></tr>
      </tbody>
    </table>

    <h3>Union Compatibility (Required for $\cup$, $-$, and $\cap$)</h3>
    <p>Two relations $r$ and $s$ can be combined with $\cup$, $-$, or $\cap$ <strong>only if</strong>:</p>
    <ol>
      <li>They have the <strong>same degree</strong> (same number of attributes), and</li>
      <li>The domains of the $i$-th attribute of $r$ and the $i$-th attribute of $s$ are <strong>compatible</strong> (e.g. you cannot union <code>STUDENT</code> with <code>COURSE</code>, but you can union <code>AI_CLUB(roll_no, name)</code> with <code>CS_CLUB(roll_no, name)</code>).</li>
    </ol>
  </div>
</div>

<div class="syllabus-section">
  <h2>Additional (Derived) Operators</h2>
  <div class="unit">
    <p>These do not add new theoretical power, but make everyday queries far shorter and clearer:</p>
    <ul>
      <li><strong>Set Intersection ($r \cap s$):</strong> tuples in <em>both</em> $r$ and $s$. Equivalent to $r - (r - s)$.</li>
      <li><strong>Natural Join ($r \bowtie s$):</strong> pairs rows of $r$ and $s$ that agree on all <strong>common attribute names</strong>, keeping only one copy of each shared column. Equivalent to $\pi_{\text{distinct cols}}(\sigma_{\text{common cols equal}}(r \times s))$.</li>
      <li><strong>Theta Join ($r \bowtie_\theta s$) &amp; Equijoin:</strong> Cartesian product followed by selection $\sigma_\theta(r \times s)$. When $\theta$ uses only equality ($=$), it is called an <strong>equijoin</strong>.</li>
      <li><strong>Division ($r \div s$):</strong> answers <strong>"for ALL"</strong> questions — e.g. <em>"Find students who have enrolled in ALL core courses."</em>
        <p>If $r$ has schema $(A, B)$ and $s$ has schema $(B)$, then $r \div s$ returns all values of $A$ that appear paired with <em>every</em> value in $s$. Formally:</p>
        <div class="formula-block">$$r \div s = \pi_A(r) - \pi_A\big((\pi_A(r) \times s) - r\big)$$</div>
        <p><strong>Intuition:</strong> $(\pi_A(r) \times s)$ lists every ideal (student, core-course) pair; subtracting actual enrolments $r$ leaves the <em>missing</em> pairs; projecting those students gives everyone who missed at least one course; subtracting them from all students leaves only those who took <strong>every</strong> core course!</p>
      </li>
    </ul>

    <h3>Extended Relational Algebra</h3>
    <ul>
      <li><strong>Generalized Projection ($\pi_{F_1, F_2, \dots, F_n}(E)$):</strong> allows arithmetic or string expressions in the projection list, e.g. $\pi_{\text{roll_no}, \text{marks} + 5}(\text{ENROLLS})$.</li>
      <li><strong>Aggregation &amp; Grouping (${}_{G_1,\dots,G_k}\mathcal{G}_{F_1(A_1),\dots}(E)$):</strong> groups rows by $G_i$ and applies <code>sum</code>, <code>avg</code>, <code>count</code>, <code>min</code>, <code>max</code> — e.g. ${}_{\text{dept_id}}\mathcal{G}_{\text{avg(marks)}}(\text{STUDENT})$.</li>
      <li><strong>Outer Joins:</strong> preserve unmatched rows by padding the missing side with <code>NULL</code>:
        <ul>
          <li><strong>Left Outer Join ($r \mathbin{\text{⟕}} s$):</strong> keeps every row of $r$ (e.g. list all students, even those not yet enrolled in any course).</li>
          <li><strong>Right Outer Join ($r \mathbin{\text{⟖}} s$):</strong> keeps every row of $s$.</li>
          <li><strong>Full Outer Join ($r \mathbin{\text{⟗}} s$):</strong> keeps all unmatched rows from both sides.</li>
        </ul>
      </li>
      <li><strong>Semi-Join ($r \mathbin{\text{⋉}} s$):</strong> returns rows of $r$ that have at least one match in $s$, without attaching $s$'s columns (used heavily in distributed query optimisation to reduce network traffic).</li>
    </ul>
  </div>
</div>

<div class="syllabus-section">
  <h2>Going Beyond: Query Trees &amp; How Databases Optimise Your SQL</h2>
  <div class="unit">
    <p>When you run a SQL query in PostgreSQL, the planner converts it into a <strong>relational algebra expression tree</strong> and applies algebraic equivalence rules to make it orders of magnitude faster. The most important rule is <strong>Selection Pushdown</strong>:</p>
    <div class="formula-block">$$\sigma_{\text{dept_id} = \text{'AI'}}(\text{STUDENT} \bowtie \text{ENROLLS}) \equiv \sigma_{\text{dept_id} = \text{'AI'}}(\text{STUDENT}) \bowtie \text{ENROLLS}$$</div>
    <p><strong>Why it matters:</strong> If NIET has 5,000 students and 50,000 enrolments, joining first and filtering second processes 50,000 rows; pushing $\sigma$ down to <code>STUDENT</code> first shrinks the input to ~200 AI students <em>before</em> the join even begins!</p>
  </div>
</div>

<div class="syllabus-section" style="margin-top: 50px;">
  <div class="topic-navigation">
    <div class="prev-topic">
      <a href="/syllabus/bt201co/introduction-to-relational-databases/">← Previous: 3.1 Introduction to Relational Databases</a>
    </div>
    <div class="next-topic">
      <a href="/syllabus/bt201co/modification-of-database/">Next: 3.3 Modification of Database →</a>
    </div>
  </div>
  <div style="text-align: center; margin-top: 30px;">
    <a href="/syllabus/bt201co/" class="back-link">Back to Course Syllabus</a>
  </div>
</div>

<script>
const RA_STUDENTS = [
  { roll_no: 'AI-01', name: 'Sita', dept_id: 'AI', marks: 88 },
  { roll_no: 'AI-02', name: 'Ram',  dept_id: 'AI', marks: 74 },
  { roll_no: 'CE-01', name: 'Nabin', dept_id: 'CE', marks: 91 },
  { roll_no: 'BM-01', name: 'Hari', dept_id: 'BM', marks: 65 }
];
const RA_DEPTS = [
  { dept_id: 'AI', dept_name: 'BTech AI' },
  { dept_id: 'CE', dept_name: 'Computer Engg' },
  { dept_id: 'EE', dept_name: 'Electrical Engg' }
];
const RA_AI_CLUB = [
  { roll_no: 'AI-01', name: 'Sita' },
  { roll_no: 'CE-01', name: 'Nabin' }
];
const RA_ROBO_CLUB = [
  { roll_no: 'CE-01', name: 'Nabin' },
  { roll_no: 'BM-01', name: 'Hari' }
];
const RA_ENROLLS = [
  { roll_no: 'AI-01', course: 'BT201' },
  { roll_no: 'AI-01', course: 'BT202' },
  { roll_no: 'AI-02', course: 'BT201' },
  { roll_no: 'CE-01', course: 'BT201' },
  { roll_no: 'CE-01', course: 'BT202' }
];
const RA_CORE = [
  { course: 'BT201' },
  { course: 'BT202' }
];

function renderTable(elId, cols, rows, hlIndices) {
  const el = document.getElementById(elId);
  let html = '<thead><tr>' + cols.map(c => '<th>' + c + '</th>').join('') + '</tr></thead><tbody>';
  rows.forEach((r, i) => {
    const cls = hlIndices && hlIndices.includes(i) ? ' class="hl-green"' : '';
    html += '<tr' + cls + '>' + cols.map(c => '<td>' + (r[c] === null ? '<em>NULL</em>' : r[c]) + '</td>').join('') + '</tr>';
  });
  html += '</tbody>';
  el.innerHTML = html;
}

function runRA(op, btn) {
  if (btn) {
    document.querySelectorAll('#ra-buttons .ic-pill').forEach(b => b.classList.remove('active'));
    btn.classList.add('active');
  }
  const expr = document.getElementById('ra-expr');
  const sql = document.getElementById('ra-sql');
  const exp = document.getElementById('ra-explain');
  const in2Col = document.getElementById('ra-in2-col');

  if (op === 'select') {
    in2Col.style.display = 'none';
    expr.innerHTML = '&sigma;<sub>marks &ge; 80</sub>(STUDENT)';
    sql.textContent = 'SELECT * FROM student WHERE marks >= 80;';
    exp.textContent = 'Horizontal filter: scans every row of STUDENT and keeps only rows where marks >= 80.';
    document.getElementById('ra-in1-title').textContent = 'STUDENT';
    renderTable('ra-in1', ['roll_no','name','dept_id','marks'], RA_STUDENTS, [0, 2]);
    renderTable('ra-out', ['roll_no','name','dept_id','marks'], RA_STUDENTS.filter(r => r.marks >= 80));
  } else if (op === 'project') {
    in2Col.style.display = 'none';
    expr.innerHTML = '&pi;<sub>dept_id</sub>(STUDENT)';
    sql.textContent = 'SELECT DISTINCT dept_id FROM student;';
    exp.textContent = 'Vertical slice: keeps only dept_id and automatically eliminates the duplicate "AI" row (set semantics).';
    document.getElementById('ra-in1-title').textContent = 'STUDENT';
    renderTable('ra-in1', ['roll_no','name','dept_id','marks'], RA_STUDENTS, [0,1,2,3]);
    renderTable('ra-out', ['dept_id'], [{dept_id:'AI'},{dept_id:'CE'},{dept_id:'BM'}]);
  } else if (op === 'pipeline') {
    in2Col.style.display = 'none';
    expr.innerHTML = '&pi;<sub>name, marks</sub>(&sigma;<sub>dept_id = \'AI\'</sub>(STUDENT))';
    sql.textContent = "SELECT DISTINCT name, marks FROM student WHERE dept_id = 'AI';";
    exp.textContent = 'Closure in action: first select AI students (rows 1 & 2), then project only name and marks.';
    document.getElementById('ra-in1-title').textContent = 'STUDENT';
    renderTable('ra-in1', ['roll_no','name','dept_id','marks'], RA_STUDENTS, [0, 1]);
    renderTable('ra-out', ['name','marks'], RA_STUDENTS.filter(r => r.dept_id === 'AI').map(r => ({name:r.name, marks:r.marks})));
  } else if (op === 'union') {
    in2Col.style.display = 'block';
    expr.innerHTML = 'AI_CLUB &cup; ROBO_CLUB';
    sql.textContent = 'SELECT * FROM ai_club UNION SELECT * FROM robo_club;';
    exp.textContent = 'Combines both union-compatible relations; Nabin (CE-01) appears once in the result.';
    document.getElementById('ra-in1-title').textContent = 'AI_CLUB';
    document.getElementById('ra-in2-title').textContent = 'ROBO_CLUB';
    renderTable('ra-in1', ['roll_no','name'], RA_AI_CLUB, [0,1]);
    renderTable('ra-in2', ['roll_no','name'], RA_ROBO_CLUB, [0,1]);
    renderTable('ra-out', ['roll_no','name'], [RA_AI_CLUB[0], RA_AI_CLUB[1], RA_ROBO_CLUB[1]]);
  } else if (op === 'diff') {
    in2Col.style.display = 'block';
    expr.innerHTML = 'AI_CLUB &minus; ROBO_CLUB';
    sql.textContent = 'SELECT * FROM ai_club EXCEPT SELECT * FROM robo_club;';
    exp.textContent = 'Keeps students in AI_CLUB who are NOT in ROBO_CLUB (only Sita survives).';
    document.getElementById('ra-in1-title').textContent = 'AI_CLUB';
    document.getElementById('ra-in2-title').textContent = 'ROBO_CLUB';
    renderTable('ra-in1', ['roll_no','name'], RA_AI_CLUB, [0]);
    renderTable('ra-in2', ['roll_no','name'], RA_ROBO_CLUB, []);
    renderTable('ra-out', ['roll_no','name'], [RA_AI_CLUB[0]]);
  } else if (op === 'intersect') {
    in2Col.style.display = 'block';
    expr.innerHTML = 'AI_CLUB &cap; ROBO_CLUB';
    sql.textContent = 'SELECT * FROM ai_club INTERSECT SELECT * FROM robo_club;';
    exp.textContent = 'Keeps only students present in BOTH clubs (Nabin).';
    document.getElementById('ra-in1-title').textContent = 'AI_CLUB';
    document.getElementById('ra-in2-title').textContent = 'ROBO_CLUB';
    renderTable('ra-in1', ['roll_no','name'], RA_AI_CLUB, [1]);
    renderTable('ra-in2', ['roll_no','name'], RA_ROBO_CLUB, [0]);
    renderTable('ra-out', ['roll_no','name'], [RA_AI_CLUB[1]]);
  } else if (op === 'join') {
    in2Col.style.display = 'block';
    expr.innerHTML = 'STUDENT &#x22C8; DEPARTMENT';
    sql.textContent = 'SELECT * FROM student NATURAL JOIN department;';
    exp.textContent = 'Matches rows with identical dept_id. Notice Hari (BM) and Electrical (EE) have no match and are dropped!';
    document.getElementById('ra-in1-title').textContent = 'STUDENT';
    document.getElementById('ra-in2-title').textContent = 'DEPARTMENT';
    renderTable('ra-in1', ['roll_no','name','dept_id','marks'], RA_STUDENTS, [0,1,2]);
    renderTable('ra-in2', ['dept_id','dept_name'], RA_DEPTS, [0,1]);
    renderTable('ra-out', ['roll_no','name','dept_id','dept_name','marks'], [
      {roll_no:'AI-01', name:'Sita', dept_id:'AI', dept_name:'BTech AI', marks:88},
      {roll_no:'AI-02', name:'Ram', dept_id:'AI', dept_name:'BTech AI', marks:74},
      {roll_no:'CE-01', name:'Nabin', dept_id:'CE', dept_name:'Computer Engg', marks:91}
    ]);
  } else if (op === 'leftjoin') {
    in2Col.style.display = 'block';
    expr.innerHTML = 'STUDENT &#x27D5; DEPARTMENT';
    sql.textContent = 'SELECT * FROM student NATURAL LEFT OUTER JOIN department;';
    exp.textContent = 'Preserves ALL rows from STUDENT: Hari (BM-01) stays in the result with dept_name padded as NULL.';
    document.getElementById('ra-in1-title').textContent = 'STUDENT';
    document.getElementById('ra-in2-title').textContent = 'DEPARTMENT';
    renderTable('ra-in1', ['roll_no','name','dept_id','marks'], RA_STUDENTS, [0,1,2,3]);
    renderTable('ra-in2', ['dept_id','dept_name'], RA_DEPTS, [0,1]);
    renderTable('ra-out', ['roll_no','name','dept_id','dept_name','marks'], [
      {roll_no:'AI-01', name:'Sita', dept_id:'AI', dept_name:'BTech AI', marks:88},
      {roll_no:'AI-02', name:'Ram', dept_id:'AI', dept_name:'BTech AI', marks:74},
      {roll_no:'CE-01', name:'Nabin', dept_id:'CE', dept_name:'Computer Engg', marks:91},
      {roll_no:'BM-01', name:'Hari', dept_id:'BM', dept_name:null, marks:65}
    ]);
  } else if (op === 'group') {
    in2Col.style.display = 'none';
    expr.innerHTML = '<sub>dept_id</sub>&#x1D4A2;<sub>avg(marks) as avg_marks</sub>(STUDENT)';
    sql.textContent = 'SELECT dept_id, AVG(marks) AS avg_marks FROM student GROUP BY dept_id;';
    exp.textContent = 'Groups tuples by dept_id and computes the average marks per department.';
    document.getElementById('ra-in1-title').textContent = 'STUDENT';
    renderTable('ra-in1', ['roll_no','name','dept_id','marks'], RA_STUDENTS, [0,1,2,3]);
    renderTable('ra-out', ['dept_id','avg_marks'], [
      {dept_id:'AI', avg_marks:81},
      {dept_id:'CE', avg_marks:91},
      {dept_id:'BM', avg_marks:65}
    ]);
  } else if (op === 'divide') {
    in2Col.style.display = 'block';
    expr.innerHTML = 'ENROLLS &divide; CORE_COURSES';
    sql.textContent = 'SELECT roll_no FROM enrolls WHERE course IN (SELECT course FROM core_courses) GROUP BY roll_no HAVING COUNT(*) = (SELECT COUNT(*) FROM core_courses);';
    exp.textContent = 'Finds students who took ALL core courses (both BT201 and BT202). AI-02 missed BT202, so only AI-01 and CE-01 qualify.';
    document.getElementById('ra-in1-title').textContent = 'ENROLLS';
    document.getElementById('ra-in2-title').textContent = 'CORE_COURSES';
    renderTable('ra-in1', ['roll_no','course'], RA_ENROLLS, [0,1,3,4]);
    renderTable('ra-in2', ['course'], RA_CORE, [0,1]);
    renderTable('ra-out', ['roll_no'], [{roll_no:'AI-01'}, {roll_no:'CE-01'}]);
  }
}
runRA('select');
</script>
{% endraw %}

<style>
.unit h3 { display: block; }
.formula-block { background: #f8fafc; border: 1px solid #e2e8f0; border-left: 3px solid #111; border-radius: 6px; padding: 10px 14px; margin: 12px 0 16px; overflow-x: auto; }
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
.ra-expr-box { background: #f8fafc; border: 1px solid #e2e8f0; border-left: 3px solid #111; border-radius: 6px; padding: 12px 14px; margin-bottom: 14px; font-size: 0.9rem; }
.ra-label { display: inline-block; background: #111; color: #fff; font-size: 0.72rem; font-weight: 700; padding: 2px 6px; border-radius: 4px; margin-right: 6px; text-transform: uppercase; }
.ra-math { font-family: Georgia, serif; font-size: 1.02rem; font-weight: 600; }
.ra-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(260px, 1fr)); gap: 14px; }
.ra-subhead { font-size: 0.8rem; font-weight: 700; text-transform: uppercase; letter-spacing: 0.5px; color: #475569; margin-bottom: 6px; }
.ic-table-wrap { overflow-x: auto; }
.ic-table { width: 100%; border-collapse: collapse; font-size: 0.86rem; }
.ic-table th, .ic-table td { border: 1px solid #e2e8f0; padding: 6px 10px; text-align: left; }
.ic-table th { background: #f8fafc; font-weight: 700; }
.hl-green td { background: #dcfce7; }
code { font-family: 'Courier New', Courier, monospace; }
</style>
