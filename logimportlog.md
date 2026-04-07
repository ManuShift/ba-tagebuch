# Log Import 

## 22.03.2026

- keine Daten

## 23.03.2026

- Logs import summary
    -------------------

        276343 requests imported successfully
        132650 requests were downloads
        1171080 requests ignored:
            119868 HTTP errors
            92711 HTTP redirects
            322398 invalid log lines
            0 filtered log lines
            0 requests did not match any known site
            0 requests did not match any --hostname
            287822 requests done by bots, search engines...
            348281 requests to static resources (css, js, images, ico, ttf...)
            0 requests to file downloads did not match any --download-extensions

    Website import summary
    ----------------------

        276343 requests imported to 1 sites
            1 sites already existed
            0 sites were created:

        0 distinct hostnames did not match any existing site:



    Performance summary
    -------------------

        Total time: 744 seconds
        Requests imported per second: 371.01 requests per second

    Processing your log data
    ------------------------

        In order for your logs to be processed by Matomo, you may need to run the following command:
        ./console core:archive --force-all-websites --url='https://loglive01.uni-tuebingen.de/matomo'

### matomo db -----

mysql -u matomo_user -p -D matomo_db -e "
    SELECT
    table_name as Tabelle,
    ROUND(data_length/1024/1024, 2) as Daten_MB,
    ROUND(index_length/1024/1024, 2) as Index_MB,
    ROUND((data_length+index_length)/1024/1024, 2) as Gesamt_MB
    FROM information_schema.tables
    WHERE table_schema = 'matomo_db'
    ORDER BY (data_length+index_length) DESC
    LIMIT 10;"


+--------------------------------+----------+----------+-----------+
| Tabelle                        | Daten_MB | Index_MB | Gesamt_MB |
+--------------------------------+----------+----------+-----------+
| matomo_log_link_visit_action   |   137.72 |   112.28 |    250.00 |
| matomo_log_action              |   109.63 |     9.52 |    119.14 |
| matomo_log_visit               |    46.59 |    30.19 |     76.78 |
| matomo_archive_blob_2026_03    |    28.02 |     0.14 |     28.16 |
| matomo_archive_blob_2026_01    |     8.02 |     0.06 |      8.08 |
| matomo_log_bot_request         |     2.52 |     1.52 |      4.03 |
| matomo_option                  |     0.19 |     0.02 |      0.20 |
| matomo_archive_numeric_2026_03 |     0.09 |     0.09 |      0.19 |
| matomo_archiving_metrics       |     0.02 |     0.05 |      0.06 |
| matomo_log_conversion          |     0.02 |     0.03 |      0.05 |
+--------------------------------+----------+----------+-----------+

### cbot

==============================================
 Bot-Vergleich: Logfile vs Matomo DB
 Logfile:  /var/log/apache2t3live/t3live-access.log
 Von:      2026-03-21 00:00:14
 Bis:      2026-03-22 00:00:38
==============================================

