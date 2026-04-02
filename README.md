# My-first-app-
My personal project 
<!DOCTYPE html>
<html>
<head>
  <title>Humble Beginnings</title>

  <style>
    body {
      margin: 0;
      font-family: Arial;
      background: #0f172a;
      color: white;
      padding-bottom: 80px;
      font-size: 20px;
    }

    h1 { font-size: 32px; text-align:center; }
    h2 { font-size: 26px; text-align:center; }
    h3 { font-size: 22px; }
    p { font-size: 18px; line-height: 1.7; }

    input, button {
      padding: 12px;
      font-size: 18px;
      border-radius: 10px;
      border: none;
      margin: 5px;
    }

    button {
      background: #22c55e;
      color: black;
      font-weight: bold;
    }

    .page { display:none; padding:20px; }
    .active { display:block; }

    .course {
      background:#1e293b;
      padding:15px;
      margin:10px;
      border-radius:10px;
    }

    #nav {
      position:fixed;
      bottom:0;
      width:100%;
      background:#020617;
      display:flex;
      justify-content:space-around;
      padding:10px 0;
    }

    #nav button { background:none; color:white; }

    #splash {
      position:fixed;
      width:100%;
      height:100%;
      background:black;
      display:flex;
      flex-direction:column;
      justify-content:center;
      align-items:center;
      z-index:1000;
    }

    #core {
      width:20px;
      height:20px;
      background:#22c55e;
      border-radius:50%;
      animation:pulse 3s infinite;
    }

    @keyframes pulse {
      0% {transform:scale(0.5);opacity:0.3;}
      50% {transform:scale(2);opacity:1;}
      100% {transform:scale(0.5);opacity:0.3;}
    }
  </style>
</head>

<body>

<!-- SPLASH -->
<div id="splash">
  <div id="core"></div>
  <h2>Humble Beginnings</h2>
  <p id="introText"></p>
</div>

<!-- LOGIN -->
<div id="login" class="page active">
  <h1>Welcome</h1>
  <input id="name" placeholder="Enter your name">
  <button onclick="login()">Start</button>
</div>

<!-- HOME -->
<div id="home" class="page">
  <h1>Humble Beginnings 🌱</h1>
  <p style="text-align:center;">
    "Start where you are. Stay consistent. Growth is coming."
  </p>
  <button onclick="exitApp()">Exit</button>
</div>

<!-- COURSES -->
<div id="courses" class="page">
  <h2>Courses 📚</h2>
  <div id="courseList"></div>
  <div id="lesson"></div>
</div>

<!-- AI -->
<div id="ai" class="page">
  <h2>AI Assistant 🤖</h2>
  <input id="userInput" placeholder="Ask anything...">
  <button onclick="sendMessage()">Send</button>
  <div id="chat"></div>
</div>

<!-- COMMUNITY -->
<div id="community" class="page">
  <h2>Community 👥</h2>

  <input id="postInput" placeholder="Share something...">
  <button onclick="addPost()">Post</button>
  <div id="posts"></div>

  <hr>

  <input id="chatUser" placeholder="Message to...">
  <input id="chatMessage" placeholder="Type message...">
  <button onclick="sendPrivate()">Send</button>
  <div id="privateChat"></div>
</div>

<!-- NAV -->
<div id="nav">
  <button onclick="showPage('home')">Home</button>
  <button onclick="showPage('courses'); loadCourses()">Courses</button>
  <button onclick="showPage('ai')">AI</button>
  <button onclick="showPage('community')">Community</button>
</div>

<script>

// SPLASH
let msgs=["I started with nothing...","I struggled...","I kept going...","Now it's your turn."];
let i=0;
function intro(){
  if(i<msgs.length){
    document.getElementById("introText").innerText=msgs[i++];
    setTimeout(intro,1200);
  } else document.getElementById("splash").style.display="none";
}
intro();

// LOGIN
function login(){
  let name=document.getElementById("name").value;
  if(name==="") return alert("Enter name");
  showPage("home");
}

// NAV
function showPage(p){
  document.querySelectorAll(".page").forEach(x=>x.classList.remove("active"));
  document.getElementById(p).classList.add("active");
}

