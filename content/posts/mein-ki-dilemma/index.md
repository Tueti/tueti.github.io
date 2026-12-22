---
author: ["Chrischi"]
title: "Mein KI-Dilemma – Claude, ChatGPT oder private KI?"
slug: "claude-chatgpt-oder-private-ki"
date: "2026-12-22"
draft: false
description: "Warum ich trotz lokaler KI auf dem Mac und Proton Lumo immer wieder Claude und ChatGPT nutze und was mich beim Datenschutz daran stört."
summary: "Ich will Big Tech weniger über mich verraten und lasse ausgerechnet Claude und ChatGPT an mein Heimnetz, meine Fotos und meine Dokumente. Warum mir der Wechsel zu Protons Lumo oder lokaler KI auf dem Mac so schwerfällt, beschreibe ich hier."
ShowToc: true
TocOpen: false
tags: ["KI", "Künstliche Intelligenz", "Claude", "Proton", "ChatGPT", "Lumo", "Qwen", "lokale KI", "Mistral"]
categories: ["Künstliche Intelligenz"]
sitemap:
  priority: 0.5
cover:
  image: featured-image.webp
  caption: Erstellt von ChatGPT 6.3 Astra
  alt: "Eine Waage mit einem KI-Chip und einem Vorhängeschloss als Symbol für den Konflikt zwischen KI-Leistung und Datenschutz"
---

## Zwischen Intelligenz, Funktionen und Datenschutz

Home Assistant, Dokumente in Paperless, mein UniFi-Heimnetz, Bilder, Videos, NAS... Claude und ChatGPT sind bei mir an sehr vieles angebunden und immer, wenn ich genauer darüber nachdenke, will ich das im Kern nicht. Doch die KI-Systeme, denen ich *technisch* am ehesten zutraue, meine Anforderungen und Ideen umzusetzen, sind die, deren Unternehmen ich *datenschutzseitig* am wenigsten vertraue.

Mir macht die Arbeit mit KI Spaß und sie gibt mir auch die Fähigkeit, Dinge umzusetzen, die ich ohne sie nicht oder nicht so reibungslos machen könnte. Anfang des Monats habe ich den (sehr schlechten) Router meines Providers gegen einen UniFi-Router getauscht, inklusive des Umzugs meines dockerbasierten UniFi-Controllers auf den integrierten Controller im Router. Dabei habe ich mein Netz separiert. Opus hat den Plan entworfen und mich wirklich sauber durch die gesamte Migration geleitet. Wenige Stunden später hatte ich ein organisiertes Netzwerk, funktionierenden Zugriff via MCP und einen laufenden UniFi-Router. Und das ist nicht das einzige Beispiel:

- Eine Bereinigung von EXIF-Daten bei zehntausenden Fotos in meiner Foto-Mediathek (inkl. Identifizierung der Bilder, die bereinigt werden müssen)
- Die Administration von Home Assistant (Einbindung von Geräten, Anlage von Dashboards und mehr)

Das sind Eingriffe in sensible Services und Änderungen an wichtigen Daten. Ich muss mir sicher genug sein, dass die KI, der ich hier Zugriff gewähre, mit der entsprechenden Sorgfalt vorgeht. Diese Sicherheit habe ich aktuell bei Claude Opus 5.6 (vorher auch bei 5.5) und GPT-6.3 Astra.

Aber sind das wirklich die einzigen Modelle, denen ich das anvertrauen kann - und sollte? Immerhin sind es LLMs von US-Unternehmen und all die Daten, die sie über mich erfassen, landen bei denen.

## Wo bleiben die privaten Alternativen?

Mit all den Zugriffen, die ich den KI-Systemen gewähre, kann ein ziemlich genaues Bild von mir erstellt werden. Gerade im Bereich Social Media und "Big Tech" (wenn wir mal das "alte" Big Tech nehmen: Google, Meta etc...) unternehme ich immer mehr Schritte, um weniger gläsern zu werden. In meiner Reihe "[Digitale Souveränität](https://tueti.space/digitale-souveraenitaet-teil-1-big-tech-treibt-es-zu-weit/)" habe ich ausführlich beschrieben, wieso Daten heutzutage Macht bedeuten. Da KI-Systeme uns aber einen Mehrwert bieten, sind wir bereit, dem Anbieter dieser KI viele Daten über uns zu geben. Deshalb bin ich immer wieder auf der Suche nach einer Privatsphäre respektierenden Lösung. Dabei habe ich momentan zwei Ansätze.

