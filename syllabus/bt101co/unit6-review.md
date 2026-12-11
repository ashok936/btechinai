---
layout: default
title: "Unit 6 Review: Summary, Key Terms and Exam Questions"
course_code: BT101CO
permalink: /syllabus/bt101co/unit6-review/
---
{% raw %}
<div class="syllabus-header">
  <h1>Unit 6 Review: Summary, Key Terms and Exam Questions <small>(BT101CO)</small></h1>
</div>

<div class="syllabus-section">
  <h2>Unit Summary</h2>
  <div class="unit">
    <ul>
      <li><strong>Tuples:</strong> Ordered, <strong>immutable</strong> sequences written with parentheses <code>(a, b)</code> or commas (single-element tuple requires a trailing comma: <code>(5,)</code>). Support indexing, slicing, packing/unpacking, built-in functions (<code>tuple()</code>, <code>len()</code>, <code>min()</code>, <code>max()</code>, <code>sum()</code>, <code>sorted()</code>), and methods <code>count()</code> and <code>index()</code>.</li>
      <li><strong>Sorting &amp; Traversing Tuples:</strong> Since tuples are immutable, sorting uses <code>sorted(t)</code> (returning a list) or sorting a list of tuples with <code>key=lambda x: x[i]</code>. Lists of tuples are cleanly traversed via tuple unpacking: <code>for name, marks in records:</code>.</li>
      <li><strong><code>zip()</code> &amp; Inverse <code>zip(*)</code>:</strong> <code>zip(seq1, seq2, ...)</code> pairs elements positionally into tuples and stops at the shortest iterable. <code>zip(*pairs)</code> unpacks a sequence of tuples to unzip columns or transpose a matrix.</li>
      <li><strong>Sets:</strong> Unordered collections of <strong>unique, hashable</strong> elements created with <code>{1, 2, 3}</code> or <code>set()</code> (never <code>{}</code>, which creates an empty dict). Support mutators (<code>add</code>, <code>update</code>, <code>remove</code>, <code>discard</code>, <code>pop</code>, <code>clear</code>) and mathematical set operations: union (<code>|</code>), intersection (<code>&amp;</code>), difference (<code>-</code>), symmetric difference (<code>^</code>), plus subset/superset/disjoint tests.</li>
      <li><strong>Dictionaries:</strong> Mutable mappings of <code>key: value</code> pairs where keys must be unique and immutable (hashable). Support safe lookup (<code>get()</code>), iteration (<code>keys()</code>, <code>values()</code>, <code>items()</code>), updates (<code>update()</code>, <code>setdefault()</code>, <code>pop()</code>), equality comparison (<code>==</code> ignores insertion order), and <strong>nested dictionaries</strong> for structured records.</li>
    </ul>
  </div>
</div>

<div class="syllabus-section">
  <h2>Key Terms</h2>
  <div class="unit">
    <table class="exam-table">
      <thead><tr><th>Term</th><th>Short definition</th></tr></thead>
      <tbody>
        <tr><td><strong>Tuple</strong></td><td>Ordered, immutable sequence (e.g., <code>(10, 20)</code>); hashable if all elements are hashable</td></tr>
        <tr><td><strong>Tuple Packing / Unpacking</strong></td><td>Grouping multiple values into a tuple (<code>t = 1, 2</code>) / assigning tuple elements to variables (<code>a, b = t</code>)</td></tr>
        <tr><td><strong><code>zip()</code></strong></td><td>Built-in function combining multiple iterables element-by-element into an iterator of tuples</td></tr>
        <tr><td><strong>Inverse Zip (<code>zip(*seq)</code>)</strong></td><td>Unpacks paired tuples back into separate tuples (unzipping / transposing)</td></tr>
        <tr><td><strong>Set</strong></td><td>Unordered, mutable collection of unique hashable elements with O(1) average membership testing</td></tr>
        <tr><td><strong>Symmetric Difference (<code>^</code>)</strong></td><td>Elements present in either set, but not in both</td></tr>
        <tr><td><strong>Dictionary (<code>dict</code>)</strong></td><td>Mutable mapping of unique immutable keys to values, written as <code>{k: v}</code></td></tr>
        <tr><td><strong>Hashable</strong></td><td>Object with a fixed hash value over its lifetime (immutable types like <code>int</code>, <code>str</code>, <code>tuple</code>) — required for set items and dict keys</td></tr>
        <tr><td><strong>Nested Dictionary</strong></td><td>A dictionary whose values are themselves dictionaries, used to represent multi-field records</td></tr>
      </tbody>
    </table>
  </div>
