Hier ist der komplette, konsolidierte Ablauf, um einen Windows-Share via Kerberos und `gssproxy` dauerhaft und ohne manuelle Passwort-Eingabe auf einem Linux-Server einzubinden.

---

### Schritt 1: Software-Grundlage schaffen

Installiere die notwendigen Pakete für die SMB-Kommunikation, die Kerberos-Clients und den Proxy-Dienst.

```bash
# Für Debian/Ubuntu
sudo apt update && sudo apt install cifs-utils krb5-user gssproxy -y

# Für RHEL/CentOS
sudo dnf install cifs-utils krb5-workstation gssproxy -y

```

### Schritt 2: Kerberos konfigurieren (`/etc/krb5.conf`)

Stelle sicher, dass dein Server die Domain findet. **Wichtig:** Domänenname immer in **GROSSBUCHSTABEN**.

```ini
[libdefaults]
    default_realm = DEINE-DOMAIN.DE
    dns_lookup_kdc = true

[realms]
    DEINE-DOMAIN.DE = {
        kdc = dc01.deine-domain.de
        admin_server = dc01.deine-domain.de
    }

```

### Schritt 3: Keytab für den Benutzer erstellen

Wir erzeugen die Schlüsseldatei, die das Passwort ersetzt. Dies geschieht am besten direkt auf dem Linux-Server.

```bash
ktutil
addent -password -p dein-nutzer@DEINE-DOMAIN.DE -k 1 -e aes256-cts-hmac-sha1-96
# Passwort des AD-Benutzers eingeben
wkt /etc/smb_user.keytab
q

# Berechtigungen einschränken
chmod 600 /etc/smb_user.keytab

```

### Schritt 4: gssproxy für CIFS einrichten

Erstelle die Konfigurationsdatei `/etc/gssproxy/20-cifs.conf`, damit der Proxy weiß, dass er Anfragen des Kernels mit der Keytab bedienen soll.

```ini
[service/cifs-client]
  mechs = krb5
  cred_store = keytab:/etc/smb_user.keytab
  cred_store = ccache:FILE:/var/lib/gssproxy/clients/krb5cc_cifs
  euid = 0
  program = /usr/sbin/mount.cifs

```

Aktiviere danach den Dienst und den Kernel-Parameter:

```bash
# Kernel-Parameter für GSSAPI setzen
echo "options cifs cifs_allow_gssapi_principal=1" > /etc/modprobe.d/cifs.conf
modprobe cifs

# gssproxy neu starten
systemctl restart gssproxy
systemctl enable gssproxy

```

### Schritt 5: Den Mount in der `/etc/fstab` eintragen

Damit das Laufwerk beim Booten automatisch verbunden wird, nutze diesen Eintrag. Verwende zwingend den **FQDN** des Windows-Servers.

```text
//fileserver.deine-domain.de/share  /mnt/smb  cifs  sec=krb5,multiuser,user=dein-nutzer,noauto,x-systemd.automount 0 0

```

*Hinweis: `x-systemd.automount` sorgt dafür, dass der Mount erst ausgelöst wird, wenn tatsächlich auf das Verzeichnis zugegriffen wird – das ist im Netzwerk oft stabiler.*

### Schritt 6: Testen

Löse den Mount manuell aus:

```bash
mount /mnt/smb
ls -l /mnt/smb

```

---

### Zusammenfassung der Vorteile

* **Kein `kinit` nötig:** `gssproxy` holt sich die Tickets automatisch aus der Keytab.
* **Sicherheit:** Keine Passwörter in der `fstab` oder in Skripten.
* **Wartungsarm:** Tickets werden vom Proxy erneuert, bevor sie ablaufen.

Möchtest du, dass ich dir zeige, wie du den Zugriff für **mehrere verschiedene AD-Benutzer** auf demselben Mount-Point (Option `multiuser`) absicherst?














Der Fehler `mount error(126): Required key not available` bei einem Kerberos-Mount ist ein Klassiker. Er bedeutet vereinfacht gesagt: Der Kernel möchte den Mount durchführen, findet aber im (User-)Keyring keine gültigen Kerberos-Tickets (TGT), um sich gegenüber dem Windows-Server auszuweisen.

