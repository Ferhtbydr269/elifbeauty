# 📧 Email Entegrasyonu - Elif Akil Beauty

**Tarih:** 21 Aralık 2025  
**Yöntem:** EmailJS (Ücretsiz, Backend Gerektirmez)

---

## 🎯 HEDEF

İletişim formundan gelen mesajların **mail kutunuza** düşmesini sağlamak.

---

## ✨ YÖNTEM 1: EmailJS (ÖNERİLEN)

### Neden EmailJS?
- ✅ **Backend gerektirmez** - Sadece JavaScript
- ✅ **Ücretsiz** - Ayda 200 email
- ✅ **Kolay kurulum** - 5 dakika
- ✅ **Güvenli** - HTTPS üzerinden
- ✅ **Her mail servisi** - Gmail, Outlook, vs.

---

## 📋 ADIM ADIM KURULUM

### ADIM 1: EmailJS Hesabı Oluştur

1. **Web sitesine git:** https://www.emailjs.com/
2. **"Sign Up Free" butonuna bas**
3. **Email ile kayıt ol** (veya Google ile)
4. **Email'ini doğrula** (gelen maile tıkla)
5. ✅ Hesap hazır!

---

### ADIM 2: Email Servisini Bağla

1. **Dashboard'a gir:** https://dashboard.emailjs.com/
2. **Sol menüden "Email Services" tıkla**
3. **"Add New Service" butonuna bas**
4. **Mail sağlayıcını seç:**
   - Gmail (önerilen)
   - Outlook
   - Yahoo
   - Diğer
5. **Hesabını bağla:**
   - "Connect Account" butonuna tıkla
   - Gmail hesabınla giriş yap
   - İzin ver
6. **Service ID'yi kopyala** (örnek: `service_abc123`)
7. ✅ Mail servisi hazır!

**ÖNEMLĠ:** Service ID'yi bir yere not et!

---

### ADIM 3: Email Template Oluştur

1. **Sol menüden "Email Templates" tıkla**
2. **"Create New Template" butonuna bas**
3. **Template'i düzenle:**

**Subject (Konu):**
```
Yeni Randevu Talebi - {{from_name}}
```

**Content (İçerik):**
```
Yeni bir randevu talebi alındı!

İsim: {{from_name}}
Telefon: {{phone}}
Email: {{from_email}}

Mesaj:
{{message}}

---
Bu mesaj Elif Akil Beauty web sitesinden gönderildi.
Gönderim Tarihi: {{send_date}}
```

4. **"Save" butonuna bas**
5. **Template ID'yi kopyala** (örnek: `template_xyz789`)
6. ✅ Template hazır!

**ÖNEMLĠ:** Template ID'yi bir yere not et!

---

### ADIM 4: Public Key Al

1. **Sol menüden "Account" tıkla**
2. **"API Keys" bölümüne git**
3. **"Public Key" değerini kopyala** (örnek: `abc123XYZ`)
4. ✅ Public Key hazır!

**ÖNEMLĠ:** Public Key'i bir yere not et!

---

### ADIM 5: Kodları Güncelle

Şimdi 3 değeri web sitene ekleyeceğiz:
```javascript
SERVICE_ID:   service_abc123      // Adım 2'den
TEMPLATE_ID:  template_xyz789     // Adım 3'den
PUBLIC_KEY:   abc123XYZ           // Adım 4'den
```

**index.html** dosyasında bu 3 değeri değiştir (detaylar aşağıda).

---

## 🔧 KOD DEĞİŞİKLİKLERİ

### 1. index.html - EmailJS Script Ekle

**`</head>` etiketinden ÖNCE ekle:**

```html
<!-- EmailJS Library -->
<script type="text/javascript" src="https://cdn.jsdelivr.net/npm/@emailjs/browser@4/dist/email.min.js"></script>
<script type="text/javascript">
    (function(){
        emailjs.init("BURAYA_PUBLIC_KEY"); // ← Public Key'ini buraya yapıştır
    })();
</script>
```

---

### 2. js/main.js - Form Handler Güncelle

