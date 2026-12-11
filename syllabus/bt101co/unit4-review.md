---
layout: default
title: "Unit 4 Review: Summary, Key Terms and Exam Questions"
course_code: BT101CO
permalink: /syllabus/bt101co/unit4-review/
---
{% raw %}
<div class="syllabus-header">
  <h1>Unit 4 Review: Summary, Key Terms and Exam Questions <small>(BT101CO)</small></h1>
</div>

<div class="syllabus-section">
  <h2>Unit Summary</h2>
  <div class="unit">
    <ul>
      <li><strong>Decision Making (Branching):</strong> Controls which code block runs based on boolean conditions:
        <ul>
          <li><code>if</code>: runs a block only when the condition is truthy.</li>
          <li><code>if-else</code>: chooses between two mutually exclusive paths.</li>
          <li><code>if-elif-else</code>: tests multiple conditions in order and runs only the <em>first</em> matching branch.</li>
          <li><strong>Nested <code>if</code></strong> checks dependent sub-conditions; the <strong>conditional (ternary) expression</strong> writes compact single-line choices: <code>val = a if cond else b</code>.</li>
        </ul>
      </li>
      <li><strong>Loop Control (Iteration):</strong>
        <ul>
          <li><strong><code>while</code> loop:</strong> Condition-controlled; repeats while the condition remains <code>True</code> (ideal when the number of iterations is unknown in advance, e.g., input validation or sentinel loops).</li>
          <li><strong><code>for</code> loop:</strong> Sequence/iterator-controlled; iterates over items of a sequence or <code>range(start, stop, step)</code> (where <code>stop</code> is <strong>exclusive</strong>).</li>
          <li><strong>Nested loops:</strong> A loop inside another loop — essential for multiplication tables, 2D grids, and star/number patterns.</li>
          <li><strong>Loop <code>else</code>:</strong> Runs only if the loop completes normally without hitting a <code>break</code>.</li>
        </ul>
      </li>
      <li><strong>Extra Control Statements:</strong>
        <ul>
          <li><code>break</code>: immediately exits the innermost enclosing loop.</li>
          <li><code>continue</code>: skips the rest of the current iteration and jumps to the next iteration.</li>
          <li><code>pass</code>: null (no-op) placeholder where Python syntactically requires a statement.</li>
          <li><code>assert condition, message</code>: debugging check that raises <code>AssertionError</code> if <code>condition</code> is <code>False</code>.</li>
          <li><code>return [value]</code>: immediately exits a function and sends back a value (or <code>None</code> if omitted).</li>
        </ul>
      </li>
    </ul>
  </div>
</div>

<div class="syllabus-section">
  <h2>Key Terms</h2>
  <div class="unit">
    <table class="exam-table">
      <thead><tr><th>Term</th><th>Short definition</th></tr></thead>
      <tbody>
        <tr><td><strong>Control Flow</strong></td><td>Order in which statements execute (sequential, selection/branching, iteration/looping)</td></tr>
        <tr><td><strong>Indentation</strong></td><td>Leading whitespace (standard: 4 spaces) that defines code blocks in Python</td></tr>
        <tr><td><strong><code>if-elif-else</code></strong></td><td>Multi-way decision ladder executing the first true branch</td></tr>
        <tr><td><strong>Ternary Expression</strong></td><td>Inline conditional expression: <code>x if condition else y</code></td></tr>
        <tr><td><strong><code>range(start, stop, step)</code></strong></td><td>Generates integers from <code>start</code> (default 0) up to <code>stop - 1</code> in increments of <code>step</code></td></tr>
        <tr><td><strong>Infinite Loop</strong></td><td>A loop whose exit condition never becomes <code>False</code> (e.g., forgetting to update the counter in a <code>while</code> loop)</td></tr>
        <tr><td><strong>Sentinel Value</strong></td><td>Special input value (like <code>-1</code> or <code>"quit"</code>) used to terminate a <code>while</code> loop</td></tr>
        <tr><td><strong><code>break</code></strong></td><td>Terminates the innermost loop immediately</td></tr>
        <tr><td><strong><code>continue</code></strong></td><td>Skips the remaining body of the current iteration and moves to the next iteration</td></tr>
        <tr><td><strong><code>pass</code></strong></td><td>Does nothing; acts as a syntactic placeholder for empty blocks</td></tr>
        <tr><td><strong><code>assert</code></strong></td><td>Tests an internal invariant during debugging; raises <code>AssertionError</code> if false</td></tr>
        <tr><td><strong><code>return</code></strong></td><td>Exits a function and returns control (and optionally a value) to the caller</td></tr>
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
        <tr><td><code>SyntaxError: expected ':'</code></td><td>Missing colon at the end of <code>if</code>, <code>elif</code>, <code>else</code>, <code>for</code>, or <code>while</code></td><td>Always end control headers with <code>:</code></td></tr>
        <tr><td>Off-by-one error in <code>range(1, 50)</code></td><td><code>range(1, 50)</code> stops at <code>49</code>, not <code>50</code></td><td>Write <code>range(1, 51)</code> to include 50</td></tr>
        <tr><td>Infinite loop with <code>continue</code> inside <code>while</code></td><td><code>continue</code> jumps back to the condition before incrementing the loop counter</td><td>Update the counter <em>before</em> <code>continue</code>, or use a <code>for</code> loop</td></tr>
        <tr><td>Confusing <code>continue</code> with <code>pass</code></td><td><code>continue</code> skips the rest of the loop body; <code>pass</code> does nothing and continues executing the next line</td><td>Use <code>continue</code> to skip an iteration, <code>pass</code> for empty stubs</td></tr>
        <tr><td>Using multiple <code>if</code> instead of <code>elif</code></td><td>Every independent <code>if</code> is tested, so multiple branches may execute</td><td>Use <code>if-elif-else</code> for mutually exclusive ranges (e.g., grading)</td></tr>
        <tr><td><code>SyntaxError: 'return' outside function</code></td><td>Using <code>return</code> at top level or inside a standalone loop</td><td>Use <code>return</code> only inside a <code>def</code> function; use <code>break</code> for loops</td></tr>
      </tbody>
    </table>
  </div>
