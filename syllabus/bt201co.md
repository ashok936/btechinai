---
layout: default
title: Database Management System
course_code: BT201CO
permalink: /syllabus/bt201co/
nav_exclude: true
---

<div class="syllabus-header">
  <h1>{{ page.title }} <small>({{ page.course_code }})</small></h1>
</div>

<div class="syllabus-section">
  <h2>Course Objectives</h2>
  <p>After finishing this course, students will be able to design, implement and use database systems. Students will also be good at using Structured Query Language.</p>
</div>
<div class="syllabus-section">
  <h2>Course Contents</h2>

  <div class="unit">
    <h3>Unit 1: Introduction <span class="unit-hours">[4 Hrs]</span></h3>
    <ul>
      <li><a href="/syllabus/bt201co/database-dbms-rdbms-ordbms/">1.1 Definition of database, DBMS, RDBMS, ORDBMS</a></li>
      <li><a href="/syllabus/bt201co/database-system-types-characteristics/">1.2 Definition of database system, Types and Characteristics of database</a></li>
      <li><a href="/syllabus/bt201co/advantages-disadvantages-dbms/">1.3 Advantages and disadvantages of using DBMS</a></li>
      <li><a href="/syllabus/bt201co/unit1-review/">Unit 1 Review: Summary, Key Terms and Exam Questions</a></li>
    </ul>
    {% include quiz-button.html quiz_id="unit1_dbms" %}
  </div>

  <div class="unit">
    <h3>Unit 2: Database Systems Concepts and Architecture <span class="unit-hours">[8 Hrs]</span></h3>
    <ul>
      <li><a href="/syllabus/bt201co/data-models-schemas-instances/">2.1 Data models, Schemas and instances</a></li>
      <li><a href="/syllabus/bt201co/dbms-architecture-data-independence/">2.2 DBMS architecture and data independence</a></li>
      <li><a href="/syllabus/bt201co/database-languages-interfaces/">2.3 Database languages and interfaces</a></li>
      <li><a href="/syllabus/bt201co/relationships-cardinality-data-dictionary/">2.4 Degree of relationship, Cardinality, Data dictionary</a></li>
      <li><a href="/syllabus/bt201co/er-model-entities-attributes-keys/">2.5 E-R model: Strong and weak entity types, Attributes, Types of keys, Relationship types</a></li>
      <li><a href="/syllabus/bt201co/er-diagram-and-mapping/">2.6 E-R diagram</a></li>
      <li><a href="/syllabus/bt201co/unit2-review/">Unit 2 Review: Case Studies, Practice and Exam Questions</a></li>
    </ul>
    {% include quiz-button.html quiz_id="unit2_dbms" %}
  </div>

  <div class="unit">
    <h3>Unit 3: Relational Model <span class="unit-hours">[4 Hrs]</span></h3>
    <ul>
      <li><a href="/syllabus/bt201co/introduction-to-relational-databases/">3.1 Introduction to relational databases</a></li>
      <li><a href="/syllabus/bt201co/relational-algebra/">3.2 Relational algebra</a></li>
      <li><a href="/syllabus/bt201co/modification-of-database/">3.3 Modification of database</a></li>
      <li><a href="/syllabus/bt201co/unit3-review/">Unit 3 Review: Worked Queries, Lab Tasks and Exam Questions</a></li>
    </ul>
    {% include quiz-button.html quiz_id="unit3_dbms" %}
  </div>

  <div class="unit">
    <h3>Unit 4: SQL <span class="unit-hours">[7 Hrs]</span></h3>
    <ul>
      <li>4.1 Introduction, DDL, DML, Null values</li>
      <li>4.2 String operations, Aggregate functions</li>
      <li>4.3 Joined relations, Views, Set operations</li>
      <li>4.4 Triggers</li>
      <li>4.5 SQL queries, Nested queries</li>
      <li>4.6 Introduction to PL/SQL (Procedure, Function, Package)</li>
    </ul>
  </div>

  <div class="unit">
    <h3>Unit 5: Integrity Constraints <span class="unit-hours">[2 Hrs]</span></h3>
    <ul>
      <li>5.1 Entity constraints, Domain constraints, Referential integrity</li>
    </ul>
  </div>

  <div class="unit">
    <h3>Unit 6: Normalization <span class="unit-hours">[6 Hrs]</span></h3>
    <ul>
      <li>6.1 Pitfalls of the relational model</li>
      <li>6.2 Introduction to functional dependencies</li>
      <li>6.3 1NF, 2NF and 3NF</li>
      <li>6.4 Introduction to BCNF, 4NF and 5NF</li>
    </ul>
  </div>

  <div class="unit">
    <h3>Unit 7: Database Security <span class="unit-hours">[4 Hrs]</span></h3>
    <ul>
      <li>7.1 Different levels of database security</li>
      <li>7.2 Access control, Authentication, Authorization</li>
      <li>7.3 Non-repudiation, Encryption and decryption</li>
    </ul>
  </div>

  <div class="unit">
    <h3>Unit 8: Transaction and Query Processing <span class="unit-hours">[7 Hrs]</span></h3>
    <ul>
      <li>8.1 Introduction to transactions, States, ACID properties</li>
      <li>8.2 Introduction to concurrency control (Lock, Timestamp, Validation, Serializability, Conflict serializability)</li>
      <li>8.3 Introduction to query processing, Steps used in query processing</li>
      <li>8.4 Introduction to Lock Management, Lock Conversions, Dealing with Deadlocks</li>
      <li>8.5 Introduction to Crash Recovery, the Write-Ahead Log Protocol</li>
    </ul>
  </div>

  <div class="unit">
    <h3>Unit 9: Backup and Recovery <span class="unit-hours">[3 Hrs]</span></h3>
    <ul>
      <li>9.1 Failure of database system</li>
      <li>9.2 Backup devices, Backup of database and database system</li>
      <li>9.3 Techniques used in recovery of database system</li>
    </ul>
  </div>
</div>

<div class="syllabus-section">
  <h2>Examination Scheme</h2>
  <table class="exam-table">
    <thead>
      <tr><th colspan="3">Teaching Schedule (Hours/Week)</th><th colspan="4">Examination Scheme</th><th rowspan="3">Total</th></tr>
      <tr><th rowspan="2">Theory</th><th rowspan="2">Tutorial</th><th rowspan="2">Practical</th><th colspan="2">Internal</th><th colspan="2">Final</th></tr>
      <tr><th>Theory</th><th>Practical</th><th>Theory</th><th>Practical</th></tr>
    </thead>
    <tbody>
      <tr><td>3</td><td>1</td><td>2</td><td>20</td><td>20</td><td>60</td><td>-</td><td>100</td></tr>
    </tbody>
  </table>
</div>

<div class="syllabus-section">
  <h2>Laboratory Work</h2>
  <p>There shall be lab exercises using SQL.</p>
</div>

<div class="syllabus-section">
  <h2>Reference Books</h2>
  <ol>
    <li>Silberschatz et al., “Database System Concepts”, McGraw-Hill, 3rd Edition</li>
    <li>C. J. Date, “An Introduction to Database Systems”, Addison Wesley</li>
    <li>Ramez Elmasri, Shamkant B. Navathe, “Fundamentals of Database Systems”</li>
  </ol>
</div>

<div class="syllabus-section" id="old-questions">
  <h2>Old Questions</h2>
  <p>No question papers have been added yet.</p>
</div>
