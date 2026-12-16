# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Om-mig-side

Konges første projekt: en simpel om-mig-side med navn, 3 interesser og et billede-felt.

- Alt ligger i én fil: `index.html` (HTML, CSS og lidt JavaScript).
- Ingen build-, lint- eller test-kommandoer. Ingen afhængigheder og ingen internetforbindelse nødvendig.
- Åbn siden: dobbeltklik på `index.html`, eller kør `open index.html` i mappen.

## Terminal-design
Siden ligner en terminal (hacker-stil). Man skriver kommandoer (`help`, `whoami`, `interesser`, `traening`, `foto`, `clear` og det skjulte `ronaldo`) eller klikker på genvejsknapperne.
- Alle kommandoer ligger i objektet `kommandoer` i `<script>` i `index.html`. En ny kommando tilføjes dér med `info` og `koer()`. En ny genvejsknap tilføjes i `.genveje` med `data-cmd`.

## Billede-feltet
Kommandoen `foto` åbner en skjult `<input type="file">`, og billedet vises lokalt via `URL.createObjectURL`. Det uploades ikke og huskes ikke efter genindlæsning.

## Regler
Følg rod-CLAUDE.md i Claude Lab (dansk, begyndervenligt, plan før byg, slet intet uden ja).
