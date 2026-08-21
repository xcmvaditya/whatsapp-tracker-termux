# 📱 WhatsApp Tracker - Termux

⚡ Developed by Aditya ⚡

A colorful terminal-based WhatsApp linked-device tool for Termux — link your WhatsApp and view live messages (Chat View) right in your terminal.

---

## 📦 Setup (Pehli Baar)

Termux khol kar ye commands ek-ek karke chalao:

### 1. Termux update karo
```bash
pkg update -y && pkg upgrade -y
```

### 2. Zaroori packages install karo
```bash
pkg install git python python-pip file unzip -y
```

### 2a. Image/Pillow build dependencies (zaroori — warna neonize install fail hoga)
```bash
pkg install libjpeg-turbo libwebp libpng freetype clang -y
```

### 3. Storage permission do (Downloads access ke liye, agar chahiye)
```bash
termux-setup-storage
```

### 4. Repository clone karo
```bash
cd ~
git clone https://github.com/xcmvaditya/whatsapp-tracker-termux.git
```

### 5. Folder ke andar jao
```bash
cd whatsapp-tracker-termux
cd whatsapp_tracker
```

### 6. Files check karo
```bash
ls
```
Ye dikhna chahiye: `whatsapp_tracker.py`, `setup_termux.sh`, `README.txt`

### 7. Auto-setup script chalao (dependencies install karega)
```bash
bash setup_termux.sh
```

> Agar setup script ke dauraan **"neonize" ya "Pillow" build error** aaye (jaise `jpeg header not found`), to manually ye chalao aur phir setup script dubara run karo:
> ```bash
> pkg install libjpeg-turbo libwebp libpng freetype clang -y
> pip install --upgrade pip
> pip install neonize --break-system-packages
> ```

---

## ▶️ Tool Run Karna

```bash
python whatsapp_tracker.py
```

Chalane ke baad ek colorful **MAIN MENU** khulega:

```
[1] 🔗  Add Device  (Link WhatsApp)
[2] 💬  Chat View   (Live Tracker)
[3] 🚪  Exit
```

---

## 🔗 [1] Add Device — WhatsApp Link Karna

1. Menu mein `1` daalo aur Enter dabao
2. Apna WhatsApp number daalo (bina `+` ke, jaise: `917086852797`)
3. Terminal mein ek **pairing code** milega
4. Apne phone mein WhatsApp kholo
5. **Settings > Linked Devices > Link a Device**
6. **"Link with phone number"** option dabao
7. Wahi code daalo jo terminal mein dikha
8. ✅ Done — device link ho jayega

*(Agar pehle se linked ho, to bas Enter dabao — number nahi daalna padega)*

---

## 💬 [2] Chat View — Live Messages Dekhna

Device link hone ke baad menu se `2` daalo. Messages terminal mein live aane lagenge:

```
──────────────────────────────────────
📥 AAYA (RECEIVED)   10:42:31  #1
👤 Naam    : Rahul Bhai
📞 Number  : +917012345678
💬 Chat    : Private chat
📝 Message : Kal milte hain yaar
──────────────────────────────────────
```

Wapas menu par jaane ke liye `Ctrl+C` dabao.

---

## 🚪 [3] Exit

Tool ko safely band karta hai.

---

## ℹ️ Notes

- Session save hoti hai (`wa_session.db` file) — dubara code nahi maangega
- Media messages `[IMAGE]`, `[VIDEO]`, `[AUDIO]` etc. ke tag ke saath dikhenge
- Agar `neonize` install error de (jaise `RequiredDependencyException` ya `jpeg header not found`), to ye chalao:
  ```bash
  pkg install libjpeg-turbo libwebp libpng freetype clang -y
  pip install --upgrade pip
  pip install neonize --break-system-packages
  ```
- Agar phir bhi `No module named 'neonize'` error aaye tool chalane par, matlab install poora nahi hua tha — upar wale 3 commands dubara chalao, phir `python whatsapp_tracker.py` try karo

---

## 🔁 Dubara Chalane Ke Liye (Agli Baar)

Termux band karke phir se khole ho to sirf ye chalao:

```bash
cd ~/whatsapp-tracker-termux/whatsapp_tracker
python whatsapp_tracker.py
```

Wapas menu par jaane ke liye `Ctrl+C` dabao.

---

## 🚪 [3] Exit

Tool ko safely band karta hai.

---

## ℹ️ Notes

- Session save hoti hai (`wa_session.db` file) — dubara code nahi maangega
- Media messages `[IMAGE]`, `[VIDEO]`, `[AUDIO]` etc. ke tag ke saath dikhenge
- Agar `neonize` install error de, to manually try karo:
  ```bash
  pip install neonize --break-system-packages
  ```

---

## 🔁 Dubara Chalane Ke Liye (Agli Baar)

Termux band karke phir se khole ho to sirf ye chalao:

```bash
cd ~/whatsapp-tracker-termux/whatsapp_tracker
python whatsapp_tracker.py
```
