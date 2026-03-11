# vocab_god<html>
<head>
<meta charset="UTF-8">
<title>Vocabulary Universe GOD</title>
<meta name="viewport" content="width=device-width,initial-scale=1">
<style>
body{font-family:Arial;background:linear-gradient(135deg,#5f9cff,#c9d8ff);text-align:center;color:white;padding:20px;transition:0.4s;}
.dark{background:#121212;}
button{padding:8px 14px;margin:6px;font-size:16px;border:none;border-radius:6px;cursor:pointer;}
.card-container{perspective:1000px;width:320px;height:200px;margin:30px auto;}
.card{width:100%;height:100%;position:relative;transform-style:preserve-3d;transition:0.6s;}
.card.flip{transform:rotateY(180deg);}
.front,.back{position:absolute;width:100%;height:100%;background:white;color:black;display:flex;flex-direction:column;justify-content:center;align-items:center;border-radius:12px;backface-visibility:hidden;}
.back{transform:rotateY(180deg);}
.word{font-size:32px;font-weight:bold;}
.meaning{font-size:22px;}
.speaker{position:absolute;top:10px;right:10px;cursor:pointer;}
.favorite{position:absolute;bottom:10px;right:10px;cursor:pointer;font-size:24px;}
.stats{margin:10px;}
input{padding:8px;font-size:16px;margin-top:10px;}
</style>
</head>
<body>
<h1>🌌 Vocabulary Universe GOD</h1>
<div class="stats">
学习数: <span id="today">0</span> |
收藏: <span id="favCount">0</span> |
错词: <span id="wrongCount">0</span>
</div>
<button onclick="toggleDark()">🌙 夜间模式</button>
<div class="card-container">
<div class="card" id="card">
<div class="front" onclick="flipCard()">
<div class="speaker" onclick="speak(event)">🔊</div>
<div id="word" class="word"></div>
<div id="phonetic"></div>
<div class="favorite" onclick="toggleFav(event)" id="fav">♡</div>
</div>
<div class="back" onclick="flipCard()">
<div id="meaning" class="meaning"></div>
</div>
</div>
</div>
<div>
<button onclick="prev()">⬅</button>
<button onclick="next()">➡</button>
<button onclick="randomWord()">🎲</button>
</div>
<div>
<button onclick="review('again')">😵 Again</button>
<button onclick="review('hard')">🤔 Hard</button>
<button onclick="review('good')">😊 Good</button>
</div>
<h3>✏️ 拼写测试</h3>
<input id="spellInput" placeholder="输入拼写">
<button onclick="checkSpell()">检查</button>
<h3>❓ 选择题模式</h3>
<div id="quiz"></div>
<script>
let words=[
{word:"apple",phonetic:"/ˈæpəl/",meaning:"苹果"},
{word:"banana",phonetic:"/bəˈnænə/",meaning:"香蕉"},
{word:"computer",phonetic:"/kəmˈpjuːtə/",meaning:"电脑"},
{word:"science",phonetic:"/ˈsaɪəns/",meaning:"科学"},
{word:"technology",phonetic:"/tekˈnɒlədʒi/",meaning:"技术"},
{word:"education",phonetic:"/ˌedʒʊˈkeɪʃən/",meaning:"教育"},
{word:"environment",phonetic:"/ɪnˈvaɪrənmənt/",meaning:"环境"},
{word:"important",phonetic:"/ɪmˈpɔːtənt/",meaning:"重要的"}
];
let index=0;
let fav=JSON.parse(localStorage.getItem("fav")||"[]");
let wrong=JSON.parse(localStorage.getItem("wrong")||"[]");
function show(){
let w=words[index];
word.innerText=w.word;
phonetic.innerText=w.phonetic;
meaning.innerText=w.meaning;
fav.innerText=fav.includes(w.word)?"❤️":"♡";
favCount.innerText=fav.length;
wrongCount.innerText=wrong.length;
generateQuiz();
speak();
}
function flipCard(){card.classList.toggle("flip");}
function prev(){index=(index-1+words.length)%words.length;card.classList.remove("flip");show();}
function next(){index=(index+1)%words.length;card.classList.remove("flip");show();}
function randomWord(){index=Math.floor(Math.random()*words.length);show();}
function speak(e){if(e)e.stopPropagation();let u=new SpeechSynthesisUtterance(words[index].word);u.lang="en-US";speechSynthesis.speak(u);}
function toggleFav(e){e.stopPropagation();let w=words[index].word;if(fav.includes(w))fav=fav.filter(x=>x!=w);else fav.push(w);localStorage.setItem("fav",JSON.stringify(fav));show();}
function review(type){let w=words[index].word;if(type=="again"&&!wrong.includes(w))wrong.push(w);localStorage.setItem("wrong",JSON.stringify(wrong));next();}
function checkSpell(){let input=document.getElementById("spellInput").value.trim().toLowerCase();if(input==words[index].word.toLowerCase()){alert("正确！");spellInput.value="";next();}else{alert("再试一次");}}
function generateQuiz(){let correct=words[index];let options=[correct.meaning];while(options.length<4){let r=words[Math.floor(Math.random()*words.length)].meaning;if(!options.includes(r))options.push(r);}options.sort(()=>Math.random()-0.5);let html="<p>"+correct.word+"</p>";options.forEach(o=>{html+=`<button onclick="checkQuiz('${o}')">${o}</button>`});quiz.innerHTML=html;}
function checkQuiz(ans){if(ans==words[index].meaning){alert("正确！");next();}else{alert("错了");}}
function toggleDark(){document.body.classList.toggle("dark");}
show();
</script>
</body>
</html>
:::
