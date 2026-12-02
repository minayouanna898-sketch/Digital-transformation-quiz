<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#101827">
<title>Digital Transformation | Interactive Test Bank</title>
<style>
:root{
  --bg:#0b1120;--panel:#141e30;--panel2:#1a2740;--border:#293852;
  --text:#edf3ff;--muted:#91a2bd;--blue:#65a9ff;--purple:#a78bfa;
  --green:#36d399;--red:#fb7185;--yellow:#fbbf24;
  --radius:17px;
}
*{box-sizing:border-box}
body{
  margin:0;background:var(--bg);color:var(--text);
  font-family:Inter,system-ui,-apple-system,"Segoe UI",sans-serif;
  line-height:1.55;min-height:100vh;
}
button,select{font:inherit}
button{cursor:pointer}
.app{max-width:1200px;margin:auto;padding:22px}
header{
 display:flex;align-items:center;justify-content:space-between;
 gap:15px;padding:12px 0 24px;border-bottom:1px solid var(--border);
}
.brand{display:flex;align-items:center;gap:12px}
.logo{
 width:46px;height:46px;border-radius:14px;
 display:grid;place-items:center;background:linear-gradient(135deg,#397ee8,#9566eb);
 font-size:23px;font-weight:900;
}
.brand h1{font-size:19px;margin:0}
.brand p{font-size:12px;color:var(--muted);margin:3px 0}
.header-right{display:flex;gap:10px;flex-wrap:wrap}
.pill{
 background:var(--panel);border:1px solid var(--border);
 border-radius:30px;padding:8px 13px;font-size:13px;
}
.tabs{
 display:flex;gap:8px;overflow-x:auto;padding:20px 0;
}
.tab{
 background:transparent;color:var(--muted);border:1px solid var(--border);
 padding:10px 16px;border-radius:10px;white-space:nowrap;
}
.tab.active{background:#233d67;border-color:#528cdb;color:white}
.view{display:none}
.view.active{display:block}
h2{font-size:25px;margin:5px 0 6px}
h3{margin:0 0 12px}
.subtitle{color:var(--muted);margin:0 0 23px;font-size:14px}
.grid{
 display:grid;grid-template-columns:repeat(4,minmax(0,1fr));gap:13px;
}
.card{
 background:var(--panel);border:1px solid var(--border);
 border-radius:var(--radius);padding:19px;
}
.stat-number{font-size:29px;font-weight:800;margin:5px 0}
.stat-label{color:var(--muted);font-size:13px}
.stat-icon{font-size:23px}
.section-title{margin:27px 0 13px;font-size:18px}
.progress-track{
 height:9px;background:#29364c;border-radius:20px;overflow:hidden;margin-top:10px;
}
.progress-fill{
 height:100%;width:0%;background:linear-gradient(90deg,#4c9aff,#a78bfa);
 border-radius:20px;transition:width .3s;
}
.lecture-grid{
 display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:13px;
}
.lecture-card{display:flex;flex-direction:column;gap:10px}
.lecture-card .tag{font-size:11px;color:var(--blue);font-weight:800;letter-spacing:1px}
.lecture-card h3{font-size:16px;margin:0}
.lecture-card p{color:var(--muted);font-size:13px;margin:0;flex:1}
.small-progress{font-size:12px;color:var(--muted)}
.btn{
 border:0;border-radius:10px;padding:11px 17px;font-weight:700;
 background:var(--blue);color:#081425;
 transition:.2s;
}
.btn:hover{filter:brightness(1.12);transform:translateY(-1px)}
.btn.secondary{background:var(--panel2);color:var(--text);border:1px solid var(--border)}
.btn.danger{background:#572536;color:#ffdce2}
.btn.success{background:#14543e;color:#c5ffe8}
.btn:disabled{opacity:.4;cursor:not-allowed;transform:none}
.controls{
 display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:13px;
 margin:20px 0;
}
.field label{display:block;font-size:12px;color:var(--muted);margin-bottom:7px}
select{
 width:100%;padding:12px;background:var(--panel2);color:var(--text);
 border:1px solid var(--border);border-radius:10px;outline:none;
}
.switch-row{
 display:flex;align-items:center;justify-content:space-between;
 gap:12px;padding:15px;background:var(--panel);border:1px solid var(--border);
 border-radius:12px;margin:15px 0;
}
.switch-row input{width:19px;height:19px;accent-color:var(--blue)}
.quiz-layout{max-width:850px;margin:auto}
.quiz-top{
 display:flex;justify-content:space-between;gap:12px;align-items:center;
 flex-wrap:wrap;margin-bottom:15px;
}
.quiz-meta{font-size:13px;color:var(--muted)}
.timer{font-size:15px;font-weight:800;color:var(--yellow)}
.question-card{
 background:var(--panel);border:1px solid var(--border);
 border-radius:var(--radius);padding:25px;margin-top:16px;
}
.question-number{font-size:12px;color:var(--blue);font-weight:800}
.question-text{font-size:20px;font-weight:750;margin:13px 0 20px}
.options{display:grid;gap:10px}
.option{
 width:100%;display:flex;gap:12px;align-items:center;text-align:left;
 padding:14px;border-radius:12px;border:1px solid var(--border);
 background:var(--panel2);color:var(--text);transition:.2s;
}
.option:hover:not(:disabled){border-color:var(--blue);background:#223a5c}
.option .letter{
 min-width:29px;height:29px;display:grid;place-items:center;
 background:#31425d;border-radius:8px;font-weight:800;font-size:13px;
}
.option.correct{background:#123e32;border-color:var(--green)}
.option.incorrect{background:#482331;border-color:var(--red)}
.option:disabled{cursor:default;opacity:1}
.feedback{
 display:none;padding:17px;margin-top:17px;border-radius:12px;
 border:1px solid var(--border);background:#1c2a40;
}
.feedback.show{display:block}
.feedback.good{border-color:var(--green)}
.feedback.bad{border-color:var(--red)}
.feedback h4{margin:0 0 7px}
.explanation{font-size:14px;color:#cbd8ea}
.citation{
 font-size:12px;color:var(--blue);margin-top:12px;
 padding-top:10px;border-top:1px solid var(--border);
}
.quiz-actions{display:flex;justify-content:space-between;gap:10px;margin-top:20px}
.report-item{
 background:var(--panel);border:1px solid var(--border);
 padding:17px;border-radius:13px;margin:12px 0;
}
.report-item h4{margin:0 0 10px}
.wrong-choice{color:var(--red);font-size:13px;margin:5px 0}
.right-choice{color:var(--green);font-size:13px;margin:5px 0}
.report-explanation{font-size:13px;color:#c5d2e5;margin-top:10px}
.badges{display:grid;grid-template-columns:repeat(4,minmax(0,1fr));gap:12px}
.badge-card{
 background:var(--panel);border:1px solid var(--border);
 border-radius:13px;padding:15px;text-align:center;
}
.badge-card.locked{opacity:.38;filter:grayscale(1)}
.badge-card .emoji{font-size:30px}
.badge-card strong{display:block;font-size:13px;margin-top:7px}
.badge-card small{font-size:11px;color:var(--muted)}
.summary{text-align:center;padding:30px 20px}
.score-circle{
 width:125px;height:125px;border-radius:50%;
 border:8px solid var(--green);display:grid;place-items:center;
 margin:20px auto;font-size:28px;font-weight:900;
}
.summary-stats{
 display:grid;grid-template-columns:repeat(3,1fr);gap:12px;margin:20px 0;
}
.summary-stats .card{padding:13px}
.hidden{display:none!important}
.empty{text-align:center;color:var(--muted);padding:40px 15px}
footer{
 text-align:center;padding:30px 10px;color:var(--muted);
 font-size:12px;border-top:1px solid var(--border);margin-top:35px;
}
@media(max-width:750px){
 .grid{grid-template-columns:repeat(2,1fr)}
 .lecture-grid{grid-template-columns:1fr}
 .controls{grid-template-columns:1fr}
 .badges{grid-template-columns:repeat(2,1fr)}
 .app{padding:13px}
 .brand h1{font-size:15px}
 .question-card{padding:17px}
 .question-text{font-size:18px}
}
@media(max-width:420px){
 .grid{grid-template-columns:repeat(2,1fr);gap:8px}
 .card{padding:13px}
 .stat-number{font-size:23px}
 .summary-stats{grid-template-columns:1fr}
}
</style>
</head>
<body>
<div class="app">

<header>
 <div class="brand">
  <div class="logo">DT</div>
  <div>
   <h1>Digital Transformation</h1>
   <p>Interactive Exam & Revision Hub</p>
  </div>
 </div>
 <div class="header-right">
  <div class="pill">⚡ <span id="xp">0</span> XP</div>
  <div class="pill">🔥 <span id="streak">0</span> Streak</div>
 </div>
</header>

<nav class="tabs">
 <button class="tab active" data-view="dashboard">🏠 Dashboard</button>
 <button class="tab" data-view="quizSetup">📝 Take a Quiz</button>
 <button class="tab" data-view="revision">📚 Revision Report</button>
 <button class="tab" data-view="achievements">🏆 Achievements</button>
</nav>

<!-- DASHBOARD -->
<section class="view active" id="dashboard">
 <h2>Welcome to your Study Hub 👋</h2>
 <p class="subtitle">Practice your lectures, track your progress and prepare for your exam.</p>

 <div class="grid">
  <div class="card">
   <div class="stat-icon">📖</div>
   <div class="stat-number" id="totalQuestions">0</div>
   <div class="stat-label">Total Questions</div>
  </div>
  <div class="card">
   <div class="stat-icon">✅</div>
   <div class="stat-number" id="answeredCount">0</div>
   <div class="stat-label">Questions Answered</div>
  </div>
  <div class="card">
   <div class="stat-icon">🎯</div>
   <div class="stat-number" id="accuracy">0%</div>
   <div class="stat-label">Overall Accuracy</div>
  </div>
  <div class="card">
   <div class="stat-icon">❌</div>
   <div class="stat-number" id="mistakesCount">0</div>
   <div class="stat-label">Incorrect Questions</div>
  </div>
 </div>

 <h3 class="section-title">Overall Study Progress</h3>
 <div class="card">
  <div style="display:flex;justify-content:space-between;gap:10px">
   <strong>Your learning journey</strong>
   <strong id="progressText">0%</strong>
  </div>
  <div class="progress-track"><div class="progress-fill" id="overallProgress"></div></div>
  <p class="stat-label" style="margin-top:10px">Progress is based on unique questions answered correctly at least once.</p>
 </div>

 <h3 class="section-title">Your Lectures</h3>
 <div class="lecture-grid" id="lectureCards"></div>

 <h3 class="section-title">Quick Practice</h3>
 <div class="card">
  <h3>Ready to test your knowledge?</h3>
  <p class="subtitle">Choose your difficulty and start practicing all five uploaded lectures.</p>
  <button class="btn" onclick="openSetup()">Start Practicing →</button>
  <button class="btn secondary" onclick="retryMistakes()">Retry Mistakes</button>
 </div>
</section>

<!-- QUIZ SETUP -->
<section class="view" id="quizSetup">
 <h2>Quiz Configuration</h2>
 <p class="subtitle">Customize your practice session before starting.</p>

 <div class="controls">
  <div class="field">
   <label>SELECT LECTURE / TOPIC</label>
   <select id="lectureSelect">
    <option value="all">All Lectures</option>
   </select>
  </div>
  <div class="field">
   <label>DIFFICULTY LEVEL</label>
   <select id="difficultySelect">
    <option value="Medium">Medium</option>
    <option value="Hard">Hard</option>
   </select>
  </div>
  <div class="field">
   <label>QUESTION TYPE</label>
   <select id="typeSelect">
    <option value="all">All Question Types</option>
    <option value="MCQ">Multiple Choice Questions</option>
    <option value="TF">True / False</option>
   </select>
  </div>
 </div>

 <div class="switch-row">
  <div>
   <strong>⏱ Exam Mode</strong>
   <div class="stat-label">Enable a 20-minute countdown timer.</div>
  </div>
  <input type="checkbox" id="examMode">
 </div>

 <div class="card">
  <h3>How the quiz works</h3>
  <p class="stat-label">
   • Each answer receives immediate feedback.<br>
   • You must read the explanation before continuing.<br>
   • Every question includes its source and exact page or slide.<br>
   • Your results are saved in this browser.<br>
   • Your performance is summarized when you finish a section.
  </p>
  <div style="display:flex;gap:10px;flex-wrap:wrap;margin-top:17px">
   <button class="btn" onclick="startQuiz()">Start Quiz →</button>
   <button class="btn secondary" onclick="showView('dashboard')">Back</button>
  </div>
 </div>
</section>

<!-- QUIZ -->
<section class="view" id="quiz">
 <div class="quiz-layout">
  <div class="quiz-top">
   <div>
    <div class="quiz-meta" id="quizLecture"></div>
    <div class="quiz-meta" id="quizDifficulty"></div>
   </div>
   <div class="timer" id="timer">⏱ Study Mode</div>
  </div>
  <div class="progress-track"><div class="progress-fill" id="quizProgress"></div></div>
  <div class="quiz-top" style="margin-top:10px">
   <span class="quiz-meta" id="questionCounter"></span>
   <span class="quiz-meta" id="questionType"></span>
  </div>
  <div class="question-card" id="questionCard">
   <div class="question-number" id="questionNumber"></div>
   <div class="question-text" id="questionText"></div>
   <div class="options" id="options"></div>
   <div class="feedback" id="feedback">
    <h4 id="feedbackTitle"></h4>
    <div class="explanation" id="feedbackExplanation"></div>
    <div class="citation" id="feedbackCitation"></div>
   </div>
   <div class="quiz-actions">
    <button class="btn secondary" onclick="exitQuiz()">Exit Quiz</button>
    <button class="btn" id="nextButton" disabled onclick="nextQuestion()">Next Question →</button>
   </div>
  </div>
 </div>
</section>

<!-- SUMMARY -->
<section class="view" id="summary">
 <div class="card summary">
  <div style="font-size:43px" id="summaryEmoji">🏆</div>
  <h2>Section Completed!</h2>
  <p class="subtitle" id="summaryTitle"></p>
  <div class="score-circle" id="summaryScore">0%</div>
  <h3 id="masteryBadge">Keep Practicing!</h3>
  <div class="summary-stats">
   <div class="card">
    <div class="stat-number" id="summaryCorrect">0</div>
    <div class="stat-label">Correct</div>
   </div>
   <div class="card">
    <div class="stat-number" id="summaryWrong">0</div>
    <div class="stat-label">Incorrect</div>
   </div>
   <div class="card">
    <div class="stat-number" id="summaryTime">0:00</div>
    <div class="stat-label">Time Taken</div>
   </div>
  </div>
  <p class="stat-label" id="summaryAccuracy"></p>
  <div style="display:flex;gap:10px;justify-content:center;flex-wrap:wrap;margin-top:20px">
   <button class="btn" onclick="openSetup()">New Quiz</button>
   <button class="btn secondary" onclick="retryMistakes()">Retry Mistakes</button>
   <button class="btn secondary" onclick="showView('dashboard')">Dashboard</button>
  </div>
 </div>
</section>

<!-- REVISION REPORT -->
<section class="view" id="revision">
 <h2>Wrong Answers Revision Report</h2>
 <p class="subtitle">Review only the questions you answered incorrectly. Understand your mistakes and try again.</p>
 <div class="grid" style="margin-bottom:20px">
  <div class="card">
   <div class="stat-number" id="reportTotal">0</div>
   <div class="stat-label">Unique Mistakes</div>
  </div>
  <div class="card">
   <div class="stat-number" id="reportAttempts">0</div>
   <div class="stat-label">Incorrect Attempts</div>
  </div>
 </div>
 <div id="revisionList"></div>
 <div style="margin-top:20px">
  <button class="btn" id="retryButton" onclick="retryMistakes()">🔁 Practice Incorrect Questions Again</button>
  <button class="btn secondary" onclick="showView('dashboard')">Dashboard</button>
 </div>
</section>

<!-- ACHIEVEMENTS -->
<section class="view" id="achievements">
 <h2>Your Achievements 🏆</h2>
 <p class="subtitle">Unlock badges by practicing and improving your results.</p>
 <div class="badges" id="badgeGrid"></div>
</section>

<footer>
 Digital Transformation Study Hub · Based on the five uploaded course materials.<br>
 All progress is stored locally in your browser.
</footer>
</div>

<script>
"use strict";

/* ==========================================================
   QUESTION BANK
   Every question includes its source file and page/slide.
   Difficulty: Medium or Hard.
   Types: MCQ or TF.
========================================================== */

const FILES = {
 L1:"Studies in Digital transformation Chapter 1 - Week 1.pdf",
 L2:"Studies in Digital transformation Chapter 2 - Week 2.pdf",
 L3:"Studies in Digital transformation Lec 3  .pdf",
 L4:"Studies in Digital transformation Lec 4& Quiz 1.pdf",
 L5:"Studies in Digital transformation Lec 5.pptx"
};

const lectures = [
 {id:"L1",title:"Chapter 1 – Introduction to Web Development",short:"Web Development",description:"Web designers, developers, client-server architecture, HTTP, CRUD and frameworks.",pages:32},
 {id:"L2",title:"Chapter 2 – Getting Started with Flask",short:"Flask Framework",description:"Flask, WSGI, Werkzeug, Jinja2, routes, HTTP methods and REST APIs.",pages:49},
 {id:"L3",title:"Lecture 3 – Digital Transformation",short:"Digital Transformation",description:"Digital transformation concepts, strategies, technologies and business change.",pages:32},
 {id:"L4",title:"Lecture 4 – E-Government & Quiz 1",short:"E-Government",description:"Digital government, citizen services, efficiency, interoperability and future trends.",pages:28},
 {id:"L5",title:"Lecture 5 – Digital Transformation of Supply Chains",short:"Digital Supply Chains",description:"Supply chain ecosystems, IoT, AI, digital twins, case studies and strategy.",pages:31}
];

const Q = [];

function add(id,difficulty,type,question,options,answer,explanation,page){
 Q.push({
  id:"q"+(Q.length+1),lecture:id,difficulty,type,question,
  options,answer,explanation,
  file:FILES[id],page
 });
}

/* CHAPTER 1 – WEB DEVELOPMENT */

add("L1","Medium","MCQ",
"What is the main purpose of web development?",
["Creating only visual designs","Building and programming websites and applications","Designing company logos","Managing computer hardware"],
1,"Web development refers to the actual construction and programming of websites and applications. It turns designs and ideas into working digital products.",3);

add("L1","Medium","MCQ",
"What is the main responsibility of a web designer?",
["Managing databases","Writing backend business logic","Making the website visually attractive","Configuring servers"],
2,"A web designer focuses on the website's appearance, style and overall feel. The lecture mentions tools such as Photoshop.",4);

add("L1","Medium","MCQ",
"Which developer is responsible for database interactions, authentication and business logic?",
["Front-end developer","Back-end developer","Graphic designer","UX designer"],
1,"Back-end developers create and maintain the basic framework behind the website. Their responsibilities include databases, authentication, servers and business logic.",10);

add("L1","Medium","MCQ",
"Which type of developer understands both front-end and back-end development?",
["Full-stack developer","Web designer","Database administrator","Network engineer"],
0,"A full-stack developer is familiar with both front-end and back-end development and usually understands a wide variety of programming languages.",11);

add("L1","Medium","MCQ",
"What happens in a client-server architecture?",
["The server only displays colors","The client requests resources and the server processes and responds","The database designs the user interface","The browser permanently stores all business logic"],
1,"The client, usually a browser or application, sends requests. The server processes them, retrieves data when needed and returns a response.",14);

add("L1","Medium","MCQ",
"Which HTTP method is commonly used to remove a resource?",
["GET","POST","PUT","DELETE"],
3,"DELETE is the HTTP method used to remove a resource in the RESTful operations described in the lecture.",19);

add("L1","Medium","MCQ",
"What does CRUD stand for?",
["Create, Read, Update, Delete","Copy, Read, Upload, Download","Create, Remove, Use, Display","Connect, Retrieve, Update, Deploy"],
0,"CRUD describes four basic database operations: Create adds records, Read retrieves them, Update changes them and Delete removes or marks them for removal.",21);

add("L1","Medium","MCQ",
"What is one advantage of using web frameworks?",
["They eliminate the need for programming","They provide pre-built components and libraries","They replace every database","They prevent applications from growing"],
1,"Frameworks provide pre-built components, libraries and best practices. They make development faster and help create scalable, secure and efficient applications.",23);

add("L1","Medium","TF",
"Front-end developers translate visual design ideas into code.",
["True","False"],0,"True. Front-end developers focus on how a digital product looks and feels and translate design ideas into working code.",9);

add("L1","Medium","TF",
"Back-end development focuses mainly on typography and the visual appearance of a website.",
["True","False"],1,"False. Back-end development handles databases, authentication, server configuration and business logic. Visual appearance is mainly associated with design and front-end work.",10);

add("L1","Medium","TF",
"The client is usually a web browser or application.",
["True","False"],0,"True. A browser or application acts as the client by requesting services or resources from the server.",14);

add("L1","Medium","TF",
"HTTP is a stateful protocol that automatically remembers every previous request.",
["True","False"],1,"False. HTTP is stateless. Each request is independent unless additional mechanisms such as cookies or sessions are used.",18);

add("L1","Medium","TF",
"A framework can help improve code consistency and security.",
["True","False"],0,"True. The lecture lists consistency, security, efficiency, scalability and community support as advantages of web frameworks.",24);

add("L1","Hard","MCQ",
"A company wants to improve its website's visual layout, typography and overall appearance. Which role should it primarily hire?",
["Back-end developer","Database administrator","Web designer","Network engineer"],
2,"A web designer is responsible for the website's visual and creative aspects, including style, layout and typography. A developer focuses more on implementation and functionality.",6);

add("L1","Hard","MCQ",
"A website needs someone to translate a design into code and create the visible interactive interface. Which specialist best matches this requirement?",
["Front-end developer","Back-end developer","Database administrator","Full-stack database engineer"],
0,"The front-end developer acts as a bridge between design and technology, turning visual ideas into code that users can interact with.",9);

add("L1","Hard","MCQ",
"A user opens a website. The server needs customer information before sending the page back. Which sequence best describes the process?",
["Database → Browser → Server → Client","Browser request → Server processing → Database retrieval → Server response → Browser rendering","Server → Browser → Database → Browser request","Browser → Database directly → Server response"],
1,"The browser sends a request to the server. The server communicates with the database when necessary, collects the results and sends a response to the browser, which renders the page.",16);

add("L1","Hard","MCQ",
"An API needs to communicate using standard HTTP methods and return lightweight JSON responses. Which architectural style is described?",
["Graphic design","RESTful services","Full-stack framework","Web typography"],
1,"RESTful services use HTTP methods such as GET, POST, PUT and DELETE to operate on URL-identified resources. Responses commonly use JSON or XML.",19);

add("L1","Hard","MCQ",
"A developer wants a lightweight framework with flexibility and minimal built-in features for a small API. Which choice best matches the lecture?",
["Django","Spring Boot","Flask","Ruby on Rails"],
2,"The lecture describes Flask and Express.js as lightweight frameworks. They are appropriate when flexibility and simplicity matter.",25);

add("L1","Hard","MCQ",
"A payroll system must retain an employee's historical record but mark the employee as no longer active. Which database operation best matches this requirement?",
["Hard delete","Soft delete","CREATE","READ"],
1,"A soft delete flags a record while leaving it in the database. The lecture gives maintaining employment records after an employee leaves as an example.",21);

add("L1","Hard","TF",
"A web developer may evaluate whether a website concept is technically and financially feasible before coding it.",
["True","False"],0,"True. The comparison on page 6 explains that web developers consider technical and financial feasibility before proceeding with coding.",6);

add("L1","Hard","TF",
"A full-stack framework usually requires developers to manually build every database and security feature from scratch.",
["True","False"],1,"False. Full-stack frameworks provide a more complete ecosystem with built-in tools for database operations, security, templating and routing.",25);

add("L1","Hard","TF",
"RESTful APIs can identify resources using URLs and operate on them using HTTP methods.",
["True","False"],0,"True. The lecture explains that RESTful resources are identified by URLs and accessed using methods such as GET, POST, PUT and DELETE.",19);

/* CHAPTER 2 – FLASK */

add("L2","Medium","MCQ",
"What is Flask?",
["A database management system","A lightweight Python web framework","A programming language","A computer operating system"],
1,"Flask is a lightweight web application framework written in Python. It helps Python applications receive web requests and send responses.",4);

add("L2","Medium","MCQ",
"Why is Flask called a micro-framework?",
["It only works on mobile devices","Its core is small and flexible","It cannot create APIs","It requires a large set of built-in tools"],
1,"Flask is called a micro-framework because it has a lightweight core and minimal dependencies, allowing developers flexibility.",5);

add("L2","Medium","MCQ",
"Which library helps Flask manage request and response cycles?",
["Jinja2","Werkzeug","Photoshop","Excel"],
1,"Werkzeug is a comprehensive WSGI web server library that helps manage the application's request and response cycles.",8);

add("L2","Medium","MCQ",
"What is the main purpose of Jinja2?",
["Database storage","Dynamic HTML templates","Network security","Image editing"],
1,"Jinja2 is a templating engine that allows dynamic HTML using variables and loops.",8);

add("L2","Medium","MCQ",
"Which HTTP method is commonly used to retrieve information?",
["GET","POST","DELETE","UPDATE"],
0,"GET is used to retrieve or request information from a server.",17);

add("L2","Medium","MCQ",
"Which HTTP method is commonly used to send data to a server?",
["GET","POST","DELETE","TRACE"],
1,"POST is used to send data to the server, for example when submitting a form or creating a resource.",17);

add("L2","Medium","MCQ",
"What is a Flask route?",
["A database password","A URL path connected to a function","A CSS color","A server's physical location"],
1,"A route maps a URL path to a Python function that handles the incoming request.",13);

add("L2","Medium","MCQ",
"What is the purpose of returning JSON from a Flask application?",
["To create visual animations","To send structured data in a commonly used format","To delete Python files","To install Flask"],
1,"JSON is a lightweight structured data format suitable for communication between clients and servers.",31);

add("L2","Medium","TF",
"Flask is written in Python.",
["True","False"],0,"True. Flask is a web application framework written in Python.",5);

add("L2","Medium","TF",
"Flask provides the same complete built-in set of tools as a full-stack framework.",
["True","False"],1,"False. Flask has a lightweight core and does not include the full set of tools provided by more extensive frameworks such as Django.",5);

add("L2","Medium","TF",
"WSGI provides a standard interface between web servers and Python web applications.",
["True","False"],0,"True. WSGI stands for Web Server Gateway Interface and provides a universal interface between a web server and web applications.",6);

add("L2","Medium","TF",
"A dynamic route can use a variable part of a URL.",
["True","False"],0,"True. Dynamic routes allow part of the URL to represent a variable value that the application can use.",15);

add("L2","Medium","TF",
"A POST request is primarily intended to retrieve information without sending data.",
["True","False"],1,"False. GET is normally used to retrieve information, while POST sends data to the server.",17);

add("L2","Hard","MCQ",
"A developer wants to build a small API quickly without installing a large collection of built-in framework features. Which option best fits?",
["Flask","A full-stack framework with every feature built in","A graphic design tool","A database"],
0,"Flask's small, flexible core makes it suitable for learning, prototypes, APIs and small-to-medium services.",4);

add("L2","Hard","MCQ",
"A browser requests a URL handled by a Flask application. Which sequence best describes the application's role?",
["Flask receives the request, matches a route, executes its function and sends a response","Flask creates a new operating system","The browser directly edits the server database","Jinja2 installs the Python interpreter"],
0,"The application receives the HTTP request, routes it to the appropriate function, processes the request and returns a response to the client.",13);

add("L2","Hard","MCQ",
"A company needs to return product information from its Flask API in a structured format that another application can easily parse. What should it use?",
["Photoshop","JSON response","A screenshot","A CSS stylesheet"],
1,"JSON is a lightweight data-interchange format used to return structured information from APIs.",31);

add("L2","Hard","MCQ",
"A developer uses a URL containing a changing customer ID. Which Flask feature is most appropriate?",
["Static HTML only","Dynamic route","Database backup","CSS selector"],
1,"Dynamic routes allow a variable value such as a customer ID to be captured from the URL and passed to the route function.",15);

add("L2","Hard","MCQ",
"A developer needs an application to support creating, reading, updating and deleting records through a REST API. What type of API is being developed?",
["CRUD-style REST API","Static image gallery","CSS framework","Operating system interface"],
0,"The lecture's learning objectives include building a small CRUD-style REST API. CRUD represents Create, Read, Update and Delete.",3);

add("L2","Hard","MCQ",
"A Flask application requires dynamic HTML containing variables and loops. Which component should the developer use?",
["Werkzeug","Jinja2","WSGI","HTTP"],
1,"Jinja2 is the templating engine that supports dynamic HTML templates with variables and loops.",8);

add("L2","Hard","TF",
"Flask's lightweight nature means that extensions can be used to add functionality.",
["True","False"],0,"True. The lecture explains that Flask supports extensions, giving developers flexibility to add functionality when needed.",5);

add("L2","Hard","TF",
"WSGI is a templating engine used to place variables inside HTML pages.",
["True","False"],1,"False. Jinja2 is the templating engine. WSGI defines the interface between web servers and Python web applications.",6);

add("L2","Hard","TF",
"GET and POST are both standard HTTP request methods.",
["True","False"],0,"True. The lecture identifies GET and POST among the HTTP methods used by web applications.",17);

/* LECTURE 3 – DIGITAL TRANSFORMATION */

add("L3","Medium","MCQ",
"What is digital transformation?",
["Buying new computers only","Fundamentally rethinking how an organization creates and delivers value using digital technologies","Scanning paper documents only","Replacing all employees with robots"],
1,"Digital transformation changes how an organization creates and delivers value. It affects business models, processes, culture and customer experience, not just technology tools.",2);

add("L3","Medium","MCQ",
"What is digitization?",
["Changing the entire business model","Converting analog information into digital form","Using AI to manage all employees","Changing organizational culture"],
1,"Digitization converts analog information into digital form. The lecture's example is scanning paper files into PDFs.",5);

add("L3","Medium","MCQ",
"Replacing paper applications with online forms is an example of:",
["Digitization","Digitalization","Digital transformation","Data backup"],
1,"Digitalization uses digital tools to improve existing processes. Online forms replace paper applications while improving how the process works.",5);

add("L3","Medium","MCQ",
"A taxi company becomes a ride-hailing platform. What does this illustrate?",
["Digitization","Digitalization","Digital transformation","Data storage"],
2,"The example changes the company's business model and culture around digital capabilities. This is digital transformation.",5);

add("L3","Medium","MCQ",
"What does CX stand for in customer experience modernization?",
["Computer Exchange","Customer Experience","Cloud Execution","Customer Export"],
1,"CX means Customer Experience. Modernization connects customer interactions across digital and physical channels.",7);

add("L3","Medium","MCQ",
"Which of the following is an example of a digital transformation technology?",
["Artificial intelligence","Paper filing only","Manual typewriters","Traditional filing cabinets"],
0,"Digital transformation leverages technologies such as AI and other digital capabilities to redesign business operations and value delivery.",2);

add("L3","Medium","MCQ",
"Which statement best describes the relationship between digital transformation and organizational culture?",
["Culture is unrelated to transformation","Transformation can involve changes in culture as well as technology","Culture changes only after hardware installation","Digital transformation only affects IT employees"],
1,"The lecture explicitly states that digital transformation changes business models, processes, culture and customer experience, not just tools.",2);

add("L3","Medium","TF",
"Digitization means converting analog information into digital form.",
["True","False"],0,"True. Scanning paper documents into PDF files is the lecture's example of digitization.",5);

add("L3","Medium","TF",
"Digitalization and digital transformation mean exactly the same thing.",
["True","False"],1,"False. Digitalization improves existing processes using digital tools, while digital transformation changes the business model and culture around digital capabilities.",5);

add("L3","Medium","TF",
"Digital transformation can change how an organization interacts with customers.",
["True","False"],0,"True. The lecture explains that transformation includes changes in customer interactions and customer experience.",3);

add("L3","Medium","TF",
"Digital transformation is only about purchasing new technology tools.",
["True","False"],1,"False. It involves fundamental changes to business models, processes, culture and customer experience.",2);

add("L3","Medium","TF",
"Modernizing customer experience can involve connecting websites, mobile applications and in-store interactions.",
["True","False"],0,"True. Customer experience modernization aims to connect interactions across digital and physical channels.",7);

add("L3","Hard","MCQ",
"A company scans thousands of paper contracts into PDF files but does not change its business processes. Which stage does this represent?",
["Digital transformation","Digitalization","Digitization","AI-driven automation"],
2,"Scanning paper files into PDFs converts analog information into digital form. This is digitization, not a complete process or business model transformation.",5);

add("L3","Hard","MCQ",
"A bank replaces paper-based customer applications with online forms while keeping the same overall business model. Which concept best describes this change?",
["Digitization","Digitalization","Digital transformation","Digital ecosystem"],
1,"Digitalization uses digital tools to improve existing processes. The lecture gives online forms replacing paper applications as its example.",5);

add("L3","Hard","MCQ",
"A company introduces a digital platform that changes how it delivers its services, interacts with customers and earns value. Which concept best describes the change?",
["Digitization","Digitalization only","Digital transformation","Data entry"],
2,"Digital transformation fundamentally reshapes how the organization creates and delivers value and may change its business model and culture.",2);

add("L3","Hard","MCQ",
"A retailer wants to understand how customers move between its website, mobile app and physical stores. Which strategy is most directly relevant?",
["Customer experience modernization","Database deletion","Manual filing","Hardware replacement"],
0,"Customer experience modernization connects customer interactions across digital and physical channels and uses customer data to improve service.",7);

add("L3","Hard","MCQ",
"Why does digital transformation require more than incremental technology changes?",
["Because technology cannot support business operations","Because organizations need to redesign processes, customer engagement and value delivery","Because digital tools only work for small businesses","Because culture must remain unchanged"],
1,"The lecture emphasizes comprehensive transformation that redesigns processes, enhances customer engagement and improves efficiency to maintain competitiveness.",3);

add("L3","Hard","TF",
"A taxi company's move to a ride-hailing platform is the lecture's example of digitization.",
["True","False"],1,"False. It is the example of digital transformation because the business model changes around digital capabilities.",5);

add("L3","Hard","TF",
"Digital transformation may change products or services delivery, customer interaction and internal process management.",
["True","False"],0,"True. These are explicitly included in the lecture's description of how digital transformation reshapes organizational operations.",3);

add("L3","Hard","TF",
"Digitalization uses digital tools to improve existing processes.",
["True","False"],0,"True. The lecture distinguishes digitalization from digitization and transformation by defining it as using digital tools to improve processes.",5);

/* LECTURE 4 – E-GOVERNMENT */

add("L4","Medium","MCQ",
"What is e-government digital transformation?",
["Using digital technologies to modernize public-sector operations and services","Replacing all government departments with private companies","Using paper records only","Removing citizen access to services"],
0,"E-government digital transformation modernizes public-sector operations, service delivery and citizen engagement through technologies such as cloud computing, AI, automation and data analytics.",5);

add("L4","Medium","MCQ",
"What is the main idea behind citizen-centric services?",
["Making citizens visit more government offices","Moving paperwork and in-person visits to accessible online portals","Removing online services","Reducing the availability of information"],
1,"Citizen-centric services focus on making government services accessible and intuitive through online portals rather than relying on paperwork and in-person visits.",6);

add("L4","Medium","MCQ",
"Which goal involves connecting separate government agency systems so data can flow safely?",
["Interoperability","Digitization only","Advertising","Data deletion"],
0,"Interoperability means connecting siloed agency systems so information can flow safely across departments.",6);

add("L4","Medium","MCQ",
"Which technology can support evidence-based policy making?",
["Big data analytics","Manual typewriters","Paper filing only","Traditional printing"],
0,"Big data analytics supports evidence-based policy making by helping government use data to understand situations and make better decisions.",26);

add("L4","Medium","MCQ",
"What is one benefit of automating routine government tasks?",
["Higher waiting times","Lower efficiency","Reduced costs and waiting times","More paperwork"],
2,"Operational efficiency involves automating routine tasks and reporting to reduce costs and waiting times.",6);

add("L4","Medium","MCQ",
"Which technology can support secure records and transparency in e-government?",
["Blockchain","Photoshop","Word processing only","Spreadsheet formatting"],
0,"The future trends slide links blockchain with secure records and transparency.",26);

add("L4","Medium","TF",
"E-government can use cloud computing and artificial intelligence.",
["True","False"],0,"True. Cloud computing and AI are among the technologies listed for modernizing public-sector operations and services.",5);

add("L4","Medium","TF",
"Interoperability means keeping every government department completely disconnected.",
["True","False"],1,"False. Interoperability connects separate systems so information can flow safely across departments.",6);

add("L4","Medium","TF",
"Operational efficiency can be improved by automating routine tasks.",
["True","False"],0,"True. The lecture identifies automation as a way to reduce costs and waiting times.",6);

add("L4","Medium","TF",
"Smart cities and connected devices are unrelated to future e-government trends.",
["True","False"],1,"False. The future trends slide links the Internet of Things with connected smart cities.",26);

add("L4","Hard","MCQ",
"Citizens currently need to visit multiple government offices to complete a service. The government wants to create one accessible online service experience. Which goal is most relevant?",
["Citizen-centric services","Blockchain mining","Traditional paperwork","Supplier collaboration"],
0,"Citizen-centric services move paperwork and in-person visits toward intuitive and accessible online portals.",6);

add("L4","Hard","MCQ",
"Two government departments have separate information systems and cannot safely exchange citizen information. What should the government prioritize?",
["Interoperability","Increasing paperwork","Removing databases","Avoiding integration"],
0,"Interoperability connects siloed agency systems so data can flow safely between departments.",6);

add("L4","Hard","MCQ",
"A government wants to anticipate citizens' needs rather than wait for citizens to request every service. Which future trend supports this objective?",
["Proactive services","Manual filing","Static websites only","Paper-based reporting"],
0,"The future trends slide connects cloud-first infrastructure with proactive services, where government anticipates citizen needs.",26);

add("L4","Hard","MCQ",
"A government wants to improve policy decisions using real-time data and open public data. Which core goal is most directly involved?",
["Data-informed decision-making","Visual website design","Manual document scanning","Employee recruitment"],
0,"Data-informed decision-making uses real-time data platforms and open public data to shape policies.",6);

add("L4","Hard","MCQ",
"A citizen asks a government chatbot for help outside normal office hours. Which future technology combination most directly supports this service?",
["AI and chatbots","Manual printing","Traditional filing","Physical-only services"],
0,"The future trends slide identifies AI and chatbots as supporting citizen assistance around the clock.",26);

add("L4","Hard","TF",
"E-government transformation can improve service delivery, citizen engagement and public-sector operations.",
["True","False"],0,"True. These are the three areas included in the lecture's definition of e-government digital transformation.",5);

add("L4","Hard","TF",
"Data-informed decision-making means making policy decisions without using data.",
["True","False"],1,"False. The lecture describes using real-time data platforms and open public data to shape policies.",6);

add("L4","Hard","TF",
"Cloud-first government infrastructure can support proactive services.",
["True","False"],0,"True. The future trends slide links cloud-first infrastructure with government anticipating citizen needs.",26);

/* LECTURE 5 – DIGITAL SUPPLY CHAINS */

add("L5","Medium","MCQ",
"What is digital transformation of a supply chain?",
["Buying more vehicles only","Redesigning planning, execution and feedback using connected data","Replacing all suppliers","Removing inventory information"],
1,"The lecture defines it as redesigning day-to-day supply chain management so decisions come from connected data rather than disconnected snapshots.",7);

add("L5","Medium","MCQ",
"What are the three main actions in the digital supply chain model?",
["Buy, Sell, Advertise","Sense, Decide, Respond","Plan, Print, Store","Upload, Download, Delete"],
1,"Sense collects real-time signals, Decide uses analytics and AI to recommend actions, and Respond executes actions through workflows and automation.",7);

add("L5","Medium","MCQ",
"Which technology provides real-time signals about goods and their location?",
["IoT sensors","Word processors","Graphic design software","Paper filing"],
0,"IoT sensors and tags provide real-time information about pallets, cases and other physical supply chain assets.",16);

add("L5","Medium","MCQ",
"What is the purpose of a digital twin?",
["To create a second physical warehouse","To simulate disruptions and possible scenarios","To delete supplier information","To replace all employees"],
1,"A digital twin represents a physical supply chain digitally and allows organizations to test what-if scenarios such as supplier outages or demand spikes.",19);

add("L5","Medium","MCQ",
"What is the main role of a supply chain control tower?",
["Managing only employee salaries","Providing visibility and coordinating supply chain information and actions","Designing product advertisements","Replacing every supplier"],
1,"The control tower is part of the experience and orchestration layer. It helps connect information, planning and coordinated actions across the supply chain.",15);

add("L5","Medium","MCQ",
"Which company is associated with ambient IoT tags for tracking pallets and cases?",
["Walmart","Netflix","Microsoft","Ford"],
0,"The lecture's case study links Walmart and Wiliot battery-free ambient IoT tags with tracking pallets and cases.",17);

add("L5","Medium","MCQ",
"What was the reported improvement in picking efficiency in the DHL smart-glasses pilot?",
["5%","10%","25%","80%"],
2,"The lecture reports that DHL's augmented reality smart-glasses pilot achieved a 25% improvement in picking efficiency.",18);

add("L5","Medium","MCQ",
"Which technology helps robots improve picking and sorting consistency?",
["Computer vision","Paper applications","Traditional printing","Manual filing"],
0,"Computer vision supports consistent picking and sorting and helps reduce incorrect picks and rework.",16);

add("L5","Medium","TF",
"Digital supply chain transformation focuses on connected data rather than disconnected information snapshots.",
["True","False"],0,"True. Connected data is central to the lecture's definition of supply chain digital transformation.",7);

add("L5","Medium","TF",
"Digital twins can be used to simulate a port strike or supplier outage.",
["True","False"],0,"True. The lecture lists port strikes and supplier outages as examples of what-if scenarios for digital twin simulation.",19);

add("L5","Medium","TF",
"Cloud computing is one of the enabling technologies of digital supply chains.",
["True","False"],0,"True. Cloud computing supports scalable workflows, updates and integration.",16);

add("L5","Medium","TF",
"The supply chain should focus on the number of tools purchased rather than measurable business outcomes.",
["True","False"],1,"False. The lecture emphasizes measurable outcomes. Technology is a tool for achieving value, not the final objective.",12);

add("L5","Hard","MCQ",
"A company receives live data from GPS, RFID, ERP, weather and traffic systems and combines it into one reliable information platform. What is the main concept?",
["Single source of truth","Manual procurement","Paper-based logistics","Hard delete"],
0,"The lecture describes consolidating, enriching and cross-referencing information from internal and external sources into a single source of truth.",17);

add("L5","Hard","MCQ",
"A company wants to predict demand changes and detect supply constraints before they create major problems. Which technology is most relevant?",
["Predictive analytics","Graphic design","Manual stock counting","Static HTML"],
0,"Predictive analytics detects changes in demand and constraints early, allowing organizations to intervene before problems become more serious.",16);

add("L5","Hard","MCQ",
"A warehouse wants to coordinate robots, software and employees instead of treating automation as simply replacing workers. Which approach matches the lecture?",
["Human-robot-software orchestration","Removing all human oversight","Using only paper forms","Disconnecting warehouse systems"],
0,"The lecture emphasizes orchestrating humans, robots and software as one system rather than viewing automation only as replacing labour.",18);

add("L5","Hard","MCQ",
"A business wants to test how a supplier outage would affect its operations before the disruption occurs. Which solution is most suitable?",
["Digital twin and scenario simulation","Traditional advertising","A website redesign","A hard delete"],
0,"Digital twins allow organizations to run what-if scenarios and test possible disruptions without experiencing the real-world cost of the error.",19);

add("L5","Hard","MCQ",
"Which KPI is specifically listed in the supply chain lecture?",
["Exceptions per order","Website font size","Number of company logos","Employee birthday count"],
0,"The lecture identifies forecast error, expedite rate, inventory turns, exceptions per order and service level as core KPIs.",20);

add("L5","Hard","MCQ",
"A company is planning a digital supply chain transformation. Which sequence best matches the phased roadmap?",
["Scale → Pilot → Align → Prepare data → Integrate","Align → Prepare data → Pilot → Integrate → Scale","Integrate → Scale → Align → Delete data","Pilot → Scale → Ignore data → Align"],
1,"The lecture's five stages are Align, Prepare data, Pilot, Integrate and Scale. Business objectives and data foundations come before scaling.",27);

add("L5","Hard","MCQ",
"A company has introduced connected supply chain systems but has not defined access controls, vendor governance or incident response. What has it neglected?",
["Security and risk management","Customer advertising","Typography","Graphic design"],
0,"The lecture states that security and governance must be built into the foundation, including access controls, third-party governance and incident response.",28);

add("L5","Hard","TF",
"Digital transformation of supply chains is a redesign of the operating model, not simply the purchase of software.",
["True","False"],0,"True. The lecture emphasizes redesigning planning, execution and feedback around connected data instead of treating transformation as a software purchase.",7);

add("L5","Hard","TF",
"The roadmap recommends scaling a technology solution before testing whether it creates measurable value.",
["True","False"],1,"False. The roadmap recommends piloting one painful area and proving value using KPIs before integrating and scaling.",27);

add("L5","Hard","TF",
"Security, governance and risk should be considered across the digital supply chain architecture.",
["True","False"],0,"True. The lecture treats security, governance and risk as cross-cutting elements that apply throughout the architecture.",15);

add("L5","Hard","TF",
"Technology investment automatically guarantees that organizations will achieve their expected results.",
["True","False"],1,"False. The lecture discusses the execution gap and explains that data foundations, implementation quality and adoption determine whether investments deliver value.",12);

/* ==========================================================
   APPLICATION STATE
========================================================== */

const STORAGE_KEY="dt_testbank_v1";

let saved;
try{saved=JSON.parse(localStorage.getItem(STORAGE_KEY))||{}}
catch(e){saved={}}

let state={
 answered:saved.answered||{},
 wrong:saved.wrong||{},
 xp:saved.xp||0,
 streak:saved.streak||0,
 correctUnique:saved.correctUnique||{},
 sessions:saved.sessions||0,
 history:saved.history||[],
 achievements:saved.achievements||[]
};

let quizQuestions=[];
let currentIndex=0;
let selectedAnswer=null;
let sessionResults=[];
let sessionStart=0;
let examEnd=0;
let timerInterval=null;
let exam=false;
let quizSource="normal";
let activeDifficulty="Medium";
let activeLecture="all";

function save(){
 localStorage.setItem(STORAGE_KEY,JSON.stringify(state));
 updateDashboard();
}

function showView(id){
 document.querySelectorAll(".view").forEach(v=>v.classList.remove("active"));
 document.getElementById(id).classList.add("active");
 document.querySelectorAll(".tab").forEach(t=>t.classList.remove("active"));
 const tab=document.querySelector('[data-view="'+id+'"]');
 if(tab)tab.classList.add("active");
 if(id==="revision")renderRevision();
 if(id==="achievements")renderAchievements();
}

document.querySelectorAll(".tab").forEach(t=>{
 t.addEventListener("click",()=>showView(t.dataset.view));
});

function openSetup(){
 showView("quizSetup");
}

function populateLectures(){
 const select=document.getElementById("lectureSelect");
 lectures.forEach(l=>{
  const option=document.createElement("option");
  option.value=l.id;
  option.textContent=l.title;
  select.appendChild(option);
 });
}

function updateDashboard(){
 const total=Q.length;
 const answered=Object.keys(state.answered).length;
 const correct=Object.keys(state.correctUnique).length;
 const mistakes=Object.keys(state.wrong).length;
 const accuracy=answered?Math.round(correct/answered*100):0;

 document.getElementById("xp").textContent=state.xp;
 document.getElementById("streak").textContent=state.streak;
 document.getElementById("totalQuestions").textContent=total;
 document.getElementById("answeredCount").textContent=answered;
 document.getElementById("accuracy").textContent=accuracy+"%";
 document.getElementById("mistakesCount").textContent=mistakes;

 const progress=Math.round(correct/total*100);
 document.getElementById("progressText").textContent=progress+"%";
 document.getElementById("overallProgress").style.width=progress+"%";

 renderLectureCards();
 checkAchievements();
}

function renderLectureCards(){
 const container=document.getElementById("lectureCards");
 container.innerHTML="";
 lectures.forEach(l=>{
  const questions=Q.filter(q=>q.lecture===l.id);
  const correct=questions.filter(q=>state.correctUnique[q.id]).length;
  const percent=Math.round(correct/questions.length*100);

  const card=document.createElement("div");
  card.className="card lecture-card";
  card.innerHTML=`
   <div class="tag">${l.id} · ${questions.length} QUESTIONS</div>
   <h3>${l.title}</h3>
   <p>${l.description}</p>
   <div class="small-progress">${correct}/${questions.length} mastered · ${percent}%</div>
   <div class="progress-track"><div class="progress-fill" style="width:${percent}%"></div></div>
   <button class="btn" onclick="startLecture('${l.id}')">Practice This Lecture →</button>
  `;
  container.appendChild(card);
 });
}

function startLecture(id){
 document.getElementById("lectureSelect").value=id;
 document.getElementById("difficultySelect").value="Medium";
 document.getElementById("typeSelect").value="all";
 document.getElementById("examMode").checked=false;
 startQuiz();
}

function startQuiz(){
 const lecture=document.getElementById("lectureSelect").value;
 const difficulty=document.getElementById("difficultySelect").value;
 const type=document.getElementById("typeSelect").value;

 quizQuestions=Q.filter(q=>
  q.difficulty===difficulty &&
  (lecture==="all"||q.lecture===lecture) &&
  (type==="all"||q.type===type)
 );

 if(!quizQuestions.length){
  alert("No questions match these settings.");
  return;
 }

 activeDifficulty=difficulty;
 activeLecture=lecture;
 exam=document.getElementById("examMode").checked;
 quizSource="normal";
 currentIndex=0;
 selectedAnswer=null;
 sessionResults=[];
 sessionStart=Date.now();
 examEnd=sessionStart+(20*60*1000);

 if(timerInterval)clearInterval(timerInterval);

 showView("quiz");
 document.getElementById("quizLecture").textContent=
  lecture==="all"?"All Lectures":lectures.find(l=>l.id===lecture).title;
 document.getElementById("quizDifficulty").textContent=
  difficulty+" Difficulty · "+quizQuestions.length+" Questions";
 document.getElementById("timer").textContent=exam?"⏱ 20:00":"⏱ Study Mode";

 if(exam){
  timerInterval=setInterval(updateTimer,500);
 }
 renderQuestion();
}

function updateTimer(){
 const remaining=Math.max(0,examEnd-Date.now());
 const minutes=Math.floor(remaining/60000);
 const seconds=Math.floor((remaining%60000)/1000);
 document.getElementById("timer").textContent=
  "⏱ "+String(minutes).padStart(2,"0")+":"+String(seconds).padStart(2,"0");
 if(remaining<=0){
  clearInterval(timerInterval);
  finishQuiz(true);
 }
}

function renderQuestion(){
 const q=quizQuestions[currentIndex];
 selectedAnswer=null;

 document.getElementById("questionNumber").textContent=
  "QUESTION "+(currentIndex+1);
 document.getElementById("questionCounter").textContent=
  (currentIndex+1)+" / "+quizQuestions.length;
 document.getElementById("questionType").textContent=
  q.type==="MCQ"?"MULTIPLE CHOICE":"TRUE / FALSE";
 document.getElementById("questionText").textContent=q.question;

 document.getElementById("quizProgress").style.width=
  (currentIndex/quizQuestions.length*100)+"%";

 const options=document.getElementById("options");
 options.innerHTML="";

 q.options.forEach((option,index)=>{
  const button=document.createElement("button");
  button.className="option";
  button.innerHTML=`<span class="letter">${q.type==="TF"?(index===0?"T":"F"):String.fromCharCode(65+index)}</span><span></span>`;
  button.children[1].textContent=option;
  button.addEventListener("click",()=>selectAnswer(index));
  options.appendChild(button);
 });

 const feedback=document.getElementById("feedback");
 feedback.className="feedback";
 document.getElementById("nextButton").disabled=true;
 document.getElementById("nextButton").textContent=
  currentIndex===quizQuestions.length-1?"Finish Quiz ✓":"Next Question →";
}

function selectAnswer(index){
 if(selectedAnswer!==null)return;

 const q=quizQuestions[currentIndex];
 selectedAnswer=index;
 const correct=index===q.answer;
 const optionButtons=document.querySelectorAll(".option");

 optionButtons.forEach((button,i)=>{
  button.disabled=true;
  if(i===q.answer)button.classList.add("correct");
  if(i===index&&!correct)button.classList.add("incorrect");
 });

 sessionResults.push({
  id:q.id,correct,selected:index,answer:q.answer
 });

 state.answered[q.id]=(state.answered[q.id]||0)+1;

 if(correct){
  state.correctUnique[q.id]=true;
  delete state.wrong[q.id];
  state.xp+=q.difficulty==="Hard"?20:10;
  state.streak++;
 }else{
  state.wrong[q.id]={
   selected:index,
   answer:q.answer,
   question:q.question,
   lecture:q.lecture,
   difficulty:q.difficulty,
   type:q.type,
   file:q.file,
   page:q.page,
   explanation:q.explanation
  };
  state.streak=0;
 }

 const feedback=document.getElementById("feedback");
 feedback.className="feedback show "+(correct?"good":"bad");

 document.getElementById("feedbackTitle").textContent=
  correct?"✓ Correct Answer!":"✗ Incorrect Answer";

 document.getElementById("feedbackExplanation").innerHTML=
  "<strong>Explanation:</strong> "+escapeHTML(q.explanation)+
  "<br><br><strong>Correct answer:</strong> "+escapeHTML(q.options[q.answer]);

 document.getElementById("feedbackCitation").innerHTML=
  "<strong>Source:</strong> "+escapeHTML(q.file)+
  "<br><strong>Exact reference:</strong> "+
  (q.file.endsWith(".pptx")?"Slide ":"Page ")+q.page;

 document.getElementById("nextButton").disabled=false;

 save();
}

function nextQuestion(){
 if(selectedAnswer===null)return;
 if(currentIndex<quizQuestions.length-1){
  currentIndex++;
  renderQuestion();
 }else{
  finishQuiz(false);
 }
}

function finishQuiz(timeExpired){
 if(timerInterval)clearInterval(timerInterval);
 const elapsed=Math.floor((Date.now()-sessionStart)/1000);
 const total=sessionResults.length;
 const correct=sessionResults.filter(r=>r.correct).length;
 const wrong=total-correct;
 const score=total?Math.round(correct/total*100):0;

 state.sessions++;
 state.history.push({
  date:new Date().toISOString(),
  score,total,correct,wrong,
  difficulty:activeDifficulty,
  lecture:activeLecture
 });

 if(state.history.length>100)state.history=state.history.slice(-100);

 save();

 document.getElementById("summaryScore").textContent=score+"%";
 document.getElementById("summaryCorrect").textContent=correct;
 document.getElementById("summaryWrong").textContent=wrong;
 document.getElementById("summaryTime").textContent=formatTime(elapsed);
 document.getElementById("summaryTitle").textContent=
  timeExpired?"Time expired! Here are your results.":"You completed your practice session.";
 document.getElementById("summaryAccuracy").textContent=
  "Accuracy: "+correct+" correct out of "+total+" questions.";

 let mastery,emoji;
 if(score>=90){mastery="🏆 Mastery Achieved";emoji="🏆"}
 else if(score>=75){mastery="🥇 Excellent Performance";emoji="🥇"}
 else if(score>=60){mastery="🥈 Good Progress";emoji="🥈"}
 else if(score>=40){mastery="📚 Keep Practicing";emoji="📚"}
 else{mastery="💪 Keep Learning";emoji="💪"}

 document.getElementById("masteryBadge").textContent=mastery;
 document.getElementById("summaryEmoji").textContent=emoji;

 showView("summary");
}

function exitQuiz(){
 if(confirm("Exit this quiz? Your answered questions will remain saved.")){
  if(timerInterval)clearInterval(timerInterval);
  showView("dashboard");
 }
}

function formatTime(seconds){
 return Math.floor(seconds/60)+":"+String(seconds%60).padStart(2,"0");
}

/* REVISION REPORT */

function renderRevision(){
 const mistakes=Object.keys(state.wrong);
 document.getElementById("reportTotal").textContent=mistakes.length;
 document.getElementById("reportAttempts").textContent=
  mistakes.reduce((sum,id)=>sum+(state.answered[id]||0),0);

 const container=document.getElementById("revisionList");
 container.innerHTML="";

 document.getElementById("retryButton").disabled=mistakes.length===0;

 if(!mistakes.length){
  container.innerHTML=`
   <div class="card empty">
    <div style="font-size:40px">🎉</div>
    <h3>No Incorrect Questions!</h3>
    <p>You have no recorded mistakes. Keep practicing to maintain your accuracy.</p>
   </div>`;
  return;
 }

 Q.filter(q=>state.wrong[q.id]).forEach(q=>{
  const record=state.wrong[q.id];
  const item=document.createElement("div");
  item.className="report-item";
  item.innerHTML=`
   <div class="question-number">${q.lecture} · ${q.difficulty} · ${q.type}</div>
   <h4>${escapeHTML(q.question)}</h4>
   <div class="wrong-choice">✗ Your answer: ${escapeHTML(q.options[record.selected])}</div>
   <div class="right-choice">✓ Correct answer: ${escapeHTML(q.options[q.answer])}</div>
   <div class="report-explanation">
    <strong>Explanation:</strong> ${escapeHTML(q.explanation)}
   </div>
   <div class="citation">
    <strong>Source:</strong> ${escapeHTML(q.file)}<br>
    <strong>Reference:</strong> ${q.file.endsWith(".pptx")?"Slide ":"Page "}${q.page}
   </div>
  `;
  container.appendChild(item);
 });
}

function retryMistakes(){
 const mistakes=Q.filter(q=>state.wrong[q.id]);
 if(!mistakes.length){
  alert("You have no incorrect questions to retry!");
  return;
 }

 quizQuestions=[...mistakes];
 currentIndex=0;
 selectedAnswer=null;
 sessionResults=[];
 sessionStart=Date.now();
 exam=false;
 quizSource="revision";
 activeDifficulty="Revision";
 if(timerInterval)clearInterval(timerInterval);

 document.getElementById("quizLecture").textContent="Incorrect Questions Revision";
 document.getElementById("quizDifficulty").textContent=
  mistakes.length+" Missed Questions";
 document.getElementById("timer").textContent="⏱ Study Mode";

 showView("quiz");
 renderQuestion();
}

/* ACHIEVEMENTS */

const achievementDefinitions=[
 {id:"first",emoji:"🌱",title:"First Steps",description:"Answer your first question",test:()=>Object.keys(state.answered).length>=1},
 {id:"ten",emoji:"📘",title:"Getting Started",description:"Answer 10 questions",test:()=>Object.keys(state.answered).length>=10},
 {id:"twentyfive",emoji:"🎯",title:"Focused Learner",description:"Answer 25 questions",test:()=>Object.keys(state.answered).length>=25},
 {id:"perfect",emoji:"💯",title:"Perfect Answer",description:"Get 10 questions correct",test:()=>Object.keys(state.correctUnique).length>=10},
 {id:"fifty",emoji:"🔥",title:"On Fire",description:"Reach a 5-answer streak",test:()=>state.streak>=5},
 {id:"expert",emoji:"🧠",title:"Knowledge Expert",description:"Earn 500 XP",test:()=>state.xp>=500},
 {id:"sessions",emoji:"🏅",title:"Exam Ready",description:"Complete 5 quizzes",test:()=>state.sessions>=5},
 {id:"master",emoji:"👑",title:"Mastermind",description:"Master 50 questions",test:()=>Object.keys(state.correctUnique).length>=50}
];

function checkAchievements(){
 achievementDefinitions.forEach(a=>{
  if(a.test()&&!state.achievements.includes(a.id)){
   state.achievements.push(a.id);
  }
 });
}

function renderAchievements(){
 checkAchievements();
 const container=document.getElementById("badgeGrid");
 container.innerHTML="";
 achievementDefinitions.forEach(a=>{
  const unlocked=state.achievements.includes(a.id);
  const div=document.createElement("div");
  div.className="badge-card "+(unlocked?"":"locked");
  div.innerHTML=`
   <div class="emoji">${unlocked?a.emoji:"🔒"}</div>
   <strong>${a.title}</strong>
   <small>${a.description}</small>
   <div style="font-size:11px;margin-top:7px;color:${unlocked?"#36d399":"#91a2bd"}">
    ${unlocked?"UNLOCKED":"LOCKED"}
   </div>
  `;
  container.appendChild(div);
 });
}

function escapeHTML(value){
 return String(value).replace(/[&<>"']/g,char=>({
  "&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#039;"
 })[char]);
}

/* INITIALIZATION */

populateLectures();
updateDashboard();
renderRevision();
renderAchievements();

</script>
</body>
</html>
