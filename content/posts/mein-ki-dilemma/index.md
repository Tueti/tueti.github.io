---
author: ["Chrischi"]
title: "Mein KI-Dilemma - Claude, ChatGPT oder doch lieber private KI?"
slug: "mein-ki-dilemma-claude-chatgpt-oder-private-ki"
date: "2026-12-22"
draft: true
description: "Zwischen Intelligenz, Funktionsumfang und Datenschutz. Warum ich trotz Lumo oder eigener KI auf dem Mac immer wieder bei den großen Cloud-Anbietern lande und was mich daran stört."
summary: ""
ShowToc: true
TocOpen: false
tags: ["KI", "Künstliche Intelligenz", "Claude", "Proton", "ChatGPT", "Lumo", "Qwen", "lokale KI", "Mistral"]
categories: ["Künstliche Intelligenz"]
sitemap:
  priority: 0.5
cover:
  image: featured-image.webp
  caption: Erstellt von ChatGPT 6.3 Astra
---

KI ist mittlerweile im Alltag angekommen. All meine nicht-technischen Freunde nutzen es zumindest mal als Chat- oder Recherchepartner. Meine Frau lässt sich bei der Urlaubsplanung unterstützen und ich? Ich nutze es als Chat-Partner, als Agenten/Assistenten, als operative Kraft in meinem HomeLab, als Entwickler für private Apps. KI ist fest in meine Workflows integriert. Allerdings nicht ins Schreiben dieser Posts. Ich habe KI genutzt, um das Layout meines Themes anzupassen und auch für die schnellen Deployments und tatsächlich einen Skill, der einmal drüber schaut, ob meine Worte auch online gefunden werden und den roten Faden verfolgen - umschreiben tut die KI aber nichts! Das Schreiben bleibt weiterhin bei mir. Nur für Transparenzzwecke.

