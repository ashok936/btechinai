---
layout: default
title: "Unit 2 Review: Case Studies, Practice and Exam Questions"
course_code: BT201CO
permalink: /syllabus/bt201co/unit2-review/
---
{% raw %}
<div class="syllabus-header">
  <h1>Unit 2 Review: Case Studies, Practice and Exam Questions <small>(BT201CO)</small></h1>
</div>

<div class="syllabus-section">
  <h2>Case Study A — Hospital Management System</h2>
  <div class="unit">
    <h3>Requirements</h3>
    <ol>
      <li>The hospital has departments (Cardiology, Orthopaedics, ...), each with a department ID, name and floor.</li>
      <li>Each doctor has a doctor ID, name, specialization and one or more phone numbers, and works in exactly one department. A department has many doctors and one doctor is its head.</li>
      <li>Each patient has a patient ID, name (first and last), date of birth, gender and address. The system shows the patient's age.</li>
      <li>A doctor treats many patients and a patient may see many doctors. For each visit we record the date and diagnosis.</li>
      <li>Patients may be admitted to a ward bed. A ward has a ward number and type (general, cabin, ICU). Beds are numbered 1, 2, 3 ... within each ward. A bed holds at most one patient at a time.</li>
      <li>Patient bills: each bill has a bill number, date and amount, and belongs to exactly one patient.</li>
    </ol>

    <div class="diagram-box">
      <svg viewBox="0 0 760 360" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Hospital Management System Chen ER diagram">
        <!-- DEPARTMENT - WORKS_IN - DOCTOR -->
        <rect x="40" y="90" width="120" height="34" fill="#f8fafc" stroke="#64748b" stroke-width="1.5"/>
        <text x="100" y="111" text-anchor="middle" font-size="11.5" font-weight="700" fill="#0f172a">DEPARTMENT</text>
        <line x1="100" y1="90" x2="100" y2="54" stroke="#94a3b8" stroke-width="1.2"/>
        <ellipse cx="100" cy="38" rx="40" ry="15" fill="#f8fafc" stroke="#64748b" stroke-width="1.2"/>
        <text x="100" y="42" text-anchor="middle" font-size="10.5" font-weight="700" text-decoration="underline" fill="#0f172a">dept_id</text>

        <rect x="330" y="90" width="110" height="34" fill="#f8fafc" stroke="#64748b" stroke-width="1.5"/>
        <text x="385" y="111" text-anchor="middle" font-size="11.5" font-weight="700" fill="#0f172a">DOCTOR</text>
        <line x1="385" y1="90" x2="410" y2="54" stroke="#94a3b8" stroke-width="1.2"/>
        <ellipse cx="415" cy="38" rx="44" ry="15" fill="#f8fafc" stroke="#64748b" stroke-width="1.2"/>
        <text x="415" y="42" text-anchor="middle" font-size="10.5" font-weight="700" text-decoration="underline" fill="#0f172a">doctor_id</text>
        <line x1="440" y1="102" x2="495" y2="75" stroke="#94a3b8" stroke-width="1.2"/>
        <ellipse cx="540" cy="68" rx="44" ry="17" fill="#f8fafc" stroke="#64748b" stroke-width="1.2"/>
        <ellipse cx="540" cy="68" rx="38" ry="12" fill="none" stroke="#64748b" stroke-width="1.1"/>
        <text x="540" y="72" text-anchor="middle" font-size="10.5" fill="#0f172a">phone</text>

        <!-- WORKS_IN -->
        <polygon points="245,56 290,78 245,100 200,78" fill="#f8fafc" stroke="#64748b" stroke-width="1.4"/>
        <text x="245" y="82" text-anchor="middle" font-size="9.5" font-weight="600" fill="#0f172a">WORKS_IN</text>
        <polyline points="160,96 175,96 175,78 200,78" fill="none" stroke="#64748b" stroke-width="1.4"/>
        <polyline points="160,101 180,101 180,82 200,82" fill="none" stroke="#64748b" stroke-width="1.4"/>
        <text x="184" y="72" font-size="10" font-weight="700" fill="#0f172a">1</text>
        <polyline points="290,76 315,76 315,96 330,96" fill="none" stroke="#64748b" stroke-width="1.4"/>
        <polyline points="290,81 310,81 310,101 330,101" fill="none" stroke="#64748b" stroke-width="1.4"/>
        <text x="305" y="72" font-size="10" font-weight="700" fill="#0f172a">N</text>

        <!-- HEADS -->
        <polygon points="245,114 290,136 245,158 200,136" fill="#f8fafc" stroke="#64748b" stroke-width="1.4"/>
        <text x="245" y="140" text-anchor="middle" font-size="9.5" font-weight="600" fill="#0f172a">HEADS</text>
        <polyline points="160,115 175,115 175,134 200,134" fill="none" stroke="#64748b" stroke-width="1.4"/>
        <polyline points="160,120 170,120 170,139 200,139" fill="none" stroke="#64748b" stroke-width="1.4"/>
        <text x="184" y="152" font-size="10" font-weight="700" fill="#0f172a">1</text>
        <polyline points="290,136 315,136 315,118 330,118" fill="none" stroke="#64748b" stroke-width="1.4"/>
        <text x="305" y="152" font-size="10" font-weight="700" fill="#0f172a">1</text>

        <!-- TREATS -->
        <line x1="385" y1="124" x2="385" y2="156" stroke="#64748b" stroke-width="1.4"/>
        <text x="395" y="144" font-size="10" font-weight="700" fill="#0f172a">M</text>
        <polygon points="385,156 430,178 385,200 340,178" fill="#f8fafc" stroke="#64748b" stroke-width="1.4"/>
        <text x="385" y="182" text-anchor="middle" font-size="9.5" font-weight="600" fill="#0f172a">TREATS</text>
        <line x1="430" y1="174" x2="475" y2="158" stroke="#94a3b8" stroke-width="1.2"/>
        <ellipse cx="515" cy="152" rx="44" ry="14" fill="#f8fafc" stroke="#64748b" stroke-width="1.2"/>
        <text x="515" y="156" text-anchor="middle" font-size="10" fill="#0f172a">visit_date</text>
        <line x1="430" y1="182" x2="475" y2="196" stroke="#94a3b8" stroke-width="1.2"/>
        <ellipse cx="515" cy="198" rx="44" ry="14" fill="#f8fafc" stroke="#64748b" stroke-width="1.2"/>
        <text x="515" y="202" text-anchor="middle" font-size="10" fill="#0f172a">diagnosis</text>

        <!-- PATIENT -->
        <line x1="385" y1="200" x2="385" y2="230" stroke="#64748b" stroke-width="1.4"/>
        <text x="395" y="220" font-size="10" font-weight="700" fill="#0f172a">N</text>
        <rect x="330" y="230" width="110" height="34" fill="#f8fafc" stroke="#64748b" stroke-width="1.5"/>
        <text x="385" y="251" text-anchor="middle" font-size="11.5" font-weight="700" fill="#0f172a">PATIENT</text>
        <line x1="330" y1="238" x2="290" y2="218" stroke="#94a3b8" stroke-width="1.2"/>
        <ellipse cx="255" cy="212" rx="34" ry="14" fill="#f8fafc" stroke="#64748b" stroke-width="1.2" stroke-dasharray="4,3"/>
        <text x="255" y="216" text-anchor="middle" font-size="10.5" fill="#0f172a">age</text>
        <line x1="330" y1="255" x2="288" y2="266" stroke="#94a3b8" stroke-width="1.2"/>
        <ellipse cx="242" cy="268" rx="45" ry="15" fill="#f8fafc" stroke="#64748b" stroke-width="1.2"/>
        <text x="242" y="272" text-anchor="middle" font-size="10.5" font-weight="700" text-decoration="underline" fill="#0f172a">patient_id</text>

        <!-- ADMITTED_TO - BED (weak) -->
        <line x1="440" y1="247" x2="495" y2="247" stroke="#64748b" stroke-width="1.4"/>
        <text x="467" y="240" font-size="10" font-weight="700" fill="#0f172a">1</text>
        <polygon points="545,226 595,247 545,268 495,247" fill="#f8fafc" stroke="#64748b" stroke-width="1.4"/>
        <text x="545" y="250" text-anchor="middle" font-size="8.5" font-weight="600" fill="#0f172a">ADMITTED_TO</text>
        <line x1="595" y1="247" x2="640" y2="247" stroke="#64748b" stroke-width="1.4"/>
        <text x="617" y="240" font-size="10" font-weight="700" fill="#0f172a">1</text>

        <rect x="640" y="230" width="90" height="36" fill="#eff6ff" stroke="#2563eb" stroke-width="1.8"/>
        <rect x="645" y="235" width="80" height="26" fill="none" stroke="#2563eb" stroke-width="1.3"/>
        <text x="685" y="252" text-anchor="middle" font-size="11.5" font-weight="700" fill="#1e3a8a">BED</text>
        <line x1="640" y1="262" x2="600" y2="282" stroke="#94a3b8" stroke-width="1.2"/>
        <ellipse cx="570" cy="292" rx="40" ry="14" fill="#f8fafc" stroke="#64748b" stroke-width="1.2"/>
        <text x="570" y="295" text-anchor="middle" font-size="10.5" font-weight="700" fill="#0f172a">bed_no</text>
        <line x1="548" y1="299" x2="592" y2="299" stroke="#0f172a" stroke-width="1.1" stroke-dasharray="3,2"/>

        <!-- HAS (identifying) - WARD -->
        <line x1="682" y1="266" x2="682" y2="286" stroke="#64748b" stroke-width="1.4"/>
        <line x1="688" y1="266" x2="688" y2="286" stroke="#64748b" stroke-width="1.4"/>
        <text x="698" y="280" font-size="10" font-weight="700" fill="#0f172a">N</text>
        <polygon points="685,286 720,302 685,318 650,302" fill="#f8fafc" stroke="#64748b" stroke-width="1.4"/>
        <polygon points="685,291 711,302 685,313 659,302" fill="none" stroke="#64748b" stroke-width="1.1"/>
        <text x="685" y="305" text-anchor="middle" font-size="9" font-weight="700" fill="#0f172a">HAS</text>
        <line x1="685" y1="318" x2="685" y2="328" stroke="#64748b" stroke-width="1.4"/>
        <text x="696" y="326" font-size="10" font-weight="700" fill="#0f172a">1</text>
        <rect x="642" y="328" width="86" height="28" fill="#f8fafc" stroke="#64748b" stroke-width="1.5"/>
        <text x="685" y="346" text-anchor="middle" font-size="11" font-weight="700" fill="#0f172a">WARD</text>
        <line x1="642" y1="342" x2="612" y2="342" stroke="#94a3b8" stroke-width="1.2"/>
        <ellipse cx="574" cy="342" rx="38" ry="14" fill="#f8fafc" stroke="#64748b" stroke-width="1.2"/>
        <text x="574" y="346" text-anchor="middle" font-size="10" font-weight="700" text-decoration="underline" fill="#0f172a">ward_no</text>

        <!-- PAYS - BILL -->
        <line x1="385" y1="264" x2="385" y2="284" stroke="#64748b" stroke-width="1.4"/>
        <text x="395" y="278" font-size="10" font-weight="700" fill="#0f172a">1</text>
        <polygon points="385,284 420,300 385,316 350,300" fill="#f8fafc" stroke="#64748b" stroke-width="1.4"/>
        <text x="385" y="303" text-anchor="middle" font-size="9" font-weight="600" fill="#0f172a">PAYS</text>
        <line x1="382" y1="316" x2="382" y2="328" stroke="#64748b" stroke-width="1.4"/>
        <line x1="388" y1="316" x2="388" y2="328" stroke="#64748b" stroke-width="1.4"/>
        <text x="398" y="325" font-size="10" font-weight="700" fill="#0f172a">N</text>
        <rect x="342" y="328" width="86" height="28" fill="#f8fafc" stroke="#64748b" stroke-width="1.5"/>
        <text x="385" y="346" text-anchor="middle" font-size="11" font-weight="700" fill="#0f172a">BILL</text>
        <line x1="342" y1="342" x2="302" y2="342" stroke="#94a3b8" stroke-width="1.2"/>
        <ellipse cx="266" cy="342" rx="36" ry="14" fill="#f8fafc" stroke="#64748b" stroke-width="1.2"/>
        <text x="266" y="346" text-anchor="middle" font-size="10" font-weight="700" text-decoration="underline" fill="#0f172a">bill_no</text>
      </svg>
    </div>

    <h3>Mapped Tables (8 Tables)</h3>
    <table class="exam-table">
      <thead><tr><th>Table</th><th>Rule</th><th>Columns (PK in bold)</th></tr></thead>
      <tbody>
        <tr><td><code>DEPARTMENT</code></td><td>1, 3</td><td><strong>dept_id</strong>, name, floor, head_doctor_id FK, head_since</td></tr>
        <tr><td><code>DOCTOR</code></td><td>1, 4</td><td><strong>doctor_id</strong>, name, specialization, dept_id FK</td></tr>
        <tr><td><code>DOCTOR_PHONE</code></td><td>6</td><td><strong>doctor_id</strong>, <strong>phone_no</strong></td></tr>
        <tr><td><code>PATIENT</code></td><td>1</td><td><strong>patient_id</strong>, first_name, last_name, dob, gender, address</td></tr>
        <tr><td><code>WARD</code></td><td>1</td><td><strong>ward_no</strong>, type</td></tr>
        <tr><td><code>BED</code></td><td>2, 3</td><td><strong>ward_no</strong>, <strong>bed_no</strong>, patient_id FK UNIQUE, admit_date</td></tr>
        <tr><td><code>TREATS</code></td><td>5</td><td><strong>doctor_id</strong>, <strong>patient_id</strong>, <strong>visit_date</strong>, diagnosis</td></tr>
        <tr><td><code>BILL</code></td><td>1, 4</td><td><strong>bill_no</strong>, bill_date, amount, patient_id FK NOT NULL</td></tr>
      </tbody>
    </table>
    <p><strong>Design notes:</strong> (1) <code>HEADS</code> (1:1) puts FK on <code>DEPARTMENT</code> (total side). (2) <code>ADMITTED_TO</code> puts <code>patient_id UNIQUE</code> in <code>BED</code> so one patient cannot occupy two beds. (3) <code>visit_date</code> joins <code>TREATS</code> PK for repeat visits. (4) <code>age</code> is computed via <code>SELECT age(dob) FROM patient;</code>. (5) Break the circular FK (<code>DEPARTMENT &harr; DOCTOR</code>) by creating both tables first and adding <code>head_doctor_id</code> FK with <code>ALTER TABLE</code>.</p>
  </div>
