<div class="inventory">
  <h2>INVENTORY</h2>
  <div class="section-title">BACKPACK</div>
  <div class="grid" id="backpack"></div>
  <div class="section-title">HOTBAR</div>
  <div class="grid" id="hotbar"></div>
  <div class="actions">
    <button onclick="useItem()">Equip</button>
    <button onclick="dropItem()">Drop</button>
    <button onclick="addItem()">Collect</button>
  </div>
  <div class="info" id="info">Select an item</div>
</div>

<style>
.inventory {
  max-width:520px;
  margin:auto;
  padding:18px;
  background:#292d32;
  color:white;
  border:2px solid #77716a;
  border-radius:12px;
  font-family:Arial,sans-serif;
}
.inventory h2 {text-align:center;letter-spacing:3px}
.section-title {
  margin:18px 0 9px;
  color:#c7ae83;
  font-size:13px;
  letter-spacing:2px;
}
.grid {
  display:grid;
  grid-template-columns:repeat(9,1fr);
  gap:5px;
}
.slot {
  aspect-ratio:1;
  background:#41464d;
  border:2px solid #62666b;
  border-radius:5px;
  display:flex;
  flex-direction:column;
  align-items:center;
  justify-content:center;
  position:relative;
  font-size:clamp(18px,5vw,27px);
  cursor:pointer;
  user-select:none;
}
.slot.selected {
  border-color:#e5c17b;
  background:#62553b;
}
.count {
  position:absolute;
  bottom:2px;
  right:4px;
  font-size:10px;
}
.name {font-size:8px;color:#ddd}
.actions {text-align:center;margin-top:15px}
.actions button {
  background:#756044;
  color:white;
  border:1px solid #c4a77b;
  border-radius:6px;
  padding:10px 14px;
  margin:4px;
}
.info {
  text-align:center;
  min-height:25px;
  color:#e0c99e;
  margin-top:12px;
}
</style>

<script>
const items = [
  {name:"Wood",icon:"🪵",count:32},
  {name:"Stone",icon:"🪨",count:18},
  {name:"Iron",icon:"⛓️",count:12},
  {name:"Sword",icon:"⚔️",count:1},
  {name:"Axe",icon:"🪓",count:1},
  {name:"Pickaxe",icon:"⛏️",count:1},
  {name:"Potion",icon:"🧪",count:4},
  {name:"Crystal",icon:"💎",count:5},
  {name:"Shield",icon:"🛡️",count:1}
];

let slots=Array(36).fill(null);
let hotbar=Array(9).fill(null);
let selected=null;
let active=null;

items.forEach((item,i)=>slots[i]=item);

function render(){
  draw("backpack",slots,"b");
  draw("hotbar",hotbar,"h");
}

function draw(id,array,type){
  const grid=document.getElementById(id);
  grid.innerHTML="";
  array.forEach((item,i)=>{
    const div=document.createElement("div");
    div.className="slot"+(selected===type+i?" selected":"");
    if(item){
      div.innerHTML=`${item.icon}
      <span class="count">${item.count}</span>
      <span class="name">${item.name}</span>`;
    }
    div.onclick=()=>select(type,i);
    grid.appendChild(div);
  });
}

function select(type,i){
  const array=type==="b"?slots:hotbar;
  const key=type+i;
  if(selected===null){
    if(!array[i])return;
    selected=key;
  }else{
    const oldType=selected[0];
    const oldIndex=Number(selected.slice(1));
    const oldArray=oldType==="b"?slots:hotbar;
    [oldArray[oldIndex],array[i]]=[array[i],oldArray[oldIndex]];
    selected=null;
  }
  render();
}

function useItem(){
  if(!selected)return;
  const array=selected[0]==="b"?slots:hotbar;
  const item=array[Number(selected.slice(1))];
  if(!item)return;
  active=item.name;
  document.getElementById("info").textContent="Equipped: "+item.name;
}

function dropItem(){
  if(!selected)return;
  const array=selected[0]==="b"?slots:hotbar;
  array[Number(selected.slice(1))]=null;
  selected=null;
  render();
  document.getElementById("info").textContent="Item dropped";
}

function addItem(){
  const item={name:"Wood",icon:"🪵",count:1};
  let slot=slots.findIndex(x=>x&&x.name===item.name&&x.count<64);
  if(slot!==-1){
    slots[slot].count++;
  }else{
    slot=slots.findIndex(x=>x===null);
    if(slot===-1){
      document.getElementById("info").textContent="Inventory full!";
      return;
    }
    slots[slot]=item;
  }
  render();
  document.getElementById("info").textContent="Collected Wood!";
}

render();
</script>