Wenn du aber schon andere Posts gelesen hast, dann weißt du auch, dass das Thema [Digitale Souveränität](https://tueti.space/categories/digitale-souveraenitaet/) mir ebenfalls am Herzen liegt. Nunja, KI hat in diesem Bereich nicht den allerbesten Ruf.

In diesem Post möchte ich einmal mein Dilemma darlegen. Leistungsstarke KI gegen die privaten Optionen. Wie viel Datenschutz bin ich für mehr Intelligenz bereit aufzugeben?

## Zwischen Intelligenz, Funktionen und Datenschutz

Das letzte Jahr habe ich als hauptsächliche KI *Claude Opus* benutzt. Claude ist seit geraumer Zeit der Platzhirsch, was die "[Benchmark-Intelligenz](https://artificialanalysis.ai/#intelligence)" angeht. Gerade gestern kam die neue Version Opus 5.6, die sich natürlich wieder auf Platz 1 der Rangliste setzte.

Claude hat mein *technisches Vertrauen* gewonnen: Eine Migration von einem UniFi Controller Docker-Container zu einem UniFi Hardware Controller? Kein Problem, eine Top-Begleitung und Umsetzung! Die Bereinigung von EXIF-Daten bei zehntausenden Fotos in meiner Foto-Mediathek (inkl. Identifizierung der Bilder, die bereinigt werden müssen)? Lief top! Administration von Home Assistant ist gar kein Problem und die Erstellung privater Apps (Web Apps und iOS Apps) läuft fast schon nebenbei (also außer, man erreicht mal wieder das Token-Limit des Abos). Claude hat das alles sauber gemacht.

Aber Claude war immer mein _Werkzeug_. Bei allgemeinen Aufgaben wirkte Claude immer etwas *steif*. Und für Bildgenerierung und Unterstützung beim Videoschnitt, konnte ich Claude sowieso nicht nutzen.

ChatGPT war immer eher der *coole Helfer*, aber bis vor Kurzem (eigentlich bis zu letzten Version Astra 6.2) hätte ich ChatGPT nicht an meine HomeLab-Themen gelassen. Irgendwie hatte ich nicht das Vertrauen in das Modell. Es machte "Spaß", mit ChatGPT zu schreiben, die Antworten waren visuell ansprechend, die alltäglichen Aufgaben sauber gelöst. Aber einwandfreie Umsetzungen bei meinem wichtigsten Systemen und Daten? Ne... Bis GPT 6.3 Astra diesen Monat veröffentlich wurde. Das Modell, was in den Benchmarks mein bis dato genutztes Opus 5.5 schlug.

Konnte ich nun "den coolen Helfer" auch für meine wichtigsten Aufgaben nutzen? Ja! ChatGPT erlangt gerade mein Vertrauen - und mehr noch: Das Modell kann nativ Ton und Video verarbeiten und mich so besser, als alle anderen Modelle, beim Videoschnitt in DaVinci Resolve Studio unterstützen!

Auch, wenn Claude Opus in den Benchmarks gerade wieder an ChatGPT Astra vorbeigezogen ist, ist dieses Feature für mich endlich ein Differenziator, der zusätzlichen Mehrwert bringt! Und gut genug bei technischen Themen (auf meinem Niveau) sind mittlerweile beide!

## Wo bleiben die privaten Optionen

Home Assistant, Bilder, Videos, NAS... Claude und ChatGPT sind bei mir an sehr vieles angebunden und immer, wenn ich wieder darüber nachdenke, will ich das im Kern nicht.

Aber es gibt leider für mich noch keine wirkliche Alternative. Auch mit meinem 64GB Unified Memory MacBook Pro (mit 400 GB/s Speicherbandbreite) stoße ich recht schnell an Limits bei lokaler KI: Qwen4-35B-A3B kriege ich gut hin mit sinnvoller Kontextgröße für Aufgaben, wie ich sie habe. Das neue Mistral 5 nano hingegen läuft nur mit überschaubarer (also kleiner) Kontextgröße.

Für mich sind das aktuell die beiden Vorzeigemodelle für lokale LLMs. Aber bei der Tiefe von Recherchen, Analysen von Dokumenten in Paperless oder der Konfiguration von Home Assistant erkennt man Unterschiede zu den Top-US-Modellen von Anthropic und OpenAI.

Es heißt, lokale KI sei "nur noch" ein Jahr hinter den Top-Modellen - doch im letzten Jahr hat sich einfach irre viel getan! Allein der Sprung von Claude Opus 5 (Juli 2026) zu Opus 5.6 (Dezember 2026) ist enorm. Bei ChatGPT genauso. GPT-6.3 ist in allen Belangen spürbar besser als GPT-5.6. Hier ist der zeitliche Abstand ähnlich, Juni 2026 zu Dezember 2026. Wenn wir von *einem Jahr* sprechen, sind wir bei Opus 4.5 und ChatGPT 5.3.

Es gibt auch Cloud-Modelle, die Datenschutz versprechen. Ganz aktiv positioniert sich hier [Proton](https://proton.me/de) mit seiner KI [Lumo](https://lumo.proton.me/). Proton unternimmt große Anstrengungen, die hauseigene KI, die auf Open-Weight Modellen basiert, angenehm nutzbar zu machen. Mittlerweile kann man Skills hinterlegen, in der Desktop App MCP Server anbinden und deren API nutzen (mit einem [Abo sogar mit $50 pro Monat an Guthaben](https://proton.me/de/lumo/pricing)). So könnte man die private KI beispielsweise an eigene Agenten-Systeme, wie Hermes anbinden. Aber auch die besten OpenWeight-Modelle sind 6-12 Monate hinter den Top-Modellen. Also wieder: Claude 5 & GPT-5.6.

Es ist nicht mal so, dass ich *FOMO* habe und unbedingt das Beste nutzen will. Aber ich merke, dass beispielsweise die kleineren Kontextfenster mich limitieren. Kontext wird viel früher komprimiert bei diesen Modellen. Und ich habe speziell Lumo mit Opus 5.5 verglichen (unter anderem bei der Migration meines UniFi Controllers) und die Plantiefe und die Detail-Liebe waren bei Opus deutlich ausgefeilter.

Zusätzlich kommen Einschränkungen, wie die Desktop App und die mobile App, die keine Feature-Parität haben. Die angebundenen MCP-Server sind von unterwegs nicht zu erreichen, da dies nur in der Desktop-App funktioniert. Es sind also *Quality-of-Life*-Features, die fehlen und die dafür sorgen, dass ich doch immer wieder bei ChatGPT oder Claude lande.

## Mein Dilemma - Claude, ChatGPT oder doch lieber private KI?

