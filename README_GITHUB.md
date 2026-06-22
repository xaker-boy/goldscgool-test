# GoldSchool WebApp — GitHub Pages orqali joylashtirish

## 1-qadam: GitHub repository yaratish

1. https://github.com → **New repository** bosing
2. Nom: `goldschool-test` (yoki xohlagan nom)
3. **Public** tanlang (muhim — aks holda ochilmaydi)
4. **Create repository** bosing

## 2-qadam: Fayllarni yuklash

Repository ochilgandan keyin:
1. **uploading an existing file** bosing
2. `webapp/index.html` faylini shu yerga yuklang
3. Commit: "Add WebApp" → **Commit changes**

## 3-qadam: GitHub Pages yoqish

1. Repository → **Settings** → **Pages**
2. Source: **Deploy from a branch**
3. Branch: **main** → **/ (root)** → **Save**
4. ~2 daqiqada: `https://YOUR_USERNAME.github.io/goldschool-test/` manzili tayyor

## 4-qadam: .env ga qo'shish

```
WEBAPP_URL=https://YOUR_USERNAME.github.io/goldschool-test/
```

Shundan keyin desktop_app.py → Sozlamalar → WebApp URL ga ham shu manzilni yozing.

## Xato bo'lsa

- `404` chiqsa: Pages hali tayyor emas, 2-3 daqiqa kuting
- Sahifa ochilsa lekin "test topilmadi" desа: URL da `?code=...` parametrlari yo'q,
  bu normal — test faqat Telegram bot orqali ishlanadi
