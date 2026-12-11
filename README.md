Всем кискам "Пис!" - я из НИТУ МИСИС

# calc-555
calc-555

<details>
  <summary><b>Нажмите, чтобы развернуть текст</b></summary><br>
   
Чтобы автоматизировать подбор резисторов и конденсаторов, был разработан веб-калькулятор и развернут на **GitHub Pages**.

**Функционал калькулятора:**
1. Расчет выходной частоты ($f$) по заданным номиналам $R_a$, $R_b$ и $C$.
2. Обратный расчет номиналов резисторов под нужную частоту ноты и коэффициент заполнения ($D$).
3. Расчет коэффициента заполнения импульсов.

[**Калькулятор**](https://meyriska.github.io/PiezoOrchestra/ "Тык")

<p align="center">
<img src="media/2.1.gif" width="500">
</p>


Дополнительно на библиотеке `p5.js` была написана интерактивная визуализация широтно-импульсной модуляции (ШИМ). С помощью ползунка можно менять коэффициент заполнения (Duty Cycle) и в реальном времени наблюдать, как меняется форма прямоугольного сигнала и яркость виртуального светодиода.

<details>
<summary>Посмотреть исходный код анимации ШИМ (p5.js)</summary>

```javascript
let n = 10;
let amp = 50;
let dutyCycle = 0.5;
let dutyPercent = dutyCycle * 100;
let step = 0.005;

function setup() {
  createCanvas(windowWidth, windowHeight);
  strokeWeight(2);
  slider = createSlider();
}

function draw() {
  background(27, 27, 27); 

  push();
  dutyCycle = slider.value() / 100;
  pop();
  
  push(); 
  let offset = 0;
  let originX = offset;
  let originY = height / 2 + amp;

  stroke(255, 255, 255, 30);
  strokeWeight(1);
  for (let x = originX; x < width; x += width / n) {
    line(x, 0, x, height);
  }
  
  stroke(0, 150, 255);
  strokeWeight(4);
  line(originX, originY, width - 20, originY);
  triangle(width - 20, originY - 5, width - 20, originY + 5, width - 10, originY);
  line(originX, originY, originX, 20);
  triangle(originX - 5, 20, originX + 5, 20, originX, 10);
  pop();

  let period = width / n;
  let pulseWidth = period * dutyCycle;

  dutyCycle += step;
  if (dutyCycle > 1 || dutyCycle < 0) {
    step = -step; 
  }
  
  push();
  translate(0, height / 2);
  stroke(0, 255, 200);
  beginShape();
  let x = 0;
  for (let i = 0; i < n; i++) {
    vertex(x, -50);
    x += pulseWidth;
    vertex(x, -50);
    vertex(x, 50);
    x += (period - pulseWidth);
    vertex(x, 50);
    if (i < n - 1) {
      vertex(x, -50);
    }
  }
  endShape();
  pop();
  
  noStroke();
  fill(255);
  textSize(24);
  textAlign(CENTER);
  text("Duty Cycle: " + nf(dutyCycle * 100, 0, 1) + "%", width / 2, height * 0.7);

  fill(255, 0, 255, dutyCycle * 255);
  stroke(138, 43, 226);
  strokeWeight(2);
  ellipse(width / 2, height * 0.85, 80);
}
```
</details>

</details>
