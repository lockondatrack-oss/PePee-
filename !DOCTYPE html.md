<!DOCTYPE html>  
<html lang="my">  
<head>  
    <meta charset="UTF-8">  
    <meta name="viewport" content="width=device-width, initial-scale=1.0">  
    <title>PePee</title>  
    <style>  
        * {  
            margin: 0;  
            padding: 0;  
            box-sizing: border-box;  
        }  
  
        body {  
            background: #fadde1;  
            background: radial-gradient(circle at 10% 30%, #ffe2ec, #facbd9);  
            min-height: 100vh;  
            display: flex;  
 align-items: center;  
            justify-content: center;  
            padding: 1.5rem;  
            font-family: 'Segoe UI', 'Pyidaungsu', 'Myanmar3', 'Noto Sans Myanmar', sans-serif;  
            position: relative;  
        }  
  
        /* floating hearts + petals */  
        .float-bg {  
            position: fixed;  
            top: 0;  
            left: 0;  
            width: 100%;  
            height: 100%;  
            pointer-events: none;  
            z-index: 0;  
            overflow: hidden;  
        }  
        .float-item {  
            position: absolute;  
            color: rgba(250, 140, 160, 0.25);  
            font-size: 2.4rem;  
            user-select: none;  
            animation: up 18s linear infinite;  
            bottom: -15vh;  
        }  
        @keyframes up {  
            0% { transform: translateY(0) rotate(0deg); opacity: 0.5; }  
            100% { transform: translateY(-120vh) rotate(500deg); opacity: 0.0; }  
        }  
  
        .paper {  
            position: relative;  
            z-index: 15;  
            max-width: 800px;  
            width: 100%;  
            background: rgba(255, 248, 250, 0.85);  
            backdrop-filter: blur(14px);  
            -webkit-backdrop-filter: blur(14px);  
            border-radius: 2.5rem 1.8rem 2.5rem 1.8rem;  
            box-shadow: 0 30px 50px -12px #b36f82, 0 0 0 2px rgba(255, 255, 255, 0.9) inset, 0 0 0 5px #ffddee inset;  
            padding: 2.5rem 2.2rem;  
            border: 2px solid #ffdee8;  
        }  
  
        /* main title - only "PePee" */  
        .title-block {  
            text-align: center;  
            margin-bottom: 1.8rem;  
            position: relative;  
        }  
        .title-block h1 {  
            font-size: 5rem;  
            font-weight: 800;  
            background: linear-gradient(145deg, #ba2b52, #d45a7a, #b63b5c);  
            -webkit-background-clip: text;  
            background-clip: text;  
            color: transparent;  
            letter-spacing: 6px;  
            text-shadow: 0 8px 20px #ffb6c9, 0 0 0 3px #ffffffb0;  
            line-height: 1.1;  
            transform: rotate(-0.5deg);  
            filter: drop-shadow(0 4px 6px #fcaac0);  
        }  
        .title-block h1::before {  
            content: "💘";  
            font-size: 4rem;  
            margin-right: 0.5rem;  
            filter: drop-shadow(0 0 8px crimson);  
        }  
        .title-block h1::after {  
            content: "💘";  
            font-size: 4rem;  
            margin-left: 0.5rem;  
            filter: drop-shadow(0 0 8px crimson);  
        }  
        .title-underline {  
            height: 6px;  
            background: linear-gradient(90deg, transparent, #ff98b5, #ff6f97, #ff98b5, transparent);  
            width: 60%;  
            margin: 0.5rem auto 0;  
            border-radius: 6px;  
        }  
  
        /* message container */  
        .love-words {  
            background: #fff4f7f2;  
            border-radius: 2.8rem 1.5rem 2.8rem 1.5rem;  
            padding: 2.3rem 2rem;  
            box-shadow: 0 10px 0 #c96f89, 0 25px 30px -12px #faa7bd;  
            border: 2px solid white;  
            margin: 1.8rem 0 2rem 0;  
        }  
  
        .burmese-text {  
            font-size: 1.6rem;  
            line-height: 2;  
            color: #2f1b25;  
            font-weight: 430;  
            white-space: pre-wrap;  
        }  
  
        .burmese-text p {  
            margin-bottom: 1.8rem;  
            padding-left: 0.8rem;  
            border-left: 6px solid #ffb0c6;  
            border-radius: 0 20px 20px 0;  
        }  
  
        .burmese-text p:last-child {  
            margin-bottom: 0;  
        }  
  
        .burmese-text span {  
            background: #ffe2ed;  
            padding: 0.1rem 1rem;  
            border-radius: 40px;  
            color: #a0294b;  
            display: inline-block;  
            font-weight: 500;  
        }  
  
        .english-part {  
            background: #fff0f5f2;  
            border-radius: 30px 10px 30px 10px;  
            padding: 2rem 2rem;  
            font-size: 1.55rem;  
            line-height: 1.7;  
            border: 2px solid white;  
            border-right: 8px solid #ff9eb8;  
            border-left: 8px solid #ff9eb8;  
            margin: 2rem 0;  
            color: #1d1320;  
            box-shadow: 0 8px 18px #fec9d6;  
        }  
  
        .english-part i {  
            color: #b13c5c;  
            font-weight: 550;  
        }  
  
        .love-quote-highlight {  
            background: #fecfdbb3;  
            border-radius: 50px;  
            padding: 0.5rem 1.5rem;  
            display: inline-block;  
            margin-top: 0.8rem;  
            font-weight: 500;  
        }  
  
        .signature-row {  
            display: flex;  
            align-items: center;  
            justify-content: space-between;  
            margin: 2.2rem 0 1rem;  
            flex-wrap: wrap;  
            border-top: 3px dashed #ffa5bd;  
            padding-top: 1.5rem;  
        }  
        .signature-left {  
            font-size: 2rem;  
            font-family: 'Brush Script MT', cursive;  
            color: #bc3f62;  
            transform: rotate(-3deg);  
            text-shadow: 2px 2px 0 #ffe2f0;  
        }  
        .beating-core {  
            animation: beat 1.2s infinite;  
            font-size: 2.4rem;  
        }  
        @keyframes beat {  
            0% { transform: scale(1); }  
            50% { transform: scale(1.3); color: #ed174b; text-shadow: 0 0 15px red; }  
            100% { transform: scale(1); }  
        }  
  
        .btn-container {  
            display: flex;  
            justify-content: center;  
            margin: 1.8rem 0 0.5rem;  
        }  
        .pep-btn {  
            background: #fbc7d6;  
            border: none;  
            font-size: 1.8rem;  
            padding: 0.8rem 2.5rem;  
            border-radius: 60px 16px 60px 16px;  
            color: #721f3b;  
            font-weight: 650;  
            box-shadow: 0 8px 0 #b14260, 0 10px 20px #f7a6bc;  
            cursor: pointer;  
            transition: 0.12s;  
            border: 2px solid white;  
            display: inline-flex;  
            align-items: center;  
            gap: 1.2rem;  
        }  
        .pep-btn:active {  
            transform: translateY(7px);  
            box-shadow: 0 3px 0 #b14260, 0 7px 14px #f7a6bc;  
        }  
        .extra-msg {  
            text-align: center;  
            font-size: 1.5rem;  
            color: #942d4e;  
            min-height: 4.5rem;  
            padding: 0.9rem;  
            background: #fff0f6d9;  
            border-radius: 70px;  
            margin-top: 1rem;  
            border: 1px solid white;  
            backdrop-filter: blur(2px);  
        }  
  
        .editable-note {  
            text-align: center;  
            margin-top: 2rem;  
            font-size: 1.4rem;  
            background: #ffe9f0;  
            border-radius: 70px;  
            padding: 0.5rem 1.2rem;  
            color: #872843;  
            border: 2px dotted #ff99bb;  
            cursor: default;  
        }  
  
        @media (max-width: 500px) {  
            .paper { padding: 1.5rem 1rem; }  
            .title-block h1 { font-size: 3.2rem; }  
            .title-block h1::before, .title-block h1::after { font-size: 2.5rem; }  
            .burmese-text { font-size: 1.35rem; }  
        }  
    </style>  
</head>  
<body>  
  
    <!-- floating background items (petals & hearts) -->  
    <div class="float-bg" id="bgContainer"></div>  
  
    <!-- main letter card -->  
    <div class="paper">  
        <!-- Title is simply "PePee" with cute decorations -->  
        <div class="title-block">  
            <h1>PePee</h1>  
            <div class="title-underline"></div>  
        </div>  
  
        <!-- Burmese deep message (ပီပီးအတွက် ကိုယ်ရေးတဲ့စကားများ) -->  
        <div class="love-words">  
            <div class="burmese-text">  
                <p>နောင့်လေပီပီးကိုသဘောကျတယ် အရမ်းကိုသဘောကျတယ်<br>  
                ပီပီးအသံလေးတွေသဘောကျတယ်<br>  
                စကားပြောပုံလေးတွေကိုသဘောကျတယ်<br>  
                ပီပီးအပြုံးတွေကိုသဘောကျတယ်<br>  
                အဲ့တော့ ကိုကို သိလိုက်တာ <br>  
                ပီပီးရဲ့ physical ကိုသဘောကျတာထက် ပီပီးရဲ့ mental ကိုသဘောကျတာ အဲ့တော့ ကိုက ပီပီးရဲ့ဖြစ်တည်မှုတိုင်းကိုသဘောကျနေမိတာပါ</p>  
  
                <p>ပီပီးကိုအရမ်းလည်းစိတ်ပူတယ် အရာရာကွာ <br>  
                ပီပီးဘာလုပ်နေမလဲ အဆင်မပြေရဲ့လား<br>  
                နေမကောင်းရဲ့လား တခုခုစားပီးပီလား<br>  
                ရေချိုးပီးခြမ်းနေမလား ခေါင်းလျော်ပီးဆံပင်တွေကိုခြောက်အောင်သုတ်ပါ့မလား အရာရာတွေးပီးစိတ်ပူတယ်<br>  
                ဘာကြောင့်ရယ်တော့မသိဘူး ပီပီးကိုချစ်လို့ပဲထင်ပါရဲ့ ပီပီးကိုစိတ်ပူတဲ့စိတ်ကိုထိန်းလို့မရဘူး</p>  
  
                <p>တခါတလေ ကိုကိုလေ သိမ်ငယ်စိတ်ဖြစ်တယ် ကိုယ်ကပီပီးဘေးကလူတွေနဲ့ယှဉ်နိုင်ပါ့မလား…..<br>  
                တွေးရင်း တကယ်ရင်မောတယ်</p>  
  
                <p>ပြန်တွေးကြည့်ရင်လည်း အပိုင်ဆိုင်သေးပေမဲ့ မဆုံးရှုံးချင်ဘူး နောင့်ဘာလို့ဒီစိတ်ကို မေ့လို့မရလည်းဆိုတာလည်းမသိဘူး ပီပီး နောင့်လည်းပြည့်စုံတဲ့သူမဟုတ်ဘူး တေဋ်နေတတ်နေတာလည်းမရှိဘူး ဒီအတိုင်းပီပီးဘေးမှာ အမြဲရှိနေပေးပီး ပီပီး အပြုံးတွေကိုထိုင်ငေးချင်တဲ့ သာမာန်လူလေးတစ်ယောက်ပါ</p>  
            </div>  
        </div>  
  
        <!-- English part with love definition -->  
        <div class="english-part">  
            <p><i>And i love u so….. <br> For me!!!</i></p>  
            <p>Love is someone who see the harsh side of you and still chooses to love you — someone who makes things happen for you when you can’t.<br>  
            Someone who holds you and calms you down as tears pour out of your eyes.<br>  
            It's someone voicing all the good things about you when all you see is the bad.<br>  
            It's someone who makes sure you are ok.<br>  
            It's someone who thinks about you every night and every single day.<br>  
            It's someone who’s constantly pouring themselves into you.<br></p>  
            <div class="love-quote-highlight">That what love is and its also the way i treat you PePee 🥺❤️</div>  
        </div>  
  
        <!-- signature row with heartbeat -->  
        <div class="signature-row">  
            <span class="signature-left">ကိုကို</span>  
            <span class="beating-core" id="pulseHeart">💗</span>  
            <span style="font-size: 1.8rem; color:#b43f5c;">ထာဝရချစ်</span>  
        </div>  
  
        <!-- interactive button for extra sweetness -->  
        <div class="btn-container">  
            <button class="pep-btn" id="pepBtn"><span>🌸</span> ပီပီးလေး <span>🌸</span></button>  
        </div>  
        <div class="extra-msg" id="surpriseMsg"></div>  
  
        <!-- editable inside joke (double click to change) -->  
        <div class="editable-note" id="customNote">  
            💖 ပီပီးဆံပင်တွေ ခြောက်အောင် သုတ်နော် ဂရုစိုက်တယ် 💖  
        </div>  
    </div>  
  
    <!-- tiny floating watermark -->  
    <div style="position:fixed; bottom:10px; left:12px; background: rgba(255,240,245,0.6); border-radius: 40px; padding: 4px 18px; color:#9e3957; backdrop-filter: blur(3px); z-index:99; border:1px solid white; font-size:1.1rem;">  
        💕 PePee အတွက် နောင့်နှလုံးသား  
    </div>  
  
    <script>  
        (function() {  
            // background floating elements  
            const bg = document.getElementById('bgContainer');  
            const symbols = ['🌸', '🌼', '💖', '💘', '🌷', '🩷', '✨', '🌺', '💗', '🌸', '🌙', '⭐'];  
            for (let i=0; i<32; i++) {  
                const el = document.createElement('div');  
                el.classList.add('float-item');  
                el.style.left = Math.random()*100 + '%';  
                el.style.fontSize = (1.5 + Math.random()*3) + 'rem';  
                el.style.animationDuration = (8 + Math.random()*20) + 's';  
                el.style.animationDelay = (Math.random()*12) + 's';  
                el.style.opacity = 0.3 + Math.random()*0.4;  
                el.textContent = symbols[Math.floor(Math.random()*symbols.length)];  
                bg.appendChild(el);  
            }  
  
            // interactive button: display random sweet notes  
            const btn = document.getElementById('pepBtn');  
            const msgDiv = document.getElementById('surpriseMsg');  
            const heartSpan = document.getElementById('pulseHeart');  
  
            const secretMessages = [  
                "ပီပီးကို အကြိမ်ရေမရှိတွေးနေတယ် 💭",  
                "ကိုကို့ရဲ့ သာမာန်လူလေးက ပီပီးကိုအသည်းစွဲ",  
                "ပီပီးရဲ့အပြုံးက ကိုကို့အတွက်မနက်ခင်းနေရောင်ခြည် 🌞",  
                "ပီပီးရှိနေတာကိုကို့အတွက်လုံလောက်တယ်",  
                "ကိုကို ပီပီးဘေးမှာအမြဲရှိမယ် 🫂",  
                "ပီပီးလေးသိမ်ငယ်စရာမလိုဘူးနော်",  
                "You're my favorite person, PePee 🥺",  
                "I love you more than yesterday, less than tomorrow",  
                "ပီပီးကိုချစ်တဲ့စိတ်က ထိန်းလို့မရဘူး 💘",  
                "ကိုကို့ကိုပီပီးသတိရလား… အမြဲသတိရနေတယ်",  
                "ပီပီးလေးရဲ့အသံက ကိုကို့အတွက်တေးဂီတပဲ"  
            ];  
  
            btn.addEventListener('click', () => {  
                const randomIdx = Math.floor(Math.random() * secretMessages.length);  
                msgDiv.textContent = '💌 ' + secretMessages[randomIdx] + ' 💌';  
                msgDiv.style.background = '#ffe2f0';  
                msgDiv.style.boxShadow = '0 4px 16px #ffa8c0';  
                // make heart beat faster  
                heartSpan.style.animation = 'none';  
                heartSpan.offsetHeight;  
                heartSpan.style.animation = 'beat 0.7s infinite';  
  
                // floating heart effect  
                const flyingHeart = document.createElement('div');  
                flyingHeart.textContent = '💖';  
                flyingHeart.style.position = 'fixed';  
                flyingHeart.style.fontSize = '3rem';  
                flyingHeart.style.left = (btn.getBoundingClientRect().left + 30) + 'px';  
                flyingHeart.style.top = (btn.getBoundingClientRect().top - 20) + 'px';  
                flyingHeart.style.pointerEvents = 'none';  
                flyingHeart.style.zIndex = '999';  
                flyingHeart.style.animation = 'up 1.2s ease-out forwards';  
                document.body.appendChild(flyingHeart);  
                setTimeout(() => flyingHeart.remove(), 1300);  
            });  
  
            // double-click to edit the custom note (inside joke)  
            const noteDiv = document.getElementById('customNote');  
            noteDiv.addEventListener('dblclick', function() {  
                const newText = prompt("ပီပီးကို ပြောချင်တဲ့ စကားလေး ပြောင်းလိုက်ပါ (edit this note):", noteDiv.textContent.trim());  
                if (newText && newText.trim() !== '') {  
                    noteDiv.textContent = '💖 ' + newText + ' 💖';  
                }  
            });  
  
            // double-click signature to personalize  
            const signature = document.querySelector('.signature-left');  
            signature.addEventListener('dblclick', function() {  
                const nameInput = prompt("သင့်နာမည် (သို့) ချစ်စနိုးအခေါ်လေး ရိုက်ထည့်ပါ:");  
                if (nameInput && nameInput.trim() !== '') {  
                    signature.textContent = nameInput.trim();  
                }  
            });  
  
        })();  
    </script>  
  
</body>  
</html>  
