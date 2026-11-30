# Changelog

## 1.6.4 – 2026-11-30

- Behoben: Die Sperre für ausgeblendete Menüseiten griff bei Taxonomien wie Produktkategorien, Schlagwörtern oder Marken nicht. Diese Seiten ließen sich weiterhin direkt über die Adresse aufrufen. Wer dort arbeiten soll, braucht den Haken im Reiter „Menü“

## 1.6.3 – 2026-11-23

- Neu: Anleitung im Reiter „Allgemein“, wie Redakteure die Elementor-Übermittlungen sehen (Berechtigung „manage_options“ im User Role Editor, Menüpunkte freigeben, Sperre aktiv lassen)
- Die Option „Redakteuren Elementor → Übermittlungen erlauben“ ist als nicht zuverlässig bei Elementor 4.4 gekennzeichnet

## 1.6.2 – 2026-11-23

- Behoben: Die Option „Redakteuren Elementor → Übermittlungen erlauben“ greift jetzt auch beim neuen Elementor-Menü (Version 4.4), das Einträge selbst nach `manage_options` filtert
- Behoben: Im Reiter „Menü“ wurden manche angehakten Unterpunkte nicht gespeichert, vor allem Kategorien und andere Taxonomien von eigenen Beitragstypen (Slug mit `&amp;`). Der Vergleich ignoriert jetzt den Unterschied zwischen `&` und `&amp;`

## 1.6.1 – 2026-11-23

- Behoben: Die Option „Redakteuren Elementor → Übermittlungen erlauben“ wirkte nicht. Sie erkennt jetzt den Menüpunkt in beiden Menüaufbauten von Elementor und erlaubt Redakteuren zusätzlich die Datenabfrage der Übermittlungen (REST), die ebenfalls Administratorrechte verlangte

## 1.6.0 – 2026-11-23

- Neu: Option „Redakteuren Elementor → Übermittlungen erlauben“ (Reiter „Allgemein“, Standard aus). Bisher sahen Redakteure den Menüpunkt trotz Freigabe im Reiter „Menü“ nicht, weil Elementor dafür Administratorrechte verlangt

## 1.5.1 – 2026-11-16

- Behoben: Nach einem Update zeigte der Browser weiter das alte Farbschema aus dem Cache (Inhaltsbereiche blieben orange). Die Schema-Datei wird jetzt mit der Plugin-Version geladen

## 1.5.0 – 2026-11-16

- Farbschema „b83“ färbt nur noch die Seitenleiste und die Werkzeugleiste; Links, Buttons und Formulare in den Inhaltsbereichen bleiben im WordPress-Standard

## 1.4.0 – 2026-11-16

- Login-Seite: Logo, Meldungen, Formular und Links sitzen jetzt gemeinsam in einem weißen Kasten (alle drei Gestaltungen)
- Standardbreite des Login-Logos 96 statt 120 px (bestehende Seiten mit 120 px werden umgestellt)

## 1.3.0 – 2026-11-16

- Login-Seite im b83-Design: dunkler Farbverlauf als Standard, wahlweise heller Verlauf oder eigenes Hintergrundbild; abgerundeter Kasten, Button und Links in b83-Orange, Fußzeilentext unter dem Formular
- Der Farbverlauf bewegt sich langsam (abschaltbar, ruht bei „Bewegung reduzieren“)
- Neues Farbschema „b83“ für das Backend: für alle vorgeben (Standard), nur im Profil anbieten oder aus
- Neuer Filter `b83_wl_login_background_url`

## 1.2.0 – 2026-11-13

- Neue Spalte „Registriert“ in der Benutzerliste, sortierbar (neueste zuerst); einstellbar unter Allgemein → Benutzerliste: für alle, nur für b83-Benutzer oder aus

## 1.1.1 – 2026-11-06

- Menü-Liste in den Einstellungen in derselben Reihenfolge wie das echte Menü: Plugins mit eigener Position (z. B. Simple History) standen bisher am Ende der Liste
- Neue Unterpunkte unter Dashboard und Profil (z. B. von Plugins) sind für Kunden jetzt ebenfalls ausgeblendet, bis sie angehakt werden

## 1.1.0 – 2026-11-01

- Neuer Standardtext in der Fußzeile: „© Webentwicklung: b83.at - Strategisches Online Marketing“ (bestehende Seiten erhalten ihn, wenn der alte Text nicht angepasst wurde)
- b83-Logo auf der Login-Seite lässt sich per Häkchen abschalten (Standard: an)

## 1.0.0 – 2026-11-01

- Erste Version als Ersatz für White Label CMS
- Fußzeile mit b83-Hinweis, WordPress-Version nur für b83-Benutzer
- WordPress-Logo in der Werkzeugleiste entfernt
- b83-Logo auf der Login-Seite, eigenes Bild aus der Mediathek möglich
- Dashboard-Widget „Kundeninformation“, weitere Widgets nur nach Freigabe
- Admin-Menü je Website per Häkchen freigeben, ausgeblendete Seiten werden gesperrt
- b83-Benutzer frei wählbar, Notbremse über B83_WL_DISABLE