</div>

<div class="syllabus-section">
  <h2>Choosing the Right Collection</h2>
  <div class="unit">
    <ol>
      <li>Fixed record that should not change, or a dictionary key made of several parts &rarr; <strong>tuple</strong>.</li>
      <li>Unique items, removing duplicates, or fast “is it in here?” checks &rarr; <strong>set</strong>.</li>
      <li>Values looked up by a name or ID &rarr; <strong>dictionary</strong>.</li>
      <li>An ordered sequence that grows and changes &rarr; <strong>list</strong>.</li>
    </ol>
  </div>
</div>

<div class="syllabus-section">
  <h2>Common Errors &amp; Exam Traps</h2>
  <div class="unit">
    <table class="exam-table">
      <thead><tr><th>Error / Mistake</th><th>Cause</th><th>Fix</th></tr></thead>
      <tbody>
        <tr><td><code>TypeError: 'tuple' object does not support item assignment</code></td><td>Changing a tuple item</td><td>Convert to list, change, convert back</td></tr>
        <tr><td><code>(5)</code> is not a tuple</td><td>Missing comma</td><td>Write <code>(5,)</code></td></tr>
        <tr><td><code>{}</code> makes a dict, not a set</td><td>Empty braces mean dictionary</td><td>Use <code>set()</code></td></tr>
        <tr><td><code>TypeError: 'set' object is not subscriptable</code></td><td>Indexing a set, e.g. <code>s[0]</code></td><td>Loop over it or convert to a sorted list</td></tr>
        <tr><td><code>TypeError: unhashable type: 'list'</code></td><td>List used as a set item or dict key</td><td>Use a tuple instead</td></tr>
        <tr><td><code>KeyError</code></td><td>Missing key in <code>d[k]</code>, or <code>s.remove(x)</code> on a missing item</td><td>Use <code>d.get(k)</code> or <code>s.discard(x)</code></td></tr>
        <tr><td><code>ValueError: too many values to unpack</code></td><td>Variable count does not match tuple length</td><td>Match the count or use <code>*rest</code></td></tr>
        <tr><td>Data lost after <code>zip()</code></td><td>Inputs of different lengths</td><td>Check lengths or use <code>itertools.zip_longest</code></td></tr>
        <tr><td><code>RuntimeError: dictionary changed size during iteration</code></td><td>Adding or deleting keys inside a loop over the dict</td><td>Loop over <code>list(d)</code></td></tr>
      </tbody>
    </table>
  </div>
</div>

<div class="syllabus-section">
  <h2>Exam-style Questions</h2>
  <div class="unit">
    <h3>Short Theoretical Questions (2–4 marks)</h3>
    <ol>
      <li>Differentiate between a list and a tuple with examples.</li>
      <li>Why is <code>(7)</code> not a tuple? How do you create a single-element tuple?</li>
      <li>What is the output of <code>tuple("AI") * 2</code>?</li>
      <li>Explain <code>zip()</code> and <code>zip(*)</code> with an example.</li>
      <li>List four set operations with their operators and corresponding method names.</li>
      <li>Differentiate between <code>remove()</code> and <code>discard()</code> for sets, and between <code>d[k]</code> and <code>d.get(k)</code> for dictionaries.</li>
      <li>What can and cannot be used as a dictionary key? Why?</li>
      <li>How are two dictionaries compared using <code>==</code> in Python? Does key order affect equality?</li>
    </ol>

    <h3>Group B Style Questions — Theory &amp; Code (6 marks)</h3>
    <ol>
      <li>How do you create and access elements in a tuple? Write a program in Python to create a tuple of 5 elements and display its first two elements and last element using indexing and slicing. <span class="marks">[2+4]</span></li>
      <li>What is the <code>zip()</code> function in Python? Explain with an example and write a program to combine two lists (names and marks) using <code>zip()</code> and then unzip them using <code>zip(*)</code>. <span class="marks">[2+4]</span></li>
      <li>Explain set operations (union, intersection, difference, symmetric difference) in Python. Write a program using sets to find students enrolled in both Math and AI, only Math, and in exactly one of the two courses. <span class="marks">[2+4]</span></li>
      <li>What is a dictionary in Python? Explain <code>keys()</code>, <code>values()</code>, <code>items()</code>, and <code>get()</code> methods with a program that counts word frequencies in a sentence. <span class="marks">[2+4]</span></li>
      <li>Explain how to sort a list of tuples in Python. Write a program that sorts a list of <code>(name, marks)</code> tuples in descending order of marks. <span class="marks">[2+4]</span></li>
    </ol>

    <h3>Group A Style Long Questions — Comprehensive Theory &amp; Programming (12 marks)</h3>
    <ol>
      <li>Explain the set data type in Python. Describe the set class methods for adding, removing, and testing elements, and demonstrate union, intersection, difference, symmetric difference, subset, and superset with a complete Python program. <span class="marks">[6+6]</span></li>
      <li>What is a dictionary? Explain how to create, access, update, compare, and traverse a dictionary. Write a Python program that stores marks of students in a nested dictionary (<code>roll -&gt; {name, marks: {subject: score}}</code>) and prints each student's total, percentage, and the class topper. <span class="marks">[6+6]</span></li>
      <li>Compare tuples, sets, lists, and dictionaries on ordering, mutability, duplicates, indexing, and syntax. Write a Python program that stores employee records as a list of tuples <code>(name, department, salary)</code>, sorts them by salary in descending order, and computes the total salary per department using a dictionary. <span class="marks">[4+8]</span></li>
    </ol>

    <h3>Output Prediction &amp; Debugging Questions</h3>
    <ol>
      <li>Predict the exact output of the following code:</li>
    </ol>
