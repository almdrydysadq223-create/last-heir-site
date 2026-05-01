<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>الوريث الأخير</title>

<style>
body{margin:0;font-family:Arial;background:#050505;color:#fff}
header{padding:20px;text-align:center;background:#000}
section{padding:30px}
.card{background:#111;padding:15px;margin:10px 0}
button{background:#0af;color:#fff;border:none;padding:10px}
</style>

</head>

<body>

<header>
<h1>الوريث الأخير</h1>
<p>عالم ألكيورا</p>
</header>

<section>
<h2>الفصول</h2>
<div id="chapters"></div>
</section>

<section>
<h2>إضافة فصل</h2>
<input id="title" placeholder="عنوان"><br><br>
<textarea id="desc" placeholder="وصف"></textarea><br><br>
<button onclick="add()">إضافة</button>
</section>

<script>
let chapters = [];

function render(){
let c = document.getElementById("chapters");
c.innerHTML = "";
chapters.forEach(x=>{
c.innerHTML += "<div class='card'><h3>"+x.title+"</h3><p>"+x.desc+"</p></div>";
});
}

function add(){
let t = document.getElementById("title").value;
let d = document.getElementById("desc").value;
if(!t) return;
chapters.push({title:t,desc:d});
render();
}
</script>

</body>
</html>
