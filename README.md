<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>400일 기념 승부차기 퀴즈 ⚽🩵</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- FontAwesome Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <!-- Canvas Confetti -->
    <script src="https://cdn.jsdelivr.net/npm/canvas-confetti@1.6.0/dist/confetti.browser.min.js"></script>
    <!-- Google Fonts (Gothic A1) -->
    <link href="https://fonts.googleapis.com/css2?family=Gothic+A1:wght@400;600;800;900&display=swap" rel="stylesheet">
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        sky: {
                            50: '#f0f9ff',
                            100: '#e0f2fe',
                            200: '#bae6fd',
                            300: '#7dd3fc',
                            400: '#38bdf8',
                            500: '#0ea5e9',
                            600: '#0284c7',
                            700: '#0369a1',
                        }
                    },
                    fontFamily: {
                        sans: ['Gothic A1', 'sans-serif'],
                    }
                }
            }
        }
    </script>
    <style>
        body {
            font-family: 'Gothic A1', sans-serif;
            touch-action: manipulation;
            user-select: none;
            -webkit-user-select: none;
        }
        /* Custom Keyframe Animations */
        @keyframes keeperIdle {
            0%, 100% { transform: translateY(0) rotate(0deg); }
            25% { transform: translateY(-4px) rotate(-3deg); }
            75% { transform: translateY(-4px) rotate(3deg); }
        }
        @keyframes grassSway {
            0%, 100% { transform: skewX(0deg); }
            50% { transform: skewX(-2deg); }
        }
        @keyframes crowdBounce {
            0%, 100% { transform: translateY(0); }
            50% { transform: translateY(-6px); }
        }
        @keyframes ballShootGoal {
            0% { transform: translate(0, 0) scale(1); }
            50% { transform: translate(var(--target-x, 0px), var(--target-y, -220px)) scale(0.4) rotate(720deg); }
            100% { transform: translate(var(--target-x, 0px), var(--target-y, -200px)) scale(0.45) rotate(1080deg); }
        }
        @keyframes ballShootMiss {
            0% { transform: translate(0, 0) scale(1); }
            100% { transform: translate(140px, -260px) scale(0.3) rotate(720deg); }
        }
        @keyframes keeperSave {
            0% { transform: translate(0, 0) rotate(0deg); }
            100% { transform: translate(80px, -40px) rotate(45deg); }
        }
        @keyframes playerKick {
            0% { transform: rotate(0deg) scale(1); }
            30% { transform: rotate(-15deg) scale(0.95); }
            60% { transform: rotate(20deg) scale(1.05); }
            100% { transform: rotate(0deg) scale(1); }
        }

        .animate-keeper { animation: keeperIdle 1.2s infinite ease-in-out; }
        .animate-grass { animation: grassSway 3s infinite ease-in-out; }
        .animate-crowd-1 { animation: crowdBounce 1.4s infinite ease-in-out; }
        .animate-crowd-2 { animation: crowdBounce 1.1s infinite ease-in-out 0.2s; }
        .animate-ball-goal { animation: ballShootGoal 1s cubic-bezier(0.25, 1, 0.5, 1) forwards; }
        .animate-ball-miss { animation: ballShootMiss 1s cubic-bezier(0.25, 1, 0.5, 1) forwards; }
        .animate-keeper-save { animation: keeperSave 0.6s ease-out forwards; }
        .animate-player-kick { animation: playerKick 0.5s ease-in-out; }

        /* Custom Scrollbar for Letter */
        .custom-scrollbar::-webkit-scrollbar {
            width: 6px;
        }
        .custom-scrollbar::-webkit-scrollbar-track {
            background: #f1f5f9;
            border-radius: 10px;
        }
        .custom-scrollbar::-webkit-scrollbar-thumb {
            background: #7dd3fc;
            border-radius: 10px;
        }
    </style>
