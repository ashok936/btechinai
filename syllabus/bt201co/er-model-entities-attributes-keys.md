---
layout: default
title: "2.5 E-R Model: Entities, Attributes, Keys and Relationships"
course_code: BT201CO
permalink: /syllabus/bt201co/er-model-entities-attributes-keys/
---
{% raw %}
<div class="syllabus-header">
  <h1>2.5 E-R Model: Entities, Attributes, Keys and Relationships <small>(BT201CO)</small></h1>
</div>

<div class="syllabus-section">
  <h2>Entities and Attributes</h2>
  <div class="unit">
    <p>The <strong>Entity-Relationship (ER) model</strong> describes the real world as things (<strong>entities</strong>), facts about them (<strong>attributes</strong>) and links between them (<strong>relationships</strong>), so non-technical clients can verify requirements before any SQL table is built.</p>
    <ul>
      <li><strong>Entity:</strong> a real-world thing that exists on its own (physical like a student/bus, or conceptual like a course/account).</li>
      <li><strong>Entity type:</strong> the category sharing the same attributes (<code>STUDENT</code>, <code>COURSE</code>), drawn as a rectangle (the schema).</li>
      <li><strong>Entity set:</strong> all entities of one type at a given moment (the instance).</li>
    </ul>

    <table class="exam-table">
      <thead><tr><th>Term</th><th>Like in OOP</th><th>Like in a table</th><th>Example</th></tr></thead>
      <tbody>
        <tr><td>Entity type</td><td>Class</td><td>Table structure</td><td><code>STUDENT</code></td></tr>
        <tr><td>Entity</td><td>Object</td><td>One row</td><td>Sita Sharma, AI-01</td></tr>
        <tr><td>Entity set</td><td>All objects of the class</td><td>All rows</td><td>Every student in the database</td></tr>
      </tbody>
    </table>
    <p><strong>Entity or attribute test:</strong> if you need to store facts <em>about</em> it, make it an entity; if it is only a single fact about something else, make it an attribute. "Department" is an attribute of <code>STUDENT</code> if you only store its name, and an entity if you also store its HOD, phone and building.</p>

    <h3>Types of Attributes</h3>
    <p>Each attribute draws values from a <strong>domain</strong> (e.g. <code>marks</code> 0–100, <code>gender</code> &isin; {M, F, O}).</p>

    <div class="diagram-box">
      <svg viewBox="0 0 740 310" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="STUDENT entity with every attribute type in Chen notation">
        <!-- Lines -->
        <line x1="370" y1="155" x2="180" y2="95" stroke="#94a3b8" stroke-width="1.4"/>
        <line x1="370" y1="155" x2="170" y2="155" stroke="#94a3b8" stroke-width="1.4"/>
        <line x1="370" y1="155" x2="185" y2="215" stroke="#94a3b8" stroke-width="1.4"/>
        <line x1="370" y1="155" x2="370" y2="90" stroke="#94a3b8" stroke-width="1.4"/>
        <line x1="370" y1="155" x2="370" y2="220" stroke="#94a3b8" stroke-width="1.4"/>
        <line x1="370" y1="155" x2="555" y2="95" stroke="#94a3b8" stroke-width="1.4"/>
        <line x1="370" y1="155" x2="565" y2="155" stroke="#94a3b8" stroke-width="1.4"/>
        <line x1="370" y1="155" x2="555" y2="215" stroke="#94a3b8" stroke-width="1.4"/>
        <!-- Composite name children -->
        <line x1="370" y1="74" x2="265" y2="38" stroke="#94a3b8" stroke-width="1.3"/>
        <line x1="370" y1="74" x2="370" y2="38" stroke="#94a3b8" stroke-width="1.3"/>
        <line x1="370" y1="74" x2="475" y2="38" stroke="#94a3b8" stroke-width="1.3"/>
        <!-- Composite address children -->
        <line x1="370" y1="236" x2="265" y2="275" stroke="#94a3b8" stroke-width="1.3"/>
        <line x1="370" y1="236" x2="370" y2="275" stroke="#94a3b8" stroke-width="1.3"/>
        <line x1="370" y1="236" x2="475" y2="275" stroke="#94a3b8" stroke-width="1.3"/>

        <!-- Entity -->
        <rect x="305" y="135" width="130" height="40" rx="4" fill="#eff6ff" stroke="#2563eb" stroke-width="2"/>
        <text x="370" y="160" text-anchor="middle" font-size="13" font-weight="700" fill="#1e3a8a">STUDENT</text>

        <!-- Key attribute -->
        <ellipse cx="180" cy="95" rx="48" ry="18" fill="#f8fafc" stroke="#64748b" stroke-width="1.4"/>
        <text x="180" y="99" text-anchor="middle" font-size="11.5" font-weight="700" text-decoration="underline" fill="#0f172a">roll_no</text>
        <text x="180" y="70" text-anchor="middle" font-size="10" fill="#475569">key (underlined)</text>

        <!-- Simple -->
        <ellipse cx="170" cy="155" rx="46" ry="18" fill="#f8fafc" stroke="#64748b" stroke-width="1.4"/>
        <text x="170" y="159" text-anchor="middle" font-size="11.5" fill="#0f172a">gender</text>
        <text x="95" y="159" text-anchor="middle" font-size="10" fill="#475569">simple</text>

        <ellipse cx="185" cy="215" rx="46" ry="18" fill="#f8fafc" stroke="#64748b" stroke-width="1.4"/>
        <text x="185" y="219" text-anchor="middle" font-size="11.5" fill="#0f172a">email</text>

        <!-- Composite name -->
        <ellipse cx="370" cy="90" rx="44" ry="17" fill="#f8fafc" stroke="#64748b" stroke-width="1.4"/>
        <text x="370" y="94" text-anchor="middle" font-size="11.5" fill="#0f172a">name</text>
        <text x="444" y="94" font-size="10" fill="#475569">composite</text>
        <ellipse cx="265" cy="28" rx="48" ry="16" fill="#f8fafc" stroke="#94a3b8" stroke-width="1.2"/>
        <text x="265" y="32" text-anchor="middle" font-size="10.5" fill="#0f172a">first_name</text>
        <ellipse cx="370" cy="28" rx="48" ry="16" fill="#f8fafc" stroke="#94a3b8" stroke-width="1.2"/>
        <text x="370" y="32" text-anchor="middle" font-size="10.5" fill="#0f172a">middle_name</text>
        <ellipse cx="475" cy="28" rx="48" ry="16" fill="#f8fafc" stroke="#94a3b8" stroke-width="1.2"/>
        <text x="475" y="32" text-anchor="middle" font-size="10.5" fill="#0f172a">last_name</text>

        <!-- Composite address -->
        <ellipse cx="370" cy="220" rx="46" ry="17" fill="#f8fafc" stroke="#64748b" stroke-width="1.4"/>
        <text x="370" y="224" text-anchor="middle" font-size="11.5" fill="#0f172a">address</text>
        <ellipse cx="265" cy="282" rx="45" ry="16" fill="#f8fafc" stroke="#94a3b8" stroke-width="1.2"/>
        <text x="265" y="286" text-anchor="middle" font-size="10.5" fill="#0f172a">province</text>
        <ellipse cx="370" cy="282" rx="45" ry="16" fill="#f8fafc" stroke="#94a3b8" stroke-width="1.2"/>
        <text x="370" y="286" text-anchor="middle" font-size="10.5" fill="#0f172a">district</text>
        <ellipse cx="475" cy="282" rx="45" ry="16" fill="#f8fafc" stroke="#94a3b8" stroke-width="1.2"/>
        <text x="475" y="286" text-anchor="middle" font-size="10.5" fill="#0f172a">ward</text>

        <!-- Multi-valued phone_no -->
        <ellipse cx="565" cy="95" rx="54" ry="20" fill="#f8fafc" stroke="#64748b" stroke-width="1.4"/>
        <ellipse cx="565" cy="95" rx="48" ry="15" fill="none" stroke="#64748b" stroke-width="1.2"/>
        <text x="565" y="99" text-anchor="middle" font-size="11" fill="#0f172a">phone_no</text>
        <text x="565" y="68" text-anchor="middle" font-size="10" fill="#475569">multi-valued: double oval</text>

        <!-- Stored -->
        <ellipse cx="575" cy="155" rx="58" ry="18" fill="#f8fafc" stroke="#64748b" stroke-width="1.4"/>
        <text x="575" y="159" text-anchor="middle" font-size="11" fill="#0f172a">date_of_birth</text>

        <!-- Derived -->
        <ellipse cx="565" cy="215" rx="46" ry="18" fill="#f8fafc" stroke="#64748b" stroke-width="1.4" stroke-dasharray="5,4"/>
        <text x="565" y="219" text-anchor="middle" font-size="11.5" fill="#0f172a">age</text>
        <text x="565" y="247" text-anchor="middle" font-size="10" fill="#475569">derived: dashed oval</text>
      </svg>
    </div>

    <table class="exam-table">
      <thead><tr><th>Attribute type</th><th>Meaning</th><th>Chen symbol</th><th>Example</th></tr></thead>
      <tbody>
        <tr><td><strong>Simple (atomic)</strong></td><td>Cannot be divided further</td><td>Oval</td><td><code>roll_no</code>, <code>gender</code></td></tr>
        <tr><td><strong>Composite</strong></td><td>Made of smaller meaningful parts</td><td>Oval with child ovals</td><td><code>name</code> = first + middle + last; <code>address</code> = province + district + ward</td></tr>
        <tr><td><strong>Single-valued</strong></td><td>One value per entity</td><td>Oval</td><td><code>date_of_birth</code>, <code>citizenship_no</code></td></tr>
        <tr><td><strong>Multi-valued</strong></td><td>Several values for one entity</td><td>Double oval</td><td><code>phone_no</code>, <code>email</code>, <code>skills</code></td></tr>
        <tr><td><strong>Stored</strong></td><td>Physically saved in the database</td><td>Oval</td><td><code>date_of_birth</code></td></tr>
        <tr><td><strong>Derived</strong></td><td>Calculated from other attributes, not stored</td><td>Dashed oval</td><td><code>age</code> (from dob), <code>CGPA</code>, <code>total_due</code></td></tr>
        <tr><td><strong>Key</strong></td><td>Uniquely identifies each entity</td><td>Oval, name underlined</td><td><code>roll_no</code>, PU reg no</td></tr>
        <tr><td><strong>Null-valued</strong></td><td>Unknown, missing, or not applicable</td><td>(no symbol)</td><td><code>middle_name</code>, <code>apartment_no</code></td></tr>
        <tr><td><strong>Complex</strong></td><td>Composite and multi-valued nested</td><td><code>{address(...)}</code></td><td>Several addresses, each with parts</td></tr>
      </tbody>
    </table>

    <p><strong>Common misconceptions:</strong> (1) <em>Composite</em> = one value with parts (an address); <em>multi-valued</em> = several values of the same kind (two phone numbers). (2) Derived attributes like <code>age</code> are computed, not stored, so they never go stale. (3) <code>NULL</code> is never the same as <code>0</code> or an empty string — it means not applicable, unknown, or missing.</p>
  </div>
