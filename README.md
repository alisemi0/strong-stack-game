# 🏗️ STRONG STACK - Syntra Games

Syntra Games stüdyosu tarafından geliştirilen, siberpunk ve neon estetiğine sahip, 3D izometrik kule dizme (tower stacking) refleks oyunudur. Oyun, hiçbir harici kütüphane veya oyun motoru kullanılmadan doğrudan tarayıcı üzerinde çalışır[cite: 3].

## 📺 Önizleme

![Strong Stack Oynanış](https://blogger.googleusercontent.com/img/a/AVvXsEjL33baZI4-dI9BXuSMvd9etwRKlTQ6ONso_jCgySj4oz7UrE9ziHREcKCVFJ-JayTanNGKc0r1e5WqmOXTD0OW_yTf-JguyVEeYhx6CHciq7fJ9QSCol69SAUvLsOqu4W9KOa-_B4JOnCCxh-J4SrnuL5LFqblDdMrockvwTOpa4LYfnC4M5q6rpCgpBzf)

**[🚀 OYUNU CANLI OYNA (Live Demo) - Buraya Tıklayın](http://strong.web1337.net/)**

## ✨ Özellikler

* **Syntra Games İmzası:** Oyuna özel animasyonlu Syntra Games açılış (splash) ekranı ve yükleme barı[cite: 3].
* **İki Farklı Oyun Modu:**
  * **Kariyer Modu:** Giderek hızlanan ve zorlaşan ("Sisteme Giriş"ten "Yüksek Voltaj"a kadar) 8 farklı görev seviyesi[cite: 3].
  * **Sonsuz Mod:** Hayatta kalmaya ve en yüksek skoru (rekoru) elde etmeye çalıştığınız serbest oyun modu[cite: 3].
* **Dinamik Kombo Sistemi:** Blokları kusursuz (tam üst üste) dizdiğinizde kombo çarpanı artar[cite: 3]. Ardışık kusursuz dizilimler (Kombo > 5) bloğunuzun boyutunu büyüterek size avantaj sağlar[cite: 3].
* **Saf CSS 3D Motoru:** WebGL veya Canvas kullanılmadan, tamamen CSS `transform-style: preserve-3d` özelliği ile oluşturulmuş sahte 3D (pseudo-3D) izometrik kamera açısı ve blok katmanları[cite: 3].
* **Dahili Synthesizer Ses Motoru:** Arka plan müzikleri (Synthwave Pad) ve ses efektleri harici mp3 dosyaları olmadan *Web Audio API* kullanılarak osilatörler (sine, square, sawtooth dalgaları) ile kod üzerinden sentezlenir[cite: 3].
* **Kayıt Sistemi:** Açılan görevler ve Sonsuz Mod rekorları tarayıcının *LocalStorage* belleğine kaydedilir[cite: 3].
* **Kapsamlı Ayarlar:** Oyuncular için müzik sistemi ve aksiyon seslerini (SFX) ayrı ayrı açıp kapatma imkanı sunan ayarlar menüsü[cite: 3].

## 🎮 Kontroller

* **Blok Yerleştirme:** Ekrana dokunarak (Tap) veya farenin sol tuşuna tıklayarak hareket eden bloğu tam altındaki bloğun hizasında durdurun[cite: 3].
* **Duraklatma:** Sol üstteki "Pause" butonunu kullanarak oyunu duraklatabilir ve menülere erişebilirsiniz[cite: 3].

## 🛠 Kullanılan Teknolojiler

| Teknoloji | Kullanım Alanı |
| :--- | :--- |
| **HTML5** | Yapılandırma ve UI (Kullanıcı Arayüzü) katmanları[cite: 3]. |
| **CSS3** | Glassmorphism arayüzler, renk geçişleri, animasyonlar ve tamamen CSS tabanlı 3D izometrik derinlik (`perspective` ve `transform`)[cite: 3]. |
| **Vanilla JavaScript** | Oyun döngüsü (game loop), fizik/kesilme hesaplamaları, LocalStorage veri yönetimi ve Web Audio API entegrasyonu[cite: 3]. |

## 🚀 Kurulum ve Çalıştırma

Sunucu veya ek bir kurulum gerektirmez.

1. Bu depoyu (repository) `.zip` olarak indirin veya klonlayın.
2. Klasör içindeki `.html` dosyasını çift tıklayarak modern bir tarayıcıda açın.
3. Kulenizi inşa etmeye başlayın!
