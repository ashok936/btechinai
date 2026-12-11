---
layout: default
title: "6.4 Sort Tuples, Traverse Tuples from a List"
course_code: BT101CO
permalink: /syllabus/bt101co/sorting-traversing-tuples/
---
{% raw %}
<div class="syllabus-header">
  <h1>6.4 Sort Tuples, Traverse Tuples from a List <small>(BT101CO)</small></h1>
</div>

<div class="syllabus-section">
  <h2>Sorting a Tuple</h2>
  <div class="unit">
<p>A tuple has no <code>.sort()</code> method because sorting would change it. Use <code>sorted()</code>, which returns a new <strong>list</strong>. Wrap it in <code>tuple()</code> if a tuple is needed.</p>
<pre><code class="language-python">t = (42, 7, 19, 3)
print(sorted(t))                            # [3, 7, 19, 42]
print(tuple(sorted(t)))                     # (3, 7, 19, 42)
print(tuple(sorted(t, reverse=True)))       # (42, 19, 7, 3)

names = ("sita", "Ram", "hari")
print(sorted(names))                        # ['Ram', 'hari', 'sita']   capitals sort first
print(sorted(names, key=str.lower))         # ['hari', 'Ram', 'sita']</code></pre>
  </div>
</div>

<div class="syllabus-section">
  <h2>Sorting a List of Tuples</h2>
  <div class="unit">
<p>Tuples are compared item by item: first items first, then second items on a tie, and so on. So <code>sorted()</code> on a list of tuples sorts by the first item by default.</p>
<pre><code class="language-python">students = [("Sita", 82), ("Ram", 91), ("Hari", 76), ("Gita", 91)]

print(sorted(students))
# [('Gita', 91), ('Hari', 76), ('Ram', 91), ('Sita', 82)]   by name</code></pre>
<p>To sort by another position, pass a <code>key</code> function. A <code>lambda</code> is a short one-line function: <code>lambda s: s[1]</code> means “given <code>s</code>, return <code>s[1]</code>”.</p>
<pre><code class="language-python">by_marks = sorted(students, key=lambda s: s[1], reverse=True)
print(by_marks)
# [('Ram', 91), ('Gita', 91), ('Sita', 82), ('Hari', 76)]

# marks high to low, then name A to Z on a tie
ranked = sorted(students, key=lambda s: (-s[1], s[0]))
print(ranked)
# [('Gita', 91), ('Ram', 91), ('Sita', 82), ('Hari', 76)]</code></pre>
<p><code>list.sort()</code> does the same thing but changes the list in place and returns <code>None</code>.</p>
  </div>
</div>

<div class="syllabus-section">
  <h2>Traversing a Tuple</h2>
  <div class="unit">
<pre><code class="language-python">colours = ("red", "green", "blue")

for c in colours:                    # by item
    print(c)

for i in range(len(colours)):        # by index
    print(i, colours[i])

for i, c in enumerate(colours, start=1):   # index and item together
    print(i, c)</code></pre>
  </div>
</div>

<div class="syllabus-section">
  <h2>Traversing Tuples Stored in a List</h2>
  <div class="unit">
<p>A list of tuples works like a small table: each tuple is a row. Unpack each tuple in the <code>for</code> header.</p>
<pre><code class="language-python">records = [("Ram", "BTech AI", 91),
           ("Sita", "BE Computer", 82),
           ("Hari", "BE Biomedical", 76)]

for name, program, marks in records:
    print(f"{name:6} {program:14} {marks}")</code></pre>
<p>Output:</p>
<pre><code>Ram    BTech AI       91
Sita   BE Computer    82
Hari   BE Biomedical  76</code></pre>
<p>Filtering and totalling while traversing:</p>
<pre><code class="language-python">total = 0
for name, program, marks in records:
    total += marks
    if marks &gt;= 80:
        print(name, "got distinction")
print("Average:", total / len(records))   # Average: 83.0</code></pre>
<p>The same with a list comprehension:</p>
<pre><code class="language-python">toppers = [name for name, _, marks in records if marks &gt;= 80]
print(toppers)   # ['Ram', 'Sita']</code></pre>
<p>The underscore <code>_</code> is a convention for a value we do not need.</p>
  </div>
</div>

<div class="syllabus-section" style="margin-top: 50px;">
  <div class="topic-navigation">
    <div class="prev-topic">
      <a href="/syllabus/bt101co/tuple-indexing-slicing/">← Previous: 6.3 Indexing and Slicing</a>
    </div>
    <div class="next-topic">
      <a href="/syllabus/bt101co/zip-functions/">Next: 6.5 zip() and Inverse zip(*) Functions →</a>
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