</div>

<div class="syllabus-section">
  <h2>Exam-style Questions</h2>
  <div class="unit">
    <h3>Short Theoretical Questions (2–4 marks)</h3>
    <ol>
      <li>Differentiate between multiple independent <code>if</code> statements and an <code>if-elif-else</code> ladder with a short example.</li>
      <li>Compare <code>while</code> loop and <code>for</code> loop in Python. When is each preferred?</li>
      <li>Explain the three forms of <code>range()</code>: <code>range(stop)</code>, <code>range(start, stop)</code>, and <code>range(start, stop, step)</code> with examples including a negative step.</li>
      <li>Differentiate between <code>break</code> and <code>continue</code> with code snippets.</li>
      <li>Differentiate between <code>continue</code> and <code>pass</code> in Python.</li>
      <li>What is the <code>assert</code> statement? Write its syntax and an example where it raises <code>AssertionError</code>.</li>
      <li>Explain the <code>for...else</code> (or <code>while...else</code>) construct in Python. When does the <code>else</code> block execute?</li>
      <li>What is a conditional (ternary) expression in Python? Rewrite an <code>if-else</code> block that finds the maximum of two numbers as a one-line conditional expression.</li>
    </ol>

    <h3>Group B Style Questions — Theory &amp; Code (6 marks)</h3>
    <ol>
      <li>Explain <code>continue</code>, <code>pass</code>, and <code>return</code> statements and show how to use them within loops or functions. Write a Python program to display the following pyramid pattern: <span class="marks">[3+3]</span>
<pre class="pattern-output">   *
  ***
 *****
*******</pre>
      </li>
      <li>Explain the <code>if-elif-else</code> statement with syntax and a flowchart/example. Write a Python program that takes a student's percentage and prints their grade (A: &ge;80, B: 60–79, C: 45–59, D: 32–44, F: &lt;32) while validating that input is between 0 and 100. <span class="marks">[2+4]</span></li>
      <li>What is a nested loop? Write a Python program using nested loops to print all prime numbers between 1 and 100. <span class="marks">[2+4]</span></li>
      <li>Explain the <code>assert</code> statement and its role in debugging. Write a Python function <code>divide(a, b)</code> that uses <code>assert</code> to ensure <code>b != 0</code> and returns <code>a / b</code>. <span class="marks">[2+4]</span></li>
      <li>Write a Python program using a <code>while</code> loop to reverse a given integer and check whether it is a palindrome (e.g., <code>121</code> &rarr; Palindrome). <span class="marks">[6]</span></li>
      <li>Write a Python program to check whether a given integer is an Armstrong number (e.g., <code>153 = 1^3 + 5^3 + 3^3</code>). <span class="marks">[6]</span></li>
    </ol>

    <h3>Group A Style Long Questions — Comprehensive Theory &amp; Programming (12 marks)</h3>
    <ol>
      <li>Explain the working of <code>while</code> and <code>for</code> loops in Python with syntax, execution flow, and comparison. Write a Python program using a loop to calculate: <span class="marks">[6+6]</span>
        <ul>
          <li><strong>(a)</strong> The sum of all numbers from 1 to 50,</li>
          <li><strong>(b)</strong> The sum of all even numbers and odd numbers separately from 1 to <code>N</code>.</li>
        </ul>
      </li>
      <li>Explain all decision-making statements in Python (<code>if</code>, <code>if-else</code>, <code>if-elif-else</code>, nested <code>if</code>, and conditional expression). Write a menu-driven Python program for a simple calculator (Add, Subtract, Multiply, Divide, Quit) that loops until the user chooses Quit and handles division by zero cleanly. <span class="marks">[6+6]</span></li>
      <li>Explain <code>break</code>, <code>continue</code>, <code>pass</code>, <code>assert</code>, and <code>return</code> with clear examples. Write Python programs using nested loops to print both patterns below for <code>n = 5</code>: <span class="marks">[6+6]</span>
