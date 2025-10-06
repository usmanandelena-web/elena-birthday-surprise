# elena-birthday-surprise[Uploading bdayy.html…]()<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Happy Birthday, Elena! 🎉</title>
    <style>
        body {
            font-family: 'Arial', sans-serif;
            background: linear-gradient(135deg, #ff9a9e 0%, #fecfef 50%, #fecfef 100%);
            margin: 0;
            padding: 0;
            color: #333;
            overflow-x: hidden;
        }
        header {
            text-align: center;
            padding: 50px 20px;
            background: rgba(255, 255, 255, 0.8);
            box-shadow: 0 4px 8px rgba(0,0,0,0.1);
        }
        h1 {
            font-size: 3em;
            color: #d63384;
            margin: 0;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.1);
            animation: pulse 2s infinite;
        }
        @keyframes pulse {
            0% { transform: scale(1); }
            50% { transform: scale(1.05); }
            100% { transform: scale(1); }
        }
        .countdown {
            font-size: 1.5em;
            margin: 20px 0;
            color: #e91e63;
        }
        .section {
            max-width: 800px;
            margin: 40px auto;
            padding: 20px;
            background: rgba(255, 255, 255, 0.9);
            border-radius: 15px;
            box-shadow: 0 4px 12px rgba(0,0,0,0.1);
            text-align: center;
        }
        .letter {
            background: #fff5f5;
            border: 2px dashed #e91e63;
            border-radius: 15px;
            padding: 25px;
            margin: 20px 0;
            font-style: italic;
            line-height: 1.6;
            font-size: 1.1em;
            color: #d63384;
            text-align: left;
            box-shadow: inset 0 2px 4px rgba(0,0,0,0.05);
        }
        .stickers {
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            gap: 20px;
            margin: 20px 0;
        }
        .sticker {
            font-size: 4em; /* Large and cute */
            animation: float 3s ease-in-out infinite;
            transition: transform 0.3s;
            cursor: pointer;
        }
        .sticker:hover {
            transform: scale(1.2) rotate(10deg); /* Bounce and twirl on hover */
        }
        @keyframes float {
            0%, 100% { transform: translateY(0px); }
            50% { transform: translateY(-10px); }
        }
        .message-section {
            position: relative;
        }
        .message-input {
            width: 100%;
            min-height: 100px;
            padding: 15px;
            border: 2px solid #e91e63;
            border-radius: 10px;
            font-size: 1.1em;
            resize: vertical;
            margin-bottom: 10px;
            background: #fff;
        }
        .emoji-btn, .send-btn {
            background: #e91e63;
            color: white;
            border: none;
            padding: 10px 20px;
            border-radius: 20px;
            cursor: pointer;
            font-size: 1em;
            margin: 5px;
            transition: background 0.3s;
        }
        .emoji-btn:hover, .send-btn:hover {
            background: #d63384;
        }
        .emoji-picker {
            position: absolute;
            top: 100%;
            left: 0;
            right: 0;
            background: white;
            border: 2px solid #e91e63;
            border-radius: 10px;
            padding: 15px;
            display: none;
            z-index: 10;
            max-height: 200px;
            overflow-y: auto;
            box-shadow: 0 4px 12px rgba(0,0,0,0.1);
        }
        .emoji-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(40px, 1fr));
            gap: 10px;
            text-align: center;
        }
        .emoji-option {
            font-size: 2em;
            cursor: pointer;
            padding: 5px;
            border-radius: 5px;
            transition: background 0.3s;
        }
        .emoji-option:hover {
            background: #ffebee;
        }
        .response-bubble {
            background: #e8f5e8;
            border: 1px solid #4caf50;
            border-radius: 15px;
            padding: 15px;
            margin: 15px 0;
            text-align: left;
            display: none;
            animation: fadeIn 0.5s;
        }
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(10px); }
            to { opacity: 1; transform: translateY(0); }
        }
        .notes {
            text-align: left;
            line-height: 1.6;
        }
        .notes ul {
            list-style-type: none;
            padding: 0;
        }
        .notes li {
            background: #ffebee;
            margin: 10px 0;
            padding: 15px;
            border-radius: 10px;
            border-left: 5px solid #e91e63;
        }
        footer {
            text-align: center;
            padding: 20px;
            background: rgba(0,0,0,0.1);
            color: #666;
            margin-top: 40px;
        }
        /* Confetti Animation */
        .confetti {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 1000;
        }
        .particle {
            position: absolute;
            width: 10px;
            height: 10px;
            background: #ff6b6b;
            animation: fall linear infinite;
        }
        @keyframes fall {
            to {
                transform: translateY(100vh) rotate(360deg);
            }
        }
        /* Responsive */
        @media (max-width: 600px) {
            h1 { font-size: 2em; }
            .sticker { font-size: 3em; }
            .letter { font-size: 1em; padding: 15px; }
            .emoji-option { font-size: 1.5em; }
        }
    </style>
