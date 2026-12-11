---
layout: default
title: "Unit 6 Review: Summary, Practice and Assessment"
course_code: BT101CO
permalink: /syllabus/bt101co/unit6-review/
---
{% raw %}
<div class="syllabus-header">
  <h1>Unit 6 Review: Summary, Practice and Assessment <small>(BT101CO)</small></h1>
</div>

<div class="syllabus-section">
  <h2>Choosing the Right Collection</h2>
  <div class="unit">
<ol><li>Fixed record that should not change, or a dictionary key made of several parts &rarr; <strong>tuple</strong>.</li><li>Unique items, removing duplicates, or fast “is it in here?” checks &rarr; <strong>set</strong>.</li><li>Values looked up by a name or ID &rarr; <strong>dictionary</strong>.</li><li>An ordered sequence that grows and changes &rarr; <strong>list</strong>.</li></ol>
  </div>
</div>

<div class="syllabus-section">
  <h2>Common Errors</h2>
  <div class="unit">
<table class="exam-table">
  <thead><tr><th>Error / mistake</th><th>Cause</th><th>Fix</th></tr></thead>
  <tbody><tr><td><code>TypeError: 'tuple' object does not support item assignment</code></td><td>Changing a tuple item</td><td>Convert to list, change, convert back</td></tr><tr><td><code>(5)</code> is not a tuple</td><td>Missing comma</td><td>Write <code>(5,)</code></td></tr><tr><td><code>{}</code> makes a dict, not a set</td><td>Empty braces mean dictionary</td><td>Use <code>set()</code></td></tr><tr><td><code>TypeError: 'set' object is not subscriptable</code></td><td>Indexing a set, e.g. <code>s[0]</code></td><td>Loop over it or convert to a sorted list</td></tr><tr><td><code>TypeError: unhashable type: 'list'</code></td><td>List used as a set item or dict key</td><td>Use a tuple instead</td></tr><tr><td><code>KeyError</code></td><td>Missing key in <code>d[k]</code>, or <code>s.remove(x)</code> on a missing item</td><td>Use <code>d.get(k)</code> or <code>s.discard(x)</code></td></tr><tr><td><code>ValueError: too many values to unpack</code></td><td>Variable count does not match tuple length</td><td>Match the count or use <code>*rest</code></td></tr><tr><td>Data lost after <code>zip()</code></td><td>Inputs of different lengths</td><td>Check lengths or use <code>zip_longest</code></td></tr><tr><td><code>RuntimeError: dictionary changed size during iteration</code></td><td>Adding or deleting keys inside a loop over the dict</td><td>Loop over <code>list(d)</code></td></tr></tbody>
</table>
  </div>
</div>

<div class="syllabus-section">
  <h2>In-class Activities</h2>
  <div class="unit">
<ol><li><strong>Tuple warm-up.</strong> Store today's date as <code>(year, month, day)</code>. Unpack it and print it as <code>DD/MM/YYYY</code>. Then try to change the month and read the error aloud.</li><li><strong>Leaderboard.</strong> In pairs, build a list of 6 <code>(name, marks)</code> tuples from classmates. Print it sorted by marks, highest first, ties broken by name.</li><li><strong>Zip it, unzip it.</strong> Given <code>subjects = ["Python", "Math", "Physics"]</code> and <code>credits = [3, 3, 2]</code>, create pairs with <code>zip()</code>, a dictionary with <code>dict(zip())</code>, then recover both lists with <code>zip(*)</code>.</li><li><strong>Club Venn diagram.</strong> Collect two sets of student names who like cricket and football. Draw the Venn diagram on the board, then confirm each region with <code>&amp;</code>, <code>-</code> and <code>^</code>.</li><li><strong>Phone book.</strong> Build a menu-driven phone book with a dictionary: add, search, update, delete and list all contacts in alphabetical order.</li></ol>
  </div>
</div>

<div class="syllabus-section">
  <h2>Assignments</h2>
  <div class="unit">