<pre class="pattern-output">Pattern A:          Pattern B:
1                   * * * * *
1 2                 * * * *
1 2 3               * * *
1 2 3 4             * *
1 2 3 4 5           *</pre>
      </li>
    </ol>

    <h3>Output Prediction &amp; Debugging Questions</h3>
    <ol>
      <li>Predict the exact output of the following code:</li>
    </ol>
<pre><code class="language-python">for i in range(1, 7):
    if i == 2:
        pass
    if i == 4:
        continue
    if i == 6:
        break
    print(i, end=" ")
else:
    print("Done")</code></pre>
    <details><summary><strong>Show answer</strong></summary>
<pre><code>1 2 3 5 </code></pre>
      <p><em>Explanation:</em> <code>pass</code> does nothing so <code>2</code> is still printed; <code>continue</code> skips printing <code>4</code>; <code>break</code> exits at <code>6</code>, which also prevents the loop's <code>else</code> block from executing.</p>
    </details>
    <ol start="2">
      <li>Find the bug in this <code>while</code> loop and fix it:</li>
    </ol>
<pre><code class="language-python">i = 0
while i &lt; 5:
    if i == 3:
        continue
    print(i)
    i += 1</code></pre>
    <details><summary><strong>Show answer</strong></summary>
<pre><code>Bug: Infinite loop when i == 3, because `continue` skips `i += 1`.

Fix: Increment `i` before `continue` (or increment at the top of the loop):
i = 0
while i &lt; 5:
    if i == 3:
        i += 1
        continue
    print(i)
    i += 1</code></pre>
    </details>
  </div>
</div>

