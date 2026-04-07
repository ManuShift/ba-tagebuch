# Tagebuch der Loganalyse (loglive01)

## 03.03.2026
- BA von Peter Sammler lesen und Live-System verstehen
- ggfs. Probleme erkennen, warum System aktuell nicht funktioniert
- Login-Problem identifizieren
  
-----------

# 04.03.2026
- Einarbeitung vim
- Lesen BA Peter Sammler
- Code verstehen
- seit dem 10.05.2024 werden keine logs mehr geschrieben
- keine Datenbanken unter /var/lib/awstats
-  /var/log/apache2t3live/t3live-access.log exitiert nicht

----

# 05.03.2026
- Fehler bei getLDAPname($user) // inc/include.php
    => $sr = ldap_search($ds, LDAP_BASE, "(&(uid=$uid)(utueService=TYPO3-BE$0x0000))");
- Fehler beim aufruf der REST-API: http://10.23.20.79/restservice.php?function=getUserInfo&parameters

----
# 06.03.2026
- Neues Benutzer-Rollen Konzept erstellen
- REST-API wahrscheinlich nicht mehr nötig (?)

-----

# 07.03.2026
- neuer BackendUser:
  - name: Emanuel
  - pw: adminlogpw

--------------

# 08.03.2026

- get_user_sections-dummy erstellt
- als admin eine statistik erstellt und sie dem user zxozt17 zugeteilt
- angelegte Statistik wird gelistet, allerdings erscheint beim Aufrufen der Statistik ein leeres Dokument
- backend-code nachvollziehen
  - statistik wird nicht richtig angelegt => keine Ausgabe im Frontend
  - Grund: fehlende t3live server logs
  - 
--------------

# 10.03.2026

- Versuch statistictool lokal zu bearbeiten um Editoren verwenden zu können
- Da die Anwednung eng mit der Serverumgebung verbunden ist (fcgi, mysql, skripte, logs, etc.), macht es wenig sinn lokal zu arbeiten
- Überlegung mittels SSHFS lokal zu arbeiten, ist aber aus Sicherheitsgründen eher keine Option
- Git scheint für die entwicklung auch nicht die beste option zu sein, da ich darauf angewiesen bin nach jedem speichern die Änderung direkt auf dem Server zu haben um die Anwendung im Browser überpüfen zu können

--------------

# 12.03.2026

- Beginn Einarbeitung Docker um lokale Entwicklungsumgebungs aufzusetzen.

--------------

# 13.03.2026

- Einarbeitung Docker 
  - Images, Container, Volumes, Services, Swarm

-------------

# 14.03.2026
- Konzeption und Implementierung lokale Docker-Entwicklungsumgebung
  - statistictool scp nach /home/manu/devenv
  - statistictool_backup.sql scp /home/manu/devenv/statistictool_db

- Komponenten:
  - Apache2 unter Debian12 (erledigt)
  - MySql (erledigt)
  - LDAP (problem mit der Verbindung)

- LDAP-Anbindung nicht möglich => Clon entwerfen ?

- Aufbau der bisherigen Applikation 
  - *Shell-Skripte:      /usr/local/bin/statistic*
  - **configs:           /etc/statistic/default.conf**
  - *awstats-confgs:     /etc/awstats*
  - **awstats-resources: /usr/share/awstats**
  - *Webinterface:       /var/www*
  - **Analyse-db-files:  /var/lib/awstats**
  - *p3rl-skript:        /usr/lib/cgi-bin*
  - **html-stats:        /var/www/stats** 



------------


# 15.03.2026

- **Überlegungen bzgl. Analysetool:**
  - *Überlegung auf GoAccess umzusteigen*
    - macht nicht all zu viel Sinn, da wir die Vorteile der Live-Statistik nicht nutzen könnten
  - *AWStats voraussichtlich weiter verwenden*
    - Funktionalität um KI-Bot Tracking erweitern


