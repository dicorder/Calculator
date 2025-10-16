# Calculator
Web Develpoment


<!DOCTYPE html>
<!-- saved from url=(0050)http://127.0.0.1:5500/lavel.2.java/calculater.html -->
<html lang="en"><head><meta http-equiv="Content-Type" content="text/html; charset=UTF-8">
  
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Fancy Calculator</title>
  <style>
    body {
      display: flex;
      justify-content: center;
      align-items: center;
      height: 100vh;
      background: radial-gradient(circle at top left, #e0f7fa, #80deea);
      font-family: Arial, sans-serif;
      position: relative;
      overflow: hidden;
    }

    /* Floating math symbols in the background */
    .symbol {
      position: absolute;
      font-size: 2rem;
      color: rgba(255,255,255,0.3);
      animation: float 10s linear infinite;
    }

    @keyframes float {
      0% { transform: translateY(100vh) rotate(0deg); }
      100% { transform: translateY(-10vh) rotate(360deg); }
    }

    .calculator {
      background-color: #fff;
      padding: 20px;
      border-radius: 10px;
      box-shadow: 0 4px 15px rgba(0,0,0,0.2);
      width: 320px;
      position: relative;
      z-index: 1;
    }

    .display {
      width: 100%;
      height: 50px;
      background-color: #222;
      color: #fff;
      text-align: right;
      padding: 10px;
      font-size: 24px;
      border-radius: 5px;
      margin-bottom: 10px;
      overflow-x: auto;
    }

    .buttons {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 10px;
    }

    button {
      padding: 20px;
      font-size: 18px;
      border: none;
      border-radius: 5px;
      cursor: pointer;
      transition: 0.2s;
    }

    button:hover {
      background-color: #ddd;
    }

    .operator {
      background-color: #f39c12;
      color: white;
    }

    .operator:hover {
      background-color: #e67e22;
    }

    .equal {
      background-color: #27ae60;
      color: white;
      grid-column: span 2;
    }

    .equal:hover {
      background-color: #2ecc71;
    }

    .clear {
      background-color: #c0392b;
      color: white;
    }

    .clear:hover {
      background-color: #e74c3c;
    }
  </style>
</head>
<body>

  <!-- Floating symbols -->
  <div class="symbol" style="left:10%">+</div>
  <div class="symbol" style="left:20%">-</div>
  <div class="symbol" style="left:30%">×</div>
  <div class="symbol" style="left:40%">÷</div>
  <div class="symbol" style="left:50%">√</div>
  <div class="symbol" style="left:60%">π</div>
  <div class="symbol" style="left:70%">Σ</div>
  <div class="symbol" style="left:80%">∞</div>

  <div class="calculator">
    <div class="display" id="display">87667</div>
    <div class="buttons">
      <button class="clear" id="clear">C</button>
      <button class="operator" data-operator="/">/</button>
      <button class="operator" data-operator="*">*</button>
      <button class="operator" data-operator="-">-</button>

      <button data-number="7">7</button>
      <button data-number="8">8</button>
      <button data-number="9">9</button>
      <button class="operator" data-operator="+">+</button>

      <button data-number="4">4</button>
      <button data-number="5">5</button>
      <button data-number="6">6</button>
      <button data-number="1">1</button>

      <button data-number="2">2</button>
      <button data-number="3">3</button>
      <button data-number="0">0</button>
      <button class="equal" id="equal">=</button>
    </div>
  </div>

  <script>
    const display = document.getElementById('display');
    const buttons = document.querySelectorAll('button');
    let currentInput = '';
    let operator = '';
    let firstNumber = null;

    buttons.forEach(button => {
      button.addEventListener('click', () => handleInput(button));
    });

    function handleInput(button) {
      const number = button.getAttribute('data-number');
      const op = button.getAttribute('data-operator');

      if(number !== null) appendNumber(number);
      else if(op !== null) setOperator(op);
      else if(button.id === 'equal') calculateResult();
      else if(button.id === 'clear') clearAll();
    }

    function appendNumber(num) {
      if(display.innerText === '0' || currentInput === '') {
        display.innerText = num;
      } else {
        display.innerText += num;
      }
      currentInput += num;
    }

    function setOperator(op) {
      if(firstNumber === null && currentInput !== '') {
        firstNumber = parseFloat(currentInput);
      } else if(firstNumber !== null && currentInput !== '') {
        firstNumber = calculate(firstNumber, parseFloat(currentInput), operator);
        display.innerText = firstNumber;
      }
      operator = op;
      currentInput = '';
    }

    function calculateResult() {
      if(firstNumber !== null && operator !== '' && currentInput !== '') {
        const result = calculate(firstNumber, parseFloat(currentInput), operator);
        display.innerText = result;
        firstNumber = null;
        currentInput = '';
        operator = '';
      }
    }

    function clearAll() {
      display.innerText = '0';
      currentInput = '';
      firstNumber = null;
      operator = '';
    }

    function calculate(num1, num2, op) {
      if(op === '+') return num1 + num2;
      if(op === '-') return num1 - num2;
      if(op === '*') return num1 * num2;
      if(op === '/') return num1 / num2;
      return num2;
    }

    // Keyboard support
    document.addEventListener('keydown', (e) => {
      if(e.key >= '0' && e.key <= '9') appendNumber(e.key);
      else if(['+', '-', '*', '/'].includes(e.key)) setOperator(e.key);
      else if(e.key === 'Enter') calculateResult();
      else if(e.key === 'Backspace' || e.key.toLowerCase() === 'c') clearAll();
      else if(e.key === '.') {
        if(!currentInput.includes('.')) {
          currentInput += '.';
          display.innerText += '.';
        }
      }
    });
  </script>
<!-- Code injected by live-server -->
<script>
	// <![CDATA[  <-- For SVG support
	if ('WebSocket' in window) {
		(function () {
			function refreshCSS() {
				var sheets = [].slice.call(document.getElementsByTagName("link"));
				var head = document.getElementsByTagName("head")[0];
				for (var i = 0; i < sheets.length; ++i) {
					var elem = sheets[i];
					var parent = elem.parentElement || head;
					parent.removeChild(elem);
					var rel = elem.rel;
					if (elem.href && typeof rel != "string" || rel.length == 0 || rel.toLowerCase() == "stylesheet") {
						var url = elem.href.replace(/(&|\?)_cacheOverride=\d+/, '');
						elem.href = url + (url.indexOf('?') >= 0 ? '&' : '?') + '_cacheOverride=' + (new Date().valueOf());
					}
					parent.appendChild(elem);
				}
			}
			var protocol = window.location.protocol === 'http:' ? 'ws://' : 'wss://';
			var address = protocol + window.location.host + window.location.pathname + '/ws';
			var socket = new WebSocket(address);
			socket.onmessage = function (msg) {
				if (msg.data == 'reload') window.location.reload();
				else if (msg.data == 'refreshcss') refreshCSS();
			};
			if (sessionStorage && !sessionStorage.getItem('IsThisFirstTime_Log_From_LiveServer')) {
				console.log('Live reload enabled.');
				sessionStorage.setItem('IsThisFirstTime_Log_From_LiveServer', true);
			}
		})();
	}
	else {
		console.error('Upgrade your browser. This Browser is NOT supported WebSocket for Live-Reloading.');
	}
	// ]]>
</script>


</body></html>
