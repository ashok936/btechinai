---
layout: default
title: "6.7 Dictionaries"
course_code: BT101CO
permalink: /syllabus/bt101co/dictionaries/
---
{% raw %}
<div class="syllabus-header">
  <h1>6.7 Dictionaries <small>(BT101CO)</small></h1>
</div>

<div class="syllabus-section">
  <h2>What is a Dictionary?</h2>
  <div class="unit">
<p>A <strong>dictionary</strong> stores data as <strong>key: value</strong> pairs. You look up a value by its key, not by a position, the way you look up a word in a real dictionary to find its meaning.</p>
<h3>Key properties</h3>
<ul><li>Keys must be unique and immutable (string, number, tuple). Values can be anything.</li><li>Dictionaries are mutable: pairs can be added, changed and removed.</li><li>Since Python 3.7, dictionaries keep insertion order.</li><li>Lookup by key is very fast, whatever the dictionary's size.</li></ul>
  </div>
</div>

<div class="syllabus-section">
  <h2>Creating Dictionaries</h2>
  <div class="unit">
<pre><code class="language-python">empty = {}                                      # or dict()
student = {"name": "Ram", "roll": 101, "program": "BTech AI"}

d1 = dict(name="Sita", roll=102)                # keyword arguments
d2 = dict([("a", 1), ("b", 2)])                 # from a list of tuples
d3 = dict(zip(["x", "y"], [10, 20]))            # from zip()
d4 = dict.fromkeys(["math", "python"], 0)       # {'math': 0, 'python': 0}
squares = {n: n * n for n in range(1, 6)}       # dict comprehension
print(squares)   # {1: 1, 2: 4, 3: 9, 4: 16, 5: 25}

bad = {[1, 2]: "x"}   # TypeError: unhashable type: 'list'</code></pre>
<p>If a key repeats while creating, the last value wins: <code>{"a": 1, "a": 2}</code> gives <code>{'a': 2}</code>.</p>
  </div>
</div>

<div class="syllabus-section">
  <h2>Accessing, Adding, Updating and Deleting</h2>
  <div class="unit">
<pre><code class="language-python">student = {"name": "Ram", "roll": 101}

print(student["name"])            # Ram
print(student["age"])             # KeyError: 'age'
print(student.get("age"))         # None   no error
print(student.get("age", 18))     # 18     default value

student["age"] = 19               # add a new pair
student["roll"] = 105             # update an existing key
del student["age"]                # delete a pair
print("name" in student)          # True   membership checks KEYS, not values
print(len(student))               # 2</code></pre>
  </div>
</div>

<div class="syllabus-section">
  <h2>Comparing Dictionaries</h2>
  <div class="unit">
<ul><li><code>==</code> is <code>True</code> when both have the same key: value pairs. Order does not matter.</li><li><code>!=</code> is the opposite.</li><li><code>&lt;</code>, <code>&gt;</code>, <code>&lt;=</code>, <code>&gt;=</code> are <strong>not supported</strong> between dictionaries; they raise <code>TypeError</code>.</li></ul>
<pre><code class="language-python">a = {"x": 1, "y": 2}
b = {"y": 2, "x": 1}
c = {"x": 1, "y": 3}
print(a == b)    # True
print(a == c)    # False
print(a != c)    # True
print(a &lt; c)     # TypeError: '&lt;' not supported between instances of 'dict' and 'dict'</code></pre>
<p>To compare parts of two dictionaries, compare their keys or items as sets:</p>
<pre><code class="language-python">print(a.keys() &amp; c.keys())       # {'x', 'y'}   common keys
print(a.items() - c.items())     # {('y', 2)}   pairs in a but not in c</code></pre>
  </div>
</div>

<div class="syllabus-section">
  <h2>Dictionary Methods</h2>
  <div class="unit">