- **Testumgebung mittels Claude generieren lassen, um die jeweiligen tools zu testen**
  - *AWStats:*
    - AWStats erkennt KI-Bots nicht namentlich — sie landen im Sammeleintrag Unknown robot identified by bot
    - interne identifikation von awstats bzgl. bots unter /usr/share/awstats/lib/robots.pm
    - ![alt text](awstats_bot_log.png)
    - Core-Files:
      /usr/share/awstats/
      ├── lib/
      │   ├── robots.pm        ← Bot-Datenbank
      │   ├── browsers.pm      ← Browser-Erkennung
      │   ├── os.pm            ← Betriebssystem-Erkennung
      │   └── ...
      ├── wwwroot/
      │   ├── cgi-bin/
      │   │   └── awstats.pl   ← Hauptskript
      │   ├── icon/            ← Icons für die Web-UI
      │   └── css/
      └── docs/                ← Dokumentation
    - Möglichkeit Bots in /usr/share/awstats/lib/robots.pm manuell einzupflegen (?)
    - Auf Basis dessen könnten sich ExtraSections in der config für eigene Statistiken erstellen
    - *Matomo*
    - Clientseitig grundsätzlich schwierig, da KI-Bots kein Javascript tracking ausführen
    - Matomo bietet Plugins, wleches menschliche vs. ai-agents zugriffe vergleicht
      - **AI Chatbot: nutzergesteuert, Referrer-basiert**
        - Verfolgen und analysieren Sie Besuche von KI-Chatbots wie ChatGPT-User und ähnlichen Diensten. Dieses Plugin hilft Ihnen dabei, zu verstehen, wie KI-gesteuerte Tools mit Ihrer Website interagieren, indem es von Bots ausgelöste Anfragen protokolliert und auswertet. 
      - **AI Agents:  autonom, UA-basiert**
        - Berichte über die Aktivität von KI-Agenten. 
      - ![alt text](chatbot_vs_agent.png)
    - ![alt text](matomo-ai-feature.png)
    - Matomo schreibt dazu folgendes innerhalb des Features:
  
      **Wie kann mir die Berichtsseite „KI-Assistenten → Übersicht“ helfen?**

      **Die Übersichtsseite „AI-Assistenten“ bietet Einblicke in den Website-Traffic, der von KI-Assistenten wie ChatGPT und anderen auf großen Sprachmodellen basierenden Assistenten stammt. Diese Berichte erfassen wichtige Kennzahlen, darunter die Anzahl der von diesen Bots gestellten Anfragen, die Seiten und Dokumente, auf die sie zugreifen, sowie auftretende Fehler. Sie bieten zudem detaillierte Aufschlüsselungen, aus denen hervorgeht, welche Bots bestimmte Seiten-URLs besuchen. So können Sie besser verstehen, wie KI-Assistenten mit Ihren Inhalten interagieren, und Möglichkeiten identifizieren, die Sichtbarkeit und Zugänglichkeit für KI-gesteuerte Nutzer zu verbessern. Es ist wichtig zu beachten, dass keine dieser Seiten tatsächlich von Menschen auf herkömmliche Weise aufgerufen wurde – alle Anfragen stammen von KI-Assistenten, die Inhalte automatisch abrufen**

      **Derzeit umfassen diese Berichte ausschließlich Anfragen von KI-Bots, die kein JavaScript ausführen. Sie enthalten keinen Traffic von KI-Crawlern, die zum Trainieren von KI-Modellen verwendet werden, oder von KI-Agenten, die JavaScript ausführen können.**

    - folgende Methoden bietet Matomo an:
      - ![alt text](matomo-ai-tracking-methods.png)
      - *Wordpress:* 
        - Die WordPress-Integration fügt eine kleine Schnittstelle hinzu, die Signale des KI-Chatbots an Matomo sendet. Da der Tracker extern verwaltet wird, ist die README-Datei die maßgebliche Quelle für die aktuellen Schritte.
      - *Cloudflare:*
        - **Schritt-für-Schritt-Anleitung**

          **Diese Integration nutzt einen Cloudflare Worker, der Anfragen an Ihren Origin weiterleitet und Matomo-Hits asynchron übermittelt, ohne die Antworten zu verzögern. Der Tracker-Code wird extern verwaltet; befolgen Sie daher die Anweisungen im README des Repositorys für die aktuellen Einrichtungs- und Bereitstellungsdetails.**

          **1.  Stellen Sie den Worker (Node.js) bereit und geben Sie Ihre Matomo-URL und Site-ID ein.** 
          **2.  Fügen Sie den Worker Ihrer Zone oder Route hinzu, damit er inline mit den Anfragen ausgeführt wird.**
          **3.  Überprüfen Sie die Einrichtung, indem Sie sicherstellen, dass AI-Chatbot-Hits in den Tracking-Berichten angezeigt werden.**
      - *Amazon CloudFront*
        - **Schritt-für-Schritt-Anleitung**

          **Diese Integration nutzt eine AWS Lambda-Funktion, die Amazon CloudFront-Zugriffsprotokolle aus S3 ausliest und Matomo-Hits in Stapeln übermittelt. Der Tracker-Code wird extern verwaltet; befolge daher die Anweisungen im README des Repositorys für die aktuellen Einrichtungs- und Bereitstellungsdetails.**

         **1.  Stellen Sie die Lambda-Funktion (Node.js) bereit und geben Sie Ihre Matomo-URL sowie Ihre Site-ID ein.**
         **2.  Fügen Sie einen S3-Trigger für Amazon CloudFront-Protokollobjekte hinzu (z. B. „ObjectCreated“ für .gz-Protokolle).**
         **3.  Überprüfen Sie die Einrichtung, indem Sie sicherstellen, dass AI-Chatbot-Hits in den Tracking-Berichten angezeigt werden.**

      - *HTTP Tracking API*
        - **Mit der HTTP-Tracking-API können Sie Anfragen an KI-Chatbots direkt nachverfolgen, wenn Sie eine benutzerdefinierte Integration benötigen. Beginnen Sie mit der Wissensdatenbank zur Tracking-API und nutzen Sie die Referenz zur HTTP-Tracking-API, um sich über die neuesten Parameter und Verhaltensweisen bei der Bot-Nachverfolgung zu informieren.**
      
      - *Matomo anfragen* ARA4 57XJ FH62 IJQX
        - https://matomo.org/support/?mtm_campaign=Matomo_App&mtm_source=Matomo_App_OnPremise&mtm_medium=App.BotTracking.getTrackingMethodsForSite
      - Mehr Infos: https://matomo.org/changelog/matomo-5-8-0/
      - Matomo besitzt zudem ein Plugin welches Logfiles analysieren kann

---

# 16.03.2026

- *Webalizer:*
  - wird seit 2013 nicht mehr weiter entwickelt
  - nicht erweiterbar 
  - erkennt User Agents
    -![alt text](webalizer_ua_stats.png)
  - Innerhalb von Webalizer keine Klassifikation von AI-Bots möglich
  - Statistiken: https://support.artfiles.de/Statistiken_(Webalizer)

---

# 17.03.2026