**Eski kodu bul (satır 313-335):**
```javascript
contactForm.addEventListener('submit', (e) => {
    e.preventDefault();
    
    const formData = new FormData(contactForm);
    const name = contactForm.querySelector('input[type="text"]').value;
    const phone = contactForm.querySelector('input[type="tel"]').value;
    const message = contactForm.querySelector('textarea').value;
    
    // Create WhatsApp message
    const whatsappMessage = `Merhaba! Ben ${name}. Randevu almak istiyorum.%0A%0ATelefon: ${phone}%0AMesaj: ${message}`;
    const whatsappURL = `https://wa.me/905529449275?text=${whatsappMessage}`;
    
    // Open WhatsApp
    window.open(whatsappURL, '_blank');
    
    // Reset form
    contactForm.reset();
    
    // Show success message
    alert('Mesajınız WhatsApp üzerinden gönderilecektir.');
});
```

**YENİ kod ile değiştir:**
```javascript
contactForm.addEventListener('submit', (e) => {
    e.preventDefault();
    
    // Form verilerini al
    const name = contactForm.querySelector('input[type="text"]').value;
    const phone = contactForm.querySelector('input[type="tel"]').value;
    const email = contactForm.querySelector('input[type="email"]')?.value || 'Belirtilmemiş';
    const message = contactForm.querySelector('textarea').value;
    
    // Gönder butonunu disable et
    const submitBtn = contactForm.querySelector('.submit-btn');
    const originalText = submitBtn.textContent;
    submitBtn.textContent = 'Gönderiliyor...';
    submitBtn.disabled = true;
    
    // EmailJS template parametreleri
    const templateParams = {
        from_name: name,
        phone: phone,
        from_email: email,
        message: message,
        send_date: new Date().toLocaleString('tr-TR')
    };
    
    // EmailJS ile mail gönder
    emailjs.send(
        'BURAYA_SERVICE_ID',      // ← Service ID buraya
        'BURAYA_TEMPLATE_ID',     // ← Template ID buraya
        templateParams
    )
    .then((response) => {
        // Başarılı
        console.log('✅ Mail gönderildi!', response.status, response.text);
        
        // WhatsApp'a da yönlendir (opsiyonel)
        const whatsappMessage = `Merhaba! Ben ${name}. Randevu almak istiyorum.%0A%0ATelefon: ${phone}%0AMesaj: ${message}`;
        const whatsappURL = `https://wa.me/905529449275?text=${whatsappMessage}`;
        
        // Başarı mesajı
        alert('✅ Mesajınız başarıyla gönderildi! En kısa sürede size dönüş yapacağız.');
        
        // WhatsApp'ı da aç (isteğe bağlı)
        const openWhatsApp = confirm('WhatsApp üzerinden de iletişime geçmek ister misiniz?');
        if (openWhatsApp) {
            window.open(whatsappURL, '_blank');
        }
        
        // Formu temizle
        contactForm.reset();
        
    }, (error) => {
        // Hata
        console.error('❌ Mail gönderilemedi:', error);
        alert('❌ Mesaj gönderilemedi. Lütfen tekrar deneyin veya telefon ile iletişime geçin: 0552 944 92 75');
    })
    .finally(() => {
        // Butonu tekrar aktif et
        submitBtn.textContent = originalText;
        submitBtn.disabled = false;
    });
});
```

---

## 📝 FORM HTML'İNİ GÜNCELLE (Opsiyonel)

Email adresi almak isterseniz, **index.html**'de form kısmına email inputu ekleyin:

**Mevcut form (satır 459-463):**
```html
<form class="contact-form" id="contactForm">
    <input type="text" placeholder="Adınız Soyadınız" required>
    <input type="tel" placeholder="Telefon Numaranız" required>
    <textarea placeholder="Mesajınız" rows="4" required></textarea>
    <button type="submit" class="submit-btn">Gönder</button>
</form>
```

**Email alanı eklenmiş form:**
```html
<form class="contact-form" id="contactForm">
    <input type="text" name="from_name" placeholder="Adınız Soyadınız" required>
    <input type="tel" name="phone" placeholder="Telefon Numaranız" required>
    <input type="email" name="from_email" placeholder="Email Adresiniz (opsiyonel)">
    <textarea name="message" placeholder="Mesajınız" rows="4" required></textarea>
    <button type="submit" class="submit-btn">Gönder</button>
