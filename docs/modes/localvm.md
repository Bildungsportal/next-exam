# Prüfungsmodus Lokale VM

Im Modus **LocalVM** läuft die Prüfung in einer **lokalen virtuellen Maschine (QEMU)** direkt auf dem Schüler:innen-Gerät. Die Lehrkraft stellt ein vorbereitetes VM-Image (QCOW2) bereit; die Schüler:innen arbeiten im Vollbild in der VM.

!!! warning "Übertragungszeit einplanen"
    VM-Images sind groß und die Übertragung an die Schüler:innen-Geräte kann entsprechend lange dauern. Das Bereitstellen bzw. Herunterladen der VM-Disk muss daher unbedingt **im Vorfeld der Prüfung** erledigt werden, nicht erst am Prüfungstag.

## Lehrkraft

### Voraussetzungen

- **QEMU** muss auf dem Teacher-Gerät als System-Installation vorhanden sein. Fehlt QEMU, zeigt Next-Exam den Dialog „QEMU nicht gefunden“ mit Link zur Download-Seite.
- Unter **Windows** nutzt LocalVM QEMU mit **WHPX**; dafür muss das Windows-Feature „Hypervisor Platform“ aktiviert sein:

    ```powershell
    Enable-WindowsOptionalFeature -Online -FeatureName HypervisorPlatform -All
    ```

    (PowerShell als Administrator, danach ggf. Neustart.)

### Konfiguration

1. Prüfungsmodus **LocalVM** wählen und das VM-Basisimage (QCOW2) festlegen. Das Image wird den Schüler:innen zum Download angeboten; Größe bzw. SHA-256-Prüfsumme dienen der Integritätsprüfung auf Schüler:innen-Seite.
2. **VM booten:** Die Lehrkraft kann die VM zur Kontrolle oder Vorbereitung selbst starten:
    - **Unveränderlich:** Boot über ein Overlay-QCOW2 – die Basis-Disk bleibt unberührt.
    - **Anpassbar:** Boot direkt von der Basis-Disk – die VM wird dadurch verändert und muss anschließend neu ausgerollt werden (Größe/SHA-256 ändern sich).
    - Die Anzeige erfolgt per **VNC** (ein externer Viewer wird geöffnet).
3. **VM-Auflösung (Student VNC):** Auswahl der Anzeigeauflösung für die Schüler:innen (1920×1080 Standard, außerdem 1680×1050, 1440×900, 1280×700, 1024×768).

## Schüler:in

Auch am Schüler:innen-Gerät muss **QEMU installiert** und die **Hardware-Virtualisierung** (Intel VT-x bzw. AMD-V) im BIOS/UEFI aktiviert sein; andernfalls erscheinen entsprechende Hinweisdialoge. Vor dem Start führt Next-Exam eine **Systemprüfung** zur Kompatibilität durch.

Ablauf beim Absichern:

1. **VM-Disk beziehen:** Falls noch nicht vorhanden, wird die VM-Disk über **„VM von Teacher holen“** heruntergeladen oder über **„Dateisystem durchsuchen…“** aus einer lokalen QCOW2-Datei importiert.
2. **Integritätsprüfung:** Dateigröße bzw. SHA-256 des Basisimages werden gegen die Lehrkraft-Vorgabe geprüft (kann einige Minuten dauern). Weicht der Hash ab, bleibt der Zugriff gesperrt und die Lehrkraft wird informiert.
3. **VM-Start:** Die VM startet und wird im Vollbild per VNC angezeigt („Status: startet …“ → „Status: läuft“). Bei Verbindungsfehlern versucht Next-Exam automatisch eine Neuverbindung.

Innerhalb der VM steht ein Austauschordner bereit, über den Arbeitsdateien mit dem Prüfungsordner synchronisiert und an die Lehrkraft übertragen werden.

!!! info "Änderungen an der VM während der Erstellung"
    Das macht die autounattend.xml mit den Skripten auf autounattend.iso (Stand main):

    **Setup-Phase (WinPE)**
    • Setup-Sprache de-DE, Gebietsschema, Tastatur und Benutzerformat de-AT
    • Lädt die VirtIO-Treiber viostor (Festplatte) und NetKVM (Netzwerk) von Laufwerk D:, E: oder F:
    • Löscht Disk 0 komplett und legt eine einzige NTFS-Partition „Windows" an, aktiv, über die ganze Platte
    • EULA wird automatisch akzeptiert, Name admin, Organisation home
    • Öffentlicher Education-GVLK-Key: wählt die Edition Win 11 Education und überspringt die Key-Abfrage
    • Setzt die Registry-Schalter unter LabConfig: BypassTPMCheck, BypassSecureBootCheck, BypassRAMCheck und BypassCPUCheck
    
    **Specialize-Phase**
    • Installiert NetKVM und viogpudo (VirtIO-Grafik) von D:, E: oder F:
    
    **OOBE**
    • Lokaler Admin admin mit Passwort admin, Autologon (LogonCount 999)
    • Alle OOBE-Seiten werden übersprungen: EULA, Online-Konto, WLAN. Datenschutz-Frage mit ProtectYourPC=3, also keine empfohlenen Einstellungen Zeitzone W. Europe, Computername WIN11VM
    
    **Erste Anmeldung (FirstLogonCommands, in dieser Reihenfolge)**
    1. Sucht viogpudo auf allen Laufwerken (w11, w10, 2k25) und installiert ihn per pnputil
    2. Performance-Optik: VisualFX „beste Leistung", Transparenz aus, Fenster-, Minimier- und Taskleisten-Animationen aus, Fensterinhalt beim Ziehen aus, Listen-Alpha aus, Chat-Symbol (TaskbarMn) aus. Energieplan „Höchstleistung"
    3. Kein Hintergrundbild, nur Volltonfarbe 50 70 90. Zusätzlich per Policy das Wallpaper auf leer gesetzt
    4. Startet setup-rclone.cmd von der ISO, mit erhöhten Rechten (siehe unten)
    5. net accounts /maxpwage:unlimited: lokale Passwörter laufen nie ab
    6. powercfg /h off: kein Ruhezustand und kein Fast Startup, damit Overlay-Boots kalt starten
    7. echo NXE-INSTALL-DONE>COM1:  Fertig-Marker für den Lehrer-Host über die serielle Schnittstelle. Muss der letzte Befehl bleiben
    
    **setup-rclone.cmd**
    • Kopiert rclone.exe und serve-rclone.cmd nach C:\ProgramData\NextExam
    • Gibt der Gruppe Benutzer Ändern-Rechte auf diesen Ordner, wegen rclone.log
    • Firewall-Regel „NextExam-WebDAV": TCP 1900 eingehend erlaubt, für alle Profile
    • Autostart über den HKLM-Run-Eintrag NextExamRcloneServe (versteckte PowerShell)
    • Geplante Aufgabe NextExam-RcloneServe: bei der Anmeldung, als admin, höchste Rechte, 30 s Verzögerung. Wird sofort einmal gestartet Log nach C:\Windows\Temp\nextexam-setup.log
    
    **serve-rclone.cmd (läuft bei jedem Login)**
    • Liest das WebDAV-Passwort aus der SMBIOS-Seriennummer NXEWD-<hex>, die der Host pro Sitzung setzt. Ohne dieses Präfix wartet das Skript und versucht es alle 5 s neu
    • Legt bei Bedarf C:\Users\admin\Desktop\NEXT-EXAM-STUDENT an
    • rclone serve webdav auf diesem Ordner, Port :1900, User nxe, Dir-Cache 1 s