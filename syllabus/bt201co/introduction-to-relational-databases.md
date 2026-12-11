---
layout: default
title: "3.1 Introduction to Relational Databases"
course_code: BT201CO
permalink: /syllabus/bt201co/introduction-to-relational-databases/
---
{% raw %}
<div class="syllabus-header">
  <h1>3.1 Introduction to Relational Databases <small>(BT201CO)</small></h1>
</div>

<div class="syllabus-section">
  <h2>Why the Relational Model Won</h2>
  <div class="unit">
    <p>Before 1970, databases were tangled webs of pointers (hierarchical and network models). Writing a query meant writing loops that followed memory addresses. When <strong>E. F. Codd</strong> introduced the <strong>Relational Model</strong>, he borrowed one of the simplest, cleanest ideas in mathematics: a <strong>relation</strong> (a table of rows and columns) governed by set theory.</p>
    <p><strong>Analogy — Spreadsheet vs. Relational Table:</strong> At first glance, a relational table looks like an Excel sheet. The crucial difference is <em>discipline</em>: in a spreadsheet you can merge cells, type "N/A" inside a number column, leave two identical rows, or cram three phone numbers into one cell. A relational table enforces strict mathematical rules — every column has a fixed <strong>domain</strong>, every cell is <strong>atomic</strong>, every row is <strong>unique</strong>, and tables link to each other by <strong>matching key values</strong> rather than fragile cell coordinates.</p>
  </div>
</div>

<div class="syllabus-section">
  <h2>Mathematical Foundation of a Relation</h2>
  <div class="unit">
    <p>Formally, given sets (domains) $D_1, D_2, \dots, D_n$, a <strong>relation</strong> $r$ is a <em>subset</em> of their Cartesian product:</p>
    <div class="formula-block">$$r \subseteq D_1 \times D_2 \times \dots \times D_n$$</div>
    <p>Think of $D_1 \times D_2 \times \dots \times D_n$ as the universe of <em>every conceivable combination</em> of roll numbers, names, programs and marks — including nonsense combinations that never happened. The relation $r$ at any moment is just the tiny subset of tuples that are <strong>actually true in the real world</strong> (the miniworld).</p>

    <h3>Formal vs. SQL Terminology</h3>
    <table class="exam-table">
      <thead><tr><th>Formal Term</th><th>SQL / Informal Term</th><th>Meaning (NIET Example)</th></tr></thead>
      <tbody>
        <tr><td><strong>Relation</strong></td><td>Table</td><td><code>STUDENT</code> — a set of tuples sharing the same schema</td></tr>
        <tr><td><strong>Tuple</strong></td><td>Row / Record</td><td><code>('AI-01', 'Sita Sharma', 'BTAI', 88)</code></td></tr>
        <tr><td><strong>Attribute</strong></td><td>Column / Field</td><td><code>roll_no</code>, <code>name</code>, <code>dept_id</code>, <code>marks</code></td></tr>
        <tr><td><strong>Domain</strong></td><td>Data type + valid range</td><td><code>marks &isin; [0, 100]</code>; <code>dept_id &isin; {'AI', 'CE', 'BM'}</code></td></tr>
        <tr><td><strong>Degree (Arity)</strong></td><td>Number of columns</td><td>4 (for <code>STUDENT(roll_no, name, dept_id, marks)</code>)</td></tr>
        <tr><td><strong>Cardinality</strong></td><td>Number of rows</td><td>Current count of enrolled students</td></tr>
        <tr><td><strong>Relation Schema</strong></td><td>Table definition</td><td><code>STUDENT(roll_no, name, dept_id, marks)</code> (intension)</td></tr>
        <tr><td><strong>Relation Instance</strong></td><td>Table snapshot</td><td>The rows stored today (extension)</td></tr>
      </tbody>
    </table>

    <h3>Six Strict Properties of a Mathematical Relation</h3>
    <ol>
      <li><strong>Atomic values (1NF):</strong> each cell holds a single indivisible value — no lists or nested tables inside a cell.</li>
      <li><strong>Distinct attribute names:</strong> no two columns in the same table share a name.</li>
      <li><strong>Homogeneous columns:</strong> every value in column $A_i$ comes from domain $D_i$ (or is <code>NULL</code>).</li>
      <li><strong>Row order is irrelevant:</strong> a relation is a <em>set</em> of tuples, not a list.</li>
      <li><strong>Column order is irrelevant (in theory):</strong> attributes are identified by name, not position.</li>
      <li><strong>No duplicate tuples:</strong> every row must be distinguishable (guaranteed by a primary key).</li>
    </ol>
    <p><em>Beyond the syllabus — Sets vs. Multisets (Bags):</em> In pure relational theory, relations are <strong>sets</strong> (duplicates are automatically eliminated). In real SQL (PostgreSQL, MySQL), query results are <strong>multisets (bags)</strong> by default because removing duplicates requires expensive sorting/hashing — you only pay that cost when you write <code>SELECT DISTINCT</code>.</p>
  </div>
