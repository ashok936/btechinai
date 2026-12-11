---
layout: default
title: "Unit 7 Review: Summary, Key Terms and Exam Questions"
course_code: BT101CO
permalink: /syllabus/bt101co/unit7-review/
---
{% raw %}
<div class="syllabus-header">
  <h1>Unit 7 Review: Summary, Key Terms and Exam Questions <small>(BT101CO)</small></h1>
</div>

<div class="syllabus-section">
  <h2>Unit Summary</h2>
  <div class="unit">
    <ul>
      <li><strong>Opening, Writing Text &amp; Closing Files:</strong> Files provide persistent storage on disk. Use <code>open(filename, mode)</code> where common modes are <code>"r"</code> (read, default), <code>"w"</code> (write — creates or truncates/overwrites), <code>"a"</code> (append), <code>"x"</code> (exclusive create), plus <code>"+"</code> for read/write (<code>"r+"</code>, <code>"w+"</code>, <code>"a+"</code>) and <code>"b"</code>/<code>"t"</code> for binary/text. Write text using <code>f.write(str)</code> or <code>f.writelines(list_of_strs)</code>. Always close files via <code>f.close()</code> or — best practice — the <strong><code>with open(...) as f:</code></strong> context manager, which closes the file automatically even if an error occurs.</li>
      <li><strong>Writing Numbers to a File:</strong> Text files only store strings, so numeric values (<code>int</code>, <code>float</code>) must be converted using <code>str(n)</code> or f-strings (e.g., <code>f.write(f"{num}\n")</code>) with explicit delimiters (newlines, spaces, or commas).</li>
      <li><strong>Reading Numbers from a File:</strong> Read file contents with <code>f.read()</code> (entire string), <code>f.readline()</code> (one line), <code>f.readlines()</code> (list of lines), or by iterating <code>for line in f:</code>. Strip whitespace/newlines and split tokens, then convert strings back to numbers with <code>int()</code> or <code>float()</code> before performing calculations.</li>
      <li><strong>Appending Data:</strong> Opening a file in <code>"a"</code> (or <code>"a+"</code>) mode creates the file if it does not exist and positions the write pointer at the end without erasing existing content — unlike <code>"w"</code>, which wipes the file clean.</li>
      <li><strong>Random Access with <code>seek()</code> and <code>tell()</code>:</strong> <code>f.tell()</code> returns the current byte offset of the file pointer. <code>f.seek(offset, whence)</code> moves the pointer to a new position, where <code>whence</code> is <code>0</code> (start of file, default), <code>1</code> (current position), or <code>2</code> (end of file). In text mode, non-zero offsets are only supported from the start (<code>whence=0</code>); relative/end-relative non-zero seeks require binary mode (<code>"rb"</code>).</li>
    </ul>
  </div>
</div>

