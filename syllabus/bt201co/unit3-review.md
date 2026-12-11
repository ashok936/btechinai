---
layout: default
title: "Unit 3 Review: Worked Queries, Lab Tasks and Exam Questions"
course_code: BT201CO
permalink: /syllabus/bt201co/unit3-review/
---
{% raw %}
<div class="syllabus-header">
  <h1>Unit 3 Review: Worked Queries, Lab Tasks and Exam Questions <small>(BT201CO)</small></h1>
</div>

<div class="syllabus-section">
  <h2>Worked Relational Algebra Queries (with Answers)</h2>
  <div class="unit">
    <p>Given the NIET relational schema:</p>
    <ul>
      <li><code>DEPARTMENT(<strong>dept_id</strong>, dept_name, building)</code></li>
      <li><code>STUDENT(<strong>roll_no</strong>, name, dept_id FK, city)</code></li>
      <li><code>COURSE(<strong>course_code</strong>, title, credits)</code></li>
      <li><code>ENROLLS(<strong>roll_no</strong>, <strong>course_code</strong>, marks)</code></li>
    </ul>

    <ol>
      <li><strong>Find the names of all students from Lalitpur.</strong>
        <details><summary><strong>Show Relational Algebra &amp; SQL</strong></summary>
          <p><strong>RA:</strong> $\pi_{\text{name}}(\sigma_{\text{city} = \text{'Lalitpur'}}(\text{STUDENT}))$</p>
          <pre><code class="language-sql">SELECT DISTINCT name FROM student WHERE city = 'Lalitpur';</code></pre>
        </details>
      </li>
      <li><strong>Find student names and their department names for all students in Block A.</strong>
        <details><summary><strong>Show Relational Algebra &amp; SQL</strong></summary>
          <div class="formula-block">$$\pi_{\text{name, dept_name}}\big(\text{STUDENT} \bowtie \sigma_{\text{building} = \text{'Block A'}}(\text{DEPARTMENT})\big)$$</div>
          <pre><code class="language-sql">SELECT s.name, d.dept_name
FROM student s JOIN department d ON s.dept_id = d.dept_id
WHERE d.building = 'Block A';</code></pre>
        </details>
      </li>
      <li><strong>Find roll numbers of students who have NOT enrolled in any course yet.</strong>
        <details><summary><strong>Show Relational Algebra &amp; SQL</strong></summary>
          <div class="formula-block">$$\pi_{\text{roll_no}}(\text{STUDENT}) - \pi_{\text{roll_no}}(\text{ENROLLS})$$</div>
          <pre><code class="language-sql">SELECT roll_no FROM student EXCEPT SELECT roll_no FROM enrolls;</code></pre>
        </details>
      </li>
      <li><strong>Find roll numbers of students who enrolled in BOTH <code>BT201CO</code> and <code>BT202CO</code>.</strong>
        <details><summary><strong>Show Relational Algebra &amp; SQL</strong></summary>
          <div class="formula-block">$$\pi_{\text{roll_no}}\big(\sigma_{\text{course_code}=\text{'BT201CO'}}(\text{ENROLLS})\big) \cap \pi_{\text{roll_no}}\big(\sigma_{\text{course_code}=\text{'BT202CO'}}(\text{ENROLLS})\big)$$</div>
        </details>
      </li>
      <li><strong>Find roll numbers of students who have enrolled in ALL 3-credit courses.</strong>
        <details><summary><strong>Show Relational Algebra &amp; SQL</strong></summary>
          <div class="formula-block">$$\pi_{\text{roll_no, course_code}}(\text{ENROLLS}) \div \pi_{\text{course_code}}\big(\sigma_{\text{credits}=3}(\text{COURSE})\big)$$</div>
        </details>
      </li>
      <li><strong>Give 5 bonus marks to every student enrolled in <code>BT201CO</code> (database modification).</strong>
        <details><summary><strong>Show Relational Algebra &amp; SQL</strong></summary>
          <div class="formula-block">$$\begin{aligned}
\text{ENROLLS} \leftarrow \; &\pi_{\text{roll_no, course_code, marks}+5}\big(\sigma_{\text{course_code}=\text{'BT201CO'}}(\text{ENROLLS})\big) \\
&\cup \; \sigma_{\text{course_code}\neq\text{'BT201CO'}}(\text{ENROLLS})
\end{aligned}$$</div>
          <pre><code class="language-sql">UPDATE enrolls SET marks = marks + 5 WHERE course_code = 'BT201CO';</code></pre>
        </details>
      </li>
    </ol>
  </div>
</div>

<div class="syllabus-section">
  <h2>Basic Lab Tasks (Gentle Warm-up Before Unit 4)</h2>
  <div class="unit">
    <p><em>Real SQL query labs start in Unit 4. These light tasks let you see Unit 3's relational concepts — inserting rows, retrieving data, and testing integrity — come alive in PostgreSQL and DBeaver.</em></p>
    <ol>
      <li><strong>Insert sample rows into your Unit 2 tables:</strong> insert at least 3 departments (<code>AI</code>, <code>CE</code>, <code>BM</code>), 5 students, and 3 courses using <code>INSERT INTO ... VALUES ...;</code>.</li>
      <li><strong>Retrieve data and match to Relational Algebra:</strong>
        <pre><code class="language-sql">-- σ (Selection)
