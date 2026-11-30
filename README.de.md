<p align="right"><sub><a href="README.md">🇬🇧 English</a> · <b>🇦🇹 Deutsch</b></sub></p>

<p align="center">
  <img src="docs/assets/banner-de.svg" alt="Novritsch-Konfigurator: dein Airsoft-Gewehr in 3D zusammenbauen, wie beim Auto" width="100%">
</p>

<p align="center">
  <a href="https://puffybooy.github.io/novritsch-konfigurator/"><img src="https://img.shields.io/badge/Zur-Live--Demo-ff7a59?style=for-the-badge&logo=githubpages&logoColor=white" alt="Live-Demo"></a>
  <img src="https://img.shields.io/badge/three.js-r170-0f1b33?style=for-the-badge&logo=threedotjs&logoColor=white" alt="three.js">
  <img src="https://img.shields.io/badge/Eine_HTML--Datei-ohne_Build-0f1b33?style=for-the-badge&logo=html5&logoColor=white" alt="Eine HTML-Datei, ohne Build">
</p>

Inoffizieller **3D-Konfigurator für Novritsch-Airsoft-Gewehre** im Stil eines Auto-Konfigurators: Modell wählen, dann Optik, Mündung, Zweibein und Magazin Schritt für Schritt montieren. Jedes Teil erscheint sofort am drehbaren 3D-Modell. Am Ende gibt es eine Preisliste und einen kurzen Build-Code zum Teilen.

<table>
<tr>
<td width="60%"><img src="docs/screenshots/configurator.jpg" alt="SSR4 Mk2 in 3D mit montiertem 1-4x-Zielfernrohr und der Optik-Auswahl rechts"></td>
<td width="40%"><img src="docs/screenshots/model-picker.jpg" alt="Modellauswahl mit SSG11, SSG10 A3 und SSG96 Mk2"></td>
</tr>
<tr>
<td align="center"><sub>Jedes Teil wird live am 3D-Modell montiert</sub></td>
<td align="center"><sub>Acht Gewehre zur Auswahl</sub></td>
</tr>
</table>

## ✨ Funktionen

| | |
|---|---|
| 🔫 **8 Gewehre** | SSG11, SSG10 A3, SSG96 Mk2, SSR4 Mk1, SSR4 Mk2, SSR74, SSQ4 und SSR9 DSG |
| 🧩 **Schritt für Schritt** | Optik → Mündung → Zweibein → Magazin → alles Zubehör → Zusammenfassung, der Gesamtpreis ist immer sichtbar |
| 🛒 **Über 330 Zubehörteile** | Das komplette Zubehör der jeweiligen „The … System“-Seite mit Preis und Lieferstatus; Lampen, PEQ-Boxen und Griffe auch in 3D |
| 🎥 **Kamera-Ansichten** | 3/4, Seite, Oben, Optik, Mündung und Detail, dazu ein Drehteller; ziehen zum Drehen, Mausrad oder zwei Finger zum Zoomen |
| ⚖️ **Mk1 oder Mk2?** | Beide SSR4-Versionen im selben Maßstab übereinander, mit allen Unterschieden an Handschutz, Mündung, Gehäuse und Schaft |
| 🔑 **Build-Code** | 8 Zeichen für Modell, alle vier Plätze und die Zubehör-Pakete, davon 2 Prüfzeichen; unter „Code laden“ einfügen und der Build ist wieder da |
| 📋 **Preisliste** | Die ganze Teileliste mit Preisen mit einem Klick kopieren |
| 📱 **Responsiv** | Funktioniert am Computer und am Handy |

## 🧱 Technik

- **Eine HTML-Datei:** Die ganze App steckt als ES-Modul in `index.html`, [three.js](https://threejs.org) kommt über jsDelivr. Kein Framework, kein Bundler, kein Build-Schritt.
- **Selbst gebaute 3D-Modelle:** Jedes Gewehr und jedes Teil ist nach den öffentlichen Produktfotos und den Herstellermaßen nachgebaut und als glTF mit eingebettetem Puffer gespeichert (`*.json`). Große Modelle sind in Teile aufgeteilt, damit sie schnell laden.
- **Echter Maßstab:** Alle Teile halten sich an die Herstellerangaben. Ein langes Zielfernrohr auf einem kurzen Gewehr sieht also so aus wie in echt.
- **Katalog:** `cat.json` enthält Name, Preis und Lieferstatus jedes Zubehörteils pro System, die Vorschaubilder kommen als Sprite (`cat_0…3.jpg`).
- **Hosting:** GitHub Pages, direkt aus dem Repository.

## 📁 Inhalt

| Datei | Was es ist |
|---|---|
| `index.html` | die ganze Seite |
| `*.json` | 3D-Modelle als glTF mit eingebettetem Puffer (große Modelle in Teile aufgeteilt) |
| `card_*.jpg` | Bilder für die Modellauswahl |
| `p_*.jpg` | Vorschaubilder der Teile |
| `cat.json`, `cat_0…3.jpg` | Zubehör-Katalog je System (Name, Preis, Lieferstatus) und Vorschaubilder als Sprite |

## 🚀 Lokal testen

Die Seite lädt die Modelle per `fetch`, ein Doppelklick auf `index.html` reicht deshalb nicht:

```bash
python3 -m http.server 8000
# dann http://localhost:8000 öffnen
```

## ⚠️ Hinweis

Fanprojekt, **nicht mit Novritsch verbunden**. Die 3D-Modelle sind nach den öffentlichen Produktfotos von [eu.novritsch.com](https://eu.novritsch.com) nachgebaut (mit Erlaubnis). Preise sind Richtpreise aus dem EU-Shop, Stand 26.11.2026, teils Aktionspreise. Passform und Preis vor dem Kauf im Shop prüfen.

## 📄 Lizenz

Alle Rechte vorbehalten. Der Quellcode ist zum Anschauen öffentlich, darf aber ohne meine schriftliche Erlaubnis nicht verwendet, kopiert, verändert oder weitergegeben werden. Produktfotos, 3D-Modelle und die Marke Novritsch werden mit Erlaubnis nur für dieses Fanprojekt verwendet und dürfen nicht weiterverwendet werden. Details: [LICENSE](LICENSE).


---

<p align="center"><sub>Gebaut von <a href="https://github.com/PuffyBooy">Alexander Höbe</a> in Wien</sub></p>
