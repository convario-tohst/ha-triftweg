# Home Assistant Triftweg – Änderungsprotokoll

## 20.12.2026
- Staubsauger: Roborock-Integration komplett entfernt (Wunsch Tobias; Büro- und Am-Markt-Sauger stehen nicht am Triftweg), packages/staubsauger.yaml geleert, Dashboard-Bereich Staubsauger entfernt, Verweise in anwesenheit.yaml und sprache_zustand.yaml bereinigt. Systemmeldungen „sauger*“ nur noch als Hinweis in HA
- Ring: Entity-IDs an Ring-Gerätenamen angepasst – Ring „Wohnzimmer“ war mobil_*/keller_* → jetzt wohnzimmer_*; altes wohnzimmer_* war „Carport innen“ → jetzt carport_innen_*. Angepasst: alarmanlage.yaml, ring.yaml, custom_sentences/de/ring.yaml, Dashboard
- Dashboard: neue Seite „Alarm“ (Alarmanlage, letzter Auslöser, Sirene/Aus, Innenkameras live, Protokoll 72 h, Außenkameras); Labs-Funktion „Zwei-Wege-Audio“ eingeschaltet (Sprechen im Kamera-Livebild, App/https)
- Startwort **„Hey Alfred“** trainiert (Colab, Notebook pafernanr/custom-microwakeword-training-colab + 3 Triftweg-Zellen: 4000 Piper-Proben (4 deutsche Stimmen), 111 echte Aufnahmen ×10, 1500 Gegenbeispiele; 12000 Schritte; beste Gewichte nach AUC statt average_viable_recall – der ist ohne Ambient-Set immer 0, vermutlich Grund für das schwache „Hey Ludwig“ im November). Test: Fehlablehnung ca. 22 % bei 0,7 auf verrauschten Testdaten. Modell www/ludwig/hey_alfred.*, Voice PE neu geflasht (hey_ludwig/ludwig entfernt), Aktivierungswort 1 = Hey Alfred, 2 = Okay Nabu, Schwelle number.wohnzimmer_voice_wohnzimmer_hey_alfred_schwelle = 0,7
- Alarmanlage v5: Durchsage in Schleife (alle 20 s auf Wohnzimmer, Schlafzimmer, Voice PE, max. 30 min) solange Sirene aktiv; Küchen-Stripe bei Sirene rot/aus (rest_command.wled_kueche_alarmanlage)
- WhatsApp-Gruppe „Family“: Alfred liest mit, antwortet wie ein Butler (bei Anrede, im Gespräch 5 min, bei passenden Anlässen), sonst SCHWEIGEN; Agent „Alfred Familie“ (Sonnet, ohne Hauszugriff, Lernhilfe Lerncoach)
- Butler umbenannt: **Ludwig → Alfred** (Prompt des Claude-Agenten, Pipeline „Alfred (Butler)“, WhatsApp-Hilfetext). Startwort wird nur „Hey Alfred“ trainiert („Ludwig“ zu schwer auszusprechen); Ludwig-Aufnahmen dienen als Gegenbeispiele
- Startwort-Aufnahme: Ablauf Hinweis → Piep (www/ludwig/piep.wav) → zuhören (assist_satellite.ask_question, kein Assistent antwortet); Quittungs-Agent „Aufnahme-Quittung“; Innenkameras (Ring-Bewegungserkennung) nur bei scharfer Alarmanlage
- WhatsApp-Sprachnachricht: packages/whatsapp_sprache.yaml (TTS-MP3 über Nabu-Adresse, TextMeBot file=)
- Startwort-Aufnahme über den Voice PE (packages/startwort_aufnahme.yaml, custom_sentences/de/startwort.yaml): Script sagt Nummer + Hinweis, nimmt „Hey Ludwig“/„Hey Alfred“ über das Voice-PE-Mikrofon auf (assist_pipeline debug_recording_dir → /config/aufnahmen_startwort, nicht im Git), Pipeline „Aufnahme“ (lokal) nur während der Aufnahme. Sprache: „Beginn Yvonne Alfred“, „Aufnahme stopp“. Dashboard Haushalt → Startwort-Aufnahme. Erste Runde (Handy-Aufnahmen, 67 Clips) geschnitten
- Sprachassistent optimiert: Pipeline „Ludwig (Butler)“ prefer_local_intents = an (einfache Befehle lokal < 1 s, Rest an Ludwig); Freigabe an Assist von 340 auf 244 Entitäten reduziert (Automationen, input_datetime, Taupunkt-/Sollwert-/Vallox-Diagnose-Sensoren, Einstellungs-input_numbers, WhatsApp-Schalter, sun entfernt); Aliasse: Gartenlicht/Garten, Giebel, Carport, Saunalicht außen, Lara Stripe, Flur Stripe, Küchenlicht. Alarm-Scripts bewusst NICHT für Sprache freigegeben (Einbrecher könnte „Alarm aus“ sagen)
- Alarmanlage v3: WhatsApp „scharf“ / „unscharf“ / „status“ (Zustand, Auslöser, Kameras + 3 Bilder) / „besuch [h]“ (pausiert, danach automatisch wieder scharf; timer.alarm_besuch); Meldung an Tobias bei Ring-Kamera offline (5 min, Anlage scharf), Ring-Akku < 20 %, und beim Scharfschalten mit Kamera-Check
- Netzwerk/VPN: Netz ist Fritzbox 7590 (192.168.254.x) → UniFi Cloud Gateway Max (WAN 192.168.254.105) → Heimnetz 192.168.11.x. WireGuard-Server „Triftweg“ auf dem UCG Max (Port 51820, VPN-Netz 192.168.2.0/24, Client-Adresse eay49alivmqn1z9x.myfritz.net), Clients „Handy Tobias“ (192.168.2.2) und „Laptop Tobias“ (192.168.2.3, Datei Triftweg-Laptop-Tobias.conf). Fritzbox: Portfreigabe „WireGuard UniFi“ UDP 51820 → 192.168.254.105
- WhatsApp: Jede Nachricht der Familie an die Triftweg-Nummer beantwortet Ludwig (kein „Ludwig“ am Anfang mehr nötig); Befehle erledigt/kochen/hilfe/sirene/aus bleiben