// HARD QUESTION BANK
const questionBank = [
["An entrepreneur studies customer problems before building. Why?",["Delays success","Deep understanding","Avoids work"],1],
["Why is discipline stronger than motivation?",["Temporary","Consistent action","No effort"],1],
["Why test ideas early?",["Waste time","Reduce risk","Ignore"],1],
["Why feedback matters?",["Noise","Improvement","Nothing"],1],
["Why patience?",["Growth takes time","Instant","Nothing"],0],
["Why value matters?",["Creates income","Nothing","Luck"],0],
["Why apply knowledge?",["Real understanding","Theory only","Nothing"],0],
["What builds trust?",["Consistency","Luck","Nothing"],0],
["Why adapt?",["Improve","Stay same","Nothing"],0],
["Why observe problems?",["Solve them","Ignore","Nothing"],0],
["Why consistency?",["Compounding growth","Random","Nothing"],0],
["Why mindset?",["Controls actions","Nothing","Luck"],0],
["Why persistence?",["Leads success","Stops growth","Nothing"],0],
["Why learning?",["Better decisions","Nothing","Luck"],0],
["Why discipline?",["Daily progress","Nothing","Luck"],0],
["Why value?",["Customer benefit","Nothing","Luck"],0],
["Why feedback?",["Improve","Ignore","Nothing"],0],
["Why patience?",["Time growth","Nothing","Luck"],0],
["Why effort?",["Drives results","Nothing","Luck"],0],
["Why focus?",["Progress","Nothing","Luck"],0]
];

// COURSES
let courses=[];
let currentCourse=0, score=0, qIndex=0;

for(let i=1;i<=30;i++){

  courses.push({
    title:"Course "+i,

    intro:`
      <h2>Course ${i}</h2>
      <p style="font-style:italic;text-align:center;">
      "Success is built daily, not overnight."
      </p>
      <p>This course will build your mindset, discipline, and understanding of real business growth.</p>
      <button onclick="startLesson()">Start Learning</button>
    `,

    lesson:`
      <h3>Course ${i}: Deep Business Understanding</h3>

      <p>Business is about solving real problems. The more value you create, the more you grow.</p>
      <p>Observe the world. Every problem is an opportunity.</p>
      <p>Discipline beats motivation. Stay consistent.</p>
      <p>Feedback improves you. Learn from mistakes.</p>
      <p>Patience builds success. Growth takes time.</p>
      <p>Mindset controls everything. Believe and act.</p>

      <button onclick="startQuiz()">Take Test</button>
    `,

    questions:[...questionBank]
  });
}

function loadCourses(){
  let list=document.getElementById("courseList");
  list.innerHTML="";
  courses.forEach((c,i)=>{
    list.innerHTML+=`<div class="course"><h3>${c.title}</h3><button onclick="openCourse(${i})">Start</button></div>`;
  });
}

function openCourse(i){
  currentCourse=i;
  document.getElementById("lesson").innerHTML=`<div class="course">${courses[i].intro}</div>`;
}

function startLesson(){
  document.getElementById("lesson").innerHTML=`<div class="course">${courses[currentCourse].lesson}</div>`;
}

// QUIZ
function startQuiz(){ score=0;qIndex=0;showQ(); }

function showQ(){
  let l=document.getElementById("lesson");
  let qs=courses[currentCourse].questions;

  if(qIndex>=qs.length){
    l.innerHTML= score>=14
    ? `<h3>Passed 🎉</h3>`
    : `<h3>Retry ❌</h3><button onclick="startQuiz()">Retry</button>`;
    return;
  }

  let q=qs[qIndex];
  l.innerHTML=`<h3>${q[0]}</h3>`;
  q[1].forEach((o,i)=> l.innerHTML+=`<button onclick="checkA(${i})">${o}</button>`);
}

function checkA(i){
  if(i===courses[currentCourse].questions[qIndex][2]) score++;
  qIndex++; showQ();
}

// AI
function sendMessage(){
  let i=document.getElementById("userInput");
  let c=document.getElementById("chat");

  c.innerHTML+=`<p>You: ${i.value}</p>`;
  c.innerHTML+=`<p>AI: Think deeply, solve problems, stay consistent.</p>`;
  i.value="";
}

// COMMUNITY
function addPost(){
  let i=document.getElementById("postInput");
  let p=document.getElementById("posts");
  p.innerHTML+=`<div class="course">${i.value}<br><button onclick="this.innerText='Liked'">❤️</button></div>`;
  i.value="";
}

function sendPrivate(){
  let u=document.getElementById("chatUser").value;
  let m=document.getElementById("chatMessage").value;
  let c=document.getElementById("privateChat");
  c.innerHTML+=`<p>You to ${u}: ${m}</p>`;
}

// EXIT
function exitApp(){
  alert("Thank you 🌱 Keep growing.");
}

</script>

</body>
</html>
