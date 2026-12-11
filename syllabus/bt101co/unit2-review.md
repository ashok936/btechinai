---
layout: default
title: "Unit 2 Review: Summary, Key Terms and Exam Questions"
course_code: BT101CO
permalink: /syllabus/bt101co/unit2-review/
---
{% raw %}
<div class="syllabus-header">
  <h1>Unit 2 Review: Summary, Key Terms and Exam Questions <small>(BT101CO)</small></h1>
</div>

<div class="syllabus-section">
  <h2>Unit Summary</h2>
  <div class="unit">
    <ul>
      <li><strong>Character Set:</strong> Python 3 supports full <strong>Unicode</strong>, including letters (<code>A–Z</code>, <code>a–z</code>), digits (<code>0–9</code>), special symbols (<code>+ - * / = : ( ) [ ] { }</code> etc.), and whitespace characters (space, tab, newline) that also define code blocks via indentation.</li>
      <li><strong>Core Data Types:</strong>
        <ul>
          <li><em>Numeric:</em> <code>int</code> (arbitrary precision), <code>float</code>, <code>complex</code> (e.g., <code>3+4j</code>).</li>
          <li><em>Sequence:</em> <code>str</code> (immutable), <code>list</code> (mutable), <code>tuple</code> (immutable).</li>
          <li><em>Mapping &amp; Set:</em> <code>dict</code> (mutable key-value pairs), <code>set</code> (mutable unique items), <code>frozenset</code> (immutable).</li>
          <li><em>Boolean &amp; None:</em> <code>bool</code> (<code>True</code>/<code>False</code>), <code>NoneType</code> (<code>None</code>).</li>
        </ul>
      </li>
      <li><strong>Tokens:</strong> The smallest meaningful units of a Python program — <strong>keywords</strong> (reserved words like <code>if</code>, <code>def</code>, <code>True</code>), <strong>identifiers</strong> (names), <strong>literals</strong> (fixed values), <strong>operators</strong>, and <strong>punctuators/delimiters</strong>.</li>
      <li><strong>Variables &amp; Assignment:</strong> Variables in Python are <strong>references (labels) to objects</strong> in memory, not fixed-type boxes. Python is <strong>dynamically typed</strong> (a variable can be reassigned to a different type). Supports basic (<code>x = 5</code>), chained (<code>a = b = 0</code>), multiple/tuple unpacking (<code>x, y = 10, 20</code>), swapping (<code>x, y = y, x</code>), and augmented assignment (<code>x += 1</code>).</li>
      <li><strong>Input &amp; Type Casting:</strong> <code>input(prompt)</code> reads a line from the user and <strong>always returns a <code>str</code></strong>. Convert numeric input using <code>int()</code>, <code>float()</code>, or <code>complex()</code>.</li>
      <li><strong>Output with <code>print()</code>:</strong> Displays values to standard output; supports <code>sep</code> (default <code>" "</code>) and <code>end</code> (default <code>"\n"</code>), escape sequences (<code>\n</code>, <code>\t</code>, <code>\\</code>, <code>\"</code>), and formatted output via <strong>f-strings</strong> (e.g., <code>f"{val:.2f}"</code>).</li>
      <li><strong><code>eval()</code> Function:</strong> Parses and evaluates a string as a valid Python expression (e.g., <code>eval("3 + 4 * 2")</code> &rarr; <code>11</code>). Powerful for quick math/prototyping, but poses a <strong>severe security risk</strong> (arbitrary code execution) if used on untrusted user input.</li>
    </ul>
  </div>
</div>

<div class="syllabus-section">
  <h2>Key Terms</h2>
  <div class="unit">
    <table class="exam-table">
      <thead><tr><th>Term</th><th>Short definition</th></tr></thead>
      <tbody>
        <tr><td><strong>Token</strong></td><td>Smallest individual lexical unit in a program (keyword, identifier, literal, operator, delimiter)</td></tr>
        <tr><td><strong>Keyword</strong></td><td>Reserved word with predefined meaning in Python (e.g., <code>for</code>, <code>while</code>, <code>return</code>, <code>None</code>); cannot be used as an identifier</td></tr>
        <tr><td><strong>Identifier</strong></td><td>Name given to a variable, function, class, or module; must start with a letter or <code>_</code> and is case-sensitive</td></tr>
        <tr><td><strong>Literal</strong></td><td>Raw constant value written directly in code (e.g., <code>42</code>, <code>3.14</code>, <code>"AI"</code>, <code>True</code>, <code>None</code>)</td></tr>
        <tr><td><strong>Mutable vs. Immutable</strong></td><td>Mutable objects (<code>list</code>, <code>dict</code>, <code>set</code>) can change in place; immutable objects (<code>int</code>, <code>float</code>, <code>str</code>, <code>tuple</code>) cannot</td></tr>
        <tr><td><strong>Dynamic Typing</strong></td><td>Type belongs to the object, not the variable name; checked at runtime via <code>type()</code></td></tr>
        <tr><td><strong>Type Casting</strong></td><td>Explicitly converting a value from one data type to another (e.g., <code>int("25")</code>, <code>float("3.5")</code>, <code>str(10)</code>)</td></tr>
        <tr><td><strong><code>id()</code></strong></td><td>Built-in function returning the unique memory identity of an object</td></tr>
        <tr><td><strong>f-string</strong></td><td>Formatted string literal prefixed with <code>f</code> allowing embedded expressions like <code>f"Total = {x + y:.2f}"</code></td></tr>
        <tr><td><strong>Escape Sequence</strong></td><td>Backslash-prefixed character representation such as <code>\n</code> (newline), <code>\t</code> (tab), <code>\\</code> (backslash)</td></tr>
        <tr><td><strong><code>eval()</code></strong></td><td>Built-in function that evaluates a string as a Python expression and returns its result</td></tr>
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
        <tr><td><code>input("a: ") + input("b: ")</code> gives <code>"1020"</code> instead of <code>30</code></td><td><code>input()</code> always returns a <code>str</code>, so <code>+</code> concatenates strings</td><td>Cast with <code>int(input(...))</code> or <code>float(input(...))</code></td></tr>
        <tr><td><code>ValueError: invalid literal for int() with base 10: '3.5'</code></td><td>Passing a decimal string directly to <code>int()</code></td><td>Use <code>float("3.5")</code> or <code>int(float("3.5"))</code></td></tr>
        <tr><td><code>SyntaxError</code> on <code>1st_name = "Ram"</code> or <code>class = 10</code></td><td>Identifier starts with a digit or uses a reserved keyword</td><td>Use <code>first_name</code> or <code>class_name</code></td></tr>
        <tr><td><code>TypeError: can only concatenate str (not "int") to str</code></td><td>Doing <code>"Age: " + 20</code></td><td>Use <code>f"Age: {20}"</code>, <code>print("Age:", 20)</code>, or <code>"Age: " + str(20)</code></td></tr>
        <tr><td><code>NameError</code> when using <code>eval(input())</code> with plain text like <code>hello</code></td><td><code>eval()</code> treats unquoted text as a variable name</td><td>Use <code>input()</code> for strings and explicit type casting for numbers</td></tr>
      </tbody>
    </table>
  </div>
</div>

<div class="syllabus-section">
  <h2>Exam-style Questions</h2>
  <div class="unit">
    <h3>Short Theoretical Questions (2–4 marks)</h3>
    <ol>
      <li>What is a character set in Python? List its four main categories.</li>
      <li>List the five types of tokens in Python with one example of each.</li>
      <li>State the rules for naming a valid identifier in Python. Classify the following as valid or invalid: <code>_total</code>, <code>2nd_val</code>, <code>student-id</code>, <code>for</code>, <code>TotalMarks</code>, <code>avg_2</code>.</li>
      <li>Differentiate between mutable and immutable data types in Python with two examples of each.</li>
      <li>Why is Python called a dynamically typed language? Illustrate with a short code snippet using <code>type()</code>.</li>
      <li>Explain the roles of <code>sep</code> and <code>end</code> parameters in the <code>print()</code> function with examples.</li>
      <li>What does <code>input()</code> always return? How do you read an integer and a floating-point number from the user?</li>
      <li>Why is using <code>eval(input())</code> considered a security risk in production programs?</li>
    </ol>

    <h3>Group B Style Questions — Theory &amp; Code (6 marks)</h3>
    <ol>
      <li>Explain the difference between <code>print()</code> and <code>eval()</code> functions in Python with a suitable example. <span class="marks">[2+4]</span></li>
      <li>What are tokens in Python? Explain keywords, identifiers, and literals with examples. <span class="marks">[6]</span></li>
      <li>Explain the different ways of assigning values to variables in Python (single, chained, multiple, swapping, and augmented assignment) with code examples. <span class="marks">[6]</span></li>
      <li>Explain Python's core data types (numeric, sequence, mapping, set, boolean, None) with one example for each. <span class="marks">[6]</span></li>
      <li>Explain the <code>input()</code> and <code>print()</code> functions in Python. Write a program that reads a student's name and marks in three subjects, then prints the total and percentage formatted to 2 decimal places using f-strings. <span class="marks">[2+4]</span></li>
      <li>What is type casting? Differentiate between implicit type conversion and explicit type casting with Python examples. <span class="marks">[2+4]</span></li>
    </ol>

    <h3>Group A Style Long Questions — Comprehensive Theory &amp; Programming (12 marks)</h3>
    <ol>
      <li>Explain all Python core data types and classify them as mutable or immutable. Write a Python program that creates one variable of each core type (<code>int</code>, <code>float</code>, <code>complex</code>, <code>str</code>, <code>list</code>, <code>tuple</code>, <code>dict</code>, <code>set</code>, <code>bool</code>, <code>None</code>) and prints each value alongside its <code>type()</code> and <code>id()</code>. <span class="marks">[6+6]</span></li>
      <li>Explain how variables work in Python as object references, including dynamic typing and multiple assignment. Write a Python program to: <span class="marks">[4+8]</span>
        <ul>
          <li><strong>(a)</strong> Swap two numbers entered by the user without using a third variable,</li>
          <li><strong>(b)</strong> Read three space-separated integers on a single line using <code>input().split()</code> and print their sum and average.</li>
        </ul>
      </li>
      <li>Discuss the <code>input()</code>, <code>print()</code>, and <code>eval()</code> functions in detail, including <code>sep</code>, <code>end</code>, escape sequences, f-strings, and security risks of <code>eval()</code>. Write an interactive Python program for a shop bill calculator that takes item name, quantity, and unit price, computes subtotal, 13% VAT, and grand total, and prints a neatly aligned receipt. <span class="marks">[6+6]</span></li>
    </ol>

    <h3>Output Prediction &amp; Debugging Questions</h3>
    <ol>
      <li>Predict the exact output of the following Python snippet:</li>
    </ol>
<pre><code class="language-python">a, b, c = 5, 2.5, "10"
print(type(a), type(b), type(c), sep=" | ")
print(a + int(c), end=" -> ")
print(eval("a * 2 + 3"))
a, b = b, a
print(f"a={a:.1f}, b={b}")</code></pre>
    <details><summary><strong>Show answer</strong></summary>
<pre><code>&lt;class 'int'&gt; | &lt;class 'float'&gt; | &lt;class 'str'&gt;
15 -&gt; 13
a=2.5, b=5</code></pre>
    </details>
    <ol start="2">
      <li>Spot and fix all three bugs in the following program:</li>
    </ol>
<pre><code class="language-python">1st_num = input("Enter first number: ")
2nd_num = input("Enter second number: ")
print("Sum is: " + 1st_num + 2nd_num)</code></pre>
    <details><summary><strong>Show answer</strong></summary>
<pre><code>Bugs:
1. Variable names cannot start with digits (1st_num, 2nd_num).
2. input() returns strings, so + concatenates instead of adding numerically.
3. Cannot concatenate str and int directly with + after converting to int.

Fix:
num1 = float(input("Enter first number: "))
num2 = float(input("Enter second number: "))
print(f"Sum is: {num1 + num2}")</code></pre>
    </details>
  </div>
</div>

<div class="syllabus-section">
  <h2>Practical &amp; Programming Lab Sessions</h2>
  <div class="unit">
    <h3>Level 1: Beginner (Warm-up)</h3>
    <ol>
      <li><strong>Greeting &amp; Type Echo:</strong> Ask the user for their name, age, and GPA. Cast age to <code>int</code> and GPA to <code>float</code>, then print each value along with its <code>type()</code>.</li>
      <li><strong>Temperature Converter:</strong> Read a temperature in Celsius and print Fahrenheit (<code>C * 9/5 + 32</code>) and Kelvin (<code>C + 273.15</code>) rounded to 2 decimal places using f-strings.</li>
      <li><strong>Swap Without Temp:</strong> Read two values <code>a</code> and <code>b</code>, swap them in a single Python statement (<code>a, b = b, a</code>), and print before/after values.</li>
      <li><strong>Custom <code>sep</code> and <code>end</code>:</strong> Print the date <code>15</code>, <code>08</code>, <code>2026</code> formatted as <code>15/08/2026</code> using <code>sep="/"</code> and print two separate <code>print()</code> calls on the same line using <code>end=" | "</code>.</li>
    </ol>

    <h3>Level 2: Medium (Problem Solving)</h3>
    <ol>
      <li><strong>Single-Line Multi-Input Parser:</strong> Read a student's first name, last name, roll number, and three subject marks on a single space-separated line using <code>input().split()</code>. Unpack them, compute total and percentage, and print a neatly formatted summary.</li>
      <li><strong>Circle &amp; Cylinder Geometry Tool:</strong> Read radius <code>r</code> and height <code>h</code> as floats and display diameter, circumference, base area, lateral surface area, and volume aligned in a two-column table using f-string width specifiers (e.g., <code>f"{val:&gt;10.2f}"</code>).</li>
      <li><strong>Object Identity &amp; Immutability Lab:</strong> Assign <code>x = 1000; y = x</code>, print <code>id(x)</code> and <code>id(y)</code>, then reassign <code>x = 2000</code> and print IDs again. Repeat with a list <code>L1 = [1, 2]; L2 = L1; L1.append(3)</code> and explain the observed difference.</li>
      <li><strong>Controlled <code>eval()</code> Expression Tester:</strong> Prompt the user for an arithmetic expression string (e.g., <code>(12 + 8) * 3 / 5</code>), evaluate it with <code>eval()</code>, print the expression, result, and result's data type, and include a comment explaining why <code>eval()</code> is unsafe on untrusted input.</li>
    </ol>

    <h3>Level 3: Hard (LeetCode-style Challenges)</h3>
    <ol>
      <li><strong>String-to-Number Precision Formatting:</strong> Given a floating-point string representing a price (e.g., <code>"1234567.8912"</code>) and a tax rate percentage (e.g., <code>"13.5"</code>), output the base amount, tax amount, and grand total formatted with comma thousand-separators and right-aligned to 18 characters (e.g., <code>1,401,234.56</code>) using only I/O, type casting, and f-string mini-language.</li>
      <li><strong>Complex Number Impedance Calculator:</strong> Read real and imaginary parts of two complex numbers <code>z1</code> and <code>z2</code>, construct <code>complex(r, i)</code> objects, and compute their sum, product, conjugate, and magnitude (<code>abs(z)</code>), displaying each in rectangular form <code>a + bj</code> to 3 decimal places.</li>
      <li><strong>ASCII / Unicode Character Shifter:</strong> Read a single uppercase letter (e.g., <code>"A"</code>) and an integer shift <code>k</code> (e.g., <code>3</code>). Using <code>ord()</code> and <code>chr()</code> (no loops needed), compute and print the shifted character wrapping around <code>A–Z</code> (e.g., <code>"Z"</code> shifted by <code>2</code> &rarr; <code>"B"</code>).</li>
    </ol>

    <h3>Practical Mini-Project Sets</h3>
    <ol>
      <li><strong>Mini-Project 1 — Cafe Receipt &amp; Bill Splitter:</strong> Build an interactive billing program that takes customer name, 3 ordered items (name, quantity, unit price), VAT (13%), optional service charge (10%), and number of people sharing the bill. Output a crisp, receipt-style printout with aligned columns, dashed dividers, grand total, and exact per-person share.</li>
      <li><strong>Mini-Project 2 — Multi-Unit Conversion Desk:</strong> Build a console converter that reads a single numeric value from the user and prints a formatted conversion dashboard: kilometers &harr; miles, kilograms &harr; pounds, Celsius &harr; Fahrenheit &harr; Kelvin, and NPR &harr; USD/EUR (using fixed exchange rates).</li>
      <li><strong>Mini-Project 3 — Interactive Mad Libs Story Generator:</strong> Ask the user for 8 typed inputs (names, places, adjectives, numbers, prices), cast numeric inputs to compute a fun derived stat inside the story, and print a multi-paragraph story using f-strings and escape sequences.</li>
    </ol>
  </div>
</div>

<div class="syllabus-section">
  <h2>Quick Revision</h2>
  <div class="unit">
    <ul>
      <li><strong>Tokens:</strong> Keywords, Identifiers, Literals, Operators, Punctuators.</li>
      <li><strong>Mutable:</strong> <code>list</code>, <code>dict</code>, <code>set</code> | <strong>Immutable:</strong> <code>int</code>, <code>float</code>, <code>complex</code>, <code>str</code>, <code>tuple</code>, <code>bool</code>, <code>None</code>.</li>
      <li><strong>I/O:</strong> <code>input()</code> &rarr; always <code>str</code>; cast with <code>int()</code> / <code>float()</code>; <code>print(*vals, sep=" ", end="\n")</code>; f-strings <code>f"{x:.2f}"</code>.</li>
      <li><strong><code>eval()</code>:</strong> Evaluates expression string; avoid on untrusted input.</li>
    </ul>
  </div>
</div>

<div class="syllabus-section" style="margin-top: 50px;">
  <div class="topic-navigation">
    <div class="prev-topic">
      <a href="/syllabus/bt101co/eval-function/">← Previous: 2.8 The eval() function</a>
    </div>
    <div class="next-topic">
      <a href="/syllabus/bt101co/arithmetic-operators/">Next: 3.1 Arithmetic Operators →</a>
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
