# Shadow-
My calculator app 
Here's the full code for the calculator app again – it's the same complete HTML document I shared at the start. Just copy it into a .html file and open it, or paste it into any online HTML runner.

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Calculator</title>
    <style>
        /* ─── Reset & Base ─── */
        *,
        *::before,
        *::after {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }

        body {
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
            background: #1a1a2e;
            user-select: none;
        }

        /* ─── Calculator Shell ─── */
        .calculator {
            width: 360px;
            background: #16213e;
            border-radius: 28px;
            padding: 24px 20px 28px;
            box-shadow:
                0 20px 60px rgba(0, 0, 0, 0.6),
                inset 0 1px 2px rgba(255, 255, 255, 0.06);
            transition: box-shadow 0.2s;
        }

        /* ─── Display ─── */
        .display {
            background: #0f0f23;
            border-radius: 18px;
            padding: 18px 24px 16px;
            margin-bottom: 20px;
            text-align: right;
            min-height: 110px;
            display: flex;
            flex-direction: column;
            justify-content: flex-end;
            box-shadow: inset 0 4px 12px rgba(0, 0, 0, 0.5);
        }

        .display .expression {
            font-size: 18px;
            color: #8888aa;
            min-height: 28px;
            word-break: break-all;
            line-height: 1.4;
            font-weight: 400;
            letter-spacing: 0.3px;
            transition: color 0.15s;
        }

        .display .result {
            font-size: 48px;
            font-weight: 600;
            color: #f0f0ff;
            line-height: 1.2;
            min-height: 58px;
            transition: color 0.15s;
            letter-spacing: -0.5px;
            overflow: hidden;
            text-overflow: ellipsis;
            white-space: nowrap;
        }

        .display .result.error {
            color: #ff6b6b;
            font-size: 28px;
        }

        /* ─── Buttons Grid ─── */
        .buttons {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 14px;
        }

        /* ─── Button Styles ─── */
        .btn {
            padding: 18px 0;
            font-size: 26px;
            font-weight: 500;
            border: none;
            border-radius: 16px;
            cursor: pointer;
            transition: all 0.12s ease;
            background: #1e2a4a;
            color: #d0d8f0;
            box-shadow:
                0 4px 0 #0d1428,
                0 6px 12px rgba(0, 0, 0, 0.3);
            font-family: inherit;
            letter-spacing: 0.3px;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        .btn:active {
            transform: translateY(4px);
            box-shadow: 0 1px 0 #0d1428;
        }

        /* Number buttons */
        .btn-number {
            background: #1e2a4a;
            color: #d0d8f0;
        }
        .btn-number:hover {
            background: #26375e;
        }

        /* Operator buttons */
        .btn-operator {
            background: #2a1f4a;
            color: #b8a0f0;
        }
        .btn-operator:hover {
            background: #382a5e;
        }

        /* Function buttons (AC, %, ±) */
        .btn-function {
            background: #1a2840;
            color: #80b0e0;
        }
        .btn-function:hover {
            background: #253a5a;
        }

        /* Equals button — accent */
        .btn-equals {
            background: #7c4dff;
            color: #ffffff;
            box-shadow:
                0 4px 0 #4a2a99,
                0 6px 16px rgba(124, 77, 255, 0.35);
        }
        .btn-equals:hover {
            background: #8e5fff;
        }
        .btn-equals:active {
            box-shadow: 0 1px 0 #4a2a99;
        }

        /* Span 2 columns */
        .btn-zero {
            grid-column: span 2;
        }

        /* ─── Responsive ─── */
        @media (max-width: 400px) {
            .calculator {
                width: 94%;
                padding: 18px 14px 20px;
                border-radius: 22px;
            }
            .display .result {
                font-size: 38px;
                min-height: 48px;
            }
            .display .expression {
                font-size: 16px;
            }
            .btn {
                font-size: 22px;
                padding: 16px 0;
                border-radius: 14px;
            }
            .buttons {
                gap: 10px;
            }
        }

        @media (max-width: 340px) {
            .btn {
                font-size: 18px;
                padding: 14px 0;
            }
            .display .result {
                font-size: 30px;
            }
            .buttons {
                gap: 8px;
            }
        }

        /* ─── Keyboard hint ─── */
        .keyboard-hint {
            text-align: center;
            color: #3a3a5a;
            font-size: 11px;
            margin-top: 16px;
            letter-spacing: 0.5px;
            opacity: 0.6;
        }
    </style>
</head>
<body>

    <div class="calculator" role="application" aria-label="Calculator">

        <!-- Display -->
        <div class="display">
            <div class="expression" id="expression" aria-live="polite"></div>
            <div class="result" id="result" aria-live="assertive">0</div>
        </div>

        <!-- Buttons -->
        <div class="buttons">

            <!-- Row 1 -->
            <button class="btn btn-function" data-action="clear">AC</button>
            <button class="btn btn-function" data-action="sign">±</button>
            <button class="btn btn-function" data-action="percent">%</button>
            <button class="btn btn-operator" data-action="operator" data-value="÷">÷</button>

            <!-- Row 2 -->
            <button class="btn btn-number" data-action="digit" data-value="7">7</button>
            <button class="btn btn-number" data-action="digit" data-value="8">8</button>
            <button class="btn btn-number" data-action="digit" data-value="9">9</button>
            <button class="btn btn-operator" data-action="operator" data-value="×">×</button>

            <!-- Row 3 -->
            <button class="btn btn-number" data-action="digit" data-value="4">4</button>
            <button class="btn btn-number" data-action="digit" data-value="5">5</button>
            <button class="btn btn-number" data-action="digit" data-value="6">6</button>
            <button class="btn btn-operator" data-action="operator" data-value="−">−</button>

            <!-- Row 4 -->
            <button class="btn btn-number" data-action="digit" data-value="1">1</button>
            <button class="btn btn-number" data-action="digit" data-value="2">2</button>
            <button class="btn btn-number" data-action="digit" data-value="3">3</button>
            <button class="btn btn-operator" data-action="operator" data-value="+">+</button>

            <!-- Row 5 -->
            <button class="btn btn-number btn-zero" data-action="digit" data-value="0">0</button>
            <button class="btn btn-number" data-action="decimal">.</button>
            <button class="btn btn-equals" data-action="equals">=</button>

        </div>

        <div class="keyboard-hint">⌨️ Keyboard supported</div>
    </div>

    <script>
        (function() {
            'use strict';

            // ─── DOM refs ───
            const resultEl = document.getElementById('result');
            const expressionEl = document.getElementById('expression');
            const buttons = document.querySelectorAll('.btn');

            // ─── State ───
            const state = {
                current: '0',
                previous: null,
                operation: null,
                shouldReset: false,
                expression: '',
                justEvaluated: false,
            };

            // ─── Helpers ───
            function formatNumber(num) {
                if (num === undefined || num === null || isNaN(num)) return '0';
                if (Number.isInteger(num) && Math.abs(num) < 1e15) {
                    return num.toString();
                }
                const str = num.toString();
                if (str.length > 16) {
                    return parseFloat(num.toPrecision(12)).toString();
                }
                return str;
            }

            function updateDisplay() {
                let displayVal = state.current;
                if (typeof displayVal === 'number' && !isNaN(displayVal)) {
                    displayVal = formatNumber(displayVal);
                }
                resultEl.textContent = displayVal;
                resultEl.classList.remove('error');
                if (displayVal === 'Error') {
                    resultEl.classList.add('error');
                }

                let expr = state.expression;
                if (state.operation && state.previous !== null && !state.justEvaluated) {
                    const opSymbol = state.operation;
                    const prevStr = typeof state.previous === 'number' ? formatNumber(state.previous) : state.previous;
                    expr = `${prevStr} ${opSymbol}`;
                    if (state.current !== '0' && !state.shouldReset) {
                        expr += ` ${state.current}`;
                    } else if (state.shouldReset) {
                        expr += ' ';
                    }
                } else if (state.justEvaluated && state.expression) {
                    expr = state.expression;
                } else if (!state.operation && state.previous === null && !state.justEvaluated) {
                    expr = '';
                }
                expressionEl.textContent = expr;
            }

            // ─── Core logic ───
            function inputDigit(digit) {
                if (state.justEvaluated) {
                    state.current = '0';
                    state.previous = null;
                    state.operation = null;
                    state.expression = '';
                    state.justEvaluated = false;
                    state.shouldReset = false;
                }

                if (state.shouldReset) {
                    state.current = digit;
                    state.shouldReset = false;
                } else {
                    if (state.current === '0' && digit !== '.') {
                        state.current = digit;
                    } else {
                        if (state.current.toString().replace('-', '').replace('.', '').length >= 15) return;
                        state.current += digit;
                    }
                }
                updateDisplay();
            }

            function inputDecimal() {
                if (state.justEvaluated) {
                    state.current = '0.';
                    state.previous = null;
                    state.operation = null;
                    state.expression = '';
                    state.justEvaluated = false;
                    state.shouldReset = false;
                    updateDisplay();
                    return;
                }

                if (state.shouldReset) {
                    state.current = '0.';
                    state.shouldReset = false;
                    updateDisplay();
                    return;
                }

                if (!state.current.toString().includes('.')) {
                    state.current += '.';
                }
                updateDisplay();
            }

            function handleOperator(op) {
                const currentNum = parseFloat(state.current);
                if (isNaN(currentNum) && state.current !== 'Error') {
                    return;
                }

                if (state.justEvaluated) {
                    state.previous = parseFloat(state.current);
                    state.operation = op;
                    state.shouldReset = true;
                    state.justEvaluated = false;
                    state.expression = `${formatNumber(state.previous)} ${op}`;
                    updateDisplay();
                    return;
                }

                if (state.operation && state.previous !== null && !state.shouldReset) {
                    const result = compute(state.previous, currentNum, state.operation);
                    if (result === 'Error' || !isFinite(result)) {
                        state.current = 'Error';
                        state.previous = null;
                        state.operation = null;
                        state.expression = '';
                        state.shouldReset = false;
                        updateDisplay();
                        return;
                    }
                    state.current = result;
                    state.previous = result;
                    state.operation = op;
                    state.shouldReset = true;
                    state.expression = `${formatNumber(result)} ${op}`;
                    updateDisplay();
                    return;
                }

                state.previous = currentNum;
                state.operation = op;
                state.shouldReset = true;
                state.expression = `${formatNumber(currentNum)} ${op}`;
                updateDisplay();
            }

            function compute(a, b, op) {
                let result;
                switch (op) {
                    case '+': result = a + b; break;
                    case '−': result = a - b; break;
                    case '×': result = a * b; break;
                    case '÷':
                        if (b === 0) return 'Error';
                        result = a / b;
                        break;
                    default: return b;
                }
                if (typeof result === 'number' && !Number.isInteger(result)) {
                    result = parseFloat(result.toPrecision(12));
                }
                return result;
            }

            function evaluate() {
                if (state.justEvaluated) return;

                const currentNum = parseFloat(state.current);
                if (isNaN(currentNum) && state.current !== 'Error') {
                    return;
                }

                if (state.operation && state.previous !== null) {
                    const result = compute(state.previous, currentNum, state.operation);
                    if (result === 'Error' || !isFinite(result)) {
                        state.current = 'Error';
                        state.previous = null;
                        state.operation = null;
                        state.expression = '';
                        state.shouldReset = false;
                        state.justEvaluated = false;
                        updateDisplay();
                        return;
                    }
                    const prevStr = formatNumber(state.previous);
                    const currStr = formatNumber(currentNum);
                    state.expression = `${prevStr} ${state.operation} ${currStr} =`;
                    state.current = result;
                    state.previous = null;
                    state.operation = null;
                    state.shouldReset = true;
                    state.justEvaluated = true;
                    updateDisplay();
                } else {
                    state.expression = '';
                    state.justEvaluated = true;
                    state.shouldReset = true;
                    updateDisplay();
                }
            }

            function clearAll() {
                state.current = '0';
                state.previous = null;
                state.operation = null;
                state.shouldReset = false;
                state.expression = '';
                state.justEvaluated = false;
                updateDisplay();
            }

            function toggleSign() {
                if (state.justEvaluated) {
                    const num = parseFloat(state.current);
                    if (!isNaN(num) && isFinite(num)) {
                        state.current = -num;
                        state.expression = '';
                        state.justEvaluated = false;
                        state.shouldReset = true;
                    }
                    updateDisplay();
                    return;
                }
                if (state.current === '0' || state.current === 'Error') return;
                const num = parseFloat(state.current);
                if (!isNaN(num)) {
                    state.current = -num;
                    updateDisplay();
                }
            }

            function percent() {
                if (state.justEvaluated) {
                    const num = parseFloat(state.current);
                    if (!isNaN(num) && isFinite(num)) {
                        state.current = num / 100;
                        state.expression = '';
                        state.justEvaluated = false;
                        state.shouldReset = true;
                    }
                    updateDisplay();
                    return;
                }
                const num = parseFloat(state.current);
                if (!isNaN(num) && isFinite(num)) {
                    state.current = num / 100;
                    updateDisplay();
                }
            }

            // ─── Button click handler ───
            function handleButtonClick(e) {
                const btn = e.currentTarget;
                const action = btn.dataset.action;
                const value = btn.dataset.value;

                if (state.current === 'Error' && action !== 'clear') {
                    return;
                }

                switch (action) {
                    case 'digit': inputDigit(value); break;
                    case 'decimal': inputDecimal(); break;
                    case 'operator': handleOperator(value); break;
                    case 'equals': evaluate(); break;
                    case 'clear': clearAll(); break;
                    case 'sign': toggleSign(); break;
                    case 'percent': percent(); break;
                    default: break;
                }
            }

            // ─── Keyboard support ───
            function handleKeyboard(e) {
                const key = e.key;
                const controlKeys = ['Enter', 'Backspace', 'Escape', 'Delete', 'Tab'];
                if (controlKeys.includes(key) || /^[0-9.+\-*/%]$/.test(key)) {
                    e.preventDefault();
                }

                if (/^[0-9]$/.test(key)) { inputDigit(key); return; }
                if (key === '.') { inputDecimal(); return; }

                switch (key) {
                    case '+': handleOperator('+'); break;
                    case '-': handleOperator('−'); break;
                    case '*': handleOperator('×'); break;
                    case '/': handleOperator('÷'); break;
                    case 'Enter': case '=': evaluate(); break;
                    case 'Backspace':
                        if (state.justEvaluated) { clearAll(); return; }
                        if (state.shouldReset) return;
                        if (state.current.length > 1) state.current = state.current.slice(0, -1);
                        else state.current = '0';
                        updateDisplay();
                        break;
                    case 'Escape': case 'Delete': clearAll(); break;
                    case '%': percent(); break;
                    default: break;
                }
            }

            // ─── Attach events ───
            buttons.forEach(btn => {
                btn.addEventListener('click', handleButtonClick);
            });
            document.addEventListener('keydown', handleKeyboard);

            // ─── Init ───
            clearAll();
        })();
    </script>

</body>
</html>
```

---

How to use it:

· Save as calculator.html and double‑click to open in your browser.
· Or paste it into CodePen, JSFiddle, or any HTML viewer to get a shareable link.

Let me know if you need any modifications – like a different color theme, larger buttons, or scientific functions!
