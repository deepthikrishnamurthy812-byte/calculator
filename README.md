# Ex.No:06 JavaScript Calculator
## Date: 18.12.2026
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
```

<!DOCTYPE html>
<html>
<head>
    <title>Calculator</title>

    <style>
        body {
            background-color: #0f172a;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            font-family: Arial, sans-serif;
        }

        .calculator {
            background-color: #1e293b;
            padding: 35px;
            border-radius: 25px;
            width: 500px;
        }

        #display {
            width: 100%;
            height: 90px;
            background-color: #0f172a;
            border: none;
            border-radius: 15px;
            color: #38bdf8;
            font-size: 40px;
            text-align: right;
            padding: 10px;
            box-sizing: border-box;
            margin-bottom: 30px;
        }

        .buttons {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 18px;
        }

        button {
            height: 95px;
            border: none;
            border-radius: 20px;
            background-color: #334155;
            color: white;
            font-size: 30px;
            font-weight: bold;
            cursor: pointer;
        }

        button:hover {
            opacity: 0.8;
        }

        .operator {
            background-color: #f97316;
        }

        .clear {
            background-color: #ef4444;
        }

        .equal {
            background-color: #10b981;
        }
    </style>
</head>

<body>

    <div class="calculator">

        <input type="text" id="display" readonly>

        <div class="buttons">

            <button class="clear" onclick="clearDisplay()">AC</button>
            <button class="operator" onclick="append('/')">/</button>
            <button class="operator" onclick="append('*')">*</button>
            <button class="operator" onclick="append('-')">-</button>

            <button onclick="append('7')">7</button>
            <button onclick="append('8')">8</button>
            <button onclick="append('9')">9</button>
            <button class="operator" onclick="append('+')">+</button>

            <button onclick="append('4')">4</button>
            <button onclick="append('5')">5</button>
            <button onclick="append('6')">6</button>
            <button class="equal" onclick="calculate()">=</button>

            <button onclick="append('1')">1</button>
            <button onclick="append('2')">2</button>
            <button onclick="append('3')">3</button>
            <button onclick="append('0')">0</button>

        </div>
    </div>

    <script>

        function append(value) {
            document.getElementById("display").value += value;
        }

        function clearDisplay() {
            document.getElementById("display").value = "";
        }

        function calculate() {
            let expression = document.getElementById("display").value;

            try {
                if (!/^[0-9+\-*/.() ]+$/.test(expression)) {
                    throw new Error("Invalid expression");
                }

                let result = eval(expression);

                if (!Number.isFinite(result)) {
                    throw new Error("Invalid calculation");
                }

                document.getElementById("display").value = result;

            } catch (error) {
                document.getElementById("display").value = "Error";
            }
        }

    </script>

</body>
</html>

```

## OUTPUT
![alt text](<Screenshot 2026-12-18 213736.png>)

## RESULT

Thus, a JavaScript-based calculator was successfully designed and developed to perform basic arithmetic operations using HTML, CSS, and JavaScript.


