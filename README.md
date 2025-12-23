ABDULSAMET PÜLAT
1247008028
SİBER GÜVENLİK
# FakeTrace

FakeTrace, kullanıcı tabanlı hesap yönetimi ve her kullanıcının kendi analiz geçmişini görebildiği bir Flask web uygulamasıdır.  
Proje, veri tabanında SQLite kullanır ve tamamen oturum tabanlı güvenlik ile şifrelenmiştir.

## 🔥 Özellikler

- Kullanıcı kayıt & giriş (hashed şifreli)
- Sadece giriş yapanlar içeriklere erişebilir
- Giriş yapan kullanıcı, kendi analiz geçmişini görebilir
- Modern, taşınabilir ve güvenli Flask mimarisi
- Kolayca deployment’a uygun yapı

---

## 🚀 Kurulum

### 1. Depoyu klonla:
```bash
git clone https://github.com/kullanici/FakeTrace.git
cd FakeTrace
```

### 2. Sanal ortamı oluştur ve aktive et:
Windows:
```bash
python -m venv venv
venv\Scripts\activate
```
Linux/Mac:
```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Gereksinimleri yükle
```bash
pip install -r requirements.txt
```

### 4. Veritabanını oluştur
```bash
python migrate.py
```

---

## 🛡️ Güvenlik ve Ayarlar

### Gizli Anahtar (SECRET_KEY)
Gerçek bir sunucuda uygulamayı çalıştırmadan  
`app.secret_key = "güçlü_bir_rastgele_anahtar"`  
satırını kendi uzun ve karmaşık anahtarınla değiştir veya bir `.env` dosyasından yükle.

### Debug/Kesin Ayar
Üretim ortamında `app.run(debug=False)` olacak şekilde ayarla.  
Veritabanı yolu ve diğer kritik bilgiler `.env` dosyasında saklanabilir.

---

## 📂 Proje Dizini (Örnektir)

```
FakeTrace/
│
├── app.py
├── migrate.py
├── requirements.txt
├── README.md
│
├── /database/
│     └── faketrace.db
├── /models/
│     └── user.py
│     └── database.py
├── /auth/
│     └── routes.py
├── /history/
│     └── routes.py
├── /utils/
│     └── auth.py
├── /templates/
│     └── login.html
│     └── register.html
│     └── history.html
│     └── index.html
│
└── /static/
      └── style.css
```

---

## ⚡ Uygulamayı Çalıştırma

```bash
python app.py
```
veya 
```bash
flask run
```
Tarayıcıda: [http://127.0.0.1:5000](http://127.0.0.1:5000)

---

## 👤 Kullanıcı Yönetimi

- **Kayıt**: `/auth/register` üzerinden yeni kullanıcı kaydı.
- **Giriş**: `/auth/login` ekranından sisteme giriş.
- **Çıkış**: `/auth/logout` ile oturumu sonlandır.

Tüm analiz/geçmiş ve uygulama ana özellikleri **yalnızca girişli kullanıcılar** içindir.  
Girişsiz kullanıcı otomatik olarak login ekranına yönlendirilir.

---

## 🏗️ Erişim Kısıtlama

Bütün kritik rotalara, dosyanızda `@login_required` dekoratörü ekleyin.  
Bu sayede giriş yapmayanlar hiçbir korumalı içeriğe ulaşamaz.

---

## 📖 Kodda Özelleştirme ve Genişletme

- Analiz ekleme fonksiyonunu, kullanıcıya özel veri işlemlerini dilediğin gibi geliştirebilirsin.
- `login_required` mekanizması ile istediğin kadar yeni korumalı route ekleyebilirsin.

---

## ☁️ Yayına Alma (Deployment) Notları

1. `SECRET_KEY` ve `DB_PATH` gibi ayarları .env dosyasında gizle ve koddan oraya bağla (örn. python-dotenv paketiyle).
2. `debug=False` olarak yayın ortamında başlat.
3. Flask’ı Gunicorn, uWSGI veya benzeri bir WSGI server ile çalıştırabilirsin.

---

## 📝 Katkı ve Lisans

Bu proje örnek olarak hazırlanmıştır, dilediğiniz gibi geliştirebilir ve dağıtabilirsiniz.