</div>

<div class="syllabus-section">
  <h2>Types of Keys</h2>
  <div class="unit">
    <p>A <strong>key</strong> is an attribute (or set of attributes) that uniquely identifies each row and links tables together. Consider NIET's <code>STUDENT</code> relation:</p>
    <table class="exam-table">
      <thead><tr><th>roll_no</th><th>pu_reg_no</th><th>citizenship_no</th><th>name</th><th>email</th><th>phone</th><th>dept_id</th></tr></thead>
      <tbody>
        <tr><td>AI-01</td><td>2083-AI-101</td><td>27-01-75-01234</td><td>Sita Sharma</td><td>sita@niet.edu.np</td><td>9841000001</td><td>AI</td></tr>
        <tr><td>AI-02</td><td>2083-AI-102</td><td>27-01-76-04567</td><td>Ram Thapa</td><td>ram@niet.edu.np</td><td>9851000002</td><td>AI</td></tr>
        <tr><td>CE-01</td><td>2083-CE-201</td><td>25-02-75-09876</td><td>Sita Sharma</td><td>sita.s@niet.edu.np</td><td>9861000003</td><td>CE</td></tr>
      </tbody>
    </table>

    <ul>
      <li><strong>Super key:</strong> any set of attributes uniquely identifying a row (extra attributes allowed): <code>{roll_no}</code>, <code>{roll_no, name}</code>, <code>{pu_reg_no, dept_id}</code>, <code>{email}</code>.</li>
      <li><strong>Candidate key:</strong> a <em>minimal</em> super key — removing any attribute breaks uniqueness: <code>{roll_no}</code>, <code>{pu_reg_no}</code>, <code>{citizenship_no}</code>, <code>{email}</code>. (<code>{roll_no, name}</code> is a super key but not a candidate key. Business rules, not today's sample data, decide keys.)</li>
      <li><strong>Primary key:</strong> the one candidate key chosen as main identifier — unique, <code>NOT NULL</code>, short and stable (<code>roll_no</code>, underlined in ER diagrams).</li>
      <li><strong>Alternate (secondary) key:</strong> candidate keys not chosen as primary (<code>pu_reg_no</code>, <code>citizenship_no</code>, <code>email</code>) — usually declared <code>UNIQUE</code> in SQL.</li>
      <li><strong>Foreign key:</strong> an attribute referencing the primary key of another (or the same) table, enforcing <strong>referential integrity</strong> (e.g. <code>STUDENT.dept_id &rarr; DEPARTMENT.dept_id</code>; self-referencing: <code>EMPLOYEE.supervisor_id &rarr; EMPLOYEE.emp_id</code>). May repeat and may be NULL unless <code>NOT NULL</code>.</li>
      <li><strong>Composite key:</strong> a key of two or more attributes when no single attribute is unique, e.g. <code>{roll_no, course_code, semester}</code> in <code>ENROLLS</code>.</li>
      <li><strong>Natural vs Surrogate key:</strong> a <em>natural key</em> has real-world meaning (<code>roll_no</code>, vehicle number); a <em>surrogate key</em> is a system-generated ID (<code>id SERIAL</code>, Daraz order ID, eSewa txn ID).</li>
    </ul>

    <pre><code>Super keys ⊇ Candidate keys = Primary key (1, chosen) + Alternate keys (the rest)</code></pre>

    <h3>Keys in PostgreSQL</h3>
    <pre><code class="language-sql">CREATE TABLE department (
    dept_id   VARCHAR(5) PRIMARY KEY,
    dept_name VARCHAR(50) NOT NULL
);

CREATE TABLE student (
    roll_no        VARCHAR(10) PRIMARY KEY,               -- primary key
    pu_reg_no      VARCHAR(15) UNIQUE NOT NULL,           -- alternate key
    citizenship_no VARCHAR(20) UNIQUE,                    -- alternate key
    email          VARCHAR(60) UNIQUE,                    -- alternate key
    name           VARCHAR(60) NOT NULL,
    phone          CHAR(10),
    dept_id        VARCHAR(5) REFERENCES department(dept_id) -- foreign key
);

CREATE TABLE enrolls (
    roll_no     VARCHAR(10) REFERENCES student(roll_no),
    course_code VARCHAR(10) REFERENCES course(course_code),
    semester    VARCHAR(5),
    marks       NUMERIC(5,2) CHECK (marks BETWEEN 0 AND 100),
    PRIMARY KEY (roll_no, course_code, semester)          -- composite key
);</code></pre>

    <h3>Worked Example 2: Sajha Yatayat Ticket Keys</h3>
    <p><code>TICKET(ticket_no, passenger_name, phone, bus_no, travel_date, seat_no, fare)</code>. Rules: ticket numbers are unique; on a given date a bus seat can be sold only once.</p>
    <ul>
      <li><strong>Candidate keys:</strong> <code>{ticket_no}</code> and <code>{bus_no, travel_date, seat_no}</code> (minimal — dropping any one allows duplicates).</li>
      <li><strong>Primary key:</strong> <code>ticket_no</code>. <strong>Alternate &amp; composite key:</strong> <code>{bus_no, travel_date, seat_no}</code> (declared <code>UNIQUE</code> to prevent double booking).</li>
      <li><strong>Sample super keys:</strong> <code>{ticket_no, phone}</code>, <code>{bus_no, travel_date, seat_no, fare}</code>. <strong>Foreign key:</strong> <code>bus_no &rarr; BUS.bus_no</code>.</li>
    </ul>

    <h3>Worked Example 6: Counting Super Keys (Exam Favourite)</h3>
    <p>For <code>R(A, B, C, D, E)</code> (5 attributes):</p>
    <ul>
      <li>(a) Candidate key <code>A</code> only: fix <code>A</code>, the remaining 4 attributes can each be in or out &rarr; <strong>2<sup>4</sup> = 16</strong> super keys.</li>
      <li>(b) Candidate keys <code>A</code> and <code>BC</code>: sets with <code>A</code> (2<sup>4</sup> = 16) + sets with <code>BC</code> (2<sup>3</sup> = 8) &minus; sets with <code>ABC</code> (2<sup>2</sup> = 4) = <strong>20</strong> super keys (inclusion–exclusion).</li>
    </ul>
  </div>
</div>

<div class="syllabus-section">
  <h2>Strong and Weak Entity Types &amp; Relationship Types</h2>
  <div class="unit">
    <ul>
      <li><strong>Strong entity type:</strong> has its own primary key (<code>STUDENT</code>, <code>EMPLOYEE</code>). Drawn as a single rectangle.</li>
      <li><strong>Weak entity type:</strong> has no primary key of its own; identified by combining its <strong>owner (identifying) entity's</strong> primary key with its own <strong>partial key (discriminator)</strong>. Drawn as a <strong>double rectangle</strong>.</li>
    </ul>

    <div class="diagram-box">
      <svg viewBox="0 0 740 210" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Weak entity DEPENDENT and its owner EMPLOYEE">
        <!-- EMPLOYEE attributes -->
        <line x1="140" y1="88" x2="105" y2="48" stroke="#94a3b8" stroke-width="1.3"/>
        <line x1="170" y1="88" x2="195" y2="48" stroke="#94a3b8" stroke-width="1.3"/>
        <ellipse cx="100" cy="34" rx="44" ry="16" fill="#f8fafc" stroke="#64748b" stroke-width="1.3"/>
        <text x="100" y="38" text-anchor="middle" font-size="11" font-weight="700" text-decoration="underline" fill="#0f172a">emp_id</text>
        <ellipse cx="198" cy="34" rx="40" ry="16" fill="#f8fafc" stroke="#64748b" stroke-width="1.3"/>
        <text x="198" y="38" text-anchor="middle" font-size="11" fill="#0f172a">name</text>

        <!-- Strong entity -->
        <rect x="95" y="88" width="120" height="36" fill="#f8fafc" stroke="#64748b" stroke-width="1.6"/>
        <text x="155" y="110" text-anchor="middle" font-size="12" font-weight="700" fill="#0f172a">EMPLOYEE</text>
        <text x="155" y="142" text-anchor="middle" font-size="10.5" fill="#475569">owner (strong entity)</text>

        <!-- Single line to identifying diamond -->
        <line x1="215" y1="106" x2="295" y2="106" stroke="#64748b" stroke-width="1.5"/>
        <text x="255" y="98" text-anchor="middle" font-size="11.5" font-weight="700" fill="#0f172a">1</text>

        <!-- Double diamond -->
        <polygon points="355,74 415,106 355,138 295,106" fill="#f8fafc" stroke="#64748b" stroke-width="1.5"/>
        <polygon points="355,81 404,106 355,131 306,106" fill="none" stroke="#64748b" stroke-width="1.3"/>
        <text x="355" y="110" text-anchor="middle" font-size="11.5" font-weight="700" fill="#0f172a">HAS</text>
        <text x="355" y="156" text-anchor="middle" font-size="10" fill="#475569">identifying relationship:</text>
        <text x="355" y="169" text-anchor="middle" font-size="10" fill="#475569">double diamond</text>

        <!-- Double line (total participation) -->
        <line x1="415" y1="103" x2="495" y2="103" stroke="#64748b" stroke-width="1.5"/>
        <line x1="415" y1="109" x2="495" y2="109" stroke="#64748b" stroke-width="1.5"/>
        <text x="455" y="95" text-anchor="middle" font-size="11.5" font-weight="700" fill="#0f172a">N</text>
        <text x="455" y="124" text-anchor="middle" font-size="10" fill="#475569">total</text>

        <!-- Double rectangle (weak entity) -->
        <rect x="495" y="86" width="130" height="40" fill="#eff6ff" stroke="#2563eb" stroke-width="1.8"/>
        <rect x="500" y="91" width="120" height="30" fill="none" stroke="#2563eb" stroke-width="1.4"/>
        <text x="560" y="110" text-anchor="middle" font-size="12" font-weight="700" fill="#1e3a8a">DEPENDENT</text>
        <text x="560" y="75" text-anchor="middle" font-size="10" fill="#475569">weak entity: double rectangle</text>

        <!-- DEPENDENT attributes -->
        <line x1="625" y1="106" x2="655" y2="106" stroke="#94a3b8" stroke-width="1.3"/>
        <ellipse cx="690" cy="106" rx="35" ry="16" fill="#f8fafc" stroke="#64748b" stroke-width="1.3"/>
        <text x="690" y="110" text-anchor="middle" font-size="11" fill="#0f172a">dob</text>

        <line x1="540" y1="126" x2="500" y2="164" stroke="#94a3b8" stroke-width="1.3"/>
        <ellipse cx="495" cy="180" rx="68" ry="17" fill="#f8fafc" stroke="#64748b" stroke-width="1.3"/>
        <text x="495" y="183" text-anchor="middle" font-size="10.5" font-weight="700" fill="#0f172a">dependent_name</text>
        <line x1="448" y1="187" x2="542" y2="187" stroke="#0f172a" stroke-width="1.2" stroke-dasharray="4,3"/>

        <line x1="585" y1="126" x2="625" y2="164" stroke="#94a3b8" stroke-width="1.3"/>
        <ellipse cx="635" cy="180" rx="45" ry="16" fill="#f8fafc" stroke="#64748b" stroke-width="1.3"/>
        <text x="635" y="184" text-anchor="middle" font-size="11" fill="#0f172a">relation</text>

        <text x="155" y="198" text-anchor="middle" font-size="11" font-weight="700" fill="currentColor">Full key = (emp_id, dependent_name)</text>
      </svg>
    </div>

    <h3>Rules for a Weak Entity</h3>
    <ol>
      <li>Linked to its owner by an <strong>identifying relationship</strong> (double diamond).</li>
      <li>Participation in the identifying relationship is always <strong>total</strong> (double line).</li>
      <li>Identifying relationship is usually <strong>1:N</strong> from owner to weak entity.</li>
      <li>Its <strong>partial key</strong> is underlined with a <strong>dashed line</strong>.</li>
      <li>Its full key = owner's primary key + partial key.</li>
      <li>Deleting the owner deletes its weak entities (<code>ON DELETE CASCADE</code> in SQL).</li>
    </ol>

    <h3>More Real-World Weak Entities</h3>
    <table class="exam-table">
      <thead><tr><th>Owner (strong)</th><th>Weak entity</th><th>Partial key</th><th>Full key</th></tr></thead>
      <tbody>
        <tr><td><code>EMPLOYEE (emp_id)</code></td><td><code>DEPENDENT</code></td><td><code>dependent_name</code></td><td><code>(emp_id, dependent_name)</code></td></tr>
        <tr><td><code>BUILDING (building_no)</code></td><td><code>ROOM</code></td><td><code>room_no</code></td><td><code>(building_no, room_no)</code> — Room 101 in Block A &amp; B</td></tr>
        <tr><td><code>LOAN (loan_no)</code></td><td><code>PAYMENT</code></td><td><code>payment_no</code></td><td><code>(loan_no, payment_no)</code> — instalments 1, 2, 3</td></tr>
        <tr><td><code>ORDER (order_id)</code></td><td><code>ORDER_ITEM</code></td><td><code>line_no</code></td><td><code>(order_id, line_no)</code> — Daraz order lines</td></tr>
        <tr><td><code>BUS (bus_no)</code></td><td><code>SEAT</code></td><td><code>seat_no</code></td><td><code>(bus_no, seat_no)</code> — seat A1 in every bus</td></tr>
        <tr><td><code>INVOICE (invoice_no)</code></td><td><code>INVOICE_LINE</code></td><td><code>line_no</code></td><td><code>(invoice_no, line_no)</code></td></tr>
      </tbody>
    </table>

    <h3>Strong vs Weak at a Glance</h3>
    <table class="exam-table">
      <thead><tr><th></th><th>Strong entity</th><th>Weak entity</th></tr></thead>
      <tbody>
        <tr><td>Own primary key</td><td>Yes</td><td>No, only a partial key</td></tr>
        <tr><td>Exists independently</td><td>Yes</td><td>No, depends on owner</td></tr>
        <tr><td>Symbol</td><td>Single rectangle</td><td>Double rectangle</td></tr>
        <tr><td>Relationship to owner</td><td>Ordinary diamond</td><td>Identifying relationship (double diamond)</td></tr>
        <tr><td>Participation</td><td>Total or partial</td><td>Always total in identifying relationship</td></tr>
        <tr><td>Key underline</td><td>Solid</td><td>Dashed</td></tr>
      </tbody>
    </table>

    <h3>Types of Relationships (by What They Connect)</h3>
    <ul>
      <li><strong>Identifying relationship:</strong> links a weak entity to its owner (double diamond), e.g. <code>EMPLOYEE HAS DEPENDENT</code>.</li>
      <li><strong>Non-identifying (regular) relationship:</strong> links two strong entities (single diamond), e.g. <code>STUDENT ENROLLS COURSE</code>.</li>
      <li><strong>Recursive relationship:</strong> an entity type related to itself with role names, e.g. <code>EMPLOYEE SUPERVISES EMPLOYEE</code>.</li>
    </ul>
  </div>
</div>

<div class="syllabus-section" style="margin-top: 50px;">
  <div class="topic-navigation">
    <div class="prev-topic">
      <a href="/syllabus/bt201co/relationships-cardinality-data-dictionary/">← Previous: 2.4 Relationships, Cardinality &amp; Data Dictionary</a>
    </div>
    <div class="next-topic">
      <a href="/syllabus/bt201co/er-diagram-and-mapping/">Next: 2.6 E-R Diagram and ER-to-Relational Mapping →</a>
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
.diagram-box svg { width: 100%; max-width: 740px; height: auto; display: block; margin: 0 auto; }
pre { background: var(--bg-secondary); padding: 15px; border-radius: 6px; overflow-x: auto; }
code { font-family: 'Courier New', Courier, monospace; }
</style>
