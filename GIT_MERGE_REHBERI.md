# 🌿 Git Branch Birleştirme Rehberi

## 📊 Şu Anki Durum

```
main branch (eski kod)
  └── email-entegrasyon branch (yeni kod) ← Şu anda burdasınız
```

**Hedef:** email-entegrasyon branch'ındaki değişiklikleri main'e aktarmak

---

## ✅ YÖNTEM 1: Terminal ile Merge (ÖNERİLEN)

### ADIM 1: Değişiklikleri Commit Et

Önce tüm değişikliklerinizi commit edin:

```bash
# Değişiklikleri stage'e ekle
git add .

# Commit yap
git commit -m "✨ EmailJS entegrasyonu eklendi - Mail sistemi tamamlandı"
```

---

### ADIM 2: Main Branch'a Geç

```bash
git checkout main
```

veya

```bash
git switch main
```

---

### ADIM 3: Branch'ı Birleştir

```bash
git merge email-entegrasyon
```

veya branch ismini tam yazın:

```bash
git merge <branch-isminiz>
```

---

### ADIM 4: Push Et (Remote'a Gönder)

```bash
git push origin main
```

---

## 🎯 TEK KOMUT HALİ

```bash
# 1. Tümünü commit et
git add . && git commit -m "✨ EmailJS entegrasyonu eklendi"

# 2. Main'e geç
git checkout main

# 3. Birleştir
git merge email-entegrasyon

# 4. Push et
git push origin main
```

---

## ✅ YÖNTEM 2: Visual Studio Code ile (DAHA KOLAY)

### ADIM 1: Source Control'ü Aç

1. Sol sidebar'da **Source Control** ikonuna tıkla (Git ikonu)
2. Veya `Ctrl + Shift + G` kısayolu

---

### ADIM 2: Değişiklikleri Commit Et

1. Değişiklikleri gör (Modified Files)
2. "+" butonuna bas (Stage All Changes)
3. Yukarıdaki kutucuğa commit mesajı yaz:
   ```
   ✨ EmailJS entegrasyonu eklendi - Mail sistemi tamamlandı
   ```
4. **"✓ Commit"** butonuna bas

---

### ADIM 3: Branch'ı Değiştir

1. Sol alttaki branch ismini gör (örn: `email-entegrasyon`)
2. Tıkla
3. Açılan menüden **"main"** seç
4. Main branch'a geçildi ✅

---

### ADIM 4: Merge Et

**Seçenek A: Command Palette ile**
1. `Ctrl + Shift + P` bas
2. "Git: Merge Branch" yaz
3. Birleştirmek istediğin branch'ı seç (`email-entegrasyon`)
4. Enter bas ✅

**Seçenek B: Terminal ile**
1. VS Code'da terminal aç (`Ctrl + ö`)
2. Şunu yaz:
   ```bash
   git merge email-entegrasyon
   ```

---

### ADIM 5: Push Et

1. Source Control'de **"..."** (üç nokta) menüsüne tıkla
2. **"Push"** seç
3. Veya terminal'de:
   ```bash
   git push origin main
   ```

---

## 🚨 Conflict (Çakışma) Olursa?

Eğer merge sırasında conflict çıkarsa:

### VS Code'da:

1. **Conflict olan dosyalar** otomatik gösterilir
2. Her conflict'te 4 seçenek var:
   - **Accept Current Change** (main'deki hali kullan)
   - **Accept Incoming Change** (yeni branch'teki hali kullan)
   - **Accept Both Changes** (ikisini de al)
   - **Compare Changes** (karşılaştır)

3. Seçimini yap
4. Dosyayı kaydet
5. Commit et:
   ```bash
   git add .
   git commit -m "🔀 Merge conflict çözüldü"
   ```

---

## 📋 SIK KULLANILAN GIT KOMUTLARI

### Branch İşlemleri

```bash
# Hangi branch'tayım?
git branch

# Tüm branch'ları göster
git branch -a

# Yeni branch oluştur
git branch yeni-branch-ismi

# Branch'a geç
git checkout branch-ismi

# Branch sil (yerel)
git branch -d branch-ismi
```

### Commit İşlemleri

```bash
# Durumu kontrol et
git status

# Değişiklikleri ekle
git add .                    # Tümü
git add dosya.html          # Tek dosya

# Commit yap
git commit -m "Mesaj"

# Son commit'i değiştir
git commit --amend
```

### Remote İşlemleri

```bash
# Remote'a gönder
git push origin main

# Remote'dan çek
git pull origin main

# Remote'ları göster
git remote -v
```

---

## 🎯 ELİF BEAUTY PROJESİ İÇİN

### Şu An Değiştirilen Dosyalar:

```
✅ index.html        - EmailJS script eklendi, form güncellendi
✅ js/main.js        - Form handler tamamen yenilendi
✅ EMAIL_ENTEGRASYON.md  - Yeni döküman
✅ EMAILJS_KURULUM.md    - Yeni döküman
✅ EMAILJS_KART.txt      - Yeni döküman
```

### Önerilen Commit Mesajı:

```
✨ EmailJS mail entegrasyonu eklendi

- İletişim formuna EmailJS entegrasyonu
- Form mesajları artık mail kutusuna düşüyor
- WhatsApp entegrasyonu korundu
- 3 yeni döküman eklendi
- Service ID: service_kou55yl
- Template ID: template_d2rekg7

Tamamlanan:
- index.html: EmailJS script + form name attributes
- js/main.js: Yeni form handler (mail + WhatsApp)
- Kurulum dökümanları hazır
```

---

## ✅ KONTROL LİSTESİ

Merge işleminden önce:

- [ ] Tüm değişiklikler commit edildi
- [ ] Test edildi (mail gönderimi çalışıyor)
- [ ] Linter hataları yok
- [ ] Dökümanlar hazır

Merge işleminden sonra:

- [ ] Main branch'a geçildi
- [ ] Merge başarılı
- [ ] Conflict çözüldü (varsa)
- [ ] Push edildi
- [ ] Test edildi (main branch'ta)

---

## 🎊 SONUÇ

**Basit Hali:**
```bash
git add .
git commit -m "✨ EmailJS entegrasyonu eklendi"
git checkout main
git merge email-entegrasyon
git push origin main
```

**Tamamlandı!** 🎉

---

**Hazırlayan:** Ferhat Baydır  
**Tarih:** 21 Aralık 2025  
**Proje:** Elif Akil Beauty Web Sitesi 🌸