- **Klassifikationen von KI-Bot Zugriffen**
  - Kategorie 1 — Ehrliche AI-Crawler (UA eindeutig)
    - *GPTBot, ClaudeBot, PerplexityBot, Amazonbot, CCBot, Google-Extended, anthropic-ai*
      *UA-String enthält Bot-Namen · robots.txt wird respektiert · erkennbar per Regex*
      *Erkennungsrate: ~100% · kein Behavioral Scoring nötig*
    - Wird von dem jeweiligen LLM-Unternehmen gesendet
    - **ChatGPT Bot**
      - 134.122.11.1 - - [18/Mar/2026:14:22:01 +0100] "GET /einrichtungen/bibliothek/ HTTP/1.1" 200 4821 "-" "Mozilla/5.0 AppleWebKit/537.36 (compatible; GPTBot/1.0; +https://openai.com/gptbot)"
    - **ClaudeBot**
      - 134.122.11.2 - - [18/Mar/2026:14:22:05 +0100] "GET /forschung/projekte/ HTTP/1.1" 200 3102 "-" "Mozilla/5.0 (compatible; ClaudeBot/1.0; +https://anthropic.com/claudebot)"
    - **CCBot (Common Crawl)**
      - 134.122.11.3 - - [18/Mar/2026:14:22:09 +0100] "GET /studium/ HTTP/1.1" 200 5500 "-" "CCBot/2.0 (https://commoncrawl.org/faq/)"
  - Kategorie 2 — AI Agents mit UA-Hinweis
    - *ChatGPT-User, Claude-User, Perplexity-User · handeln im Auftrag eines Nutzers*
      *UA enthält "-User" · einzelne gezielte Requests · kein Massen-Crawling*
      *Erkennungsrate: ~90% · UA-Match reicht meist*
    - Wird von AI-Usern losgeschickt (z.B. ChatGPT-Anfrage)
    - **ChatGPT live browsing**
      - 85.214.33.1 - - [18/Mar/2026:14:30:00 +0100] "GET /aktuelles/pressemitteilung-123/ HTTP/1.1" 200 8200 "https://www.google.com/" "Mozilla/5.0 (compatible; ChatGPT-User/1.0; +https://openai.com/bot)"
    - **Perplexity live search**
      - 85.214.33.2 - - [18/Mar/2026:14:30:05 +0100] "GET /forschung/sonderforschungsbereiche/ HTTP/1.1" 200 6100 "-" "Mozilla/5.0 (compatible; PerplexityBot/1.0; +https://perplexity.ai)"
  - Kategorie 3 — Stealth Bots (behavioral erkennbar)
    - *Chrome/Firefox UA · kein Cookie · kein Referrer · keine Assets · gleichmäßiges Timing*
      *systematische URL-Muster · hohes Request-Volumen · Behavioral Score > 0.7*
      *Erkennungsrate: ~60–75% · Behavioral Scoring zwingend nötig*
      *Klassische Vertreter: Common Crawl Stealth-Varianten, undokumentierte Scraper*
    - **50 Requests in 50 Sekunden, exakt 1.0s Abstand, nie ein Asset**
      - 91.108.4.1 - - [18/Mar/2026:15:00:01 +0100] "GET /einrichtungen/ HTTP/1.1" 200 3200 "-" "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 Chrome/120.0.0.0 Safari/537.36"
      - 91.108.4.1 - - [18/Mar/2026:15:00:02 +0100] "GET /einrichtungen/bibliothek/ HTTP/1.1" 200 4100 "-" "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 Chrome/120.0.0.0 Safari/537.36"
      - 91.108.4.1 - - [18/Mar/2026:15:00:03 +0100] "GET /einrichtungen/bibliothek/oeffnungszeiten/ HTTP/1.1" 200 2900 "-" "Mozilla/5.0 ..."
  - Kategorie 4 — Hochentwickelte AI Agents (kaum erkennbar)
    - *Vollständiger Browser-UA · Cookies · Assets · zufällige Pausen · Referrer vorhanden*
      *Playwright/Puppeteer headless · verhält sich wie echter Einzelnutzer*
      *Erkennungsrate: <20% rein log-basiert · nur Cross-Server-Korrelation hilft*
    - **Sieht aus wie ein Mensch — ist aber keiner**
      - 134.2.88.1 - - [18/Mar/2026:16:10:00 +0100] "GET /forschung/ HTTP/1.1" 200 5100 "https://www.uni-tuebingen.de/" "Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 Chrome/120.0.0.0 Safari/537.36"
      - 134.2.88.1 - - [18/Mar/2026:16:10:07 +0100] "GET /forschung/style.css HTTP/1.1" 200 12400 "https://www.uni-tuebingen.de/forschung/" "Mozilla/5.0 ..."
      - 134.2.88.1 - - [18/Mar/2026:16:10:08 +0100] "GET /forschung/logo.png HTTP/1.1" 200 8100 "https://www.uni-tuebingen.de/forschung/" "Mozilla/5.0 ..."
    - **# → lädt Assets ✓**
      **# → Referrer gesetzt ✓**
      **# → variable Pausen ✓**
      **# → einziger Hinweis: IP taucht gleichzeitig auf 3 anderen Servern auf**

- **robots.txt**
  - Textdatei im root, die Crawlern mitteilt welche Bereiche sie besuchen dürfen
  - Bsp.
    User-agent: *
    Disallow: /typo3/
    Disallow: /intern/
    Disallow: /backend/

    User-agent: GPTBot
    Disallow: /

    User-agent: ClaudeBot
    Allow: /forschung/
    Disallow: /
  - 


----

# 17.03.2026
- *GoAccess*
  - Statistiken:
    - Unique Visitors Per Day 
    - Requested Files (URLs)
    - Static Requests
    - 404er
    - Visitor Hostnames and IPs
    - OSs
    - Browsers
    - zeitliche Verteilung 
    - Verweisende URLs
    - Verweisende Seite
    - Schlüsselbegriffe aus der Google-Suchmaschine
    - HTTP Status Codes
  - Möglichkeit Logs vorher zu filtern und dann GoAccess drüber laufen zu lassen
    - => Log-File vorher filtern
  - keine Filterung in eigene Segmente möglich
  - Statistiken auf 2 Dashboards verteilen
  - - Innerhalb von GoAccess keine Klassifikation von AI-Bots möglich

- *Matomo*
  - Bot Tracking seit Matomo 5.7.0 möglich 
  - seit 5.8.0 (März 2026) bietet Matomo UI
  - UA über $_SERVER["HTTP_USER_AGENT"] abfangen und direkt via HTTP Tracking API an Matomo schicken
  - 
----

# 21.03.2025
- updated & upgraded loglive01
- matomo-db angelegt:
  - name: *matomo_db*
  - user: *matomo_user*
  - pw: *bCPGgQiJXWXH8RQdxVMQNPJbrUzacdMJ*
- matomo unter /var/www/html installiert
- /etc/apache2/sites-available/log.uni-tuebingen.de-ssl.conf Konfig eingebunden:
  Alias /matomo /var/www/html/matomo

  <Directory /var/www/html/matomo/>
      Require all granted
      Options +FollowSymLinks
      AllowOverride All
  </Directory>
- matomo unter https://loglive01.uni-tuebingen.de/matomo verfügbar
  - *login: admin*
  - *pw: RnGwuUCMyxoP9/OHUwe34anbfXBQsguu*
  - *mail: webmaster@uni-tuebingen.de*