</div>

<div class="syllabus-section">
  <h2>Case Studies B &amp; C (Nepali Systems)</h2>
  <div class="unit">
    <h3>Case Study B — Digital Wallet (eSewa / Khalti)</h3>
    <p><strong>Design highlights:</strong> <code>USER</code> uses surrogate <code>user_id</code> (<code>mobile_no</code> is alternate key since SIMs change); <code>WALLET</code> (1:1 with <code>USER</code>, kept separate because balance is locked/updated constantly — balance is stored intentionally for speed); <code>LINKED_BANK_ACCOUNT</code> is a weak entity of <code>USER</code> with partial key <code>(bank_code, account_no)</code>; <code>TXN</code> links sender/receiver wallets (two roles) or a merchant; <code>FAVOURITE</code> is M:N between <code>USER</code> and <code>MERCHANT</code>.</p>
    <p><strong>Tables (6):</strong> <code>USER(<strong>user_id</strong>, mobile_no UNIQUE, name, dob, kyc_status)</code> &middot; <code>WALLET(<strong>wallet_id</strong>, user_id FK UNIQUE NOT NULL, balance)</code> &middot; <code>LINKED_BANK(<strong>user_id</strong>, <strong>bank_code</strong>, <strong>account_no</strong>)</code> &middot; <code>MERCHANT(<strong>merchant_id</strong>, name, category)</code> &middot; <code>TXN(<strong>txn_id</strong>, from_wallet FK, to_wallet FK NULL, merchant_id FK NULL, amount, txn_time, status)</code> &middot; <code>FAVOURITE(<strong>user_id</strong>, <strong>merchant_id</strong>)</code>.</p>
    <p><em>Constraint insight:</em> enforce that exactly one of <code>to_wallet</code> or <code>merchant_id</code> is populated via <code>CHECK ((to_wallet IS NULL) &lt;&gt; (merchant_id IS NULL))</code>.</p>

    <h3>Case Study C — Online Food Delivery (Foodmandu / Pathao Food)</h3>
    <p><strong>Tables (7):</strong> <code>CUSTOMER(<strong>cust_id</strong>, name, phone)</code> &middot; <code>CUSTOMER_ADDRESS(<strong>cust_id</strong>, <strong>address</strong>)</code> &middot; <code>RESTAURANT(<strong>rest_id</strong>, name, area, rating)</code> &middot; <code>MENU_ITEM(<strong>rest_id</strong>, <strong>item_no</strong>, name, price)</code> &middot; <code>RIDER(<strong>rider_id</strong>, name, vehicle_no UNIQUE)</code> &middot; <code>ORDERS(<strong>order_id</strong>, cust_id FK, rest_id FK, rider_id FK, order_time, rating)</code> &middot; <code>ORDER_LINE(<strong>order_id</strong>, <strong>rest_id</strong>, <strong>item_no</strong>, quantity, price_at_order)</code>.</p>
    <p><strong>Real-world lessons:</strong> <code>price_at_order</code> is copied intentionally so future menu price hikes do not alter old bills (controlled redundancy); <code>total</code> is derived; table is named <code>ORDERS</code> because <code>ORDER</code> is a reserved SQL word.</p>
  </div>
