
import streamlit as st
import streamlit.components.v1 as components

st.set_page_config(
    page_title="SUMMONER SURVIVAL",
    page_icon="⚔️",
    layout="wide"
)

st.markdown("""
<style>
    .stApp {
        background: #10151d;
        color: white;
    }
    header, footer {
        visibility: hidden;
    }
    .block-container {
        padding-top: 1rem;
        max-width: 1200px;
    }
</style>
""", unsafe_allow_html=True)

st.title("⚔️ SUMMONER SURVIVAL")
st.caption("소환사의 협곡에서 살아남아 최고 점수에 도전하세요!")

game_html = r"""
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<style>
* { box-sizing: border-box; }
body {
    margin: 0;
    background: #10151d;
    color: white;
    font-family: Arial, sans-serif;
    overflow: hidden;
}
#game {
    width: 100%;
    max-width: 960px;
    margin: auto;
    position: relative;
}
canvas {
    display: block;
    width: 100%;
    background: #183b35;
    border: 3px solid #647b68;
    border-radius: 10px;
    cursor: crosshair;
}
#help {
    text-align: center;
    color: #cbd5e1;
    font-size: 13px;
    padding: 9px 2px;
}
#overlay {
    position: absolute;
    inset: 0;
    background: rgba(5,10,18,.88);
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    text-align: center;
    border-radius: 10px;
}
#overlay h1 {
    color: #e7bd55;
    font-size: 38px;
    margin: 0 0 12px;
}
#overlay p { line-height: 1.8; }
button {
    background: #b58b35;
    color: white;
    border: 0;
    padding: 13px 35px;
    border-radius: 7px;
    font-weight: bold;
    font-size: 17px;
    cursor: pointer;
}
button:hover { background: #d3a847; }
</style>
</head>
<body>
<div id="game">
    <canvas id="canvas" width="960" height="620"></canvas>
    <div id="overlay">
        <h1>SUMMONER SURVIVAL</h1>
        <p>
            소환사의 협곡에서 적 유닛들을 처치하고 살아남으세요!<br>
            WASD / 방향키 : 이동<br>
            마우스 클릭 : 기본 공격<br>
            Q : 광역 공격 &nbsp; W : 보호막 &nbsp; E : 돌진
        </p>
        <button id="start">게임 시작</button>
    </div>
</div>
<div id="help">
    WASD 이동 | 마우스 공격 | Q 광역 스킬 | W 보호막 | E 돌진
</div>

<script>
const canvas = document.getElementById("canvas");
const ctx = canvas.getContext("2d");
const overlay = document.getElementById("overlay");
const startButton = document.getElementById("start");

const W = canvas.width;
const H = canvas.height;

let running = false;
let lastTime = 0;
let elapsed = 0;
let score = 0;
let kills = 0;
let spawnTimer = 0;
let attackTimer = 0;
let skillQ = 0;
let skillW = 0;
let skillE = 0;
let shake = 0;

const keys = {};
const mouse = { x: W/2, y: H/2, down: false };

let player;
let enemies = [];
let bullets = [];
let enemyBullets = [];
let particles = [];

function resetGame() {
    player = {
        x: W/2,
        y: H/2,
        r: 17,
        hp: 100,
        maxHp: 100,
        speed: 240,
        shield: 0,
        invincible: 0,
        dash: 0,
        dx: 0,
        dy: 0
    };

    enemies = [];
    bullets = [];
    enemyBullets = [];
    particles = [];

    score = 0;
    kills = 0;
    elapsed = 0;
    spawnTimer = 0;
    attackTimer = 0;
    skillQ = 0;
    skillW = 0;
    skillE = 0;

    running = true;
    overlay.style.display = "none";
}

startButton.onclick = resetGame;

window.addEventListener("keydown", e => {
    keys[e.key.toLowerCase()] = true;

    if (["ArrowUp","ArrowDown","ArrowLeft","ArrowRight"," "].includes(e.key)) {
        e.preventDefault();
    }

    if (!running || e.repeat) return;

    if (e.key.toLowerCase() === "q" && skillQ <= 0) {
        skillQ = 5;
        enemies.forEach(enemy => {
            const d = Math.hypot(enemy.x-player.x, enemy.y-player.y);
            if (d < 145) {
                enemy.hp -= 3;
                damageEffect(enemy.x, enemy.y, "#7deaff");
            }
        });
        particles.push({
            x: player.x, y: player.y,
            r: 10, max: 150, life: .35,
            color: "#66eaff", ring: true
        });
    }

    if (e.key.toLowerCase() === "w" && skillW <= 0) {
        skillW = 9;
        player.shield = 3;
    }

    if (e.key.toLowerCase() === "e" && skillE <= 0) {
        skillE = 4;
        player.dash = .22;

        let dx = Number(keys["d"] || keys["arrowright"]) -
                 Number(keys["a"] || keys["arrowleft"]);
        let dy = Number(keys["s"] || keys["arrowdown"]) -
                 Number(keys["w"] || keys["arrowup"]);

        if (dx === 0 && dy === 0) {
            dx = mouse.x-player.x;
            dy = mouse.y-player.y;
        }

        let len = Math.hypot(dx,dy) || 1;
        player.dx = dx/len;
        player.dy = dy/len;
        player.invincible = .35;
    }
});

window.addEventListener("keyup", e => {
    keys[e.key.toLowerCase()] = false;
});

function mousePosition(e) {
    const rect = canvas.getBoundingClientRect();
    mouse.x = (e.clientX-rect.left) * W/rect.width;
    mouse.y = (e.clientY-rect.top) * H/rect.height;
}

canvas.addEventListener("mousemove", mousePosition);
canvas.addEventListener("mousedown", e => {
    mousePosition(e);
    mouse.down = true;
});
window.addEventListener("mouseup", () => mouse.down = false);

function spawnEnemy() {
    const side = Math.floor(Math.random()*4);
    let x, y;

    if (side===0) { x=Math.random()*W; y=-25; }
    if (side===1) { x=W+25; y=Math.random()*H; }
    if (side===2) { x=Math.random()*W; y=H+25; }
    if (side===3) { x=-25; y=Math.random()*H; }

    const roll = Math.random();
    let type = "minion";

    if (elapsed > 15 && roll > .75) type = "ranged";
    if (elapsed > 30 && roll > .91) type = "champion";

    const data = {
        minion: { hp: 2, speed: 65, r: 13, color: "#dc6557", score: 10 },
        ranged: { hp: 2, speed: 48, r: 15, color: "#e6b65c", score: 20 },
        champion: { hp: 9, speed: 40, r: 21, color: "#bc70ed", score: 100 }
    }[type];

    enemies.push({
        x, y, type,
        hp: data.hp,
        maxHp: data.hp,
        speed: data.speed,
        r: data.r,
        color: data.color,
        score: data.score,
        shoot: 1 + Math.random()
    });
}

function damageEffect(x,y,color) {
    for(let i=0;i<6;i++) {
        particles.push({
            x,y,
            vx:(Math.random()-.5)*150,
            vy:(Math.random()-.5)*150,
            life:.3,
            color
        });
    }
}

function fireBullet() {
    let dx = mouse.x-player.x;
    let dy = mouse.y-player.y;
    let len = Math.hypot(dx,dy) || 1;

    bullets.push({
        x:player.x,
        y:player.y,
        vx:dx/len*560,
        vy:dy/len*560,
        r:6,
        life:1.2,
        damage:1
    });
}

function update(dt) {
    elapsed += dt;

    skillQ = Math.max(0,skillQ-dt);
    skillW = Math.max(0,skillW-dt);
    skillE = Math.max(0,skillE-dt);
    player.shield = Math.max(0,player.shield-dt);
    player.invincible = Math.max(0,player.invincible-dt);

    let dx = Number(keys["d"] || keys["arrowright"]) -
             Number(keys["a"] || keys["arrowleft"]);
    let dy = Number(keys["s"] || keys["arrowdown"]) -
             Number(keys["w"] || keys["arrowup"]);

    let len = Math.hypot(dx,dy) || 1;

    if (player.dash > 0) {
        player.x += player.dx*850*dt;
        player.y += player.dy*850*dt;
        player.dash -= dt;
    } else {
        player.x += dx/len*player.speed*dt;
        player.y += dy/len*player.speed*dt;
    }

    player.x = Math.max(player.r,Math.min(W-player.r,player.x));
    player.y = Math.max(player.r,Math.min(H-player.r,player.y));

    attackTimer -= dt;
    if(mouse.down && attackTimer <= 0) {
        fireBullet();
        attackTimer = .19;
    }

    spawnTimer -= dt;
    const spawnRate = Math.max(.28, .95-elapsed*.008);

    if(spawnTimer <= 0 && enemies.length < 55) {
        spawnEnemy();
        spawnTimer = spawnRate;
    }

    bullets.forEach(b => {
        b.x += b.vx*dt;
        b.y += b.vy*dt;
        b.life -= dt;
    });
    bullets = bullets.filter(b => b.life>0);

    enemyBullets.forEach(b => {
        b.x += b.vx*dt;
        b.y += b.vy*dt;
        b.life -= dt;

        if (Math.hypot(b.x-player.x,b.y-player.y) < player.r+b.r) {
            if(player.invincible <= 0) {
                if(player.shield > 0) {
                    player.shield = 0;
                } else {
                    player.hp -= 10;
                }
                player.invincible = .55;
                damageEffect(player.x,player.y,"#ff5555");
            }
            b.life = 0;
        }
    });
    enemyBullets = enemyBullets.filter(b => b.life>0);

    enemies.forEach(enemy => {
        let vx = player.x-enemy.x;
        let vy = player.y-enemy.y;
        let d = Math.hypot(vx,vy) || 1;

        if(enemy.type === "ranged" && d < 280) {
            enemy.shoot -= dt;

            if(enemy.shoot <= 0) {
                enemyBullets.push({
                    x:enemy.x,y:enemy.y,
                    vx:vx/d*220,
                    vy:vy/d*220,
                    r:7,life:3
                });
                enemy.shoot = 1.8;
            }
        } else {
            enemy.x += vx/d*enemy.speed*dt;
            enemy.y += vy/d*enemy.speed*dt;
        }

        if(d < player.r+enemy.r) {
            if(player.invincible <= 0) {
                if(player.shield > 0) {
                    player.shield = 0;
                } else {
                    player.hp -= 12;
                }
                player.invincible = .7;
                damageEffect(player.x,player.y,"#ff5555");
            }
        }
    });

    bullets.forEach(b => {
        enemies.forEach(enemy => {
            if(b.life > 0 &&
               Math.hypot(b.x-enemy.x,b.y-enemy.y)<b.r+enemy.r) {
                enemy.hp -= b.damage;
                b.life = 0;
                damageEffect(enemy.x,enemy.y,"#ffffff");
            }
        });
    });

    enemies = enemies.filter(enemy => {
        if(enemy.hp <= 0) {
            score += enemy.score;
            kills++;
            damageEffect(enemy.x,enemy.y,enemy.color);
            return false;
        }
        return true;
    });

    particles.forEach(p => {
        p.life -= dt;
        if(p.ring) {
            p.r += 450*dt;
        } else {
            p.x += (p.vx||0)*dt;
            p.y += (p.vy||0)*dt;
        }
    });
    particles = particles.filter(p => p.life>0);

    if(player.hp <= 0) {
        player.hp = 0;
        running = false;
        showGameOver();
    }
}

function drawBackground() {
    ctx.fillStyle = "#1b4239";
    ctx.fillRect(0,0,W,H);

    // 지형 패턴
    for(let x=0;x<W;x+=80) {
        for(let y=0;y<H;y+=80) {
            ctx.fillStyle = ((x+y)/80)%2===0
                ? "rgba(255,255,255,.025)"
                : "rgba(0,0,0,.035)";
            ctx.fillRect(x,y,80,80);
        }
    }

    // 전장 경계
    ctx.strokeStyle = "rgba(190,210,170,.2)";
    ctx.lineWidth = 3;
    ctx.strokeRect(12,12,W-24,H-24);

    // 장식용 수풀
    for(let i=0;i<15;i++) {
        let x=(i*173+45)%W;
        let y=(i*113+35)%H;
        ctx.fillStyle="rgba(8,35,26,.45)";
        ctx.beginPath();
        ctx.ellipse(x,y,25,12,-.4,0,Math.PI*2);
        ctx.fill();
    }
}

function drawUnit(x,y,r,color,label) {
    ctx.fillStyle="rgba(0,0,0,.3)";
    ctx.beginPath();
    ctx.ellipse(x,y+r*.8,r*1.2,r*.45,0,0,Math.PI*2);
    ctx.fill();

    ctx.fillStyle=color;
    ctx.beginPath();
    ctx.arc(x,y,r,0,Math.PI*2);
    ctx.fill();

    ctx.strokeStyle="rgba(255,255,255,.75)";
    ctx.lineWidth=2;
    ctx.stroke();

    ctx.fillStyle="white";
    ctx.font="bold 11px Arial";
    ctx.textAlign="center";
    ctx.fillText(label,x,y+4);
}

function draw() {
    drawBackground();

    // 투사체
    bullets.forEach(b => {
        ctx.fillStyle="#f8e18b";
        ctx.beginPath();
        ctx.arc(b.x,b.y,b.r,0,Math.PI*2);
        ctx.fill();
    });

    enemyBullets.forEach(b => {
        ctx.fillStyle="#ff875e";
        ctx.beginPath();
        ctx.arc(b.x,b.y,b.r,0,Math.PI*2);
        ctx.fill();
    });

    // 적 유닛
    enemies.forEach(e => {
        let label = e.type==="minion" ? "M" :
                    e.type==="ranged" ? "R" : "C";
        drawUnit(e.x,e.y,e.r,e.color,label);

        ctx.fillStyle="#321c20";
        ctx.fillRect(e.x-17,e.y-e.r-10,34,5);
        ctx.fillStyle="#67e58b";
        ctx.fillRect(e.x-17,e.y-e.r-10,34*Math.max(0,e.hp/e.maxHp),5);
    });

    // 플레이어 보호막
    if(player.shield>0) {
        ctx.strokeStyle="#65dfff";
        ctx.lineWidth=4;
        ctx.beginPath();
        ctx.arc(player.x,player.y,player.r+9,0,Math.PI*2);
        ctx.stroke();
    }

    // 플레이어
    if(player.invincible<=0 || Math.floor(elapsed*12)%2===0) {
        drawUnit(player.x,player.y,player.r,"#348be8","P");
    }

    // 조준선
    ctx.strokeStyle="rgba(255,255,255,.3)";
    ctx.setLineDash([5,5]);
    ctx.beginPath();
    ctx.moveTo(player.x,player.y);
    ctx.lineTo(mouse.x,mouse.y);
    ctx.stroke();
    ctx.setLineDash([]);

    // 파티클
    particles.forEach(p => {
        ctx.globalAlpha=Math.max(0,p.life/.35);
        ctx.strokeStyle=p.color;
        ctx.fillStyle=p.color;

        if(p.ring) {
            ctx.lineWidth=5;
            ctx.beginPath();
            ctx.arc(p.x,p.y,p.r,0,Math.PI*2);
            ctx.stroke();
        } else {
            ctx.beginPath();
            ctx.arc(p.x,p.y,3,0,Math.PI*2);
            ctx.fill();
        }
    });
    ctx.globalAlpha=1;

    // 상단 HUD
    ctx.fillStyle="rgba(5,12,20,.8)";
    ctx.fillRect(15,15,300,82);

    ctx.fillStyle="white";
    ctx.font="bold 17px Arial";
    ctx.textAlign="left";
    ctx.fillText("SUMMONER SURVIVAL",27,39);

    ctx.fillStyle="#45262a";
    ctx.fillRect(27,51,200,13);
    ctx.fillStyle="#e44d55";
    ctx.fillRect(27,51,200*(player.hp/player.maxHp),13);

    ctx.fillStyle="white";
    ctx.font="12px Arial";
    ctx.fillText("HP "+Math.ceil(player.hp)+"/100",235,62);

    ctx.fillText("SCORE: "+score,27,84);
    ctx.fillText("KILLS: "+kills,140,84);

    // 스킬 HUD
    ctx.fillStyle="rgba(5,12,20,.85)";
    ctx.fillRect(W-250,15,235,65);

    function skillText(key,cd,x) {
        ctx.fillStyle=cd<=0?"#e5c46c":"#89939e";
        ctx.font="bold 14px Arial";
        ctx.fillText(key+" : "+(cd<=0?"READY":cd.toFixed(1)+"s"),x,40);
    }
    skillText("Q",skillQ,W-235);
    skillText("W",skillW,W-160);
    skillText("E",skillE,W-85);

    ctx.fillStyle="white";
    ctx.font="13px Arial";
    ctx.fillText("TIME: "+Math.floor(elapsed)+"s",W-230,65);
}

function showGameOver() {
    overlay.style.display="flex";
    overlay.innerHTML=`
        <h1>GAME OVER</h1>
        <p>
            생존 시간: ${Math.floor(elapsed)}초<br>
            최종 점수: ${score}<br>
            처치한 유닛: ${kills}
        </p>
        <button id="restart">다시 도전하기</button>
    `;
    document.getElementById("restart").onclick=resetGame;
}

function loop(timestamp) {
    let dt = Math.min((timestamp-lastTime)/1000,.04);
    lastTime=timestamp;

    if(running) {
        update(dt);
        draw();
    } else if(!player) {
        drawBackground();
    }

    requestAnimationFrame(loop);
}

requestAnimationFrame(loop);
</script>
</body>
</html>
"""

components.html(game_html, height=700, scrolling=False)

st.caption("SUMMONER SURVIVAL | Prototype Version 1.0")