</head>
<body>
    <!-- Background Music (Optional - Soft Birthday Tune) -->
    <audio autoplay loop style="display: none;">
        <source src="https://www.soundjay.com/misc/sounds/bell-ringing-05.wav" type="audio/wav"> <!-- Replace with your MP3/MIDI -->
        Your browser does not support the audio element.
    </audio>

    <!-- Confetti Effect -->
    <div class="confetti" id="confetti"></div>

    <header>
        <h1>Happy Birthday, Elena! 🎂💕</h1>
        <p style="font-size: 1.2em; color: #666;">October 9th – The day the world got even brighter! And after 104 wonderful days together, I love you more than ever. Here's to many more adventures! 🥂</p>
        <div class="countdown" id="countdown"></div>
    </header>

    <section class="section">
        <h2>🎈 A Special Day for My Wifey</h2>
        <div class="letter">
            Happy Birthday my cutie 🥳💖 even though we’re miles apart 🌍 I’m thinking about you nonstop 😘 it’s been 104 days since we’ve been together and babe I still get butterflies thinking about you 🦋💓 I miss your smile 😍 your laugh 😂 and the way your hand fits in mine ✋🤚 I wish I could teleport right now and hug you tight 🤗💞 make you giggle until your cheeks hurt 😏💖 and spoil you like crazy 🎁🍫 you’re not just my wife you’re my partner in crime 🫶 my heart ❤️ my favorite person in the whole world 🌎 every second without you feels like forever ⏳ but thinking of you keeps me going 💌 I can’t wait till we’re together again 🥰 then I’ll make sure your birthday feels extra special 🎉💖 until then remember I’m sending you all my love 😘🔥 hugs kisses and cheeky little thoughts 💋💘 happy birthday my everything 💝
        </div>
    </section>

    <section class="section">
        <h2>🎉 Cute Stickers Just for You!</h2>
        <p>Some fun stickers to brighten your day – click or hover for a little surprise! 💕</p>
        <div class="stickers">
            <span class="sticker">🎂</span>
            <span class="sticker">💖</span>
            <span class="sticker">🦋</span>
            <span class="sticker">😘</span>
            <span class="sticker">🤗</span>
            <span class="sticker">🎁</span>
            <span class="sticker">😂</span>
            <span class="sticker">🌍</span>
            <span class="sticker">❤️</span>
            <span class="sticker">🥳</span>
            <!-- Add more if you want: <span class="sticker">🍫</span> -->
        </div>
    </section>

    <section class="section message-section">
        <h2>💬 Type a Message & Add Emojis!</h2>
        <p>Write me a quick note or reaction to my letter – make it fun with emojis! 😊</p>
        <textarea class="message-input" id="messageInput" placeholder="Type your message here... e.g., 'I love you too! 🥰'"></textarea>
        <button class="emoji-btn" onclick="toggleEmojiPicker()">Add Emojis 🎉</button>
        <button class="send-btn" onclick="sendMessage()">Send Message 💌</button>
        
        <div class="emoji-picker" id="emojiPicker">
            <div class="emoji-grid">
                <span class="emoji-option" onclick="insertEmoji('❤️')">❤️</span>
                <span class="emoji-option" onclick="insertEmoji('💖')">💖</span>
                <span class="emoji-option" onclick="insertEmoji('🦋')">🦋</span>
                <span class="emoji-option" onclick="insertEmoji('😘')">😘</span>
                <span class="emoji-option" onclick="insertEmoji('🤗')">🤗</span>
                <span class="emoji-option" onclick="insertEmoji('🎂')">🎂</span>
                <span class="emoji-option" onclick="insertEmoji('🥳')">🥳</span>
                <span class="emoji-option" onclick="insertEmoji('😂')">😂</span>
                <span class="emoji-option" onclick="insertEmoji('😍')">😍</span>
                <span class="emoji-option" onclick="insertEmoji('🎁')">🎁</span>
                <span class="emoji-option" onclick="insertEmoji('🍫')">🍫</span>
                <span class="emoji-option" onclick="insertEmoji('🌍')">🌍</span>
                <!-- Add more emojis here if desired -->
            </div>
        </div>
        
        <div class="response-bubble" id="responseBubble">
            <strong>Your Message:</strong> <span id="savedMessage"></span>
        </div>
    </section>

    <section class="section">
        <h2>💌 Love Notes from Me</h2>
        <div class="notes">
            <ul>
                <li><strong>Our 104 Days:</strong> From the day we started this journey, every single moment with you has been pure magic. Can't believe how fast time flies when you're this happy!</li>
                <li><strong>Our Adventures:</strong> Even across the miles, our late-night video calls, surprise messages, and dreaming about our next reunion make every moment feel like an epic adventure. Can't wait to make them real! 🌍✨</li>
                <li><strong>Why I Love You:</strong> Your kindness, laughter, and the way you make everything better. You're my forever.</li>
                <li><strong>For This Birthday:</strong> Wishing you joy, health, and all your dreams coming true. Let's make this year epic! 🎉</li>
                <!-- Add more notes here! -->
            </ul>
        </div>
    </section>

    <footer>
        <p>Made with ❤️ by Your Loving Partner | October 9th Celebration Site</p>
        <p>Share this with friends/family or keep it our secret! 🌟</p>
    </footer>

    <script>
        // Countdown to Next October 9th
        function updateCountdown() {
            const now = new Date();
            let birthday = new Date(now.getFullYear(), 9 - 1, 9); // October 9 (month 9 in JS)
            if (now > birthday) {
                birthday.setFullYear(now.getFullYear() + 1);
            }
            const diff = birthday - now;
            const days = Math.floor(diff / (1000 * 60 * 60 * 24));
            const hours = Math.floor((diff % (1000 * 60 * 60 * 24)) / (1000 * 60 * 60));
            const minutes = Math.floor((diff % (1000 * 60 * 60)) / (1000 * 60));
            document.getElementById('countdown').innerHTML = 
                `Time until your next birthday: ${days}d ${hours}h ${minutes}m 🎂`;
        }
        updateCountdown();
        setInterval(updateCountdown, 60000); // Update every minute

        // Confetti Animation
        function createConfetti() {
            const confetti = document.getElementById('confetti');
            for (let i = 0; i < 50; i++) {
                const particle = document.createElement('div');
                particle.className = 'particle';
                particle.style.left = Math.random() * 100 + 'vw';
                particle.style.background = `hsl(${Math.random() * 60 + 300}, 70%, 60%)`; // Pink/Gold tones
                particle.style.animationDuration = (Math.random() * 3 + 2) + 's';
                particle.style.opacity = Math.random();
                confetti.appendChild(particle);
                setTimeout(() => particle.remove(), 5000);
            }
        }
        createConfetti(); // Run on load
        setInterval(createConfetti, 3000); // Repeat every 3 seconds

        // Interactive Emoji Message Functions
        function toggleEmojiPicker() {
            const picker = document.getElementById('emojiPicker');
            picker.style.display = picker.style.display === 'block' ? 'none' : 'block';
        }

        function insertEmoji(emoji) {
            const textarea = document.getElementById('messageInput');
            const start = textarea.selectionStart;
            const end = textarea.selectionEnd;
            const text = textarea.value;
            textarea.value = text.substring(0, start) + emoji + text.substring(end);
            textarea.focus();
            textarea.setSelectionRange(start + emoji.length, start + emoji.length);
            toggleEmojiPicker(); // Close picker after insert
        }

        function sendMessage() {
            const message = document.getElementById('messageInput').value.trim();
            if (message) {
                localStorage.setItem('elenaBirthdayMessage', message);
                document.getElementById('savedMessage').textContent = message;
                document.getElementById('responseBubble').style.display = 'block';
                document.getElementById('messageInput').value = ''; // Clear input
                alert('Message saved! 💕 It\'s now displayed below. Refresh to see it again!');
            } else {
                alert('Type something first! 😊');
            }
        }

        // Load saved message on page load
        window.onload = function() {
            const savedMessage = localStorage.getItem('elenaBirthdayMessage');
            if (savedMessage) {
                document.getElementById('savedMessage').textContent = savedMessage;
                document.getElementById('responseBubble').style.display = 'block';
            }
        };
    </script>
</body>
</html>


for her bday