<p>Using <code>d = {"a": 1, "b": 2}</code> for each row:</p>
<table class="exam-table">
  <thead><tr><th>Method</th><th>Purpose</th><th>Example</th><th>Result</th></tr></thead>
  <tbody><tr><td><code>d.keys()</code></td><td>View of all keys</td><td><code>list(d.keys())</code></td><td><code>['a', 'b']</code></td></tr><tr><td><code>d.values()</code></td><td>View of all values</td><td><code>list(d.values())</code></td><td><code>[1, 2]</code></td></tr><tr><td><code>d.items()</code></td><td>View of (key, value) tuples</td><td><code>list(d.items())</code></td><td><code>[('a', 1), ('b', 2)]</code></td></tr><tr><td><code>d.get(k, default)</code></td><td>Value for <code>k</code>, or default</td><td><code>d.get("z", 0)</code></td><td><code>0</code></td></tr><tr><td><code>d.update(other)</code></td><td>Add or overwrite pairs</td><td><code>d.update({"b": 9, "c": 3})</code></td><td><code>{'a': 1, 'b': 9, 'c': 3}</code></td></tr><tr><td><code>d.pop(k, default)</code></td><td>Remove <code>k</code>, return its value</td><td><code>d.pop("a")</code></td><td><code>1</code></td></tr><tr><td><code>d.popitem()</code></td><td>Remove and return the last pair</td><td><code>d.popitem()</code></td><td><code>('b', 2)</code></td></tr><tr><td><code>d.setdefault(k, v)</code></td><td>Return <code>d[k]</code>; if absent, insert <code>k: v</code> first</td><td><code>d.setdefault("c", 0)</code></td><td><code>0</code>, and <code>c</code> is added</td></tr><tr><td><code>d.copy()</code></td><td>Shallow copy</td><td><code>e = d.copy()</code></td><td>independent top-level copy</td></tr><tr><td><code>d.clear()</code></td><td>Remove everything</td><td><code>d.clear()</code></td><td><code>{}</code></td></tr><tr><td><code>dict.fromkeys(keys, v)</code></td><td>New dict, every key set to <code>v</code></td><td><code>dict.fromkeys("ab", 0)</code></td><td><code>{'a': 0, 'b': 0}</code></td></tr></tbody>
</table>
<p>The views from <code>keys()</code>, <code>values()</code> and <code>items()</code> are <strong>live</strong>: they reflect later changes to the dictionary.</p>
<p><strong>Copy versus assignment.</strong> <code>e = d</code> does not copy; both names point to the same dictionary. Use <code>d.copy()</code> for a separate one.</p>
  </div>
</div>

<div class="syllabus-section">
  <h2>Traversing Dictionaries</h2>
  <div class="unit">
<pre><code class="language-python">marks = {"Ram": 91, "Sita": 82, "Hari": 76}

for name in marks:                  # loops over keys by default
    print(name, marks[name])

for m in marks.values():            # values only
    print(m)

for name, m in marks.items():       # key and value together (preferred)
    print(f"{name}: {m}")

for name in sorted(marks):          # keys in alphabetical order
    print(name)

for name, m in sorted(marks.items(), key=lambda kv: kv[1], reverse=True):
    print(name, m)                  # highest marks first</code></pre>
<p>Do not add or remove keys while looping over a dictionary; Python raises <code>RuntimeError</code>. Loop over <code>list(marks)</code> instead if you must delete.</p>
<h3>Worked example: counting word frequency</h3>
<pre><code class="language-python">text = "python is easy and python is powerful"
count = {}
for word in text.split():
    count[word] = count.get(word, 0) + 1
print(count)
# {'python': 2, 'is': 2, 'easy': 1, 'and': 1, 'powerful': 1}</code></pre>
  </div>
</div>

<div class="syllabus-section">
  <h2>Nested Dictionaries</h2>
  <div class="unit">
<p>A value can itself be a dictionary (or a list). This models records with several fields, like rows of a database or JSON data from a web API.</p>
<pre><code class="language-python">students = {
    101: {"name": "Ram",  "program": "BTech AI",    "marks": {"python": 91, "math": 84}},
    102: {"name": "Sita", "program": "BE Computer", "marks": {"python": 82, "math": 90}},
}

print(students[101]["name"])               # Ram
print(students[102]["marks"]["math"])      # 90

students[101]["marks"]["python"] = 95      # update a nested value
students[103] = {"name": "Hari", "program": "BE Biomedical",
                 "marks": {"python": 76, "math": 70}}   # add a record</code></pre>
<p>Traversing a nested dictionary uses a loop inside a loop:</p>
<pre><code class="language-python">for roll, info in students.items():
    total = sum(info["marks"].values())
    print(f"{roll} {info['name']:5} total = {total}")
    for subject, m in info["marks"].items():
        print("   ", subject, m)</code></pre>
<p>Output:</p>
<pre><code>101 Ram   total = 179
    python 95
    math 84
102 Sita  total = 172
    python 82
    math 90
103 Hari  total = 146
    python 76
    math 70</code></pre>
<p>Safe access when a key may be missing: <code>students.get(104, {}).get("name", "Not found")</code>.</p>
  </div>
</div>

<div class="syllabus-section" style="margin-top: 50px;">
  <div class="topic-navigation">
    <div class="prev-topic">
      <a href="/syllabus/bt101co/sets/">← Previous: 6.6 Sets, Python Set Class, Set Operations</a>
    </div>
    <div class="next-topic">
      <a href="/syllabus/bt101co/unit6-review/">Next: Unit 6 Review: Summary, Key Terms and Exam Questions →</a>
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