SELECT * FROM student WHERE dept_id = 'AI';

-- π (Projection)
SELECT DISTINCT dept_id FROM student;

-- ⋈ (Join)
SELECT s.roll_no, s.name, d.dept_name
FROM student s JOIN department d ON s.dept_id = d.dept_id;</code></pre>
      </li>
      <li><strong>Practice safe modification:</strong> update one student's phone number with <code>UPDATE ... WHERE roll_no = ...</code>, then delete one test row with <code>DELETE FROM ... WHERE ...</code>.</li>
      <li><strong>Observe Referential Integrity on DELETE:</strong> try running <code>DELETE FROM department WHERE dept_id = 'AI';</code> while AI students still exist, and note the PostgreSQL error message.</li>
    </ol>
  </div>
</div>

<div class="syllabus-section">
  <h2>Quick Summary &amp; Exam Questions (PU Pattern)</h2>
  <div class="unit">
    <ul>
      <li>A relation is a subset of $D_1 \times \dots \times D_n$ with atomic values, unique rows and four integrity pillars (domain, key, entity, referential).</li>
      <li><code>NULL</code> uses three-valued logic (<code>TRUE</code>, <code>FALSE</code>, <code>UNKNOWN</code>); always check nulls with <code>IS NULL</code>.</li>
      <li>Six fundamental RA operators: $\sigma, \pi, \rho, \cup, -, \times$. Derived/extended: $\cap, \bowtie, \bowtie_\theta, \div$, outer joins (⟕, ⟖, ⟗), generalized projection and grouping ($\mathcal{G}$).</li>
      <li>Database modifications use assignment ($\leftarrow$): deletion ($r \leftarrow r - E$), insertion ($r \leftarrow r \cup E$), and update via generalized projection.</li>
    </ul>

    <h3>Short Questions (2–4 marks)</h3>
    <ol>
      <li>Define relation, tuple, attribute, domain, degree and cardinality with an example.</li>
      <li>State entity integrity and referential integrity constraints.</li>
      <li>Why does <code>NULL = NULL</code> evaluate to <code>UNKNOWN</code> in SQL?</li>
      <li>What is union compatibility? Which relational algebra operators require it?</li>
      <li>Differentiate natural join ($\bowtie$) and left outer join (⟕) with a small table example.</li>
      <li>Write the relational algebra expression for inserting a new tuple and deleting tuples matching a condition.</li>
    </ol>

    <h3>Long Questions (6–10 marks)</h3>
    <ol>
      <li>Explain the six fundamental operations of relational algebra with syntax, examples and equivalent SQL.</li>
      <li>Explain the division ($\div$) operator in relational algebra. Show how it is expressed using fundamental operators and solve a "for all" query.</li>
      <li>Explain outer joins (left, right, full) and aggregation/grouping ($\mathcal{G}$) with worked examples.</li>
      <li>How are database modifications (insertion, deletion and updating) represented in relational algebra? Discuss what happens when a modification violates referential integrity.</li>
      <li>Given <code>EMPLOYEE(emp_id, name, dept_id, salary)</code> and <code>DEPARTMENT(dept_id, dept_name, city)</code>, write relational algebra expressions to: (a) list names of employees earning &gt; 60,000 in Kathmandu, (b) find departments with no employees, (c) give a 10% raise to employees in the 'AI' department.</li>
    </ol>
  </div>
</div>

<div class="syllabus-section" style="margin-top: 50px;">
  <div class="topic-navigation">
    <div class="prev-topic">
      <a href="/syllabus/bt201co/modification-of-database/">← Previous: 3.3 Modification of Database</a>
    </div>
    <div class="next-topic">
      <a href="/syllabus/bt201co/">Next: Back to Syllabus →</a>
    </div>
  </div>
  <div style="text-align: center; margin-top: 30px;">
    <a href="/syllabus/bt201co/" class="back-link">Back to Course Syllabus</a>
  </div>
</div>
{% endraw %}

<style>
.unit h3 { display: block; }
.formula-block { background: #f8fafc; border: 1px solid #e2e8f0; border-left: 3px solid #111; border-radius: 6px; padding: 10px 14px; margin: 10px 0 12px; overflow-x: auto; }
.formula-block mjx-container { margin: 4px 0 !important; }
.back-link { font-size: 0.9rem; font-weight: 600; text-decoration: none; color: var(--text-muted); border-bottom: 1px solid var(--border-color); padding-bottom: 4px; transition: all 0.2s ease; }
.back-link:hover { color: var(--text-main); border-color: var(--text-main); }
.topic-navigation { display: flex; justify-content: space-between; gap: 20px; border-top: 1px solid var(--border-color); padding-top: 25px; }
.topic-navigation a { text-decoration: none; font-weight: 700; color: var(--text-main); font-size: 0.95rem; }
.topic-navigation a:hover { color: var(--secondary); }
pre { background: var(--bg-secondary); padding: 15px; border-radius: 6px; overflow-x: auto; }
code { font-family: 'Courier New', Courier, monospace; }
details { margin-top: 6px; margin-bottom: 12px; }
summary { cursor: pointer; color: var(--secondary); }
</style>