</div>

<div class="syllabus-section">
  <h2>Class Work Activities (with Answer Keys)</h2>
  <div class="unit">
    <ol>
      <li><strong>CW-L5 (One dataset, three models):</strong> Nepal Telecom store: <code>Province &rarr; District &rarr; Branch &rarr; Employee</code>. Draw as (a) hierarchical tree, (b) relational tables, (c) JSON document. Which model breaks if an employee works in two branches?
        <details><summary><strong>Show answer</strong></summary><p>The hierarchical model breaks (employee must be duplicated). Relational adds <code>WORKS_AT(emp_id, branch_id)</code>; document either duplicates or references branch IDs.</p></details>
      </li>
      <li><strong>CW-L6 (Three levels of a library DB):</strong> Write two external views (librarian, student), the conceptual schema, and two internal-level facts. Which data independence protects the student view when (i) an index is added on <code>title</code>, (ii) column <code>language</code> is added to <code>BOOK</code>?
        <details><summary><strong>Show answer</strong></summary><p>Student view: title, author, available copies (no member phones). Internal facts: B+ tree on <code>isbn</code>, stored on SSD. (i) Physical independence, (ii) Logical independence.</p></details>
      </li>
      <li><strong>CW-L7 (Tiers &amp; SQL sorting):</strong> Classify (a) PU result website, (b) shop billing PC &rarr; MySQL server on LAN, (c) phone contacts app (SQLite), (d) Daraz app. Sort into DDL/DML/DCL/TCL: <code>GRANT, TRUNCATE, SAVEPOINT, SELECT, ALTER, REVOKE, ROLLBACK, INSERT, DROP, COMMIT, UPDATE, CREATE</code>.
        <details><summary><strong>Show answer</strong></summary><p>Tiers: (a) 3-tier, (b) 2-tier, (c) 1-tier, (d) 3-tier. DDL = <code>TRUNCATE, ALTER, DROP, CREATE</code>; DML = <code>SELECT, INSERT, UPDATE</code>; DCL = <code>GRANT, REVOKE</code>; TCL = <code>SAVEPOINT, ROLLBACK, COMMIT</code>.</p></details>
      </li>
      <li><strong>CW-L8 (Classify attributes):</strong> Classify <code>roll_no, full_name, date_of_birth, age, phone_numbers, email, address(province, district, ward), hobbies, CGPA, course_code, credit_hours, prerequisites</code>.
        <details><summary><strong>Show answer</strong></summary><p>Composite: <code>full_name, address</code>; Multi-valued: <code>phone_numbers, hobbies, prerequisites</code>; Derived: <code>age, CGPA</code>; Keys: <code>roll_no, course_code</code>; rest simple, single-valued, stored.</p></details>
      </li>
      <li><strong>CW-L9 (Find all keys):</strong> Find candidate, primary, alternate and foreign keys for: (1) <code>VEHICLE(reg_no, engine_no, chassis_no, owner_citizenship_no, model, colour)</code>; (2) <code>EXAM_RESULT(symbol_no, subject_code, exam_year, marks, grade)</code>; (3) <code>CLASS_ROUTINE(day, period, room_no, teacher_id, course_code)</code>.
        <details><summary><strong>Show answer</strong></summary><p>(1) Candidates <code>{reg_no}</code>, <code>{engine_no}</code>, <code>{chassis_no}</code>; PK <code>reg_no</code>; FK <code>owner_citizenship_no</code>. (2) Composite PK <code>{symbol_no, subject_code, exam_year}</code>. (3) Two composite candidates: <code>{day, period, room_no}</code> and <code>{day, period, teacher_id}</code>.</p></details>
      </li>
      <li><strong>CW-L10 (Cardinality drills):</strong> Give ratio and participation for: (a) COUNTRY–CAPITAL, (b) TEACHER–SUBJECT, (c) BUS–ROUTE, (d) STUDENT–HOSTEL_ROOM, (e) EMPLOYEE–PROJECT, (f) AUTHOR–BOOK, (g) NID_CARD–PERSON.
        <details><summary><strong>Show answer</strong></summary><p>(a) 1:1 both total; (b) M:N, TEACHER partial; (c) N:1; (d) N:1, STUDENT partial; (e) M:N; (f) M:N; (g) 1:1, NID_CARD total, PERSON partial.</p></details>
      </li>
      <li><strong>CW-L11 (Weak or strong?):</strong> Decide for (a) FLAT in APARTMENT, (b) EMI instalment of LOAN, (c) BANK_BRANCH of BANK, (d) EPISODE of TV SERIES, (e) PRESCRIPTION_LINE, (f) STUDENT of COLLEGE.
        <details><summary><strong>Show answer</strong></summary><p>Weak: (a) owner APARTMENT / <code>flat_no</code>; (b) owner LOAN / <code>instalment_no</code>; (c) weak if numbered per bank, strong if national branch code; (d) owner SERIES / <code>(season, episode_no)</code>; (e) owner PRESCRIPTION / <code>line_no</code>. Strong: (f) STUDENT.</p></details>
      </li>
      <li><strong>CW-L12 (Extend Hospital ER):</strong> Add requirement "a patient can have several emergency contacts, each with name, relation and phone".
        <details><summary><strong>Show answer</strong></summary><p><code>EMERGENCY_CONTACT</code> becomes a weak entity of <code>PATIENT</code> (partial key <code>contact_name</code>) &rarr; table <code>EMERGENCY_CONTACT(<strong>patient_id</strong>, <strong>contact_name</strong>, relation, phone)</code>. Not a multi-valued attribute because each contact has multiple attributes.</p></details>
      </li>
    </ol>
  </div>
