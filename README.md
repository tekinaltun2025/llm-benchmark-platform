# AI Benchmark & Leaderboard Platformu

[![GitHub stars](https://img.shields.io/github/stars/tekinaltun2025/llm-benchmark-platform?style=social)](https://github.com/tekinaltun2025/llm-benchmark-platform/stargazers)

Yerel (**LM Studio**) ve bulut API modellerini aynı çatı altında yarıştıran, sonuçları
**Türkçe başarım metriği** ve **hibrit Hakem AI** değerlendirmesiyle puanlayan benchmark
ve liderlik tablosu platformu. Next.js 15 + React 19 + Tailwind 4.

## Neden

Model karşılaştırmaları genelde İngilizce benchmark skorlarına bakarak yapılıyor; oysa
üretimde kullandığınız dil, gecikme, token maliyeti ve kod üretme yeteneği çoğu zaman
tabloda görünmüyor. Bu platform tek bir panelde şunları ölçer:

- **Kalite** — soru setleri + jüri modelinin rubrikli değerlendirmesi (`judge-rubric.ts`)
- **Türkçe başarım** — ayrı Türkçe soru seti (`turkish-benchmark.ts`)
- **Kodlama** — izole sandbox'ta kod çalıştırma (`code-sandbox.ts`, `coding-benchmark.ts`)
- **Verimlilik** — gecikme, saniye/token ve maliyet (`efficiency.ts`, `token-stats` API'si)

## Özellikler

| Sekme | Ne yapar |
|---|---|
| **Leaderboard** | Modelleri metrik bazında sıralar, karşılaştırma grafikleri (Recharts) |
| **Test Runner** | Seçili modele karşı benchmark koşusu başlatır, canlı ilerleme gösterir |
| **Benchmark Suite** | Soru setlerini ve kategori seçimini yönetir |
| **Model Management** | LM Studio yerel modelleri + bulut sağlayıcı şablonları (`provider-templates.ts`) |
| **Token Dashboard** | Token kullanımı ve maliyet dağılımı |

Koşular kilit mekanizmasıyla (`benchmark-lock.ts`) tekilleştirilir, hatalı çağrılar
yeniden denenir (`retry.ts`) ve sonuçlar `data/benchmark_db.json` içinde kalıcı tutulur.

## Kurulum

```bash
git clone https://github.com/tekinaltun2025/llm-benchmark-platform.git
cd llm-benchmark-platform
npm install
```

### Yerel modeller (LM Studio)

LM Studio'da sunucuyu açın (varsayılan `http://127.0.0.1:1234/v1`) ve modelleri yükleyin.
Platform, LM Studio'nun `/v1/models` listesini okuyarak yerel modelleri otomatik bulur.

### Bulut sağlayıcıları

Model Management sekmesinde sağlayıcı şablonunu seçip API anahtarını girin. Anahtarlar
repoya yazılmaz; `.env.local` içinde tutulur.

## Çalıştırma

```bash
npm run dev      # geliştirme, http://localhost:3000
npm run build && npm run start    # üretim
```

## Mimari

```
src/app/                Next.js App Router sayfaları + API rotaları
src/app/api/            benchmark · leaderboard · models · questions · runs · token-stats
src/lib/                benchmark-runner, judge-rubric, code-sandbox, turkish-benchmark,
                        lmstudio, llm-client, efficiency, db, retry
src/components/dashboard/  Leaderboard, TestRunner, BenchmarkSuite, ModelManagement, TokenDashboard
data/benchmark_db.json  Koşu geçmişi ve skorlar (1.9 MB)
plans/                  Tasarım notları ve yol haritası belgeleri
```

Tasarım kararlarının ayrıntısı `plans/` altındaki belgelerde:
`dynamic-evaluation-architecture.md`, `run-persistence-design.md`,
`category-selection-and-coding-benchmark.md`.

## Notlar ve sınırlar

- Bulut sağlayıcı çağrıları ücretlidir; geniş soru setleriyle koşmadan önce token bütçesini gözden geçirin.
- `data/benchmark_db.json` büyümeye açıktır; uzun soluklu kullanımda SQLite'a taşınması planlanıyor.
- Jüri modeli de bir LLM'dir; puanlar hakem modelinin eğilimlerini taşır.

## ⭐ Projeyi destekle

Bu proje işinize yaradıysa, verdiğiniz **yıldız** başkalarının da onu bulmasını sağlar. Tek tık sürer ve bu projeyi sürdürmeye değip değmediğine dair aldığım en net sinyal budur.

[![GitHub stars](https://img.shields.io/github/stars/tekinaltun2025/llm-benchmark-platform?style=social)](https://github.com/tekinaltun2025/llm-benchmark-platform/stargazers)
