# Yan yana, yıl yıl

Statik site, derleme adımı yok.

- `index.html` kapak
- `gemini/index.html` Gemini sürümü
- `gpt/index.html` GPT sürümü
- `assets/site.css` ortak stil

## GitHub Pages

1. Bu klasörün içeriğini bir deponun köküne yükle.
2. Depoda Settings > Pages > Source: "Deploy from a branch", Branch: `main`, klasör: `/ (root)`.
3. Birkaç dakika sonra site `https://<kullanıcı-adı>.github.io/<depo-adı>/` adresinde açılır.

Sayfalarda `noindex` etiketi var; arama motorlarında çıkmasını istersen `<meta name="robots" content="noindex">` satırlarını sil.