<div class="syllabus-section">
  <h2>Key Terms</h2>
  <div class="unit">
    <table class="exam-table">
      <thead><tr><th>Term</th><th>Short definition</th></tr></thead>
      <tbody>
        <tr><td><strong>File Object / Handle</strong></td><td>Object returned by <code>open()</code> representing an open connection to a file on disk</td></tr>
        <tr><td><strong>File Mode</strong></td><td>String specifying how a file is opened: <code>"r"</code>, <code>"w"</code>, <code>"a"</code>, <code>"x"</code>, <code>"r+"</code>, <code>"w+"</code>, <code>"a+"</code>, <code>"rb"</code>, <code>"wb"</code></td></tr>
        <tr><td><strong>Context Manager (<code>with</code>)</strong></td><td><code>with open(...) as f:</code> block that guarantees <code>f.close()</code> is called automatically upon exit</td></tr>
        <tr><td><strong><code>write()</code> / <code>writelines()</code></strong></td><td>Writes a single string / writes an iterable of strings to a file (neither adds <code>\n</code> automatically)</td></tr>
        <tr><td><strong><code>read()</code> / <code>readline()</code> / <code>readlines()</code></strong></td><td>Reads entire file (or <code>n</code> chars) / reads one line / reads all remaining lines into a list</td></tr>
        <tr><td><strong>Truncation</strong></td><td>Erasing existing file contents to 0 bytes upon opening in <code>"w"</code> or <code>"w+"</code> mode</td></tr>
        <tr><td><strong>Appending (<code>"a"</code>)</strong></td><td>Adding new data to the end of an existing file without deleting prior data</td></tr>
        <tr><td><strong>File Pointer (Cursor)</strong></td><td>Internal marker tracking the current read/write position in an open file</td></tr>
        <tr><td><strong><code>tell()</code></strong></td><td>Returns the current position (byte offset) of the file pointer</td></tr>
        <tr><td><strong><code>seek(offset, whence)</code></strong></td><td>Moves the file pointer to a specified offset relative to start (<code>0</code>), current (<code>1</code>), or end (<code>2</code>)</td></tr>
        <tr><td><strong>EOF (End of File)</strong></td><td>Condition reached when no more data remains; <code>read()</code> and <code>readline()</code> return <code>""</code> at EOF</td></tr>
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
        <tr><td><code>TypeError: write() argument must be str, not int</code></td><td>Calling <code>f.write(42)</code> directly on a text file</td><td>Convert first: <code>f.write(str(42) + "\n")</code> or <code>f.write(f"{42}\n")</code></td></tr>
        <tr><td><code>FileNotFoundError</code></td><td>Opening a non-existent file in <code>"r"</code> or <code>"r+"</code> mode</td><td>Verify the path/filename, or handle with <code>try/except</code></td></tr>
        <tr><td>Accidental data loss with <code>"w"</code></td><td>Opening an existing file in <code>"w"</code> mode truncates it immediately</td><td>Use <code>"a"</code> to append or <code>"r+"</code> to read/update without wiping</td></tr>
        <tr><td>Numbers concatenated on one line (<code>102030</code>)</td><td><code>write()</code> does not add newlines or spaces automatically</td><td>Include <code>"\n"</code> or <code>" "</code> after each number</td></tr>
        <tr><td>Second <code>f.read()</code> returns <code>""</code></td><td>File pointer is already at EOF after the first read</td><td>Call <code>f.seek(0)</code> to rewind to the start before reading again</td></tr>
        <tr><td><code>io.UnsupportedOperation: can't do nonzero cur-relative seeks</code></td><td>Calling <code>f.seek(-5, 1)</code> or <code>f.seek(-5, 2)</code> in text mode</td><td>Open the file in binary mode (<code>"rb"</code>) for non-zero relative/end seeks</td></tr>
        <tr><td><code>ValueError: I/O operation on closed file</code></td><td>Reading or writing after <code>f.close()</code> or outside the <code>with</code> block</td><td>Perform all file operations inside the <code>with</code> block</td></tr>
      </tbody>
    </table>
  </div>
</div>

<div class="syllabus-section">
  <h2>Exam-style Questions</h2>
  <div class="unit">
    <h3>Short Theoretical Questions (2–4 marks)</h3>
    <ol>
      <li>What is the difference between text files and binary files? Give two examples of each.</li>
      <li>Differentiate between <code>"w"</code>, <code>"a"</code>, and <code>"r+"</code> file opening modes in Python.</li>
      <li>Why is the <code>with open(...) as f:</code> syntax preferred over manually calling <code>f.open()</code> and <code>f.close()</code>?</li>
      <li>Differentiate between <code>read()</code>, <code>readline()</code>, and <code>readlines()</code> with short examples.</li>
      <li>Why can't you pass an integer directly to <code>f.write()</code> in text mode? How do you write and read back numbers?</li>
      <li>Explain the roles of <code>seek()</code> and <code>tell()</code> functions in file handling. What do <code>whence = 0, 1, 2</code> mean?</li>
      <li>What happens when you call <code>f.read()</code> twice on the same file object without calling <code>seek(0)</code>?</li>
      <li>Explain the difference between <code>write()</code> and <code>writelines()</code>.</li>
    </ol>

    <h3>Group B Style Questions — Theory &amp; Code (6 marks)</h3>
    <ol>
      <li>Explain how to open, write text to, and close a file in Python. Write a Python program that takes 5 lines of text from the user, writes them to <code>notes.txt</code>, and then reads and displays the file contents. <span class="marks">[2+4]</span></li>
      <li>Explain how to write numbers to a file and read them back in Python. Write a program that writes the numbers 1 to 20 into <code>numbers.txt</code> (one per line), then reads them back and prints their sum and average. <span class="marks">[2+4]</span></li>
      <li>Differentiate between writing (<code>"w"</code>) and appending (<code>"a"</code>) modes in Python. Write a program that appends a new student record (<code>name, roll, marks</code>) to an existing file <code>students.txt</code> without erasing previous entries. <span class="marks">[2+4]</span></li>
      <li>Explain the <code>seek()</code> and <code>tell()</code> functions in Python with syntax and examples. Write a short program demonstrating how to read the first 10 bytes of a file, print the cursor position, rewind to the start using <code>seek(0)</code>, and read again. <span class="marks">[3+3]</span></li>
      <li>Write a Python program to read a text file <code>story.txt</code> and count the total number of lines, words, and characters in it. <span class="marks">[6]</span></li>
    </ol>

    <h3>Group A Style Long Questions — Comprehensive Theory &amp; Programming (12 marks)</h3>
    <ol>
      <li>Explain all file opening modes in Python (<code>r</code>, <code>w</code>, <code>a</code>, <code>x</code>, <code>r+</code>, <code>w+</code>, <code>a+</code>, binary vs. text) and the importance of closing files with context managers. Write a complete Python program that: <span class="marks">[4+8]</span>
        <ul>
          <li><strong>(a)</strong> Reads <code>N</code> integers from the user and writes them to <code>all_nums.txt</code>,</li>
          <li><strong>(b)</strong> Reads <code>all_nums.txt</code> and separates even numbers into <code>even.txt</code> and odd numbers into <code>odd.txt</code>,</li>
          <li><strong>(c)</strong> Displays the count and sum of numbers in each output file.</li>
        </ul>
      </li>
      <li>Explain reading, writing, appending, and random file access (<code>seek()</code> and <code>tell()</code>) in Python. Write a menu-driven Python program to manage a text-based student marks file (<code>marks.txt</code>) supporting: (1) Add/append a student record, (2) Display all records, (3) Compute class average and highest score by reading numbers from the file, and (4) Exit. <span class="marks">[4+8]</span></li>
      <li>Compare <code>read()</code>, <code>readline()</code>, <code>readlines()</code>, and line-by-line iteration in terms of return type and memory efficiency for large files. Write a Python program that copies a source file to a destination file while stripping blank lines and prefixing each non-empty line with its line number. <span class="marks">[6+6]</span></li>
    </ol>

    <h3>Output Prediction &amp; Debugging Questions</h3>
    <ol>
      <li>Predict the exact output of the following code:</li>
    </ol>
