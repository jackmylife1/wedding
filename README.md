<!DOCTYPE html>
<html lang="zh-TW">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>JUI CHIEN & LI PING 婚禮邀請</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:wght@300;400;600&family=Playfair+Display:wght@400;500;600&family=Noto+Serif+TC:wght@300;400;600&display=swap" rel="stylesheet">
    <style>
        body { font-family: 'Noto Serif TC', serif; background-color: #faf7f2; color: #5d5d5d; scroll-behavior: smooth; }
        .font-cormorant { font-family: 'Cormorant Garamond', serif; }
        .font-playfair { font-family: 'Playfair Display', serif; }
        .glass-nav { backdrop-filter: blur(12px); background: rgba(255, 255, 255, 0.8); }
        .card-shadow { box-shadow: 0 10px 25px -5px rgba(0,0,0,0.1); }
        .hidden-transition { transition: max-height 0.4s ease-in-out, opacity 0.4s ease; }
    </style>
</head>
<body>

    <nav class="fixed w-full z-50 glass-nav border-b border-stone-200">
        <div class="max-w-4xl mx-auto px-6 py-4 flex justify-between items-center">
            <span class="text-xl font-cormorant tracking-widest text-[#d4a373]">C & P</span>
            <div class="space-x-4 md:space-x-6 text-xs md:text-sm">
                <a href="#about" class="hover:text-[#d4a373] transition">關於我們</a>
                <a href="#details" class="hover:text-[#d4a373] transition">婚禮詳情</a>
                <a href="#dresscode" class="hover:text-[#d4a373] transition">著裝建議</a>
                <a href="#rsvp" class="hover:text-[#d4a373] transition">出席回函</a>
            </div>
        </div>
    </nav>

    <header id="about" class="h-screen flex flex-col items-center justify-center text-center relative" style="background: url('https://i.postimg.cc/VLrs6dTz/biao-dan.jpg') center/cover;">
        <div class="absolute inset-0 bg-black/20"></div>
        <div class="relative z-10 text-white p-6 max-w-lg mt-32">
            <h1 class="text-3xl md:text-4xl font-playfair tracking-[0.2em] uppercase whitespace-nowrap">JUI CHIEN & LI PING</h1>
            <p class="mt-4 text-xs md:text-sm tracking-[0.4em] opacity-90 uppercase">喜歡你，是一輩子的習慣</p>
        </div>
    </header>

    <section class="py-20 px-6">
        <h2 class="text-sm font-cormorant text-center mb-10 tracking-widest text-[#d4a373]">THE COUNTDOWN</h2>
        <div id="countdown" class="flex justify-center items-center gap-2 md:gap-6 text-center"></div>
        <div class="mt-16 px-6">
            <p class="text-center italic text-stone-400">
                「 遇見你之後，世界變得柔軟。<br>謝謝你看見我的不完美，卻依然選擇愛我、陪我走向未來。」
            </p>
        </div>
    </section>

    <section id="details" class="max-w-xl mx-auto px-6 py-20">
        <h2 class="text-sm font-cormorant text-center mb-12 text-[#d4a373] uppercase tracking-widest">WEDDING DETAILS</h2>
        <div class="bg-white p-8 rounded-2xl card-shadow text-stone-900">
            <h3 class="flex justify-between items-baseline mb-4 border-l-4 border-[#d4a373] pl-3 text-stone-900">
                <span class="text-xl font-bold">訂婚儀式</span>
                <span class="text-[#d4a373] text-base font-bold tracking-tight">2026.11.14 (六)</span>
            </h3>
            <p class="text-stone-900 mb-6">地點：<span class="text-stone-400">桃園青青格麗絲莊園</span></p>
            <p class="text-stone-900 mb-6">時間：<span class="text-stone-400">09:30 入場 / 10:00 典禮開始</span></p>
            
            <h3 class="flex justify-between items-baseline mb-4 border-l-4 border-[#8da399] pl-3 text-stone-900">
                <span class="text-xl font-bold">午宴資訊</span>
                <span class="text-[#d4a373] text-base font-bold tracking-tight">2026.11.14 (六)</span>
            </h3>
            <p class="text-stone-900 mb-6">地點：<span class="text-stone-400">桃園青青格麗絲莊園</span></p>
            <p class="text-stone-900 mb-6">時間：<span class="text-stone-400">11:30 入席 / 12:00 準時開席</span></p>
            
            <button onclick="toggleAccordion()" class="text-[#d4a373] underline hover:text-[#8da399] transition">查看交通指引</button>
            <div id="accordion" class="hidden-transition max-h-0 opacity-0 overflow-hidden mt-4">
                <img src="https://i.postimg.cc/L57x8yWh/ge-li-si-zhuang-yuan-de-tu-xiao-ka-02.jpg" class="w-full rounded-lg" alt="交通資訊">
            </div>
        </div>
    </section>

    <section id="dresscode" class="max-w-xl mx-auto px-6 py-20 bg-stone-100/50">
        <h2 class="text-sm font-cormorant text-center mb-4 text-[#d4a373] uppercase tracking-widest">DRESS CODE</h2>
        <p class="text-center text-stone-900 text-xl font-bold mb-8">服裝色系建議</p>
        <div class="flex flex-wrap justify-center gap-4 mt-8">
            <div class="bg-white p-5 rounded-xl card-shadow flex flex-col items-center gap-2 w-28">
                <span class="text-stone-700 text-[13px]">霧藍色</span>
                <div class="w-8 h-8 rounded-full bg-[#8da399]"></div>
                <span class="text-stone-400 text-[11px]">Dusty Blue</span>
            </div>
            <div class="bg-white p-5 rounded-xl card-shadow flex flex-col items-center gap-2 w-28">
                <span class="text-stone-700 text-[13px]">香檳米色</span>
                <div class="w-8 h-8 rounded-full bg-[#f5e6ca] border border-stone-200"></div>
                <span class="text-stone-400 text-[11px]">Champagne</span>
            </div>
            <div class="bg-white p-5 rounded-xl card-shadow flex flex-col items-center gap-2 w-28">
                <span class="text-stone-700 text-[13px]">焦糖磚紅</span>
                <div class="w-8 h-8 rounded-full bg-[#a35d48]"></div>
                <span class="text-stone-400 text-[11px]">Caramel</span>
            </div>
        </div>
    </section>

    <section id="rsvp" class="max-w-md mx-auto px-6 py-20">
        <div class="bg-white p-8 rounded-2xl card-shadow text-stone-900">
            <h2 class="text-2xl text-stone-900 text-center mb-1 font-bold">出席回函</h2>
            <h2 class="text-xs font-cormorant text-center mb-10 text-[#d4a373] uppercase tracking-widest italic">AWAITING YOUR REPLY</h2>
            <form id="rsvpForm" action="INSERT_YOUR_GOOGLE_FORM_ACTION_URL_HERE" target="hidden_iframe" method="POST" class="space-y-6">
                <label class="block font-bold text-stone-900 text-xs">
                    姓名 <span class="text-stone-400 font-normal text-[10px] uppercase">NAME</span>
                    <input type="text" name="entry.YOUR_NAME_ID" required class="w-full border-b border-stone-300 py-3 mt-1 focus:border-stone-900 focus:outline-none bg-transparent transition">
                </label>
                <label class="block font-bold text-stone-900 text-xs">
                    電子信箱 <span class="text-stone-400 font-normal text-[10px] uppercase">EMAIL</span>
                    <input type="email" name="entry.YOUR_EMAIL_ID" class="w-full border-b border-stone-300 py-3 mt-1 focus:border-stone-900 focus:outline-none bg-transparent transition">
                </label>
                <label class="block font-bold text-stone-900 text-xs">
                    與新人的關係 <span class="text-stone-400 font-normal text-[10px] uppercase">RELATIONSHIP</span>
                    <select name="entry.YOUR_RELATIONSHIP_ID" class="w-full text-sm border-b border-stone-300 py-3 mt-1 focus:border-stone-900 focus:outline-none bg-transparent transition">
                        <option value="">請選擇</option>
                        <option value="親友">親友</option>
                        <option value="同事">同事</option>
                        <option value="其他">其他</option>
                    </select>
                </label>
                <div class="grid grid-cols-2 gap-6">
                    <label class="block font-bold text-stone-900 text-xs">
                        儀式人數 <span class="text-stone-400 font-normal text-[10px] uppercase">CEREMONY</span>
                        <input type="number" name="entry.YOUR_CEREMONY_ID" min="0" class="w-full border-b border-stone-300 py-3 mt-1 focus:border-stone-900 focus:outline-none bg-transparent transition">
                    </label>
                    <label class="block font-bold text-stone-900 text-xs">
                        午宴人數 <span class="text-stone-400 font-normal text-[10px] uppercase">BANQUET</span>
                        <input type="number" name="entry.YOUR_BANQUET_ID" min="0" class="w-full border-b border-stone-300 py-3 mt-1 focus:border-stone-900 focus:outline-none bg-transparent transition">
                    </label>
                </div>
                <button type="submit" onclick="handleRSVP()" class="w-full py-4 mt-6 bg-[#8da399] text-white rounded-lg shadow-lg hover:bg-[#d4a373] transition">送出提交</button>
            </form>
            <div id="rsvpMessage" class="hidden mt-4 text-center text-[#8da399] font-bold">感謝您的回覆，我們期待與您相見！</div>
        </div>
    </section>

    <iframe name="hidden_iframe" class="hidden"></iframe>
    <script>
        function updateCountdown() {
            const target = new Date("2026-11-14T10:00:00").getTime();
            const now = new Date().getTime();
            const diff = target - now;
            const d = Math.floor(diff / (1000 * 60 * 60 * 24));
            const h = Math.floor((diff % (1000 * 60 * 60 * 24)) / (1000 * 60 * 60));
            const m = Math.floor((diff % (1000 * 60 * 60)) / (1000 * 60));
            const s = Math.floor((diff % (1000 * 60)) / 1000);
            const container = document.getElementById('countdown');
            container.innerHTML = [d, h, m, s].map((val, i) => `
                <div class="flex flex-col items-center">
                    <div class="bg-white p-3 md:p-4 rounded-xl card-shadow text-xl md:text-2xl font-bold w-14 h-14 md:w-20 md:h-20 flex items-center justify-center border-b border-stone-100">${val}</div>
                    <span class="text-[9px] mt-2 tracking-widest text-stone-400">${['DAYS','HRS','MIN','SEC'][i]}</span>
                </div>
            `).join('<div class="text-stone-300 self-start mt-4">|</div>');
        }
        setInterval(updateCountdown, 1000);
        updateCountdown();

        function toggleAccordion() {
            const el = document.getElementById('accordion');
            const isOpen = !el.classList.contains('max-h-0');
            el.style.maxHeight = isOpen ? '0px' : el.scrollHeight + 'px';
            el.classList.toggle('max-h-0');
            el.classList.toggle('opacity-0');
            el.classList.toggle('opacity-100');
        }

        function handleRSVP() {
            document.getElementById('rsvpForm').classList.add('hidden');
            document.getElementById('rsvpMessage').classList.remove('hidden');
        }
    </script>
</body>
</html>