- https://matomo.org/log-analytics/?mtm_campaign=Matomo_App&mtm_source=Matomo_App_OnPremise&mtm_medium=App.SitesManager.getTrackingMethodsForSite
- Skript ausgeführt um Matomo die Daten zu geben
#🭬 python3 /var/www/html/matomo/misc/log-analytics/import_logs.py \
    --url=https://loglive01.uni-tuebingen.de/matomo \
    --idsite=1 \
    --login=admin \
    --password=RnGwuUCMyxoP9/OHUwe34anbfXBQsguu \
    --accept-invalid-ssl-certificate \
    /var/log/apache2t3live/t3live-access.log
- 17,5 min für 1.7 Mio einträge (~750MB)
- Archivierung für die Visualisierung der Daten im Dashboard:
  -php /var/www/html/matomo/console core:archive --force-all-websites --url='https://loglive01.uni-tuebingen.de/matomo'

- Matomo-Benutzeroberfläche lädt langsam 
- *Bot-Tracker API-Token:*
  - *306fcb34183bd31ce60e1d757ee82720*
- Token müssen alle 180 Tage erneuert werden
- Bot-Tracker Plugiun hat nur 6 KI-Bots hinterlegt:
    private $aiAssistantPatterns = [
        'ChatGPT-User'         => self::BOT_TYPE_AI_CHATBOT,
        'MistralAI-User'       => self::BOT_TYPE_AI_CHATBOT,
        'Gemini-Deep-Research' => self::BOT_TYPE_AI_CHATBOT,
        'Claude-User'          => self::BOT_TYPE_AI_CHATBOT,
        'Perplexity-User'      => self::BOT_TYPE_AI_CHATBOT,
        'Google-NotebookLM'    => self::BOT_TYPE_AI_CHATBOT,
    ];
- BotTracking.php verwendet DeviceDetector um zu entscheiden ob es sich um einen Bot handelt
- bot-comparing unter /usr/local/bin/statisticbot-compare.sh
----

# 22.03.2026
- logs in DB manuell importiert
  - 1.4 Mio einträge
- danach archiviert => erst dann visuell in matomo verfügbar
- log-probleme:
  - bots-nicht richtig identifiziert
  - ipv6-format nicht unterstützt
  - Tracking-zeit:
- Cronjobs definieren:

- **GeoIP in /var/www/html/matomo/config/config.ini.php deaktiviert**
- https://db-ip.com/db/download/ip-to-city-lite installieren ?
- matomo-auth.conf angelegt:
  cat > /etc/matomo-auth.conf << 'ENDE'
  [matomo]
  token_auth = 306fcb34183bd31ce60e1d757ee82720
  ENDE

  chmod 600 /etc/matomo-auth.conf

- matomo-import-log
  - tail -5 /var/log/matomo-import.log
- bot-identifier.log
  - tail -5 /var/log/bot-identifier.log
- /etc/cron.d/statistic erweitert
  - MAILTO=webmaster@uni-tuebingen.de

    # Monitor configuration changes that are made over the web interface
    */5 * * * * root /usr/local/bin/statistic/logdb-monitor.sh

    # Convert new logfiles every night and generate static reports
    30 5 * * * root /usr/local/bin/statistic/cron-dailylogs.sh


    # Matomo Log-Import
    0 6 * * * root python3 /var/www/html/matomo/misc/log-analytics/import_logs.py \
        --url=https://loglive01.uni-tuebingen.de/matomo \
        --idsite=1 \
        --auth-config=/etc/matomo-auth.conf \
        --accept-invalid-ssl-certificate \
        --enable-bots \
        --recorders=4 \
        /var/log/apache2t3live/t3live-access.log >> /var/log/matomo-import.log 2>&1

    # Matomo AI Bot Import (recMode=1) - nach import_logs.py
    30 7 * * * root python3 /var/www/html/matomo/misc/log-analytics/bot_identifier.py \
        >> /var/log/bot-identifier.log 2>&1

    # Matomo Archivierung - nach Bot-Import
    0 8 * * * root php /var/www/html/matomo/console core:archive \
        --force-all-websites \
        --url=https://loglive01.uni-tuebingen.de/matomo \
        >> /var/log/matomo-archive.log 2>&1
- **=== 3. Zusammenfassung ===**
  **Gesamt Logfile:    554853**
  **Gesamt Matomo DB:  11212**
  **Erfassungsrate:    2.0%**
- Durch BotDetection.php ziemlich großer Verlust
- 
----

## 23.03.2026

- Daten für Server-Reset sichern:
  - mysqldump matomo_db > /home/emanuel/matomo-backup-$(date +%Y%m%d).sql
  - cp /var/www/html/matomo/config/config.ini.php /home/emanuel/config.ini.php.bak
  - /etc/cron.d/statistic gesichert
  - /usr/local/bin/statistic gesichert
  - /etc/cron.d/statistic gesichert
  - /var/www/html/matomo/misc/log-analytics/bot_identifier.py gesichert
  - /etc/apache2/sites-available/log.uni-tuebingen.de-ssl.conf 

----

## 25.03.2026

- Matomo neu einrichten
- Python-command
  - *https://matomo.org/faq/general/how-do-i-run-the-log-file-importer-script-with-default-options/*
  - python3 import_logs.py \
    --url=https://loglive01.uni-tuebingen.de/matomo \
    --idsite=1 \
    --recorders=4 \
    --enable-http-errors \
    --enable-http-redirects \
    --enable-static \
    --enable-bots \
    --accept-invalid-ssl-certificate \
    /var/log/apache2t3live/t3live-access.log
- Archivieren nach import:
  - cd /var/www/matomo
  - ./console core:archive --force-all-websites --url="https://loglive01.uni-tuebingen.de/matomo"
- pip für apache-log-parser importiert
- Beginn Implementierung bot-tracker.py (API)
- Logformat muss dem parser richtig übergeben werden
  - => ca. 1 Mio Fehler ~ 13 %

