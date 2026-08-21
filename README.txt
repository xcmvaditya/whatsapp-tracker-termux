╔══════════════════════════════════════════════════╗
║       📱 WhatsApp Tracker - Termux Tool          ║
║          ⚡ Developed by Aditya ⚡               ║
╚══════════════════════════════════════════════════╝

📦 FIRST TIME SETUP (Pehli baar)
──────────────────────────────────
Termux mein ye commands chalao:

  bash setup_termux.sh

Ya manually:
  pkg install python python-pip -y
  pip install neonize

──────────────────────────────────
▶  TOOL CHALANA
──────────────────────────────────
  python whatsapp_tracker.py

Chalane ke baad ek colorful MAIN MENU khulega:

  [1] 🔗  Add Device  (Link WhatsApp)
  [2] 💬  Chat View   (Live Tracker)
  [3] 🚪  Exit

──────────────────────────────────
📱 [1] ADD DEVICE - WHATSAPP LINK KARNA (Pehli baar)
──────────────────────────────────
1. Menu se "1" daalo
2. Apna WhatsApp number daalo (jaise: 917086852797)
3. Pairing code milega
4. WhatsApp app kholo apne phone mein
5. Settings > Linked Devices > Link a Device
6. "Link with phone number" dabao aur code daalo
7. ✅ Done! Device link ho jayega

──────────────────────────────────
💬 [2] CHAT VIEW - LIVE MESSAGES DEKHNA
──────────────────────────────────
Ek baar device link ho jaaye, menu se "2" daalo.
Messages terminal mein live aane lagenge:

──────────────────────────────────────────────────
📥 AAYA (RECEIVED)   10:42:31  #1
👤 Naam    : Rahul Bhai
📞 Number  : +917012345678
💬 Chat    : Private chat
📝 Message : Kal milte hain yaar
──────────────────────────────────────────────────
📤 BHEJA (SENT)   10:43:05  #2
👤 Naam    : Aap (You)
📞 Number  : +917086852797
💬 Chat    : Group: Family Group
📝 Message : Ok bhai!

──────────────────────────────────
🚪 [3] EXIT
──────────────────────────────────
Tool ko safely band karta hai.

──────────────────────────────────
ℹ️  NOTES
──────────────────────────────────
- Session save hoti hai (wa_session.db file)
- Ek baar link karo, dubara code nahi maangega
- Chat View mein Ctrl+C dabakar wapas MENU par aa sakte ho
- Media messages mein [IMAGE], [VIDEO] etc dikhega

╚══════════════════════════════════════════════════╝