## 19.12.2026
- WhatsApp-Absender umgestellt: TextMeBot sendet jetzt von der eigenen Triftweg-Nummer (WhatsApp Business +49 441 24924213) statt von Tobias' Handy; Tobias' Nummer bei TextMeBot entfernt. Abo TextMeBot Monatsplan (unbegrenzte Empfänger) aktiv. Webhook unverändert; Antworten an die Triftweg-Nummer gehen an HA (jetzt auch von Tobias)
- Alarmanlage (packages/alarmanlage.yaml): HA-Alarmzentrale „Alarmanlage“, scharf mit Urlaubsmodus oder per Kachel (Abwesend/Urlaub), unscharf bei Heimkehr (Handy), Urlaub aus, Kachel oder WhatsApp „aus“. Melder: KNX-Präsenzmelder innen + Ring-Innenkameras Vordereingang/Wohnzimmer/Schlafzimmer. 60 s Ausgangs-, 30 s Eintrittsverzögerung. Stiller Alarm: alle Lichter an, Giebel + Carport blinken 5 min (4-s-Takt), WhatsApp mit Kamerabildern an die Gruppe (3× alle 3 min). Sirene (Ring-Sirenen, Durchsage, Küchen-Stripe) nur nach Freigabe per WhatsApp „sirene“ oder Kachel. Dashboard: Kachel im Bereich Zuhause

