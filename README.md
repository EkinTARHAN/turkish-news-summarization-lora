# Türkçe Haber Özetleme (XLSum-TR) — Decoding Ablation + LoRA (PEFT)

## Proje Özeti
Bu proje, Transformer tabanlı seq2seq (encoder-decoder) bir model ile Türkçe haber metinlerinden özet üretir.
Prompt yaklaşımları ve decoding stratejileri karşılaştırılmış, LoRA (PEFT) ile fine-tuning yapılmıştır.

## Veri Seti
- XLSum (Turkish): `text` (haber metni) ve `summary` (insan yazımı özet).

## Çalıştırma
1. `project.ipynb` dosyasını Google Colab’da açın.
2. Hücreleri sırayla çalıştırın (kurulum → veri seti → baseline → LoRA → ROUGE).

## Değerlendirme
ROUGE-1 / ROUGE-2 / ROUGE-L / ROUGE-Lsum metrikleri kullanılmıştır.

## Dosyalar
- `project.ipynb`: Ana notebook
- `LLM_Final.ipynb`, `LLM_Final_Proje.ipynb`: alternatif/ara sürümler
- `requirements.txt`: bağımlılıklar