<pre><code class="language-python">with open("demo.txt", "w") as f:
    f.write("Python\nProgramming")

with open("demo.txt", "r") as f:
    print(f.read(6))
    print("Pos:", f.tell())
    f.seek(0)
    print(f.readline().strip())</code></pre>
    <details><summary><strong>Show answer</strong></summary>
<pre><code>Python
Pos: 6
Python</code></pre>
    </details>
    <ol start="2">
      <li>Spot and fix both bugs in the following program:</li>
    </ol>
<pre><code class="language-python">f = open("scores.txt", "w")
for n in [10, 20, 30]:
    f.write(n)
f.close()

f = open("scores.txt", "r")
total = sum(f.readlines())
print(total)</code></pre>
    <details><summary><strong>Show answer</strong></summary>
<pre><code>Bugs:
1. f.write(n) raises TypeError because n is an int, not a str (and needs "\n" between numbers).
2. sum(f.readlines()) fails because readlines() returns a list of strings, not integers (and the file should be closed with `with`).

Fix:
with open("scores.txt", "w") as f:
    for n in [10, 20, 30]:
        f.write(f"{n}\n")

with open("scores.txt", "r") as f:
    total = sum(int(line.strip()) for line in f if line.strip())
print(total)  # 60</code></pre>
    </details>
  </div>
</div>

