[← Portfolio](../README.md) · Deutsch · [Français](#français)

# Mehrsprachige Event-Webanwendung

**Eigenes Projekt**  
React · TypeScript · TanStack Start · Tailwind CSS · Supabase

## Ziel und Umsetzung

Eine Webanwendung zur Organisation einer privaten Veranstaltung. Sie verbindet öffentlich zugängliche Inhalte und ein Anmeldeformular mit einem geschützten Verwaltungsbereich.

## Funktionsbereiche

- Öffentliche Website auf Deutsch, Französisch und Englisch.
- RSVP-Formular, Inhaltsverwaltung und Rückmeldungen.
- Übersicht für das Organisationsteam, Tischplanung und mobile Empfangsansicht.
- Filter sowie PDF- und CSV-Exporte.
- Geschützte Verwaltungsfunktionen mit rollenbezogener Zugriffskontrolle.

## Echte Testansichten

### Administrations-Dashboard

[![Organisations-Dashboard mit fiktiven Testdaten](../assets/event/dashboard.png)](../assets/event/dashboard.png)

### Mobile Empfangsansicht

<a href="../assets/event/mobile-reception.png"><img src="../assets/event/mobile-reception.png" alt="Mobile Empfangsansicht mit fiktiver Testperson" width="330"></a>

Die Bilder stammen aus einer dokumentierten lokalen Browserprüfung im Dezember 2026. Identifizierende Kopf- und Seitenbereiche wurden durch Zuschneiden entfernt. Alle sichtbaren Personen, Konten und Zahlen sind Testdaten. Die gezeigte Verwaltungsoberfläche wird nicht öffentlich zur Anmeldung freigegeben.

## Technische Prüfung

Die dokumentierte isolierte Prüfung des Tisch- und Empfangsmoduls umfasste unter anderem 22 erfolgreiche P0-Browser-Szenarien, acht P1-Szenarien, sechs WebKit-Prüfungen sowie rollenbezogene Zugriffstests. Das ist eine Aussage über den geprüften Teststand, nicht eine Garantie für jede Produktivfunktion.

**Status:** eigenes Event-Projekt; Teile der Anwendung wurden laut Lieferdokumentation bereitgestellt. [Öffentliche Website ansehen](https://cabrel-claire.aumaflow.com). Der geschützte Verwaltungsbereich und private Gästedaten sind nicht Teil der öffentlichen Demonstration.

---

## Français

Application événementielle personnelle : site public trilingue, RSVP, contenu éditorial, administration et outils d'organisation des tables et de l'accueil. Les deux captures sont issues d'une recette locale documentée avec des données synthétiques ; les éléments identifiants ont été retirés par recadrage.

La recette isolée du module tables/accueil rapporte notamment 22 parcours navigateur P0, huit P1 et six contrôles WebKit réussis ainsi que des vérifications des droits d'accès. Ces résultats concernent le candidat testé, pas toutes les fonctionnalités en production.

**Statut :** projet personnel dont certains modules ont été publiés selon la documentation de livraison. [Consulter le site public](https://cabrel-claire.aumaflow.com). L'administration privée et les données des invités restent exclues de la démonstration publique.