## 18.12.2026
- Melder Wohnzimmer (1.1.23) und Flur OG (1.1.24): Sperre = Zwangsführung „Aus erzwingen“ wie Sauna außen (Melder-LED rot). Neue GAs 0/4/4 (Wohnzimmer) und 0/4/5 (Flur OG), packages/melder_zwang.yaml; Flur OG zusätzlich 0/5/8 → Obj. 7 (vorher fehlte 0/5/8 in der ETS, Sperre wirkungslos)
- Offen: Sperr-GAs 0/5/6, 0/5/7, 0/5/9, 0/5/10 (HA) fehlen in der ETS
- 15.12. (nachgetragen): Automation „Präsenz-Zeitplan: Licht nach Abschalten der Melder-Automation ausmachen“ (Lara-Stripe blieb nachts an), „Nachtkontrolle EG“ 0:30/2:30, „Urlaub: automatisch beenden, wenn jemand heimkommt“, Ludwig: Gartenlicht ohne Giebel; Dashboard: Startseite 7 Bereiche, neue Seite „Haushalt“

## 07.12.2026
- Lara-Stripe (WLED 192.168.11.228): leuchtete manchmal nur als einzelner Punkt – Ursache Effekt „Twinkle“ (startet mit einzelnen LEDs in Palettenfarben). Automation „Präsenz Lara Stripe“ schaltet jetzt mit Effekt Solid ein, Effekt im Stripe auf Solid gesetzt

## 05.12.2026
- WhatsApp: von CallMeBot (Bot voll, nie eingerichtet) auf TextMeBot umgestellt – sendet von Tobias' WhatsApp-Nummer an Tobias, Yvonne, Malte; Test an alle drei erfolgreich. Demo bis 09.12., danach Abo nötig (6 $/Monat für mehrere Empfänger). Abstand zwischen Nachrichten 6 s (Sperrgefahr bei WhatsApp)
- WhatsApp senden aus dem Dashboard (Startseite, Bereich „WhatsApp“: Text + Empfänger + Senden) und per Sprache („Schreib Yvonne …“, „Schreib Malte …“, „Schreib allen …“), Nachrichten mit 🏠 vorne (packages/whatsapp_ui.yaml)
- WhatsApp-Antworten: Webhook-Empfang vorbereitet (packages/whatsapp_empfang.yaml, Nabu-Casa-Cloudhook); „erledigt“ hakt Müll ab, „kochen“ startet Lüftung. Wartet auf Einrichtung durch TextMeBot-Support
- WhatsApp: alle Nachrichten beginnen mit „Home:“
- Neue WhatsApp-Meldungen (packages/whatsapp_meldungen.yaml): Klingel bei Abwesenheit (alle), Bewegung draußen nachts bei Abwesenheit (Tobias, max. alle 15 min), Sauna warm nach 45 min Ofen (alle), Lüftungsfilter fällig montags 18:05 (Tobias), Ballonwetter morgen fahrbar 19:00 (Tobias); Frostwarnung jetzt auch per WhatsApp (alle); Systemmeldungen auch per WhatsApp (Tobias, ohne „wieder erreichbar“)
- Kamerabilder per WhatsApp (packages/whatsapp_bild.yaml): Schnappschuss nach /config/www/wa/, Abruf über Nabu Casa, Test erfolgreich; Bilder werden nach 7 Tagen gelöscht (03:45)
- Nicht möglich: Fenster/Tür offen beim Verlassen – keine Fenster-/Türkontakte in HA
- WhatsApp-Gruppe „Familie Triftweg“ (120363429657322833@g.us): Meldungen „an alle“ gehen als EINE Nachricht in die Gruppe (Schalter input_boolean.whatsapp_gruppe), Bilder ebenfalls
- Antworten empfangen aktiv: TextMeBot-Webhook → Nabu-Casa-Cloudhook; ausgewertet nur Nachrichten von Tobias/Yvonne/Malte und aus der Familiengruppe; Befehle „erledigt“, „kochen“, „hilfe“. TextMeBot „Mark as Read“ ausgeschaltet (sonst würden alle Nachrichten an Tobias als gelesen markiert), „Include Groups“ an
- Butler „Ludwig“: Claude-Gesprächsagent mit neuer Persönlichkeit (menschlich, per Du, trockener Humor, denkt mit), Websuche an; alter Anfang des Prompts: „Du bist der Sprachassistent des Smart Homes der Familie Ohst … Antworte immer auf Deutsch, kurz und freundlich in ein bis zwei Sätzen …“ (Rest unverändert)
- Sprach-Pipeline „Ludwig (Butler)“ (bevorzugt, auch Voice PE „Okay Nabu“): Stimme ConradNeural (fröhlich) statt KatjaNeural, „lokale Befehle bevorzugen“ aus, damit immer Ludwig antwortet
- WhatsApp: Nachrichten, die mit „Ludwig“ beginnen (direkt an Tobias oder in der Familiengruppe), beantwortet Ludwig; Gesprächsverlauf je Person/Gruppe (input_text.wa_ludwig_konv_*)

