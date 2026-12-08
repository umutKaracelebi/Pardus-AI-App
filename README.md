# Pardus AI App

Pardus için yazılmış, klavyeden tek kısayolla açılan yapay zekâ asistanı. Sorduğunuz soruyu yanıtlar, ekrandaki görüntüyü analiz eder ve gerektiğinde imlecin bulunduğu alana yazıyı doğrudan yazar; böylece asistan herhangi bir uygulamanın içinde çalışıyormuş gibi kullanılabilir.

## Özellikler

- **Her uygulamada çalışır:** `uinput` üzerinden imlecin olduğu yere yazar, panoyu kirletmez.
- **Kısayolla açılır:** GNOME kısayolu (`Ctrl+Alt+M`) terminalde asistanı başlatır.
- **Görsel analiz:** Ekran görüntüsü alıp modele gönderir (vision destekli modeller).
- **Yerel veya çevrimiçi model:** `--local` ile yerel Qwen2-VL modeli, varsayılan olarak ücretsiz API ağ geçitleri (qwen/kimi/g4f/puter/gemini) kullanılır.
- **CLI arayüzü:** Masaüstü olmadan terminalden de çalışır.

## Kurulum

```bash
git clone https://github.com/umutKaracelebi/Pardus-AI-App.git
cd Pardus-AI-App
python3 -m venv venv
./venv/bin/pip install -r requirements.txt
```

Yazma özelliği için `/dev/uinput` izinleri (bir kez):

```bash
sudo bash fix_uinput.sh
```

GNOME kısayolunu kurmak için:

```bash
./venv/bin/python3 setup_gnome_shortcut.py
```

## Kullanım

```bash
./launch_assistant.sh                 # yeni terminal penceresinde asistan
./venv/bin/python3 main.py --cli      # terminal arayüzü
./venv/bin/python3 main.py --local    # yerel Qwen2-VL modeli
./venv/bin/python3 main.py --load-test  # model yükleme testi
```

`--chat` bayrağı eski komutlarla uyumluluk için `--cli` ile aynı işi yapar.

## Gereksinimler

- Python 3.10+ ve `requirements.txt` içindeki paketler
- `uinput` çekirdek modülü (`fix_uinput.sh` bunu kalıcı olarak ayarlar)
- Ücretsiz API ağ geçitleri için Node.js (`qwen_free`, `kimi_free`)
- Yerel model için ~10 GB boş disk alanı; GPU zorunlu değil

## Notlar

- Bu depo deneysel bir kişisel projedir; ücretsiz API ağ geçitleri hizmet şartlarına tabidir.
