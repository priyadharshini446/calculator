# Ex.No:06 JavaScript Calculator
## Date:7/12/2026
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
calculator.html
```
<html>
<head>
    <title>Calculator</title>
    <link rel="stylesheet" href="calculator.css">
    <script src="calculator.js" defer></script>
</head>
<body>
    <h2>PRIYADHARSHINI S - 26001904</h2>
    <div class="calculator">
        <input type="text" id="display" disabled>
        <div class="buttons">
            <button onclick="clearDisplay()">C</button>
            <button onclick="deleteLast()">DEL</button>
            <button onclick="appendValue('%')">%</button>
            <button onclick="appendValue('/')">/</button>

            <button onclick="appendValue('9')">9</button>
            <button onclick="appendValue('8')">8</button>
            <button onclick="appendValue('7')">7</button>
            <button onclick="appendValue('*')">X</button>

            <button onclick="appendValue('6')">6</button>
            <button onclick="appendValue('5')">5</button>
            <button onclick="appendValue('4')">4</button>
            <button onclick="appendValue('-')">-</button>

            <button onclick="appendValue('3')">3</button>
            <button onclick="appendValue('2')">2</button>
            <button onclick="appendValue('1')">1</button>
            <button onclick="appendValue('+')">+</button>

            <button onclick="appendValue('0')">0</button>
            <button onclick="appendValue('.')">.</button>
            <button class="equal" onclick="calculate()">=</button>
        </div>
    </div>
</body>
</html>
```

calculator.css
```
body {
    background-color: plum;
    text-align: center;
    margin: 0;
    display: flex;
    flex-direction: column;
    align-items: center;
}
h2 {
    padding: 20px;
    color: white;
}
.calculator {
    background-color: palevioletred;
    width: 300px;
    padding: 20px;
    margin-top: 50px;
}
#display {
    width: 95%;
    height: 50px;
    margin-bottom: 15px;
    font-size: 25px;
    text-align: right;
}
.buttons {
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
    gap: 10px;
}
button {
    width: 65px;
    height: 50px;
    background-color: wheat ;
    color: rgb(85, 83, 83);
    border: none;
    font-size: 18px;
}
button:hover {
    background-color: palegoldenrod;
}
.equal {
    background-color: whitesmoke;
    color: rgb(31, 30, 30);
}
.equal:hover {
    background-color: white;
}
```

calculator.js
```
function appendValue(value) {
    document.getElementById('display').value += value;
}
function clearDisplay() {
    document.getElementById('display').value = '';
}
function deleteLast() {
    let display = document.getElementById('display');
    display.value = display.value.slice(0, -1);
}
function calculate() {
    let display = document.getElementById('display');
    try {
        display.value = eval(display.value);
    }
    catch {
        display.value = 'Error';
    }
}
```



## OUTPUT
![alt text](<Screenshot (15).png>)

## RESULT

Thus, a JavaScript-based calculator was successfully designed and developed to perform basic arithmetic operations using HTML, CSS, and JavaScript.

## RESULT

Thus, a JavaScript-based calculator was successfully designed and developed to perform basic arithmetic operations using HTML, CSS, and JavaScript.
