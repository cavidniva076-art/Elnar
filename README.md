# Elnar
Depom
<!DOCTYPE html>
<html lang="az">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ÜRƏK - Tanışlıq</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
</head>
<body class="bg-slate-950 text-white min-h-screen flex flex-col justify-between max-w-md mx-auto p-4 select-none">
    <div class="flex justify-between items-center bg-slate-900 p-4 rounded-2xl border border-slate-800">
        <div class="flex items-center gap-2">
            <i class="fa-solid fa-heart text-rose-500 animate-pulse text-xl"></i>
            <span class="text-xl font-black text-transparent bg-clip-text bg-gradient-to-r from-pink-500 to-rose-400">ÜRƏK</span>
        </div>
        <span class="bg-rose-500/20 text-rose-400 text-[10px] font-bold px-2.5 py-1 rounded-full">Aktiv Söhbət</span>
    </div>

    <div id="card" class="bg-slate-900 border border-slate-800 rounded-3xl overflow-hidden shadow-2xl my-4 flex-1 flex flex-col justify-end relative h-[450px]">
        <img id="p-img" src="https://images.unsplash.com/photo-1494790108377-be9c29b29330?w=400" class="absolute inset-0 w-full h-full object-cover z-0">
        <div class="absolute inset-0 bg-gradient-to-t from-slate-950 via-slate-950/20 to-transparent z-10"></div>
        <div class="p-6 z-20 flex flex-col gap-2">
            <h2 class="text-3xl font-extrabold text-white" id="p-name">Aysel, 24</h2>
            <p class="text-xs text-slate-400 italic" id="p-bio">"Həyatı rənglərlə görməyi sevirəm. Kitablar və qəhvə mənim vazkeçilməzimdi. 🎨☕"</p>
            <div class="grid grid-cols-2 gap-4 mt-2">
                <button onclick="next()" class="bg-slate-850 hover:bg-slate-800 border border-slate-700 py-3 rounded-2xl font-bold text-slate-300 transition text-sm"><i class="fa-solid fa-xmark text-rose-400 mr-1"></i> Keç</button>
                <button onclick="match()" class="bg-gradient-to-r from-pink-500 to-rose-500 py-3 rounded-2xl font-bold text-white transition text-sm"><i class="fa-solid fa-heart mr-1"></i> Bəyən</button>
            </div>
        </div>
    </div>

    <div id="chat" class="hidden bg-slate-900 border border-slate-800 rounded-3xl p-4 my-4 flex-1 flex flex-col justify-between h-[450px]">
        <div class="flex items-center gap-3 pb-3 border-b border-slate-800">
            <img id="c-img" src="" class="w-10 h-10 object-cover rounded-full">
            <h4 id="c-name" class="font-bold text-sm"></h4>
        </div>
        <div id="msgs" class="flex-1 overflow-y-auto my-3 space-y-2 flex flex-col justify-end text-sm"></div>
        <div class="flex gap-2">
            <input id="inp" type="text" placeholder="Mesaj yazın..." class="flex-1 bg-slate-800 border border-slate-700 rounded-xl px-4 py-2.5 text-xs text-white focus:outline-none">
            <button onclick="send()" class="bg-pink-500 px-4 rounded-xl text-xs font-bold">Göndər</button>
        </div>
    </div>

    <div class="bg-slate-900 border border-slate-800 p-3 rounded-2xl flex justify-around text-xs font-bold text-slate-400">
        <button onclick="showTab('card')" class="text-pink-500 flex flex-col items-center gap-1"><i class="fa-solid fa-sparkles text-lg"></i> Kəşf</button>
        <button onclick="showTab('chat')" class="flex flex-col items-center gap-1"><i class="fa-solid fa-message text-lg"></i> Mesajlar</button>
    </div>

    <script>
        const data = [
            { name: "Aysel, 24", bio: "Həyatı rənglərlə görməyi sevirəm. 🎨☕", img: "https://images.unsplash.com/photo-1494790108377-be9c29b29330?w=400", msg: "Salam! Çox şad oldum, necəsən? 😊" },
            { name: "Emin, 27", bio: "Kod yazmaq həyatımdır, gitara da çalıram. 🎸💻", img: "https://images.unsplash.com/photo-1500648767791-00dcc994a43e?w=400", msg: "Xoş gördük! Bəlkə bir gün qəhvə içək?☕" },
            { name: "Lalə, 22", bio: "Fotoqrafiya və memarlıq axtarışındayam. 📸", img: "https://images.unsplash.com/photo-1524504388940-b1c1722653e1?w=400", msg: "Salam, necəsən? Şəkillərin çox maraqlıdır!" }
        ];
        let idx = 0;
        function next() {
            idx = (idx + 1) % data.length;
            document.getElementById('p-img').src = data[idx].img;
            document.getElementById('p-name').innerText = data[idx].name;
            document.getElementById('p-bio').innerText = data[idx].bio;
        }
        function match() {
            alert("💖 UYĞUNLAŞDINIZ! Artıq mesaj yaza bilərsiniz.");
            document.getElementById('c-img').src = data[idx].img;
            document.getElementById('c-name').innerText = data[idx].name;
            document.getElementById('msgs').innerHTML = `<div class="bg-slate-800 p-3 rounded-2xl self-start max-w-[80%]">\${data[idx].msg}</div>`;
            showTab('chat');
        }
        function showTab(id) {
            if(id === 'chat' && !document.getElementById('c-name').innerText) {
                alert("Əvvəlcə kimisə bəyənməlisiniz!");
                return;
            }
            document.getElementById('card').classList.toggle('hidden', id !== 'card');
            document.getElementById('chat').classList.toggle('hidden', id !== 'chat');
        }
        function send() {
            let i = document.getElementById('inp');
            if(!i.value.trim()) return;
            document.getElementById('msgs').innerHTML += `<div class="bg-pink-500 p-3 rounded-2xl self-end max-w-[80%] text-white">\${i.value}</div>`;
            let val = i.value;
            i.value = '';
            setTimeout(() => {
                document.getElementById('msgs').innerHTML += `<div class="bg-slate-800 p-3 rounded-2xl self-start max-w-[80%]">Maraqlıdır! Başqa nə yenilik var? 😊</div>`;
            }, 1000);
        }
    </script>
</body>
</html>