- Kinder-wach-Alarm: Küchen-Stripe blinkt jetzt mit (schnell rot/weiß wie die Außensauna), danach vorheriger Zustand (packages/kinder_wach.yaml)

## 03.12.2026
- Küche: Funktion „Kochen“ – Vallox Boost 100 % für einstellbare Dauer (Standard 60 min, 15–120 min), Timer zeigt Restzeit; Kachel auf Wohnen & Küche und Startseite „Schnell“ (tippen = an/aus, halten = Dauer). Endet beim Verlassen des Hauses; Bad-Boost verkürzt Kochen nicht mehr (packages/lueftung_kochen.yaml)
- Lüftung Analyse 29.11.–03.12.: Away-Profil lief nur 2,5 h (Ø 5 %), Home 93 h (Ø 35 %) (nicht aussagekräftig: alle krank zu Hause)
- Neu: tagsüber (7–22) nach 60 min ohne Bewegung im Haus → Home-Stufe auf Minimum 15 % (bei „trocknen“ 25 %), sofort zurück bei Bewegung
- Away-Trocknen 50 % → 25 %, nie höher als Trocknen mit Leuten, bei Außen < 5 °C max. 40 %
- Müll-Durchsage: fiel 03.12. 19:05 aus („command to the player failed“ bei Music Assistant) → spielt MA nach 6 s nicht, Rückfall direkt per TTS auf den Lautsprecher
- KNX: Helligkeit Sauna Aufenthaltsraum 4/1/24 wird nicht mehr abgefragt (antwortet nicht, 4756 Warnungen), Wert kommt bei Änderung

## 01.12.2026
- HWR-Licht: geht jetzt auch aus, wenn der Wechsel Präsenz→aus verpasst wurde (Neustart/Reload) oder von Hand eingeschaltet wurde (Kontrolle alle 5 min)
- KNX: HA sendet Uhrzeit 11/0/1, Datum 11/0/2, Datum+Uhrzeit 11/0/3 (für Glastaster-Anzeige)
- Heizung Ankleide: Modus-Status 3/4/2 wieder aktiv (L-Flag gesetzt) – zeigte nach Neustart fälschlich Standby
- Bad OG: Glastaster 1.1.35 (vorher Sauna) im Bad OG – Ist 3/0/22, Tasten 1/2 Decke (0/0/1, 0/1/1, Status Dimmwert 0/2/8), 5/6 Heizung (3/3/19, Anzeige 3/3/3); Aktor 1.1.6 Kanal E Ist 3/0/22
- Timberwolf: Objekt 25 (3/0/22) ohne Quelle (bisher Flur-OG-Wert); HA: climate.heizung_bad_og (neue ID), alte unavailable Klima-Entitäten gelöscht, Dashboard/Abwesenheit/Urlaub/Sprache umgestellt
- Timberwolf-Objekt 25 in der ETS von 3/0/22 gelöst – nur noch Glastaster auf 3/0/22