</div>

<div class="syllabus-section">
  <h2>Assignments</h2>
  <div class="unit">
    <h3>Assignment 2A — Concepts (Individual, 40 Marks)</h3>
    <ol>
      <li>Define data model. Compare hierarchical, network and relational models with one example; justify which to use for college records. (6)</li>
      <li>Differentiate schema and instance. Can an instance ever be the same on two days? Explain. (4)</li>
      <li>Explain the three-schema architecture with a neat diagram using a bank example. (6)</li>
      <li>What is data independence? Give two changes needing physical and two needing logical independence; explain why logical is harder. (5)</li>
      <li>Compare 2-tier and 3-tier architecture. Why do eSewa and online banking use 3-tier? (5)</li>
      <li>Classify as DDL, DML, DCL or TCL with one example each: <code>CREATE, DELETE, TRUNCATE, GRANT, ROLLBACK, UPDATE</code>. Why is <code>TRUNCATE</code> not DML? (4)</li>
      <li>What is a data dictionary? Run <code>\d</code> on a table in the lab and explain each line. (4)</li>
      <li>Explain super, candidate, primary, alternate, foreign and composite keys using <code>PASSPORT_APPLICATION(application_no, citizenship_no, applicant_name, dob, district, office_code, applied_on)</code>. (6)</li>
    </ol>

    <h3>Assignment 2B — ER Design Project (Group of 2–3, 20 Marks)</h3>
    <p>Pick one system (Ward office, Trekking agency, Blood bank, Cooperative, School exam system, Pharmacy, Futsal booking, or approved topic) and submit: (1) &ge;8 numbered business rules, (2) Chen ER diagram (&ge;5 entities including 1 weak entity, composite/multi-valued/derived attributes, M:N with attribute, total participation, and a recursive or ternary relationship), (3) Justification table, (4) Relational schema citing rules 1–7, (5) Working PostgreSQL <code>CREATE TABLE</code> script + <code>\dt</code> screenshot.</p>
  </div>
