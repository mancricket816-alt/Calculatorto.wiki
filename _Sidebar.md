<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="description" content="Optimize your calculator home page with our responsive compression tool. Improve performance and SEO with adjustable compression levels.">
    <meta name="keywords" content="calculator compression, responsive calculator, SEO optimization, web performance, AdSense integration">
    <title>Calculator Home Page Compression Tool</title>
    <style>
        :root {
            --primary-color: #4a6bff;
            --secondary-color: #f8f9fa;
            --accent-color: #ff6b6b;
            --text-color: #333;
            --light-text: #6c757d;
            --border-color: #dee2e6;
            --shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background-color: #f5f7fb;
            color: var(--text-color);
            line-height: 1.6;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }

        header {
            background: linear-gradient(135deg, var(--primary-color), #3a56d4);
            color: white;
            padding: 2rem 0;
            text-align: center;
            box-shadow: var(--shadow);
        }

        header h1 {
            font-size: 2.5rem;
            margin-bottom: 0.5rem;
        }

        header p {
            font-size: 1.1rem;
            opacity: 0.9;
        }

        main {
            padding: 2rem 0;
        }

        .tool-container {
            display: grid;
            grid-template-columns: 1fr 300px;
            gap: 2rem;
        }

        @media (max-width: 992px) {
            .tool-container {
                grid-template-columns: 1fr;
            }
        }

        .tool-section {
            background: white;
            border-radius: 10px;
            padding: 1.5rem;
            box-shadow: var(--shadow);
            margin-bottom: 1.5rem;
        }

        .tool-section h2 {
            color: var(--primary-color);
            margin-bottom: 1rem;
            padding-bottom: 0.5rem;
            border-bottom: 1px solid var(--border-color);
        }

        .compression-controls {
            display: flex;
            flex-direction: column;
            gap: 1rem;
        }

        .slider-container {
            margin: 1rem 0;
        }

        .slider-label {
            display: flex;
            justify-content: space-between;
            margin-bottom: 0.5rem;
        }

        .slider {
            width: 100%;
            height: 8px;
            -webkit-appearance: none;
            background: var(--border-color);
            border-radius: 4px;
            outline: none;
        }

        .slider::-webkit-slider-thumb {
            -webkit-appearance: none;
            width: 20px;
            height: 20px;
            border-radius: 50%;
            background: var(--primary-color);
            cursor: pointer;
        }

        .compression-levels {
            display: flex;
            justify-content: space-between;
            margin-top: 0.5rem;
        }

        .compression-level {
            text-align: center;
            flex: 1;
            padding: 0.5rem;
            border-radius: 5px;
            cursor: pointer;
            transition: all 0.3s ease;
        }

        .compression-level.active {
            background-color: var(--primary-color);
            color: white;
        }

        .calculator-preview {
            background-color: var(--secondary-color);
            border-radius: 10px;
            padding: 1.5rem;
            margin-top: 1rem;
            min-height: 300px;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
        }

        .calculator {
            background: white;
            border-radius: 10px;
            padding: 1rem;
            box-shadow: var(--shadow);
            width: 100%;
            max-width: 300px;
        }

        .calculator-display {
            background-color: #1a1a1a;
            color: white;
            padding: 1rem;
            text-align: right;
            border-radius: 5px;
            margin-bottom: 1rem;
            font-size: 1.5rem;
            min-height: 60px;
            display: flex;
            align-items: center;
            justify-content: flex-end;
            overflow: hidden;
        }

        .calculator-buttons {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 0.5rem;
        }

        .calculator-btn {
            padding: 1rem;
            border: none;
            border-radius: 5px;
            background-color: var(--secondary-color);
            font-size: 1.1rem;
            cursor: pointer;
            transition: background-color 0.2s;
        }

        .calculator-btn:hover {
            background-color: #e9ecef;
        }

        .calculator-btn.operator {
            background-color: var(--primary-color);
            color: white;
        }

        .calculator-btn.operator:hover {
            background-color: #3a56d4;
        }

        .calculator-btn.equals {
            background-color: var(--accent-color);
            color: white;
        }

        .calculator-btn.equals:hover {
            background-color: #ff5252;
        }

        .optimization-results {
            margin-top: 1.5rem;
        }

        .result-item {
            display: flex;
            justify-content: space-between;
            padding: 0.75rem 0;
            border-bottom: 1px solid var(--border-color);
        }

        .result-item:last-child {
            border-bottom: none;
        }

        .result-value {
            font-weight: bold;
            color: var(--primary-color);
        }

        .btn {
            background-color: var(--primary-color);
            color: white;
            border: none;
            padding: 0.75rem 1.5rem;
            border-radius: 5px;
            cursor: pointer;
            font-size: 1rem;
            transition: background-color 0.3s;
            margin-top: 1rem;
            width: 100%;
        }

        .btn:hover {
            background-color: #3a56d4;
        }

        .ads-section {
            display: flex;
            flex-direction: column;
            gap: 1.5rem;
        }

        .ad-container {
            background-color: white;
            border-radius: 10px;
            padding: 1rem;
            box-shadow: var(--shadow);
            text-align: center;
            min-height: 250px;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
        }

        .ad-label {
            font-size: 0.8rem;
            color: var(--light-text);
            margin-bottom: 0.5rem;
        }

        .ad-placeholder {
            width: 100%;
            height: 200px;
            background-color: #f8f9fa;
            border: 2px dashed var(--border-color);
            display: flex;
            justify-content: center;
            align-items: center;
            color: var(--light-text);
        }

        footer {
            background-color: #343a40;
            color: white;
            padding: 2rem 0;
            margin-top: 2rem;
        }

        .footer-content {
            display: flex;
            justify-content: space-between;
            flex-wrap: wrap;
        }

        .footer-section {
            flex: 1;
            min-width: 250px;
            margin-bottom: 1.5rem;
        }

        .footer-section h3 {
            margin-bottom: 1rem;
            color: var(--primary-color);
        }

        .footer-section ul {
            list-style: none;
        }

        .footer-section ul li {
            margin-bottom: 0.5rem;
        }

        .footer-section a {
            color: #adb5bd;
            text-decoration: none;
            transition: color 0.3s;
        }

        .footer-section a:hover {
            color: white;
        }

        .copyright {
            text-align: center;
            padding-top: 1.5rem;
            border-top: 1px solid #495057;
            margin-top: 1.5rem;
            color: #adb5bd;
        }

        @media (max-width: 768px) {
            header h1 {
                font-size: 2rem;
            }
            
            .calculator-buttons {
                grid-template-columns: repeat(4, 1fr);
            }
            
            .calculator-btn {
                padding: 0.75rem;
            }
        }

        @media (max-width: 480px) {
            .tool-section {
                padding: 1rem;
            }
            
            .calculator-buttons {
                gap: 0.25rem;
            }
            
            .calculator-btn {
                padding: 0.5rem;
                font-size: 1rem;
            }
        }
    </style>
</head>
<body>
    <header>
        <div class="container">
            <h1>Calculator Home Page Compression Tool</h1>
            <p>Optimize your calculator's performance and SEO with adjustable compression levels</p>
        </div>
    </header>

    <main class="container">
        <div class="tool-container">
            <div class="tool-main">
                <div class="tool-section">
                    <h2>Compression Settings</h2>
                    <div class="compression-controls">
                        <div class="slider-container">
                            <div class="slider-label">
                                <span>Compression Level</span>
                                <span id="compression-value">Medium</span>
                            </div>
                            <input type="range" min="1" max="3" value="2" class="slider" id="compression-slider">
                            <div class="compression-levels">
                                <div class="compression-level active" data-level="1">Light</div>
                                <div class="compression-level active" data-level="2">Medium</div>
                                <div class="compression-level" data-level="3">Aggressive</div>
                            </div>
                        </div>
                        
                        <div class="optimization-options">
                            <h3>Optimization Options</h3>
                            <div class="options-list">
                                <label><input type="checkbox" checked> Minify HTML</label>
                                <label><input type="checkbox" checked> Compress CSS</label>
                                <label><input type="checkbox" checked> Optimize Images</label>
                                <label><input type="checkbox" checked> Lazy Loading</label>
                                <label><input type="checkbox"> Remove Unused CSS</label>
                            </div>
                        </div>
                    </div>
                </div>

                <div class="tool-section">
                    <h2>Calculator Preview</h2>
                    <div class="calculator-preview">
                        <div class="calculator">
                            <div class="calculator-display" id="display">0</div>
                            <div class="calculator-buttons">
                                <button class="calculator-btn">C</button>
                                <button class="calculator-btn">±</button>
                                <button class="calculator-btn">%</button>
                                <button class="calculator-btn operator">÷</button>
                                <button class="calculator-btn">7</button>
                                <button class="calculator-btn">8</button>
                                <button class="calculator-btn">9</button>
                                <button class="calculator-btn operator">×</button>
                                <button class="calculator-btn">4</button>
                                <button class="calculator-btn">5</button>
                                <button class="calculator-btn">6</button>
                                <button class="calculator-btn operator">-</button>
                                <button class="calculator-btn">1</button>
                                <button class="calculator-btn">2</button>
                                <button class="calculator-btn">3</button>
                                <button class="calculator-btn operator">+</button>
                                <button class="calculator-btn">0</button>
                                <button class="calculator-btn">.</button>
                                <button class="calculator-btn equals">=</button>
                            </div>
                        </div>
                    </div>
                </div>

                <div class="tool-section optimization-results">
                    <h2>Optimization Results</h2>
                    <div class="result-item">
                        <span>Original Size:</span>
                        <span class="result-value">45.2 KB</span>
                    </div>
                    <div class="result-item">
                        <span>Compressed Size:</span>
                        <span class="result-value" id="compressed-size">28.7 KB</span>
                    </div>
                    <div class="result-item">
                        <span>Reduction:</span>
                        <span class="result-value" id="reduction">36.5%</span>
                    </div>
                    <div class="result-item">
                        <span>Estimated Load Time:</span>
                        <span class="result-value" id="load-time">1.2s</span>
                    </div>
                    <button class="btn">Download Optimized Calculator</button>
                </div>
            </div>

            <div class="ads-section">
                <div class="ad-container">
                    <div class="ad-label">Advertisement</div>
                    <div class="ad-placeholder">
                        <!-- Google AdSense Ad Unit -->
                        <!-- Replace with your Ad Unit ID -->
                        <script async src="https://pagead2.googlesyndication.com/pagead/js/adsbygoogle.js?client=ca-pub-XXXXXXXXXXXXXXXX" crossorigin="anonymous"></script>
                        <ins class="adsbygoogle"
                             style="display:block"
                             data-ad-client="ca-pub-XXXXXXXXXXXXXXXX"
                             data-ad-slot="XXXXXXXXXX"
                             data-ad-format="auto"
                             data-full-width-responsive="true"></ins>
                        <script>
                             (adsbygoogle = window.adsbygoogle || []).push({});
                        </script>
                    </div>
                </div>

                <div class="ad-container">
                    <div class="ad-label">Advertisement</div>
                    <div class="ad-placeholder">
                        <!-- Additional Ad Space -->
                        <p>Ad Space (300x250)</p>
                    </div>
                </div>
            </div>
        </div>
    </main>

    <footer>
        <div class="container">
            <div class="footer-content">
                <div class="footer-section">
                    <h3>About This Tool</h3>
                    <p>Our calculator compression tool helps optimize your calculator's home page for better performance, SEO, and user experience.</p>
                </div>
                <div class="footer-section">
                    <h3>Quick Links</h3>
                    <ul>
                        <li><a href="#">Home</a></li>
                        <li><a href="#">Features</a></li>
                        <li><a href="#">Pricing</a></li>
                        <li><a href="#">Blog</a></li>
                    </ul>
                </div>
                <div class="footer-section">
                    <h3>Resources</h3>
                    <ul>
                        <li><a href="#">Documentation</a></li>
                        <li><a href="#">API Reference</a></li>
                        <li><a href="#">Support</a></li>
                        <li><a href="#">Privacy Policy</a></li>
                    </ul>
                </div>
            </div>
            <div class="copyright">
                <p>&copy; 2023 Calculator Compression Tool. All rights reserved.</p>
            </div>
        </div>
    </footer>

    <script>
        // Compression level functionality
        const compressionSlider = document.getElementById('compression-slider');
        const compressionValue = document.getElementById('compression-value');
        const compressionLevels = document.querySelectorAll('.compression-level');
        const compressedSize = document.getElementById('compressed-size');
        const reduction = document.getElementById('reduction');
        const loadTime = document.getElementById('load-time');
        
        // Update compression level display
        function updateCompressionLevel(value) {
            const levels = ['Light', 'Medium', 'Aggressive'];
            compressionValue.textContent = levels[value - 1];
            
            // Update active class on level indicators
            compressionLevels.forEach(level => {
                if (parseInt(level.dataset.level) <= value) {
                    level.classList.add('active');
                } else {
                    level.classList.remove('active');
                }
            });
            
            // Update optimization results based on compression level
            updateResults(value);
        }
        
        // Update optimization results
        function updateResults(level) {
            const sizeReductions = [15, 36.5, 52];
            const loadTimes = ['1.8s', '1.2s', '0.9s'];
            const compressedSizes = ['38.4 KB', '28.7 KB', '21.7 KB'];
            
            compressedSize.textContent = compressedSizes[level - 1];
            reduction.textContent = sizeReductions[level - 1] + '%';
            loadTime.textContent = loadTimes[level - 1];
        }
        
        // Event listeners for compression controls
        compressionSlider.addEventListener('input', function() {
            updateCompressionLevel(this.value);
        });
        
        compressionLevels.forEach(level => {
            level.addEventListener('click', function() {
                const levelValue = this.dataset.level;
                compressionSlider.value = levelValue;
                updateCompressionLevel(levelValue);
            });
        });
        
        // Initialize with default values
        updateCompressionLevel(compressionSlider.value);
        
        // Calculator functionality
        const display = document.getElementById('display');
        const buttons = document.querySelectorAll('.calculator-btn');
        let currentInput = '0';
        let previousInput = '';
        let operation = null;
        let resetScreen = false;
        
        // Update calculator display
        function updateDisplay() {
            display.textContent = currentInput;
        }
        
        // Reset calculator
        function resetCalculator() {
            currentInput = '0';
            previousInput = '';
            operation = null;
            resetScreen = false;
            updateDisplay();
        }
        
        // Handle number input
        function inputNumber(number) {
            if (currentInput === '0' || resetScreen) {
                currentInput = number;
                resetScreen = false;
            } else {
                currentInput += number;
            }
            updateDisplay();
        }
        
        // Handle decimal point
        function inputDecimal() {
            if (resetScreen) {
                currentInput = '0.';
                resetScreen = false;
            } else if (!currentInput.includes('.')) {
                currentInput += '.';
            }
            updateDisplay();
        }
        
        // Handle operations
        function handleOperation(nextOperation) {
            const inputValue = parseFloat(currentInput);
            
            if (operation !== null && !resetScreen) {
                calculate();
            }
            
            previousInput = currentInput;
            operation = nextOperation;
            resetScreen = true;
        }
        
        // Perform calculation
        function calculate() {
            let computation;
            const prev = parseFloat(previousInput);
            const current = parseFloat(currentInput);
            
            if (isNaN(prev) || isNaN(current)) return;
            
            switch (operation) {
                case '+':
                    computation = prev + current;
                    break;
                case '-':
                    computation = prev - current;
                    break;
                case '×':
                    computation = prev * current;
                    break;
                case '÷':
                    computation = prev / current;
                    break;
                default:
                    return;
            }
            
            currentInput = computation.toString();
            operation = null;
            previousInput = '';
            resetScreen = true;
            updateDisplay();
        }
        
        // Add event listeners to calculator buttons
        buttons.forEach(button => {
            button.addEventListener('click', function() {
                const value = this.textContent;
                
                if (!isNaN(value) || value === '0') {
                    inputNumber(value);
                } else if (value === 'C') {
                    resetCalculator();
                } else if (value === '.') {
                    inputDecimal();
                } else if (value === '=') {
                    calculate();
                } else {
                    handleOperation(value);
                }
            });
        });
        
        // Initialize calculator
        updateDisplay();
    </script>hu
</body>
</html>