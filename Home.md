<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Happy Birthday!</title>
    <style>
        body {
            font-family: 'Comic Sans MS', cursive, sans-serif;
            background-color: #f0e68c;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            margin: 0;
            color: #333;
            text-align: center;
            flex-direction: column;
            animation: fadeIn 2s ease-in-out;
        }
        @keyframes fadeIn {
            from { opacity: 0; }
            to { opacity: 1; }
        }
        .card {
            background-color: #fff;
            border-radius: 15px;
            padding: 40px;
            box-shadow: 0 10px 20px rgba(0, 0, 0, 0.1);
            position: relative;
            transform: scale(0.9);
            animation: cardGrow 1s forwards;
        }
        @keyframes cardGrow {
            to { transform: scale(1); }
        }
        .birthday-message {
            font-size: 2.5em;
            color: #e91e63;
            margin: 0 0 20px;
            animation: textPop 1.5s ease-in-out;
        }
        @keyframes textPop {
            0% { transform: scale(0); }
            70% { transform: scale(1.1); }
            100% { transform: scale(1); }
        }
        .friend-name {
            font-size: 1.8em;
            color: #ff9800;
            margin: 10px 0;
            animation: slideIn 1.5s ease-in-out;
        }
        @keyframes slideIn {
            from { transform: translateX(-100%); }
            to { transform: translateX(0); }
        }
        .wishes {
            font-size: 1.2em;
            margin-top: 20px;
        }
        .confetti {
            position: absolute;
            width: 100%;
            height: 100%;
            top: 0;
            left: 0;
            overflow: hidden;
            pointer-events: none;
        }
        .confetti-piece {
            position: absolute;
            width: 10px;
            height: 10px;
            background-color: #e91e63;
            transform: rotate(45deg);
            opacity: 0;
            animation: confettiFall 5s infinite;
        }
        .confetti-piece:nth-child(2n) { background-color: #ffeb3b; }
        .confetti-piece:nth-child(3n) { background-color: #2196f3; }
        .confetti-piece:nth-child(4n) { background-color: #4caf50; }
        .confetti-piece:nth-child(5n) { background-color: #9c27b0; }
        .confetti-piece:nth-child(6n) { background-color: #ff5722; }
        @keyframes confettiFall {
            0% { transform: translateY(-100%) rotate(0deg); opacity: 1; }
            100% { transform: translateY(100vh) rotate(720deg); opacity: 0; }
        }
    </style>
</head>
<body>
    <div class="card">
        <h1 class="birthday-message">Happy Birthday!</h1>
        <p class="friend-name">Dear [Friend's Name]</p>
        <p class="wishes">Wishing you a day filled with joy, laughter, and everything you love. Hope you have a fantastic year ahead!</p>
        <p class="wishes">Best wishes,</p>
        <p class="wishes">Aarav</p>
        <div class="confetti">
            <div class="confetti-piece" style="left: 10%; animation-delay: 0s;"></div>
            <div class="confetti-piece" style="left: 20%; animation-delay: 1s;"></div>
            <div class="confetti-piece" style="left: 30%; animation-delay: 2s;"></div>
            <div class="confetti-piece" style="left: 40%; animation-delay: 0.5s;"></div>
            <div class="confetti-piece" style="left: 50%; animation-delay: 2.5s;"></div>
            <div class="confetti-piece" style="left: 60%; animation-delay: 1.5s;"></div>
            <div class="confetti-piece" style="left: 70%; animation-delay: 3s;"></div>
            <div class="confetti-piece" style="left: 80%; animation-delay: 0.8s;"></div>
            <div class="confetti-piece" style="left: 90%; animation-delay: 2.2s;"></div>
        </div>
    </div>
</body>
</html>