</div>

<div class="syllabus-section">
  <h2>Basic Lab Tasks (Tables, Keys &amp; Data Dictionary)</h2>
  <div class="unit">
    <p><em>Keep it simple — real query labs start in Unit 4. Here you translate a tiny piece of Unit 2's ER design into real PostgreSQL tables and watch keys enforce rules.</em></p>
    <ol>
      <li><strong>Create simple tables with Primary Keys and Foreign Keys:</strong>
        <pre><code class="language-sql">CREATE TABLE department (
    dept_id   VARCHAR(5) PRIMARY KEY,
    dept_name VARCHAR(50) NOT NULL
);

CREATE TABLE student (
    roll_no VARCHAR(10) PRIMARY KEY,
    name    VARCHAR(60) NOT NULL,
    email   VARCHAR(60) UNIQUE,
    dept_id VARCHAR(5) REFERENCES department(dept_id)
);</code></pre>
      </li>
      <li><strong>Inspect the Active Data Dictionary:</strong> Run <code>\d student</code> in <code>psql</code> (or open the <em>Properties / ER Diagram</em> tab in DBeaver) and also query the catalog:
        <pre><code class="language-sql">SELECT column_name, data_type, is_nullable
FROM information_schema.columns
WHERE table_name = 'student';</code></pre>
      </li>
      <li><strong>Test Key &amp; Foreign Key Protection:</strong> Insert one department (<code>'AI', 'BTech AI'</code>) and one student referencing <code>'AI'</code>. Then try inserting a student with <code>dept_id = 'XX'</code> and a duplicate <code>roll_no</code> to observe PostgreSQL rejecting bad data.</li>
    </ol>
  </div>
