# Ex04 Simple Calculator - React Project
## Date:01-12-2026
## Name : Logapriya A
## Reg No :212225040202

## AIM
To  develop a Simple Calculator using React.js with clean and responsive design, ensuring a smooth user experience across different screen sizes.

## ALGORITHM
### STEP 1
Create a React App.

### STEP 2
Open a terminal and run:
  <ul><li>npx create-react-app simple-calculator</li>
  <li>cd simple-calculator</li>
  <li>npm start</li></ul>

### STEP 3
Inside the src/ folder, create a new file Calculator.js and define the basic structure.

### STEP 4
Plan the UI: Display screen, number buttons (0-9), operators (+, -, *, /), clear (C), and equal (=).

### STEP 5
Create a new file Calculator.css in src/ and add the styling.

### STEP 6
Open src/App.js and modify it.

### STEP 7
Start the development server.
  npm start

### STEP 8
Open http://localhost:3000/ in the browser.

### STEP 9
Test the calculator by entering numbers and operations.

### STEP 10
Fix styling issues and refine content placement.

### STEP 11
Deploy the website.

### STEP 12
Upload to GitHub Pages for free hosting.

## PROGRAM
```
Calculator.js


import React, { useState } from 'react';
import './Calculator.css';

function Calculator() {
  const [display, setDisplay] = useState('');

  const handleClick = (value) => {
    setDisplay(display + value);
  };

  const clearDisplay = () => {
    setDisplay('');
  };

  const calculate = () => {
    try {
      if (!/^[0-9+\-*/.() ]+$/.test(display)) {
        throw new Error('Invalid expression');
      }

      const result = Function('"use strict"; return (' + display + ')')();

      if (!Number.isFinite(result)) {
        throw new Error('Invalid calculation');
      }

      setDisplay(String(result));
    } catch {
      setDisplay('Error');
    }
  };

  const buttons = [
    '7', '8', '9', '/',
    '4', '5', '6', '*',
    '1', '2', '3', '-',
    '0', '.', 'C', '+'
  ];

  return (
    <div className="calculator">
      <h2>Simple Calculator</h2>

      <input
        type="text"
        className="display"
        value={display}
        readOnly
      />

      <div className="buttons">
        {buttons.map((btn) => (
          <button
            key={btn}
            onClick={() =>
              btn === 'C'
                ? clearDisplay()
                : handleClick(btn)
            }
            className={['+', '-', '*', '/'].includes(btn)
              ? 'operator'
              : btn === 'C' ? 'clear' : ''}
          >
            {btn}
          </button>
        ))}

        <button className="equal" onClick={calculate}>
          =
        </button>
      </div>
    </div>
  );
}

export default Calculator;

Calculator.css


body {
  margin: 0;
  font-family: Arial, sans-serif;
  background: #e8eef5;
}

.calculator {
  width: 320px;
  margin: 70px auto;
  padding: 20px;
  background: white;
  border-radius: 15px;
  box-shadow: 0 5px 15px rgba(0,0,0,0.2);
  text-align: center;
}

.calculator h2 {
  color: #333;
}

.display {
  width: 95%;
  height: 50px;
  margin-bottom: 15px;
  font-size: 24px;
  text-align: right;
  padding: 5px;
  border: 1px solid #ccc;
  border-radius: 5px;
}

.buttons {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 10px;
}

button {
  height: 55px;
  font-size: 20px;
  border: none;
  border-radius: 8px;
  background: #dce3eb;
  cursor: pointer;
}

button:hover {
  background: #bfcbd8;
}

.operator {
  background: #80bfff;
}

.clear {
  background: #ff7777;
  color: white;
}

.equal {
  grid-column: span 4;
  background: #28a745;
  color: white;
}

@media (max-width: 400px) {
  .calculator {
    width: 85%;
    margin: 40px auto;
  }
}
 app.js

 import React from 'react';
import Calculator from './Calculator';

function App() {
  return (
    <div>
      <Calculator />
    </div>
  );
}

export default App;
```


## OUTPUT
![alt text](<Screenshot 2026-12-01 141334.png>)

## RESULT
The program for developing a simple calculator in React.js is executed successfully.
