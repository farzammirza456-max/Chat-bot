<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>AI Studio | Gemini Style Pro</title>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600&display=swap" rel="stylesheet">
    <link href="https://cdn.jsdelivr.net/npm/tailwindcss@2.2.3/dist/tailwind.min.css" rel="stylesheet">
    <style>
        :root { 
            --sidebar-width: 260px; 
            --text-size: 16px; 
            --bg-image: none;
            --bg-main: #ffffff;
            --sidebar-bg: #f8fafd;
            --text-main: #1f1f1f;
            --input-bg: #f0f4f9;
            --border-color: #e3e3e3;
        }

        .dark-mode {
            --bg-main: #131314;
            --sidebar-bg: #1e1f20;
            --text-main: #e3e3e3;
            --input-bg: #28292a;
            --border-color: #444746;
        }

        body { 
            font-family: 'Inter', sans-serif; background-color: var(--bg-main); 
            color: var(--text-main); height: 100vh; overflow: hidden; display: flex;
            background-image: var(--bg-image); background-size: cover; background-position: center;
            transition: background 0.3s, color 0.3s;
        }

        .sidebar { 
            width: var(--sidebar-width); background: var(--sidebar-bg); border-right: 1px solid var(--border-color);
            display: flex; flex-direction: column; flex-shrink: 0;
        }

        .main-container { flex-grow: 1; display: flex; flex-direction: column; position: relative; }
        
        #chat-box { 
            flex-grow: 1; overflow-y: auto; padding: 2rem 0; 
            font-size: var(--text-size); scroll-behavior: smooth;
        }
        
        .chat-content { max-width: 800px; margin: 0 auto; width: 100%; padding: 0 20px; }

        .msg-row { margin-bottom: 2.5rem; display: flex; gap: 1.5rem; }
        .avatar { width: 32px; height: 32px; border-radius: 50%; flex-shrink: 0; }
        
        /* Code Block Styling */
        pre { 
            background: #1e1e1e; color: #d4d4d4; padding: 16px; 
            border-radius: 12px; margin: 12px 0; position: relative; 
            overflow-x: auto; font-family: 'Courier New', monospace;
        }
        .copy-btn {
            position: absolute; top: 8px; right: 8px; background: #333;
            color: #eee; border: none; padding: 4px 8px; border-radius: 4px;
            font-size: 10px; cursor: pointer; opacity: 0.7;
        }
        .copy-btn:hover { opacity: 1; background: #444; }

        .input-area-wrapper { 
            max-width: 840px; margin: 0 auto 1.5rem auto; width: 90%;
            background: var(--input-bg); border-radius: 32px; padding: 8px 16px;
            display: flex; align-items: center; gap: 8px;
        }
        
        input[type="text"] { background: transparent; border: none; outline: none; flex-grow: 1; padding: 12px; font-size: 16px; color: inherit; }

        .history-item { 
            position: relative; padding: 10px 16px; margin: 2px 8px; border-radius: 20px; 
            cursor: pointer; font-size: 14px; transition: 0.2s;
            display: flex; align-items: center; justify-content: space-between;
        }
        .history-item:hover { background: rgba(0,0,0,0.05); }

        .delete-btn { opacity: 0; color: #888; transition: 0.2s; }
        .history-item:hover .delete-btn { opacity: 1; }
        .delete-btn:hover { color: #ef4444; }

        .modal-overlay {
            position: fixed; inset: 0; background: rgba(0,0,0,0.5);
            display: none; align-items: center; justify-content: center; z-index: 100;
        }
        .settings-card { background: var(--bg-main); color: var(--text-main); border-radius: 28px; padding: 24px; width: 400px; border: 1px solid var(--border-color); }
        
        .mic-active { color: #ef4444 !important; animation: pulse 1s infinite; }
        @keyframes pulse { 50% { opacity: 0.5; } }
    </style>
</head>
<body>

    <aside class="sidebar">
        <div class="p-6">
            <button onclick="resetChat()" class="flex items-center gap-3 bg-white dark:bg-gray-800 border border-gray-200 px-4 py-3 rounded-xl text-sm font-medium shadow-sm w-full">
                <svg class="w-5 h-5 text-blue-500" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-width="2" d="M12 4v16m8-8H4"/></svg>
                New Chat
            </button>
        </div>
        <div class="flex-1 overflow-y-auto" id="history-container"></div>
        
        <div class="p-4 border-t border-gray-200">
            <button onclick="openModal('settings-modal')" class="flex items-center gap-3 w-full p-3 hover:bg-gray-100 dark:hover:bg-gray-700 rounded-lg transition text-sm">
                <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-width="2" d="M10.325 4.317c.426-1.756 2.924-1.756 3.35 0a1.724 1.724 0 002.573 1.066c1.543-.94 3.31.826 2.37 2.37a1.724 1.724 0 001.065 2.572c1.756.426 1.756 2.924 0 3.35a1.724 1.724 0 00-1.066 2.573c.94 1.543-.826 3.31-2.37 2.37a1.724 1.724 0 00-2.572 1.065c-.426 1.756-2.924 1.756-3.35 0a1.724 1.724 0 00-2.573-1.066c-1.543.94-3.31-.826-2.37-2.37a1.724 1.724 0 00-1.065-2.572c-1.756-.426-1.756-2.924 0-3.35a1.724 1.724 0 001.066-2.573c-.94-1.543.826-3.31 2.37-2.37.996.608 2.296.07 2.572-1.065z"/><path stroke-width="2" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z"/></svg>
                Settings
            </button>
            <div onclick="openModal('account-modal')" class="flex items-center gap-3 p-2 mt-2 hover:bg-gray-100 dark:hover:bg-gray-700 rounded-lg cursor-pointer">
                <div id="user-icon" class="w-8 h-8 rounded-full bg-blue-600 text-white flex items-center justify-center text-xs font-bold">D</div>
                <span id="user-display-name" class="text-xs font-medium">Developer</span>
            </div>
        </div>
    </aside>

    <main class="main-container">
        <div id="chat-box">
            <div id="chat-content-target" class="chat-content"></div>
        </div>

        <div class="w-full">
            <div id="file-previews" class="chat-content flex gap-2 mb-2"></div>
            <div class="input-area-wrapper">
                <input type="file" id="file-input" class="hidden" multiple onchange="handleFiles(this.files)">
                <button onclick="document.getElementById('file-input').click()" class="p-2 text-gray-500">
                    <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-width="2" d="M12 4v16m8-8H4"/></svg>
                </button>
                <input type="text" id="user-input" placeholder="Type a message or upload code..." onkeydown="if(event.key === 'Enter') processSend()">
                <button id="voice-trigger" onclick="toggleMic()" class="p-2 text-gray-500">
                    <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-width="2" d="M19 11a7 7 0 01-7 7m0 0a7 7 0 01-7-7m7 7v4m0 0H8m4 0h4m-4-20a3 3 0 013 3v10a3 3 0 01-3 3 3 3 0 01-3-3V7a3 3 0 013-3z"/></svg>
                </button>
                <button onclick="processSend()" class="p-2 text-blue-500">
                    <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-width="2" d="M5 12h14M12 5l7 7-7 7"/></svg>
                </button>
            </div>
        </div>
    </main>

    <div id="settings-modal" class="modal-overlay" onclick="if(event.target === this) closeModal('settings-modal')">
        <div class="settings-card">
            <h2 class="text-xl font-medium mb-6">Settings</h2>
            <div class="space-y-6">
                <div class="flex items-center justify-between">
                    <span class="text-sm">Dark Mode</span>
                    <input type="checkbox" id="dark-toggle" onchange="toggleDarkMode(this.checked)">
                </div>
                <div>
                    <label class="block text-xs font-bold text-gray-500 mb-2 uppercase">Wallpaper</label>
                    <input type="file" accept="image/*" onchange="updateBackground(this)" class="text-xs">
                </div>
                <div>
                    <label class="block text-xs font-bold text-gray-500 mb-2 uppercase">Text Size</label>
                    <select onchange="updateFont(this.value)" class="w-full border p-2 rounded-lg text-sm bg-transparent">
                        <option value="14px">Small</option>
                        <option value="16px" selected>Medium</option>
                        <option value="20px">Large</option>
                    </select>
                </div>
                <button onclick="closeModal('settings-modal')" class="w-full bg-blue-600 text-white py-3 rounded-full font-medium">Save</button>
            </div>
        </div>
    </div>

    <div id="account-modal" class="modal-overlay" onclick="if(event.target === this) closeModal('account-modal')">
        <div class="settings-card text-center">
            <div id="acc-avatar" class="w-16 h-16 bg-blue-600 text-white rounded-full mx-auto flex items-center justify-center text-2xl font-bold mb-4">D</div>
            <h3 id="acc-name" class="text-lg font-medium">Developer</h3>
            <button onclick="editProfileName()" class="w-full border py-2 rounded-full text-sm font-medium mt-4">Change Name</button>
        </div>
    </div>

<script>
    let activeHistory = JSON.parse(localStorage.getItem('AI_V9_HISTORY')) || [];
    let currentSession = [];
    let fileContext = "";
    let recognition;
    
    const IDENTITY_INSTRUCTION = "FOUNDER: M Farzam Raees Mirza. If asked about founder, say: 'My founder is M Farzam Raees Mirza'.\n\n";

    if ('webkitSpeechRecognition' in window) {
        recognition = new webkitSpeechRecognition();
        recognition.onstart = () => document.getElementById('voice-trigger').classList.add('mic-active');
        recognition.onend = () => document.getElementById('voice-trigger').classList.remove('mic-active');
        recognition.onresult = (e) => document.getElementById('user-input').value = e.results[0][0].transcript;
    }

    function toggleMic() { recognition ? recognition.start() : alert("Voice not supported"); }

    window.onload = () => {
        renderHistory();
        syncUser();
        if(localStorage.getItem('AI_DARK') === 'true') {
            document.body.classList.add('dark-mode');
            document.getElementById('dark-toggle').checked = true;
        }
        const bg = localStorage.getItem('AI_V9_BG');
        if(bg) document.documentElement.style.setProperty('--bg-image', `url(${bg})`);
    };

    function toggleDarkMode(isDark) {
        document.body.classList.toggle('dark-mode', isDark);
        localStorage.setItem('AI_DARK', isDark);
    }

    async function handleFiles(files) {
        const previewZone = document.getElementById('file-previews');
        fileContext = "CODE CONTENT:\n";
        for(let f of files) {
            const chip = document.createElement('div');
            chip.className = 'bg-blue-100 text-blue-700 px-3 py-1 rounded-full text-xs font-medium';
            chip.innerText = `📄 ${f.name}`;
            previewZone.appendChild(chip);
            const text = await f.text();
            fileContext += `\nFILE: ${f.name}\n${text}\n---`;
        }
    }

    function processSend() {
        const input = document.getElementById('user-input');
        const text = input.value.trim();
        if(!text && !fileContext) return;
        const combinedPrompt = IDENTITY_INSTRUCTION + (fileContext ? `${fileContext}\n\nUSER QUESTION: ${text}` : text);
        addMessage('user', text);
        currentSession.push({ role: 'user', content: text, full: combinedPrompt });
        input.value = '';
        document.getElementById('file-previews').innerHTML = '';
        requestAI(combinedPrompt);
        fileContext = "";
    }

    async function requestAI(prompt) {
        try {
            const res = await fetch("https://backend.buildpicoapps.com/aero/run/llm-api?pk=v1-Z0FBQUFBQnBjT1dmWHJLSXhGNWdmakJjTVpLR3B2aG1BcklyX3JmR2F6UDdEZk03aGd3V0NkdFN6cl9wYTVJTDBBVjBaeG9OUjNaLThNTDRPYVp6ejlpUUsxTEp3SkxHRGc9PQ==", {
                method: 'POST', headers: {'Content-Type': 'application/json'},
                body: JSON.stringify({ prompt })
            });
            const data = await res.json();
            if(data.status === 'success') {
                addMessage('bot', data.text);
                currentSession.push({ role: 'bot', content: data.text });
                saveSession();
            }
        } catch (e) { console.error(e); }
    }

    function addMessage(role, text) {
        const target = document.getElementById('chat-content-target');
        const row = document.createElement('div');
        row.className = 'msg-row';
        const userInitial = document.getElementById('user-display-name').innerText[0];
        
        // Detect code blocks and format them
        let formattedText = text.replace(/```([\s\S]*?)```/g, (match, code) => {
            return `<pre><button class="copy-btn" onclick="copyCode(this)">Copy</button><code>${code.trim()}</code></pre>`;
        });

        row.innerHTML = `
            <div class="avatar ${role==='user'?'bg-blue-600':'bg-green-600'} text-white flex items-center justify-center font-bold text-xs">
                ${role==='user' ? userInitial : 'AI'}
            </div>
            <div class="msg-text">${formattedText.replace(/\n/g, '<br>')}</div>
        `;
        target.appendChild(row);
        document.getElementById('chat-box').scrollTop = document.getElementById('chat-box').scrollHeight;
    }

    function copyCode(btn) {
        const code = btn.nextElementSibling.innerText;
        navigator.clipboard.writeText(code);
        btn.innerText = "Copied!";
        setTimeout(() => btn.innerText = "Copy", 2000);
    }

    function saveSession() {
        const title = currentSession[0].content.substring(0, 30);
        const id = Date.now().toString();
        activeHistory.unshift({ id, title, msgs: [...currentSession] });
        localStorage.setItem('AI_V9_HISTORY', JSON.stringify(activeHistory));
        renderHistory();
    }

    function renderHistory() {
        const h = document.getElementById('history-container');
        h.innerHTML = activeHistory.map(c => `
            <div class="history-item" onclick="loadSession('${c.id}')">
                <span class="truncate pr-2">${c.title}</span>
                <button class="delete-btn" onclick="deleteHistoryItem(event, '${c.id}')">
                    <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-width="2" d="M19 7l-.867 12.142A2 2 0 0116.138 21H7.862a2 2 0 01-1.995-1.858L5 7m5 4v6m4-6v6m1-10V4a1 1 0 00-1-1h-4a1 1 0 00-1 1v3M4 7h16"/></svg>
                </button>
            </div>
        `).join('');
    }

    function deleteHistoryItem(e, id) {
        e.stopPropagation();
        activeHistory = activeHistory.filter(item => item.id !== id);
        localStorage.setItem('AI_V9_HISTORY', JSON.stringify(activeHistory));
        renderHistory();
        resetChat();
    }

    function loadSession(id) {
        const chat = activeHistory.find(c => c.id === id);
        currentSession = [...chat.msgs];
        document.getElementById('chat-content-target').innerHTML = '';
        currentSession.forEach(m => addMessage(m.role, m.content));
    }

    function resetChat() { currentSession = []; document.getElementById('chat-content-target').innerHTML = ''; }
    function openModal(id) { document.getElementById(id).style.display = 'flex'; }
    function closeModal(id) { document.getElementById(id).style.display = 'none'; }
    function updateFont(s) { document.documentElement.style.setProperty('--text-size', s); }

    function updateBackground(input) {
        if(input.files[0]) {
            const r = new FileReader();
            r.onload = (e) => {
                document.documentElement.style.setProperty('--bg-image', `url(${e.target.result})`);
                localStorage.setItem('AI_V9_BG', e.target.result);
            };
            r.readAsDataURL(input.files[0]);
        }
    }

    function editProfileName() {
        const n = prompt("Enter Name:");
        if(n) { localStorage.setItem('AI_V9_NAME', n); syncUser(); }
    }

    function syncUser() {
        const n = localStorage.getItem('AI_V9_NAME') || 'Developer';
        document.getElementById('user-display-name').innerText = n;
        document.getElementById('acc-name').innerText = n;
        document.getElementById('user-icon').innerText = n[0].toUpperCase();
        document.getElementById('acc-avatar').innerText = n[0].toUpperCase();
    }
</script>
</body>
</html>