## 30.11.2026
- Sauna-Heizung: Ist-Temperatur 3/0/24 kommt jetzt vom 1-Wire-Sensor Sauna (Timberwolf Obj. 26), nicht mehr vom Glastaster 1.1.35 (1-Wire misst ca. 0,9 °C mehr; bewusst ohne Korrektur)
- Heizung OG raumweise: Malte eigener Regler (1.1.6 Kanal B: Ist 3/0/17, Komfort 3/3/36, aktuell 3/3/11, Modus 3/4/8, Stellwert 3/6/8) → climate.heizung_malte in HA, Dashboard, Abwesenheit/Urlaub/Sprache; ETS-Import-Datei knx/Triftweg_Heizung_OG_GA.csv (Schlafzimmer, Lara, Flur OG folgen)
- Heizung OG raumweise fertig: Schlafzimmer (Ist 3/0/14 über Timberwolf Obj. 17, Komfort 3/3/35, akt. 3/3/10, Modus 3/4/7, Stellwert 3/6/7), Lara (3/0/18, 3/3/37, 3/3/12, 3/4/9, 3/6/9), Flur OG (3/0/21, 3/3/38, 3/3/13, 3/4/10, 3/6/10); alte OG-Zone = „Heizung Bad OG“ (bis Glastaster); Sprache „oben“ stellt alle OG-Räume
- L-Flag an allen Betriebsartvorwahl-Objekten (1.1.5, 1.1.6) → HA kennt den echten Modus
- Nach dem Programmieren standen alle Kreise auf Standby und die EG-Sollwerte auf Werkswerten → zurückgesetzt: Komfort; Wohnen 20,5, Bad Yvonne 20,5, Flur EG 20, Ankleide 20, HWR 21, Sauna 20,5, OG alle 20
- 1-Wire OG: Raumsensoren senden wieder; Estrichfühler OG noch nicht angeklemmt (Busmaster Kanal 3 leer); Schlafzimmer Wand 3/0/14 braucht Timberwolf-Objekt 17

## 29.11.2026
- Neu: 22 Uhr seit 2 h keine Bewegung im Haus → Abwesend + Heizung sofort Standby (automation abends_niemand_da)
- Dashboard Heizung: Kopfzeile zeigt Betriebsart (Komfort/Standby/Nacht/Frostschutz; Symbol orange = Komfort, blau = Standby), jede Zone mit Modus-Anzeige und Umschaltknöpfen
- Heizung stand seit 28.11. überall auf Standby (OG-Sollwert sprang 20 ↔ 18): Ursache „Haus verlassen automatisch“ um 23:24 nachts (Familie war tatsächlich weg) → 8 h später Standby; Rückkehr stellte nichts zurück, weil der gemerkte Modus leer war
- Automatische Abwesenheit (Handys bzw. Bewegung) nur noch tagsüber 7–22 Uhr und erst nach 1 h ohne Präsenz (vorher 15 min; mit laufender Musik/TV 1,5 h); Rückkehr setzt jede Zone, die auf Standby steht, auf den gemerkten Modus bzw. Komfort; alle Zonen wieder auf Komfort gesetzt

## 24.11.2026
- Abwesenheit: Musik/TV verhindern „Abwesend ohne Bewegung“ nur noch bis 45 min ohne Bewegung (morgens lief die Morgenmusik weiter, Haus galt als bewohnt, Lichter blieben an)
- Haus verlassen: tagsüber gehen alle Lichter aus, auch draußen und der Giebel (Giebel bleibt nur abends an); Gruppe „Alle Lichter“ um Außensauna-Leiste, Mülltonne, Einfahrt ergänzt
- Wohnzimmer Morgenlicht (packages/wohnzimmer_praesenz.yaml): bei Präsenz 04:30–10 Uhr (wenn dunkel und noch kein Licht an) statt Szene Relax: Küche 31 %, Esstisch 35 %, Sofa 20 %, Küchen-Stripe 70 % – vor 6 Uhr ×0,7, bei Dämmerung außen (5–100 lx) ×0,8, darüber ×0,6; Stripe nicht bei Müll-/Frost-Blinken; Schalter „Morgenlicht“ auf der Raumseite Wohnen & Küche

