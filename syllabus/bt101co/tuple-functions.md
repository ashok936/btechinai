---
layout: default
title: "6.2 tuple() Function and Built-in Functions for Tuples"
course_code: BT101CO
permalink: /syllabus/bt101co/tuple-functions/
---
{% raw %}
<div class="syllabus-header">
  <h1>6.2 tuple() Function and Built-in Functions for Tuples <small>(BT101CO)</small></h1>
</div>

<div class="syllabus-section">
  <h2>The tuple() Constructor</h2>
  <div class="unit">
<p><code>tuple(iterable)</code> builds a tuple from any iterable: a list, string, range, set or dictionary. With no argument, it returns an empty tuple.</p>
<pre><code class="language-python">print(tuple())                    # ()
print(tuple([1, 2, 3]))           # (1, 2, 3)
print(tuple("NIET"))              # ('N', 'I', 'E', 'T')
print(tuple(range(1, 6)))         # (1, 2, 3, 4, 5)
print(tuple({"a": 1, "b": 2}))    # ('a', 'b')  only the keys</code></pre>
<p>A common pattern: convert to a list, change it, then convert back.</p>
<pre><code class="language-python">t = (1, 2, 3)
temp = list(t)
temp.append(4)
t = tuple(temp)
print(t)   # (1, 2, 3, 4)</code></pre>
  </div>
</div>

<div class="syllabus-section">
  <h2>Built-in Functions that Work on Tuples</h2>
  <div class="unit">
<p>Examples use <code>t = (4, 1, 9, 1)</code>.</p>
<table class="exam-table">
  <thead><tr><th>Function</th><th>What it returns</th><th>Example</th><th>Result</th></tr></thead>
  <tbody><tr><td><code>len(t)</code></td><td>Number of items</td><td><code>len(t)</code></td><td><code>4</code></td></tr><tr><td><code>max(t)</code></td><td>Largest item</td><td><code>max(t)</code></td><td><code>9</code></td></tr><tr><td><code>min(t)</code></td><td>Smallest item</td><td><code>min(t)</code></td><td><code>1</code></td></tr><tr><td><code>sum(t)</code></td><td>Total of numeric items</td><td><code>sum(t)</code></td><td><code>15</code></td></tr><tr><td><code>sorted(t)</code></td><td>A new sorted <strong>list</strong></td><td><code>sorted(t)</code></td><td><code>[1, 1, 4, 9]</code></td></tr><tr><td><code>any(t)</code></td><td><code>True</code> if any item is truthy</td><td><code>any((0, 0, 3))</code></td><td><code>True</code></td></tr><tr><td><code>all(t)</code></td><td><code>True</code> if every item is truthy</td><td><code>all((1, 0, 3))</code></td><td><code>False</code></td></tr><tr><td><code>enumerate(t)</code></td><td>(index, item) pairs</td><td><code>list(enumerate(("a", "b")))</code></td><td><code>[(0, 'a'), (1, 'b')]</code></td></tr><tr><td><code>reversed(t)</code></td><td>A reverse iterator</td><td><code>tuple(reversed(t))</code></td><td><code>(1, 9, 1, 4)</code></td></tr></tbody>
</table>
  </div>
</div>

<div class="syllabus-section">
  <h2>Tuple Methods</h2>
  <div class="unit">
<p>Because tuples are immutable, they have only <strong>two</strong> methods.</p>
<table class="exam-table">
  <thead><tr><th>Method</th><th>Purpose</th><th>Example</th><th>Result</th></tr></thead>
  <tbody><tr><td><code>t.count(x)</code></td><td>How many times <code>x</code> appears</td><td><code>(4, 1, 9, 1).count(1)</code></td><td><code>2</code></td></tr><tr><td><code>t.index(x)</code></td><td>Position of the first <code>x</code>; <code>ValueError</code> if absent</td><td><code>(4, 1, 9, 1).index(9)</code></td><td><code>2</code></td></tr></tbody>
</table>
  </div>
</div>

<div class="syllabus-section">
  <h2>Operators on Tuples</h2>
  <div class="unit">
<pre><code class="language-python">a = (1, 2)
b = (3, 4)
print(a + b)        # (1, 2, 3, 4)   concatenation
print(a * 3)        # (1, 2, 1, 2, 1, 2)   repetition
print(2 in a)       # True   membership
print(5 not in a)   # True
print(a == (1, 2))  # True   equality
print((1, 2) &lt; (1, 3))  # True   compared item by item
del a               # deletes the whole tuple; deleting one item is not allowed</code></pre>
  </div>
</div>

<div class="syllabus-section" style="margin-top: 50px;">
  <div class="topic-navigation">
    <div class="prev-topic">
      <a href="/syllabus/bt101co/creating-tuples/">← Previous: 6.1 Creating Tuples</a>
    </div>
    <div class="next-topic">
      <a href="/syllabus/bt101co/tuple-indexing-slicing/">Next: 6.3 Indexing and Slicing →</a>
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