Obwohl `gssproxy` genau das automatisieren soll, gibt es oft kleine Fallstricke bei der Kommunikation zwischen dem Kernel, dem `request-key` System und `gssproxy`.

Hier sind die wahrscheinlichsten Ursachen und Lösungen:

---

### 1. Der `request-key` Mechanismus fehlt

Damit der Kernel weiß, dass er für CIFS-Anfragen bei `gssproxy` oder dem Keyring nachfragen soll, muss die Datei `/etc/request-key.conf` (oder ein entsprechendes File in `/etc/request-key.d/`) konfiguriert sein.

**Check:** Existiert ein Eintrag für `cifs.spnego`?
Falls nicht, erstelle oder ergänze die Datei `/etc/request-key.d/cifs.spnego.conf` mit folgendem Inhalt:

```text
create  cifs.spnego    * * /usr/sbin/cifs.upcall %k

```

Danach den Dienst neu laden: `systemctl restart request-key` (falls vorhanden) oder einfach sicherstellen, dass `cifs-utils` korrekt installiert ist.

### 2. DNS-Probleme (Reverse DNS)

Kerberos ist extrem pingelig bei Namen.

* **Problem:** Wenn du den Server via `//fileserver.deine-domain.de/share` einbindest, macht der Kernel oft einen Reverse-DNS-Lookup der IP. Wenn dieser eine andere Adresse (z. B. nur den Kurznamen) liefert, schlägt die Ticket-Anfrage fehl.
* **Lösung:** Teste in der `/etc/krb5.conf` unter `[libdefaults]` die Option:
```ini
rdns = false

```



### 3. Falscher Service Principal Name (SPN) im Ticket

Der Kernel sucht standardmäßig nach einem Ticket für `cifs/fileserver.deine-domain.de@DEINE-DOMAIN.DE`.

* Prüfe, ob dein Keytab-Eintrag wirklich zum User passt, der die Berechtigung hat.
* Wichtig: Der Hostname in der `/etc/fstab` **muss** exakt so geschrieben sein, wie er im Active Directory bekannt ist (meist FQDN).

### 4. GSSProxy "sieht" den Mount-Versuch nicht

Damit `gssproxy` den Kernel-Request abfängt, muss die Umgebungsvariable korrekt gesetzt sein (was du mit dem Kernel-Parameter in Schritt 4 versucht hast).
Prüfe mit `journalctl -u gssproxy -f`, während du den Mount-Befehl ausführst. Wenn dort **gar keine Zeilen** auftauchen, kommuniziert der Kernel nicht mit dem Proxy.

**Versuche diesen Workaround in der `/etc/gssproxy/20-cifs.conf`:**
Manchmal hilft es, den `euid` Bereich explizit zu erlauben:

```ini
[service/cifs-client]
  mechs = krb5
  cred_store = keytab:/etc/smb_user.keytab
  trusted = yes
  kernel_nfsd = no
  euid = 0

```

*Danach `systemctl restart gssproxy`.*

### 5. Keytab-Validierung

Vielleicht ist der Eintrag in der Keytab fehlerhaft (z.B. falsches Verschlüsselungsverfahren oder Passwort abgelaufen).
Testen kannst du die Keytab manuell:

```bash
kinit -kt /etc/smb_user.keytab dein-nutzer@DEINE-DOMAIN.DE

```

* Wenn das funktioniert (`klist` zeigt ein Ticket), ist die Keytab in Ordnung.
* Wenn das schon scheitert, liegt der Fehler beim Erstellen der Keytab (Schritt 3).

---

### Ein hilfreiches Diagramm zum Verständnis:

### Schneller Debug-Tipp

Versuche den Mount einmal ohne `gssproxy`, um zu sehen, ob Kerberos generell klappt:

1. `kinit dein-nutzer@DEINE-DOMAIN.DE` (Passwort manuell eingeben).
2. `mount -t cifs //fileserver/share /mnt/smb -o sec=krb5`.

Wenn das geht, liegt das Problem definitiv an der `gssproxy`-Konfiguration oder den Berechtigungen auf die `.keytab` Datei.

**Soll ich dir zeigen, wie du das Logging für den CIFS-Kernel-Client einschaltest, um die genaue Fehlermeldung im `dmesg` zu sehen?**


