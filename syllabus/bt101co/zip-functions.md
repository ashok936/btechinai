---
layout: default
title: "6.5 zip() and Inverse zip(*) Functions"
course_code: BT101CO
permalink: /syllabus/bt101co/zip-functions/
---
{% raw %}
<div class="syllabus-header">
  <h1>6.5 zip() and Inverse zip(*) Functions <small>(BT101CO)</small></h1>
</div>

<div class="syllabus-section">
  <h2>zip(): Pairing Sequences</h2>
  <div class="unit">
<p><code>zip(a, b, ...)</code> takes two or more iterables and joins their items position by position into tuples. It returns a lazy <strong>zip object</strong>, so wrap it in <code>list()</code> or <code>tuple()</code> to see the result.</p>
<pre><code class="language-python">names = ["Ram", "Sita", "Hari"]
marks = [91, 82, 76]

pairs = list(zip(names, marks))
print(pairs)   # [('Ram', 91), ('Sita', 82), ('Hari', 76)]</code></pre>
<p>Think of a zip fastener: it brings two sides together one tooth at a time.</p>
<table class="exam-table">
  <thead><tr><th>Index</th><th>names</th><th>marks</th><th>zip result</th></tr></thead>
  <tbody><tr><td>0</td><td><code>"Ram"</code></td><td><code>91</code></td><td><code>("Ram", 91)</code></td></tr><tr><td>1</td><td><code>"Sita"</code></td><td><code>82</code></td><td><code>("Sita", 82)</code></td></tr><tr><td>2</td><td><code>"Hari"</code></td><td><code>76</code></td><td><code>("Hari", 76)</code></td></tr></tbody>
</table>
  </div>
</div>

<div class="syllabus-section">
  <h2>Unequal Lengths</h2>
  <div class="unit">
<p><code>zip()</code> stops at the <strong>shortest</strong> input. Extra items are silently dropped.</p>
<pre><code class="language-python">print(list(zip([1, 2, 3, 4], "ab")))   # [(1, 'a'), (2, 'b')]</code></pre>
<p>To keep all items, use <code>itertools.zip_longest</code>, which fills the gaps.</p>
<pre><code class="language-python">from itertools import zip_longest
print(list(zip_longest([1, 2, 3], "ab", fillvalue="-")))
# [(1, 'a'), (2, 'b'), (3, '-')]</code></pre>
  </div>
</div>

<div class="syllabus-section">
  <h2>Common Uses of zip()</h2>
  <div class="unit">
<pre><code class="language-python"># 1. Loop over two lists together
for n, m in zip(names, marks):
    print(n, "scored", m)

# 2. Zip three sequences
rolls = (101, 102, 103)
print(list(zip(rolls, names, marks)))
# [(101, 'Ram', 91), (102, 'Sita', 82), (103, 'Hari', 76)]

# 3. Build a dictionary from two lists
result = dict(zip(names, marks))
print(result)   # {'Ram': 91, 'Sita': 82, 'Hari': 76}

# 4. Add two vectors element-wise
a = [1, 2, 3]
b = [10, 20, 30]
print([x + y for x, y in zip(a, b)])   # [11, 22, 33]</code></pre>
  </div>
</div>

<div class="syllabus-section">
  <h2>Inverse zip with zip(*): Unzipping</h2>
  <div class="unit">
<p>The <code>*</code> operator <strong>unpacks</strong> a list, passing each item as a separate argument. So <code>zip(*pairs)</code> is the same as <code>zip(pairs[0], pairs[1], pairs[2])</code>. This regroups the first items together, the second items together, and so on. It reverses a zip.</p>
<pre><code class="language-python">pairs = [("Ram", 91), ("Sita", 82), ("Hari", 76)]

names, marks = zip(*pairs)
print(names)   # ('Ram', 'Sita', 'Hari')
print(marks)   # (91, 82, 76)</code></pre>
<p>The results come back as <strong>tuples</strong>, even if the zipped inputs were lists.</p>
<h3>Transposing a matrix with zip(*)</h3>
<p>Rows become columns.</p>
<pre><code class="language-python">matrix = [(1, 2, 3),
          (4, 5, 6)]
transposed = list(zip(*matrix))
print(transposed)   # [(1, 4), (2, 5), (3, 6)]</code></pre>
  </div>
</div>

<div class="syllabus-section">
  <h2>Key Points</h2>
  <div class="unit">
<ul><li><code>zip()</code> pairs; <code>zip(*)</code> unpairs.</li><li><code>zip()</code> is lazy and can be used only once. Convert it to a list if you need it twice.</li><li>Output length = length of the shortest input.</li></ul>
  </div>
</div>

<div class="syllabus-section" style="margin-top: 50px;">
  <div class="topic-navigation">
    <div class="prev-topic">
      <a href="/syllabus/bt101co/sorting-traversing-tuples/">← Previous: 6.4 Sort Tuples, Traverse Tuples from a List</a>
    </div>
    <div class="next-topic">
      <a href="/syllabus/bt101co/sets/">Next: 6.6 Sets, Python Set Class, Set Operations →</a>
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
