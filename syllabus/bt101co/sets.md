---
layout: default
title: "6.6 Sets, Python Set Class, Set Operations"
course_code: BT101CO
permalink: /syllabus/bt101co/sets/
---
{% raw %}
<div class="syllabus-header">
  <h1>6.6 Sets, Python Set Class, Set Operations <small>(BT101CO)</small></h1>
</div>

<div class="syllabus-section">
  <h2>What is a Set?</h2>
  <div class="unit">
<p>A <strong>set</strong> is an unordered collection of unique items. It works like a set in mathematics. Sets are mutable, but every item inside must be immutable (hashable): numbers, strings and tuples are allowed; lists and dictionaries are not.</p>
<h3>Key properties</h3>
<ul><li><strong>No duplicates.</strong> Repeated values are kept once.</li><li><strong>No order.</strong> Items have no position, so indexing and slicing do not work.</li><li><strong>Fast membership test.</strong> <code>x in s</code> is much faster on a set than on a list.</li></ul>
  </div>
</div>

<div class="syllabus-section">
  <h2>Creating Sets</h2>
  <div class="unit">
<pre><code class="language-python">odd = {1, 3, 5, 7}
mixed = {10, "NIET", (1, 2)}
from_list = set([1, 2, 2, 3, 3, 3])
print(from_list)          # {1, 2, 3}   duplicates removed
print(set("banana"))      # {'b', 'a', 'n'}   order may vary

empty = set()             # correct way to make an empty set
not_a_set = {}            # this is an empty DICTIONARY
print(type(not_a_set))    # &lt;class 'dict'&gt;

bad = {1, [2, 3]}         # TypeError: unhashable type: 'list'</code></pre>
<p>Removing duplicates from a list is the most common one-line use:</p>
<pre><code class="language-python">rolls = [101, 104, 101, 102, 104]
unique = sorted(set(rolls))
print(unique)   # [101, 102, 104]</code></pre>
  </div>
</div>

<div class="syllabus-section">
  <h2>The Python Set Class: Methods</h2>
  <div class="unit">
<p><code>set</code> is a built-in class; every set is an object of it, so <code>help(set)</code> lists all its methods.</p>
<h3>Adding and removing items</h3>
<table class="exam-table">
  <thead><tr><th>Method</th><th>Purpose</th><th>Note</th></tr></thead>
  <tbody><tr><td><code>s.add(x)</code></td><td>Add one item</td><td>Ignored if <code>x</code> is already present</td></tr><tr><td><code>s.update(iterable)</code></td><td>Add many items</td><td><code>s.update([4, 5])</code></td></tr><tr><td><code>s.remove(x)</code></td><td>Remove <code>x</code></td><td><code>KeyError</code> if <code>x</code> is absent</td></tr><tr><td><code>s.discard(x)</code></td><td>Remove <code>x</code></td><td>No error if absent</td></tr><tr><td><code>s.pop()</code></td><td>Remove and return an arbitrary item</td><td><code>KeyError</code> if set is empty</td></tr><tr><td><code>s.clear()</code></td><td>Remove all items</td><td>Set becomes <code>set()</code></td></tr><tr><td><code>s.copy()</code></td><td>Shallow copy</td><td>Changes to the copy do not affect <code>s</code></td></tr></tbody>
</table>
<pre><code class="language-python">s = {1, 2, 3}
s.add(4)          # {1, 2, 3, 4}
s.add(2)          # no change
s.update([5, 6])  # {1, 2, 3, 4, 5, 6}
s.discard(10)     # no error
s.remove(1)       # {2, 3, 4, 5, 6}
print(len(s), 3 in s)   # 5 True</code></pre>
<p>Built-in functions <code>len()</code>, <code>max()</code>, <code>min()</code>, <code>sum()</code> and <code>sorted()</code> also work on sets.</p>
  </div>
</div>

<div class="syllabus-section">
  <h2>Set Operations</h2>
  <div class="unit">
