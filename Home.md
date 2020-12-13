Welcome to the masters_course_test wiki!
```
class Cube {

  constructor() {
    this.startTime = this.setTime();
  }

  // 큐브 전개도
  //    2
  // 3  1  5  6
  //    4
  cube1 = [["B", "B", "B"], ["B", "B", "B"], ["B", "B", "B"]];
  cube2 = [["W", "W", "W"], ["W", "W", "W"], ["W", "W", "W"]];
  cube3 = [["O", "O", "O"], ["O", "O", "O"], ["O", "O", "O"]];
  cube4 = [["G", "G", "G"], ["G", "G", "G"], ["G", "G", "G"]];
  cube5 = [["Y", "Y", "Y"], ["Y", "Y", "Y"], ["Y", "Y", "Y"]];
  cube6 = [["R", "R", "R"], ["R", "R", "R"], ["R", "R", "R"]];

  pattern = {
    top : [[0][0], [0][1], [0][2]],
    right : [[0][2], [1][2], [2][2]],
    bottom : [[2][0], [2][1], [2][2]],
    left : [[0][0], [1][0], [2][0]],
    center : [[0][1], [1][1], [2][1]]
  }

  commandLog = [];
  apostrophe = [];

  indexCount = 0;
  moveCount = 0;

  execute(input) {
    this.commandLog = this.removeApostrophe(input).split("");

    for (let type of this.commandLog) 
      this.checkType(type);

    this.commandLog = [];
    this.apostrophe = [];
    this.indexCount = 0;
  }

  removeApostrophe(input) {
    this.apostrophe.push(input.indexOf("'"));
    const removedInput = input.replace("'", "");
    return removedInput.includes("'") ? this.removeApostrophe(removedInput) : removedInput;
  }

  printCube() {
    const order = [this.cube3, this.cube1, this.cube5, this.cube6];

    this.printSide(this.cube2);

    for (let i = 0; i<3; i++) {
      for (let cube of order)
        process.stdout.write(cube[i][0] + " " + cube[i][1] + " " + cube[i][2] + "   ");
      console.log("");
    }
    
    console.log("");

    this.printSide(this.cube4);
  }

  printSide(cube) {
    console.log("        " + cube[0].join(" "));
    console.log("        " + cube[1].join(" "));
    console.log("        " + cube[2].join(" "));
    console.log("")
  }
  
  isApostrophe() {
    return this.apostrophe.includes(this.indexCount);
  }

  isWin() { // 수정요망
    const allCube = [this.cube1, this.cube2, this.cube3, this.cube4, this.cube5, this.cube6];
    for (let cube of allCube) {
      const set = new Set(cube);
      if (set.size > 1) 
        return false;
    }
    if (this.moveCount > 0) 
      return true;
  }

  endGame() {
    console.log("경과시간: " + this.getTime());
    console.log("조작갯수: " + this.moveCount);
    if (this.isWin()) 
      console.log("축하드립니다. 뚜루루뚜루");
    else 
      console.log("이용해주셔서 감사합니다. 뚜뚜뚜");
  }
  
  checkType(type) {
    if (type === "Q") 
      return;
    else if (type === "S") 
      return this.shuffle();
    else if (!isNaN(type)) {
      for (let i = 0; i < parseInt(type, 10) - 1; i++)
        this.moveCube(this.commandLog[this.indexCount - 1]);
      this.indexCount++;
      return;
    }
    this.indexCount++;
    this.moveCube(type);
  }

  shuffle(count = 10) {
    for (let i = 0; i < count; i++) {
      const randomInt = Math.random();
      if (randomInt > 5 / 6) 
        this.moveFront();
      else if (randomInt > 4 / 6) 
        this.moveRight();
      else if (randomInt > 3 / 6) 
        this.moveUp();
      else if (randomInt > 2 / 6) 
        this.moveBack();
      else if (randomInt > 1 / 6) 
        this.moveLeft();
      else 
        this.moveDown();
    }
    console.log("S");
    this.printCube();
  }

  moveCube(type) {
    if (type === "F") 
      this.moveFront();
    else if (type === "R") 
      this.moveRight();
    else if (type === "U") 
      this.moveUp();
    else if (type === "B") 
      this.moveBack();
    else if (type === "L") 
      this.moveLeft();
    else if (type === "D") 
      this.moveDown();
    this.isApostrophe() ? console.log(type + "'") : console.log(type);
    this.printCube();
  }

  turnCube(fromCube, fromIndex, toCube, toIndex) { //수정요망
    for (let i = 0; i < fromIndex.length; i++) 
      fromCube[fromIndex[i]] = toCube[toIndex[i]];
  }

  turnSide(cube, isReverse) { //수정요망
    const arr = [...cube];
    console.log(this.pattern.top)
    const cubeOrder = [...this.pattern.top, [1][0], [1][1], [1][2], ...this.pattern.bottom];
    const reversedOrder = [...this.pattern.right, [0][1], [1][1], [2][1], ...this.pattern.left];
    const turnedOrder = [...reversedOrder].reverse();
    isReverse ? this.turnCube(cube, cubeOrder, arr, reversedOrder) : this.turnCube(cube, cubeOrder, arr, turnedOrder)
  }

  turnEdge(...rest) { //수정요망
    const arr = [];
    this.turnCube(arr, [0,1,2], ...rest[0])

    for(let i=0; i<3; i++)
      this.turnCube(...rest[i], ...rest[i+1])

    this.turnCube(...rest[3], arr, [0,1,2])
  }
  // 이하 수정요망
  moveUp() {
    this.moveCount++;
    this.turnSide(this.cube2, this.isApostrophe());
    const arr1 = [this.cube1, this.pattern.top];
    const arr2 = [this.cube3, this.pattern.top];
    const arr3 = [this.cube6, this.pattern.top];
    const arr4 = [this.cube5, this.pattern.top];
    this.isApostrophe() ? this.turnEdge(arr1,arr2,arr3,arr4) : this.turnEdge(arr1,arr4,arr3,arr2)
  }

  moveFront() {
    this.moveCount++;
    this.turnSide(this.cube1, this.isApostrophe());
    const arr1 = [this.cube2, [6,7,8]];
    const arr2 = [this.cube5, [0,3,6]];
    const arr3 = [this.cube4, [2,1,0]];
    const arr4 = [this.cube3, [8,5,2]];
    this.isApostrophe() ? this.turnEdge(arr1,arr2,arr3,arr4) : this.turnEdge(arr1,arr4,arr3,arr2)
  }

  moveRight() {
    this.moveCount++;
    this.turnSide(this.cube5, this.isApostrophe());
    const arr1 = [this.cube1, [2,5,8]];
    const arr2 = [this.cube2, [2,5,8]];
    const arr3 = [this.cube6, [6,3,0]];
    const arr4 = [this.cube4, [2,5,8]];
    this.isApostrophe() ? this.turnEdge(arr1,arr2,arr3,arr4) : this.turnEdge(arr1,arr4,arr3,arr2)
  }

  moveLeft() {
    this.moveCount++;
    this.turnSide(this.cube3, this.isApostrophe());
    const arr1 = [this.cube1, [0,3,6]];
    const arr2 = [this.cube4, [0,3,6]];
    const arr3 = [this.cube6, [8,5,2]];
    const arr4 = [this.cube2, [0,3,6]];
    this.isApostrophe() ? this.turnEdge(arr1,arr2,arr3,arr4) : this.turnEdge(arr1,arr4,arr3,arr2)
  }

  moveBack() {
    this.moveCount++;
    this.turnSide(this.cube6, this.isApostrophe());
    const arr1 = [this.cube2, [0,1,2]];
    const arr2 = [this.cube3, [6,3,0]];
    const arr3 = [this.cube4, [8,7,6]];
    const arr4 = [this.cube5, [2,5,8]];
    this.isApostrophe() ? this.turnEdge(arr1,arr2,arr3,arr4) : this.turnEdge(arr1,arr4,arr3,arr2)
  }

  moveDown() {
    this.moveCount++;
    this.turnSide(this.cube4, this.isApostrophe());
    const arr1 = [this.cube1, [6,7,8]];
    const arr2 = [this.cube5, [6,7,8]];
    const arr3 = [this.cube6, [6,7,8]];
    const arr4 = [this.cube3, [6,7,8]];
    this.isApostrophe() ? this.turnEdge(arr1,arr2,arr3,arr4) : this.turnEdge(arr1,arr4,arr3,arr2)
  }

  setTime() {
    return Date.now();
  }

  getTime() {
    const time = (Date.now() - this.startTime) / 1000;
    let minute = Math.floor(time / 60);
    let second = Math.floor((time / 60 - minute) * 60);
    minute = minute.toString().length === 1 ? "0" + minute : minute;
    second = second.toString().length === 1 ? "0" + second : second;
    return `${minute}:${second}`;
  }
}

const cube = new Cube();

const readline = require("readline");
const rl = readline.createInterface({
  input: process.stdin,
  output: process.stdout,
  prompt: "CUBE>",
});

cube.printCube();
rl.prompt();
rl.on("line", function (line) {
  cube.execute(line);
  if (line.includes(`Q`) || cube.isWin()) {
    cube.endGame();
    rl.close();
  }
  rl.prompt();
}).on("close", function () {
  process.exit();
});

cube.execute("U")
```