## 23.11.2026
- Frost: Küchen-Stripe blinkt schnell weiß am Tag vor dem Frost und am Frosttag, 6–22 Uhr (packages/frost_stripe.yaml); abstellbar mit „Frost-Blinken aus“ (gilt bis Frostwarnung vorbei) oder ganz mit „Frost: Küchen-Stripe blinkt“; Müll-Erinnerung hat Vorrang
- Schnee heute/morgen in der Vorhersage: statt Blinken weißes Glitzern auf Eisblau (WLED „Sparkle“), Sensor `binary_sensor.schnee_heute_oder_morgen`

## 22.11.2026
**Präsenzmelder sperren auf jeder Raumseite** (packages/melder_raumsperre.yaml)
- Schalter „Präsenzmelder sperren“ oben auf jeder Raumseite; gesperrt = Melder schaltet kein Licht, alle Sperren heben sich um 5 Uhr auf
- HA-Räume (HWR, Ankleide Tobias, Bad Yvonne, Sauna innen): Sperre als Bedingung in der Licht-Automation
- Malte, Lara, Schlafzimmer: Sperre schaltet die Präsenz-Automation aus, Entsperren nur innerhalb der Wachzeit wieder an; Zeitplan respektiert die Sperre
- KNX-Sperrobjekte (1 Bit, 1 = gesperrt): Flur EG 0/5/1 (bisher fälschlich als 2-Bit-Select angelegt → jetzt Schalter), neu Bad OG 0/5/3, Gästebad 0/5/6, Ankleide Yvonne 0/5/7, Flur OG 0/5/8, Werkstatt 0/5/9, Sauna Bad 0/5/10 – **in der ETS noch verknüpfen**
- Garten & Einfahrt: bestehende Auswahl „Melder Sauna außen“ (Automatik / Aus / An)

## 21.11.2026
**Fehlerbereinigung (Systemprotokoll)**
- Müll-Durchsage Wohnzimmer: Skript brach seit 20.11. ab (`response_variable` bei play_announcement) → behoben; Rückfall ohne Music Assistant direkt auf media_player.wohnzimmer
- Heizung Ankleide: Betriebsart-Status 3/4/2 wird nicht mehr gelesen (antwortet nicht, 46.000 Warnungen)
- Sauna-Lüftung (oxxify.py): 5 statt 3 UDP-Versuche (vorher ~3 Aussetzer/Tag)
- Ring: Anmeldung abgelaufen (seit ~09.11. alle Kamera-Entitäten nicht verfügbar) → Neuanmeldung durch Tobias nötig
- Musik „nicht gefunden“: Music Assistant hat nur TuneIn (Radio) – Künstler/Titel brauchen einen Musikdienst (SoundCloud geplant)
- Nachtlicht Flur OG: Schalter „Nachtlicht Flur: heute Nacht aus“ (Licht sofort aus und bleibt aus, auch wenn KNX es wieder einschaltet; 10 Uhr automatisch zurück) + „automatisch“ auf der Startseite (Schnell)
- Dashboard „Wohnen & Küche“: toter Regler „Präsenzmelder“ (alte Select-Entität) entfernt, Entität gelöscht
- Voice PE Wohnzimmer: neues Startwort „Hey Ludwig“ (microWakeWord, auf Colab mit deutschen Piper-Stimmen trainiert; www/ludwig/hey_ludwig.json + .tflite, Schwelle 0,8). Aktivierungswort 1 = Okay Nabu, 2 = Hey Ludwig
- Erkennung zu schwach → Schwelle 0,6; neue Entität `number.wohnzimmer_voice_wohnzimmer_hey_ludwig_schwelle` (0,3–0,99) stellt die Schwelle ohne Neukompilieren ein
- Test 18:45–18:55: Modell trennt nicht (eigene Stimme Ø 0,3–0,45, Fehlauslösungen durch Geräusche ähnlich) → „Hey Ludwig“ wieder abgeschaltet (Aktivierungswort 2 = aus). Offen: Nachtraining mit echten Sprachaufnahmen
- Firmware-Paket fest auf Voice-PE-Release 26.9.0 (Hauptzweig braucht neueres ESPHome als 2026.10)

