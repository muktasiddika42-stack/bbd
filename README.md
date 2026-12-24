# bbd
```html
<!DOCTYPE html>
<html lang="bn">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>বিশেষ কারো জন্য বিশেষ কিছু</title>
    <style>
        body {
            margin: 0;
            padding: 0;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            background: linear-gradient(135deg, #ff9a9e 0%, #fecfef 99%, #fecfef 100%);
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            overflow: hidden;
        }

        .container {
            text-align: center;
            background: rgba(255, 255, 255, 0.85);
            padding: 40px;
            border-radius: 20px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.1);
            max-width: 80%;
            width: 400px;
            animation: fadeIn 1.5s ease-in-out;
        }

        h1 {
            color: #d63384;
            font-size: 24px;
            margin-bottom: 20px;
        }

        p {
            color: #495057;
            font-size: 18px;
            line-height: 1.6;
            min-height: 80px;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        button {
            background-color: #d63384;
            color: white;
            border: none;
            padding: 12px 25px;
            font-size: 16px;
            border-radius: 50px;
            cursor: pointer;
            transition: transform 0.2s, background-color 0.2s;
            box-shadow: 0 4px 15px rgba(214, 51, 132, 0.3);
        }

        button:hover {
            background-color: #b02a6c;
            transform: scale(1.05);
        }

        button:active {
            transform: scale(0.95);
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(-20px); }
            to { opacity: 1; transform: translateY(0); }
        }
    </style>
</head>
<body>

    <div class="container">
        <h1>শুভ জন্মদিন! 🎂</h1>
        <p id="message-box">তোমার বিশেষ দিনটি অনেক অনেক সুন্দর হোক!</p>
        <button onclick="nextmessage()">পরেরটা</button>
    </div>

    <script>
        const messages = [
            "এই বিশেষ দিনটিতে তোমার জন্য রইল অনেক ভালোবাসা ও শুভকামনা।",
            "তুমি আমার জীবনে আসার পর সবকিছু অনেক সুন্দর হয়ে উঠেছে।",
            "তোমার হাসিটা যেন সবসময় এভাবেই অমলিন থাকে।",
            "আজকের দিনটি শুধু তোমার, মন খুলে আনন্দ করো!",
            "শুভ জন্মদিন, আমার জীবনের সেরা মানুষটি!"
        ];

        let currentIndex = 0;

        function nextmessage() {
            currentIndex = (currentIndex + 1) % messages.length;
            const messageBox = document.getElementById("message-box");
            messageBox.style.opacity = 0;
            setTimeout(() => {
                messageBox.textContent = messages[currentIndex];
                messageBox.style.opacity = 1;
            }, 200);
        }
    </script>
</body>
</html>
```