<h3>Assignment 1: Tuples, zip and sets</h3>
<ol><li>Write a function <code>stats(t)</code> that takes a tuple of numbers and returns a tuple <code>(min, max, mean)</code>. Unpack and print the result.</li><li>Given <code>rolls = [101, 102, 103, 104]</code> and <code>names = ["Ram", "Sita", "Hari", "Gita"]</code>, use <code>zip()</code> to print a formatted attendance sheet. Then unzip the pairs back into two tuples.</li><li>Read two lines of comma-separated roll numbers: students present on Monday and on Tuesday. Using sets, print who came both days, who came only Monday, and who came on exactly one day.</li><li>Remove duplicates from <code>[5, 3, 5, 1, 3, 9, 1]</code> while keeping the original order of first appearance. (Hint: a set to remember what you have seen, a list for the result.)</li></ol>
<h3>Assignment 2: Dictionaries</h3>
<ol><li>Count how many times each character appears in a string entered by the user. Print the characters sorted by count, highest first.</li><li>Build a nested dictionary of 5 students: roll number &rarr; <code>{name, marks: {subject: score}}</code>. Print each student's total and percentage, and the topper's name.</li><li>Invert a dictionary: turn <code>{"a": 1, "b": 2, "c": 1}</code> into <code>{1: ["a", "c"], 2: ["b"]}</code>.</li><li>Write a program that merges two dictionaries of item &rarr; quantity, adding the quantities for items present in both.</li></ol>
  </div>
</div>

<div class="syllabus-section">
  <h2>Exam-style Questions</h2>
  <div class="unit">
<h3>Short answer (2–4 marks)</h3>
<ol><li>Differentiate between a list and a tuple with examples.</li><li>Why is <code>(7)</code> not a tuple? How do you create a single-element tuple?</li><li>What is the output of <code>tuple("AI") * 2</code>?</li><li>Explain <code>zip()</code> and <code>zip(*)</code> with an example.</li><li>List four set operations with their operators and methods.</li><li>Differentiate between <code>remove()</code> and <code>discard()</code> for sets, and between <code>d[k]</code> and <code>d.get(k)</code> for dictionaries.</li><li>What can and cannot be used as a dictionary key? Why?</li><li>Predict the output:</li></ol>
<pre><code class="language-python">t = (10, 20, 30, 40, 50)
print(t[1:4], t[::-2], t[-2])
s = {1, 2, 3} ^ {2, 3, 4}
print(s)
d = {"a": 1}
d.setdefault("b", 5)
print(d)</code></pre>
<details><summary><strong>Show answer</strong></summary>
<pre><code>(20, 30, 40) (50, 30, 10) 40
{1, 4}
{'a': 1, 'b': 5}</code></pre>
</details>
<h3>Long answer (6–12 marks)</h3>
<ol><li>Explain the set data type in Python. Describe the set class methods for adding and removing items, and demonstrate union, intersection, difference and symmetric difference with a program.</li><li>What is a dictionary? Explain how to create, access, update, compare and traverse a dictionary. Write a program that stores marks of students in a nested dictionary and prints a result sheet.</li><li>Write a program that stores employee records as a list of tuples <code>(name, department, salary)</code>. Sort them by salary in descending order, and print the total salary per department using a dictionary.</li><li>Compare tuples, sets and dictionaries on ordering, mutability, duplicates and indexing. Give one practical use of each.</li></ol>
  </div>
</div>

<div class="syllabus-section">
  <h2>Quick Revision</h2>
  <div class="unit">
<ul><li><strong>Tuple:</strong> <code>( )</code>, ordered, immutable, methods <code>count()</code> and <code>index()</code>, sort with <code>sorted()</code>.</li><li><strong>zip:</strong> pairs by position, stops at the shortest; <code>zip(*)</code> unzips and transposes.</li><li><strong>Set:</strong> <code>{ }</code> or <code>set()</code>, unordered, unique, <code>| &amp; - ^</code>, subset and superset tests.</li><li><strong>Dictionary:</strong> <code>{key: value}</code>, keys unique and immutable, <code>get</code>, <code>items</code>, <code>update</code>, <code>pop</code>, nest for records.</li></ul>
  </div>
</div>

<div class="syllabus-section" style="margin-top: 50px;">
  <div class="topic-navigation">
    <div class="prev-topic">
      <a href="/syllabus/bt101co/dictionaries/">← Previous: 6.7 Dictionaries</a>
    </div>
    <div class="next-topic">
      <a href="/syllabus/bt101co/">Next: Back to Syllabus →</a>
    </div>
  </div>
  <div style="text-align: center; margin-top: 30px;">
    <a href="/syllabus/bt101co/" class="back-link">Back to Course Syllabus</a>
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