*Richtiges log-format*
python3 /var/www/matomo/misc/log-analytics/import_logs.py \
  --url=https://loglive01.uni-tuebingen.de/matomo \
  --idsite=1 \
  --recorders=4 \
  --enable-http-errors \
  --enable-http-redirects \
  --enable-static \
  --enable-bots \
  --anonymize-ip-mask-length=1 \
  --accept-invalid-ssl-certificate \
  --log-format-regex='(?P<ip>[\w*.:-]+(?:,\s*[\w*.:-]+)?)\s+\S+\s+(?P<userid>\S+)\s+\[(?P<date>.*?)\s+(?P<timezone>.*?)\]\s+"(?P<method>\S+)\s+(?P<path>.*?)\s+\S+"\s+(?P<status>\d+)\s+(?P<length>\S+)\s+"(?P<referrer>.*?)"\s+"(?P<user_agent>.*?)"\s+(?P<generation_time_milli>[\d.]+)\s+ms' \
  /var/log/apache2t3live/t3live-access.log

- **Anonymisieren: https://matomo.org/faq/general/how-does-ip-address-anonymisation-work-in-matomo/** 

## 26.03.2026

- /etc/mysql/mariadb.conf.d/50-server.cnf angepasst damit log-import keine probleme mehr verursacht
  - max_allowed_packet = 128MB statt #max_allowed_packet = 1GB
  - innodb_buffer_pool_size = 1536M
    tmp_table_size          = 256M
    tmp_memory_table_size   = 256M
    statt
    #innodb_buffer_pool_size = 8G
- cronjob für monitoring deaktiviert #
- /etc/php/8.4/apache2/php.ini
  - memory_limit = 512M statt 256M


----

## 31.03.2026

- log-import lief zum ersten mal durch
- bots werden automatisch erkannt, aber
  - import_logs.py hat eine veraltete bot-detection
  - natives ai-tracking funktioniert nur mit live-tracking
- AI Agent erkennt nur über HTTP-Signatur-Header (live-tracker only)
- cat /var/www/matomo/plugins/AIAgents/lang/en.json |   grep -A2 "Documentation"
    "AIAgentVisitsDocumentation": "This is an overview of AI Agent visits. AI agent traffic only includes visits where an AI opens your site in a real browser and behaves like a human visitor. It does not include background requests from ChatGPT or other AI tools that fetch your pages without using a browser.",
    "AIAgentsOverviewSubcategoryDescription": "Review how AI agents and human visitors engage with your site at a glance. This overview surfaces combined metrics and trends so you can quickly spot changes before exploring detailed reports.",
    "ColumnAIAgentActions": "Actions by AI Agent Visits",
- Datatable-Limit erhöht:
  # In Matomo-Config
  nano /var/www/matomo/config/config.ini.php:

  [General]
  datatable_archiving_maximum_rows_standard = 10000
  datatable_archiving_maximum_rows_subtable = 10000
  datatable_archiving_maximum_rows_actions_table = 10000
----

## 01.04.2026

- skript nach /usr/local/bin/log-analytics/matomo-import.sh importiert
- eigenes cron-skript unter /etc/cron.d/log-analytics erstellt und alten cron auskommentiert/deaktiviert
- zugangsdaten unter /root/.credentials/matomo.conf hinterlegt
╔════════════════════════════════════════════════════════════╗
║  AI-Bot Traffic - Komplette Aufschlüsselung (31.03.2026)  ║
╠════════════════════════════════════════════════════════════╣
║  AUTONOME TRAINING-CRAWLER (gefiltert):                   ║
║    GPTBot:              15.457 Requests                    ║
║    PerplexityBot:        5.208 Requests                    ║
║    ClaudeBot:              678 Requests                    ║
║    Gemini-AI:          (unbekannt)                         ║
║    ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━  ║
║    Subtotal:           ~21.343 Requests (NICHT in Matomo) ║
║                                                            ║
║  USER-TRIGGERED BOTS (gefiltert):                         ║
║    ChatGPT-User:        17.532 Requests                    ║
║    Perplexity-User:        132 Requests                    ║
║    Claude-User:             55 Requests                    ║
║    ChatGPT-Browser:          2 Requests                    ║
║    ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━  ║
║    Subtotal:           ~17.721 Requests (NICHT in Matomo) ║
║                                                            ║
║  APP-BASIERTE BOTS (IN Matomo):                           ║
║    ChatGPT/1.2026.077:     504 Requests                    ║
║    GeminiiOS:          ~50-100 Requests (geschätzt)        ║
║    ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━  ║
║    Subtotal:              ~600 Requests (IN Matomo)        ║
║                                                            ║
║  USER-KLICKS (teilweise in Matomo):                       ║
║    utm_source=chatgpt:  2.126 Requests                     ║
║    In Matomo als "ChatGPT": ~249                           ║
║    In Matomo als "Chrome/Safari": ~1.877                   ║
║    ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━  ║
║  ══════════════════════════════════════════════════════   ║
║  TOTAL AI-BOT TRAFFIC:  ~41.790 Requests/Tag               ║
║  IN MATOMO:                ~850 Requests/Tag (2.0%)        ║
║  GEFILTERT:             ~40.940 Requests/Tag (98.0%)       ║
╚════════════════════════════════════════════════════════════╝


-----

## 02.04.2026

- Browser-Triggered Archiving deaktiviert:
  - grep -A 3 "^\[General\]" /var/www/matomo/config/config.ini.php
    [General]
    enable_browser_trigger_archiving = 0
    salt = "dcb2f9d30464e76bcd7552076d397eed"
    trusted_hosts[] = "loglive01.uni-tuebingen.de"
  - mysql -u matomo_user -pbCPGgQiJXWXH8RQdxVMQNPJbrUzacdMJ matomo_db -e "SELECT     option_name, option_value FROM matomo_option WHERE option_name = 'enableBrowserTriggerArchiving';"

    # 2. Auch in der Matomo UI checken - geh zu:
    # Administration → System → General Settings → "Archiving Settings"
    # Sollte stehen: "Archive reports when viewed from the browser" = No
    +-------------------------------+--------------+
    | option_name                   | option_value |
    +-------------------------------+--------------+
    | enableBrowserTriggerArchiving | 0            |
    +-------------------------------+--------------+