Um dem Fehler 126 wirklich auf den Grund zu gehen, müssen wir dem Linux-Kernel "tief in die Karten" schauen. Die Fehlermeldung auf der Konsole ist leider oft generisch, aber im Kernel-Log (dmesg) versteckt sich meist die exakte Ursache (z. B. ein abgelaufener Zeitstempel oder ein nicht gefundener SPN).

Hier ist der Ablauf, um das detaillierte CIFS-Debugging zu aktivieren:
1. Debug-Level des Kernels erhöhen

Standardmäßig ist das Logging für den CIFS-Client deaktiviert. Du kannst es temporär über das /proc-Dateisystem einschalten:
Bash

# Debug-Nachrichten einschalten
echo 1 | sudo tee /proc/fs/cifs/cifsFYI

# (Optional) Wenn du auch GSSAPI/Kerberos-Details sehen willst
echo 7 | sudo tee /proc/fs/cifs/cifsFYI

2. Den Fehler provozieren und Logs auslesen

Jetzt versuchst du den Mount erneut und schaust dir parallel oder direkt danach die letzten Zeilen des Kernelspeichers an:
Bash

# In einem zweiten Terminal-Fenster mitlaufen lassen:
sudo dmesg -w

# Oder nach dem gescheiterten Mount-Versuch:
sudo dmesg | tail -n 50

3. Worauf du in den Logs achten musst

Achte besonders auf Zeilen, die mit CIFS: oder FS-Cache: beginnen. Typische Hinweise sind:

    CIFS: VFS: Verify user has a valid krb5 ticket -> Der Kernel findet kein Ticket.

    CIFS: VFS: cifs_mount failed w/return code = -126 -> Bestätigung des Fehlers.

    GSSAPI: gss_init_sec_context failed -> Hier liegt das Problem direkt bei gssproxy oder der Keytab.

4. GSSProxy im Interaktiven Modus (Der Profi-Weg)

Wenn dmesg nicht aussagekräftig genug ist, liegt das Problem oft darin, dass gssproxy die Keytab nicht korrekt liest. Du kannst den Dienst stoppen und im Vordergrund mit Debug-Output laufen lassen:
Bash

# GSSProxy Dienst stoppen
sudo systemctl stop gssproxy

# GSSProxy manuell im Debug-Modus starten
sudo /usr/sbin/gssproxy -i -d

Versuche nun in einem anderen Tab den Mount. Im GSSProxy-Fenster siehst du jetzt exakt, ob er versucht, auf /etc/smb_user.keytab zuzugreifen und ob er den passenden "Principal" (dein Nutzername) darin findet.
5. Aufräumen (Wichtig!)

Vergiss nicht, das Debugging danach wieder auszuschalten, da deine Logs sonst extrem schnell vollgeschrieben werden:
Bash

echo 0 | sudo tee /proc/fs/cifs/cifsFYI
sudo systemctl start gssproxy

Hast du in den dmesg Ausgaben eine Zeile wie "gss_init_sec_context" oder "Status code 0xc000005e" gefunden? Das würde uns direkt zur Lösung führen.

O.k. folgende Fehlermeldung wird ausgegeben:
 Kernel doesn't support GSS-Proxy (can't open /proc/net/rpc/use-gss-proxy: 2 (No such file or directory))
 
Das ist der entscheidende Hinweis! Die Fehlermeldung verrät uns, dass dein Kernel zwar CIFS und Kerberos theoretisch beherrscht, aber die **Schnittstelle zum `gssproxy**` (das sogenannte "GSS-Proxy-Interface") nicht aktiv oder im Kernel nicht einkompiliert ist.

Bei Ubuntu 22.04 ist das Modul normalerweise vorhanden, aber oft nicht geladen oder durch eine fehlende Konfiguration blockiert.

Hier sind die Schritte, um das Interface zu aktivieren:

---

### 1. Das `auth_rpcgss` Modul laden

`gssproxy` benötigt das Kernel-Modul `auth_rpcgss`, um die Kommunikation über `/proc/net/rpc/` zu ermöglichen.

Prüfe, ob es geladen ist:

```bash
lsmod | grep auth_rpcgss

```

Falls nichts erscheint, lade es manuell:

```bash
sudo modprobe auth_rpcgss

```

### 2. Das Interface "erzwingen"