## 15.11.2026
- Musik: „Läuft gerade“, Musik-Karten und Sprachantworten erkennen auch Wiedergabe direkt am Lautsprecher (LinkPlay-App/Sender), nicht nur Music Assistant (packages/musik_quelle.yaml, Dashboard Start + Musik)
- Frostwarnung: Fehler behoben – Automation nutzte falschen Sensornamen (`sensor.tiefstwert_aussen_48h` statt `_48_h`), Push wäre nie gekommen; Zeitangaben robust gegen fehlende Werte
- Projektunterlagen + CLAUDE.md ins Repo übernommen (für Arbeit mit Claude Code im persönlichen Konto)
- Melder Wohnzimmer sperren: Schalter „Melder Wohnzimmer gesperrt“ (Startseite Schnell, Wohnen & Küche, Automatik, Sprache). HA-Licht reagiert nicht auf Präsenz; KNX 0/5/5 (1 Bit) → Melder 1.1.23 Lichtkanal 1 **Objekt 8 „Sperre“** (Sperrobjekt, aktuellen Zustand verriegeln), LED rot bei Sperre ohne Präsenz / grün mit Präsenz. Hebt sich nach 3 h bzw. um 5 Uhr auf; Taster-Sperre wird übernommen. Alte 2-Bit-Auswahl „Melder Wohnzimmer“ entfernt.
- Automatik-Seite: Präsenzmelder nach Räumen gegliedert (EG/OG/Sauna), Zeiten bei den Zimmern, fehlende Einträge behoben
- Hinweis Übertragung: Wiederholtes Überschreiben derselben Datei über die PC-Brücke kam teils nicht an (Bad Yvonne, Frost, CLAUDE.md) – nachgereicht und per Dateivergleich geprüft

## 12.11.2026
**Bad Yvonne: HA schaltet Licht nach Präsenz** (packages/bad_yvonne_licht.yaml)
- ETS: Melder 1.1.32 Objekt 0 (Lichtgruppe 1 Schalten) von 0/0/10 auf neue GA 0/7/10 „Licht Präsenz Bad Yvonne“ umgehängt, helligkeitsunabhängig, Nachlauf 5 min
- HA: Schema wie HWR/Ankleide Tobias – an bei Präsenz + < 300 lx, tagsüber 80 %, Nachtzeit EG 20 %, aus 1 min nach Präsenz-Ende; manuell aus bleibt aus bis Raum leer
- Extra: Schalter „Bad Yvonne: Entspannen“ (Wanne) – Licht bleibt gedimmt 25 % an, endet nach 2 h
- Raumansicht Bad Yvonne: Block „Wohlfühlen“; Automatik-Ansicht: Einstellwerte Bad Yvonne
- Glastaster 1.1.14 T1/2 Decke dimmen: Obj 0 → 0/0/10, Obj 1 → 0/1/14, Obj 3 → 0/2/17