---

## 06.04.2026

- LDAP einrichten
  - Probleme mit der SSL-Verfizierung zum LDAP-Server => wird am MIttwoch geklärt
- Probleme mit der Länderverteilung
  - Amerika besitzt die meisten Zugriffe
  - fehlerhaftes regex beim log-import
  - Vermutung: struktur der log-file veraltet und filtert auf nicht-existente Proxy-IPs
  - File besteht aus X-Forwarded-For und Combined Log Format gemischt !
- Überprüfen der aktuellen log-syntax
  

-----

## 07.04.2026

- Regex fehlerhaft, logfiles besitzen folgende cases:
  - IP + Bindestricht: *47.128.36.32 -*
  - IPv6 + IPv4 mit Komma: *2a02:8070:d83:c80:ac8a:152f:78d4:19b6, 134.2.5.245*
  - IPv4: *65.21.113.206 -*
- logconvert.sh entfertn nur IPv4-Adressen mit Komma, IPv6-Adressen bleiben mit Komma stehen
  - öffentliche IPs: IPv6
- Proxy-IPs in log-analytics/logconvert.sh aktualisiert: 
  **sed -ri 's/, 134\.2\.5\.245//g' "${FILE}"  # ipv6live01**
  **sed -ri 's/, 134\.2\.5\.246//g' "${FILE}"  # ipv6live02**
- Trailing-Comma-Fix: Komma blieb nach dem entfernen der Server-IP stehen
- Pattern aus /var/log/apache2logsync/archive/uni-tuebingen.de-t3live01-access.log.2026-04-07:
  - Pattern 1: Single IPv4 Direct (62,5% = 337.475 Zeilen) 
    - 47.128.36.32 10.23.20.202 - - [date] "GET /" ...
      ^^^^^^^^^^^^  ^^^^^^^^^^^^
      Client-IP     prxlive01
    - proxyip entfernen
  - Pattern 2: IPv4 via Proxy (11,9% = 64.205 Zeilen)
    - 47.128.36.94, 134.2.5.241 10.23.20.203 - - [date] "GET /" ...
      ^^^^^^^^^^^^  ^^^^^^^^^^^  ^^^^^^^^^^^^
      Client-IP     prxlive02    prxlive02
    - ❌ Entferne , 134.2.5.241 (Zeile 16-17)
    - ❌ Entferne ,  (trailing comma) (Zeile 24)
    - ❌ Entferne  10.23.20.203 (Zeile 30)
  - Pattern 3: IPv6 via ipv6live Gateway (23,2% = 125.449 Zeilen)
    - 2a02:8070:d83:c80:ac8a:152f:78d4:19b6, 134.2.5.245 10.23.20.202 - - [date] ...
      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^  ^^^^^^^^^^^  ^^^^^^^^^^^^
      Client-IPv6                               ipv6live01   prxlive01
    - ❌ Entferne , 134.2.5.245 (Zeile 16-17)
    - ❌ Entferne ,  (trailing comma) (Zeile 24)
    - ❌ Entferne  10.23.20.202 (Zeile 30)
  - Pattern 4: Interne Server-Requests (12,4% = 67.054 Zeilen)
    - ❌ KOMPLETT LÖSCHEN (Zeile 12-13)
    - 134.2.5.243 = t3live02 Server selbst!
    - Das sind interne Health-Checks / Monitoring
  - Pattern 5: Localhost-Spoofing (Angriff!) (9,6% = ~52.000 Zeilen)
    - 127.0.0.1, 65.21.108.15, 134.2.5.240 10.23.20.202 - - [date] "GET /.env.backup" ... "Chrome/131.0"
    ^^^^^^^^^  ^^^^^^^^^^^^  ^^^^^^^^^^^  ^^^^^^^^^^^^       ^^^^^^^^^^^^^
    Fake       Attacker      prxlive01    prxlive01          Scanner sucht .env-Dateien!
    -  ❌ KOMPLETT LÖSCHEN (Zeile 9)
    -  127.0.0.1 = Gefälschte localhost-IP (Spoofing!)
    -  65.21.108.15 = Echte Angreifer-IP (Scanner/Bot)
    -  134.2.5.240 = prxlive01 (alte Infrastruktur)
- Änderungen: Apache-Logs der t3live-Server so aufbereitet, dass
  - sie im Common Log Format vorliegen
  - Matomo sie korrekt importieren kann
  - Die echten Client-IPs extrahiert werden
- Anpassung auf pattern-ebene:
  - Single IPv4 Direct: Remote-Host entfernt 
    - *ipv4 (client) ipv4(prxlive01 LAN) - - [date] "Get /" ...*
  - IPv4 via Proxy: entfernt beide proxy-ips und trailing comma
    - *ipv4 (client), ipv4(prxlive02 WAN) ipv4(prxlive02 LAN) - -[date] "GET /" ...*
  - IPv6 via ipv6live gateway: entfernt trailing comma und beide server ipv4 adressen
    - *ipv6 (client), ipv6(ipv6live01) ipv4(prxlive01 LAN) - - [date] ...* 
  - ipv4 multi-hop: früher wurde die letzte IP übernommen (letzter proxy), jetzt wird erste IP behalten und rest gelöscht  
    - *ipv4 (IP1), ipv4 (IP2), ipv4 (IP3) 10.23.20.202 - - [date] ...*
  - ipv6 multi-hop: früher kein ipv6-multi-hop-support, nur ipv4-regex. jetzt wird ipv6 behalten und entfernt alle folgenden ipv4-adressen
    - *ipv6 (client), ipv4 (Google Gateway), ipv4 (ipv6live01) ipv4 (prxlive01) - - [date] ...*
  - Pattern 6: IPv6 Compressed Notation
    - *ipv6 (client), ipv4 (ipv6live) ipv4 (prxlive02)*
  - Pattern 7: Leading :: (IPv6 localhost/compressed) (0,5% = ~7.000 Zeilen)
    - *::1 (ipv6 localhost), ipv4 (ipv6live01) ipc4 (prxlive01) - - [date]  ...*
    - nachher: *::1 - - [date] ...*
  - Pattern 8: Interne Server-Requests (1,8% = ~10.000 Zeilen)
    - vorher: *ipv4 (t3live02) ipv4 (prxlive02) - - [date] ...*
    - nachher: *ipv4 (t3live02) - - [date] ...*
  - Pattern 9: Ungültige Zeilen (KOMPLETT ENTFERNT)
    - *- 10.23.20.204 - - [06/Apr/2026:00:00:35 +0200] "HEAD / HTTP/1.1" 404 2695 "-" "Zabbix 6.0.14" 38 ms*
  - Pattern 10: Zabbix Monitoring (KOMPLETT ENTFERNT)
    - *0.23.20.204 10.23.20.204 - - [06/Apr/2026:00:05:12 +0200] "HEAD /typo3/index.php HTTP/1.1" 200 0 "-" "Zabbix 6.0.14" 12 ms*
