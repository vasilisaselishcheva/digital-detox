<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Digital Detox — Do I need a digital detox?</title>
<style>
:root{--ink:#282a38;--navy:#25283b;--muted:#686779;--lav:#dcd7e5;--lav2:#f0edf3;--paper:#fbf8ee;--line:#d8d2c6;--white:#fffdf8}
*{box-sizing:border-box}
body{margin:0;color:var(--ink);font-family:Georgia,"Times New Roman",serif;background-color:var(--paper);
 background-image:linear-gradient(#e8e2d8 1px,transparent 1px),linear-gradient(90deg,#e8e2d8 1px,transparent 1px);background-size:28px 28px}
.topbar{background:var(--navy);color:#f5f0f7;padding:10px 5vw;display:flex;justify-content:space-between;gap:12px;flex-wrap:wrap;font:700 11px Arial,sans-serif;letter-spacing:.12em}
.wrap{width:min(900px,92vw);margin:34px auto 60px}
.hero{text-align:center;margin:0 auto 25px;max-width:720px}
.kicker{font:700 11px Arial,sans-serif;letter-spacing:.18em;color:var(--muted)}
h1{font-size:clamp(42px,8vw,76px);line-height:.95;color:var(--navy);margin:12px 0 8px;letter-spacing:-.045em}
h1 span{display:inline-block;background:#e6e0e9;padding:5px 18px 12px;transform:rotate(-1deg);box-shadow:4px 5px 0 #d5cfda}
.subtitle{font-size:15px;color:var(--muted);line-height:1.5}
.heartline{font-size:26px;color:var(--navy);margin:6px}
.panel{background:rgba(255,253,248,.93);border:1px solid var(--line);box-shadow:5px 6px 0 rgba(37,40,59,.08);padding:clamp(18px,4vw,32px);margin:20px 0}
h2{font-size:23px;color:var(--navy);margin:0 0 8px}
.intro{color:var(--muted);font:14px/1.6 Arial,sans-serif;margin:0 0 18px}
.progress-row{display:flex;justify-content:space-between;gap:10px;color:var(--muted);font:12px Arial,sans-serif;margin:14px 0 7px}
.progress{height:8px;background:#e9e4ec;border-radius:20px;overflow:hidden}
.progress>div{height:100%;width:0;background:var(--navy);transition:width .25s}
.question{padding:18px 0;border-top:1px solid var(--line)}
.question:first-of-type{border-top:0}
.qtitle{font-weight:bold;font-size:17px;line-height:1.4;margin:0 0 12px}
.qnum{font:700 11px Arial,sans-serif;color:var(--muted);letter-spacing:.12em;margin-right:8px}
.options{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:9px}
.option{display:flex;align-items:center;gap:9px;padding:11px 12px;background:var(--lav2);border:1px solid transparent;border-radius:3px;cursor:pointer;font:14px/1.35 Arial,sans-serif;transition:.15s}
.option:hover{border-color:#aaa2b5}
.option:has(input:checked){background:#e2dce8;border-color:var(--navy);box-shadow:inset 3px 0 var(--navy)}
.option input{accent-color:var(--navy);width:16px;height:16px;flex:0 0 auto}
.points{margin-left:auto;color:var(--muted);font-size:11px;white-space:nowrap}
.actions{display:flex;gap:10px;flex-wrap:wrap;margin-top:22px}
button{border:0;padding:13px 20px;font:700 12px Arial,sans-serif;letter-spacing:.08em;text-transform:uppercase;cursor:pointer}
.primary{background:var(--navy);color:white}
.secondary{background:#e8e3eb;color:var(--navy)}
button:focus-visible,.option:focus-within{outline:3px solid #8c8299;outline-offset:2px}
.error{display:none;color:#8b3545;font:13px Arial,sans-serif;margin-top:12px}
.result{display:none}.result.is-visible{display:block}
.score{font:700 13px Arial,sans-serif;letter-spacing:.12em;color:var(--muted)}
.result h3{font-size:29px;color:var(--navy);margin:8px 0 12px}
.result p{font:15px/1.65 Arial,sans-serif}
.tip{background:var(--lav2);padding:15px 17px;border-left:4px solid var(--lav);font:14px/1.6 Arial,sans-serif}
.reflect label{display:block;font-weight:bold;margin:17px 0 7px}
textarea{width:100%;min-height:65px;border:1px solid var(--line);background:#fffefa;padding:10px;font:14px Arial,sans-serif;resize:vertical}
.note{font:12px/1.55 Arial,sans-serif;color:var(--muted);margin-top:20px}
footer{text-align:center;color:var(--muted);font:11px Arial,sans-serif;letter-spacing:.12em;margin-top:28px}
@media(max-width:600px){.options{grid-template-columns:1fr}.topbar{font-size:9px}.wrap{margin-top:22px}.panel{padding:17px}}
@media print{body{background:white}.topbar,.actions,.progress-row,.progress{display:none!important}.wrap{width:100%;margin:0}.panel{box-shadow:none;break-inside:avoid}.question{break-inside:avoid}}
</style>
</head>
<body>
<div class="topbar"><span>A LITTLE SCREEN-FREE RESET ✦</span><span>DIGITAL WELLBEING WORKSHEET</span></div>
<main class="wrap">
<header class="hero">
 <div class="kicker">A MOMENT TO PAUSE · PICK ONE ANSWER FOR EACH QUESTION</div>
 <h1><span>digital detox</span></h1>
 <div class="subtitle">Do I need a digital detox?</div>
 <div class="heartline">— ♡ —</div>
</header>
<section class="panel" id="quizPanel">
 <h2>The questionnaire</h2>
 <p class="intro">Choose the answer that best describes your usual habits. Select one answer for each question. Each answer has a point value.</p>
 <div class="progress-row"><span id="progressText">0 of 9 answered</span><span id="progressPct">0%</span></div>
 <div class="progress"><div id="progressBar"></div></div>
 <form id="quizForm">
  <div id="questions"></div>
  <div class="actions">
   <button class="primary" type="button" id="calculateBtn" onclick="calculateResult()">Calculate my result ✦</button>
   <button class="secondary" type="button" id="resetBtn">Start again</button>
  </div>
  <div class="error" id="error" role="alert">Please answer all 9 questions before calculating your result.</div>
 </form>
</section>
<section class="panel result" id="resultPanel" aria-live="polite">
 <div class="score" id="scoreLine"></div>
 <h2>Your result</h2>
 <h3 id="resultTitle"></h3>
 <p id="resultDescription"></p>
 <div class="actions">
  <button class="primary" type="button" onclick="window.print()">Print my result</button>
  <button class="secondary" type="button" id="editBtn">Review my answers</button>
 </div>
 <p class="note">Scoring note: The four result categories are adapted from the Time To Log Off “Do I need a digital detox?” quiz. The point values and score bands are a suggested classroom adaptation, not the website’s published official scoring rules. This quiz is for reflection and is not a medical assessment.</p>
</section>
<footer>DIGITAL DETOX · TAKE A BREATH, LOG OFF, LOOK UP ♡</footer>
</main>
<script>
const questions = [{"question": "How likely are you to use a screen shortly before going to sleep?", "options": [{"label": "Very likely", "points": 4}, {"label": "Quite likely", "points": 3}, {"label": "Not very likely", "points": 2}, {"label": "Never", "points": 1}]}, {"question": "How many social media platforms do you use?", "options": [{"label": "None", "points": 1}, {"label": "1–2", "points": 2}, {"label": "3–4", "points": 3}, {"label": "5 or more", "points": 4}]}, {"question": "How would you describe your ability to concentrate?", "options": [{"label": "Very good", "points": 1}, {"label": "Quite good", "points": 2}, {"label": "Quite poor", "points": 3}, {"label": "Very poor", "points": 4}]}, {"question": "How often do you use more than one device or media source at the same time (for example, scrolling while watching TV)?", "options": [{"label": "All the time", "points": 4}, {"label": "Quite often", "points": 3}, {"label": "Sometimes", "points": 2}, {"label": "Never or hardly ever", "points": 1}]}, {"question": "When you are online or using social media, how likely are you to compare yourself with other people?", "options": [{"label": "Very likely", "points": 4}, {"label": "Likely", "points": 3}, {"label": "Not very likely", "points": 2}, {"label": "Never", "points": 1}]}, {"question": "Approximately how much time do you spend on social media each day?", "options": [{"label": "Less than 30 minutes", "points": 1}, {"label": "30–60 minutes", "points": 2}, {"label": "1–2 hours", "points": 3}, {"label": "More than 2 hours", "points": 4}]}, {"question": "How likely are you to check work emails at weekends or while on holiday?", "options": [{"label": "Very likely", "points": 4}, {"label": "Quite likely", "points": 3}, {"label": "Fairly unlikely", "points": 2}, {"label": "Very unlikely", "points": 1}]}, {"question": "How often do you experience back pain, eye strain or headaches after using digital devices?", "options": [{"label": "Very often", "points": 4}, {"label": "Fairly often", "points": 3}, {"label": "From time to time", "points": 2}, {"label": "Never", "points": 1}]}, {"question": "How do you feel when the Wi-Fi stops working?", "options": [{"label": "A little irritated", "points": 2}, {"label": "Quite annoyed", "points": 3}, {"label": "It does not affect my mood much", "points": 1}, {"label": "Really anxious", "points": 4}]}];
const results = [{"min": 9, "max": 15, "level": "LEVEL 1 · HEALTHY BALANCE", "title": "You have a healthy balance with technology!", "description": "You seem to use technology in a balanced way. You can enjoy digital tools while still making time to disconnect and enjoy offline life.", "tip": "Keep doing what works: protect screen-free moments and stay present with the people around you."}, {"min": 16, "max": 22, "level": "LEVEL 2 · SOME DEPENDENCE", "title": "You're fairly dependent on technology.", "description": "Technology is an important part of your everyday routine, although you still seem to have a reasonable connection with the offline world.", "tip": "Try taking regular breaks, switching off non-essential notifications and giving people around you your full attention."}, {"min": 23, "max": 29, "level": "LEVEL 3 · HIGH ATTACHMENT", "title": "You're very attached to technology.", "description": "Digital devices appear to play a major role in your day. They may sometimes affect your concentration, productivity or time offline.", "tip": "Try reducing media multitasking, setting screen-free periods and keeping your phone away during focused activities."}, {"min": 30, "max": 36, "level": "LEVEL 4 · DETOX TIME", "title": "A digital detox may be helpful!", "description": "Your answers suggest that your digital habits may be affecting your wellbeing or work–life balance.", "tip": "Consider a short, realistic digital detox: reduce unnecessary screen time, pause notifications and reconnect with offline activities."}];

function initialiseQuiz() {
  const questionsEl = document.getElementById("questions");
  if (!questionsEl || questionsEl.dataset.ready === "yes") return;
  questionsEl.dataset.ready = "yes";

  questions.forEach((q, i) => {
    const section = document.createElement("section");
    section.className = "question";

    const title = document.createElement("p");
    title.className = "qtitle";
    const number = document.createElement("span");
    number.className = "qnum";
    number.textContent = String(i + 1).padStart(2, "0");
    title.appendChild(number);
    title.appendChild(document.createTextNode(q.question));
    section.appendChild(title);

    const opts = document.createElement("div");
    opts.className = "options";

    q.options.forEach((o) => {
      const label = document.createElement("label");
      label.className = "option";

      const input = document.createElement("input");
      input.type = "radio";
      input.name = "q" + i;
      input.value = String(o.points);
      input.addEventListener("change", updateProgress);

      const answerText = document.createElement("span");
      answerText.textContent = o.label;

      const points = document.createElement("span");
      points.className = "points";
      points.textContent = o.points + (o.points === 1 ? " pt" : " pts");

      label.appendChild(input);
      label.appendChild(answerText);
      label.appendChild(points);
      opts.appendChild(label);
    });

    section.appendChild(opts);
    questionsEl.appendChild(section);
  });

  document.getElementById("resetBtn").addEventListener("click", resetQuiz);
  document.getElementById("editBtn").addEventListener("click", () => {
    document.getElementById("resultPanel").classList.remove("is-visible"); document.getElementById("resultPanel").style.display = "none";
    document.getElementById("quizPanel").scrollIntoView({behavior: "smooth", block: "start"});
  });
}

function updateProgress() {
  const answered = questions.filter((q, i) =>
    document.querySelector('input[name="q' + i + '"]:checked')
  ).length;
  const percent = Math.round(answered / questions.length * 100);
  document.getElementById("progressText").textContent = answered + " of " + questions.length + " answered";
  document.getElementById("progressPct").textContent = percent + "%";
  document.getElementById("progressBar").style.width = percent + "%";
  document.getElementById("error").style.display = "none";
}

function calculateResult() {
  const answers = questions.map((q, i) =>
    document.querySelector('input[name="q' + i + '"]:checked')
  );

  if (answers.some(answer => !answer)) {
    document.getElementById("error").style.display = "block";
    const firstMissing = answers.findIndex(answer => !answer);
    const firstQuestion = document.querySelectorAll(".question")[firstMissing];
    if (firstQuestion) firstQuestion.scrollIntoView({behavior: "smooth", block: "center"});
    return;
  }

  const total = answers.reduce((sum, answer) => sum + Number(answer.value), 0);
  const result = results.find(item => total >= item.min && total <= item.max);

  if (!result) {
    document.getElementById("error").textContent = "Something went wrong while calculating the score. Please try again.";
    document.getElementById("error").style.display = "block";
    return;
  }

  document.getElementById("scoreLine").textContent = "YOUR SCORE: " + total + " / 36  ·  " + result.level;
  document.getElementById("resultTitle").textContent = result.title;
  document.getElementById("resultDescription").textContent = result.description;

  const panel = document.getElementById("resultPanel");
  panel.classList.add("is-visible"); panel.style.display = "block";
  panel.scrollIntoView({behavior: "smooth", block: "start"});
}

function resetQuiz() {
  document.getElementById("quizForm").reset();
  document.getElementById("resultPanel").classList.remove("is-visible"); document.getElementById("resultPanel").style.display = "none";
  document.getElementById("error").style.display = "none";
  updateProgress();
  document.getElementById("quizPanel").scrollIntoView({behavior: "smooth", block: "start"});
}

if (document.readyState === "loading") {
  document.addEventListener("DOMContentLoaded", initialiseQuiz);
} else {
  initialiseQuiz();
}
</script>
</body>
</html>
