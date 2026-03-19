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

## Fragen nächstes Treffen

- Thema Entwicklungsumgebung ?
- Thema KI ?
- weiterhin AWStats ?
  - ggfs. Neuimplementierung eines statistiktools ?
- KI-Tracking selbst bauen ?
  - vorhandene log-analyse tools bieten nicht benötigte funktionalität  (?)


----

## Konzeption
### Rechte der Benutzer-Gruppen
- Implementierung von Peter Sammler reparieren
- Rechte: Jeder Account bekommt gesamte Statistiken
### KI-Tracking
- statistictool um KI-Bot-Erkennung erweitern 
  - Voraussichtlich eigene Implementierung, da vorhandene Software nur minimalen funktionsumfang bzgl.        ki-bot-erkennung beinhaltet
### KI-Bot-Analyse
- Identifikation anhand User-Agent
- X-Forwarded-For-Logformat von peter sammler verwenden (?)
- Analyse bzgl. der Nutzung von PDF/JSON/HTML-Inhalten
- IP-Adressen nach Auswertung anonymisieren
- System in Bezug zur aktuellen DSGVO untersuchen
