# Ex.06 Design of a Standard Calculator
## Date:

## AIM:
To design a web application for a standard calculator with minimum five operations using JavaScript.

## DESIGN STEPS:

### Step 1:
Clone the github repository and create Django admin interface.

### Step 2:
Change settings.py file to allow request from all hosts.

### Step 3:
Use CSS for creating attractive colors.

### Step 4:
Write JavaScript program for implementing five different operations.

### Step 5:
Validate the HTML and CSS code.

### Step 6:
Publish the website in Localhost.

## PROGRAM :
```
let expression = "";
let justCalculated = false;
 
const result = document.getElementById("result");
const previous = document.getElementById("previous");
 
// Display numbers
function appendNumber(number) {
   if (justCalculated) {
       expression = "";
       justCalculated = false;
   }
 
   expression += number;
   updateDisplay();
}
 
// Display operators
function appendOperator(operator) {
   if (justCalculated) {
       justCalculated = false;
   }
 
   if (expression === "" && operator !== "-") {
       return;
   }
 
   if (/[+\-*/%]$/.test(expression)) {
       expression = expression.slice(0, -1);
   }
 
   expression += operator;
   updateDisplay();
}
 
// Add decimal point
function appendDecimal() {
   if (justCalculated) {
       expression = "";
       justCalculated = false;
   }
 
   const currentNumber = expression.split(/[+\-*/%]/).pop();
 
   if (!currentNumber.includes(".")) {
       expression += currentNumber === "" ? "0." : ".";
   }
 
   updateDisplay();
}
 
// Update calculator screen
function updateDisplay() {
   result.value = expression || "0";
}
 
// Clear calculator
function clearDisplay() {
   expression = "";
   previous.textContent = "";
   justCalculated = false;
   updateDisplay();
}
 
// Delete last character
function deleteLast() {
   if (justCalculated) {
       clearDisplay();
       return;
   }
 
   expression = expression.slice(0, -1);
   updateDisplay();
}
 
// Calculate result
function calculate() {
   if (expression === "") return;
 
   try {
       if (!/^[0-9+\-*/%.() ]+$/.test(expression)) {
           throw new Error("Invalid expression");
       }
 
       if (/[+\-*/%.]$/.test(expression)) {
           throw new Error("Incomplete expression");
       }
 
       const answer = Function(
           '"use strict"; return (' + expression + ')'
       )();
 
       if (!Number.isFinite(answer)) {
           throw new Error("Cannot divide by zero");
       }
 
       previous.textContent = expression + " =";
 
       expression = String(
           Number.parseFloat(answer.toPrecision(12))
       );
 
       result.value = expression;
       justCalculated = true;
 
   } catch (error) {
       result.value = error.message === "Cannot divide by zero"
           ? "Cannot divide by 0"
           : "Invalid Input";
 
       expression = "";
       justCalculated = true;
   }
}
 
// Keyboard support
document.addEventListener("keydown", function(event) {
   const key = event.key;
 
   if (/^[0-9]$/.test(key)) {
       appendNumber(key);
   }
   else if (["+", "-", "*", "/", "%"].includes(key)) {
       appendOperator(key);
   }
   else if (key === ".") {
       appendDecimal();
   }
   else if (key === "Enter" || key === "=") {
       calculate();
   }
   else if (key === "Backspace") {
       deleteLast();
   }
   else if (key === "Escape") {
       clearDisplay();
   }
});
```

## OUTPUT:

![alt text](<Screenshot 2026-12-03 152955.png>)
## RESULT:
The program for designing a standard calculator using HTML, CSS and JavaScript is executed successfully.