### Lokale KI auf meinem MacBook Pro

Ich probiere immer wieder private Alternativen aus. Aktuell laufen auf meinem MacBook Pro _Qwen4-35B-A3B_ und Mistral 5 Nano (_NemoChonk-Nano-95B-A7B_). Und gerade Qwen4 lässt sich auf meiner Hardware mit einem durchaus brauchbaren Kontextfenster betreiben. 256k Tokens sind überhaupt kein Problem, 512k habe ich tatsächlich auch schon hinbekommen. Das reicht mir auch für größere Code-Projekte.

Was mir allerdings immer wieder auffällt, ist der Unterschied in der Code-Qualität zu Claude Opus oder ChatGPT. Qwen hielt es für sinnvoll, einfach einen sauberen Test anzupassen, weil dieser fehlschlug. Ein Verhalten, das ich noch von früheren Modellen kenne.

Mit solchen Erfahrungen baut sich gerade nicht das Vertrauen auf, dieses LLM auf meine Bilder, mein Netzwerk oder mein HomeLab loszulassen.

Mistral verspricht hier, besser zu sein. Aber das Modell allein ist fast zu groß für meine Hardware. Sauber betreiben kann ich das nur mit kleinen Kontextfenstern von 16k oder 32k. Hier scheitert es dann an der Verarbeitung von großem Input (viel Code, lange PDFs und Ähnliches).

Was mir bei lokalen LLMs außerdem fehlt, ist das Gesamtpaket. Das ist sicherlich auch eine persönliche Geschmackssache. Ich kann Claude und ChatGPT als reinen Chat nutzen, in einem Workspace in der Cloud oder vom Handy aus Aufgaben auf meinem MacBook starten. Und das alles über dieselbe App. Ein vergleichbar komfortables Setup habe ich mit den bisher getesteten Harnesses (den Umgebungen, in denen ich meine lokalen LLMs nutze) noch nicht gefunden.

### Lumo von Proton