</head>
<body class="bg-sky-100 min-h-screen flex flex-col items-center justify-center p-2 sm:p-4 text-slate-800">

    <!-- App Container -->
    <div id="app" class="w-full max-w-md bg-white rounded-3xl shadow-2xl border-4 border-sky-300 overflow-hidden flex flex-col relative min-h-[680px]">
        
        <!-- Header Bar -->
        <div class="bg-sky-400 text-white p-3 px-5 flex justify-between items-center shadow-md z-10">
            <div class="flex items-center space-x-2">
                <i class="fa-solid font-black text-xl text-yellow-300 fa-futbol"></i>
                <span class="font-extrabold text-lg tracking-wide">400일기념🩵</span>
            </div>
            <div class="bg-sky-600/40 px-3 py-1 rounded-full text-xs font-bold border border-white/30 flex items-center gap-1">
                <i class="fa-solid fa-trophy text-amber-300"></i>
                <span>점수: <span id="score-text" class="text-yellow-300 text-sm">0</span> / 5</span>
            </div>
        </div>

        <!-- Start Screen -->
        <div id="start-screen" class="flex-1 flex flex-col justify-between items-center p-6 text-center z-20 bg-gradient-to-b from-sky-50 to-sky-100">
            <div class="mt-4">
                <div class="inline-block bg-sky-200 text-sky-800 px-4 py-1.5 rounded-full text-sm font-bold mb-3 shadow-sm border border-sky-300">
                    💖 2026.08.10 400th Anniversary 🎉
                </div>
                <h1 class="text-2xl sm:text-3xl font-black text-sky-700 leading-tight mb-2">
                    400일 승부차기 퀴즈 ⚽
                </h1>
                <p class="text-xs text-sky-600 font-semibold">골을 넣고 비밀 편지를 열어봥 💌</p>
            </div>

            <!-- Mascot Graphic -->
            <div class="relative my-6 my-auto">
                <div class="w-40 h-40 bg-sky-200 rounded-full flex items-center justify-center shadow-inner relative border-4 border-sky-300">
                    <span class="text-6xl animate-bounce">⚽</span>
                    <span class="absolute -bottom-1 -right-1 text-4xl">🏀</span>
                    <span class="absolute -top-2 -left-2 text-3xl">💌</span>
                </div>
            </div>

            <!-- Intro Message Banner -->
            <div class="w-full bg-amber-50 border-2 border-amber-300 rounded-2xl p-4 shadow-sm mb-4 transform hover:scale-[1.02] transition-transform flex items-center justify-center">
                <p id="intro-notice" class="text-sm font-black text-amber-900 leading-snug py-1">
                    "편지 보여주기 전에 나에 대해 얼마나 아는지 시험하겟다!!!"
                </p>
            </div>

            <button onclick="startGame()" class="w-full bg-sky-500 hover:bg-sky-600 active:scale-95 text-white font-extrabold text-lg py-4 rounded-2xl shadow-lg border-b-4 border-sky-700 transition-all flex items-center justify-center gap-2">
                <i class="fa-solid fa-play"></i> 승부차기 퀴즈 시작하기!
            </button>
        </div>

        <!-- Main Game View -->
        <div id="game-screen" class="hidden flex-1 flex flex-col relative overflow-hidden bg-sky-300">
            
            <!-- Pitch & Stadium Area (Visual Field) -->
            <div class="relative h-64 bg-gradient-to-b from-sky-400 via-sky-300 to-emerald-400 overflow-hidden border-b-4 border-emerald-600 select-none">
                
                <!-- Crowd Bleachers in Background -->
                <div class="absolute top-0 left-0 right-0 h-16 bg-slate-700/30 flex justify-around items-end pb-1 px-2 border-b border-white/20">
                    <!-- Spectator Emojis (Animated) -->
                    <div class="animate-crowd-1 text-sm">👨‍👩‍👧‍👦</div>
                    <div class="animate-crowd-2 text-sm">🙋‍♂️</div>
                    <div class="animate-crowd-1 text-base">🥳</div>
                    <div class="animate-crowd-2 text-sm">🐶</div>
                    <div class="animate-crowd-1 text-base">👏</div>
                    <div class="animate-crowd-2 text-sm">🎉</div>
                    <div class="animate-crowd-1 text-sm">👩‍💻</div>
                    <div class="animate-crowd-2 text-base">🙌</div>
                </div>

                <!-- Goal Post Structure -->
                <div class="absolute top-12 left-1/2 -translate-x-1/2 w-48 h-28 border-t-8 border-x-8 border-white rounded-t-sm shadow-md bg-white/10 flex items-center justify-center">
                    <!-- Net Lines Background -->
                    <div class="w-full h-full opacity-30 bg-[radial-gradient(#fff_1px,transparent_1px)] [background-size:8px_8px]"></div>
                </div>

                <!-- Goalkeeper (Cute Character) -->
                <div id="goalkeeper" class="absolute top-24 left-1/2 -translate-x-1/2 text-4xl animate-keeper z-10 transition-transform duration-300">
                    🧤🤾‍♂️
                </div>

                <!-- Grass Lines / Field Effects -->
                <div class="absolute bottom-0 left-0 right-0 h-28 bg-emerald-500 clip-pitch border-t-2 border-emerald-300/40">
                    <!-- Penalty Area Lines -->
                    <div class="absolute bottom-0 left-1/2 -translate-x-1/2 w-56 h-20 border-t-2 border-x-2 border-white/70"></div>
                    <!-- Penalty Spot -->
                    <div class="absolute bottom-6 left-1/2 -translate-x-1/2 w-3 h-3 bg-white rounded-full shadow-sm"></div>
                </div>

                <!-- Grass Blade Sway Animation Layer -->
                <div class="absolute bottom-0 left-0 right-0 flex justify-between px-4 text-emerald-700/60 text-xs pointer-events-none animate-grass">
                    <span>🌾</span><span>🌿</span><span>🌱</span><span>🌾</span><span>🌿</span><span>🌱</span>
                </div>

                <!-- Player (Striker Back View) -->
                <div id="player" class="absolute bottom-2 left-1/2 -translate-x-1/2 text-4xl z-20 transition-transform">
                    🏃‍♂️
                </div>

                <!-- Soccer Ball -->
                <div id="soccer-ball" class="absolute bottom-4 left-1/2 -translate-x-1/2 text-2xl z-20 transition-all">
                    ⚽
                </div>

                <!-- Feedback Popup Overlay (GOAL / MISS) -->
                <div id="feedback-overlay" class="absolute inset-0 bg-black/40 flex items-center justify-center z-30 opacity-0 pointer-events-none transition-opacity duration-300">
                    <div id="feedback-text" class="text-4xl sm:text-5xl font-black text-yellow-300 drop-shadow-[0_5px_5px_rgba(0,0,0,0.8)] transform scale-50 transition-transform duration-300">
                        GOAL! ⚽
                    </div>
                </div>
            </div>

            <!-- Quiz Box Container -->
            <div class="flex-1 bg-white p-4 sm:p-5 flex flex-col justify-between rounded-t-3xl shadow-lg relative z-20 border-t-2 border-sky-200">
                
                <!-- Question Header -->
                <div>
                    <div class="flex justify-between items-center mb-2">
                        <span id="question-number" class="bg-sky-100 text-sky-700 font-extrabold text-xs px-3 py-1 rounded-full border border-sky-200">
                            문제 1 / 5
                        </span>
                        <span id="multi-select-badge" class="hidden bg-amber-100 text-amber-800 font-bold text-xs px-2.5 py-0.5 rounded-full border border-amber-200 animate-pulse">
                            ☑️ 모두 고르세요
                        </span>
                    </div>

                    <h2 id="question-text" class="text-base sm:text-lg font-extrabold text-slate-800 leading-snug min-h-[48px] flex items-center">
                        질문 텍스트가 여기에 나옵니다.
                    </h2>
                </div>

                <!-- Options List Container -->
                <div id="options-container" class="space-y-2 my-2">
                    <!-- Dynamic Answer Options JS Generated -->
                </div>

                <!-- Submit / Next Button -->
                <div class="mt-2">
                    <button id="submit-btn" onclick="checkAnswer()" class="w-full bg-sky-500 hover:bg-sky-600 active:scale-95 text-white font-black text-base py-3.5 rounded-xl shadow-md border-b-4 border-sky-700 transition-all">
                        슛 날리기! ⚽
                    </button>
                </div>
            </div>
        </div>

        <!-- Result / Letter Unlocked Screen -->
        <div id="letter-screen" class="hidden flex-1 flex flex-col justify-between p-5 bg-gradient-to-b from-sky-50 to-sky-100 overflow-y-auto custom-scrollbar z-20">
            <div class="text-center mt-2 mb-4">
                <div class="inline-block bg-yellow-100 text-yellow-800 px-4 py-1 rounded-full text-xs font-black border border-yellow-300 mb-2">
                    🏆 MISSION COMPLETE!
                </div>
                <h1 class="text-2xl font-black text-sky-800">승열이의 PERFECT 5점!</h1>
                <p class="text-xs text-sky-600 font-semibold mt-1">보영이의 마음이 담긴 편지가 도착했습니다 💌</p>
            </div>

            <!-- Main Letter Card -->
            <div class="bg-white/90 backdrop-blur border-2 border-sky-200 rounded-2xl p-5 shadow-lg relative my-2 flex-1 flex flex-col">
                <!-- Decorative Corner Flowers -->
                <span class="absolute top-2 left-2 text-sm">🩵</span>
                <span class="absolute top-2 right-2 text-sm">⚽</span>
                <span class="absolute bottom-2 left-2 text-sm">🏀</span>
                <span class="absolute bottom-2 right-2 text-sm">🩵</span>

                <div class="border-b border-sky-100 pb-2 mb-3 flex justify-between items-center">
                    <span class="font-extrabold text-sky-700 text-sm">To. 내사랑 승열이에게 💌</span>
                    <span class="text-[11px] text-slate-400 font-semibold">2026.08.10 (400일)</span>
                </div>

                <!-- Letter Content Display -->
                <div id="letter-content-display" class="text-slate-700 text-sm leading-relaxed whitespace-pre-line flex-1 overflow-y-auto max-h-[260px] custom-scrollbar px-1 py-1 font-medium">
                    <!-- Default Letter Content -->
                </div>

                <!-- Edit Letter Trigger Button -->
                <button onclick="openLetterModal()" class="mt-3 text-xs bg-sky-100 hover:bg-sky-200 text-sky-700 font-bold py-1.5 px-3 rounded-lg border border-sky-300 self-end transition-colors flex items-center gap-1">
                    <i class="fa-solid fa-pen-to-square"></i> 편지 내용 수정하기
                </button>
            </div>

            <!-- Replay or Share Buttons -->
            <div class="space-y-2 mt-4">
                <button onclick="restartGame()" class="w-full bg-sky-500 hover:bg-sky-600 text-white font-extrabold py-3.5 rounded-xl shadow-md border-b-4 border-sky-700 active:scale-95 transition-all text-sm flex items-center justify-center gap-2">
                    <i class="fa-solid fa-rotate-right"></i> 퀴즈 다시 풀기
                </button>
            </div>
        </div>

    </div>

    <!-- Modal for Editing Letter (보영이가 편지를 완성한 후 직접 적거나 수정할 수 있는 모달) -->
    <div id="letter-modal" class="fixed inset-0 bg-black/60 backdrop-blur-sm z-50 hidden flex items-center justify-center p-4">
        <div class="bg-white w-full max-w-md rounded-2xl shadow-2xl p-5 border-2 border-sky-300 flex flex-col">
            <h3 class="text-lg font-black text-sky-800 mb-2 flex items-center gap-2">
                <i class="fa-solid fa-heart text-sky-500"></i> 편지 내용 작성 / 수정
            </h3>
            <p class="text-xs text-slate-500 mb-3">
                보영아! 여기에 승열이에게 남길 편지를 써줘. 작성한 내용은 저장되어 언제든 보인단다! 🩵
            </p>
            <textarea id="letter-input" class="w-full h-48 border-2 border-sky-200 rounded-xl p-3 text-sm text-slate-700 focus:outline-none focus:border-sky-400 custom-scrollbar resize-none mb-4" placeholder="승열이에게 전하고 싶은 말을 남겨보세요..."></textarea>
            
            <div class="flex justify-end gap-2">
                <button onclick="closeLetterModal()" class="px-4 py-2 bg-slate-200 text-slate-700 font-bold text-xs rounded-lg hover:bg-slate-300 transition-colors">
                    취소
                </button>
                <button onclick="saveLetter()" class="px-5 py-2 bg-sky-500 text-white font-extrabold text-xs rounded-lg hover:bg-sky-600 shadow border-b-2 border-sky-700 transition-all">
                    저장하기 ✨
                </button>
            </div>
        </div>
    </div>

    <!-- App JavaScript Logic -->
    <script>
        // Quiz Data Specification
        const quizData = [
            {
                id: 1,
                question: "문제 1. 나(김보영)의 생일은?",
                options: [
                    "1) 4월 21일",
                    "2) 5월 20일",
                    "3) 5월 21일"
                ],
                correct: [1], // 0-based index: 1 is "5월 20일"
                isMulti: false
            },
            {
                id: 2,
                question: "문제 2. 내 전화번호는?????",
                options: [
                    "1) 010-3699-2192",
                    "2) 010-6939-2192",
                    "3) 010-6399-2192"
                ],
                correct: [2], // 0-based index: 2 is "010-6399-2192"
                isMulti: false
            },
            {
                id: 3,
                question: "문제 3. 내가 가장 싫어하는 계절은?",
                options: [
                    "1) 봄/가을",
                    "2) 여름",
                    "3) 겨울"
                ],
                correct: [1], // 0-based index: 1 is "여름"
                isMulti: false
            },
            {
                id: 4,
                question: "문제 4. 내가 널 좋아하는 이유를 모두 고르시오.",
                options: [
                    "1) 공부나 운동에 집중할 때 나오는 표정이 귀여워서",
                    "2) 대화가 너무 재밌고 같이 있을 때 시간이 아쉬울 정도여서",
                    "3) 감자떡같이 생겨서"
                ],
                correct: [0, 1, 2], // All must be selected
                isMulti: true
            },
            {
                id: 5,
                question: "문제 5. 만약 내가 이것만 준비하고 다른 선물 안했으면 실망할건가요..",
                options: [
                    "1) 그럴리가 없징 이것만으로도 너무 감동인걸 💖",
                    "2) 당연한거 아님;; 준비안했으면 나가라 😡",
                    "3) 와 이건 아니지 진짜 실망이다 😭"
                ],
                correct: [0], // 0-based index: 0 is option 1
                isMulti: false
            }
        ];

        // Default Letter Draft Text
        let defaultLetterText = `승열아 안녕! ❤️
우리가 벌써 만난 지 400일이 되었네! 🥳

축구랑 농구 좋아하는 승열이를 생각하면서 승부차기 퀴즈 게임으로 마음을 전해봤는데, 5점 만점으로 문제 다 맞췄지? 😉

함께 보낸 400일 동안 너랑 맛있는 것도 먹고, 이야기 나누고, 집중하는 귀여운 모습들 볼 때마다 매 순간이 너무 소중하고 행복했어. 같이 있으면 시간이 왜 이렇게 빠르지 싶을 정도로 아쉽구!

항상 내 옆에서 힘이 되어주고 웃게 해줘서 정말 고마워.
앞으로도 지금처럼 서로 아껴주면서 이쁜 추억 많이 쌓아가자.

우리 승열이 많이 많이 좋아해! 400일 축하해 🩵⚽🏀`;

        // State variables
        let currentQuestionIdx = 0;
        let score = 0;
        let selectedOptions = [];
        let isAnimating = false;

        // On Load initialization
        window.addEventListener('DOMContentLoaded', () => {
            // Load saved letter from localStorage if available
            const savedLetter = localStorage.getItem('boyoung_letter_400');
            if (savedLetter) {
                defaultLetterText = savedLetter;
            }
            document.getElementById('letter-content-display').textContent = defaultLetterText;
        });

        // Start Game
        function startGame() {
            currentQuestionIdx = 0;
            score = 0;
            updateScoreUI();
            document.getElementById('start-screen').classList.add('hidden');
            document.getElementById('letter-screen').classList.add('hidden');
            document.getElementById('game-screen').classList.remove('hidden');
            loadQuestion();
        }

        // Restart Game
        function restartGame() {
            startGame();
        }

        // Load Current Question
        function loadQuestion() {
            isAnimating = false;
            selectedOptions = [];
            const q = quizData[currentQuestionIdx];

            // Reset Field Elements Position
            resetFieldAnimations();

            // Update UI elements
            document.getElementById('question-number').textContent = `문제 ${q.id} / ${quizData.length}`;
            document.getElementById('question-text').textContent = q.question;

            const multiBadge = document.getElementById('multi-select-badge');
            if (q.isMulti) {
                multiBadge.classList.remove('hidden');
            } else {
                multiBadge.classList.add('hidden');
            }

            // Render Options
            const container = document.getElementById('options-container');
            container.innerHTML = '';

            q.options.forEach((optText, idx) => {
                const btn = document.createElement('button');
                btn.className = `w-full text-left p-3.5 rounded-xl border-2 border-slate-200 bg-slate-50 text-slate-700 font-bold text-xs sm:text-sm transition-all flex items-center justify-between hover:bg-sky-50 active:scale-[0.99]`;
                btn.onclick = () => selectOption(idx, btn, q.isMulti);
                
                btn.innerHTML = `
                    <span>${optText}</span>
                    <span class="check-icon opacity-0 text-sky-500"><i class="fa-solid fa-circle-check text-base"></i></span>
                `;
                container.appendChild(btn);
            });

            // Update Submit Button Text
            document.getElementById('submit-btn').innerHTML = `슛 날리기! ⚽`;
        }

        // Handle Option Selection
        function selectOption(idx, btnElement, isMulti) {
            if (isAnimating) return;

            if (isMulti) {
                // Toggle option for multi-select
                if (selectedOptions.includes(idx)) {
                    selectedOptions = selectedOptions.filter(i => i !== idx);
                    btnElement.classList.remove('border-sky-400', 'bg-sky-100', 'text-sky-800');
                    btnElement.classList.add('border-slate-200', 'bg-slate-50', 'text-slate-700');
                    btnElement.querySelector('.check-icon').classList.add('opacity-0');
                } else {
                    selectedOptions.push(idx);
                    btnElement.classList.remove('border-slate-200', 'bg-slate-50', 'text-slate-700');
                    btnElement.classList.add('border-sky-400', 'bg-sky-100', 'text-sky-800');
                    btnElement.querySelector('.check-icon').classList.remove('opacity-0');
                }
            } else {
                // Single select option
                selectedOptions = [idx];
                const allBtns = document.getElementById('options-container').children;
                Array.from(allBtns).forEach((b, i) => {
                    if (i === idx) {
                        b.classList.remove('border-slate-200', 'bg-slate-50', 'text-slate-700');
                        b.classList.add('border-sky-400', 'bg-sky-100', 'text-sky-800');
                        b.querySelector('.check-icon').classList.remove('opacity-0');
                    } else {
                        b.classList.remove('border-sky-400', 'bg-sky-100', 'text-sky-800');
                        b.classList.add('border-slate-200', 'bg-slate-50', 'text-slate-700');
                        b.querySelector('.check-icon').classList.add('opacity-0');
                    }
                });
            }
        }

        // Check Answer & Trigger Kick Animation
        function checkAnswer() {
            if (isAnimating) return;

            if (selectedOptions.length === 0) {
                showToast("정답 항목을 선택해주세요! ⚽");
                return;
            }

            isAnimating = true;
            const q = quizData[currentQuestionIdx];

            // Verify if user selection matches correct answers exactly
            const isCorrect = q.correct.length === selectedOptions.length &&
                              q.correct.every(val => selectedOptions.includes(val));

            // Run Kick Action Animations
            animateShoot(isCorrect);
        }

        // Animation Execution Sequence
        function animateShoot(isGoal) {
            const player = document.getElementById('player');
            const ball = document.getElementById('soccer-ball');
            const keeper = document.getElementById('goalkeeper');
            const overlay = document.getElementById('feedback-overlay');
            const feedbackText = document.getElementById('feedback-text');

            // 1. Player Kicks
            player.classList.add('animate-player-kick');

            setTimeout(() => {
                // 2. Ball Flies
                if (isGoal) {
                    ball.classList.add('animate-ball-goal');
                    // Keeper misses movement
                    keeper.style.transform = 'translateX(-70px) rotate(-30deg)';
                } else {
                    ball.classList.add('animate-ball-miss');
                    // Keeper saves movement
                    keeper.classList.add('animate-keeper-save');
                }
            }, 200);

            // 3. Show Result Overlay & Sound Effect logic
            setTimeout(() => {
                overlay.classList.remove('opacity-0');
                feedbackText.classList.remove('scale-50');
                feedbackText.classList.add('scale-100');

                if (isGoal) {
                    feedbackText.innerHTML = `GOAL! ⚽<br><span class="text-xl text-white font-bold">+1점 획득!</span>`;
                    feedbackText.className = "text-center text-4xl font-black text-yellow-300 drop-shadow-[0_5px_5px_rgba(0,0,0,0.8)] transition-all";
                    score++;
                    updateScoreUI();
                    
                    // Small Confetti Burst
                    confetti({
                        particleCount: 40,
                        spread: 60,
                        origin: { y: 0.4 }
                    });
                } else {
                    feedbackText.innerHTML = `NO GOAL... 😅<br><span class="text-sm text-white font-normal">다시 한번 잘 생각해봐!</span>`;
                    feedbackText.className = "text-center text-3xl font-black text-red-400 drop-shadow-[0_5px_5px_rgba(0,0,0,0.8)] transition-all";
                }
            }, 800);

            // 4. Transition to next question or retry
            setTimeout(() => {
                overlay.classList.add('opacity-0');
                feedbackText.classList.remove('scale-100');
                feedbackText.classList.add('scale-50');

                if (isGoal) {
                    currentQuestionIdx++;
                    if (currentQuestionIdx >= quizData.length) {
                        // Game Clear -> Go to Letter Screen
                        showLetterScreen();
                    } else {
                        loadQuestion();
                    }
                } else {
                    // Retry current question
                    resetFieldAnimations();
                    isAnimating = false;
                }
            }, 2200);
        }

        // Reset Visual Elements in Pitch
        function resetFieldAnimations() {
            const player = document.getElementById('player');
            const ball = document.getElementById('soccer-ball');
            const keeper = document.getElementById('goalkeeper');

            player.className = "absolute bottom-2 left-1/2 -translate-x-1/2 text-4xl z-20 transition-transform";
            ball.className = "absolute bottom-4 left-1/2 -translate-x-1/2 text-2xl z-20 transition-all";
            keeper.className = "absolute top-24 left-1/2 -translate-x-1/2 text-4xl animate-keeper z-10 transition-transform duration-300";
            keeper.style.transform = '';
     }

     // 점수 표시 업데이트
     함수 업데이트ScoreUI() {
     document.getElementById('score-text').텍스트 내용 = 점수;
     }

     // 승리 스크린 & 빅 색종이 효과
     함수 쇼레터스크린() {
     document.getElementById('게임 화면').classList.add('숨겨진');
     document.getElementById('글자 화면').classList.remove('숨겨진');

     // 축하 색종이 조각
     지속 시간 = 2.5 * 1000;
     constend = Date.now() + duration;

     (함수 프레임 () {
     색종이 ({
     입자 수: 5,
     각도: 60,
     스프레드: 55,
     출처: { x: 0 },
     colors: ['#38bdf8', '#7dd3fc', '#fde047', '#f472b6']
     });
     색종이 ({
     입자 수: 5,
     각도: 120,
     스프레드: 55,
     출처: { x: 1 },
     colors: ['#38bdf8', '#7dd3fc', '#fde047', '#f472b6']
     });

     만약 (날짜.나우() < 끝) {
     요청 애니메이션 프레임;
     }
     }());
     }

     // 토스트 도우미
     함수 showToast(msg) {
     const toast = document.createElement('div');
     taste.className = '고정 상위 12개 왼쪽-1/2 - translate-x-1/2 bg-slate-800/90 텍스트-흰색 텍스트-xs 글꼴-볼드 px-4 py-2 둥근 전체 그림자-lg z-50 전이-불투명 지속 시간-300';
     토스트.textContent = msg;
     document.body.appendChild(토스트);
     setTimeout((((()) => {)
     토스트 스타일 불투명도 = '0';
     설정 시간 초과((() => 토스트.(), 300 제거);
     }, 1500);
     }

     // 문자 모달 함수(보영이 편지 수정용 기능)
     함수 openLetterModal() {
     document.getElementById('글자 입력').값 = 기본 문자텍스트;
     document.getElementById('글자-모달').classList.remove('숨겨진');
     }

     함수 닫기 레터모달() {
     document.getElementById('letter-modal').classList.add('숨겨진');
     }

     함수 saveLetter() {
     const text = document.getElementById('글자 입력').가치.trim();
     만약 (!text) {
     showToast("편지 내용을 입력해 주세요!");
     반환;
     }
     기본 편지텍스트 = 텍스트;
     로컬 스토리지.setItem('boyoung_letter_400', 텍스트);
     document.getElementById('글자-콘텐츠 표시').텍스트 내용 = 텍스트;
     레터모달 닫기;
     showToast("편지가 저장되었습니다! 💕");
     }
    </script>
</body>
</html>