Damit die Datei `/proc/net/rpc/use-gss-proxy` erscheint, muss dem RPC-System mitgeteilt werden, dass es den Proxy nutzen soll. Dies geschieht normalerweise automatisch durch den Start von `gssproxy`, kann aber manuell angestoßen werden:

```bash
echo 1 | sudo tee /proc/net/rpc/use-gss-proxy

```

*Falls dieser Befehl mit "No such file or directory" fehlschlägt, ist das Modul `auth_rpcgss` nicht korrekt aktiv.*

### 3. Dauerhafte Lösung (Konfiguration)

Damit das nach einem Neustart weiterhin funktioniert, erstelle eine Datei für die Kernel-Module:

```bash
# Modul beim Booten laden
echo "auth_rpcgss" | sudo tee /etc/modules-load.d/gssproxy.conf

# Parameter setzen
echo "options auth_rpcgss use_gss_proxy=1" | sudo tee /etc/modprobe.d/auth_rpcgss.conf

```

### 4. Den Dienst-Status prüfen

Stelle sicher, dass `gssproxy` auch wirklich läuft und nicht wegen der fehlenden Datei abgebrochen ist:

```bash
sudo systemctl restart gssproxy
sudo systemctl status gssproxy

```

---

### Warum passiert das?

Der `gssproxy` fungiert als Vermittler zwischen dem Kernel (der im "Kernel-Space" keine komplexen Kerberos-Bibliotheken hat) und dem User-Space (wo deine Keytab liegt). Wenn die "Tür" (`/proc/net/rpc/use-gss-proxy`) zwischen diesen beiden Welten nicht existiert, kann der Kernel den Proxy nicht fragen und bricht mit `error 126` ab.

---

### Teste es jetzt erneut

Sobald die Datei `/proc/net/rpc/use-gss-proxy` existiert und eine `1` enthält, versuche den Mount noch einmal:

```bash
sudo mount /mnt/smb

```

**Kleiner Tipp am Rande:** Falls du in einer **virtuellen Maschine (z.B. LXC-Container unter Proxmox)** arbeitest, könnte es sein, dass der Host den Zugriff auf diese Kernel-Parameter einschränkt. Ist das bei dir der Fall?


Ich denke gssproxy sucht im falschen credential cache:
är 05 23:19:18 VM004 cifs.upcall[3114]: get_existing_cc: default ccache is FILE:/tmp/krb5cc_0
Mär 05 23:19:18 VM004 cifs.upcall[3114]: check_service_ticket_exists: unable to get client principal from cache: No credentials cache found (filename: /tmp/krb5cc_0)
Mär 05 23:19:18 VM004 cifs.upcall[3114]: get_tgt_time: unable to get principal
Mär 05 23:19:18 VM004 cifs.upcall[3114]: main: valid TGT is not present in credential cache
Mär 05 23:19:18 VM004 cifs.upcall[3114]: krb5_get_init_creds_keytab: -1765328203
Mär 05 23:19:18 VM004 cifs.upcall[3114]: Exit status 1


Volltreffer! Deine Analyse ist absolut korrekt. Das Log zeigt, dass der `cifs.upcall` (das Programm, das die Kerberos-Tickets für den Kernel besorgt) verzweifelt unter `/tmp/krb5cc_0` sucht. Das ist der Standard-Pfad für den User `root` (UID 0).

Da du aber `gssproxy` nutzt, sollte `cifs.upcall` eigentlich gar nicht erst versuchen, eine Datei in `/tmp` zu finden, sondern die Anfrage direkt an den Proxy-Socket weiterleiten.

Hier sind die drei Schritte, um das geradezubiegen:

---

### 1. Den Credential Cache Pfad in gssproxy korrigieren

In deiner `/etc/gssproxy/20-cifs.conf` hast du diesen Pfad angegeben:
`ccache:FILE:/var/lib/gssproxy/clients/krb5cc_cifs`.

Der `cifs.upcall` schaut aber standardmäßig woanders nach. Damit die Kommunikation funktioniert, muss die Umgebungsvariable für den Cache-Pfad innerhalb des Proxys oft explizit gesetzt oder der Standard-Mechanismus erzwungen werden.

Ändere deine `/etc/gssproxy/20-cifs.conf` wie folgt ab:

