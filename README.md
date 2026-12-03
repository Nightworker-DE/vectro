# vectro
Scanner Software

Eine grafische Scanner-Anwendung für Linux auf Basis von **PyQt6** und **SANE** für Dokumente, Stapel (ADF), Fotos sowie Negative und Dias über Durchlichteinheiten (TPU) – inklusive automatischer Bildoptimierung und OCR-Texterkennung.

---

## Funktionen

* **Scan-Quellen & Modi:** Unterstützt Flachbett (`Flatbed`), automatischen Dokumenteneinzug (`ADF`) und Durchlichteinheiten (`Transparency` / `TPU`) in den Modi **Farbe**, **Graustufen** und **Schwarz/Weiß (Lineart)** mit einstellbarer Auflösung (75–4800 DPI).
* **Duplex-Unterstützung:** Erkennt nach Möglichkeit Hardware-Duplex und bietet alternativ einen **manuellen Duplex-Assistenten**, der Vorder- und Rückseiten eines gewendeten Stapels automatisch in der richtigen Reihenfolge zusammenführt.
* **Vorschau & Auswahlbereich:** Erstellt Vorschau-Scans und erlaubt das Aufziehen und Anpassen eines Auswahlrahmens inklusive Offset-Korrektur (`Offset X` / `Offset Y` in mm).
* **Bildoptimierung:**
  * Automatische Foto-/Film-Erkennung und Zuschnitt (`autocrop`)
  * Automatische Ausrichtung / Geraderücken (`deskew`)
  * Negativ-Invertierung (Negativ → Positiv)
  * Anpassung von Helligkeit und Kontrast
* **Seitenübersicht & Bearbeitung:** Zeigt erfasste Seiten als Thumbnails an und ermöglicht per Kontextmenü das Drehen (90° im Uhrzeigersinn) oder Löschen einzelner Seiten.
* **Durchsuchbare PDFs (OCR) & Export:** Speichert Mehrseiten-Dokumente als **PDF** (optional mit Texterkennung über Tesseract OCR für `deu+eng`) oder Einzel-/Folgebilder als **JPG** und **PNG**.
* **Scan-Profile:** Bringt vordefinierte Profile mit und erlaubt das Speichern eigener Profile unter `~/.config/scanner_app/profiles.json`.
* **Demo-Modus:** Startet auch ohne angeschlossenen SANE-Scanner mit simulierten Scans zum Testen der Oberfläche.

---

## Voraussetzungen & Abhängigkeiten (Debian / Ubuntu)

Die Anwendung ist für die Paketverwaltung über APT / `.deb`-Pakete ausgelegt (`Architecture: all`). In `debian/control` sind folgende Abhängigkeiten hinterlegt:

* **Python & GUI / Bildverarbeitung:** `python3`, `python3-pyqt6`, `python3-sane`, `python3-numpy`, `python3-opencv`, `python3-pil`, `python3-pypdf`
* **Scanner & Netzwerk-Erkennung (SANE / eSCL):** `libsane1`, `sane-utils`, `sane-airscan`, `avahi-daemon`, `libnss-mdns`
* **Texterkennung (OCR):** `tesseract-ocr`, `tesseract-ocr-deu`, `tesseract-ocr-eng`

Installation der Laufzeitabhängigkeiten über APT:

```bash
sudo apt update
sudo apt install \
  python3 python3-pyqt6 python3-sane python3-numpy python3-opencv python3-pil python3-pypdf \
  libsane1 sane-utils sane-airscan avahi-daemon libnss-mdns \
  tesseract-ocr tesseract-ocr-deu tesseract-ocr-eng
