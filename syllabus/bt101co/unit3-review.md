---
layout: default
title: "Unit 3 Review: Summary, Key Terms and Exam Questions"
course_code: BT101CO
permalink: /syllabus/bt101co/unit3-review/
---
{% raw %}
<div class="syllabus-header">
  <h1>Unit 3 Review: Summary, Key Terms and Exam Questions <small>(BT101CO)</small></h1>
</div>

<div class="syllabus-section">
  <h2>Unit Summary</h2>
  <div class="unit">
    <ul>
      <li><strong>Arithmetic Operators:</strong> <code>+</code>, <code>-</code>, <code>*</code>, true division <code>/</code> (always returns <code>float</code>), floor division <code>//</code> (rounds toward <code>-&infin;</code>), modulus <code>%</code> (remainder), and exponentiation <code>**</code>. Works on numbers, while <code>+</code> and <code>*</code> also support string/list concatenation and repetition.</li>
      <li><strong>Operator Precedence &amp; Associativity:</strong> Precedence decides which operator runs first (<code>()</code> &rarr; <code>**</code> &rarr; unary <code>+x, -x, ~x</code> &rarr; <code>*, /, //, %</code> &rarr; <code>+, -</code> &rarr; shifts <code>&lt;&lt;, &gt;&gt;</code> &rarr; bitwise <code>&amp;</code> &rarr; <code>^</code> &rarr; <code>|</code> &rarr; relational &rarr; <code>not</code> &rarr; <code>and</code> &rarr; <code>or</code>). Most operators are <strong>left-to-right associative</strong>, while <strong><code>**</code> and assignment operators are right-to-left associative</strong>.</li>
      <li><strong>Bitwise Operators:</strong> Operate on integers at the binary bit level: AND (<code>&amp;</code>), OR (<code>|</code>), XOR (<code>^</code>), NOT (<code>~</code>, using two's complement so <code>~n == -(n + 1)</code>), left shift (<code>&lt;&lt;</code>, multiplies by <code>2^k</code>), and right shift (<code>&gt;&gt;</code>, floor-divides by <code>2^k</code>).</li>
      <li><strong>Compound (Augmented) Assignment:</strong> Shorthand operators like <code>+=</code>, <code>-=</code>, <code>*=</code>, <code>/=</code>, <code>//=</code>, <code>%=</code>, <code>**=</code>, and bitwise forms (<code>&amp;=</code>, <code>|=</code>, <code>^=</code>, <code>&lt;&lt;=</code>, <code>&gt;&gt;=</code>) update a variable in place.</li>
      <li><strong>Relational &amp; Boolean (Logical) Operators:</strong> Relational operators (<code>==</code>, <code>!=</code>, <code>&lt;</code>, <code>&gt;</code>, <code>&lt;=</code>, <code>&gt;=</code>) return <code>True</code> or <code>False</code> and support Python's <strong>chained comparisons</strong> (e.g., <code>0 &lt;= marks &lt;= 100</code>). Logical operators (<code>and</code>, <code>or</code>, <code>not</code>) use <strong>truthy/falsy</strong> values and <strong>short-circuit evaluation</strong>.</li>
    </ul>
  </div>
</div>

<div class="syllabus-section">
  <h2>Key Terms</h2>
  <div class="unit">
    <table class="exam-table">
      <thead><tr><th>Term</th><th>Short definition</th></tr></thead>
      <tbody>
        <tr><td><strong>Operator / Operand</strong></td><td>Symbol that performs an operation / value(s) on which the operator acts</td></tr>
        <tr><td><strong>True Division (<code>/</code>)</strong></td><td>Divides two numbers and always returns a <code>float</code> (e.g., <code>6 / 2 == 3.0</code>)</td></tr>
        <tr><td><strong>Floor Division (<code>//</code>)</strong></td><td>Divides and rounds down toward negative infinity (e.g., <code>7 // 2 == 3</code>, <code>-7 // 2 == -4</code>)</td></tr>
        <tr><td><strong>Modulus (<code>%</code>)</strong></td><td>Returns the remainder of division; satisfies <code>a == (a // b) * b + (a % b)</code></td></tr>
        <tr><td><strong>Precedence</strong></td><td>Priority order determining which operator is evaluated first in an expression without parentheses</td></tr>
        <tr><td><strong>Associativity</strong></td><td>Evaluation direction (left-to-right or right-to-left) when operators have the same precedence</td></tr>
        <tr><td><strong>Bitwise Operator</strong></td><td>Operator acting on individual bits of integer operands (<code>&amp;</code>, <code>|</code>, <code>^</code>, <code>~</code>, <code>&lt;&lt;</code>, <code>&gt;&gt;</code>)</td></tr>
        <tr><td><strong>Two's Complement</strong></td><td>Signed binary representation where bitwise NOT gives <code>~x = -(x + 1)</code></td></tr>
        <tr><td><strong>Compound Assignment</strong></td><td>Combines an arithmetic or bitwise operator with assignment (e.g., <code>x += 5</code>)</td></tr>
        <tr><td><strong>Short-Circuit Evaluation</strong></td><td><code>and</code> stops at the first falsy operand; <code>or</code> stops at the first truthy operand</td></tr>
        <tr><td><strong>Truthy / Falsy</strong></td><td>Values treated as <code>False</code> in boolean contexts (<code>0</code>, <code>0.0</code>, <code>""</code>, <code>[]</code>, <code>{}</code>, <code>None</code>, <code>False</code>) vs. everything else (<code>True</code>)</td></tr>
        <tr><td><strong>Chained Comparison</strong></td><td>Writing <code>a &lt; b &lt; c</code>, equivalent to <code>(a &lt; b) and (b &lt; c)</code> with <code>b</code> evaluated once</td></tr>
      </tbody>
    </table>
  </div>
</div>

<div class="syllabus-section">
  <h2>Common Errors &amp; Exam Traps</h2>
  <div class="unit">
    <table class="exam-table">
      <thead><tr><th>Error / Trap</th><th>Cause</th><th>Fix / Explanation</th></tr></thead>
      <tbody>
        <tr><td><code>-3 ** 2</code> evaluates to <code>-9</code>, not <code>9</code></td><td><code>**</code> has higher precedence than unary <code>-</code>, so it parses as <code>-(3 ** 2)</code></td><td>Write <code>(-3) ** 2</code> when squaring a negative number</td></tr>
        <tr><td><code>2 ** 3 ** 2</code> evaluates to <code>512</code>, not <code>64</code></td><td><code>**</code> is right-to-left associative: <code>2 ** (3 ** 2)</code></td><td>Use parentheses <code>(2 ** 3) ** 2</code> if left-to-right is intended</td></tr>
        <tr><td><code>-7 // 2</code> gives <code>-4</code>, not <code>-3</code></td><td>Python floor division rounds toward <code>-&infin;</code>, not toward zero</td><td>Remember floor means "greatest integer &le; result"</td></tr>
        <tr><td>Confusing <code>=</code> with <code>==</code></td><td><code>=</code> is assignment; <code>==</code> tests equality</td><td>Use <code>==</code> in conditions and comparisons</td></tr>
        <tr><td>Confusing <code>&amp;</code> / <code>|</code> with <code>and</code> / <code>or</code></td><td><code>&amp;</code> and <code>|</code> are bitwise; <code>and</code> and <code>or</code> are logical</td><td>Use <code>and</code>/<code>or</code> for boolean conditions, <code>&amp;</code>/<code>|</code> for bit operations</td></tr>
        <tr><td><code>x = 5; x += 2 * 3</code> gives <code>11</code>, not <code>21</code></td><td>Right-hand side of compound assignment is evaluated completely first: <code>x = x + (2 * 3)</code></td><td>Keep in mind <code>x *= a + b</code> means <code>x = x * (a + b)</code></td></tr>
      </tbody>
    </table>
  </div>
</div>

<div class="syllabus-section">
  <h2>Exam-style Questions</h2>
  <div class="unit">
    <h3>Short Theoretical Questions (2–4 marks)</h3>
    <ol>
      <li>Differentiate between <code>/</code> (true division) and <code>//</code> (floor division) with examples including negative numbers.</li>
      <li>What is operator precedence and associativity? Give one example of a left-to-right associative operator and one right-to-left associative operator.</li>
      <li>Why does <code>~5</code> evaluate to <code>-6</code> in Python? Explain using two's complement.</li>
      <li>Differentiate between bitwise <code>&amp;</code> and logical <code>and</code> operators with an example.</li>
      <li>Explain short-circuit evaluation in Python's <code>and</code> and <code>or</code> operators with an example.</li>
      <li>What are truthy and falsy values in Python? List five falsy values.</li>
      <li>Explain chained comparisons in Python with a practical example.</li>
      <li>Show how left shift (<code>&lt;&lt;</code>) and right shift (<code>&gt;&gt;</code>) relate to multiplication and division by powers of 2.</li>
    </ol>

    <h3>Group B Style Questions — Theory &amp; Code (6 marks)</h3>
    <ol>
      <li>What are arithmetic operators in Python? Write down a Python program that allows a user to enter any two numbers and display their sum, difference, product, true division, floor division, modulus, and exponentiation. <span class="marks">[2+4]</span></li>
      <li>Explain operator precedence and associativity in Python. Evaluate the following expressions step by step: <span class="marks">[3+3]</span>
        <ul>
          <li><strong>(a)</strong> <code>10 + 3 * 2 ** 2 - 8 // 3</code></li>
          <li><strong>(b)</strong> <code>2 ** 3 ** 2 + (-3 ** 2)</code></li>
        </ul>
      </li>
      <li>Explain all six bitwise operators in Python (<code>&amp;</code>, <code>|</code>, <code>^</code>, <code>~</code>, <code>&lt;&lt;</code>, <code>&gt;&gt;</code>). Given <code>a = 12</code> and <code>b = 10</code>, compute <code>a &amp; b</code>, <code>a | b</code>, <code>a ^ b</code>, <code>~a</code>, <code>a &lt;&lt; 2</code>, and <code>b &gt;&gt; 1</code> in binary and decimal. <span class="marks">[3+3]</span></li>
      <li>What are relational and logical operators in Python? Write the truth table for <code>and</code>, <code>or</code>, and <code>not</code>, and write a Python program to check whether a given year is a leap year using relational and logical operators. <span class="marks">[3+3]</span></li>
      <li>Explain compound (augmented) assignment operators with examples. Write a Python program that starts with a bank balance entered by the user, applies a deposit (<code>+=</code>), withdrawal (<code>-=</code>), 5% interest (<code>*=</code>), and integer division into equal shares (<code>//=</code>). <span class="marks">[2+4]</span></li>
    </ol>

    <h3>Group A Style Long Questions — Comprehensive Theory &amp; Programming (12 marks)</h3>
    <ol>
      <li>Present the complete operator precedence hierarchy in Python from highest to lowest and explain associativity rules with tricky exam examples. Write a Python program that takes three coefficients <code>a</code>, <code>b</code>, <code>c</code> of a quadratic equation <code>ax^2 + bx + c = 0</code>, computes the discriminant <code>D = b**2 - 4*a*c</code>, and computes the real roots using arithmetic operators. <span class="marks">[6+6]</span></li>
      <li>Explain bitwise operators and their practical applications in computer science. Write a Python program that demonstrates three bitwise tricks without using arithmetic <code>%</code>, <code>*</code>, or a temporary variable: <span class="marks">[4+8]</span>
        <ul>
          <li><strong>(a)</strong> Checking whether an integer is even or odd using <code>&amp;</code>,</li>
          <li><strong>(b)</strong> Swapping two integers using <code>^</code> (XOR),</li>
          <li><strong>(c)</strong> Multiplying by 8 and dividing by 4 using <code>&lt;&lt;</code> and <code>&gt;&gt;</code>.</li>
        </ul>
      </li>
      <li>Compare arithmetic, relational, logical, bitwise, and compound assignment operators in Python with syntax and examples. Write a Python program that reads a student's attendance percentage, internal marks, and final marks, and uses chained comparisons and logical operators to print boolean eligibility flags for: (i) exam eligibility (attendance &ge; 75), (ii) pass status (internal &ge; 16 and final &ge; 24), and (iii) distinction (total &ge; 80). <span class="marks">[6+6]</span></li>
    </ol>

    <h3>Output Prediction &amp; Expression Tracing</h3>
    <ol>
      <li>Predict the exact output of the following Python code:</li>
    </ol>
<pre><code class="language-python">print(17 // 5, -17 // 5, 17 % 5, -17 % 5)
print(2 ** 3 ** 2, -2 ** 4, (-2) ** 4)
print(12 &amp; 10, 12 | 10, 12 ^ 10, ~12)
print(5 &lt; 10 &lt; 20, 5 &lt; 10 &gt; 15)
print(0 or "Python" and 42)
x = 4
x *= 2 + 3
print(x)</code></pre>
    <details><summary><strong>Show answer</strong></summary>
<pre><code>3 -4 2 3
512 -16 16
8 14 6 -13
True False
42
20</code></pre>
    </details>
  </div>
</div>

<div class="syllabus-section">
  <h2>Practical &amp; Programming Lab Sessions</h2>
  <div class="unit">
    <h3>Level 1: Beginner (Warm-up)</h3>
    <ol>
      <li><strong>All-in-One Arithmetic Calculator:</strong> Read two numbers and print their <code>+</code>, <code>-</code>, <code>*</code>, <code>/</code>, <code>//</code>, <code>%</code>, and <code>**</code> results.</li>
      <li><strong>Time Converter:</strong> Read total seconds (e.g., <code>3665</code>) and use <code>//</code> and <code>%</code> to print hours, minutes, and seconds (<code>1 hr 1 min 5 sec</code>).</li>
      <li><strong>Bitwise Inspector:</strong> Read two integers <code>a</code> and <code>b</code>, display their binary forms with <code>bin()</code>, and print <code>a &amp; b</code>, <code>a | b</code>, <code>a ^ b</code>, <code>~a</code>, <code>a &lt;&lt; 1</code>, and <code>b &gt;&gt; 1</code>.</li>
      <li><strong>Range &amp; Eligibility Check:</strong> Read an integer <code>score</code> and print boolean results (using chained comparisons) for whether it is valid (<code>0 &lt;= score &lt;= 100</code>) and whether it is a passing score (<code>40 &lt;= score &lt;= 100</code>).</li>
    </ol>

    <h3>Level 2: Medium (Problem Solving)</h3>
    <ol>
      <li><strong>3-Digit Number Reverser &amp; Digit Sum:</strong> Read a 3-digit integer (e.g., <code>472</code>), extract hundreds, tens, and ones using only <code>//</code> and <code>%</code>, and print the digit sum (<code>13</code>) and reversed number (<code>274</code>).</li>
      <li><strong>Compound Interest &amp; EMI Formula:</strong> Read principal <code>P</code>, annual rate <code>R</code>, compounding frequency <code>n</code>, and years <code>t</code>. Compute compound amount <code>A = P * (1 + R / (100 * n)) ** (n * t)</code> and interest earned using operator precedence carefully.</li>
      <li><strong>Bitwise Tricks Suite:</strong> Without using <code>%</code>, <code>*</code>, <code>/</code>, or a temp variable: (a) check if <code>n</code> is odd/even with <code>n &amp; 1</code>, (b) swap two integers with XOR (<code>^=</code>), and (c) multiply by 8 and floor-divide by 4 using bit shifts.</li>
      <li><strong>Short-Circuit Safety Guard:</strong> Read <code>a</code> and <code>b</code> and evaluate <code>b != 0 and (a / b) &gt; 2</code>. Verify it returns <code>False</code> without raising <code>ZeroDivisionError</code> when <code>b = 0</code>.</li>
    </ol>

    <h3>Level 3: Hard (LeetCode-style Challenges)</h3>
    <ol>
      <li><strong>Power of Two in O(1) (LeetCode #231 style):</strong> Given an integer <code>n</code>, write a single boolean expression using bitwise operators (no loops, no <code>math</code>) that evaluates to <code>True</code> if and only if <code>n</code> is a power of 2 (e.g., <code>1, 2, 4, 8, 16</code> &rarr; <code>True</code>; <code>0, -4, 6</code> &rarr; <code>False</code>). <em>Hint:</em> <code>n &gt; 0 and (n &amp; (n - 1)) == 0</code>.</li>
      <li><strong>Bit Manipulation Toolkit (Set / Clear / Toggle / Test):</strong> Given an integer <code>n</code> and a 0-based bit position <code>k</code>, compute and print: (a) whether the <code>k</code>-th bit is set, (b) <code>n</code> with bit <code>k</code> set to 1, (c) <code>n</code> with bit <code>k</code> cleared to 0, and (d) <code>n</code> with bit <code>k</code> flipped, showing binary output for each.</li>
      <li><strong>Single Unique Number via XOR (LeetCode #136 style):</strong> Given five integers where two pairs repeat and exactly one number appears once (e.g., <code>a, b, c, d, e = 7, 3, 5, 3, 7</code>), find the unique number in a single expression <code>a ^ b ^ c ^ d ^ e</code> and explain mathematically why XOR cancels duplicates.</li>
    </ol>

    <h3>Practical Mini-Project Sets</h3>
    <ol>
      <li><strong>Mini-Project 1 — ATM Cash Denomination Dispenser:</strong> Read a withdrawal amount in NPR (e.g., <code>4875</code>) and use <code>//</code> and <code>%=</code> to compute and print the exact minimum number of Rs. 1000, 500, 100, 50, 20, 10, 5, 2, and 1 notes/coins required to dispense the amount.</li>
      <li><strong>Mini-Project 2 — Unix File Permission Bitmask Simulator:</strong> Represent file permissions using 3 bits — Read (<code>4 = 0b100</code>), Write (<code>2 = 0b010</code>), Execute (<code>1 = 0b001</code>). Read an initial permission integer (<code>0–7</code>) and demonstrate checking each permission with <code>&amp;</code>, granting Write with <code>|=</code>, revoking Execute with <code>&amp;= ~1</code>, and toggling Read with <code>^= 4</code>.</li>
      <li><strong>Mini-Project 3 — University Scholarship &amp; Exam Eligibility Engine:</strong> Read attendance %, GPA, family income, and disciplinary flag (<code>0</code> or <code>1</code>). Using only relational, chained comparison, and boolean operators, output a formatted boolean eligibility report for: (a) Final Exam Eligibility, (b) Merit Scholarship, (c) Need-Based Aid, and (d) Dean's List.</li>
    </ol>
  </div>
</div>

<div class="syllabus-section">
  <h2>Quick Revision</h2>
  <div class="unit">
    <ul>
      <li><strong>Key Arithmetic Traps:</strong> <code>/</code> &rarr; always <code>float</code>; <code>//</code> &rarr; floor toward <code>-&infin;</code>; <code>**</code> &rarr; right-to-left and binds tighter than unary <code>-</code>.</li>
      <li><strong>Bitwise Formulas:</strong> <code>~x = -(x + 1)</code>; <code>x &lt;&lt; k = x * 2^k</code>; <code>x &gt;&gt; k = x // 2^k</code>; <code>x &amp; 1</code> checks odd/even.</li>
      <li><strong>Precedence Order:</strong> <code>()</code> &rarr; <code>**</code> &rarr; unary &rarr; <code>*, /, //, %</code> &rarr; <code>+, -</code> &rarr; <code>&lt;&lt;, &gt;&gt;</code> &rarr; <code>&amp;</code> &rarr; <code>^</code> &rarr; <code>|</code> &rarr; comparisons &rarr; <code>not</code> &rarr; <code>and</code> &rarr; <code>or</code>.</li>
      <li><strong>Short-Circuit:</strong> <code>and</code> returns first falsy (or last value); <code>or</code> returns first truthy (or last value).</li>
    </ul>
  </div>
</div>

<div class="syllabus-section" style="margin-top: 50px;">
  <div class="topic-navigation">
    <div class="prev-topic">
      <a href="/syllabus/bt101co/compound-assignment/">← Previous: 3.4 Compound Assignment, Boolean, and Relational Operators</a>
    </div>
    <div class="next-topic">
      <a href="/syllabus/bt101co/decision-making/">Next: 4.1 Decision Making →</a>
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
