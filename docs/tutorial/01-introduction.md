{
  "name": "elite-chat-server",
  "version": "1.0.0",
  "description": "سيرفر شات النخبة الكتابي والصوتي",
  "main": "server.js",
  "scripts": {
    "start": "node server.js"
  },
  "dependencies": {
    "express": "^4.18.2",
    "socket.io": "^4.7.4"
  }
}

const socket = io();

// عند تسجيل الدخول
function enterChat() {
    const nameInput = document.getElementById('username-input').value.trim();
    const rankSelect = document.getElementById('rank-select').value;
    if (!nameInput) return alert('يرجى كتابة اسمك أولاً!');

    currentUser.name = nameInput;
    currentUser.rank = rankSelect;
    document.getElementById('login-screen').style.display = 'none';

    socket.emit('join_chat', { name: currentUser.name, rank: currentUser.rank, room: 'الغرفة العامة' });
}

// استقبال الرسائل من السيرفر وعرضها
socket.on('receive_message', (data) => {
    const isOwn = data.senderId === socket.id;
    appendMessage(data.sender, data.rank, data.content, data.color, isOwn, data.isImage);
});

// استقبال تحديث المايكات الأربعة
socket.on('update_mics', (serverMics) => {
    micSlots = serverMics.map(m => m ? { user: m.name, muted: m.muted } : { user: null, muted: false });
    renderMicSlots();
});

// استقبال الهدايا المتحركة من الأعضاء
socket.on('receive_gift', (data) => {
    showFlyingGiftAnimation(data.sender, data.emoji, data.giftName, data.recipient);
});

// استقبال رسائل النظام
socket.on('system_message', (text) => {
    addSystemMessage(text);
});
npm install
npm start
