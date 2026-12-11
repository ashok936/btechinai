---
layout: default
---

<div class="wrapper">
  <header class="hero">
    <h1>Btech in AI <span class="highlight">Curriculum</span></h1>
    <p>A comprehensive academic portal for Artificial Intelligence students at BtechInAI. Access syllabi, resources, and past examination materials.</p>
  </header>

  <div class="curriculum-container">
    <div class="semester-tabs">
      <button class="tab-btn active" onclick="openSemester(event, 'sem1')">1st Sem</button>
      <button class="tab-btn" onclick="openSemester(event, 'sem2')">2nd Sem</button>
      <button class="tab-btn" onclick="openSemester(event, 'sem3')">3rd Sem</button>
      <button class="tab-btn" onclick="openSemester(event, 'sem4')">4th Sem</button>
      <button class="tab-btn" onclick="openSemester(event, 'sem5')">5th Sem</button>
      <button class="tab-btn" onclick="openSemester(event, 'sem6')">6th Sem</button>
      <button class="tab-btn" onclick="openSemester(event, 'sem7')">7th Sem</button>
      <button class="tab-btn" onclick="openSemester(event, 'sem8')">8th Sem</button>
    </div>

    <div class="semester-panels">
      <!-- Semester 1 -->
      <div id="sem1" class="semester-panel active">
        <div class="semester-header">
          <h3>Semester I <span class="credits-badge">18 Total Credits</span></h3>
        </div>
        <div class="subject-list">
          <div class="subject-item">
            <div class="subject-info">
              <h4><a href="{{ "/syllabus/bt101co/" | relative_url }}">Introduction to Programming</a></h4>
              <span class="subject-credits">3 Credits</span>
            </div>
            <p class="subject-desc">Fundamental programming concepts and problem-solving techniques using modern programming languages.</p>
            <div class="subject-links">
              <a href="{{ "/syllabus/bt101co/" | relative_url }}">Syllabus</a>
              <a href="{{ "/syllabus/bt101co/#old-questions" | relative_url }}">Old Questions</a>
            </div>
          </div>
          <div class="subject-item">
            <div class="subject-info">
              <h4><a href="{{ "/syllabus/bt102co/" | relative_url }}">Digital Logic</a></h4>
              <span class="subject-credits">3 Credits</span>
            </div>
            <p class="subject-desc">Foundational principles of digital system design, Boolean algebra, logic gates, and sequential circuits.</p>
            <div class="subject-links">
              <a href="{{ "/syllabus/bt102co/" | relative_url }}">Syllabus</a>
              <a href="{{ "/syllabus/bt102co/#old-questions" | relative_url }}">Old Questions</a>
            </div>
          </div>
          <div class="subject-item">
            <div class="subject-info">
              <h4><a href="{{ "/syllabus/bt103hs/" | relative_url }}">Calculus</a></h4>
              <span class="subject-credits">3 Credits</span>
            </div>
            <p class="subject-desc">Comprehensive study of differential and integral calculus with applications in engineering.</p>
            <div class="subject-links">
              <a href="{{ "/syllabus/bt103hs/" | relative_url }}">Syllabus</a>
              <a href="{{ "/syllabus/bt103hs/#old-questions" | relative_url }}">Old Questions</a>
            </div>
          </div>
          <div class="subject-item">
            <div class="subject-info">
              <h4><a href="{{ "/syllabus/bt104co/" | relative_url }}">Introduction to Artificial Intelligence</a></h4>
              <span class="subject-credits">3 Credits</span>
            </div>
            <p class="subject-desc">Conceptual understanding of AI systems, agents, search strategies, and knowledge representation.</p>
            <div class="subject-links">
              <a href="{{ "/syllabus/bt104co/" | relative_url }}">Syllabus</a>
              <a href="{{ "/syllabus/bt104co/#old-questions" | relative_url }}">Old Questions</a>
            </div>
          </div>
          <div class="subject-item">
            <div class="subject-info">
              <h4><a href="{{ "/syllabus/bt105hs/" | relative_url }}">Technical Report Writing & Presentation</a></h4>
              <span class="subject-credits">3 Credits</span>
            </div>
            <p class="subject-desc">Developing linguistic competence, English language skills for technical communication, and effective presentation techniques.</p>
            <div class="subject-links">
              <a href="{{ "/syllabus/bt105hs/" | relative_url }}">Syllabus</a>
              <a href="{{ "/syllabus/bt105hs/#old-questions" | relative_url }}">Old Questions</a>
            </div>
          </div>
          <div class="subject-item">
            <div class="subject-info">
              <h4><a href="{{ "/syllabus/bt106hs/" | relative_url }}">Sociology and Professional Ethics</a></h4>
              <span class="subject-credits">3 Credits</span>
            </div>
            <p class="subject-desc">Exploration of social dynamics, cultural change, ethical issues in IT, and emotional intelligence.</p>
            <div class="subject-links">
              <a href="{{ "/syllabus/bt106hs/" | relative_url }}">Syllabus</a>
              <a href="{{ "/syllabus/bt106hs/#old-questions" | relative_url }}">Old Questions</a>
            </div>
          </div>
        </div>
      </div>

      <!-- Semester 2 -->
      <div id="sem2" class="semester-panel">
        <div class="semester-header">
          <h3>Semester II <span class="credits-badge">17 Total Credits</span></h3>
        </div>
        <div class="subject-list">
          <div class="subject-item">
            <div class="subject-info">
              <h4><a href="{{ "/syllabus/bt151co/" | relative_url }}">Object Oriented Programming</a></h4>
              <span class="subject-credits">3 Credits</span>
            </div>
            <p class="subject-desc">Classes, inheritance, exceptions, files, GUIs with Tkinter, database access and networking in Python.</p>
            <div class="subject-links">
              <a href="{{ "/syllabus/bt151co/" | relative_url }}">Syllabus</a>
              <a href="{{ "/syllabus/bt151co/#old-questions" | relative_url }}">Old Questions</a>
            </div>
          </div>
          <div class="subject-item">
            <div class="subject-info">
              <h4><a href="{{ "/syllabus/bt152co/" | relative_url }}">Artificial Intelligence and Intelligent Systems</a></h4>
              <span class="subject-credits">3 Credits</span>
            </div>
            <p class="subject-desc">Inference and reasoning, expert systems, neural networks and natural language processing.</p>
            <div class="subject-links">
              <a href="{{ "/syllabus/bt152co/" | relative_url }}">Syllabus</a>
              <a href="{{ "/syllabus/bt152co/#old-questions" | relative_url }}">Old Questions</a>
            </div>
          </div>
          <div class="subject-item">
            <div class="subject-info">
              <h4><a href="{{ "/syllabus/bt153co/" | relative_url }}">Microprocessor and Assembly Language</a></h4>
              <span class="subject-credits">3 Credits</span>
            </div>
            <p class="subject-desc">8085 and 8086 architecture, instruction sets, interfacing, interrupts and assembly programming.</p>
            <div class="subject-links">
              <a href="{{ "/syllabus/bt153co/" | relative_url }}">Syllabus</a>
              <a href="{{ "/syllabus/bt153co/#old-questions" | relative_url }}">Old Questions</a>
            </div>
          </div>
          <div class="subject-item">
            <div class="subject-info">
              <h4><a href="{{ "/syllabus/bt154co/" | relative_url }}">Probability and Statistics</a></h4>
              <span class="subject-credits">3 Credits</span>
            </div>
            <p class="subject-desc">Descriptive statistics, probability, distributions, estimation and hypothesis testing for AI.</p>
            <div class="subject-links">
              <a href="{{ "/syllabus/bt154co/" | relative_url }}">Syllabus</a>
              <a href="{{ "/syllabus/bt154co/#old-questions" | relative_url }}">Old Questions</a>
            </div>
          </div>
          <div class="subject-item">
            <div class="subject-info">
              <h4><a href="{{ "/syllabus/bt155hs/" | relative_url }}">Linear Algebra</a></h4>
              <span class="subject-credits">3 Credits</span>
            </div>
            <p class="subject-desc">Linear systems, matrices, determinants, vector spaces, eigenvalues and orthogonality.</p>
            <div class="subject-links">
              <a href="{{ "/syllabus/bt155hs/" | relative_url }}">Syllabus</a>
              <a href="{{ "/syllabus/bt155hs/#old-questions" | relative_url }}">Old Questions</a>
            </div>
          </div>
          <div class="subject-item">
            <div class="subject-info">
              <h4><a href="{{ "/syllabus/bt156co/" | relative_url }}">Project I</a></h4>
              <span class="subject-credits">2 Credits</span>
            </div>
            <p class="subject-desc">A group project (up to 3 students) building Python software or an intelligent system.</p>
            <div class="subject-links">
              <a href="{{ "/syllabus/bt156co/" | relative_url }}">Syllabus</a>
              <a href="{{ "/syllabus/bt156co/#old-questions" | relative_url }}">Old Questions</a>
            </div>
          </div>
        </div>
      </div>

      <!-- Semester 3 -->
      <div id="sem3" class="semester-panel">
        <div class="semester-header">
          <h3>Semester III <span class="credits-badge">17 Total Credits</span></h3>
        </div>
        <div class="subject-list">
          <div class="subject-item">
            <div class="subject-info">
              <h4><a href="{{ "/syllabus/bt201co/" | relative_url }}">Database Management System</a></h4>
              <span class="subject-credits">3 Credits</span>
            </div>
            <p class="subject-desc">Database design, E-R modelling, relational algebra, SQL, normalization and transactions.</p>
            <div class="subject-links">
              <a href="{{ "/syllabus/bt201co/" | relative_url }}">Syllabus</a>
              <a href="{{ "/syllabus/bt201co/#old-questions" | relative_url }}">Old Questions</a>
            </div>
          </div>
          <div class="subject-item">
            <div class="subject-info">
              <h4><a href="{{ "/syllabus/bt202co/" | relative_url }}">Data Structure and Algorithm</a></h4>
              <span class="subject-credits">3 Credits</span>
            </div>
            <p class="subject-desc">Stacks, queues, linked lists, trees, sorting, searching, hashing and graphs.</p>
            <div class="subject-links">
              <a href="{{ "/syllabus/bt202co/" | relative_url }}">Syllabus</a>
              <a href="{{ "/syllabus/bt202co/#old-questions" | relative_url }}">Old Questions</a>
            </div>
          </div>
          <div class="subject-item">
            <div class="subject-info">
              <h4><a href="{{ "/syllabus/bt203co/" | relative_url }}">Computer Organization</a></h4>
              <span class="subject-credits">3 Credits</span>
            </div>
            <p class="subject-desc">Data representation, CPU and control unit design, memory hierarchy, I/O and pipelining.</p>
            <div class="subject-links">
              <a href="{{ "/syllabus/bt203co/" | relative_url }}">Syllabus</a>
              <a href="{{ "/syllabus/bt203co/#old-questions" | relative_url }}">Old Questions</a>
            </div>
          </div>
          <div class="subject-item">
            <div class="subject-info">
              <h4><a href="{{ "/syllabus/bt204co/" | relative_url }}">Operating System</a></h4>
              <span class="subject-credits">3 Credits</span>
            </div>
            <p class="subject-desc">Processes, scheduling, memory management, file systems, I/O and deadlocks.</p>
            <div class="subject-links">
              <a href="{{ "/syllabus/bt204co/" | relative_url }}">Syllabus</a>
              <a href="{{ "/syllabus/bt204co/#old-questions" | relative_url }}">Old Questions</a>
            </div>
          </div>
          <div class="subject-item">
            <div class="subject-info">
              <h4><a href="{{ "/syllabus/bt205hs/" | relative_url }}">Differential Equations</a></h4>
              <span class="subject-credits">3 Credits</span>
            </div>
            <p class="subject-desc">First and second order ODEs, their applications, PDEs and series solutions.</p>
            <div class="subject-links">
              <a href="{{ "/syllabus/bt205hs/" | relative_url }}">Syllabus</a>
              <a href="{{ "/syllabus/bt205hs/#old-questions" | relative_url }}">Old Questions</a>
            </div>
          </div>
          <div class="subject-item">
            <div class="subject-info">
              <h4><a href="{{ "/syllabus/bt206co/" | relative_url }}">Project II</a></h4>
              <span class="subject-credits">2 Credits</span>
            </div>
            <p class="subject-desc">A group project (up to 3 students) building a database-backed Python application.</p>
            <div class="subject-links">
              <a href="{{ "/syllabus/bt206co/" | relative_url }}">Syllabus</a>
              <a href="{{ "/syllabus/bt206co/#old-questions" | relative_url }}">Old Questions</a>
            </div>
          </div>
        </div>
      </div>

      <!-- Placeholders for Sem 4-8 -->
      {% for i in (4..8) %}
        <div id="sem{{i}}" class="semester-panel">
          <div class="semester-header">
            <h3>Semester {{ i }} <span class="credits-badge">TBD</span></h3>
          </div>
          <p>Curriculum data for Semester {{ i }} will be updated soon.</p>
        </div>
      {% endfor %}
    </div>
  </div>

  <script>
    function openSemester(evt, semId) {
      if (!evt || !semId) return;
      var i, panels, tablinks;
      panels = document.getElementsByClassName("semester-panel");
      for (i = 0; i < panels.length; i++) {
        panels[i].className = panels[i].className.replace(" active", "");
      }
      tablinks = document.getElementsByClassName("tab-btn");
      for (i = 0; i < tablinks.length; i++) {
        tablinks[i].className = tablinks[i].className.replace(" active", "");
      }
      var targetPanel = document.getElementById(semId);
      if (targetPanel) targetPanel.className += " active";
      if (evt.currentTarget) evt.currentTarget.className += " active";
    }
  </script>
</div>
