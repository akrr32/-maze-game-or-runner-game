# -maze-game-or-runner-game
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Hard Maze</title>
<style>
body { margin:0; background:#000; }
canvas { display:block; margin:auto; background:#111; }
</style>
</head>
<body>

<canvas id="maze" width="800" height="600"></canvas>

<script>
const canvas = document.getElementById("maze");
const ctx = canvas.getContext("2d");

const cols = 40;
const rows = 30;
const size = 20;

let grid = [];
let stack = [];

let player = { x:0, y:0 };
let goal = { x: cols-1, y: rows-1 };

function Cell(x,y){
  this.x=x;
  this.y=y;
  this.walls=[true,true,true,true];
  this.visited=false;
}

for(let y=0;y<rows;y++){
  for(let x=0;x<cols;x++){
    grid.push(new Cell(x,y));
  }
}

function index(x,y){
  if(x<0||y<0||x>=cols||y>=rows) return -1;
  return x+y*cols;
}

function generate(){
  let current=grid[0];
  current.visited=true;
  stack.push(current);

  while(stack.length>0){
    let neighbors=[];
    let dirs=[
      [0,-1,0,2],
      [1,0,1,3],
      [0,1,2,0],
      [-1,0,3,1]
    ];

    dirs.forEach(d=>{
      let nx=current.x+d[0];
      let ny=current.y+d[1];
      let n=grid[index(nx,ny)];
      if(n && !n.visited){
        neighbors.push([n,d]);
      }
    });

    if(neighbors.length>0){
      let r=neighbors[Math.floor(Math.random()*neighbors.length)];
      let next=r[0];
      let d=r[1];

      current.walls[d[2]]=false;
      next.walls[d[3]]=false;

      next.visited=true;
      stack.push(current);
      current=next;
    }else{
      current=stack.pop();
    }
  }

  // 🔥 難易度ブースト：ランダムで壁を壊す
  for(let i=0;i<300;i++){
    let c=grid[Math.floor(Math.random()*grid.length)];
    let dir=Math.floor(Math.random()*4);
    let nx=c.x+[0,1,0,-1][dir];
    let ny=c.y+[-1,0,1,0][dir];
    let n=grid[index(nx,ny)];
    if(n){
      c.walls[dir]=false;
      n.walls[(dir+2)%4]=false;
    }
  }
}

generate();

document.addEventListener("keydown", e=>{
  let c=grid[index(player.x,player.y)];

  if(e.key==="ArrowUp" && !c.walls[0]) player.y--;
  if(e.key==="ArrowRight" && !c.walls[1]) player.x++;
  if(e.key==="ArrowDown" && !c.walls[2]) player.y++;
  if(e.key==="ArrowLeft" && !c.walls[3]) player.x++;

  checkGoal();
});

canvas.addEventListener("touchstart", e=>{
  let t=e.touches[0];
  let dx=t.clientX - canvas.width/2;
  let dy=t.clientY - canvas.height/2;

  if(Math.abs(dx)>Math.abs(dy)){
    if(dx>0) move(1);
    else move(3);
  }else{
    if(dy>0) move(2);
    else move(0);
  }
});

function move(dir){
  let c=grid[index(player.x,player.y)];
  if(!c.walls[dir]){
    if(dir===0) player.y--;
    if(dir===1) player.x++;
    if(dir===2) player.y++;
    if(dir===3) player.x--;
  }
  checkGoal();
}

function checkGoal(){
  if(player.x===goal.x && player.y===goal.y){
    alert("クリア");
    location.reload();
  }
}

function draw(){
  ctx.clearRect(0,0,800,600);

  grid.forEach(c=>{
    let x=c.x*size;
    let y=c.y*size;

    ctx.strokeStyle="#fff";

    if(c.walls[0]) drawLine(x,y,x+size,y);
    if(c.walls[1]) drawLine(x+size,y,x+size,y+size);
    if(c.walls[2]) drawLine(x,y+size,x+size,y+size);
    if(c.walls[3]) drawLine(x,y,x,y+size);
  });

  // プレイヤー
  ctx.fillStyle="lime";
  ctx.fillRect(player.x*size+5,player.y*size+5,size-10,size-10);

  // ゴール
  ctx.fillStyle="red";
  ctx.fillRect(goal.x*size+5,goal.y*size+5,size-10,size-10);

  requestAnimationFrame(draw);
}

function drawLine(x1,y1,x2,y2){
  ctx.beginPath();
  ctx.moveTo(x1,y1);
  ctx.lineTo(x2,y2);
  ctx.stroke();
}

draw();
</script>

</body>
</html>