</div>

<div class="syllabus-section">
  <h2>Interactive Explorer: Relation Anatomy &amp; Integrity Tester</h2>
  <div class="unit">
    <p>Explore the formal parts of a relational table below, then switch to <strong>Test Integrity Constraints</strong> to see how a DBMS guards its rules when new rows arrive.</p>

    <div class="interactive-card" id="rel-explorer">
      <div class="ic-tabs">
        <button class="ic-tab active" onclick="setRelTab('anatomy', this)">1. Relation Anatomy</button>
        <button class="ic-tab" onclick="setRelTab('integrity', this)">2. Test Integrity Constraints</button>
      </div>

      <div id="rel-pane-anatomy">
        <div class="ic-pill-row">
          <button class="ic-pill active" onclick="highlightAnatomy('all', this)">Overview</button>
          <button class="ic-pill" onclick="highlightAnatomy('schema', this)">Relation Schema</button>
          <button class="ic-pill" onclick="highlightAnatomy('pk', this)">Primary Key (PK)</button>
          <button class="ic-pill" onclick="highlightAnatomy('fk', this)">Foreign Key (FK)</button>
          <button class="ic-pill" onclick="highlightAnatomy('tuple', this)">Tuple (Row)</button>
          <button class="ic-pill" onclick="highlightAnatomy('domain', this)">Domain / Atomic Cell</button>
        </div>

        <div class="ic-info" id="anatomy-info">
          <strong>Overview:</strong> <code>STUDENT</code> has <strong>Degree = 4</strong> (columns) and <strong>Cardinality = 4</strong> (rows). Click any concept above to inspect it on the live table.
        </div>

        <div class="ic-table-wrap">
          <table class="ic-table" id="anatomy-table">
            <thead>
              <tr id="an-head">
                <th class="an-pk">roll_no <span class="badge-pk">PK</span></th>
                <th>name</th>
                <th class="an-fk">dept_id <span class="badge-fk">FK</span></th>
                <th class="an-dom">marks</th>
              </tr>
            </thead>
            <tbody>
              <tr class="an-row-1">
                <td class="an-pk">AI-01</td><td>Sita Sharma</td><td class="an-fk">AI</td><td class="an-dom">88</td>
              </tr>
              <tr>
                <td class="an-pk">AI-02</td><td>Ram Thapa</td><td class="an-fk">AI</td><td class="an-dom">74</td>
              </tr>
              <tr>
                <td class="an-pk">CE-01</td><td>Nabin Gurung</td><td class="an-fk">CE</td><td class="an-dom">91</td>
              </tr>
              <tr>
                <td class="an-pk">BM-01</td><td>Hari KC</td><td class="an-fk">BM</td><td class="an-dom">NULL</td>
              </tr>
            </tbody>
          </table>
        </div>
        <p class="ic-caption">Referenced parent table: <code>DEPARTMENT(<strong>dept_id</strong>)</code> currently contains <code>{'AI', 'CE', 'BM'}</code>. Allowed <code>marks</code> domain: integers <code>0..100</code> or <code>NULL</code>.</p>
      </div>

      <div id="rel-pane-integrity" style="display:none;">
        <p style="margin-top:0; font-size:0.92rem;">Click any candidate <code>INSERT</code> below to simulate the DBMS constraint checker:</p>
        <div class="ic-pill-row">
          <button class="ic-pill" onclick="testInsert('valid')">Valid Row ('AI-03', 'Maya', 'AI', 82)</button>
          <button class="ic-pill" onclick="testInsert('dup_pk')">Duplicate PK ('AI-01', 'Kiran', 'CE', 70)</button>
          <button class="ic-pill" onclick="testInsert('null_pk')">NULL PK (NULL, 'Rita', 'AI', 65)</button>
          <button class="ic-pill" onclick="testInsert('bad_domain')">Bad Domain ('CE-02', 'Bikash', 'CE', 125)</button>
          <button class="ic-pill" onclick="testInsert('bad_fk')">Bad FK ('XX-01', 'Asha', 'XX', 78)</button>
        </div>
        <div class="ic-result" id="integrity-output">
          Select a test row above to see whether PostgreSQL accepts or rejects it — and which relational integrity rule fires.
        </div>
      </div>
    </div>
  </div>