## 08.11.2026
- Bad Yvonne LED-Leiste: zufällige ruhige Effekte/romantische Paletten, Wechsel alle 10 min (packages/bad_yvonne_stimmung.yaml)
- Frostwarnung: 48-h-Vorhersage, Push an Tobias + Yvonne ab ≤ 1 °C, Erinnerung 18 Uhr (packages/frost.yaml)
- Designs „Triftweg“ (warm) / „Triftweg Frost“ (eisblau), automatische Umschaltung (themes/triftweg.yaml)
- Dashboard: Klima-Bereich einklappbar (Kopfzeile: Temperatur außen, Feuchte innen, Frost-Hinweis), klappt nach 3 min zu (packages/dashboard_klima.yaml)
- KNX-Projekt exportiert nach knx/Triftweg.knxproj

## 07.11.2026 (abends)
- Nachtlicht Flur Malte → HA (packages/nachtlicht.yaml): an unter 50 lx außen, aus über 100 lx, aus bei Abwesenheit. Ursache vorher: Timberwolf (Objekt 303) schaltete 0/0/3 wieder ein
- Flur EG bei Heimkehr: gewolltes Begrüßungslicht (Rückkehr per Handy, bei Dunkelheit)
- Integration „Model Context Protocol Server“ eingerichtet; Connector-URL: Nabu-Casa-Adresse + /api/mcp

## 07.11.2026
**Sicherung**
- Git-Sicherung: privates Repo convario-tohst/ha-triftweg (Deploy-Key auf dem HA), nachts 03:30 + Skript „Konfiguration sichern (GitHub)“
- Ausgeschlossen: secrets.yaml, Tokens/.storage (bis auf Dashboards/Bereiche/Listen), Datenbank, Logs, Präsenz-Protokolle

**Lüftung / Entfeuchter** (Analyse 28.10.–07.11.: Lüftung Ø 60 %, 26 % der Zeit Boost 100 %, Modus „trocknen“ 94 %)
- Bad-Boost nur noch beim Verlassen, nur nach ≥ 2 min Benutzung, nicht bei Abwesenheit, Dauer 10 min
- Ankleide zählt nicht mehr für die Hausregelung und den Taupunkt innen; Feuchtewarnung bleibt
- Entfeuchter: Wenn die Lüftung trocknet, erst ab Ziel + 8 % an, unter Ziel + 3 % aus (sonst Ziel + 2 / Ziel − 2)
- Stufen: Trocknen 45 %, nachts 35 %; bei Außenluft < 5 °C max. 40 %
- Hängende 1-Wire-Werte werden erkannt (Sensor „HA Startzeit“)

**Anwesenheit**
- „Abwesend nach 15 min ohne Bewegung“ (7–22 Uhr, nicht bei TV/Musik, Sauna, Disco, Sauger)
- Rückkehr über alle Innen-Präsenzmelder + Ring innen
- „Haus verlassen“: Giebellicht bleibt an

## Offen
- Präsenz-GAs für weitere Melder: Ankleide Yvonne 1.1.27 → 0/7/11, Bad OG 1.1.18 → 0/7/12, Flur EG 1.1.22 → 0/7/13, Sauna Bad 1.1.39 → 0/7/14
- Timberwolf: Funktion an Objekt 303 (Nachtlicht 0/0/3) finden und deaktivieren
- Präsenzmelder Flur OG 1.1.24: Präsenzempfindlichkeit 8 → 5 (Lichtkanal 1+2), Bewegungsfilter; später 0/1/6 trennen und HA schaltet
- Vallox-Filter überfällig → wechseln, Datum zurücksetzen
- 1-Wire OG (Schlafzimmer, Malte, Lara) liefert seit Tagen keine Werte → Strang am Timberwolf prüfen
- Raspberry Pi meldet Unterspannung → Netzteil tauschen
- Lichter „Einfahrt Leuchte“ und „Mülltonne Leuchte“ nicht erreichbar
- Roborock: Verbindungsfehler
- Mammotion: zweites Konto anlegen, Integration neu einrichten
- Fernzugriff: Connector in claude.ai hinzufügen
