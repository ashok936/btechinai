---
layout: default
title: "6.3 Indexing and Slicing"
course_code: BT101CO
permalink: /syllabus/bt101co/tuple-indexing-slicing/
---
{% raw %}
<div class="syllabus-header">
  <h1>6.3 Indexing and Slicing <small>(BT101CO)</small></h1>
</div>

<div class="syllabus-section">
  <h2>Positive and Negative Indexes</h2>
  <div class="unit">
<p>Tuples are indexed exactly like lists and strings. Positive indexes count from <strong>0</strong> at the left. Negative indexes count from <strong>-1</strong> at the right.</p>
<pre><code class="language-python">t = ("P", "Y", "T", "H", "O", "N")</code></pre>
<table class="exam-table">
  <thead><tr><th>Item</th><th>P</th><th>Y</th><th>T</th><th>H</th><th>O</th><th>N</th></tr></thead>
  <tbody><tr><td>Positive index</td><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td></tr><tr><td>Negative index</td><td>-6</td><td>-5</td><td>-4</td><td>-3</td><td>-2</td><td>-1</td></tr></tbody>
</table>
  </div>
</div>

<div class="syllabus-section">
  <h2>Indexing</h2>
  <div class="unit">
<pre><code class="language-python">print(t[0])     # P
print(t[3])     # H
print(t[-1])    # N
print(t[-2])    # O
print(t[6])     # IndexError: tuple index out of range</code></pre>
  </div>
</div>

<div class="syllabus-section">
  <h2>Slicing</h2>
  <div class="unit">
<p>The syntax is <code>t[start:stop:step]</code>. The <code>start</code> item is included, the <code>stop</code> item is excluded, and <code>step</code> defaults to 1. A slice of a tuple is always a <strong>new tuple</strong>.</p>
<pre><code class="language-python">print(t[1:4])     # ('Y', 'T', 'H')
print(t[:3])      # ('P', 'Y', 'T')
print(t[3:])      # ('H', 'O', 'N')
print(t[::2])     # ('P', 'T', 'O')
print(t[::-1])    # ('N', 'O', 'H', 'T', 'Y', 'P')   reversed
print(t[-3:])     # ('H', 'O', 'N')   last three
print(t[10:20])   # ()   slicing never raises IndexError</code></pre>
  </div>
</div>

<div class="syllabus-section">
  <h2>Indexing Nested Tuples</h2>
  <div class="unit">
<p>Use one index per level.</p>
<pre><code class="language-python">matrix = ((1, 2, 3),
          (4, 5, 6),
          (7, 8, 9))
print(matrix[1])       # (4, 5, 6)
print(matrix[1][2])    # 6
print(matrix[-1][0])   # 7</code></pre>
<p><strong>Practice.</strong> For <code>days = ("Sun", "Mon", "Tue", "Wed", "Thu", "Fri", "Sat")</code>, write slices that give (a) the weekdays Mon to Fri, (b) the weekend days, and (c) every second day starting from Sunday.</p>
  </div>
</div>

<div class="syllabus-section" style="margin-top: 50px;">
  <div class="topic-navigation">
    <div class="prev-topic">
      <a href="/syllabus/bt101co/tuple-functions/">← Previous: 6.2 tuple() Function and Built-in Functions for Tuples</a>
    </div>
    <div class="next-topic">
      <a href="/syllabus/bt101co/sorting-traversing-tuples/">Next: 6.4 Sort Tuples, Traverse Tuples from a List →</a>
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