<p>Take <code>A = {1, 2, 3, 4}</code> (students in the Coding Club) and <code>B = {3, 4, 5, 6}</code> (students in the Robotics Club).</p>
<table class="exam-table">
  <thead><tr><th>Operation</th><th>Meaning</th><th>Operator</th><th>Method</th><th>Result</th></tr></thead>
  <tbody><tr><td>Union</td><td>In A or B or both</td><td><code>A | B</code></td><td><code>A.union(B)</code></td><td><code>{1, 2, 3, 4, 5, 6}</code></td></tr><tr><td>Intersection</td><td>In both A and B</td><td><code>A &amp; B</code></td><td><code>A.intersection(B)</code></td><td><code>{3, 4}</code></td></tr><tr><td>Difference</td><td>In A but not B</td><td><code>A - B</code></td><td><code>A.difference(B)</code></td><td><code>{1, 2}</code></td></tr><tr><td>Difference</td><td>In B but not A</td><td><code>B - A</code></td><td><code>B.difference(A)</code></td><td><code>{5, 6}</code></td></tr><tr><td>Symmetric difference</td><td>In exactly one of them</td><td><code>A ^ B</code></td><td><code>A.symmetric_difference(B)</code></td><td><code>{1, 2, 5, 6}</code></td></tr></tbody>
</table>
<p>Operators need both sides to be sets. Methods accept any iterable: <code>A.union([7, 8])</code> works, <code>A | [7, 8]</code> does not.</p>
<p><strong>In-place versions</strong> change the set itself: <code>A |= B</code> or <code>A.update(B)</code>, <code>A &amp;= B</code> or <code>A.intersection_update(B)</code>, <code>A -= B</code> or <code>A.difference_update(B)</code>, <code>A ^= B</code> or <code>A.symmetric_difference_update(B)</code>.</p>
  </div>
</div>

<div class="syllabus-section">
  <h2>Subset, Superset and Disjoint Tests</h2>
  <div class="unit">
<pre><code class="language-python">X = {1, 2}
Y = {1, 2, 3}
Z = {7, 8}
print(X.issubset(Y), X &lt;= Y)     # True True
print(X &lt; Y)                     # True   proper subset (X != Y)
print(Y.issuperset(X), Y &gt;= X)   # True True
print(X.isdisjoint(Z))           # True   no common items
print({1, 2} == {2, 1})          # True   order does not matter</code></pre>
  </div>
</div>

<div class="syllabus-section">
  <h2>Worked Example: Club Membership</h2>
  <div class="unit">
<pre><code class="language-python">coding = {"Ram", "Sita", "Hari", "Gita"}
robotics = {"Hari", "Gita", "Bikash"}

print("Both clubs:", coding &amp; robotics)        # {'Hari', 'Gita'}
print("Any club:", len(coding | robotics))     # 5
print("Only coding:", coding - robotics)       # {'Ram', 'Sita'}
print("Exactly one:", coding ^ robotics)       # {'Ram', 'Sita', 'Bikash'}</code></pre>
  </div>
</div>

<div class="syllabus-section">
  <h2>frozenset</h2>
  <div class="unit">
<p><code>frozenset()</code> creates an <strong>immutable</strong> set. It supports all the operations above but not <code>add</code>, <code>remove</code> and similar. Because it is hashable, it can be a dictionary key or an item inside another set.</p>
<pre><code class="language-python">fs = frozenset([1, 2, 3])
fs.add(4)   # AttributeError: 'frozenset' object has no attribute 'add'</code></pre>
  </div>
</div>

<div class="syllabus-section" style="margin-top: 50px;">
  <div class="topic-navigation">
    <div class="prev-topic">
      <a href="/syllabus/bt101co/zip-functions/">← Previous: 6.5 zip() and Inverse zip(*) Functions</a>
    </div>
    <div class="next-topic">
      <a href="/syllabus/bt101co/dictionaries/">Next: 6.7 Dictionaries →</a>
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
