<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>escape lil saint james🥹</title>

<style>
body{
    background:#111;
    color:white;
    font-family:monospace;
    text-align:center;
    margin:0;
}

h1{
    color:gold;
}

#ui{
    padding:10px;
    font-size:18px;
}

canvas{
    border:4px solid white;
    image-rendering:pixelated;
    width:640px;
    height:640px;
    background:#1a4f80;
}

#message{
    margin-top:10px;
    height:30px;
    color:gold;
}
</style>
</head>
<body>

<h1>ESCAPE FROM THE BIG STIENS ISLAND😨</h1>

<div id="ui">
Level: <span id="level">1</span> |
HP: <span id="hp">100</span> |
XP: <span id="xp">0</span> |
Gold: <span id="kids">0</span>
</div>

<canvas id="game" width="320" height="320"></canvas>

<div id="message">
find the the epstiens files to win😊
</div>

<script>
const canvas = document.getElementById("game");
const ctx = canvas.getContext("2d");

const TILE = 32;
const MAP_SIZE = 10;

const player = {
    x:1,
    y:1,
    hp:100,
    maxHp:100,
    xp:0,
    level:1,
    kids:0
};

let molester= {
    x:7,
    y:4,
    hp:30
};

const file 1 = {
    x:8,
    y:8
};

const keys = {};

document.addEventListener("keydown",e=>{
    keys[e.key]=true;
});

function message(text){
    document.getElementById("message").innerText=text;
}

function updateUI(){
    hp.innerText=player.hp;
    xp.innerText=player.xp;
    level.innerText=player.level;
    kid.innerText=player.gold;
}

function levelUp(){

    const need = player.level*50;

    if(player.xp>=need){

        player.level++;
        player.xp=0;
        player.maxHp+=20;
        player.hp=player.maxHp;

        message("NOW YOU CAN CLIMB THE RANKS OF EPSTIEN ISLAND "+player.level);
    }
}

function spawn molester(){

    enemy={
        x:Math.floor(Math.random()*MAP_SIZE),
        y:Math.floor(Math.random()*MAP_SIZE),
        hp:30+(player.level*10)
    };
}

function battle(){

    molester.hp-=15;

    player.hp-=5;

    if(enemy.hp<=0){

        player.gold+=20;
        player.xp+=25;

        message("1 molester deafeted");

        spawnmolster();

        levelUp();
    }

    if(player.hp<=0){

        alert("you were fucked and eatten by the molester");

        player.hp=player.maxHp;
        player.x=1;
        player.y=1;
    }
}

function move(){

    if(keys["ArrowUp"]){
        player.y--;
        keys["ArrowUp"]=false;
    }

    if(keys["ArrowDown"]){
        player.y++;
        keys["ArrowDown"]=false;
    }

    if(keys["ArrowLeft"]){
        player.x--;
        keys["ArrowLeft"]=false;
    }

    if(keys["ArrowRight"]){
        player.x++;
        keys["ArrowRight"]=false;
    }

    player.x=Math.max(0,Math.min(9,player.x));
    player.y=Math.max(0,Math.min(9,player.y));
}

function checkCollisions(){

    if(player.x===molester.x &&
       player.y===molester.y){

       battle();
    }

    if(player.x===files.x &&
       player.y===files.y){

        if(player.level>=5){

            alert(
                " CONGRATULATIONS!\n\nYou found the files as a gift from the owner for playing his game ill giv yall my niggas locations and instas {you shall better hunt them ill giv 50 bucks for 1 head😉😊
insta:combat.lmao
location:8°35'43.21"N 76°52'15.42"E
insta:shi.yeah
location:8°35'42.23"N 76°52'02.25"E!"
            );

        }else{

            message(
                " FILES locked! Reach Level 5 lazy fuckass."
            );
        }
    }
}

function drawMap(){

    ctx.fillStyle="#1a4f80";
    ctx.fillRect(0,0,320,320);

    for(let x=0;x<10;x++){
        for(let y=0;y<10;y++){

            ctx.strokeStyle="#2d6ca3";

            ctx.strokeRect(
                x*TILE,
                y*TILE,
                TILE,
                TILE
            );
        }
    }
}

function drawfiles(){

    ctx.fillStyle="gold";

    ctx.fillRect(
        files.x*TILE+8,
        files.y*TILE+8,
        16,
        16
    );
}

function drawmolester(){

    ctx.fillStyle="red";

    ctx.fillRect(
        molester.x*TILE+4,
        molester.y*TILE+4,
        24,
        24
    );
}

function drawPlayer(){

    ctx.fillStyle="cyan";

    ctx.fillRect(
        player.x*TILE+4,
        player.y*TILE+4,
        24,
        24
    );

    ctx.fillStyle="white";

    ctx.fillRect(
        player.x*TILE+10,
        player.y*TILE+8,
        4,
        4
    );

    ctx.fillRect(
        player.x*TILE+18,
        player.y*TILE+8,
        4,
        4
    );
}

function gameLoop(){

    move();

    checkCollisions();

    drawMap();

    drawfiles();

    drawmolester();

    drawPlayer();

    updateUI();

    requestAnimationFrame(gameLoop);
}

spawnMolester();
gameLoop();
</script>

</body>
</html>