</form>
```

---

## ✅ TEST ETME

1. **Web sitesini aç**
2. **İletişim formunu doldur:**
   - İsim: Test Kullanıcı
   - Telefon: 05551234567
   - Email: test@test.com (opsiyonel)
   - Mesaj: Bu bir test mesajıdır
3. **"Gönder" butonuna bas**
4. **"Gönderiliyor..." yazısı görünecek**
5. **Başarı mesajı gelecek**
6. **Mail kutunu kontrol et** - 1-2 dakika içinde mail gelecek!

---

## 🚨 SORUN GİDERME

### "User ID is required" hatası
- Public Key'i doğru yapıştırdığınızdan emin olun
- Tırnak işaretleri içinde olmalı

### Mail gelmiyor
- Spam klasörünü kontrol edin
- EmailJS dashboard'da "Email Services" bölümünde mail adresinizi doğrulayın
- Template ID ve Service ID'lerin doğru olduğundan emin olun

### "Failed to send email" hatası
- İnternet bağlantınızı kontrol edin
- EmailJS dashboard'da aylık limitinizi kontrol edin (200 email)
- Console'da detaylı hata mesajını okuyun (F12)

---

## 💰 MALIYET

**Ücretsiz Plan:**
- ✅ Ayda 200 email
- ✅ 2 email servisi
- ✅ Sınırsız template
- ✅ EmailJS logosu var

**Ücretli Plan ($15/ay):**
- ✅ Ayda 1000 email
- ✅ 10 email servisi
- ✅ Logo yok
- ✅ Öncelikli destek

**Elif Akil Beauty için ücretsiz plan yeterli!**

---

## 🎯 ALTERNATIIF YÖNTEMLER

### YÖNTEM 2: Formspree

**Avantajları:**
- Çok kolay kurulum (1 satır kod)
- Ücretsiz 50 email/ay
- Form spam koruması

**Kurulum:**
```html
<form action="https://formspree.io/f/FORM_ID" method="POST">
    <input type="text" name="name" required>
    <input type="email" name="email" required>
    <textarea name="message" required></textarea>
    <button type="submit">Gönder</button>
</form>
```

**Link:** https://formspree.io/

---

### YÖNTEM 3: Web3Forms

**Avantajları:**
- Tamamen ücretsiz (sınırsız)
- API key ile çalışır
- Spam koruması

**Kurulum:**
```html
<form action="https://api.web3forms.com/submit" method="POST">
    <input type="hidden" name="access_key" value="YOUR_ACCESS_KEY">
    <input type="text" name="name" required>
    <input type="email" name="email" required>
    <textarea name="message" required></textarea>
    <button type="submit">Gönder</button>
</form>
```

**Link:** https://web3forms.com/

---

## 📊 KARŞILAŞTIRMA

| Özellik | EmailJS | Formspree | Web3Forms |
|---------|---------|-----------|-----------|
| **Ücretsiz Limit** | 200/ay | 50/ay | Sınırsız |
| **Kurulum** | Orta | Kolay | Kolay |
| **Custom Template** | ✅ | ❌ | ❌ |
| **Backend** | ❌ | ❌ | ❌ |
| **Spam Koruması** | ✅ | ✅ | ✅ |
| **Önerilen** | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐ |

---

## 🎉 SONUÇ

**EmailJS** ile:
1. ✅ Backend gerektirmez
2. ✅ Ücretsiz ve kolay
3. ✅ Custom email template
4. ✅ WhatsApp entegrasyonu da kalır (opsiyonel)
5. ✅ Hem mail hem WhatsApp olur!

**Kurulum Özeti:**
1. EmailJS hesabı aç (2 dk)
2. Mail servisini bağla (1 dk)
3. Template oluştur (1 dk)
4. 3 değeri koda yapıştır (1 dk)
5. Test et (30 sn)

**Toplam: 5-6 dakika! ⚡**

---

## 📞 DESTEK

Herhangi bir sorunla karşılaşırsanız:
- EmailJS Documentation: https://www.emailjs.com/docs/
- EmailJS Support: https://www.emailjs.com/support/

---

**Hazırlayan:** Ferhat Baydır  
**Tarih:** 21 Aralık 2025  
**Proje:** Elif Akil Beauty Web Sitesi

🌸💅✨

