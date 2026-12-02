---
title: Synopsis
description: '- programdokumentation'
permalink: /synopsis
---
En synopsis (bestemt form: _synopsen_) er en

> kortfattet, mere eller mindre detaljeret udkast til en planlagt film, bog el.lign. (kilde: ordnet.dk).

Vejledning til Programmering B skriver:

> Eksamensprojektet består af et produkt og en **synopsis**. Synopsen (...) har et omfang på 5-8 normalsider, eksklusiv koder, rutediagrammer, bilag mm.

I faget programmering betegner synopsen altså en beskrivelse af og vejledning til et program.
Vejledningen uddyber det således:

> En synopsis skal forstås som en tekst, der skrives til eksaminator og censor som forberedelse til den mundtlige eksamen. Det vil sige, at en synopsis giver censor og eksaminator et overblik over projektet i form af relevante abstrakte dokumentationsformer og passende forklaringer i almindelig tekst. I synopsen inddrages diagrammer og andre visualiseringer, der kan billedliggøre elevernes tanker om struktureringen af deres software. Endvidere gennemgås udvalgte dele af softwaren på kodeniveau.

I synopsen dokumenterer man sin løsning. Det gælder altså om, at forklare relevante anvendte teknologier og den overordnede arkitektur - ved hjælp af skærmbilleder, diagrammer, pseudo-kode osv, og en gennemgang af udvalgte, centrale kode-eksempler.

Man kan også med fordel kort dokumentere hvordan brugeren anvender programmet - altså programmets anvendelse og funktioner - i et særskilt afsnit. Husk skærmbilleder.

Husk også henvisninger. Det er et krav, at der inddrages pålidelige og officielle kilder. I programmering er det som regel den officielle dokumentation eller lignende troværdige referencer.

Se [eksempel på opbygning af synopsis ↗️]({% link sider/synopsis-skabelon.md %}).

Læs også mere i kapitel 5.6 Synopsis i [lærebogen hos Systime](https://programmering.systime.dk/?id=200).

## AI

Vær særlig opmærksom på at dokumentere brugen af AI.

Hvis der anvendes AI, skal der bruges instruktionsfiler som tilføjes projektet. Instruktionsfiler (fx `AGENTS.md`, `copilot-instructions.md`) skal betragtes som en del af koden og anbringes i bilag.

Relevant prompt-historik skal dokumenteres i bilag. Bed evt. din AI om at logge al kommunikation til en log-fil.

AI-genereret kode skal deklareres - det skal altså fremgå at det er genereret af AI.
