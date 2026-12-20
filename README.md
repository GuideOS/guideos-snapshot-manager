# GuideOS Snapshot-Manager

## Übersicht
Der **GuideOS Snapshot-Manager** ist ein GTK4/Libadwaita-basiertes GUI-Frontend für **Timeshift**.  
Es ermöglicht die komfortable Verwaltung von Snapshots über eine moderne grafische Oberfläche:

- Snapshots erstellen  
- Snapshots löschen  
- Anzeige von Snapshots mit Datum und Kommentar  
- GRUB manuell aktualisieren per Button  

- **Autoren:** evilware666, KTT73  
- **Version:** 2.1  
- **Letzte Änderung:** 02.04.2026  
- **Lizenz:** MIT  

---

## Voraussetzungen
- **Linux-System mit Btrfs-Dateisystem**  
- **Timeshift** installiert und einmalig eingerichtet  
- **GTK4 & Libadwaita** für die grafische Oberfläche  
- **Sudo-Rechte** für Snapshot-Operationen  

---

## Einrichtungshinweis
Vor der Nutzung Timeshift einmalig konfigurieren:
1. Alle Snapshot-Intervalle aktivieren  
2. Home-Verzeichnis **nicht** sichern (vermeidet große Snapshots)  

---

## Installation
Bei jedem veröffentlichten GitHub-Release wird automatisch ein DEB-Paket erstellt und
als Release-Datei bereitgestellt.

```bash
sudo dpkg -i guideos-snapshot-manager_2.1_all.deb
```

Oder Abhängigkeiten manuell sicherstellen:
```bash
sudo apt install python3 python3-gi python3-gi-cairo gir1.2-gtk-4.0 gir1.2-adw-1 timeshift
```

---

## Nutzung
Das Programm kann über das Anwendungsmenü oder im Terminal gestartet werden:
```bash
guideos-snapshot-manager
```

### Funktionen:
- **Systemprüfung:** Nur auf Btrfs-Systemen, nicht im Live-Modus.  
- **Authentifizierung:** Beim Start wird einmalig das Benutzerpasswort abgefragt (sudo). Es wird für die gesamte Session im Speicher gehalten.  
- **Snapshot-Typ-Legende:** Unterhalb des Hinweisbands wird angezeigt, was die Kürzel O/B/H/D/W/M bedeuten.  
- **Snapshot-Erstellung:** Eingabe eines Namens, Erstellung mit Timeshift, GRUB-Aktualisierung.  
- **Snapshot-Löschung:** Auswahl aus Liste, Bestätigung, Löschung mit Timeshift, GRUB-Aktualisierung.  
- **GRUB aktualisieren:** Manuell per Button in der Oberfläche.  

---

## Hinweise
- Snapshots werden über **Timeshift** verwaltet.  
- Nach jeder Erstellung oder Löschung wird die **GRUB-Konfiguration** automatisch aktualisiert.  
- Das Tool ist ausschließlich für **Btrfs-Systeme** geeignet.  

---

## Lizenz
Dieses Projekt steht unter der **MIT-Lizenz**.  
Freie Nutzung, Modifikation und Weitergabe sind erlaubt, solange der Lizenztext beibehalten wird.