Es gibt auch Datenschutz und Privatsphäre respektierende Cloud-Anbieter, wobei der Vorteil hier ist, dass diese die Kapazitäten haben, leistungsfähigere Open-Weight-Modelle zu betreiben, als ich es auf meinem MacBook tun kann. Allen voran sehe ich hier Protons [Lumo](https://lumo.proton.me/). Im offiziellen [Vorstellungsvideo auf YouTube](https://www.youtube.com/watch?v=5RIQw_Fdxzg) wurden als Modelle hinter Lumo unter anderem Kimi und GLM genannt. Auf einer Support-Seite schreiben sie von [Qwen 3.5 und GLM 5.3](https://proton.me/de/support/lumo-privacy). Darüber hinaus verspricht Proton, [keinen Zugriff auf die Chatverläufe](https://proton.me/de/support/lumo-privacy) zu haben und die Verarbeitung der Prompts (die auf den GPU-Servern hierzu entschlüsselt sein müssen) nicht zu loggen. Die [Datenschutzerklärung](https://proton.me/de/lumo/privacy-policy) wird da juristisch auch bindend.

Zurück zu meiner UniFi-Migration. Ich habe auch Lumo einen Migrationsplan ausarbeiten lassen. Beide Systeme hatten über MCP Zugriff auf mein bestehendes Netzwerk und damit dieselben Voraussetzungen. Und Lumos Plan war wirklich nicht schlecht. Aber Claude hat an ein paar Dinge gedacht, die mir im Zweifelsfall eine Menge Ärger erspart hätten. Habe ich beispielsweise die SSH-Zugangsdaten meiner Access Points parat, falls bei der Migration etwas schiefgeht? Auch die Bereinigung des bestehenden Controllers vor dem Backup hatte Claude deutlich besser durchdacht. Vermutlich wäre ich mit Lumo und etwas mehr gemeinsamem Brainstorming ebenfalls ans Ziel gekommen. Für Opus war das Ganze aber fast schon eine Kleinigkeit.

Wenn ich eine KI an meine wichtigsten Daten lasse, dann will ich wissen, dass das System auch "Kleinigkeiten" beachtet, wenn es etwas tun soll, bei dem ich nicht immer auf Augenhöhe mitsprechen kann. Bei den aktuellen Versionen von Claude und ChatGPT habe ich dieses Gefühl, bei Lumo leider noch nicht.

Lumo war lange Zeit ausschließlich ein Chat. Als dann jedoch die Desktop-App kam, war ich begeistert: Skills und Anbindung an MCP-Server, was wollte ich mehr?

Das „volle“ Feature-Set gibt es bei Lumo aktuell nur in der Desktop-App. Was mir auf dem iPhone besonders fehlt, ist der Zugriff auf meine MCP-Server. Bei Claude kann ich den Zugriff über Custom-Header absichern, bei ChatGPT erreiche ich meine lokalen MCP-Server über den Secure MCP Tunnel, ohne sie öffentlich erreichbar machen zu müssen. Eine vergleichbare Lösung für meinen Anwendungsfall habe ich bei Lumo bisher nicht gefunden. Solange ich mit meinem MacBook im heimischen Netzwerk sitze, ist das für mich okay. Von unterwegs wird es dann schwierig.

So sind es einfach "Quality of Life"-Features, an die ich mich gewöhnt habe. Der Zugriff auf Codex oder Claude Code vom iPhone aus ist super und etwas, das ich fast täglich nutze. Bei Lumo aktuell nicht möglich.

## Mein KI-Dilemma

ChatGPT und Claude bieten mir aktuell eine Kombination aus Intelligenz und Funktionsumfang, die ich weder bei meinen lokalen Modellen noch bei Lumo finde. Gerade erst habe ich das Ton- und Videoverständnis von GPT-6.3 Astra für mich entdeckt und möchte es beim Videoschnitt in DaVinci Resolve schon nicht mehr missen. Zusammen mit dem Sprung in der Intelligenz hat das ChatGPT zu meinem Daily Driver gemacht. Und das, obwohl Claude mit Opus 5.6 gerade wieder an die [Spitze des Artificial Analysis Intelligence Index](https://artificialanalysis.ai/articles/claude-opus-5-6-and-sonnet-5-6) gesprungen ist.

Bereits im August 2025 kam [Epoch AI](https://epoch.ai/data-insights/consumer-gpu-model-gap) zu dem Ergebnis, dass die leistungsfähigsten LLMs, die auf einer einzelnen handelsüblichen Grafikkarte laufen, den Spitzenmodellen im Schnitt sechs bis zwölf Monate hinterherhinken. Klingt erstmal nach wenig. Aber ein Jahr ist in der KI-Entwicklung ein irre langer Zeitraum! Ende letzten Jahres hatten wir Claude Opus 4.5 und GPT-5.2. Da liegen Welten zwischen den damaligen und den heutigen Modellen!

Bei den großen Open-Weight-Modellen sieht es etwas besser aus. Sebastian Raschka hat sich [Anfang Dezember die Entwicklung genauer angesehen](https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html) und bei mehreren der führenden Open-Weight-Modelle zum Zeitpunkt ihrer Veröffentlichung einen Rückstand von zwei bis sechs Monaten festgestellt.

Proton wird vermutlich nicht bei jedem neuen Open-Weight-Release einen Austausch vornehmen und der Abstand von Lumo zu den neusten Spitzenmodellen fühlt sich zumindest eher nach sechs als nach zwei Monaten an. Aber es ist vielversprechend! Ich schwanke jedenfalls weiterhin zwischen "Ich möchte das _jetzt_ umsetzen können" und "Vielleicht sollte ich nicht alles mit diesen Modellen besprechen". Wenn Lumo aber im Laufe des Jahres 2027 an die jetzige Leistung und das jetzige Feature-Set herankommt, fällt ein Wechsel hoffentlich leichter - sofern die Top-Modelle dann nicht mit heute noch unvorstellbaren Leistungen um die Ecke kommen 😎
