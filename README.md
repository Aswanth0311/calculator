# Ex.No:06 JavaScript Calculator
## Date: 4/12/2026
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

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>JavaScript Calculator</title>
<style>
:root {
  box-sizing: border-box;
  padding-top: env(safe-area-inset-top, 0px);
  padding-bottom: env(safe-area-inset-bottom, 0px);
  --bg: #e9edf2;
  --body: #f7f9fb;
  --screen: #1f2a37;
  --screen-text: #f4f7fa;
  --screen-sub: #8fa1b5;
  --key: #ffffff;
  --key-text: #1f2a37;
  --op: #dfe7f1;
  --op-text: #1b5fb8;
  --accent: #1b5fb8;
  --accent-text: #ffffff;
  --danger: #c93b3b;
  --shadow: rgba(31, 42, 55, .18);
  color-scheme: light;
}
@media (prefers-color-scheme: dark) {
  :root:not([data-theme="light"]) {
    --bg: #12171d; --body: #1b222b; --screen: #0d1116; --screen-text: #f4f7fa;
    --screen-sub: #7d8ea3; --key: #28313c; --key-text: #eef2f6; --op: #33404f;
    --op-text: #8bb8f5; --accent: #4a8fe7; --accent-text: #0d1116; --danger: #e86b6b;
    --shadow: rgba(0, 0, 0, .5); color-scheme: dark;
  }
}
:root[data-theme="dark"] {
  --bg: #12171d; --body: #1b222b; --screen: #0d1116; --screen-text: #f4f7fa;
  --screen-sub: #7d8ea3; --key: #28313c; --key-text: #eef2f6; --op: #33404f;
  --op-text: #8bb8f5; --accent: #4a8fe7; --accent-text: #0d1116; --danger: #e86b6b;
  --shadow: rgba(0, 0, 0, .5); color-scheme: dark;
}
*, *::before, *::after { box-sizing: inherit; }
html, body { height: 100%; margin: 0; }
body {
  background: var(--bg);
  color: var(--key-text);
  font-family: "Segoe UI", system-ui, -apple-system, Roboto, Arial, sans-serif;
  display: flex; align-items: center; justify-content: center;
  padding: 16px;
}
.calc {
  width: 100%; max-width: 360px;
  background: var(--body);
  border-radius: 24px;
  padding: 18px;
  box-shadow: 0 18px 40px var(--shadow);
}
.screen {
  background: var(--screen);
  border-radius: 16px;
  padding: 16px 18px;
  margin-bottom: 16px;
  min-height: 108px;
  display: flex; flex-direction: column; justify-content: flex-end; align-items: flex-end;
  overflow: hidden;
}
.expr { color: var(--screen-sub); font-size: 1rem; min-height: 1.4em; word-break: break-all; text-align: right; }
.result { color: var(--screen-text); font-size: 2.4rem; font-weight: 600; line-height: 1.2; word-break: break-all; text-align: right; font-variant-numeric: tabular-nums; }
.result.error { color: var(--danger); font-size: 1.5rem; }
.keys { display: grid; grid-template-columns: repeat(4, 1fr); gap: 10px; }
button {
  font: inherit; font-size: 1.3rem; font-weight: 500;
  border: 0; border-radius: 14px; height: 60px; cursor: pointer;
  background: var(--key); color: var(--key-text);
  box-shadow: 0 2px 0 var(--shadow);
  transition: transform .08s ease, filter .15s ease;
}
button:hover { filter: brightness(.96); }
button:active { transform: translateY(2px); box-shadow: none; }
button:focus-visible { outline: 3px solid var(--accent); outline-offset: 2px; }
.op { background: var(--op); color: var(--op-text); font-size: 1.5rem; }
.fn { background: var(--op); color: var(--danger); }
.eq { background: var(--accent); color: var(--accent-text); grid-row: span 2; height: auto; font-size: 1.8rem; }
.zero { grid-column: span 2; }
@media (prefers-reduced-motion: reduce) { button { transition: none; } }
</style>
</head>
<body>
<main class="calc" aria-label="Calculator">
  <div class="screen" aria-live="polite">
    <div class="expr" id="expr"></div>
    <div class="result" id="result">0</div>
  </div>
  <div class="keys">
    <button class="fn" data-action="clear" aria-label="Clear">C</button>
    <button class="fn" data-action="delete" aria-label="Delete">DEL</button>
    <button class="op" data-op="÷" aria-label="Divide">÷</button>
    <button class="op" data-op="×" aria-label="Multiply">×</button>

    <button data-num="7">7</button>
    <button data-num="8">8</button>
    <button data-num="9">9</button>
    <button class="op" data-op="−" aria-label="Subtract">−</button>

    <button data-num="4">4</button>
    <button data-num="5">5</button>
    <button data-num="6">6</button>
    <button class="op" data-op="+" aria-label="Add">+</button>

    <button data-num="1">1</button>
    <button data-num="2">2</button>
    <button data-num="3">3</button>
    <button class="eq" data-action="equals" aria-label="Equals">=</button>

    <button class="zero" data-num="0">0</button>
    <button data-num=".">.</button>
  </div>
