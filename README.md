# Ex.No:06 JavaScript Calculator
## Date:3/12/2026
## AIM

To design and develop a simple calculator using HTML, CSS, and JavaScript to perform basic arithmetic operations such as addition, subtraction, multiplication, and division.

## ALGORITHM

1. Create an HTML page to design the calculator interface.
2. Create a display field to show the numbers and calculation results.
3. Create buttons for digits from 0 to 9 and arithmetic operators.
4. Use CSS to arrange and style the calculator buttons and display.
5. Write JavaScript functions to handle button clicks.
6. Store the entered numbers and operators in the calculator display.
7. Use JavaScript to evaluate the arithmetic expression.
8. Display the calculated result on the calculator screen.
9. Provide a clear button to reset the calculator.
10. Test the calculator with different arithmetic operations.

## PROGRAM
~~~
<!DOCTYPE html>
<html>
<head>
<title>JavaScript Calculator</title>

<style>
body {
    background: #222;
    font-family: Arial;
    display: flex;
    justify-content: center;
    align-items: center;
    height: 100vh;
}

.calculator {
    background: #333;
    padding: 20px;
    border-radius: 20px;
    width: 300px;
}

#display {
    width: 100%;
    height: 65px;
    border: none;
    background: #eee;
    border-radius: 10px;
    font-size: 30px;
    text-align: right;
    margin-bottom: 15px;
    box-sizing: border-box;
    padding: 10px;
}

.buttons {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 10px;
}

button {
    height: 60px;
    border: none;
    border-radius: 12px;
    font-size: 22px;
    cursor: pointer;
    background: #555;
    color: white;
}

.operator {
    background: orange;
}

.clear {
    background: #e74c3c;
}

.equal {
    background: green;
}
</style>
</head>

<body>

<div class="calculator">

<h2 style="color:white;text-align:center;">
Calculator
</h2>

<input type="text" id="display" readonly>

<div class="buttons">

<button class="clear" onclick="clearDisplay()">AC</button>
<button onclick="deleteLast()">DEL</button>
<button class="operator" onclick="addValue('%')">%</button>
<button class="operator" onclick="addValue('/')">÷</button>

<button onclick="addValue('7')">7</button>
<button onclick="addValue('8')">8</button>
<button onclick="addValue('9')">9</button>
<button class="operator" onclick="addValue('*')">×</button>

<button onclick="addValue('4')">4</button>
<button onclick="addValue('5')">5</button>
<button onclick="addValue('6')">6</button>
<button class="operator" onclick="addValue('-')">−</button>

<button onclick="addValue('1')">1</button>
<button onclick="addValue('2')">2</button>
<button onclick="addValue('3')">3</button>
<button class="operator" onclick="addValue('+')">+</button>

<button onclick="addValue('00')">00</button>
<button onclick="addValue('0')">0</button>
<button onclick="addValue('.')">.</button>
<button class="equal" onclick="calculate()">=</button>

</div>
</div>

<script>

function addValue(value) {
    document.getElementById("display").value += value;
}

function clearDisplay() {
    document.getElementById("display").value = "";
}

function deleteLast() {
    let display = document.getElementById("display");
    display.value = display.value.slice(0, -1);
}

function calculate() {
    let display = document.getElementById("display");

    try {
        if (!/^[0-9+\-*/%.() ]+$/.test(display.value)) {
            throw new Error();
        }
        display.value = Function('"use strict"; return (' + display.value + ')')();
        if (!Number.isFinite(Number(display.value))) {
            display.value = "Error";
        }
    }
    catch {
        display.value = "Error";
    }
}

</script>

</body>
</html>
~~~
## OUTPUT


<img width="372" height="515" alt="Screenshot 2026-12-03 174708" src="https://github.com/user-attachments/assets/21477384-c4e1-49f4-8928-2c97a0c15a5a" />
<img width="332" height="511" alt="Screenshot 2026-12-03 174838" src="https://github.com/user-attachments/assets/a6413878-b359-4885-aefa-9785c2694868" />



## RESULT

Thus, a JavaScript-based calculator was successfully designed and developed to perform basic arithmetic operations using HTML, CSS, and JavaScript.

## RESULT

Thus, a JavaScript-based calculator was successfully designed and developed to perform basic arithmetic operations using HTML, CSS, and JavaScript.