- **t3live-access.log analyse durch /usr/local/bin/log-analytic/patter-discovers-merged.sh:**
  ========================================================================
📄 t3live-access.log
========================================================================
Total: 1.588.337 lines

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
1219090 (76.8%) → IPv4 - - [N/Apr/N:N:N:N +N] STR N N STR STR N ms
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
12965 (0.8%) →  12965 2a03:N:f814:N::, IPv4 - - [N/Apr/N:N:N:N +N] STR N N STR STR N ms
  ✓ 1 XFF hop(s)
  ✓ XFF-Header vorhanden
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
7853 (0.5%) →   7853 N:7c0:300c:30f0::N:N, IPv4 - - [N/Apr/N:N:N:N +N] STR N N STR STR N ms
  ✓ 1 XFF hop(s)
  ✓ XFF-Header vorhanden
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
7852 (0.5%) →   7852 ::N, IPv4 - - [N/Apr/N:N:N:N +N] STR N N STR STR N ms
  ✓ 1 XFF hop(s)
  ✓ XFF-Header vorhanden
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
3007 (0.2%) →   3007 N:N:ff80:e3:3eec:efff:fe5d:N, IPv4 - - [N/Apr/N:N:N:N +N] STR N N STR STR N ms
  ✓ 1 XFF hop(s)
  ✓ XFF-Header vorhanden
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
2748 (0.2%) →   2748 N:7c0:30c0:d701::N, IPv4 - - [N/Apr/N:N:N:N +N] STR N N STR STR N ms
  ✓ 1 XFF hop(s)
  ✓ XFF-Header vorhanden
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
1804 (0.1%) →   1804 2a01:9ce0:N:N:7ec2:55ff:fe4e:b2e8, IPv4 - - [N/Apr/N:N:N:N +N] STR N N STR STR N ms
  ✓ 1 XFF hop(s)
  ✓ XFF-Header vorhanden
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
1562 (0.1%) →   1562 N:de:174b:N:c961:328d:f0d9:6aa0, IPv4 - - [N/Apr/N:N:N:N +N] STR N N STR STR N ms
  ✓ 1 XFF hop(s)
  ✓ XFF-Header vorhanden
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
1347 (0.1%) →   1347 2a02:N:N:4a0:N:20b9:d452:d932, IPv4 - - [N/Apr/N:N:N:N +N] STR N N STR STR N ms
  ✓ 1 XFF hop(s)
  ✓ XFF-Header vorhanden
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
1070 (0.1%) →   1070 2a01:9ce0:N:N:7ec2:55ff:fe25:2c00, IPv4 - - [N/Apr/N:N:N:N +N] STR N N STR STR N ms
  ✓ 1 XFF hop(s)
  ✓ XFF-Header vorhanden
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
804 (0.1%) →    804 2a02:26f7:ec5c:N:N:N:N:N, IPv4 - - [N/Apr/N:N:N:N +N] STR N N STR STR N ms
  ✓ 1 XFF hop(s)
  ✓ XFF-Header vorhanden
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
787 (0.0%) →    787 2a00:N:438b:N:6ce0:530b:N:88ba, IPv4 - - [N/Apr/N:N:N:N +N] STR N N STR STR N ms
  ✓ 1 XFF hop(s)
  ✓ XFF-Header vorhanden
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
707 (0.0%) →    707 N:41d0:N:N::N, IPv4 - - [N/Apr/N:N:N:N +N] STR N N STR STR N ms
  ✓ 1 XFF hop(s)
  ✓ XFF-Header vorhanden
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
693 (0.0%) →    693 N:N:N:N::ff, IPv4 - - [N/Apr/N:N:N:N +N] STR N N STR STR N ms
  ✓ 1 XFF hop(s)
  ✓ XFF-Header vorhanden
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
680 (0.0%) →    680 2a02:N:f:N::N, IPv4 - - [N/Apr/N:N:N:N +N] STR N N STR STR N ms
  ✓ 1 XFF hop(s)
  ✓ XFF-Header vorhanden
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
631 (0.0%) →    631 N:N:N:N::N, IPv4 - - [N/Apr/N:N:N:N +N] STR N N STR STR N ms
  ✓ 1 XFF hop(s)
  ✓ XFF-Header vorhanden
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
582 (0.0%) →    582 IPv4 - - [N/Apr/N:N:N:N +N] STR N N STR STRMozilla/N.N (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/N.N (KHTML, like Gecko) Chrome/IPv4 Safari/N.N\STR N ms
  ✓ 1 XFF hop(s)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
467 (0.0%) →    467 2a02:N:a280:4d80:N:N:97bf:28e9, IPv4 - - [N/Apr/N:N:N:N +N] STR N N STR STR N ms
  ✓ 1 XFF hop(s)
  ✓ XFF-Header vorhanden
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
462 (0.0%) →    462 2a02:N:N:N:84ba:a130:b53b:90e1, IPv4 - - [N/Apr/N:N:N:N +N] STR N N STR STR N ms
  ✓ 1 XFF hop(s)
  ✓ XFF-Header vorhanden
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
439 (0.0%) →    439 2a00:N:73db:b900:7cfc:fb5a:193d:N, IPv4 - - [N/Apr/N:N:N:N +N] STR N N STR STR N ms
  ✓ 1 XFF hop(s)
  ✓ XFF-Header vorhanden

✅ Report gespeichert: /var/log/log-pattern-reports/pattern-discovery-merged-2026-04-07.txt

- Analyse der rohen logfiles durch /usr/local/bin/log-analytics/discover-log-patterns.sh
#🭬 ./discover-log-patterns.sh
╔═══════════════════════════════════════════════════════════════════╗
║          Apache Log Pattern Discovery - 2026-04-07           ║
╚═══════════════════════════════════════════════════════════════════╝

========================================================================
📄 uni-tuebingen.de-t3live01-access.log.2026-04-07
========================================================================
Total: 539.643 lines

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
337212 (62.5%) → IPv4 IPv4 - - [N/Apr/IPv6 +N] STR N N STR STR N ms
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
114323 (21.2%) → IPv6, IPv4 IPv4 - - [N/Apr/IPv6 +N] STR N N STR STR N ms
  ✓ 1 XFF hop(s)
  ✓ IPv6 client
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
36764 (6.8%) → IPv4, IPv4 IPv4 - - [N/Apr/IPv6 +N] STR N N STR STR N ms
  ✓ 1 XFF hop(s)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
29981 (5.6%) → IPv4, IPv4, IPv4 IPv4 - - [N/Apr/IPv6 +N] STR N N STR STR N ms
  ✓ 2 XFF hop(s)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
9964 (1.8%) → - IPv4 - - [N/Apr/IPv6 +N] STR N N STR STR N ms
  ⚠ Starts with '-' (invalid)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
7531 (1.4%) → IPv6::, IPv4 IPv4 - - [N/Apr/IPv6 +N] STR N N STR STR N ms
  ✓ 1 XFF hop(s)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
2550 (0.5%) → ::N, IPv4 IPv4 - - [N/Apr/IPv6 +N] STR N N STR STR N ms
  ✓ 1 XFF hop(s)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
542 (0.1%) → IPv6, IPv4, IPv4 IPv4 - - [N/Apr/IPv6 +N] STR N N STR STR N ms
  ✓ 2 XFF hop(s)
  ✓ IPv6 client
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
439 (0.1%) → IPv6::, IPv4, IPv4 IPv4 - - [N/Apr/IPv6 +N] STR N N STR STR N ms
  ✓ 2 XFF hop(s)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
240 (0.0%) → IPv4 IPv4 - - [N/Apr/IPv6 +N] STR N N STR STRMozilla/N.N (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/N.N (KHTML, like Gecko) Chrome/IPv4 Safari/N.NSTR N ms
  ✓ 1 XFF hop(s)

========================================================================
📄 uni-tuebingen.de-t3live02-access.log.2026-04-07
========================================================================
Total: 540.021 lines

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
339193 (62.8%) → IPv4 IPv4 - - [N/Apr/IPv6 +N] STR N N STR STR N ms
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
111964 (20.7%) → IPv6, IPv4 IPv4 - - [N/Apr/IPv6 +N] STR N N STR STR N ms
  ✓ 1 XFF hop(s)
  ✓ IPv6 client
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
37366 (6.9%) → IPv4, IPv4 IPv4 - - [N/Apr/IPv6 +N] STR N N STR STR N ms
  ✓ 1 XFF hop(s)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
30045 (5.6%) → IPv4, IPv4, IPv4 IPv4 - - [N/Apr/IPv6 +N] STR N N STR STR N ms
  ✓ 2 XFF hop(s)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
10232 (1.9%) → - IPv4 - - [N/Apr/IPv6 +N] STR N N STR STR N ms
  ⚠ Starts with '-' (invalid)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
7326 (1.4%) → IPv6::, IPv4 IPv4 - - [N/Apr/IPv6 +N] STR N N STR STR N ms
  ✓ 1 XFF hop(s)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
2647 (0.5%) → ::N, IPv4 IPv4 - - [N/Apr/IPv6 +N] STR N N STR STR N ms
  ✓ 1 XFF hop(s)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
514 (0.1%) → IPv6, IPv4, IPv4 IPv4 - - [N/Apr/IPv6 +N] STR N N STR STR N ms
  ✓ 2 XFF hop(s)
  ✓ IPv6 client
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
392 (0.1%) → IPv6::, IPv4, IPv4 IPv4 - - [N/Apr/IPv6 +N] STR N N STR STR N ms
  ✓ 2 XFF hop(s)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
236 (0.0%) → IPv4 IPv4 - - [N/Apr/IPv6 +N] STR N N STR STRMozilla/N.N (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/N.N (KHTML, like Gecko) Chrome/IPv4 Safari/N.NSTR N ms
  ✓ 1 XFF hop(s)

========================================================================
📄 uni-tuebingen.de-t3live03-access.log.2026-04-07
========================================================================
Total: 538.990 lines

- bisheriges reges format erwartete folgendes Format:
  - *IP [-,IPv4]  user  userid  [date timezone]  "METHOD /path HTTP/x"  status  size  "referrer"  "user_agent"  time ms*
- 
----

## Fragen nächstes Treffen
- IPs ?
- Datenqualität des log-imports ? 
 - GeoIP ?
 - --enable-static ?
 - weitere
- Wie mit AI-Bot Tracking forfahren ? 
- Gliederung ?
- LDAP ?


----

## Konzeption
### Rechte der Benutzer-Gruppen
- Implementierung von Peter Sammler reparieren
- Rechte: Jeder Account bekommt gesamte Statistiken
### KI-Tracking
- statistictool um KI-Bot-Erkennung erweitern 
  - Voraussichtlich eigene Implementierung, da vorhandene Software nur minimalen funktionsumfang bzgl. ki-bot-erkennung beinhaltet
### KI-Bot-Analyse
- Identifikation anhand User-Agent
- X-Forwarded-For-Logformat von peter sammler verwenden (?)
- Analyse bzgl. der Nutzung von PDF/JSON/HTML-Inhalten
- IP-Adressen nach Auswertung anonymisieren
- System in Bezug zur aktuellen DSGVO untersuchen
