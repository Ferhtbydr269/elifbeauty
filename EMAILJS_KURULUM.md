# 🚀 EmailJS Kurulum Rehberi - 5 Dakika!

## ✅ HIZLI KURULUM

### 1️⃣ EmailJS Hesabı Oluştur (2 dakika)

**Adımlar:**
1. 🌐 Git: https://www.emailjs.com/
2. 🔘 "Sign Up Free" bas
3. ✉️ Email ile kayıt ol
4. ✅ Email'ini doğrula (gelen kutunu kontrol et)

---

### 2️⃣ Email Servisini Bağla (1 dakika)

**Adımlar:**
1. 🏠 Dashboard'a gir: https://dashboard.emailjs.com/
2. 📧 Sol menüden **"Email Services"** tıkla
3. ➕ **"Add New Service"** butonuna bas
4. 📮 **Gmail** seç (veya Outlook/Yahoo)
5. 🔗 **"Connect Account"** tıkla
6. ✅ Gmail hesabınla giriş yap ve izin ver
7. 📝 **Service ID'yi kopyala** (örnek: `service_abc123`)

```
📋 Service ID: ___________________ (buraya yaz)
```

---

### 3️⃣ Email Template Oluştur (1 dakika)

**Adımlar:**
1. 📝 Sol menüden **"Email Templates"** tıkla
2. ➕ **"Create New Template"** butonuna bas
3. ✏️ Aşağıdaki bilgileri gir:

**Template Name:**
```
Randevu Formu - Elif Akil Beauty
```

**Subject (Konu):**
```
🌸 Yeni Randevu Talebi - {{from_name}}
```

**Content (İçerik):**
```
Merhaba,

Elif Akil Beauty web sitesinden yeni bir randevu talebi aldınız! 🎉

━━━━━━━━━━━━━━━━━━━━━━
📋 MÜŞTERİ BİLGİLERİ
━━━━━━━━━━━━━━━━━━━━━━

👤 İsim:     {{from_name}}
📞 Telefon:  {{phone}}
📧 Email:    {{from_email}}

💬 Mesaj:
{{message}}

━━━━━━━━━━━━━━━━━━━━━━

⏰ Gönderim Tarihi: {{send_date}}

🌸 Elif Akil Beauty - Orhangazi, Bursa
📞 0552 944 92 75
🌐 Web Sitesi Formu
```

**From Email:**
```
{{from_email}}
```

**From Name:**
```
{{from_name}}
```

**Reply To:**
```
{{from_email}}
```

4. 💾 **"Save"** butonuna bas
5. 📝 **Template ID'yi kopyala** (örnek: `template_xyz789`)

```
📋 Template ID: ___________________ (buraya yaz)
```

---

### 4️⃣ Public Key Al (30 saniye)

**Adımlar:**
1. 👤 Sol menüden **"Account"** tıkla
2. 🔑 **"API Keys"** bölümüne git
3. 📝 **"Public Key"** değerini kopyala

```
📋 Public Key: ___________________ (buraya yaz)
```

---

### 5️⃣ Kodlara Yapıştır (1 dakika)

#### A) index.html

**Dosya:** `index.html`  
**Satır:** ~30 (head bölümünde)

**Bul:**
```javascript
emailjs.init("BURAYA_PUBLIC_KEY_YAPISTIR");
```

**Değiştir:**
```javascript
emailjs.init("SENIN_PUBLIC_KEY");  // ← Yukarıda yazdığın Public Key'i buraya yapıştır
```

#### B) js/main.js

**Dosya:** `js/main.js`  
**Satır:** ~341

**Bul:**
```javascript
emailjs.send(
    'BURAYA_SERVICE_ID',      // ⚠️ EmailJS Service ID buraya
    'BURAYA_TEMPLATE_ID',     // ⚠️ EmailJS Template ID buraya
    templateParams
)
```

**Değiştir:**
```javascript
emailjs.send(
    'SENIN_SERVICE_ID',      // ← Yukarıda yazdığın Service ID
    'SENIN_TEMPLATE_ID',     // ← Yukarıda yazdığın Template ID
    templateParams
)
```

---

## 🧪 TEST ET (30 saniye)

1. **Web sitesini aç**
2. **Scroll down to Contact Form**
3. **Formu doldur:**
   - İsim: Test Kullanıcı
   - Telefon: 05551234567
   - Email: test@test.com
   - Mesaj: Bu bir test mesajıdır
4. **"Gönder" butonuna bas**
5. **"📤 Gönderiliyor..." yazısını gör**
6. **✅ Başarı mesajını bekle**
7. **Mail kutunu kontrol et** (1-2 dakika)

---

## ✅ KONTROL LİSTESİ

- [ ] EmailJS hesabı oluşturdum
- [ ] Gmail hesabımı bağladım
- [ ] Service ID kopyaladım
- [ ] Template oluşturdum
- [ ] Template ID kopyaladım
- [ ] Public Key kopyaladım
- [ ] index.html'de Public Key güncelledim
- [ ] js/main.js'de Service ID güncelledim
- [ ] js/main.js'de Template ID güncelledim
- [ ] Test yaptım
- [ ] Mail kutuma düştü ✅

---

## 🎯 ÖZET - 3 DEĞER

Kodlarda değiştirilmesi gerekenler:

```javascript
// 1. index.html (satır ~30)
emailjs.init("YOUR_PUBLIC_KEY");

// 2. js/main.js (satır ~341)
emailjs.send(
    'YOUR_SERVICE_ID',    // ← Değiştir
    'YOUR_TEMPLATE_ID',   // ← Değiştir
    templateParams
)
```

---

## 🚨 SIK SORULAN SORULAR

### ❓ Public Key nerede?
**Cevap:** EmailJS Dashboard → Account → API Keys → Public Key

### ❓ Service ID nerede?
**Cevap:** EmailJS Dashboard → Email Services → (Servisin yanındaki ID)

### ❓ Template ID nerede?
**Cevap:** EmailJS Dashboard → Email Templates → (Template'in yanındaki ID)

### ❓ Mail gelmiyor?
**Cevap:** 
1. Spam klasörünü kontrol et
2. EmailJS dashboard'da "Status" kontrol et
3. Console'da (F12) hata var mı bak
4. Template parametrelerinin doğru olduğundan emin ol

### ❓ "User ID required" hatası?
**Cevap:** Public Key'i doğru yapıştırmadınız. Tırnak içinde olmalı.

### ❓ Limit ne kadar?
**Cevap:** Ücretsiz plan: 200 email/ay (Elif Akil Beauty için yeterli)

---

## 🎉 TAMAMLANDI!

Artık:
- ✅ Form mesajları mailinize düşüyor
- ✅ WhatsApp entegrasyonu da korundu
- ✅ Hem mail, hem WhatsApp seçeneği var
- ✅ Profesyonel görünüm

**Tebrikler! 🎊**

---

## 📞 DESTEK

**EmailJS:**
- 📖 Dokümantasyon: https://www.emailjs.com/docs/
- 💬 Destek: https://www.emailjs.com/support/

**Web Sitesi Geliştirici:**
- 👨‍💻 Ferhat Baydır

---

**Son Güncelleme:** 21 Aralık 2025  
**Proje:** Elif Akil Beauty Web Sitesi 🌸

