# Appunti Behringer NEUTRON

**Guida non ufficiale in italiano al sintetizzatore semi-modulare parafonico Behringer NEUTRON**

[![Licenza: CC BY-NC-SA 4.0](https://img.shields.io/badge/Licenza-CC%20BY--NC--SA%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.it)
![Versione](https://img.shields.io/badge/versione-1.1-blue.svg)
![Lingua](https://img.shields.io/badge/lingua-italiano-green.svg)

Il Neutron sembra un sintetizzatore semplice: due oscillatori, un filtro, due inviluppi, un LFO e qualche effetto. In realtà nasconde decine di funzioni accessibili con combinazioni di tasti e una patchbay da 56 punti in cui quasi tutto è già collegato. Il Quick Start Guide descrive ogni controllo in una riga; questi appunti spiegano **cosa fa ogni controllo, perché suona in quel modo e come usarlo**, con schemi, grafici, esperimenti pratici e 14 patch d’esempio illustrate.

📄 **[Scarica il PDF](appunti-neutron-12-2026_rev-1.1.pdf)** (A4, 70 pagine, stampabile, con segnalibri e indice cliccabile)

---

## Cosa contiene

| Sezione | Argomenti |
|---|---|
| **Introduzione** | cos’è il Neutron, panoramica del pannello e del retro, percorso del segnale, collegamento e accensione, patch di partenza |
| **Oscillatori (VCO)** | range e tune, OSC MIX, le cinque forme d’onda, blend o switch, larghezza dell’impulso, sync, accordatura |
| **Parafonia** | modalità parafonica, priorità delle note, retrigger degli inviluppi, funzioni dall’app |
| **Filtro (VCF)** | multimodo a 12 dB/ottava, risonanza, key tracking, modulazioni da LFO, inviluppo, mod wheel, aftertouch e velocity, uscita VCF 2 e filtro notch |
| **Inviluppi, VCA e rumore** | i due ADSR, inviluppo 1 e VCA, VCA BIAS, rumore |
| **LFO** | forme e velocità, key sync, il menu nascosto dell’LFO, ordine delle forme e fase |
| **Overdrive e delay** | saturazione, delay BBD |
| **Sample & hold, slew e attenuatori** | sample & hold, slew rate limiter e portamento, attenuatori |
| **Patchbay** | regole di base, collegamenti normalizzati, ognuno dei 32 ingressi e delle 24 uscite spiegato con una prova pratica |
| **Patch d’esempio** | 14 patch originali (bassi, lead, pluck, pad, drone, effetti, ritmi e percussioni): per ognuna lo schema del pannello con manopole, LED e cavi, la tabella delle impostazioni e cosa provare |
| **MIDI, USB e software** | MIDI IN e THRU, canale MIDI con i DIP switch, USB, sequencer CV/gate e tastiera MIDI insieme, app e firmware, Poly Chain, Eurorack, promemoria delle funzioni nascoste |
| **Appendice** | tensioni della patchbay, specifiche tecniche, routing di default, note sui filtri, note sugli inviluppi, **glossario** |
| **Patch sheet** | scheda vuota da stampare per annotare i tuoi suoni |

## Perché questi appunti

- **Si impara facendo.** Ogni jack della patchbay è spiegato con una prova da fare subito: colleghi un cavo, giri una manopola e ascolti cosa cambia.
- **Le funzioni nascoste, in chiaro.** Menu dell’LFO e del filtro, modalità blend/switch, priorità delle note, retrigger: tutte le combinazioni di tasti raccolte e spiegate, con un promemoria finale.
- **Patch da leggere a colpo d’occhio.** Ogni patch mostra il pannello del Neutron con le manopole già ruotate, i LED accesi e i cavi numerati, pensati anche per la stampa in bianco e nero.
- **Teoria quanto basta.** Armoniche, risonanza, auto-oscillazione e inviluppi sono spiegati in appendice per capire il suono, non per fare un esame di elettronica; un glossario raccoglie tutti i termini tecnici.
- **Verificati sul manuale ufficiale.** Specifiche e descrizioni dei controlli fanno riferimento al Quick Start Guide Behringer.

## A chi è rivolto

A chi ha appena preso un Neutron e vuole capirlo davvero, a chi arriva da synth “chiusi” e muove i primi passi con la patchbay, a chi lo usa con un sequencer CV/gate o in un setup Eurorack o dawless e cerca un riferimento rapido in italiano.

## Licenza

Quest’opera è distribuita con licenza **[Creative Commons Attribuzione – Non commerciale – Condividi allo stesso modo 4.0 Internazionale (CC BY-NC-SA 4.0)](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.it)**.

Puoi copiarla, stamparla, condividerla e modificarla, a patto di:
- **citare** l’autore e il titolo, con il link alla licenza, e indicare le eventuali modifiche;
- **non usarla per scopi commerciali**;
- **distribuire le versioni modificate con la stessa licenza**.

## Nota legale

Documento **non ufficiale**, non affiliato né approvato da Behringer o Music Tribe. Behringer e Neutron sono marchi dei rispettivi proprietari, citati solo a scopo descrittivo. Marchi e loghi restano dei rispettivi proprietari e non sono coperti dalla licenza; schemi e grafici sono originali dell’autore. Le patch d’esempio sono originali, ispirate al *NEUTRON Patchbook* di LFO Store (Otto K. Schwarz, Nick Klimenko) e alle patch condivise su [patch-library.net](https://patch-library.net): il Patchbook e i suoi file audio non fanno parte di questi appunti. Alcune funzioni nascoste dipendono dalla versione del firmware. Le informazioni sono fornite “così come sono”, senza garanzie: in caso di dubbio verifica sullo strumento e sul manuale ufficiale.

## Segnalazioni e contributi

Hai trovato un errore, una funzione descritta male o un comportamento diverso sul tuo firmware? Apri una **[Issue](../../issues)** indicando la pagina e, se possibile, la versione del firmware. Proposte di patch d’esempio sono benvenute.

## Versioni

- **1.1** – dicembre 2026 – prima pubblicazione.

---

© 2026 xBrain · *Appunti Behringer NEUTRON* · CC BY-NC-SA 4.0
