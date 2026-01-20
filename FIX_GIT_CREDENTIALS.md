# 🔐 Git Credentials Muammosini Hal Qilish

## Muammo
```
remote: Permission to Yuxanno/universalbozor.uz.git denied to Kamolov-Namoz.
fatal: unable to access 'https://github.com/Yuxanno/universalbozor.uz.git/': The requested URL returned error: 403
```

Bu muammo eski GitHub credentials saqlanib qolganligi sababli yuzaga keladi.

---

## ✅ Yechim 1: Windows Credential Manager (Eng Oson)

### Qadam 1: Credential Manager Ochish
1. Windows Search'da yozing: **Credential Manager**
2. Yoki: Control Panel → User Accounts → Credential Manager
3. **Windows Credentials** bo'limini tanlang

### Qadam 2: GitHub Credentials O'chirish
1. Qidiruv qutisida: **git** yoki **github** yozing
2. Topilgan barcha GitHub credentials'ni toping:
   - `git:https://github.com`
   - `github.com`
3. Har birini ochib **Remove** tugmasini bosing

### Qadam 3: Qayta Push Qilish
```bash
git push -u origin main
```

GitHub username va password so'raydi:
- **Username:** Yuxanno
- **Password:** Personal Access Token (parol emas!)

---

## ✅ Yechim 2: Personal Access Token Yaratish

### Qadam 1: GitHub'da Token Yaratish
1. GitHub.com'ga kiring
2. Settings → Developer settings → Personal access tokens → Tokens (classic)
3. **Generate new token (classic)** tugmasini bosing
4. Token nomi: `universalbozor-deploy`
5. Expiration: 90 days (yoki No expiration)
6. Permissions: **repo** (full control) ni belgilang
7. **Generate token** tugmasini bosing
8. **Token'ni copy qiling** (faqat bir marta ko'rinadi!)

### Qadam 2: Token bilan Push
```bash
git push -u origin main
```

Credentials so'raganda:
- **Username:** Yuxanno
- **Password:** [Token'ni paste qiling]

---

## ✅ Yechim 3: Git Credential Helper Reset

```bash
# Credential helper'ni o'chirish
git config --global --unset credential.helper

# Yoki yangi helper o'rnatish
git config --global credential.helper wincred

# Push qilish
git push -u origin main
```

---

## ✅ Yechim 4: SSH Key (Eng Xavfsiz)

### Qadam 1: SSH Key Yaratish
```bash
# Git Bash yoki PowerShell'da
ssh-keygen -t ed25519 -C "your_email@example.com"

# Enter tugmasini 3 marta bosing (default settings)
```

### Qadam 2: Public Key'ni Ko'rish
```bash
cat ~/.ssh/id_ed25519.pub
```

### Qadam 3: GitHub'ga Qo'shish
1. GitHub.com → Settings → SSH and GPG keys
2. **New SSH key** tugmasini bosing
3. Title: `My Computer`
4. Key: Public key'ni paste qiling
5. **Add SSH key** tugmasini bosing

### Qadam 4: Remote URL'ni O'zgartirish
```bash
git remote set-url origin git@github.com:Yuxanno/universalbozor.uz.git
```

### Qadam 5: Push
```bash
git push -u origin main
```

---

## 🔍 Tekshirish

### Git Config Tekshirish
```bash
git config --global user.name
git config --global user.email
git config --global credential.helper
```

### Remote URL Tekshirish
```bash
git remote -v
```

### Credentials Test
```bash
git ls-remote origin
```

---

## 📝 Tavsiya

**Production uchun:** SSH key ishlatish (Yechim 4)
**Tez test uchun:** Personal Access Token (Yechim 2)
**Oddiy:** Credential Manager (Yechim 1)

---

## 🆘 Agar Hali Ham Ishlamasa

### Variant A: Force Push (Ehtiyot!)
```bash
git push -u origin main --force
```

### Variant B: Repository'ni Qayta Clone
```bash
# Backup
cd ..
cp -r universalbozor universalbozor-backup

# Clone
git clone https://github.com/Yuxanno/universalbozor.uz.git universalbozor-new
cd universalbozor-new

# Fayllarni copy
cp -r ../universalbozor/* .

# Push
git add .
git commit -m "Initial commit"
git push origin main
```

---

## ✅ Muvaffaqiyatli Push Belgisi

```
Enumerating objects: 103, done.
Counting objects: 100% (103/103), done.
Delta compression using up to 8 threads
Compressing objects: 100% (95/95), done.
Writing objects: 100% (103/103), 1.23 MiB | 2.45 MiB/s, done.
Total 103 (delta 12), reused 0 (delta 0)
To https://github.com/Yuxanno/universalbozor.uz.git
 * [new branch]      main -> main
Branch 'main' set up to track remote branch 'main' from 'origin'.
```

---

**Qaysi yechimni tanladingiz?** 😊
