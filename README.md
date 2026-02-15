<!DOCTYPE html>
<html lang="en" class="h-full">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>RealTime FreeChatbot</title>
    
    <script src="https://cdn.tailwindcss.com"></script>
    
    <script src="https://cdn.jsdelivr.net/npm/marked/marked.min.js"></script>
    
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/highlight.js/11.9.0/styles/github-dark.min.css">
    <script src="https://cdnjs.cloudflare.com/ajax/libs/highlight.js/11.9.0/highlight.min.js"></script>

    <script>
        tailwind.config = {
            darkMode: 'class',
            theme: {
                extend: {
                    colors: {
                        gray: {
                            50: '#f9fafb',
                            100: '#f3f4f6',
                            700: '#374151',
                            800: '#1f2937',
                            900: '#111827',
                        }
                    },
                    animation: {
                        'pulse-slow': 'pulse 3s cubic-bezier(0.4, 0, 0.6, 1) infinite',
                    }
                }
            }
        }
    </script>

    <style>
        /* Custom Scrollbar */
        ::-webkit-scrollbar { width: 6px; height: 6px; }
        ::-webkit-scrollbar-track { background: transparent; }
        ::-webkit-scrollbar-thumb { background: #cbd5e1; border-radius: 3px; }
        .dark ::-webkit-scrollbar-thumb { background: #475569; }

        /* Markdown Styles */
        .prose pre { background: #1e1e1e; padding: 1rem; border-radius: 0.5rem; overflow-x: auto; margin: 0.5rem 0; }
        .prose code { font-family: monospace; background: rgba(0,0,0,0.1); padding: 0.1rem 0.3rem; border-radius: 0.2rem; }
        .dark .prose code { background: rgba(255,255,255,0.1); color: #e2e8f0; }
        .prose p { margin-bottom: 0.75rem; line-height: 1.6; }
        .prose ul { list-style-type: disc; padding-left: 1.5rem; margin-bottom: 0.75rem; }
        .prose ol { list-style-type: decimal; padding-left: 1.5rem; margin-bottom: 0.75rem; }
        .prose h1, .prose h2, .prose h3 { font-weight: 700; margin-top: 1.5rem; margin-bottom: 0.5rem; }
        .prose a { color: #3b82f6; text-decoration: underline; }
        .prose img { max-width: 100%; border-radius: 0.5rem; margin: 0.5rem 0; }

        /* Mobile Height Fix */
        body, html { height: 100%; overflow: hidden; }
        
        /* Cursor Blinking for Typing Effect */
        .cursor-blink { animation: blink 1s step-end infinite; }
        @keyframes blink { 0%, 100% { opacity: 1; } 50% { opacity: 0; } }

        /* Hide loader when app loaded */
        body.loaded #loading { display: none; }
    </style>
</head>
<body class="bg-gray-50 text-gray-900 dark:bg-gray-900 dark:text-gray-100 flex transition-colors duration-200">

    <div id="loading" class="fixed inset-0 z-50 flex items-center justify-center bg-white dark:bg-gray-900">
        <div class="flex flex-col items-center gap-4">
            <div class="w-12 h-12 border-4 border-blue-500 border-t-transparent rounded-full animate-spin"></div>
            <p class="text-gray-500 font-medium">Initializing RealTime FreeChatbot...</p>
        </div>
    </div>

    <div id="sidebar-overlay" class="fixed inset-0 bg-black/50 z-20 hidden md:hidden glass transition-opacity" onclick="toggleSidebar()"></div>

    <aside id="sidebar" class="fixed inset-y-0 left-0 z-30 w-64 bg-gray-100 dark:bg-gray-800 transform -translate-x-full md:translate-x-0 transition-transform duration-300 flex flex-col border-r border-gray-200 dark:border-gray-700 h-full">
        <div class="p-4">
            <button onclick="createNewChat()" class="w-full flex items-center gap-3 px-4 py-3 bg-gray-200 dark:bg-gray-700 hover:bg-gray-300 dark:hover:bg-gray-600 rounded-xl transition-colors text-sm font-medium">
                <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 4v16m8-8H4"></path></svg>
                New Chat
            </button>
        </div>

        <div class="flex-1 overflow-y-auto px-2 space-y-1" id="chat-history-list">
            </div>

        <div class="p-4 border-t border-gray-200 dark:border-gray-700 space-y-2">
            <button onclick="toggleTheme()" class="flex items-center gap-3 w-full px-3 py-2 text-sm hover:bg-gray-200 dark:hover:bg-gray-700 rounded-lg">
                <span id="theme-icon-moon" class="hidden"><svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M20.354 15.354A9 9 0 018.646 3.646 9.003 9.003 0 0012 21a9.003 9.003 0 008.354-5.646z"></path></svg></span>
                <span id="theme-icon-sun"><svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 3v1m0 16v1m9-9h-1M4 12H3m15.364 6.364l-.707-.707M6.343 6.343l-.707-.707m12.728 0l-.707.707M6.343 17.657l-.707.707M16 12a4 4 0 11-8 0 4 4 0 018 0z"></path></svg></span>
                <span id="theme-text">Light Mode</span>
            </button>
            
            <button onclick="openModal('settings-modal')" class="flex items-center gap-3 w-full px-3 py-2 text-sm hover:bg-gray-200 dark:hover:bg-gray-700 rounded-lg">
                <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10.325 4.317c.426-1.756 2.924-1.756 3.35 0a1.724 1.724 0 002.573 1.066c1.543-.94 3.31.826 2.37 2.37a1.724 1.724 0 001.065 2.572c1.756.426 1.756 2.924 0 3.35a1.724 1.724 0 00-1.066 2.573c.94 1.543-.826 3.31-2.37 2.37a1.724 1.724 0 00-2.572 1.065c-.426 1.756-2.924 1.756-3.35 0a1.724 1.724 0 00-2.573-1.066c-1.543.94-3.31-.826-2.37-2.37a1.724 1.724 0 00-1.065-2.572c-1.756-.426-1.756-2.924 0-3.35a1.724 1.724 0 001.066-2.573c-.94-1.543.826-3.31 2.37-2.37.996.608 2.296.07 2.572-1.065z"></path><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z"></path></svg>
                Settings
            </button>
        </div>
    </aside>

    <main class="flex-1 flex flex-col h-full md:ml-64 relative">
        
        <header class="flex md:hidden items-center justify-between p-4 border-b border-gray-200 dark:border-gray-800 bg-white dark:bg-gray-900">
            <button onclick="toggleSidebar()" class="p-2 -ml-2 text-gray-600 dark:text-gray-300">
                <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16"></path></svg>
            </button>
            <span class="font-semibold text-lg">RealTime FreeChatbot</span>
            <div class="w-8"></div> </header>

        <div id="chat-container" class="flex-1 overflow-y-auto p-4 md:p-8 space-y-6 pb-32 scroll-smooth">
            <div id="welcome-screen" class="flex flex-col items-center justify-center h-full text-center opacity-80 mt-10">
                <div class="w-16 h-16 bg-blue-500 rounded-full flex items-center justify-center mb-4 text-white">
                    <svg class="w-8 h-8" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 10V3L4 14h7v7l9-11h-7z"></path></svg>
                </div>
                <h2 class="text-2xl font-bold mb-2">How can I help you today?</h2>
                <p class="text-gray-500 dark:text-gray-400 max-w-md">I can generate text, write code, analyze images, and assist with creative tasks. Configure your API key in settings to start.</p>
            </div>
            
            </div>

        <div class="absolute bottom-0 left-0 right-0 bg-gradient-to-t from-white via-white to-transparent dark:from-gray-900 dark:via-gray-900 p-4 md:p-6 pb-6 z-10">
            <div class="max-w-3xl mx-auto bg-gray-100 dark:bg-gray-800 rounded-2xl border border-gray-200 dark:border-gray-700 shadow-lg relative flex flex-col">
                
                <div id="image-preview-container" class="hidden px-4 pt-4 flex gap-2 overflow-x-auto">
                    </div>

                <div class="flex items-end p-2 gap-2">
                    <input type="file" id="file-input" class="hidden" accept="image/*" onchange="handleFileSelect(event)">
                    <button onclick="document.getElementById('file-input').click()" class="p-3 text-gray-500 hover:text-blue-500 dark:text-gray-400 transition-colors rounded-full hover:bg-gray-200 dark:hover:bg-gray-700" title="Upload Image / Convert to Video">
                        <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 16l4.586-4.586a2 2 0 012.828 0L16 16m-2-2l1.586-1.586a2 2 0 012.828 0L20 14m-6-6h.01M6 20h12a2 2 0 002-2V6a2 2 0 00-2-2H6a2 2 0 00-2 2v12a2 2 0 002 2z"></path></svg>
                    </button>

                    <textarea id="user-input" rows="1" class="flex-1 bg-transparent border-0 focus:ring-0 resize-none py-3 max-h-32 text-gray-900 dark:text-white placeholder-gray-500" placeholder="Type a message, ask for an image, or upload..."></textarea>
                    
                    <button id="send-btn" onclick="sendMessage()" class="p-2 mb-1 bg-blue-600 text-white rounded-full hover:bg-blue-700 disabled:opacity-50 disabled:cursor-not-allowed transition-all">
                        <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 12h14M12 5l7 7-7 7"></path></svg>
                    </button>
                </div>
            </div>
            <p class="text-center text-xs text-gray-400 mt-2">AI can make mistakes. Check important info.</p>
        </div>
    </main>

    <div id="settings-modal" class="fixed inset-0 z-50 hidden bg-black/60 flex items-center justify-center p-4">
        <div class="bg-white dark:bg-gray-800 rounded-2xl w-full max-w-md shadow-2xl transform transition-all p-6">
            <div class="flex justify-between items-center mb-6">
                <h3 class="text-xl font-bold">Settings</h3>
                <button onclick="closeModal('settings-modal')" class="text-gray-500 hover:text-gray-700 dark:hover:text-gray-200">
                    <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"></path></svg>
                </button>
            </div>

            <div class="space-y-4">
                <div>
                    <label class="block text-sm font-medium mb-1">OpenRouter API Key</label>
                    <input type="password" id="api-key-input" class="w-full bg-gray-100 dark:bg-gray-700 border border-gray-300 dark:border-gray-600 rounded-lg px-4 py-2 focus:ring-2 focus:ring-blue-500 outline-none" placeholder="sk-or-...">
                    <p class="text-xs text-gray-500 mt-1">Keys are stored locally in your browser.</p>
                </div>
                <div>
                    <label class="block text-sm font-medium mb-1">Model ID</label>
                    <input type="text" id="model-input" class="w-full bg-gray-100 dark:bg-gray-700 border border-gray-300 dark:border-gray-600 rounded-lg px-4 py-2 focus:ring-2 focus:ring-blue-500 outline-none" value="deepseek/deepseek-r1:free" placeholder="e.g. google/gemini-flash-1.5">
                    <p class="text-xs text-gray-500 mt-1">Use a vision-capable model (e.g., gpt-4o, gemini-flash) for image analysis.</p>
                </div>
                <div>
                    <label class="block text-sm font-medium mb-1">System Prompt</label>
                    <textarea id="system-prompt-input" rows="3" class="w-full bg-gray-100 dark:bg-gray-700 border border-gray-300 dark:border-gray-600 rounded-lg px-4 py-2 focus:ring-2 focus:ring-blue-500 outline-none" placeholder="You are a helpful AI..."></textarea>
                </div>
            </div>

            <div class="mt-6 flex justify-end">
                <button onclick="saveSettings()" class="bg-blue-600 hover:bg-blue-700 text-white px-6 py-2 rounded-lg font-medium transition-colors">Save</button>
            </div>
        </div>
    </div>

    <script>
        // --- CONSTANTS & STATE ---
        const API_URL = "https://openrouter.ai/api/v1/chat/completions";
        const STATE = {
            chats: [],
            currentChatId: null,
            apiKey: '',
            model: 'deepseek/deepseek-r1:free',
            systemPrompt: 'You are a helpful AI assistant.',
            theme: 'light',
            attachments: [] // Stores base64 images temporarily
        };

        // --- DOM ELEMENTS ---
        const els = {
            chatContainer: document.getElementById('chat-container'),
            userInput: document.getElementById('user-input'),
            sendBtn: document.getElementById('send-btn'),
            historyList: document.getElementById('chat-history-list'),
            welcomeScreen: document.getElementById('welcome-screen'),
            imagePreview: document.getElementById('image-preview-container'),
            loading: document.getElementById('loading')
        };

        // --- INITIALIZATION ---
        window.addEventListener('DOMContentLoaded', () => {
            loadState();
            renderHistory();
            applyTheme();
            
            // Auto-resize textarea
            els.userInput.addEventListener('input', function() {
                this.style.height = 'auto';
                this.style.height = (this.scrollHeight) + 'px';
                if(this.value === '') this.style.height = 'auto';
            });

            // Handle Enter key (Shift+Enter for new line)
            els.userInput.addEventListener('keydown', (e) => {
                if (e.key === 'Enter' && !e.shiftKey) {
                    e.preventDefault();
                    sendMessage();
                }
            });

            // Mark app as loaded
            setTimeout(() => document.body.classList.add('loaded'), 500);

            // If no chats, create one implicitly via UI state, but strictly create ID on first message
            if (STATE.chats.length > 0) {
                loadChat(STATE.chats[0].id);
            } else {
                createNewChat(false); // UI only
            }
        });

        // --- STATE MANAGEMENT ---
        function saveState() {
            localStorage.setItem('gemini_clone_data', JSON.stringify({
                chats: STATE.chats,
                apiKey: STATE.apiKey,
                model: STATE.model,
                systemPrompt: STATE.systemPrompt,
                theme: STATE.theme
            }));
        }

        function loadState() {
            const data = JSON.parse(localStorage.getItem('gemini_clone_data'));
            if (data) {
                STATE.chats = data.chats || [];
                STATE.apiKey = data.apiKey || '';
                STATE.model = data.model || 'deepseek/deepseek-r1:free';
                STATE.systemPrompt = data.systemPrompt || 'You are a helpful AI assistant.';
                STATE.theme = data.theme || 'light';
                
                // Populate Settings Inputs
                document.getElementById('api-key-input').value = STATE.apiKey;
                document.getElementById('model-input').value = STATE.model;
                document.getElementById('system-prompt-input').value = STATE.systemPrompt;
            }
        }

        // --- THEME HANDLING ---
        function toggleTheme() {
            STATE.theme = STATE.theme === 'light' ? 'dark' : 'light';
            saveState();
            applyTheme();
        }

        function applyTheme() {
            const html = document.documentElement;
            const moon = document.getElementById('theme-icon-moon');
            const sun = document.getElementById('theme-icon-sun');
            const text = document.getElementById('theme-text');

            if (STATE.theme === 'dark') {
                html.classList.add('dark');
                moon.classList.remove('hidden');
                sun.classList.add('hidden');
                text.textContent = 'Dark Mode';
            } else {
                html.classList.remove('dark');
                moon.classList.add('hidden');
                sun.classList.remove('hidden');
                text.textContent = 'Light Mode';
            }
        }

        // --- CHAT MANAGEMENT ---
        function createNewChat(save = true) {
            const newId = Date.now().toString();
            const newChat = {
                id: newId,
                title: 'New Chat',
                messages: []
            };
            
            if (save) {
                STATE.chats.unshift(newChat);
                saveState();
                renderHistory();
            }
            
            STATE.currentChatId = newId;
            els.chatContainer.innerHTML = '';
            els.welcomeScreen.style.display = 'flex';
            
            // Clear inputs
            els.userInput.value = '';
            STATE.attachments = [];
            renderImagePreview();
            
            // Close sidebar on mobile
            if (window.innerWidth < 768) {
                document.getElementById('sidebar').classList.add('-translate-x-full');
                document.getElementById('sidebar-overlay').classList.add('hidden');
            }
        }

        function loadChat(id) {
            STATE.currentChatId = id;
            const chat = STATE.chats.find(c => c.id === id);
            if (!chat) return;

            els.welcomeScreen.style.display = chat.messages.length ? 'none' : 'flex';
            els.chatContainer.innerHTML = '';
            
            // Render existing messages
            chat.messages.forEach(msg => appendMessageToUI(msg));
            
            // Highlight active chat in sidebar
            renderHistory();
            
            // Close sidebar on mobile
            if (window.innerWidth < 768) {
                document.getElementById('sidebar').classList.add('-translate-x-full');
                document.getElementById('sidebar-overlay').classList.add('hidden');
            }
        }

        function deleteChat(e, id) {
            e.stopPropagation();
            if (!confirm('Delete this chat?')) return;
            
            STATE.chats = STATE.chats.filter(c => c.id !== id);
            saveState();
            renderHistory();
            
            if (STATE.currentChatId === id) {
                createNewChat(STATE.chats.length === 0 ? false : true);
                if (STATE.chats.length > 0) loadChat(STATE.chats[0].id);
            }
        }

        // --- UI RENDERING ---
        function renderHistory() {
            els.historyList.innerHTML = STATE.chats.map(chat => `
                <div onclick="loadChat('${chat.id}')" class="group flex items-center justify-between p-3 rounded-lg cursor-pointer ${STATE.currentChatId === chat.id ? 'bg-gray-200 dark:bg-gray-700' : 'hover:bg-gray-200 dark:hover:bg-gray-800'}">
                    <div class="flex items-center gap-3 overflow-hidden">
                        <svg class="w-4 h-4 text-gray-500 shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8 10h.01M12 10h.01M16 10h.01M9 16H5a2 2 0 01-2-2V6a2 2 0 012-2h14a2 2 0 012 2v8a2 2 0 01-2 2h-5l-5 5v-5z"></path></svg>
                        <span class="text-sm truncate text-gray-700 dark:text-gray-200">${escapeHtml(chat.title)}</span>
                    </div>
                    <button onclick="deleteChat(event, '${chat.id}')" class="opacity-0 group-hover:opacity-100 p-1 text-gray-400 hover:text-red-500 transition-opacity">
                        <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 7l-.867 12.142A2 2 0 0116.138 21H7.862a2 2 0 01-1.995-1.858L5 7m5 4v6m4-6v6m1-10V4a1 1 0 00-1-1h-4a1 1 0 00-1 1v3M4 7h16"></path></svg>
                    </button>
                </div>
            `).join('');
        }

        function appendMessageToUI(msg, isStream = false) {
            if (els.welcomeScreen.style.display !== 'none') els.welcomeScreen.style.display = 'none';

            let msgDiv = document.getElementById(msg.id);
            
            // If message doesn't exist, create structure
            if (!msgDiv) {
                const isUser = msg.role === 'user';
                const wrapper = document.createElement('div');
                wrapper.className = `flex w-full ${isUser ? 'justify-end' : 'justify-start'} animate-fade-in`;
                
                msgDiv = document.createElement('div');
                msgDiv.id = msg.id;
                msgDiv.className = `max-w-[85%] md:max-w-[75%] rounded-2xl px-5 py-3 shadow-sm ${
                    isUser 
                    ? 'bg-gray-100 dark:bg-gray-700 text-gray-900 dark:text-white rounded-tr-sm' 
                    : 'bg-transparent text-gray-900 dark:text-gray-100 w-full'
                }`;
                
                wrapper.appendChild(msgDiv);
                els.chatContainer.appendChild(wrapper);
            }

            // Content Parsing
            let contentHtml = '';
            
            // Check for images
            if (msg.images && msg.images.length > 0) {
                contentHtml += `<div class="flex gap-2 mb-2 flex-wrap">`;
                msg.images.forEach(img => {
                    contentHtml += `<img src="${img}" class="h-32 rounded-lg border border-gray-300 dark:border-gray-600 object-cover">`;
                });
                contentHtml += `</div>`;
            }

            // Render Markdown
            if (msg.role === 'assistant') {
                // If it's a stream and mostly empty, show blinker
                if (!msg.content && isStream) {
                    contentHtml += '<span class="cursor-blink">|</span>';
                } else {
                    // Custom renderer for images/videos in markdown
                    const cleanContent = msg.content || '';
                    contentHtml += marked.parse(cleanContent);
                }
            } else {
                contentHtml += `<div class="whitespace-pre-wrap">${escapeHtml(msg.content)}</div>`;
            }

            msgDiv.innerHTML = `<div class="prose dark:prose-invert max-w-none text-sm md:text-base leading-relaxed break-words">${contentHtml}</div>`;
            
            // Syntax Highlight
            msgDiv.querySelectorAll('pre code').forEach((block) => {
                hljs.highlightElement(block);
            });

            // Scroll to bottom
            els.chatContainer.scrollTop = els.chatContainer.scrollHeight;
        }

        // --- FILE HANDLING ---
        function handleFileSelect(event) {
            const files = event.target.files;
            if (!files.length) return;

            Array.from(files).forEach(file => {
                const reader = new FileReader();
                reader.onload = (e) => {
                    STATE.attachments.push(e.target.result);
                    renderImagePreview();
                };
                reader.readAsDataURL(file);
            });
            event.target.value = ''; // Reset
        }

        function renderImagePreview() {
            if (STATE.attachments.length > 0) {
                els.imagePreview.classList.remove('hidden');
                els.imagePreview.innerHTML = STATE.attachments.map((src, idx) => `
                    <div class="relative shrink-0 group">
                        <img src="${src}" class="h-16 w-16 object-cover rounded-lg border border-gray-300 dark:border-gray-600">
                        <button onclick="removeAttachment(${idx})" class="absolute -top-1 -right-1 bg-red-500 text-white rounded-full p-0.5 opacity-0 group-hover:opacity-100 transition-opacity">
                            <svg class="w-3 h-3" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"></path></svg>
                        </button>
                    </div>
                `).join('');
            } else {
                els.imagePreview.classList.add('hidden');
            }
        }

        function removeAttachment(index) {
            STATE.attachments.splice(index, 1);
            renderImagePreview();
        }

        // --- MESSAGING LOGIC ---
        async function sendMessage() {
            const text = els.userInput.value.trim();
            const images = [...STATE.attachments];
            
            if (!text && images.length === 0) return;
            if (!STATE.apiKey) {
                alert('Please set your OpenRouter API Key in Settings first.');
                openModal('settings-modal');
                return;
            }

            // UI Updates
            els.userInput.value = '';
            els.userInput.style.height = 'auto';
            STATE.attachments = [];
            renderImagePreview();
            els.sendBtn.disabled = true;

            // Ensure chat exists in State
            let chat = STATE.chats.find(c => c.id === STATE.currentChatId);
            if (!chat) {
                createNewChat(true); // Force create and save
                chat = STATE.chats[0];
                chat.title = text.slice(0, 30) || 'New Chat';
            }

            // Create User Message Object
            const userMsg = {
                id: Date.now().toString(),
                role: 'user',
                content: text,
                images: images
            };
            
            chat.messages.push(userMsg);
            appendMessageToUI(userMsg);
            saveState();

            // Prepare API Payload
            const messagesPayload = [
                { role: "system", content: STATE.systemPrompt },
                ...chat.messages.map(m => {
                    // Format for Vision models if images exist
                    if (m.images && m.images.length > 0) {
                        return {
                            role: m.role,
                            content: [
                                { type: "text", text: m.content },
                                ...m.images.map(img => ({ type: "image_url", image_url: { url: img } }))
                            ]
                        };
                    }
                    return { role: m.role, content: m.content };
                })
            ];

            // AI Placeholder
            const aiMsgId = (Date.now() + 1).toString();
            const aiMsg = { id: aiMsgId, role: 'assistant', content: '' };
            appendMessageToUI(aiMsg, true); // Show blinking cursor

            try {
                const response = await fetch(API_URL, {
                    method: 'POST',
                    headers: {
                        'Authorization': `Bearer ${STATE.apiKey}`,
                        'Content-Type': 'application/json',
                        'HTTP-Referer': window.location.href,
                        'X-Title': 'Gemini Clone'
                    },
                    body: JSON.stringify({
                        model: STATE.model,
                        messages: messagesPayload,
                        stream: true
                    })
                });

                if (!response.ok) throw new Error(`API Error: ${response.statusText}`);

                const reader = response.body.getReader();
                const decoder = new TextDecoder();
                let fullContent = '';

                while (true) {
                    const { done, value } = await reader.read();
                    if (done) break;

                    const chunk = decoder.decode(value);
                    const lines = chunk.split('\n');
                    
                    for (const line of lines) {
                        if (line.startsWith('data: ')) {
                            const dataStr = line.slice(6);
                            if (dataStr === '[DONE]') break;
                            try {
                                const data = JSON.parse(dataStr);
                                const token = data.choices[0]?.delta?.content || '';
                                fullContent += token;
                                aiMsg.content = fullContent;
                                
                                // Real-time update
                                appendMessageToUI(aiMsg, true);
                            } catch (e) { console.warn('Parse error', e); }
                        }
                    }
                }

                // Final save
                chat.messages.push(aiMsg);
                saveState();
                renderHistory(); // Update snippets
                appendMessageToUI(aiMsg, false); // Remove blinker

            } catch (error) {
                aiMsg.content = `**Error:** ${error.message}`;
                appendMessageToUI(aiMsg, false);
            } finally {
                els.sendBtn.disabled = false;
            }
        }

        // --- UTILS ---
        function toggleSidebar() {
            const sb = document.getElementById('sidebar');
            const overlay = document.getElementById('sidebar-overlay');
            if (sb.classList.contains('-translate-x-full')) {
                sb.classList.remove('-translate-x-full');
                overlay.classList.remove('hidden');
            } else {
                sb.classList.add('-translate-x-full');
                overlay.classList.add('hidden');
            }
        }

        function openModal(id) {
            document.getElementById(id).classList.remove('hidden');
        }

        function closeModal(id) {
            document.getElementById(id).classList.add('hidden');
        }

        function saveSettings() {
            STATE.apiKey = document.getElementById('api-key-input').value.trim();
            STATE.model = document.getElementById('model-input').value.trim();
            STATE.systemPrompt = document.getElementById('system-prompt-input').value.trim();
            saveState();
            closeModal('settings-modal');
            alert('Settings Saved');
        }

        function escapeHtml(text) {
            if (!text) return '';
            return text
                .replace(/&/g, "&amp;")
                .replace(/</g, "&lt;")
                .replace(/>/g, "&gt;")
                .replace(/"/g, "&quot;")
                .replace(/'/g, "&#039;");
        }
    </script>
</body>
</html>