<div class="syllabus-section">
  <h2>Practical &amp; Programming Lab Sessions</h2>
  <div class="unit">
    <h3>Level 1: Beginner (Warm-up)</h3>
    <ol>
      <li><strong>Positive, Negative, or Zero:</strong> Read an integer and print whether it is positive, negative, or zero using <code>if-elif-else</code>.</li>
      <li><strong>Multiplication Table:</strong> Read an integer <code>n</code> and print its multiplication table from <code>n × 1</code> to <code>n × 10</code> using a <code>for</code> loop.</li>
      <li><strong>Sum &amp; Factorial with Loops:</strong> Read <code>N</code> and compute both the sum of 1..N and <code>N!</code> using a <code>while</code> loop (use <code>assert N &gt;= 0</code>).</li>
      <li><strong>FizzBuzz (Classic Warm-up):</strong> Print numbers from 1 to 50, replacing multiples of 3 with <code>"Fizz"</code>, multiples of 5 with <code>"Buzz"</code>, and multiples of both with <code>"FizzBuzz"</code>.</li>
    </ol>

    <h3>Level 2: Medium (Problem Solving)</h3>
    <ol>
      <li><strong>Sentinel Sum &amp; Average:</strong> Repeatedly prompt the user for positive numbers until they enter <code>0</code>. Ignore negative numbers using <code>continue</code>, stop on <code>0</code> using <code>break</code>, and print the count, sum, and average.</li>
      <li><strong>Prime Checker &amp; Prime Range:</strong> Use a <code>for...else</code> loop to test if a number <code>n</code> is prime (checking divisors up to <code>int(n ** 0.5)</code>), then extend it with nested loops to print all primes between <code>L</code> and <code>R</code>.</li>
      <li><strong>Electricity Bill Slab Calculator:</strong> Compute a tiered utility bill (first 50 units @ Rs. 4, next 100 @ Rs. 7, next 100 @ Rs. 10, above 250 @ Rs. 12) plus a fixed Rs. 100 meter charge using <code>if-elif-else</code>.</li>
      <li><strong>Diamond &amp; Hollow Square Patterns:</strong> Read an odd integer <code>n</code> (e.g., 5) and print both a centered star diamond and an <code>n × n</code> hollow star square using nested loops.</li>
    </ol>

    <h3>Level 3: Hard (LeetCode-style Challenges)</h3>
    <ol>
      <li><strong>Palindrome Number Without Strings (LeetCode #9):</strong> Given an integer <code>x</code>, determine whether <code>x</code> is a palindrome <em>without converting it to a string</em> (e.g., <code>121</code> &rarr; <code>True</code>, <code>-121</code> &rarr; <code>False</code>, <code>10</code> &rarr; <code>False</code>).</li>
      <li><strong>Happy Number (LeetCode #202):</strong> Starting with any positive integer <code>n</code>, repeatedly replace the number by the sum of the squares of its digits. Print <code>True</code> if it reaches <code>1</code>, or <code>False</code> if it enters the cycle containing <code>4</code> (e.g., <code>19 &rarr; 82 &rarr; 68 &rarr; 100 &rarr; 1</code> &rarr; <code>True</code>).</li>
      <li><strong>Collatz Conjecture Peak &amp; Steps:</strong> Given a positive integer <code>n</code>, repeatedly apply <code>n = n // 2</code> if even, else <code>n = 3 * n + 1</code> until <code>n == 1</code>. Print the total number of steps taken and the maximum value reached along the sequence.</li>
    </ol>

    <h3>Practical Mini-Project Sets</h3>
    <ol>
      <li><strong>Mini-Project 1 — ATM Banking Simulator:</strong> Build an interactive console ATM with:
        <ul>
          <li>A preset 4-digit PIN (e.g., <code>1234</code>) and a maximum of <strong>3 login attempts</strong> before locking the card.</li>
          <li>A persistent <code>while True</code> menu: (1) Check Balance, (2) Deposit Money (reject &le; 0), (3) Withdraw Money (must be a multiple of 500 and &le; current balance), (4) View Transaction Count, and (5) Exit.</li>
        </ul>
      </li>
      <li><strong>Mini-Project 2 — High-Low Number Guessing Arcade:</strong> Pick a secret number (using <code>random.randint</code>), let the player choose Easy (1–20, 7 tries), Medium (1–100, 7 tries), or Hard (1–500, 9 tries), give "Too high / Too low / Very close!" hints, use <code>for...else</code> for loss detection, and ask if the player wants to play another round while tracking total wins.</li>
      <li><strong>Mini-Project 3 — Rock-Paper-Scissors Tournament (Best of 5):</strong> Build a player-vs-computer Rock-Paper-Scissors game with input validation (re-prompt on invalid moves using <code>continue</code>), round-by-round scoreboard, early win detection when someone reaches 3 wins (<code>break</code>), and final match statistics.</li>
    </ol>
  </div>
</div>

<div class="syllabus-section">
  <h2>Quick Revision</h2>
  <div class="unit">
    <ul>
      <li><strong>Branching:</strong> <code>if</code>, <code>if-else</code>, <code>if-elif-else</code>, nested <code>if</code>, ternary <code>a if cond else b</code>.</li>
      <li><strong>Loops:</strong> <code>while</code> (condition-driven) vs. <code>for</code> (sequence/<code>range</code>-driven); <code>range(a, b)</code> excludes <code>b</code>.</li>
      <li><strong>Control Keywords:</strong> <code>break</code> (exit loop), <code>continue</code> (next iteration), <code>pass</code> (do nothing), <code>assert</code> (debug check), <code>return</code> (exit function with value).</li>
      <li><strong>Loop <code>else</code>:</strong> Runs only if the loop finishes without executing <code>break</code>.</li>
    </ul>
  </div>
</div>

<div class="syllabus-section" style="margin-top: 50px;">
  <div class="topic-navigation">
    <div class="prev-topic">
      <a href="/syllabus/bt101co/extra-control/">← Previous: 4.3 Control Statements: continue, assert, pass, return</a>
    </div>
    <div class="next-topic">
      <a href="/syllabus/bt101co/functions-basics/">Next: 5.1 Syntax and basics of a function →</a>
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