```ini
[service/cifs-client]
  mechs = krb5
  cred_store = keytab:/etc/smb_user.keytab
  # Wichtig: Wir nutzen einen Pfad, den gssproxy verwalten kann
  cred_store = ccache:FILE:/var/lib/gssproxy/clients/krb5cc_cifs
  euid = 0
  program = /usr/sbin/mount.cifs
  # Diese Zeilen hinzufügen:
  allow_any_uid = yes
  trusted = yes

```

### 2. Die Brücke schlagen: `/etc/request-key.d/`

Der `cifs.upcall` muss wissen, dass er GSS-Proxy nutzen soll. Wenn er einfach nur gestartet wird, sucht er "klassisch" nach Files. Wir müssen ihm sagen, dass er den Proxy-Request-Modus nutzen soll.

Passe den Aufruf in deiner `/etc/request-key.d/cifs.spnego.conf` (oder `/etc/request-key.conf`) an:

```text
# Ersetze die alte Zeile durch diese:
create cifs.spnego * * /usr/sbin/cifs.upcall -t %k

```

*Das Flag `-t` ist hier entscheidend. Es bewirkt, dass der Upcall versucht, den Principal aus dem Keyring zu holen, was den GSS-Proxy triggert.*

### 3. Den Kerberos "Environment" Hint setzen

Der Fehler `krb5_get_init_creds_keytab: -1765328203` bedeutet "Keytab contains no suitable keys for principal". Das liegt oft daran, dass der Upcall nicht weiß, für welchen User er in der Keytab suchen soll.

In deiner `/etc/fstab` steht `user=dein-nutzer`. Stelle sicher, dass:

1. In der Keytab der Principal exakt so steht: `dein-nutzer@DEINE-DOMAIN.DE` (Großschreibung beachten!).
2. Du in der `/etc/fstab` eventuell den Domain-Teil explizit mitgibst: `user=dein-nutzer@DEINE-DOMAIN.DE`.

---

### Test-Reihenfolge nach den Änderungen:

1. **Verzeichnis erstellen:** `mkdir -p /var/lib/gssproxy/clients/`
2. **Rechte prüfen:** `chmod 700 /var/lib/gssproxy/clients/`
3. **Dienste Neustarten:**
```bash
systemctl restart gssproxy
# Falls vorhanden (meistens nicht nötig, aber sicher ist sicher)
keyctl purge user

```


4. **Mounten:** `mount /mnt/smb`

### Was sagt `klist -ke /etc/smb_user.keytab`?

Wenn du diesen Befehl ausführst, wird dir der Inhalt deiner Keytab angezeigt. Steht dort exakt der Name drin, den du auch in der `fstab` verwendest? Wenn dort z.B. `HOST/vm004...` steht, dein Mount aber als `dein-nutzer` erfolgt, finden sie nicht zueinander.

**Soll ich dir zeigen, wie du die Keytab so erweiterst, dass sie sowohl für den User als auch für den Host-Account funktioniert?** (Oft ist es einfacher, den Host-Account des Linux-Servers im AD für den Mount zu nutzen).

Gute Entscheidung. Wenn man einen Linux-Server dauerhaft in eine Windows-Umgebung integriert, ist es oft sauberer, das **Computer-Konto** des Linux-Servers selbst für den Mount zu nutzen, anstatt ein persönliches Benutzer-Passwort in einer Keytab zu "vergraben".

Das hat den Vorteil, dass kein Passwort abläuft und der Mount völlig unabhängig von menschlichen Benutzern funktioniert.

### Schritt 1: Das Computer-Konto im AD vorbereiten

Damit der Linux-Server sich als "Host" ausweisen kann, muss er im Active Directory bekannt sein. Falls der Server bereits per `Samba` oder `SSSD` in der Domain ist, hast du vermutlich schon eine `/etc/krb5.keytab`.

Falls nicht, kannst du das Computer-Konto (z.B. `VM004$`) nutzen. In der Keytab muss der Principal `host/VM004.DEINE-DOMAIN.DE@DEINE-DOMAIN.DE` vorhanden sein.

### Schritt 2: Die Keytab für Host-basierten Zugriff erweitern

Wir fügen den Host-Principal zur bestehenden Keytab hinzu (oder nutzen die Standard-System-Keytab).