</div>

<div class="syllabus-section">
  <h2>Ten Points to Remember &amp; Exam Practice (PU Pattern)</h2>
  <div class="unit">
    <ol>
      <li>Data model = structures + operations + constraints. ER is conceptual; relational is the dominant implementation model.</li>
      <li>Schema = design (changes rarely); instance = data now (changes constantly).</li>
      <li>Three levels: external (many views), conceptual (one), internal (storage), joined by two mappings.</li>
      <li>Physical independence protects conceptual schema from storage changes; logical protects views from conceptual changes.</li>
      <li>3-tier places an application server between client and DB — essential for internet-scale security and scaling.</li>
      <li>DDL defines structure, DML handles data, DCL handles permissions, TCL groups transactions.</li>
      <li><code>Super key ⊇ Candidate key (minimal) &rarr; 1 Primary key + Alternate keys</code>. Foreign keys link tables.</li>
      <li>Cardinality = maximum (1:1, 1:N, M:N); participation = minimum (total = double line, partial = single line).</li>
      <li>Weak entity = double rectangle, identifying relationship = double diamond, partial key = dashed underline, always total participation.</li>
      <li>Mapping: strong/weak entities, M:N, multi-valued and n-ary &rarr; tables; 1:1 and 1:N &rarr; foreign key; derived &rarr; not stored.</li>
    </ol>

    <h3>Short Questions (2–4 marks)</h3>
    <ul>
      <li>Differentiate schema and instance with an example.</li>
      <li>What is a data dictionary? Differentiate active and passive.</li>
      <li>Define weak entity. Give two examples with their partial keys.</li>
      <li>What is the difference between a candidate key and a super key?</li>
      <li>Differentiate composite and multi-valued attributes.</li>
      <li>Define participation constraint. Show both kinds in Chen notation.</li>
    </ul>

    <h3>Long Questions (6–10 marks)</h3>
    <ul>
      <li>Explain the three-schema architecture with a diagram. How does it give logical and physical data independence?</li>
      <li>Compare 1-tier, 2-tier and 3-tier DBMS architecture with examples.</li>
      <li>Explain the types of keys with suitable examples. How many super keys does <code>R(A, B, C, D)</code> have if <code>A</code> and <code>B</code> are the only candidate keys?</li>
      <li>Explain the components of an ER diagram with symbols.</li>
      <li>Draw an ER diagram for a hospital / library / bank / airline reservation system, stating assumptions, and convert it into relational tables.</li>
      <li>Explain the rules for converting an ER diagram into tables, with an example for each rule.</li>
    </ul>
  </div>
</div>

<div class="syllabus-section" style="margin-top: 50px;">
  <div class="topic-navigation">
    <div class="prev-topic">
      <a href="/syllabus/bt201co/er-diagram-and-mapping/">← Previous: 2.6 E-R Diagram and ER-to-Relational Mapping</a>
    </div>
    <div class="next-topic">
      <a href="/syllabus/bt201co/introduction-to-relational-databases/">Next: 3.1 Introduction to Relational Databases →</a>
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
code { font-family: 'Courier New', Courier, monospace; }
details { margin-top: 6px; margin-bottom: 10px; }
summary { cursor: pointer; color: var(--secondary); }
</style>
