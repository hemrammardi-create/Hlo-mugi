<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Universal AI Chat</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        .custom-scrollbar::-webkit-scrollbar { width: 6px; }
        .custom-scrollbar::-webkit-scrollbar-thumb { background: #4b5563; border-radius: 10px; }
        pre { background: #1e1e1e; color: #d4d4d4; padding: 1rem; border-radius: 0.5rem; overflow-x: auto; }
    </style>
</head>
<body class="bg-[#131314] text-gray-200 h-screen flex overflow-hidden">

    <aside id="sidebar" class="w-64 bg-[#1e1f20] flex-shrink-0 flex flex-col transition-all duration-300">
        <div class="p-4">
            <button onclick="createNewChat()" class="w-full flex items-center gap-3 px-4 py-3 bg-[#2b2c2d] hover:bg-[#37393b] rounded-full text-sm font-medium transition">
                <i class="fa-solid fa-plus"></i> New Chat
            </button>
        </div>
        <div id="chatHistory" class="flex-1 overflow-y-auto custom-scrollbar px-2 space-y-1">
            </div>
        <div class="p-4 border-t border-gray-700">
            <button onclick="toggleModal('settingsModal', true)" class="w-full flex items-center gap-3 px-4 py-2 hover:bg-[#2b2c2d] rounded-lg text-sm transition">
                <i class="fa-solid fa-gear"></i> Settings
            </button>
        </div>
    </aside>

    <main class="flex-1 flex flex-col relative h-full">
        <header class="p-4 flex justify-between items-center">
            <button onclick="toggleSidebar()" class="p-2 hover:bg-[#2b2c2d] rounded-full"><i class="fa-solid fa-bars"></i></button>
            <div class="text-lg font-semibold text-gray-400" id="currentModelDisplay">Universal AI</div>
            <div class="w-10 h-10 rounded-full bg-gradient-to-tr from-blue-500 to-purple-500"></div>
        </header>

        <div id="chatContainer" class="flex-1 overflow-y-auto custom-scrollbar p-4 md:px-20 space-y-6">
            <div id="welcomeScreen" class="h-full flex flex-col items-center justify-center text-center space-y-4">
                <h1 class="text-4xl font-bold bg-gradient-to-r from-blue-400 to-red-400 bg-clip-text text-transparent">Hello, Dev</h1>
                <p class="text-gray-400">How can I help you build something amazing today?</p>
            </div>
            </div>

        <div class="p-4 md:px-20 pb-8">
            <div class="max-w-4xl mx-auto relative bg-[#1e1f20] rounded-2xl p-2 focus-within:ring-1 ring-gray-500">
                <textarea id="userInput" rows="1" placeholder="Enter a prompt here..." 
                    class="w-full bg-transparent border-none focus:ring-0 resize-none py-3 px-4 text-gray-200 custom-scrollbar"></textarea>
                <div class="flex justify-between items-center px-2 pb-1">
                    <div class="flex gap-2 text-gray-400 px-2">
                        <i class="fa-solid fa-image cursor-pointer hover:text-white"></i>
                        <i class="fa-solid fa-code cursor-pointer hover:text-white"></i>
                    </div>
                    <button id="sendBtn" onclick="handleSend()" class="p-2 bg-white text-black rounded-xl hover:bg-gray-200 transition disabled:opacity-50">
                        <i class="fa-solid fa-paper-plane"></i>
                    </button>
                </div>
            </div>
            <p class="text-center text-xs text-gray-500 mt-3">Powered by OpenRouter API. All chats stored locally.</p>
        </div>
    </main>

    <div id="settingsModal" class="hidden fixed inset-0 bg-black/60 backdrop-blur-sm flex items-center justify-center z-50">
        <div class="bg-[#1e1f20] p-6 rounded-2xl w-96 shadow-2xl border border-gray-700">
            <h2 class="text-xl font-bold mb-4">API Settings</h2>
            <div class="space-y-4">
                <div>
                    <label class="block text-xs text-gray-400 mb-1">OpenRouter API Key</label>
                    <input type="password" id="apiKeyInput" class="w-full bg-[#131314] border border-gray-700 rounded-lg p-2 text-sm focus:border-blue-500 outline-none">
                </div>
                <div>
                    <label class="block text-xs text-gray-400 mb-1">Model Name (e.g., google/gemini-2.0-flash-001)</label>
                    <input type="text" id="modelInput" class="w-full bg-[#131314] border border-gray-700 rounded-lg p-2 text-sm focus:border-blue-500 outline-none">
                </div>
            </div>
            <div class="mt-6 flex justify-end gap-3">
                <button onclick="toggleModal('settingsModal', false)" class="px-4 py-2 text-sm hover:bg-gray-800 rounded-lg">Cancel</button>
                <button onclick="saveSettings()" class="px-4 py-2 text-sm bg-blue-600 hover:bg-blue-700 rounded-lg font-medium">Save Changes</button>
            </div>
        </div>
    </div>

    <script>
        // --- State Management ---
        let chats = JSON.parse(localStorage.getItem('ai_chats')) || [];
        let currentChatId = null;
        let config = JSON.parse(localStorage.getItem('ai_config')) || { apiKey: '', model: 'google/gemini-2.0-flash-001' };

        const chatContainer = document.getElementById('chatContainer');
        const userInput = document.getElementById('userInput');
        const chatHistory = document.getElementById('chatHistory');

        // --- Initialization ---
        function init() {
            document.getElementById('apiKeyInput').value = config.apiKey;
            document.getElementById('modelInput').value = config.model;
            document.getElementById('currentModelDisplay').innerText = config.model.split('/').pop();
            renderHistory();
            autoResizeTextarea();
        }

        // --- UI Logic ---
        function toggleSidebar() {
            const sidebar = document.getElementById('sidebar');
            sidebar.classList.toggle('w-0');
            sidebar.classList.toggle('opacity-0');
        }

        function toggleModal(id, show) {
            document.getElementById(id).classList.toggle('hidden', !show);
        }

        function autoResizeTextarea() {
            userInput.addEventListener('input', function() {
                this.style.height = 'auto';
                this.style.height = (this.scrollHeight) + 'px';
            });
        }

        function saveSettings() {
            config.apiKey = document.getElementById('apiKeyInput').value;
            config.model = document.getElementById('modelInput').value;
            localStorage.setItem('ai_config', JSON.stringify(config));
            document.getElementById('currentModelDisplay').innerText = config.model.split('/').pop();
            toggleModal('settingsModal', false);
        }

        // --- Chat Logic ---
        function createNewChat() {
            currentChatId = Date.now();
            chats.unshift({ id: currentChatId, title: 'New Chat', messages: [] });
            updateLocalStorage();
            renderMessages();
            renderHistory();
        }

        function updateLocalStorage() {
            localStorage.setItem('ai_chats', JSON.stringify(chats));
        }

        async function handleSend() {
            const text = userInput.value.trim();
            if (!text || !config.apiKey) return;
            if (!currentChatId) createNewChat();

            const chat = chats.find(c => c.id === currentChatId);
            if (chat.messages.length === 0) chat.title = text.substring(0, 30) + '...';
            
            chat.messages.push({ role: 'user', content: text });
            userInput.value = '';
            userInput.style.height = 'auto';
            
            renderMessages();
            await getAIResponse(chat);
        }

        async function getAIResponse(chat) {
            const aiMsg = { role: 'assistant', content: '...' };
            chat.messages.push(aiMsg);
            renderMessages();

            try {
                const response = await fetch("https://openrouter.ai/api/v1/chat/completions", {
                    method: "POST",
                    headers: {
                        "Authorization": `Bearer ${config.apiKey}`,
                        "Content-Type": "application/json"
                    },
                    body: JSON.stringify({
                        "model": config.model,
                        "messages": chat.messages.filter(m => m.content !== '...')
                    })
                });

                const data = await response.json();
                aiMsg.content = data.choices[0].message.content;
            } catch (error) {
                aiMsg.content = "Error: Failed to connect to API. Check your key and model name.";
                console.error(error);
            }

            updateLocalStorage();
            renderMessages();
            renderHistory();
        }

        function renderMessages() {
            const chat = chats.find(c => c.id === currentChatId);
            if (!chat || chat.messages.length === 0) {
                document.getElementById('welcomeScreen').classList.remove('hidden');
                chatContainer.innerHTML = ''; 
                chatContainer.appendChild(document.getElementById('welcomeScreen'));
                return;
            }
            
            document.getElementById('welcomeScreen').classList.add('hidden');
            chatContainer.innerHTML = chat.messages.map(m => `
                <div class="flex gap-4 ${m.role === 'user' ? 'justify-end' : ''} animate-in fade-in duration-300">
                    <div class="max-w-[80%] ${m.role === 'user' ? 'bg-[#2b2c2d] p-3 rounded-2xl' : 'w-full'}">
                        <div class="text-xs text-gray-500 mb-1 uppercase font-bold tracking-wider">${m.role}</div>
                        <div class="prose prose-invert max-w-none text-gray-200 whitespace-pre-wrap">${m.content}</div>
                    </div>
                </div>
            `).join('');
            chatContainer.scrollTop = chatContainer.scrollHeight;
        }

        function renderHistory() {
            chatHistory.innerHTML = chats.map(c => `
                <button onclick="loadChat(${c.id})" class="w-full text-left px-4 py-2 rounded-lg text-sm truncate transition ${c.id === currentChatId ? 'bg-[#2b2c2d]' : 'hover:bg-[#2b2c2d]' }">
                    <i class="fa-regular fa-message mr-2"></i> ${c.title}
                </button>
            `).join('');
        }

        function loadChat(id) {
            currentChatId = id;
            renderMessages();
            renderHistory();
        }

        // --- Event Listeners ---
        userInput.addEventListener('keydown', (e) => {
            if (e.key === 'Enter' && !e.shiftKey) {
                e.preventDefault();
                handleSend();
            }
        });

        init();
    </script>
</body>
</html>
