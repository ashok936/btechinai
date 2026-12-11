---
layout: default
title: "Unit 5 Review: Summary, Key Terms and Exam Questions"
course_code: BT101CO
permalink: /syllabus/bt101co/unit5-review/
---
{% raw %}
<div class="syllabus-header">
  <h1>Unit 5 Review: Summary, Key Terms and Exam Questions <small>(BT101CO)</small></h1>
</div>

<div class="syllabus-section">
  <h2>Unit Summary</h2>
  <div class="unit">
    <ul>
      <li><strong>Functions Basics &amp; Purpose:</strong> A function is a reusable named block defined with <code>def name(params):</code> and invoked by calling <code>name(args)</code>. Functions promote <strong>DRY (Don't Repeat Yourself)</strong>, modularity (divide and conquer), readability, and easier testing. A function without an explicit <code>return</code> returns <code>None</code>.</li>
      <li><strong>Parameters &amp; Arguments:</strong> Parameters are variables in the function header; arguments are values passed during a call. Python supports <strong>positional</strong>, <strong>keyword</strong>, <strong>default</strong>, and <strong>variable-length</strong> arguments (<code>*args</code> collects extra positional arguments as a tuple; <code>**kwargs</code> collects extra keyword arguments as a dictionary). Python uses <strong>pass-by-object-reference</strong> (mutating a passed list affects the caller; rebinding a parameter does not).</li>
      <li><strong>Variable Scope (LEGB):</strong> Python resolves names in the order <strong>Local &rarr; Enclosing &rarr; Global &rarr; Built-in</strong>. Reading a global variable inside a function works directly, but modifying it requires the <code>global</code> keyword (and modifying an enclosing function's variable requires <code>nonlocal</code>).</li>
      <li><strong>Recursive Functions:</strong> A function that calls itself to solve smaller subproblems. Every valid recursion requires a <strong>base case</strong> (stopping condition) and a <strong>recursive case</strong> moving toward the base case on the call stack. Classic examples: factorial, Fibonacci, GCD, sum of digits, string reversal.</li>
      <li><strong>Lambda Functions:</strong> Small anonymous single-expression functions written as <code>lambda args: expression</code>. Commonly paired with <code>map()</code>, <code>filter()</code>, and <code>sorted(..., key=...)</code>.</li>
      <li><strong>Lists (Creating, Accessing, Slicing &amp; Built-ins):</strong> Lists are ordered, <strong>mutable</strong>, heterogeneous sequences created with <code>[...]</code>, <code>list()</code>, or list comprehensions. Elements are accessed via positive (<code>0</code> to <code>n-1</code>) or negative (<code>-1</code> to <code>-n</code>) indices. Slicing <code>lst[start:stop:step]</code> extracts sublists (e.g., <code>lst[::-1]</code> reverses). Built-in functions (<code>len</code>, <code>sum</code>, <code>min</code>, <code>max</code>, <code>sorted</code>) return new values, whereas mutating methods (<code>append</code>, <code>extend</code>, <code>insert</code>, <code>pop</code>, <code>remove</code>, <code>sort</code>, <code>reverse</code>) modify the list in place.</li>
    </ul>
  </div>
</div>

<div class="syllabus-section">
  <h2>Key Terms</h2>
  <div class="unit">
    <table class="exam-table">
      <thead><tr><th>Term</th><th>Short definition</th></tr></thead>
      <tbody>
        <tr><td><strong>Parameter / Argument</strong></td><td>Placeholder variable in <code>def</code> header / actual value passed when calling the function</td></tr>
        <tr><td><strong>Default Argument</strong></td><td>Parameter with a fallback value (e.g., <code>def greet(name="Guest"):</code>); must follow non-default parameters</td></tr>
        <tr><td><strong><code>*args</code> / <code>**kwargs</code></strong></td><td>Accept arbitrary numbers of positional arguments (tuple) / keyword arguments (dict)</td></tr>
        <tr><td><strong>LEGB Rule</strong></td><td>Name resolution hierarchy: Local, Enclosing, Global, Built-in</td></tr>
        <tr><td><strong><code>global</code> / <code>nonlocal</code></strong></td><td>Keywords allowing assignment to a module-level global variable or enclosing-function variable</td></tr>
        <tr><td><strong>Recursion</strong></td><td>Technique where a function calls itself until a base case terminates the call stack</td></tr>
        <tr><td><strong>Base Case</strong></td><td>Non-recursive stopping condition that prevents infinite recursion (<code>RecursionError</code>)</td></tr>
        <tr><td><strong>Lambda Function</strong></td><td>Anonymous, one-line function defined with <code>lambda params: expr</code></td></tr>
        <tr><td><strong>List Comprehension</strong></td><td>Concise expression to build a list, e.g., <code>[x*x for x in range(1, 6)]</code></td></tr>
        <tr><td><strong>Slicing</strong></td><td>Extracting a sublist using <code>lst[start:stop:step]</code> without raising <code>IndexError</code> on out-of-range bounds</td></tr>
        <tr><td><strong>In-place Method</strong></td><td>Method like <code>lst.sort()</code> or <code>lst.append(x)</code> that mutates the list and returns <code>None</code></td></tr>
        <tr><td><strong>Shallow Copy</strong></td><td><code>lst.copy()</code> or <code>lst[:]</code> creates a new outer list so modifying it does not mutate the original</td></tr>
      </tbody>
    </table>
  </div>
</div>

<div class="syllabus-section">
  <h2>Common Errors &amp; Exam Traps</h2>
  <div class="unit">
    <table class="exam-table">
      <thead><tr><th>Error / Trap</th><th>Cause</th><th>Fix</th></tr></thead>
      <tbody>
        <tr><td><code>x = lst.sort()</code> makes <code>x</code> equal to <code>None</code></td><td><code>list.sort()</code> sorts in place and returns <code>None</code></td><td>Call <code>lst.sort()</code> alone, or use <code>x = sorted(lst)</code></td></tr>
        <tr><td>Confusing <code>append()</code> and <code>extend()</code></td><td><code>a.append([4, 5])</code> adds one nested list; <code>a.extend([4, 5])</code> adds two elements</td><td>Use <code>extend()</code> to merge elements from another iterable</td></tr>
        <tr><td><code>UnboundLocalError</code> inside a function</td><td>Assigning to a global variable without declaring <code>global x</code></td><td>Add <code>global x</code> (or better: pass <code>x</code> as a parameter and return the new value)</td></tr>
        <tr><td><code>RecursionError: maximum recursion depth exceeded</code></td><td>Missing or unreachable base case in a recursive function</td><td>Ensure base case handles termination and every recursive call progresses toward it</td></tr>
        <tr><td>Aliasing bug: <code>b = a; b.append(9)</code> also changes <code>a</code></td><td><code>b = a</code> copies the reference, not the list</td><td>Use <code>b = a.copy()</code> or <code>b = a[:]</code></td></tr>
        <tr><td>Mutable default argument: <code>def f(items=[]):</code></td><td>Default list is created once at function definition and shared across calls</td><td>Use <code>def f(items=None):</code> and initialize <code>if items is None: items = []</code></td></tr>
      </tbody>
    </table>
  </div>
</div>

<div class="syllabus-section">
  <h2>Exam-style Questions</h2>
  <div class="unit">
    <h3>Short Theoretical Questions (2–4 marks)</h3>
    <ol>
      <li>Differentiate between parameters and arguments in Python functions with an example.</li>
      <li>What are the advantages of using functions in a program?</li>
      <li>Explain the difference between positional, keyword, and default arguments with examples.</li>
      <li>Explain the LEGB rule for variable scope resolution in Python.</li>
      <li>What are the two essential parts of a recursive function? Compare recursion with iteration on three points.</li>
      <li>What is a lambda function? State two limitations of lambda functions compared to <code>def</code> functions.</li>
      <li>Differentiate between <code>list.sort()</code> and <code>sorted(list)</code>, and between <code>append()</code> and <code>extend()</code>.</li>
      <li>Explain positive and negative indexing in Python lists with an example.</li>
    </ol>

    <h3>Group B Style Questions — Theory &amp; Code (6 marks)</h3>
    <ol>
      <li>What is a list and how is it created? Write a program to create the given list <code>Lst = [10, 20, 30, 40, 50]</code> and display its first four elements using slicing. <span class="marks">[3+3]</span></li>
      <li>Explain local and global variable scope in Python with an example showing the use of the <code>global</code> keyword. <span class="marks">[3+3]</span></li>
      <li>Explain <code>*args</code> and <code>**kwargs</code> in Python functions. Write a function <code>sum_all(*nums)</code> that returns the sum and average of any number of numeric arguments passed to it. <span class="marks">[3+3]</span></li>
      <li>What is a lambda function? Write a Python program using <code>lambda</code> with <code>filter()</code> and <code>map()</code> to extract all even numbers from a list and compute their squares. <span class="marks">[2+4]</span></li>
      <li>Explain list slicing syntax <code>list[start:stop:step]</code> with examples. Write a Python program to reverse a list and extract every second element using slicing. <span class="marks">[3+3]</span></li>
      <li>Write a recursive Python function to generate the <code>n</code>-th Fibonacci number and print the first <code>N</code> terms of the Fibonacci series. <span class="marks">[6]</span></li>
    </ol>

    <h3>Group A Style Long Questions — Comprehensive Theory &amp; Programming (12 marks)</h3>
    <ol>
      <li>Define a function in Python. How do you pass parameters to a function and return values from a function? Write a Python program to find the factorial of a number using recursion and trace the call stack for <code>factorial(4)</code>. <span class="marks">[2+2+8]</span></li>
      <li>Write Python code to create a list of 5 elements entered by the user and: <span class="marks">[4+4+4]</span>
        <ul>
          <li><strong>(a)</strong> Access and print the second and last elements using positive and negative indexing,</li>
          <li><strong>(b)</strong> Slice the list to get the first three elements and the reversed list,</li>
          <li><strong>(c)</strong> Use built-in functions/methods to sort the list, find its maximum, minimum, and sum, and remove duplicates while preserving order.</li>
        </ul>
      </li>
      <li>Explain all types of function arguments in Python (positional, keyword, default, <code>*args</code>, <code>**kwargs</code>) and explain variable scope (LEGB, <code>global</code>, <code>nonlocal</code>). Write a modular Python program with separate functions for inputting a list of student marks, computing average/min/max, filtering passing marks (&ge;40) using a lambda function, and displaying the summary report. <span class="marks">[6+6]</span></li>
    </ol>

    <h3>Output Prediction &amp; Debugging Questions</h3>
    <ol>
      <li>Predict the exact output of the following code:</li>
    </ol>
<pre><code class="language-python">nums = [10, 20, 30, 40, 50, 60]
print(nums[1:5:2], nums[-3:], nums[::-2])

a = [1, 2]
b = a
b.append(3)
print(a, b)

x = 10
def change():
    x = 20
    return x
print(change(), x)

res = list(map(lambda n: n * 2, filter(lambda n: n % 2 == 1, [1, 2, 3, 4, 5])))
print(res)</code></pre>
    <details><summary><strong>Show answer</strong></summary>
<pre><code>[20, 40] [40, 50, 60] [60, 40, 20]
[1, 2, 3] [1, 2, 3]
20 10
[2, 6, 10]</code></pre>
    </details>
  </div>
</div>

<div class="syllabus-section">
  <h2>Practical &amp; Programming Lab Sessions</h2>
  <div class="unit">
    <h3>Level 1: Beginner (Warm-up)</h3>
    <ol>
      <li><strong>Basic Function Toolkit:</strong> Write separate functions <code>is_even(n)</code>, <code>max_of_three(a, b, c)</code>, and <code>celsius_to_fahrenheit(c)</code> and test each with sample inputs.</li>
      <li><strong>List Slicing Warm-up:</strong> Given <code>nums = [10, 20, 30, 40, 50, 60, 70]</code>, write expressions to get: the first 3 elements, last 2 elements, every second element, and the reversed list.</li>
      <li><strong>Default &amp; Keyword Arguments:</strong> Write a function <code>power(base, exp=2)</code> that squares by default or raises <code>base</code> to <code>exp</code> when provided. Call it using both positional and keyword arguments.</li>
      <li><strong>Lambda with <code>map()</code> &amp; <code>filter()</code>:</strong> Given <code>[1, 2, 3, 4, 5, 6, 7, 8]</code>, use <code>filter()</code> + <code>lambda</code> to keep even numbers and <code>map()</code> + <code>lambda</code> to cube each of them.</li>
    </ol>

    <h3>Level 2: Medium (Problem Solving)</h3>
    <ol>
      <li><strong>Recursive Utilities Suite:</strong> Write recursive functions for: (a) factorial of <code>n</code>, (b) sum of digits of an integer, (c) GCD of two numbers using Euclid's algorithm, and (d) reversing a string.</li>
      <li><strong>Non-Mutating List Statistics:</strong> Write <code>get_mean(lst)</code>, <code>get_median(lst)</code>, and <code>second_largest(lst)</code> without modifying the caller's original list.</li>
      <li><strong>List Comprehension &amp; Nested Lists:</strong> Using list comprehensions, generate: (a) squares of odd numbers from 1 to 20, (b) numbers from 1 to 100 divisible by both 3 and 5, and (c) element-wise sum of two 2D matrices <code>A</code> and <code>B</code>.</li>
      <li><strong>Flexible <code>*args</code> &amp; <code>**kwargs</code> Logger:</strong> Write a function <code>report(title, *scores, **meta)</code> that prints the title, average/min/max of all positional scores, and every <code>key=value</code> metadata pair passed via <code>**kwargs</code>.</li>
    </ol>

    <h3>Level 3: Hard (LeetCode-style Challenges)</h3>
    <ol>
      <li><strong>Move Zeroes In-Place (LeetCode #283):</strong> Write a function <code>move_zeroes(nums)</code> that moves all <code>0</code>s to the end of a list while maintaining the relative order of non-zero elements, modifying the list <em>in place</em> (e.g., <code>[0, 1, 0, 3, 12]</code> &rarr; <code>[1, 3, 12, 0, 0]</code>).</li>
      <li><strong>Rotate List by K Steps (LeetCode #189):</strong> Write a function <code>rotate(nums, k)</code> that rotates a list to the right by <code>k</code> steps using slicing (handle <code>k &gt; len(nums)</code> with <code>k %= len(nums)</code>). Example: <code>[1, 2, 3, 4, 5, 6, 7], k=3</code> &rarr; <code>[5, 6, 7, 1, 2, 3, 4]</code>.</li>
      <li><strong>Maximum Subarray Sum — Kadane's Algorithm (LeetCode #53):</strong> Write a function <code>max_subarray(nums)</code> that returns the largest sum of any contiguous sublist (e.g., <code>[-2, 1, -3, 4, -1, 2, 1, -5, 4]</code> &rarr; <code>6</code> from <code>[4, -1, 2, 1]</code>).</li>
      <li><strong>Climbing Stairs via Recursion (LeetCode #70):</strong> You can climb 1 or 2 steps at a time. Write a recursive function <code>climb_stairs(n)</code> to count distinct ways to reach step <code>n</code>, and compare its speed with an iterative list-based version for <code>n = 35</code>.</li>
    </ol>

    <h3>Practical Mini-Project Sets</h3>
    <ol>
      <li><strong>Mini-Project 1 — Console Blackjack (21) Card Game:</strong> Build a modular card game using lists and functions:
        <ul>
          <li><code>create_deck()</code> builds a 52-card list and shuffles it with <code>random.shuffle()</code>.</li>
          <li><code>deal_card(deck)</code> pops a card; <code>hand_value(hand)</code> sums card points and automatically adjusts Aces from 11 to 1 to avoid busting.</li>
          <li>Player chooses <em>Hit</em> or <em>Stand</em>; dealer hits until reaching 17; print hands and declare Win, Bust, or Push.</li>
        </ul>
      </li>
      <li><strong>Mini-Project 2 — Student Gradebook &amp; Analytics Engine:</strong> Build a menu-driven program backed by a nested list <code>[[name, score], ...]</code> with modular functions to: add/update/delete a student, display top-3 and bottom-3 performers using <code>sorted(..., key=lambda ...)</code> and slicing, apply a +5 curve using <code>map()</code>, and filter honor-roll students (&ge; 80) using <code>filter()</code>.</li>
      <li><strong>Mini-Project 3 — CLI Task Manager with Undo Stack:</strong> Manage a to-do list using list methods (<code>append</code>, <code>insert</code>, <code>pop</code>, <code>remove</code>), supporting add task, mark complete, prioritize to top, view next 3 tasks via slicing, and an <strong>Undo</strong> feature that restores the last removed/completed task from a history list.</li>
    </ol>
  </div>
</div>

<div class="syllabus-section">
  <h2>Quick Revision</h2>
  <div class="unit">
    <ul>
      <li><strong>Functions:</strong> <code>def f(a, b=1, *args, **kwargs): return ...</code>; missing <code>return</code> &rarr; <code>None</code>.</li>
      <li><strong>Scope:</strong> LEGB (Local &rarr; Enclosing &rarr; Global &rarr; Built-in); use <code>global</code> / <code>nonlocal</code> to rebind outer names.</li>
      <li><strong>Recursion:</strong> Always needs a base case + progress toward base case.</li>
      <li><strong>Lambda:</strong> <code>lambda x: expr</code> — great with <code>map()</code>, <code>filter()</code>, <code>sorted(key=...)</code>.</li>
      <li><strong>Lists:</strong> Mutable, indexed (<code>0</code>..<code>n-1</code>, <code>-1</code>..<code>-n</code>), sliceable (<code>[start:stop:step]</code>); <code>sort()</code> mutates in place, <code>sorted()</code> returns a new list.</li>
    </ul>
  </div>
</div>

<div class="syllabus-section" style="margin-top: 50px;">
  <div class="topic-navigation">
    <div class="prev-topic">
      <a href="/syllabus/bt101co/list-functions/">← Previous: 5.10 Python in-built functions for Lists</a>
    </div>
    <div class="next-topic">
      <a href="/syllabus/bt101co/creating-tuples/">Next: 6.1 Creating Tuples →</a>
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
