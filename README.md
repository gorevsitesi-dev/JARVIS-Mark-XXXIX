# MARK XXXIX — JARVIS AI Assistant

### By Emir Alp

## 🇹🇷 Türkçe

MARK XXXIX, JARVIS serisinin ajan tabanlı gelişmiş kişisel AI asistanıdır. Sesli etkileşim, dosya analizi, ekran işleme, web araması, uygulama açma, bilgisayar kontrolü ve görev planlama modülleri içerir.

### Kurulum

```bash
python -m venv venv
# Windows:
venv\Scripts\activate
# macOS/Linux:
# source venv/bin/activate

pip install -r requirements.txt
playwright install
cp config/api_keys.example.json config/api_keys.json
python main.py
```

Windows kullanıyorsanız `cp` yerine şu komutu kullanabilirsiniz:

```bat
copy config\api_keys.example.json config\api_keys.json
```

`config/api_keys.json` içine kendi Gemini API anahtarınızı girin.

### Ana özellikler

- Gerçek zamanlı sesli AI asistan deneyimi
- Gemini entegrasyonu
- Dosya analiz ve işleme modülleri
- Ekran ve bilgisayar kontrol modülleri
- Web araması ve YouTube yardımcıları
- Görev planlama ve ajan yürütme sistemi
- Kalıcı hafıza altyapısı

### Platform notu

Proje Windows, macOS ve Linux hedeflenerek tasarlanmıştır; ancak bazı modüller Windows'a özel kütüphaneler kullanabilir. Hata alırsanız eksik modülü işletim sisteminize uygun şekilde kurmanız gerekebilir.

---

## 🇬🇧 English

MARK XXXIX is an advanced agent-based personal AI assistant in the JARVIS series. It includes voice interaction, file analysis, screen processing, web search, app launching, computer control, and task planning modules.

### Installation

```bash
python -m venv venv
# Windows:
venv\Scripts\activate
# macOS/Linux:
# source venv/bin/activate

pip install -r requirements.txt
playwright install
cp config/api_keys.example.json config/api_keys.json
python main.py
```

On Windows, use this instead of `cp`:

```bat
copy config\api_keys.example.json config\api_keys.json
```

Add your own Gemini API key to `config/api_keys.json`.

### Core features

- Real-time voice AI assistant experience
- Gemini integration
- File analysis and processing modules
- Screen and computer control modules
- Web search and YouTube helpers
- Task planning and agent execution system
- Persistent memory infrastructure

### Platform note

The project is designed with Windows, macOS, and Linux in mind; however, some modules use Windows-specific packages. If you get a missing module error, install the correct dependency for your operating system.
