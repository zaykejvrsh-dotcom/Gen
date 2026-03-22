<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>❤️ Love Letter Quiz for My BF ❤️</title>
    <style>
        body { font-family: Arial, sans-serif; background: linear-gradient(to bottom, #ff69b4, #ffc0cb); color: #333; text-align: center; padding: 20px; }
        .quiz-container { max-width: 500px; margin: 0 auto; background: white; padding: 30px; border-radius: 20px; box-shadow: 0 10px 20px rgba(0,0,0,0.2); }
        h1 { color: #e91e63; font-size: 2em; }
        .question { font-size: 1.2em; margin: 20px 0; }
        input { padding: 10px; font-size: 16px; border: 2px solid #ff69b4; border-radius: 10px; width: 80%; max-width: 300px; }
        button { background: #e91e63; color: white; padding: 12px 24px; font-size: 18px; border: none; border-radius: 10px; cursor: pointer; margin: 5px; }
        button:hover { background: #c2185b; }
        button:disabled { background: #ccc; cursor: not-allowed; }
        .next-btn { background: #4caf50; }
        .next-btn:hover { background: #45a049; }
        .check-btn { background: #2196f3; }
        .check-btn:hover { background: #1976d2; }
        .correct { color: green; font-weight: bold; animation: glow 1s infinite; }
        .wrong { color: red; }
        .love-message { font-size: 1.5em; color: #e91e63; margin: 20px 0; }
        .score { font-size: 1.3em; color: #e91e63; font-weight: bold; margin: 20px 0; }
        .contract { background: #fff3e0; padding: 20px; border: 3px dashed #ff9800; border-radius: 15px; font-size: 1.1em; }
        @keyframes glow { 0% { text-shadow: 0 0 5px #ff69b4; } 50% { text-shadow: 0 0 20px #ff69b4; } 100% { text-shadow: 0 0 5px #ff69b4; } }
        .hidden { display: none; }
        .hint { font-size: 0.9em; color: #666; margin-top: 10px; }
    </style>
</head>
<body>
    <div class="quiz-container">
        <h1>❤️ Love Letter Quiz ❤️</h1>
        <p>Test how well you know your amazing BF! Answer all to unlock a special surprise. 💕</p>
        <div class="score hidden" id="scoreDisplay">Score: <span id="score">0</span>/5</div>

        <div id="quiz">
            <div class="question" id="q1">
                <p>1. Your BF's name?</p>
                <input type="text" id="ans1" placeholder="Type here...">
                <br>
                <button id="btn1" class="check-btn" onclick="checkAnswer(1)">Check Answer</button>
                <button id="next1" class="next-btn hidden" onclick="nextQuestion(1)">Skip (No Point)</button>
                <p id="msg1"></p>
                <div id="hint1" class="hint hidden"></div>
            </div>

            <div class="question hidden" id="q2">
                <p>2. Your BF's age?</p>
                <input type="text" id="ans2" placeholder="Type here...">
                <br>
                <button id="btn2" class="check-btn" onclick="checkAnswer(2)">Check Answer</button>
                <button id="next2" class="next-btn hidden" onclick="nextQuestion(2)">Skip (No Point)</button>
                <p id="msg2"></p>
                <div id="hint2" class="hint hidden"></div>
            </div>

            <div class="question hidden" id="q3">
                <p>3. Your BF's favorite color?</p>
                <input type="text" id="ans3" placeholder="Type here...">
                <br>
                <button id="btn3" class="check-btn" onclick="checkAnswer(3)">Check Answer</button>
                <button id="next3" class="next-btn hidden" onclick="nextQuestion(3)">Skip (No Point)</button>
                <p id="msg3"></p>
                <div id="hint3" class="hint hidden"></div>
            </div>

            <div class="question hidden" id="q4">
                <p>4. Your BF's favorite drink?</p>
                <input type="text" id="ans4" placeholder="Type here...">
                <br>
                <button id="btn4" class="check-btn" onclick="checkAnswer(4)">Check Answer</button>
                <button id="next4" class="next-btn hidden" onclick="nextQuestion(4)">Skip (No Point)</button>
                <p id="msg4"></p>
                <div id="hint4" class="hint hidden"></div>
            </div>

            <div class="question hidden" id="q5">
                <p>5. Your BF's allergy?</p>
                <input type="text" id="ans5" placeholder="Type here...">
                <br>
                <button id="btn5" class="check-btn" onclick="checkAnswer(5)">Check Answer</button>
                <button id="next5" class="next-btn hidden" onclick="nextQuestion(5)">Skip (No Point)</button>
                <p id="msg5"></p>
                <div id="hint5" class="hint hidden"></div>
            </div>

            <div class="question hidden" id="final">
                <p>Final: Your name & age? (Tap check to seal our love forever! 💍)</p>
                <input type="text" id="ans6" placeholder="e.g., MyName, 16">
                <br><button onclick="endQuiz()">Check & End</button>
            </div>
        </div>

        <div id="contract" class="hidden contract">
            <h2>💕 ETERNAL LOVE CONTRACT 💕</h2>
            <div class="score" id="finalScore"></div>
            <p>We, <span id="userName"></span> and Ghellian Pareja, promise to love each other forever!</p>
            <p>❤️ Ghellian (16) loves red & white, milktea (no seafood!), and YOU most of all. ❤️</p>
            <p><strong>Married today in heart & soul! Tap print or share to keep forever. 💖</strong></p>
            <button onclick="window.print()">Print Contract</button>
            <button onclick="location.reload()">Play Again</button>
        </div>
    </div>

    <script>
        let score = 0;
        let currentQuestion = 1;
        let answeredQuestions = [];

        const answers = {
            1: 'ghellian pareja',
            2: '16',
            3: ['red', 'white'],
            4: ['milktea', 'milk tea'],
            5: 'seafood'
        };

        const hints = {
            1: '💕 Hint: Ghellian Pareja',
            2: '💕 Hint: He\'s 16',
            3: '💕 Hint: Red and white 🚩',
            4: '💕 Hint: Milktea 🧋',
            5: '💕 Hint: Seafood 🦐'
        };

        function updateScore() {
            document.getElementById('score').textContent = score;
            document.getElementById('scoreDisplay').classList.remove('hidden');
        }

        function showNextButton(qNum) {
            document.getElementById(`btn${qNum}`).classList.add('hidden');
            document.getElementById(`next${qNum}`).classList.remove('hidden');
            document.getElementById(`hint${qNum}`).classList.remove('hidden');
        }

        function nextQuestion(questionNum) {
            answeredQuestions.push(questionNum);
            document.getElementById(`q${questionNum}`).classList.add('hidden');
            
            if (questionNum < 5) {
                document.getElementById(`q${questionNum + 1}`).classList.remove('hidden');
            } else {
                document.getElementById('final').classList.remove('hidden');
            }
        }

        function checkAnswer(questionNum) {
            const inputId = `ans${questionNum}`;
            const msgId = `msg${questionNum}`;
            const ans = document.getElementById(inputId).value.toLowerCase().trim();
            const msg = document.getElementById(msgId);

            let isCorrect = false;

            if (questionNum === 1 && ans.includes(answers[1])) {
                isCorrect = true;
            } else if (questionNum === 2 && ans === answers[2]) {
                isCorrect = true;
            } else if (questionNum === 3 && answers[3].some(color => ans.includes(color))) {
                isCorrect = true;
            } else if (questionNum === 4 && answers[4].some(drink => ans.includes(drink))) {
                isCorrect = true;
            } else if (questionNum === 5 && ans.includes(answers[5])) {
                isCorrect = true;
            }

            if (isCorrect) {
                score++;
                msg.innerHTML = `<span class="correct">✅ Perfect! +1 point! Next →</span>`;
                msg.classList.add('love-message');
                updateScore();
                document.getElementById(`btn${questionNum}`).disabled = true;
                document.getElementById(`btn${questionNum}`).textContent = '✓ Correct!';
                
                // Auto move to next after correct
                setTimeout(() => {
                    document.getElementById(`q${questionNum}`).classList.add('hidden');
                    if (questionNum < 5) {
                        document.getElementById(`q${questionNum + 1}`).classList.remove('hidden');
                    } else {
                        document.getElementById('final').classList.remove('hidden');
                    }
                }, 1500);
            } else {
                msg.innerHTML = `<span class="wrong">❌ Not quite! Try again or skip 💕</span>`;
                showNextButton(questionNum);
            }
        }

        function endQuiz() {
            const userInput = document.getElementById('ans6').value.trim();
            const userName = userInput.split(',')[0].trim() || 'My Love';
            document.getElementById('userName').textContent = userName;
            
            document.getElementById('quiz').classList.add('hidden');
            document.getElementById('contract').classList.remove('hidden');
            
            // Show final score
            const finalScore = document.getElementById('finalScore');
            if (score === 5) {
                finalScore.innerHTML = '<span class="correct">🏆 PERFECT SCORE 5/5! Soulmates! 💖</span>';
            } else if (score >= 3) {
                finalScore.innerHTML = `<span class="correct">🎉 Great job! ${score}/5 - True love! 💕</span>`;
            } else {
                finalScore.innerHTML = `<span style="color: orange;">💝 ${score}/5 - Still love you! Keep learning! 😘</span>`;
            }
        }
    </script>
</body>
</html>