</div>

<div class="syllabus-section">
  <h2>Relational Schema Diagrams &amp; Integrity Constraints</h2>
  <div class="unit">
    <p>A <strong>schema diagram</strong> draws each relation as a strip of column boxes, underlining primary keys and drawing arrows from every foreign key to the primary key it references:</p>

    <div class="diagram-box">
      <svg viewBox="0 0 740 215" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Relational schema diagram with PKs and FK arrows">
        <defs>
          <marker id="fk-arr" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto">
            <path d="M 0 1 L 10 5 L 0 9 z" fill="#2563eb"/>
          </marker>
        </defs>
        <!-- DEPARTMENT -->
        <text x="20" y="24" font-size="11.5" font-weight="700" fill="currentColor">DEPARTMENT</text>
        <rect x="20" y="32" width="80" height="28" fill="#eff6ff" stroke="#2563eb" stroke-width="1.4"/>
        <text x="60" y="50" text-anchor="middle" font-size="11" font-weight="700" text-decoration="underline" fill="#1e3a8a">dept_id</text>
        <rect x="100" y="32" width="110" height="28" fill="#f8fafc" stroke="#64748b" stroke-width="1.2"/>
        <text x="155" y="50" text-anchor="middle" font-size="11" fill="#0f172a">dept_name</text>
        <rect x="210" y="32" width="90" height="28" fill="#f8fafc" stroke="#64748b" stroke-width="1.2"/>
        <text x="255" y="50" text-anchor="middle" font-size="11" fill="#0f172a">building</text>

        <!-- STUDENT -->
        <text x="20" y="102" font-size="11.5" font-weight="700" fill="currentColor">STUDENT</text>
        <rect x="20" y="110" width="80" height="28" fill="#eff6ff" stroke="#2563eb" stroke-width="1.4"/>
        <text x="60" y="128" text-anchor="middle" font-size="11" font-weight="700" text-decoration="underline" fill="#1e3a8a">roll_no</text>
        <rect x="100" y="110" width="100" height="28" fill="#f8fafc" stroke="#64748b" stroke-width="1.2"/>
        <text x="150" y="128" text-anchor="middle" font-size="11" fill="#0f172a">name</text>
        <rect x="200" y="110" width="80" height="28" fill="#fef3c7" stroke="#d97706" stroke-width="1.4"/>
        <text x="240" y="128" text-anchor="middle" font-size="11" font-weight="600" fill="#92400e">dept_id</text>
        <rect x="280" y="110" width="70" height="28" fill="#f8fafc" stroke="#64748b" stroke-width="1.2"/>
        <text x="315" y="128" text-anchor="middle" font-size="11" fill="#0f172a">city</text>

        <!-- COURSE -->
        <text x="430" y="24" font-size="11.5" font-weight="700" fill="currentColor">COURSE</text>
        <rect x="430" y="32" width="95" height="28" fill="#eff6ff" stroke="#2563eb" stroke-width="1.4"/>
        <text x="477" y="50" text-anchor="middle" font-size="11" font-weight="700" text-decoration="underline" fill="#1e3a8a">course_code</text>
        <rect x="525" y="32" width="110" height="28" fill="#f8fafc" stroke="#64748b" stroke-width="1.2"/>
        <text x="580" y="50" text-anchor="middle" font-size="11" fill="#0f172a">title</text>
        <rect x="635" y="32" width="75" height="28" fill="#f8fafc" stroke="#64748b" stroke-width="1.2"/>
        <text x="672" y="50" text-anchor="middle" font-size="11" fill="#0f172a">credits</text>

        <!-- ENROLLS -->
        <text x="430" y="164" font-size="11.5" font-weight="700" fill="currentColor">ENROLLS</text>
        <rect x="430" y="172" width="85" height="28" fill="#fef3c7" stroke="#2563eb" stroke-width="1.4"/>
        <text x="472" y="190" text-anchor="middle" font-size="11" font-weight="700" text-decoration="underline" fill="#1e3a8a">roll_no</text>
        <rect x="515" y="172" width="95" height="28" fill="#fef3c7" stroke="#2563eb" stroke-width="1.4"/>
        <text x="562" y="190" text-anchor="middle" font-size="11" font-weight="700" text-decoration="underline" fill="#1e3a8a">course_code</text>
        <rect x="610" y="172" width="80" height="28" fill="#f8fafc" stroke="#64748b" stroke-width="1.2"/>
        <text x="650" y="190" text-anchor="middle" font-size="11" fill="#0f172a">marks</text>

        <!-- FK arrows -->
        <polyline points="240,110 240,78 60,78 60,62" fill="none" stroke="#2563eb" stroke-width="1.6" marker-end="url(#fk-arr)"/>
        <polyline points="472,172 472,152 60,152 60,140" fill="none" stroke="#2563eb" stroke-width="1.6" marker-end="url(#fk-arr)"/>
        <polyline points="562,172 562,112 477,112 477,62" fill="none" stroke="#2563eb" stroke-width="1.6" marker-end="url(#fk-arr)"/>
      </svg>
    </div>

    <h3>The Four Pillars of Relational Integrity</h3>
    <ul>
      <li><strong>Domain constraint:</strong> every value must belong to its column's data type and allowed range (<code>CHECK (marks BETWEEN 0 AND 100)</code>).</li>
      <li><strong>Key constraint:</strong> no two rows in a relation may have the same primary key (or <code>UNIQUE</code> alternate key) value.</li>
      <li><strong>Entity integrity constraint:</strong> no attribute of a <strong>primary key</strong> may ever be <code>NULL</code> (if you cannot identify an entity, it has no place in the table).</li>
      <li><strong>Referential integrity constraint:</strong> a foreign key value must either match an existing primary key in the referenced parent table, or be <code>NULL</code> (if nullable).</li>
    </ul>

    <h3>Going Deeper: <code>NULL</code> and Three-Valued Logic (3VL)</h3>
    <p>In SQL and the extended relational model, <code>NULL</code> means <em>unknown</em> or <em>not applicable</em> — never zero or empty string. Because comparing anything with an unknown value is itself unknown (<code>NULL = NULL</code> evaluates to <code>UNKNOWN</code>, not <code>TRUE</code>!), relational databases use <strong>three-valued logic</strong>:</p>
    <table class="exam-table">
      <thead><tr><th>Expression</th><th>Result</th><th>Why it surprises beginners</th></tr></thead>
      <tbody>
        <tr><td><code>NULL = NULL</code></td><td><code>UNKNOWN</code></td><td>Two unknown marks might or might not be equal — use <code>IS NULL</code> instead!</td></tr>
        <tr><td><code>TRUE AND UNKNOWN</code></td><td><code>UNKNOWN</code></td><td>Result depends on what the unknown value turns out to be</td></tr>
        <tr><td><code>FALSE AND UNKNOWN</code></td><td><code>FALSE</code></td><td><code>FALSE AND anything</code> is always <code>FALSE</code></td></tr>
        <tr><td><code>TRUE OR UNKNOWN</code></td><td><code>TRUE</code></td><td><code>TRUE OR anything</code> is always <code>TRUE</code></td></tr>
        <tr><td><code>NOT UNKNOWN</code></td><td><code>UNKNOWN</code></td><td>The opposite of unknown is still unknown</td></tr>
      </tbody>
    </table>
    <p><em>Practical consequence:</em> A <code>WHERE</code> clause keeps only rows that evaluate to <code>TRUE</code> — rows that evaluate to <code>UNKNOWN</code> are dropped silently.</p>
  </div>
