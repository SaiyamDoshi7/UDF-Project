# Smart Calculator

A simple **menu-driven JavaScript calculator** that demonstrates using user-defined functions, recursion, control flow, and DOM manipulation to perform basic math operations in the browser.

---

## 🧮 Features

- Arithmetic operations: `+`, `-`, `*`, `/`, `%`  
- Square of a number  
- Cube of a number  
- Factorial (recursive method)  
- Even / Odd checker  
- Menu-driven UI using `prompt()` / `alert()`  
- Dynamic result display in the webpage (in a `<div>` via DOM)  
- Basic error handling (e.g., divide by zero, invalid choice)  

---

## 💡 How It Works

1. The user loads the HTML page and sees a button **“Open Calculator Menu.”**  
2. Clicking the button invokes `showMenu()`; this shows a looped prompt menu until the user exits.  
3. Based on the selected option:
   - Arithmetic: asks for two numbers and operator, calls `arithmeticCalc(num1, num2, operator)`  
   - Square / Cube: asks for one number and calls `square(num)` or `cube(num)`  
   - Factorial: asks for an integer and calls `factorialDisplay(n)` (which uses a recursive helper)  
   - Even / Odd: asks for a number and calls `evenOddDisplay(n)`  
4. The result is logged in the console and also displayed in the `<div id="output">` element in the page.  
5. The menu loop continues until the user enters `0` to exit.

---

## 🧩 Code Structure (Pseudo / Summary)

```text
index.html
  ├─ basic HTML structure, heading, `#output` div, “Open Calculator Menu” button  
  ├─ CSS: styling for body, button, output box  
  └─ <script> with JS functions:

JavaScript functions:
- arithmeticCalc(num1, num2, operator)
- square(num)
- cube(num)
- factorial(num)        ← recursive helper
- factorialDisplay(num)
- isEven(num)
- evenOddDisplay(num)
- showMenu()            ← menu loop, prompt / switch / calls to other functions

🛠️ Setup / Usage

1. Clone or download the repository

2. Open the index.html file in a web browser

3. Click “Open Calculator Menu”

4. Use the numeric menu to perform operations

5. To exit, choose 0

6. View results in the page and check the browser console for logs


Screenshots:-

<img width="1896" height="318" alt="Arithmetic Operation" src="https://github.com/user-attachments/assets/fbb57b78-af01-4170-be6b-def3525e9c1a" />

<img width="1902" height="438" alt="Cube" src="https://github.com/user-attachments/assets/ec7df8b4-1900-4dc9-b45a-ffb64c083b2b" />

<img width="1917" height="435" alt="Even cal" src="https://github.com/user-attachments/assets/bd5a304f-cd05-482f-9043-9590797c6116" />

<img width="1882" height="330" alt="Factorial" src="https://github.com/user-attachments/assets/e30e2c47-a310-43f0-8224-07e886076891" />

<img width="1883" height="322" alt="Square" src="https://github.com/user-attachments/assets/c93e40f3-6e96-473f-b090-b79faa2b3fcc" />



