<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>病娇男主解救系统</title>
<style>
body{margin:0;background:#0f0f14;color:#eee;font-family:"PingFang SC","Microsoft YaHei"}
#app{max-width:720px;margin:auto;padding:14px}
.box{background:#1b1b26;border-radius:12px;padding:16px;margin-bottom:14px}
h1,h2{color:#ffb6c1}
button{width:100%;padding:12px;margin-top:10px;border:0;border-radius:8px;
background:linear-gradient(135deg,#ff7aa2,#ffc1d1);color:#000;font-size:16px}
.option{background:#2a2a38;color:#fff}
.stat{font-size:13px;opacity:.85}
.fade{animation:f .35s}
@keyframes f{from{opacity:0}to{opacity:1}}
</style>
</head>
<body>
<div id="app"></div>

<script>
/* ========= 全局状态 ========= */
const app=document.getElementById("app")
const S={
 bound:false,attr:200,exp:0,
 attrs:{智慧:0,美貌:0,武力:0,心理承受:0,运气:0},
 visited:{},worldIndex:0,
 male:{},worlds:[]
}

/* ========= 工具 ========= */
function R(h){app.innerHTML='<div class="fade">'+h+'</div>'}
function once(k){if(S.visited[k])return false;S.visited[k]=true;return true}

/* ========= 世界库（10个） ========= */
S.worlds=[
{
 title:"精神疗养院",
 male:{name:"沈寂",黑化:65,狂躁:40,占有:70,爱意:0},
 your:"新调任心理干预员",
 past:"自幼被定义为危险人格，长期隔离。"
},
{
 title:"贵族学院",
 male:{name:"陆砚",黑化:55,狂躁:30,占有:60,爱意:0},
 your:"转校插班生",
 past:"天才学生会长，被称为完美怪物。"
},
{
 title:"古代权臣",
 male:{name:"裴珩",黑化:70,狂躁:45,占有:80,爱意:0},
 your:"被指婚的庶女",
 past:"权倾朝野，却无人可信。"
},
{
 title:"末世基地",
 male:{name:"顾临",黑化:60,狂躁:50,占有:65,爱意:0},
 your:"新加入的医疗人员",
 past:"基地最高指挥官，疑似反社会。"
},
{
 title:"娱乐圈",
 male:{name:"谢隐",黑化:50,狂躁:35,占有:75,爱意:0},
 your:"新人经纪人",
 past:"顶流影帝，厌世厌人。"
},
{
 title:"修真界",
 male:{name:"司烬",黑化:80,狂躁:55,占有:85,爱意:0},
 your:"外门杂役",
 past:"被封印的魔修天才。"
},
{
 title:"星际研究所",
 male:{name:"赫因",黑化:45,狂躁:25,占有:50,爱意:0},
 your:"人类观察员",
 past:"情感模块异常的实验体。"
},
{
 title:"豪门世家",
 male:{name:"沈晏",黑化:58,狂躁:40,占有:72,爱意:0},
 your:"家族联姻对象",
 past:"掌控家族命脉的继承人。"
},
{
 title:"无限副本",
 male:{name:"祁夜",黑化:75,狂躁:60,占有:78,爱意:0},
 your:"新手玩家",
 past:"副本排行榜第一的疯子。"
},
{
 title:"原始部族",
 male:{name:"阿赫",黑化:40,狂躁:30,占有:55,爱意:0},
 your:"被献祭的外来者",
 past:"部族最危险的猎手。"
}
]

/* ========= 开始 ========= */
R(`
<div class="box">
<h1>病娇男主解救系统</h1>
<p>宿主：泗妍</p>
<p>目标：清零男主黑化值</p>
<button onclick="bind()">是否绑定系统</button>
</div>`)

function bind(){
 S.bound=true
 R(`<div class="box"><h2>绑定成功</h2>
<p>初始属性点：200</p>
<button onclick="attr()">分配属性</button></div>`)
}

function attr(){
 let h='<div class="box"><h2>属性分配</h2>'
 for(let k in S.attrs){
  h+=`<p>${k}：${S.attrs[k]}</p>
<button class="option" onclick="add('${k}')">+10</button>`
 }
 h+=`<p>剩余：${S.attr}</p>`
 if(S.attr===0)h+='<button onclick="enter()">确认进入世界</button>'
 h+='</div>';R(h)
}
function add(k){
 if(S.attr>=10){S.attrs[k]+=10;S.attr-=10;attr()}
}

/* ========= 世界流程 ========= */
function enter(){
 S.worldIndex=0;S.visited={}
 loadWorld()
}

function loadWorld(){
 const w=S.worlds[S.worldIndex]
 S.male=JSON.parse(JSON.stringify(w.male))
 R(`<div class="box">
<h2>世界 ${S.worldIndex+1}：${w.title}</h2>
<p><b>你的身份：</b>${w.your}</p>
<p><b>男主：</b>${S.male.name}</p>
<p>${w.past}</p>
<p class="stat">黑化:${S.male.黑化} 狂躁:${S.male.狂躁}
 占有:${S.male.占有} 爱意:${S.male.爱意}</p>
<button onclick="scene()">加载场景</button>
</div>`)
}

function scene(){
 if(!once("s"+S.worldIndex))return
 R(`<div class="box">
<p>${S.male.name}第一次正眼看向你。</p>
<p>他的情绪正在评估你的存在价值。</p>
<button onclick="choose(1)">主动靠近</button>
<button onclick="choose(2)">保持距离</button>
<button onclick="choose(3)">直视不退让</button>
</div>`)
}

function choose(c){
 if(c===1){S.male.爱意+=10;S.male.占有+=8;S.male.黑化-=3}
 if(c===2){S.male.狂躁-=5}
 if(c===3){S.male.黑化+=5;S.male.爱意+=5}
 result()
}

function result(){
 R(`<div class="box">
<p>他对你的态度发生变化。</p>
<p class="stat">黑化:${S.male.黑化}
 狂躁:${S.male.狂躁}
 占有:${S.male.占有}
 爱意:${S.male.爱意}</p>
<button onclick="endWorld()">世界结算</button>
</div>`)
}

function endWorld(){
 S.exp+=50
 let clear=S.male.黑化<=0?"✔ 黑化清零":"✖ 未完全清除"
 R(`<div class="box">
<h2>世界结束</h2>
<p>${clear}</p>
<p>获得经验值：50</p>
<button onclick="next()">进入下一个世界</button>
</div>`)
}

function next(){
 S.worldIndex++
 if(S.worldIndex>=S.worlds.length){
  R(`<div class="box"><h2>十个世界完成</h2>
<p>总经验：${S.exp}</p>
<p>系统待命。</p></div>`)
 }else loadWorld()
}
</script>
</body>
</html>