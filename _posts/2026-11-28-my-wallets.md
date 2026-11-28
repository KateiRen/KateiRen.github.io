---
layout: post
title: "Dann wird es eben eine eigene App!"
author: karsten
lang: de
translation_key: my-membership-cards
permalink: /my-membership-cards/
categories: [ Vibe-Coding ]
image: assets/images/2026/2026-11/my-memberships-logo.png
beforetoc: "Komplexität raus, Einfachheit First"
---

# Der Weg zur eigenen Wallet-App

## Hintergrund
Manchmal gibt as Apps, die tun einfach was sie sollen. Keine unnötigen Einstellungen, Werbungen, Zugriffrechte auf meine Kontakte, Standorthistorie oder Abos.

Manchmal stellt man dann fest, dass sich die Benutzer ohne all die Werbung und idividualisierten Angebote schlecht monetarisieren lassen. Und ja, natürlich kostet die Weiterentwicklung der Support und das Betreiben der App auch Geld.

So geschehen u.a. bei der App meiner Wahl für Mitgliedskarten, **Stocard**. 20221 kauft Klarna Stocard. Seitdem wurde einiges umgestellt. Ich muusste die Klarna App installieren und einen Account anlegen um meine Stocard Karten weiterhin mit mir führen zu können. Aber Klarna ist kein Wallet für Kundenkarten. Klarna ist ein Zahlungsdienstleister, der meine Online-Zahlungen bündeln und druchführen will. Das ist ok, wenn ich einen Zahlungsdienstleister im Web nutzen will. Wenn ich einfach ab und zu an der Kasse eine Mitgliedschaft abscannen lassen will, ist die Klarna App nicht nötig und es erfordert mehrere Schritte um in der App im Bereich "Kundenkarten" die richtige Karte zu finden.

## Ansatz
Deshalb habe ich mir nach mehreren anderen erfolgreichen Projekten die Frag egestellt, was braucht es eigentlich um die ursprüngliche Funktionalität ohne Bindung an ein Nutzerkonto und eine Subscription nachzubilden. Die Antwort ist: nicht viel!

## Grundsatz
Die App sollte ohne Datenbank und Cloud-Speicher funktionieren, für die mobile Nutzung optimiert sein und sich als Progressive Web App auch für offline Nutzung installieren lassen.

## Ergebnis, aktueller Stand
My Memberships setzt auf eine schlanke technische Architektur: TypeScript und Vite, ohne zusätzliches UI-Framework. Die Oberfläche ist für Smartphones optimiert, unterstützt Deutsch und Englisch und lässt sich als Progressive Web App installieren.

Die Mitgliedskarten liegen lokal in IndexedDB – ohne eigenes Backend, zentrale Kartendatenbank oder Benutzerkonto. Ein Service Worker mit Workbox hält die Anwendung nach dem ersten erfolgreichen Laden auch offline nutzbar. Barcodes und QR-Codes werden mit bwip-js direkt auf dem Gerät als SVG erzeugt.

Für Sicherung und Gerätewechsel gibt es einen versionierten JSON-Export und -Import. Importe werden vor dem Speichern validiert und atomar übernommen; Revisionsprüfungen verhindern, dass parallele Änderungen in mehreren Tabs unbemerkt überschrieben werden.

Optional zeigt die App Karten mit gespeicherten Standorten im Umkreis von 200 Metern an. Die Entfernungsberechnung erfolgt lokal, ohne externe Geschäftssuche oder Hintergrundtracking.

Die Qualitätssicherung kombiniert strenge TypeScript-Prüfungen, Vitest für Datenlogik und Playwright für mobile Browser- und Offline-Abläufe. Eine GitHub-Actions-Pipeline prüft den Produktionsbuild vor der Veröffentlichung auf GitHub Pages.

Das Prinzip: wenig Infrastruktur, lokale Datenhaltung und schneller Zugriff auf die richtige Karte – auch ohne Netz.

## Beispielbilder

<div class="row">
  {% for number in (1..4) %}
  {% capture screenshot %}/assets/images/2026/2026-11/my-memberships-{{ number }}.jpg{% endcapture %}
  <figure class="col-6 col-md-3 mb-3">
    <a href="{{ screenshot | relative_url }}">
      <img src="{{ screenshot | relative_url }}"
           alt="My Memberships – Beispiel {{ number }}"
           class="img-fluid rounded shadow"
           loading="lazy">
    </a>
    <figcaption class="small text-center mt-2">
      Beispiel {{ number }}
    </figcaption>
  </figure>
  {% endfor %}
</div>


[![Kartenübersicht](/assets/images/2026/2026-11/my-memberships-1.jpg){: width="280" .shadow .rounded }](/assets/images/2026/2026-11/my-memberships-1.jpg)
[![Kartenübersicht](/assets/images/2026/2026-11/my-memberships-2.jpg){: width="280" .shadow .rounded }](/assets/images/2026/2026-11/my-memberships-2.jpg)
[![Kartenübersicht](/assets/images/2026/2026-11/my-memberships-3.jpg){: width="280" .shadow .rounded }](/assets/images/2026/2026-11/my-memberships-3.jpg)
[![Kartenübersicht](/assets/images/2026/2026-11/my-memberships-4.jpg){: width="280" .shadow .rounded }](/assets/images/2026/2026-11/my-memberships-4.jpg)