<pre><code class="language-python">t = (10, 20, 30, 40, 50)
print(t[1:4], t[::-2], t[-2])
s = {1, 2, 3} ^ {2, 3, 4}
print(s)
d = {"a": 1}
d.setdefault("b", 5)
print(d)
pairs = list(zip([1, 2, 3], ["x", "y"]))
print(pairs)</code></pre>
    <details><summary><strong>Show answer</strong></summary>
<pre><code>(20, 30, 40) (50, 30, 10) 40
{1, 4}
{'a': 1, 'b': 5}
[(1, 'x'), (2, 'y')]</code></pre>
    </details>
  </div>
</div>

<div class="syllabus-section">
  <h2>Practical &amp; Programming Lab Sessions</h2>
  <div class="unit">
    <h3>Level 1: Beginner (Warm-up)</h3>
    <ol>
      <li><strong>Tuple Packing &amp; Unpacking:</strong> Store today's date as <code>(year, month, day)</code>, unpack it, and print <code>DD/MM/YYYY</code>. Then attempt to modify the month and observe the <code>TypeError</code>.</li>
      <li><strong><code>zip()</code> &amp; Inverse <code>zip(*)</code>:</strong> Given <code>subjects = ["Python", "Math", "Physics"]</code> and <code>credits = [3, 3, 2]</code>, create pairs with <code>zip()</code>, build a dict with <code>dict(zip(...))</code>, and unzip back into two tuples with <code>zip(*)</code>.</li>
      <li><strong>Club Venn Diagram with Sets:</strong> Given two sets of student names (cricket club and football club), print who plays both (<code>&amp;</code>), either (<code>|</code>), only cricket (<code>-</code>), and exactly one sport (<code>^</code>).</li>
      <li><strong>Dictionary Basics:</strong> Write a function <code>stats(t)</code> taking a tuple of numbers and returning <code>(min, max, mean)</code>, and store the results in a dictionary keyed by metric name.</li>
    </ol>

    <h3>Level 2: Medium (Problem Solving)</h3>
    <ol>
      <li><strong>Class Leaderboard (Sorting Tuples):</strong> Given a list of 6 <code>(name, marks)</code> tuples, sort by marks descending with ties broken alphabetically by name: <code>sorted(data, key=lambda x: (-x[1], x[0]))</code>.</li>
      <li><strong>Order-Preserving Deduplication:</strong> Remove duplicates from <code>[5, 3, 5, 1, 3, 9, 1]</code> while preserving first-appearance order using a <code>set</code> to track seen items and a <code>list</code> for output.</li>
      <li><strong>Character Frequency &amp; Dictionary Inversion:</strong> Count character frequencies in a user string (sorted highest first), and write a function to invert <code>{"a": 1, "b": 2, "c": 1}</code> into <code>{1: ["a", "c"], 2: ["b"]}</code>.</li>
      <li><strong>Merge Inventory Dictionaries:</strong> Merge two <code>item -&gt; quantity</code> dictionaries, summing quantities for items present in both.</li>
    </ol>

    <h3>Level 3: Hard (LeetCode-style Challenges)</h3>
    <ol>
      <li><strong>Two Sum in O(n) (LeetCode #1):</strong> Given a list of integers <code>nums</code> and a <code>target</code>, return the indices <code>(i, j)</code> of the two numbers that add up to <code>target</code> in a single pass using a dictionary (e.g., <code>nums = [2, 7, 11, 15], target = 9</code> &rarr; <code>(0, 1)</code>).</li>
      <li><strong>Group Anagrams (LeetCode #49):</strong> Given a list of words such as <code>["eat", "tea", "tan", "ate", "nat", "bat"]</code>, group anagrams together using a dictionary keyed by the sorted-character tuple <code>tuple(sorted(word))</code> &rarr; <code>[["eat", "tea", "ate"], ["tan", "nat"], ["bat"]]</code>.</li>
      <li><strong>Longest Consecutive Sequence (LeetCode #128):</strong> Given an unsorted list of integers (e.g., <code>[100, 4, 200, 1, 3, 2]</code>), use a <code>set</code> to find the length of the longest consecutive elements sequence in O(n) time (answer: <code>4</code> for <code>1, 2, 3, 4</code>).</li>
      <li><strong>Top K Frequent Elements (LeetCode #347):</strong> Given a list of integers and an integer <code>k</code>, build a frequency dictionary and return the <code>k</code> most frequent elements as a list of tuples <code>(element, count)</code>.</li>
    </ol>

    <h3>Practical Mini-Project Sets</h3>
    <ol>
      <li><strong>Mini-Project 1 — Poker / 5-Card Hand Analyzer:</strong> Represent playing cards as <code>(rank, suit)</code> tuples, build a 52-card deck, deal a 5-card hand, and use sets and frequency dictionaries to classify the hand: <em>Flush</em> (1 unique suit), <em>Four of a Kind</em>, <em>Full House</em>, <em>Three of a Kind</em>, <em>Two Pair</em>, <em>One Pair</em>, or <em>High Card</em>.</li>
      <li><strong>Mini-Project 2 — E-Commerce Store &amp; Shopping Cart:</strong> Maintain a nested dictionary product catalog <code>{sku: {"name": ..., "price": ..., "stock": ..., "tags": set(...)}}</code> and a customer cart dict. Support browsing by category tag (set intersection), adding/removing items with stock validation, applying coupon codes, and printing an itemized checkout bill.</li>
      <li><strong>Mini-Project 3 — Phone Book &amp; Course Clash Detector:</strong> Build a menu-driven contact &amp; course manager using nested dictionaries and sets: add/search/update/delete contacts alphabetically, or map each course to a set of time-slots and enrolled student roll numbers to detect timetable clashes (<code>&amp;</code>) and find mutual classmates.</li>
    </ol>
  </div>
</div>

<div class="syllabus-section">
  <h2>Quick Revision</h2>
  <div class="unit">
    <ul>
      <li><strong>Tuple:</strong> <code>( )</code>, ordered, immutable, methods <code>count()</code> and <code>index()</code>, sort with <code>sorted()</code>.</li>
      <li><strong>zip:</strong> pairs by position, stops at the shortest; <code>zip(*)</code> unzips and transposes.</li>
      <li><strong>Set:</strong> <code>{ }</code> or <code>set()</code>, unordered, unique, <code>| &amp; - ^</code>, subset and superset tests.</li>
      <li><strong>Dictionary:</strong> <code>{key: value}</code>, keys unique and immutable, <code>get</code>, <code>items</code>, <code>update</code>, <code>pop</code>, nest for records.</li>
    </ul>
  </div>
</div>

<div class="syllabus-section" style="margin-top: 50px;">
  <div class="topic-navigation">
    <div class="prev-topic">
      <a href="/syllabus/bt101co/dictionaries/">← Previous: 6.7 Dictionaries</a>
    </div>
    <div class="next-topic">
      <a href="/syllabus/bt101co/unit7-review/">Next: Unit 7 Review: Summary, Key Terms and Exam Questions →</a>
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
