---
layout: default
title: 3.2 Operator Precedence and Associativity
course_code: BT101CO
permalink: /syllabus/bt101co/precedence-associativity/
---

<div class="syllabus-header">
  <h1>{{ page.title }} <small>({{ page.course_code }})</small></h1>
</div>

<div class="syllabus-section">
  <p>When multiple operators appear in a single expression, Python follows a specific order of priority to decide which calculation to perform first. This rule is similar to BODMAS or PEMDAS in mathematics.</p>
</div>

<div class="syllabus-section">
  <h2>1. Operator Precedence (The hierarchy)</h2>
  <div class="unit">
    <p>The hierarchy of operations is as follows (from highest priority to lowest):</p>
    <ol>
      <li><strong>Parentheses <code>()</code>:</strong> Highest priority. Anything inside parentheses is calculated first.</li>
      <li><strong>Exponentiation <code>**</code>:</strong> Power calculations come second.</li>
      <li><strong>Multiplication, Division, Floor Division, Modulus <code>*</code>, <code>/</code>, <code>//</code>, <code>%</code>:</strong> These are evaluated third, from left to right.</li>
      <li><strong>Addition, Subtraction <code>+</code>, <code>-</code>:</strong> These are evaluated last, from left to right.</li>
    </ol>
    
    <p><strong>Example:</strong></p>
    <pre><code class="language-python">result = 10 + 2 * 3 ** 2
# 1. Power first: 3 ** 2 = 9
# 2. Multiply second: 2 * 9 = 18
# 3. Add last: 10 + 18 = 28
print(result) # Output: 28</code></pre>
  </div>
</div>

<div class="syllabus-section">
  <h2>Full Precedence Table</h2>
  <div class="unit">
    <p>Python's complete order, highest first. Operators in the same row have equal precedence.</p>
    <table class="exam-table">
      <thead><tr><th>Level</th><th>Operators</th><th>Description</th></tr></thead>
      <tbody>
        <tr><td>1</td><td><code>( )</code></td><td>Parentheses</td></tr>
        <tr><td>2</td><td><code>**</code></td><td>Exponentiation (right to left)</td></tr>
        <tr><td>3</td><td><code>+x</code>, <code>-x</code>, <code>~x</code></td><td>Unary plus, minus, bitwise NOT</td></tr>
        <tr><td>4</td><td><code>*</code>, <code>/</code>, <code>//</code>, <code>%</code></td><td>Multiplicative</td></tr>
        <tr><td>5</td><td><code>+</code>, <code>-</code></td><td>Additive</td></tr>
        <tr><td>6</td><td><code>&lt;&lt;</code>, <code>&gt;&gt;</code></td><td>Bit shifts</td></tr>
        <tr><td>7</td><td><code>&amp;</code></td><td>Bitwise AND</td></tr>
        <tr><td>8</td><td><code>^</code></td><td>Bitwise XOR</td></tr>
        <tr><td>9</td><td><code>|</code></td><td>Bitwise OR</td></tr>
        <tr><td>10</td><td><code>==</code>, <code>!=</code>, <code>&lt;</code>, <code>&gt;</code>, <code>&lt;=</code>, <code>&gt;=</code>, <code>in</code>, <code>not in</code>, <code>is</code>, <code>is not</code></td><td>Comparisons</td></tr>
        <tr><td>11</td><td><code>not</code></td><td>Logical NOT</td></tr>
        <tr><td>12</td><td><code>and</code></td><td>Logical AND</td></tr>
        <tr><td>13</td><td><code>or</code></td><td>Logical OR</td></tr>
      </tbody>
    </table>
    <p>Memory aid: <strong>P</strong>arentheses, <strong>E</strong>xponent, <strong>U</strong>nary, <strong>M</strong>ultiply/<strong>D</strong>ivide, <strong>A</strong>dd/<strong>S</strong>ubtract, then bitwise, then comparisons, then <code>not</code>, <code>and</code>, <code>or</code>.</p>
  </div>
</div>

<div class="syllabus-section">
  <h2>2. Understanding Associativity</h2>
  <div class="unit">
    <p>What happens when two operators have the same level of priority? This is where <strong>associativity</strong> comes in. It determines whether the expression is evaluated from left to right or right to left.</p>
    
    <ul>
      <li><strong>Left-to-Right Associativity:</strong> Most operators in Python are left-associative.
        <br>Example: <code>100 / 10 * 2</code> &rarr; <code>(100 / 10) * 2</code> &rarr; <code>20.0</code>
      </li>
      <li><strong>Right-to-Left Associativity:</strong> The exponentiation operator (<code>**</code>) is right-associative.
        <br>Example: <code>2 ** 3 ** 2</code> &rarr; <code>2 ** (3 ** 2)</code> &rarr; <code>2 ** 9</code> &rarr; <code>512</code>
      </li>
    </ul>
  </div>
</div>

<div class="syllabus-section">
  <h2>3. Exam "Traps"</h2>
  <div class="unit">
    <pre><code class="language-python">print(-2 ** 2)          # -4   ** binds tighter than unary minus: -(2 ** 2)
print((-2) ** 2)        # 4
print(2 + 3 * 4 ** 2)   # 50   4**2 = 16, 3*16 = 48, 2+48 = 50
print(17 // 5 * 2)      # 6    left to right: (17 // 5) * 2 = 3 * 2
print(10 - 4 - 3)       # 3    left to right: (10 - 4) - 3
print(5 > 3 and 2 > 4)  # False  comparisons first, then and
print(not 5 == 5)       # False  == first, then not</code></pre>
    <p>When in doubt, add parentheses. They cost nothing and make the intention clear.</p>
  </div>
</div>

<div class="syllabus-section" style="margin-top: 50px;">
  <div class="topic-navigation">
    <div class="prev-topic">
      <a href="/syllabus/bt101co/arithmetic-operators/">← Previous: 3.1 Arithmetic Operators</a>
    </div>
    <div class="next-topic">
       <a href="/syllabus/bt101co/bitwise-operator/">Next: 3.3 Bitwise Operator →</a>
    </div>
  </div>
  <div style="text-align: center; margin-top: 30px;">
    <a href="/syllabus/bt101co/" class="back-link">Back to Course Syllabus</a>
  </div>
</div>

<style>
.back-link {
  font-size: 0.9rem;
  font-weight: 600;
  text-decoration: none;
  color: var(--text-muted);
  border-bottom: 1px solid var(--border-color);
  padding-bottom: 4px;
  transition: all 0.2s ease;
}
.back-link:hover {
  color: var(--text-main);
  border-color: var(--text-main);
}
.topic-navigation {
  display: flex;
  justify-content: space-between;
  border-top: 1px solid var(--border-color);
  padding-top: 25px;
}
.topic-navigation a {
  text-decoration: none;
  font-weight: 700;
  color: var(--text-main);
  font-size: 0.95rem;
}
.topic-navigation a:hover {
  color: var(--secondary);
}
pre {
  background: var(--bg-secondary);
  padding: 15px;
  border-radius: 6px;
  overflow-x: auto;
}
code {
  font-family: 'Courier New', Courier, monospace;
}
</style>
