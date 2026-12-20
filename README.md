# GuideOS Snapshot-Manager

## Übersicht
Der **GuideOS Snapshot-Manager** ist ein GTK4/Libadwaita-basiertes GUI-Frontend für **Timeshift**.  
Es ermöglicht die komfortable Verwaltung von Snapshots über eine moderne grafische Oberfläche:

- Snapshots erstellen  
- Snapshots löschen  
- Anzeige von Snapshots mit Datum und Kommentar  
- GRUB manuell aktualisieren per Button  

- **Autoren:** evilware666, KTT73  
- **Version:** 2.2
- **Letzte Änderung:** 20.12.2026
- **Lizenz:** MIT  

---

## Voraussetzungen
- **Linux-System mit Btrfs-Dateisystem**  
- **Timeshift** installiert und einmalig eingerichtet  
- **GTK4 & Libadwaita** für die grafische Oberfläche  
- **PolicyKit (`pkexec`)** für Snapshot-Operationen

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
sudo apt install ./guideos-snapshot-manager_2.2_all.deb
```

APT installiert dabei verfügbare fehlende Abhängigkeiten automatisch. Auf
aktuellen Debian-Systemen lassen sie sich auch manuell installieren:
```bash
sudo apt install pkexec python3 python3-gi python3-gi-cairo gir1.2-gtk-4.0 gir1.2-adw-1 timeshift
```

---

## Nutzung
Das Programm kann über das Anwendungsmenü oder im Terminal gestartet werden:
```bash
guideos-snapshot-manager
```

### Funktionen:
- **Systemprüfung:** Nur auf Btrfs-Systemen, nicht im Live-Modus.  
- **Authentifizierung:** Beim Start wird einmalig die Administrator-Authentifizierung über PolicyKit angefordert. Der Hilfsprozess bleibt bis zum Schließen der Anwendung aktiv; weitere Aktionen benötigen keine erneute Passwortabfrage. Das Passwort wird nicht von der Anwendung gespeichert.
- **Snapshot-Typ-Legende:** Unterhalb des Hinweisbands wird angezeigt, was die Kürzel O/B/H/D/W/M bedeuten.  
- **Snapshot-Erstellung:** Eingabe eines Namens, Erstellung mit Timeshift, GRUB-Aktualisierung.  
- **Snapshot-Löschung:** Auswahl aus Liste, Bestätigung, Löschung mit Timeshift, GRUB-Aktualisierung.  
- **GRUB aktualisieren:** Manuell per Button in der Oberfläche.  
- **Status:** Laufende Aktionen, Fortschritt, Befehlsausgaben und Fehler erscheinen im ausklappbaren Statusbereich des Hauptfensters. Er ist beim Start zugeklappt; die Trennlinie zur Snapshot-Liste lässt sich verschieben.

---

## Hinweise
- Snapshots werden über **Timeshift** verwaltet.  
- Die GTK-Oberfläche läuft weiterhin als normaler Benutzer. Nur der eng begrenzte Hilfsprozess für Timeshift und GRUB wird über `pkexec` mit Administratorrechten gestartet.
- Der Hilfsprozess wird beim Schließen beendet. Falls er unerwartet beendet wird, muss die Anwendung für eine erneute Authentifizierung neu gestartet werden.
- Nach jeder Erstellung oder Löschung wird die **GRUB-Konfiguration** automatisch aktualisiert.  
- Das Tool ist ausschließlich für **Btrfs-Systeme** geeignet.  

---

## Lizenz
Dieses Projekt steht unter der **MIT-Lizenz**.  
Freie Nutzung, Modifikation und Weitergabe sind erlaubt, solange der Lizenztext beibehalten wird.