=== 1. Rohdaten aus Logfile ===
 169150 Bytespider
  69074 GPTBot/1.3
  64571 bingbot/2.0
  53799 Googlebot/2.1
  23687 Amazonbot/0.1
  16119 Qwantbot/1.0
  14858 AhrefsBot/7.0
  13128 AwarioBot/1.0
  12433 ChatGPT-User/1.0
  10574 Applebot/0.1
   7244 SemrushBot/7
   6570 DotBot/1.2
   4551 PerplexityBot/1.0
   4268 OAI-SearchBot/1.3
   4192 Twitterbot/1.0
   4120 YandexBot/3.0
   1672 YandexRenderResourcesBot/1.0
   1232 ClaudeBot/1.0
    656 Thinkbot/0.5.8
    641 BitSightBot/1.0
    612 DataForSeoBot/1.0
    552 FleebsBot/1
    485 HaloBot/1.0
    350 OAI-SearchBot/1.0
    332 UptimeRobot/2.0
    317 YouBot/1.0
    312 SeznamBot/4.0
    179 DuckAssistBot/1.2
    150 DuckDuckBot/1.1
    106 NotebookLM
    104 LinkupBot/1.0
    101 CodaBot/1.0
     83 MojeekBot/0.11
     61 Perplexity-User/1.0
     55 Paqlebot/2.0
     52 Podmonbot/1.0
     47 LinkedInBot/1.0
     41 SiteAuditBot/0.97
     35 PlagAwareBot/3.2
     25 WellKnownBot/0.1
     24 Claude-User/1.0
     23 SERankingBacklinksBot/1.0
     22 serpstatbot/2.1
     17 Discordbot/2.0
     15 Monsidobot/2.2
     15 HenkBot/1.0
     12 FeedlyBot/1.0
      9 WebslockBot/1.0
      7 SurdotlyBot/1.0
      7 FobizzBot/1.0
      7 Flyriverbot/1.1
      6 YandexAccessibilityBot/3.0
      6 StartmeBot/1.0
      5 SummalyBot/5.2.5
      5 AwarioSmartBot/1.0
      4 ZumBot/1.0
      4 SummalyBot/5.2.2
      4 bitlybot/3.0
      3 SleepBot/1.0
      3 IbouBot/1.0
      3 Dmbot/1.1
      3 digitalshadowsbot/1.0
      3 Bravebot/1.0
      2 SummalyBot/5.1.0
      2 ScourRSSBot/1.0
      2 SBIntuitionsBot/0.1
      2 Pinterestbot/1.0
      2 KatSearchBot/1.0
      2 InternshipHunter-Bot/3.0
      2 Dcard-link-preview-bot/2.0
      2 CriteoBot/0.1
      2 ArenaUnfurlBot/1.0
      1 YandoriRSSBot/3.0
      1 Timpibot/1.0
      1 Timpibot/0.8
      1 SummalyBot/5.0.3
      1 SummalyBot/2.7.0
      1 StatusCheckerBot/1.0
      1 Quora-Bot/1.0
      1 OpenKnowledgeGraphsBot/0.1
      1 msnbot/1.1
      1 LogMonitorBot/1.0
      1 HatenaBlog-bot/0.02
      1 DomainStatsBot/1.0
      1 AzureAI-SearchBot/1.0
      1 Aranet-SearchBot/1.0
      1 ads-well-known-bot/0.1
      1 AcademicBot/1.0

=== 2. Matomo DB (matomo_log_bot_request) ===
+----------------------+----------+
| bot_name             | Requests |
+----------------------+----------+
| ChatGPT-User         |    10971 |
| Google-NotebookLM    |      131 |
| Perplexity-User      |       68 |
| Claude-User          |       32 |
| Gemini-Deep-Research |       10 |
+----------------------+----------+

=== 3. Zusammenfassung ===
Gesamt Logfile:    554853
Gesamt Matomo DB:  11212
Erfassungsrate:    2.0%

## 25.03.2025

Logs import summary
-------------------

    7273394 requests imported successfully
    394431 requests were downloads
    957265 requests ignored:
        0 HTTP errors
        0 HTTP redirects
        957265 invalid log lines
        0 filtered log lines
        0 requests did not match any known site
        0 requests did not match any --hostname
        0 requests done by bots, search engines...
        0 requests to static resources (css, js, images, ico, ttf...)
        0 requests to file downloads did not match any --download-extensions

Website import summary
----------------------

    7273394 requests imported to 1 sites
        1 sites already existed
        0 sites were created:

    0 distinct hostnames did not match any existing site:



Performance summary
-------------------

    Total time: 13846 seconds
    Requests imported per second: 525.29 requests per second

Processing your log data
------------------------

    In order for your logs to be processed by Matomo, you may need to run the following command:
     ./console core:archive --force-all-websites --url='https://loglive01.uni-tuebingen.de/matomo'