</div>

<div class="syllabus-section" style="margin-top: 50px;">
  <div class="topic-navigation">
    <div class="prev-topic">
      <a href="/syllabus/bt201co/unit2-review/">← Previous: Unit 2 Review</a>
    </div>
    <div class="next-topic">
      <a href="/syllabus/bt201co/relational-algebra/">Next: 3.2 Relational Algebra →</a>
    </div>
  </div>
  <div style="text-align: center; margin-top: 30px;">
    <a href="/syllabus/bt201co/" class="back-link">Back to Course Syllabus</a>
  </div>
</div>

<script>
function setRelTab(tab, btn) {
  document.querySelectorAll('#rel-explorer .ic-tab').forEach(b => b.classList.remove('active'));
  btn.classList.add('active');
  document.getElementById('rel-pane-anatomy').style.display = tab === 'anatomy' ? 'block' : 'none';
  document.getElementById('rel-pane-integrity').style.display = tab === 'integrity' ? 'block' : 'none';
}

function highlightAnatomy(mode, btn) {
  document.querySelectorAll('#rel-pane-anatomy .ic-pill').forEach(b => b.classList.remove('active'));
  btn.classList.add('active');
  const tbl = document.getElementById('anatomy-table');
  tbl.querySelectorAll('th, td, tr').forEach(el => el.classList.remove('hl-blue', 'hl-amber', 'hl-green'));

  const info = document.getElementById('anatomy-info');
  if (mode === 'all') {
    info.innerHTML = '<strong>Overview:</strong> <code>STUDENT</code> has <strong>Degree = 4</strong> (columns) and <strong>Cardinality = 4</strong> (rows). Click any concept above to inspect it on the live table.';
  } else if (mode === 'schema') {
    document.getElementById('an-head').classList.add('hl-blue');
    info.innerHTML = '<strong>Relation Schema (Intension):</strong> <code>STUDENT(roll_no, name, dept_id, marks)</code> — the fixed column structure (Degree = 4).';
  } else if (mode === 'pk') {
    tbl.querySelectorAll('.an-pk').forEach(el => el.classList.add('hl-blue'));
    info.innerHTML = '<strong>Primary Key (Entity Integrity):</strong> <code>roll_no</code> uniquely identifies every tuple and can never be <code>NULL</code> or duplicated.';
  } else if (mode === 'fk') {
    tbl.querySelectorAll('.an-fk').forEach(el => el.classList.add('hl-amber'));
    info.innerHTML = '<strong>Foreign Key (Referential Integrity):</strong> every <code>dept_id</code> value must exist in parent table <code>DEPARTMENT</code> (<code>AI</code>, <code>CE</code>, <code>BM</code>).';
  } else if (mode === 'tuple') {
    tbl.querySelector('.an-row-1').classList.add('hl-green');
    info.innerHTML = '<strong>Tuple (Row):</strong> <code>(\'AI-01\', \'Sita Sharma\', \'AI\', 88)</code> represents one complete real-world student entity.';
  } else if (mode === 'domain') {
    tbl.querySelectorAll('.an-dom').forEach(el => el.classList.add('hl-green'));
    info.innerHTML = '<strong>Domain &amp; Atomic Values:</strong> each cell in <code>marks</code> holds a single integer in <code>0..100</code> (or <code>NULL</code> when an exam has not been graded yet).';
  }
}

