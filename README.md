epica-pro/
│
├── public/                ← frontend
│   ├── index.html
│   ├── iliade.html
│   ├── odissea.html
│   ├── quiz.html
│   ├── assistant.html
│   ├── style.css
│   └── script.js
│
├── server.js              ← Node.js backend
├── package.json           ← dipendenze
└── data/                  ← eventuali dati quiz/chatconst express = require('express');
const app = express();
const port = process.env.PORT || 3000;

app.use(express.static('public'));
app.use(express.json());

// Chatbot semplice (puoi collegare OpenAI API qui)
app.post('/ask', (req,res)=>{
    const question = req.body.question.toLowerCase();
    let answer = "Non so ancora 🤔";

    if(question.includes("iliade")){
        answer="📖 L'Iliade racconta l'ira di Achille durante la guerra di Troia.";
    } else if(question.includes("odissea")){
        answer="🚢 L'Odissea narra il viaggio di Ulisse verso Itaca.";
    } else if(question.includes("epica")){
        answer="🏺 L'epica è un genere letterario antico con eroi e dei.";
    }

    res.json({answer});
});

// Quiz interattivo
app.get('/quiz', (req,res)=>{
    res.json([
        {q:"Chi è l'autore dell'Iliade?", a:["Omero","Virgilio"], correct:0},
        {q:"Chi è l'eroe principale dell'Odissea?", a:["Ulisse","Achille"], correct:0}
    ]);
});

app.listen(port, ()=>console.log(`Server attivo su http://localhost:${port}`));// Dark mode
function toggleDark(){document.body.classList.toggle("dark");}

// Chatbot
async function askAI(){
    const q=document.getElementById("question").value;
    const resDiv=document.getElementById("answer");

    const res=await fetch('/ask',{
        method:'POST',
        headers:{'Content-Type':'application/json'},
        body: JSON.stringify({question:q})
    });
    const data=await res.json();
    resDiv.innerHTML="🤖 "+data.answer;
}

// Quiz dinamico
async function loadQuiz(){
    const quizContainer=document.getElementById("quizContainer");
    const res=await fetch('/quiz');
    const data=await res.json();
    let html="";
    data.forEach((item,i)=>{
        html+=`<p>${item.q}</p>`;
        item.a.forEach((ans,j)=>{
            html+=`<button onclick="checkAnswer(${i},${j})">${ans}</button>`;
        });
    });
    quizContainer.innerHTML=html;
}

let quizData=[];
let score=0;
function checkAnswer(qIndex,ansIndex){
    fetch('/quiz')
    .then(r=>r.json())
    .then(data=>{
        if(ansIndex===data[qIndex].correct){
            alert("✅ Corretto!");
            score++;
        } else alert("❌ Sbagliato!");
    });
}body{margin:0;font-family:Arial,sans-serif;background:#f4f1ea;color:#222;}
nav{display:flex;justify-content:space-between;padding:15px 20px;background:#2f436e;color:white;}
.hero{text-align:center;padding:50px 20px;}
#search{padding:10px;width:80%;max-width:400px;border-radius:8px;border:none;}
.cards{display:flex;flex-wrap:wrap;justify-content:center;gap:20px;padding:30px;}
.card{background:white;padding:20px;width:250px;border-radius:15px;text-decoration:none;color:black;box-shadow:0 5px 15px rgba(0,0,0,0.1);transition:.3s;}
.card:hover{transform:translateY(-5px);}
.page{max-width:800px;margin:auto;padding:40px;}
.btn{background:#2f436e;color:white;padding:10px 15px;text-decoration:none;border-radius:8px;}
.dark{background:#111;color:white;}
#chatButton{position:fixed;bottom:20px;right:20px;background:#2f436e;color:white;border:none;padding:15px;border-radius:50%;font-size:18px;cursor:pointer;}
#chatbox{display:none;position:fixed;bottom:80px;right:20px;width:300px;background:white;border-radius:15px;box-shadow:0 5px 20px rgba(0,0,0,0.2);overflow:hidden;}
#messages{height:200px;overflow-y:auto;padding:10px;font-size:14px;}
#chatbox input{width:70%;padding:8px;border:none;}
#chatbox button{width:30%;background:#2f436e;color:white;border:none;}