</main>

<script>
(function () {
  var exprEl = document.getElementById("expr");
  var resEl = document.getElementById("result");

  var current = "0";      // number being typed
  var previous = null;    // left operand
  var operator = null;    // pending operator
  var justEvaluated = false;
  var hasError = false;

  function format(n) {
    if (!isFinite(n)) return "Error";
    var s = String(parseFloat(n.toPrecision(12)));
    return s;
  }

  function render() {
    resEl.classList.toggle("error", hasError);
    resEl.textContent = current;
    exprEl.textContent = (previous !== null && operator) ? previous + " " + operator : "";
  }

  function reset() {
    current = "0"; previous = null; operator = null;
    justEvaluated = false; hasError = false;
    render();
  }

  function showError(msg) {
    hasError = true;
    current = msg;
    previous = null; operator = null;
    exprEl.textContent = "";
    resEl.classList.add("error");
    resEl.textContent = msg;
  }

  function inputNum(d) {
    if (hasError) reset();
    if (justEvaluated) { current = "0"; justEvaluated = false; }
    if (d === ".") {
      if (current.indexOf(".") !== -1) return;
      current += ".";
    } else if (current === "0") {
      current = d;
    } else {
      if (current.replace(/[-.]/g, "").length >= 14) return;
      current += d;
    }
    render();
  }

  function compute(a, b, op) {
    switch (op) {
      case "+": return a + b;
      case "−": return a - b;
      case "×": return a * b;
      case "÷": return b === 0 ? null : a / b;
    }
    return b;
  }

  function inputOp(op) {
    if (hasError) return;
    if (operator && !justEvaluated && previous !== null) {
      if (!evaluate(true)) return;
    }
    previous = current;
    operator = op;
    justEvaluated = false;
    exprEl.textContent = previous + " " + operator;
    current = "0";
    resEl.textContent = previous;
  }

  function evaluate(chained) {
    if (hasError || operator === null || previous === null) return false;
    var a = parseFloat(previous), b = parseFloat(current);
    var r = compute(a, b, operator);
    if (r === null) { showError("Cannot divide by zero"); return false; }
    var shownExpr = previous + " " + operator + " " + current + (chained ? "" : " =");
    current = format(r);
    if (current === "Error") { showError("Invalid result"); return false; }
    previous = null; operator = null;
    if (!chained) justEvaluated = true;
    resEl.textContent = current;
    exprEl.textContent = chained ? "" : shownExpr;
    return true;
  }

  function del() {
    if (hasError) { reset(); return; }
    if (justEvaluated) { reset(); return; }
    current = current.length > 1 ? current.slice(0, -1) : "0";
    resEl.textContent = current;
  }

  document.querySelector(".keys").addEventListener("click", function (e) {
    var b = e.target.closest("button");
    if (!b) return;
    if (b.dataset.num !== undefined) inputNum(b.dataset.num);
    else if (b.dataset.op) inputOp(b.dataset.op);
    else if (b.dataset.action === "clear") reset();
    else if (b.dataset.action === "delete") del();
    else if (b.dataset.action === "equals") evaluate(false);
  });

  document.addEventListener("keydown", function (e) {
    var k = e.key;
    if (/^[0-9.]$/.test(k)) inputNum(k);
    else if (k === "+") inputOp("+");
    else if (k === "-") inputOp("−");
    else if (k === "*") inputOp("×");
    else if (k === "/") { e.preventDefault(); inputOp("÷"); }
    else if (k === "Enter" || k === "=") { e.preventDefault(); evaluate(false); }
    else if (k === "Backspace") del();
    else if (k === "Escape" || k.toLowerCase() === "c") reset();
  });

  render();
})();
</script>
</body>
</html>

## OUTPUT
<img width="1910" height="933" alt="Screenshot 2026-12-04 173025" src="https://github.com/user-attachments/assets/1332a1fb-1907-4cc3-9262-92218cc0913a" />


## RESULT

Thus, a JavaScript-based calculator was successfully designed and developed to perform basic arithmetic operations using HTML, CSS, and JavaScript.

## RESULT

Thus, a JavaScript-based calculator was successfully designed and developed to perform basic arithmetic operations using HTML, CSS, and JavaScript.