function testInsert(caseId) {
  const out = document.getElementById('integrity-output');
  const cases = {
    valid: {
      ok: true,
      title: 'ACCEPTED — 1 row inserted',
      sql: "INSERT INTO student VALUES ('AI-03', 'Maya', 'AI', 82);",
      msg: 'All four rules pass: roll_no is unique & non-NULL, dept_id \'AI\' exists in DEPARTMENT, and marks 82 is within [0, 100].'
    },
    dup_pk: {
      ok: false,
      title: 'REJECTED — Key Constraint Violation',
      sql: "INSERT INTO student VALUES ('AI-01', 'Kiran', 'CE', 70);",
      msg: 'ERROR: duplicate key value violates unique constraint "student_pkey" — Key (roll_no)=(AI-01) already exists.'
    },
    null_pk: {
      ok: false,
      title: 'REJECTED — Entity Integrity Violation',
      sql: "INSERT INTO student VALUES (NULL, 'Rita', 'AI', 65);",
      msg: 'ERROR: null value in column "roll_no" violates not-null constraint — a primary key can never be NULL.'
    },
    bad_domain: {
      ok: false,
      title: 'REJECTED — Domain Constraint Violation',
      sql: "INSERT INTO student VALUES ('CE-02', 'Bikash', 'CE', 125);",
      msg: 'ERROR: new row violates check constraint "student_marks_check" — 125 is outside the allowed domain [0, 100].'
    },
    bad_fk: {
      ok: false,
      title: 'REJECTED — Referential Integrity Violation',
      sql: "INSERT INTO student VALUES ('XX-01', 'Asha', 'XX', 78);",
      msg: 'ERROR: insert violates foreign key constraint "student_dept_fkey" — Key (dept_id)=(XX) is not present in table "department".'
    }
  };
  const c = cases[caseId];
  out.className = 'ic-result ' + (c.ok ? 'ic-ok' : 'ic-err');
  out.innerHTML = '<strong>' + c.title + '</strong><br><code>' + c.sql + '</code><br><span style="display:block;margin-top:6px;">' + c.msg + '</span>';
}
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
.diagram-box { background: #f8fafc; border: 1px solid var(--border-color); padding: 16px; border-radius: 8px; margin: 18px 0; overflow-x: auto; }
.diagram-box svg { width: 100%; max-width: 740px; height: auto; display: block; margin: 0 auto; }
.interactive-card { background: #fff; border: 1px solid #e2e8f0; border-radius: 10px; padding: 18px; margin: 16px 0; box-shadow: 0 1px 3px rgba(0,0,0,0.04); }
.ic-tabs { display: flex; gap: 8px; border-bottom: 1px solid #e2e8f0; padding-bottom: 12px; margin-bottom: 14px; flex-wrap: wrap; }
.ic-tab { background: #f1f5f9; border: 1px solid #e2e8f0; color: #334155; padding: 6px 14px; border-radius: 6px; font-weight: 600; font-size: 0.88rem; cursor: pointer; }
.ic-tab.active { background: #111; color: #fff; border-color: #111; }
.ic-pill-row { display: flex; flex-wrap: wrap; gap: 8px; margin-bottom: 14px; }
.ic-pill { background: #f8fafc; border: 1px solid #cbd5e1; color: #1e293b; padding: 5px 11px; border-radius: 999px; font-size: 0.82rem; font-weight: 600; cursor: pointer; transition: all 0.15s; }
.ic-pill:hover { border-color: #111; }
.ic-pill.active { background: #111; color: #fff; border-color: #111; }
.ic-info { background: #f8fafc; border-left: 3px solid #111; padding: 10px 14px; border-radius: 4px; font-size: 0.9rem; margin-bottom: 14px; }
.ic-table-wrap { overflow-x: auto; }
.ic-table { width: 100%; border-collapse: collapse; font-size: 0.9rem; }
.ic-table th, .ic-table td { border: 1px solid #e2e8f0; padding: 8px 12px; text-align: left; transition: background 0.2s; }
.ic-table th { background: #f8fafc; font-weight: 700; }
.badge-pk { background: #dbeafe; color: #1e40af; font-size: 0.7rem; padding: 2px 5px; border-radius: 4px; margin-left: 4px; }
.badge-fk { background: #fef3c7; color: #92400e; font-size: 0.7rem; padding: 2px 5px; border-radius: 4px; margin-left: 4px; }
.hl-blue, .hl-blue td, .hl-blue th { background: #dbeafe !important; }
.hl-amber, .hl-amber td, .hl-amber th { background: #fef3c7 !important; }
.hl-green, .hl-green td, .hl-green th { background: #dcfce7 !important; }
.ic-caption { font-size: 0.82rem; color: var(--text-muted); margin-top: 10px; margin-bottom: 0; }
.ic-result { padding: 12px 14px; border-radius: 6px; font-size: 0.9rem; background: #f8fafc; border: 1px solid #e2e8f0; }
.ic-result.ic-ok { background: #f0fdf4; border-color: #86efac; color: #166534; }
.ic-result.ic-err { background: #fef2f2; border-color: #fca5a5; color: #991b1b; }
code { font-family: 'Courier New', Courier, monospace; }
</style>
