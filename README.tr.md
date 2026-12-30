# ScholarDirect-MCP

[English](README.md) | **Türkçe**

ScholarDirect-MCP; doğrulanmış akademik literatür taraması, deterministik APA 7 kaynakça üretimi, ampirik veri çekme ve yerel istatistiksel modelleme için geliştirilmiş açık kaynaklı bir [Model Context Protocol](https://modelcontextprotocol.io/) (MCP) sunucusudur. Yayımlanmamış taslaklarınızı veya araştırma veri setlerinizi üçüncü parti bulut platformlarına yüklemeden kendi bilgisayarınızda çalışır.

MCP uyumlu istemcileri (Antigravity, Claude Desktop, Cursor, [ALP Terminal](https://github.com/netizen4-bit2/alpai) veya yerel Ollama ajanları) OpenAlex, Crossref, DergiPark, TR Dizin, Dünya Bankası API ve Yahoo Finance kaynaklarına bağlar; veri setlerini, Python analiz kodlarını, 300 DPI grafikleri ve Word (`.docx`) taslaklarını yerelde `Desktop/Academic_Research_Workspace/` klasörüne kaydeder.

---

## Özellikler

- **Doğrulanmış literatür taraması:** OpenAlex, Crossref, DergiPark ve TR Dizin üzerinden hakemli makaleleri tarar; geri çekilmiş (retracted) yayınları ve kırık DOI'leri eler.
- **Deterministik APA 7 kaynakça:** Model belleğine güvenmek yerine doğrudan doğrulanmış üst verilerden metin içi atıf ve kaynakça listesi üretir.
- **Bibliyometrik boşluk ve dergi eşleme:** SSCI, SCI-E, Scopus ve TR Dizin kapsamındaki yayın eğilimlerini, literatür boşluklarını ve hedef dergileri özetler.
- **Ampirik veri çekme:** Dünya Bankası API ve Yahoo Finance üzerinden makroekonomik ve finansal veri setlerini doğrudan yerel diske indirir.
- **Yerel nicel ve nitel modelleme:** İstatistiksel modelleri yerelde Python (`statsmodels`, `lifelines`, `scikit-learn`, EKK/OLS, panel regresyon, AHP-TOPSIS) ile çalıştırır ve bağlam tüketimini düşük tutmak için modele özet tablolar döner.
- **Makale ve grafik dışa aktarımı:** Biçimlendirilmiş Word (`.docx`) taslaklarını, 300 DPI grafikleri ve temiz tabloları `Desktop/Academic_Research_Workspace/<Proje>_<Tarih>/` klasörüne kaydeder.

---

## Araçlar

| Araç | Amaç |
| :--- | :--- |
| `search_verified_literature` | OpenAlex, Crossref, DergiPark ve TR Dizin üzerinde DOI ve geri çekilme kontrollü hakemli makale taraması yapar. |
| `evaluate_paper_fit` | Bulunan makaleleri araştırma sorusu, yöntem ve dergi indeks kriterlerine göre değerlendirir. |
| `bibliometric_gap_and_journal_report` | Bibliyometrik özet, literatür boşluğu analizi ve hedef dergi listesi oluşturur. |
| `generate_deterministic_apa7` | Doğrulanmış DOI ve üst verilerden katı APA 7 kaynakça kayıtları ve metin içi atıflar üretir. |
| `fetch_empirical_dataset` | Dünya Bankası API veya Yahoo Finance üzerinden ampirik veri setlerini yerel CSV/Excel dosyalarına çeker. |
| `run_quantitative_or_qualitative_model` | Yerel Python ortamında istatistiksel, ekonometrik veya ÇKKV (AHP-TOPSIS) modelleri çalıştırır; tablo ve grafik üretir. |
| `export_academic_manuscript` | Yapılandırılmış bölümleri, tabloları, grafikleri ve APA 7 kaynakçayı Word (`.docx`) belgesi olarak derler. |

---

## Hızlı kurulum

ScholarDirect-MCP için Python 3.10+ ve Git gerekir.

```bash
git clone https://github.com/netizen4-bit2/scholardirect-mcp.git
cd scholardirect-mcp
pip install -r requirements.txt
```

### MCP istemcisine ekleme

Sunucuyu MCP istemci yapılandırmanıza (`mcp_config.json`, `claude_desktop_config.json` veya Cursor MCP ayarları) ekleyin:

```json
{
  "mcpServers": {
    "scholardirect": {
      "command": "python",
      "args": [
        "/yol/scholardirect-mcp/scholar_direct.py"
      ]
    }
  }
}
```

Windows'ta ileri eğik çizgi (`C:/yol/scholardirect-mcp/scholar_direct.py`) veya kaçışlı ters eğik çizgi (`\\`) kullanın.

### ALP Terminal ile kullanım

[ALP Terminal](https://github.com/netizen4-bit2/alpai) kullanıyorsanız, 7 aracın tamamını otomatik kurmak ve kaydetmek için **Ayarlar > Aktif MCP Sunucuları** bölümüne `https://github.com/netizen4-bit2/scholardirect-mcp` adresini yapıştırın.

---

## Proje yapısı

```text
scholardirect-mcp/
├── scholar_direct.py        # 7 akademik araştırma aracını sunan FastMCP sunucusu
├── .agent/                  # Dahili akademik araştırma kuralları ve beceri tanımları
├── requirements.txt         # Python bağımlılıkları (fastmcp, statsmodels, scikit-learn, python-docx vb.)
├── README.md
└── README.tr.md
```

---

## Akademik dürüstlük ve gizlilik

Tüm veri çekme, istatistiksel hesaplama ve belge dışa aktarımları bilgisayarınızda yerel olarak çalışır; yayımlanmamış taslaklar ve özel veri setleri yerel diskinizde kalır. Gönderim öncesinde tüm atıfların, ampirik varsayımların ve kurumsal yazarlık kurallarının doğrulanması araştırmacının sorumluluğundadır.

---

## Lisans ve destek

[MIT Lisansı](LICENSE) ile dağıtılmaktadır.

- Kaynak kod: [github.com/netizen4-bit2/scholardirect-mcp](https://github.com/netizen4-bit2/scholardirect-mcp)
- Masaüstü istemcisi: [ALP Terminal](https://netizen4-bit2.github.io/alpai/)
- Geliştirmeyi destekle: [Open Collective](https://opencollective.com/alpai) · [Patreon](https://www.patreon.com/netizen4_bit)
- Özel araştırma iş akışları: [LinkedIn](https://www.linkedin.com/in/nihatkasim)