Prüfe zuerst, was aktuell drin ist:

```bash
klist -ke /etc/smb_user.keytab

```

Wenn du beim User-Account bleiben willst, diesen aber für `gssproxy` "sichtbar" machen möchtest, stelle sicher, dass der Name in der `/etc/fstab` exakt mit dem in der Keytab übereinstimmt.

### Schritt 3: Die ultimative `gssproxy` Konfiguration (Multi-Principal)

Damit `gssproxy` nicht nur nach einem speziellen File sucht, sondern flexibel auf die Keytab zugreift, optimieren wir die `/etc/gssproxy/20-cifs.conf`:

```ini
[service/cifs-client]
  mechs = krb5
  # Wir erlauben dem Proxy, in der Standard-System-Keytab UND deiner speziellen zu suchen
  cred_store = keytab:/etc/smb_user.keytab
  cred_store = keytab:/etc/krb5.keytab
  cred_store = ccache:FILE:/var/lib/gssproxy/clients/krb5cc_cifs
  
  # Wichtig: Der Proxy muss Anfragen vom Kernel-UID 0 (root) akzeptieren
  euid = 0
  program = /usr/sbin/mount.cifs
  
  # Erlaubt dem Proxy, Tickets im Namen des Kernels zu holen
  trusted = yes
  kernel_nfsd = no

```

### Schritt 4: Der `fstab` Eintrag für den Host-Account

Wenn du das Computer-Konto nutzt, ändert sich die `sec` Option leicht. Da der Kernel nun weiß, dass er `gssproxy` fragen soll, reicht oft:

```text
//fileserver.deine-domain.de/share  /mnt/smb  cifs  sec=krb5,multiuser,noauto,x-systemd.automount 0 0

```

*Hinweis: Wenn du `multiuser` nutzt, wird der Mount initial mit dem Maschinen-Konto (oder dem User aus der Keytab) durchgeführt. Jeder weitere User, der auf den Ordner zugreift, muss dann sein eigenes `kinit` gemacht haben.*

### Schritt 5: Den Credential-Cache "leeren"

Da wir vorher Fehler hatten, hängen eventuell noch kaputte "Tokens" im Keyring des Kernels. Räume diese einmalig auf:

```bash
# Löscht alle Keys im Session-Keyring
sudo keyctl clear @s
# Neustart des Proxys
sudo systemctl restart gssproxy

```

### Zusammenfassung der Fehlerbehebung

Der Fehler `Required key not available` verschwindet, wenn:

1. `auth_rpcgss` geladen ist (hast du erledigt).
2. `/proc/net/rpc/use-gss-proxy` den Wert `1` enthält (hast du erledigt).
3. `cifs.upcall` mit dem Parameter `-t` aufgerufen wird (Schritt 2 meiner letzten Antwort).
4. Der Principal in der Keytab **exakt** (inkl. Groß-/Kleinschreibung) zum User in der `fstab` passt.

**Soll ich dir zeigen, wie du mit dem Befehl `kvno` prüfst, ob der Linux-Server überhaupt berechtigt ist, ein Ticket für den Fileserver anzufragen?** (Das schließt Probleme mit der Zeit-Synchronisation oder gesperrten AD-Konten aus).





echo "options cifs cifs_allow_gssapi_principal=1" | sudo tee /etc/modprobe.d/cifs.conf
sudo modprobe -r cifs && sudo modprobe cifs



Methode 2: Dauerhaftes Logging via Systemd

Wenn du den Dienst lieber im Hintergrund laufen lassen, aber die Logs in journalctl sehen willst, musst du die Service-Datei anpassen.

    Systemd-Override erstellen:
    Bash

    sudo systemctl edit gssproxy

    Folgenden Inhalt einfügen (zwischen die Kommentarlinien):
    Ini, TOML

    [Service]
    ExecStart=
    ExecStart=/usr/sbin/gssproxy -D --debug-level=11

    (Hinweis: Die leere ExecStart= Zeile ist wichtig, um den alten Befehl zu löschen.)

    Speichern und Dienst neu starten:
    Bash

    sudo systemctl daemon-reload
    sudo systemctl restart gssproxy

    Logs live verfolgen:
    Bash

    sudo journalctl -u gssproxy -f