<div class="syllabus-section">
  <h2>Practical &amp; Programming Lab Sessions</h2>
  <div class="unit">
    <h3>Level 1: Beginner (Warm-up)</h3>
    <ol>
      <li><strong>Write &amp; Read Text File:</strong> Prompt the user for 3 lines of text, save them to <code>notes.txt</code> using <code>with open(..., "w")</code>, then reopen in <code>"r"</code> mode and print the contents.</li>
      <li><strong>Write &amp; Sum Numbers:</strong> Write the integers 1 to 20 into <code>nums.txt</code> (one per line), then read them back, convert each line with <code>int()</code>, and print their sum and average.</li>
      <li><strong>Append Without Overwriting:</strong> Open <code>log.txt</code> in <code>"a"</code> mode, append a new user-entered message on each run, and print all accumulated lines.</li>
      <li><strong><code>seek()</code> &amp; <code>tell()</code> Warm-up:</strong> Read the first 5 characters of a file, print <code>f.tell()</code>, rewind to the start with <code>f.seek(0)</code>, and read the entire first line.</li>
    </ol>

    <h3>Level 2: Medium (Problem Solving)</h3>
    <ol>
      <li><strong>File Statistics Counter (<code>wc</code> Clone):</strong> Read any text file and print its total lines, total words, total characters, and the longest line.</li>
      <li><strong>Even/Odd Number Splitter:</strong> Read space- or newline-separated integers from <code>input_nums.txt</code>, write even numbers to <code>even.txt</code> and odd numbers to <code>odd.txt</code>, and report summary counts.</li>
      <li><strong>Case-Insensitive Keyword Search (<code>grep</code> Clone):</strong> Prompt for a filename and search term, scan line by line, and print every matching line number and text.</li>
      <li><strong>Binary Random-Access Explorer:</strong> Write <code>"ABCDEFGHIJKLMNOPQRSTUVWXYZ"</code> to <code>alpha.txt</code>, open in <code>"rb"</code> mode, and use <code>seek(5, 0)</code>, <code>seek(4, 1)</code>, and <code>seek(-5, 2)</code> to jump around the file, printing <code>tell()</code> and the byte read at each step.</li>
    </ol>

    <h3>Level 3: Hard (LeetCode / Systems-style Challenges)</h3>
    <ol>
      <li><strong>Top-N Word Frequency Analyzer on Large File:</strong> Stream a large text file line by line (without calling <code>read()</code> on the whole file), strip punctuation, count word frequencies in a dictionary, and write the top 10 most frequent words with counts to <code>word_report.txt</code>.</li>
      <li><strong>In-Place Fixed-Width Record Updater with <code>r+</code> &amp; <code>seek()</code>:</strong> Store 5 student records in <code>records.txt</code> where every line has an exact fixed width of 20 bytes (e.g., <code>101,Ram       ,085\n</code>). Write a function <code>update_marks(record_index, new_marks)</code> that calculates the exact byte offset (<code>record_index * 20</code>), jumps directly using <code>seek()</code> in <code>"r+"</code> mode, and overwrites only that record's marks without rewriting the whole file.</li>
      <li><strong>Merge Two Sorted Number Files (External Merge Step):</strong> Given two files <code>sorted1.txt</code> and <code>sorted2.txt</code> (each containing sorted integers, one per line), merge them into <code>merged_sorted.txt</code> by reading only one line at a time from each file (two-pointer merge, O(1) extra memory).</li>
    </ol>

    <h3>Practical Mini-Project Sets</h3>
    <ol>
      <li><strong>Mini-Project 1 — Persistent ATM &amp; Bank Ledger System:</strong> Upgrade the Unit 4 ATM simulator so data survives restarts:
        <ul>
          <li>Store account balances in <code>accounts.txt</code> (<code>pin,name,balance</code>) and load them on startup.</li>
          <li>After every deposit or withdrawal, update <code>accounts.txt</code> (<code>"w"</code>) and append a receipt line to <code>transactions.txt</code> (<code>"a"</code>).</li>
          <li>Add a "Mini Statement" option that reads and displays the last 5 transactions from <code>transactions.txt</code>.</li>
        </ul>
      </li>
      <li><strong>Mini-Project 2 — Personal Expense Tracker &amp; Budget Report:</strong> Append daily expenses (<code>date,category,amount,note</code>) to <code>expenses.txt</code>. Provide menu options to view all entries, compute total spending and per-category breakdown by parsing numeric amounts, flag expenses over a budget threshold, and export a formatted summary to <code>monthly_report.txt</code>.</li>
      <li><strong>Mini-Project 3 — File-Backed Quiz Game with Persistent Leaderboard:</strong> Load multiple-choice questions from <code>questions.txt</code>, run an interactive quiz, append the player's <code>name,score</code> to <code>leaderboard.txt</code>, and read back all scores to display the Top 5 all-time leaderboard.</li>
    </ol>
  </div>
</div>

<div class="syllabus-section">
  <h2>Quick Revision</h2>
  <div class="unit">
    <ul>
      <li><strong>Safe File Handling:</strong> Always use <code>with open("file.txt", mode) as f:</code>.</li>
      <li><strong>Modes:</strong> <code>"r"</code> read, <code>"w"</code> write/overwrite, <code>"a"</code> append, <code>"r+"</code>/<code>"w+"</code>/<code>"a+"</code> read+write, <code>"b"</code> binary.</li>
      <li><strong>Numbers in Text Files:</strong> Convert to <code>str</code> with delimiter when writing; parse back with <code>int()</code>/<code>float()</code> when reading.</li>
      <li><strong>Pointer Control:</strong> <code>f.tell()</code> gets current offset; <code>f.seek(offset, whence)</code> moves pointer (<code>0</code>=start, <code>1</code>=current, <code>2</code>=end).</li>
    </ul>
  </div>
</div>

<div class="syllabus-section" style="margin-top: 50px;">
  <div class="topic-navigation">
    <div class="prev-topic">
      <a href="/syllabus/bt101co/unit6-review/">← Previous: Unit 6 Review: Summary, Key Terms and Exam Questions</a>
    </div>
    <div class="next-topic">
      <a href="/syllabus/bt101co/">Next: Back to Syllabus →</a>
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
