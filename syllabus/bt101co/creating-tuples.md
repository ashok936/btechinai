---
layout: default
title: "6.1 Creating Tuples"
course_code: BT101CO
permalink: /syllabus/bt101co/creating-tuples/
---
{% raw %}
<div class="syllabus-header">
  <h1>6.1 Creating Tuples <small>(BT101CO)</small></h1>
</div>

<div class="syllabus-section">
  <h2>Unit Overview</h2>
  <div class="unit">
<p>This unit covers three more of Python's built-in collections. A <strong>tuple</strong> is an ordered sequence that cannot be changed. A <strong>set</strong> is an unordered group of unique items. A <strong>dictionary</strong> maps keys to values. Together with lists (Unit 5), they are the core data structures of everyday Python.</p>
<p><strong>Learning outcomes.</strong> By the end of this unit, students should be able to:</p>
<ol><li>Create tuples, sets and dictionaries and explain when to use each.</li><li>Index, slice, sort and traverse tuples, including lists of tuples.</li><li>Pair and unpair sequences with <code>zip()</code> and <code>zip(*)</code>.</li><li>Apply set operations (union, intersection, difference, symmetric difference) to real problems.</li><li>Create, compare, update, traverse and nest dictionaries.</li></ol>
<h3>The four collections at a glance</h3>
<table class="exam-table">
  <thead><tr><th>Feature</th><th>List</th><th>Tuple</th><th>Set</th><th>Dictionary</th></tr></thead>
  <tbody><tr><td>Syntax</td><td><code>[1, 2, 3]</code></td><td><code>(1, 2, 3)</code></td><td><code>{1, 2, 3}</code></td><td><code>{"a": 1, "b": 2}</code></td></tr><tr><td>Ordered</td><td>Yes</td><td>Yes</td><td>No</td><td>Yes (insertion order, Python 3.7+)</td></tr><tr><td>Mutable</td><td>Yes</td><td>No</td><td>Yes</td><td>Yes</td></tr><tr><td>Duplicates</td><td>Allowed</td><td>Allowed</td><td>Not allowed</td><td>Keys unique, values may repeat</td></tr><tr><td>Indexing</td><td>By position</td><td>By position</td><td>Not possible</td><td>By key</td></tr><tr><td>Typical use</td><td>Changing sequence</td><td>Fixed record</td><td>Unique items, membership tests</td><td>Lookup by name or ID</td></tr></tbody>
</table>
  </div>
</div>

<div class="syllabus-section">
  <h2>What is a Tuple?</h2>
  <div class="unit">
<p>A <strong>tuple</strong> is an ordered, immutable collection of items. Once created, its items cannot be added, removed or changed. Tuples are written with parentheses and commas.</p>
<h3>Why use a tuple instead of a list?</h3>
<ul><li>The data is fixed and should not change by accident (coordinates, RGB colours, date parts).</li><li>Tuples are slightly faster and use less memory than lists.</li><li>Tuples can be dictionary keys and set items; lists cannot (they are not hashable).</li><li>Functions return several values as a tuple.</li></ul>
  </div>
</div>

<div class="syllabus-section">
  <h2>Ways to Create a Tuple</h2>
  <div class="unit">
<pre><code class="language-python">empty = ()                          # empty tuple
marks = (78, 85, 92)                # tuple of integers
student = ("Ram", 19, "BTech AI")   # mixed types
nested = ((1, 2), (3, 4))           # tuple of tuples
packed = 10, 20, 30                 # parentheses are optional (tuple packing)

print(type(packed))   # &lt;class 'tuple'&gt;</code></pre>
<h3>The single-item tuple trap</h3>
<p>The <strong>comma</strong> makes a tuple, not the parentheses.</p>
<pre><code class="language-python">a = (5)      # just the integer 5
b = (5,)     # a tuple with one item
print(type(a), type(b))   # &lt;class 'int'&gt; &lt;class 'tuple'&gt;</code></pre>
  </div>
</div>

<div class="syllabus-section">
  <h2>Immutability</h2>
  <div class="unit">
<pre><code class="language-python">t = (10, 20, 30)
t[0] = 99
# TypeError: 'tuple' object does not support item assignment</code></pre>
<p>A tuple can still hold a mutable object, such as a list. The tuple cannot change <em>which</em> objects it holds, but the list inside can change.</p>
<pre><code class="language-python">t = (1, [2, 3])
t[1].append(4)
print(t)   # (1, [2, 3, 4])</code></pre>
  </div>
</div>

<div class="syllabus-section">
  <h2>Packing and Unpacking</h2>
  <div class="unit">
<p><strong>Packing</strong> puts several values into one tuple. <strong>Unpacking</strong> assigns a tuple's items to separate variables. The number of variables must match the number of items, unless <code>*</code> collects the extras.</p>
<pre><code class="language-python">point = (3, 7)          # packing
x, y = point            # unpacking
print(x, y)             # 3 7

a, b = 1, 2
a, b = b, a             # swap using tuples
print(a, b)             # 2 1

first, *rest = (10, 20, 30, 40)
print(first, rest)      # 10 [20, 30, 40]</code></pre>
<h3>Returning several values from a function</h3>
<pre><code class="language-python">def min_max(nums):
    return min(nums), max(nums)   # returns a tuple

lo, hi = min_max([4, 9, 1, 7])
print(lo, hi)   # 1 9</code></pre>
  </div>
</div>

<div class="syllabus-section" style="margin-top: 50px;">
  <div class="topic-navigation">
    <div class="prev-topic">
      <a href="/syllabus/bt101co/unit5-review/">← Previous: Unit 5 Review: Summary, Key Terms and Exam Questions</a>
    </div>
    <div class="next-topic">
      <a href="/syllabus/bt101co/tuple-functions/">Next: 6.2 tuple() Function and Built-in Functions for Tuples →</a>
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
