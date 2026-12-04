# Politecnico di Milano — Censimento Integrale Ecosistema Associazioni (Riconosciute + Non Riconosciute), Liste, Gruppi e Grafo dei Collegamenti

- **Data di riferimento analisi:** `2026-12-04`
- **Database isolato creato:** `polimi_ecosistema.sqlite` (`23,118` nodi Instagram raccolti, `29,103` archi diretti salvati)
- **Totale realtà PoliMi censite:** `113` (riconosciute all'Albo, team ufficiali, liste elettorali, associazioni non riconosciute, gruppi formali/informali e hub studenteschi)
- **Collegamenti diretti tra realtà PoliMi (`org_connections`):** `1205` archi diretti (`278` coppie reciproche `⇄`)

## Riepilogo per Stato di Riconoscimento e Attività

| Stato Riconoscimento | Totale | Su Instagram | Attive (≤90g) | Mod./Poco (91–365g) | Inattive (>365g) | 0 Post / Private | Non su IG |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `RICONOSCIUTA_ALBO` | 35 | 32 | 28 | 3 | 1 | 0 | 3 |
| `TEAM_UFFICIALE` | 12 | 11 | 10 | 0 | 1 | 0 | 1 |
| `LISTA_ELETTORALE` | 4 | 4 | 4 | 0 | 0 | 0 | 0 |
| `NON_RICONOSCIUTA_O_INFORMALE` | 52 | 52 | 19 | 6 | 22 | 5 | 0 |
| `HUB_COMMUNITY_POLIMI` | 5 | 5 | 4 | 0 | 0 | 1 | 0 |
| `HUB_ISTITUZIONALE` | 5 | 5 | 5 | 0 | 0 | 0 | 0 |

## Tabella Integrale 1:1 — Tutte le Realtà PoliMi, Ultimi 10 Post e Gradi di Collegamento

Legenda colonne gradi: `In` = altre realtà PoliMi che la seguono, `Out` = realtà PoliMi che segue, `⇄` = collegamenti reciproci, `Min°` = grado minimo di separazione BFS dagli 8 hub PoliMi, `Deg(Assoc/Stud/PoliNet/Svolta/LA/SI/Terna)` = grado di separazione specifico da `@polimiassociazioni`, `@studenti.polimi`, `@polinetwork_`, `@svoltastudenti`, `@poli_listaperta`, `@studenti.indipendenti.polimi`, `@la_terna_sinistrorsa`.

| # | ID | Riconoscimento | Categoria | Nome | Sito | Instagram | Follower | Stato | Giorni | In / Out / ⇄ | Min° | Gradi BFS (Assoc/Stud/Net/Svo/LA/SI/Ter) | Date Ultimi 10 Post |
| ---: | :--- | :--- | :--- | :--- | :--- | :--- | ---: | :--- | ---: | :---: | ---: | :---: | :--- |
| [001] | `polimi-off-035` | `LISTA_ELETTORALE` | `LISTA_RAPPRESENTANZA` | Svoltastudenti | [Sito](http://svo.lt/a-join-us) | [@svoltastudenti](https://www.instagram.com/svoltastudenti/) | 15.715 | `ATTIVA` | 0 | 48/10/7 | 0° | `1/1/1/0/1/2/2` | 2026-12-04, 2026-12-03, 2026-12-02, 2026-12-01, 2026-11-30, 2026-11-29, 2026-11-27, 2026-11-26, 2026-11-25, 2026-11-25 |
| [002] | `polimi-off-032` | `LISTA_ELETTORALE` | `LISTA_RAPPRESENTANZA` | La Terna Sinistrorsa | [Sito](https://linktr.ee/la_terna_sinistrorsa) | [@la_terna_sinistrorsa](https://www.instagram.com/la_terna_sinistrorsa/) | 8.303 | `ATTIVA` | 0 | 30/8/3 | 0° | `1/2/2/2/2/1/0` | 2026-12-04, 2026-12-01, 2026-11-30, 2026-11-29, 2026-11-28, 2026-11-27, 2026-11-26, 2026-11-25, 2026-11-24, 2026-11-24 |
| [003] | `polimi-off-033` | `LISTA_ELETTORALE` | `LISTA_RAPPRESENTANZA` | Lista Aperta per il Diritto allo Studio | [Sito](https://poli-listaperta.it) | [@poli_listaperta](https://www.instagram.com/poli_listaperta/) | 12.155 | `ATTIVA` | 6 | 25/5/3 | 0° | `1/1/1/1/0/2/2` | 2026-11-27, 2026-11-23, 2026-11-18, 2026-11-18, 2026-11-16, 2026-11-16, 2026-11-09, 2026-10-31, 2026-10-27*, 2026-10-27 |
| [004] | `polimi-off-034` | `LISTA_ELETTORALE` | `LISTA_RAPPRESENTANZA` | Studenti Indipendenti | [Sito](https://linktr.ee/studenti.indipendenti.polimi) | [@studenti.indipendenti.polimi](https://www.instagram.com/studenti.indipendenti.polimi/) | 9.340 | `ATTIVA` | 0 | 24/6/2 | 0° | `1/2/1/2/2/0/1` | 2026-12-04, 2026-12-02, 2026-12-01, 2026-11-30, 2026-11-27, 2026-11-24, 2026-11-24, 2026-11-23, 2026-11-20, 2026-11-20 |
| [005] | `polimi-off-042` | `RICONOSCIUTA_ALBO` | `ASSOCIAZIONE` | Tavolo delle Associazioni | [Sito](http://linktr.ee/polimiassociazioni) | [@polimiassociazioni](https://www.instagram.com/polimiassociazioni/) | 2.893 | `ATTIVA` | 79 | 37/49/32 | 0° | `0/2/1/1/1/1/1` | 2026-09-16, 2026-04-16, 2026-04-07, 2026-03-09, 2025-10-02, 2025-09-18, 2025-05-19, 2025-04-04, 2024-10-25, 2024-10-12 |
| [006] | `polimi-off-021` | `RICONOSCIUTA_ALBO` | `MEDIA_STUDENTESCO` | Poli.Radio | [Sito](https://www.poliradio.it) | [@poliradio](https://www.instagram.com/poliradio/) | 5.833 | `ATTIVA` | 0 | 29/22/13 | 1° | `1/1/1/1/1/1/1` | 2026-12-04, 2026-12-03, 2026-12-03, 2026-12-02, 2026-12-02, 2026-12-01, 2026-12-01, 2026-11-28, 2026-11-27, 2026-11-26 |
| [007] | `polimi-off-025` | `RICONOSCIUTA_ALBO` | `ASSOCIAZIONE` | Poliedro | [Sito](https://linktr.ee/poliedro) | [@poliedro.polimi](https://www.instagram.com/poliedro.polimi/) | 3.674 | `ATTIVA` | 14 | 29/30/18 | 1° | `1/1/1/1/2/1/1` | 2026-11-20, 2026-11-06, 2026-10-26, 2026-10-19, 2026-10-03, 2026-10-02, 2026-09-21, 2026-08-07, 2026-06-24, 2026-06-01 |
| [008] | `polimi-off-007` | `RICONOSCIUTA_ALBO` | `ASSOCIAZIONE` | Entrepreneurship Club Polimi | [Sito](https://linktr.ee/eclubpolimi) | [@eclubpolimi](https://www.instagram.com/eclubpolimi/) | 2.980 | `ATTIVA` | 3 | 28/20/13 | 1° | `1/2/1/2/1/1/1` | 2026-12-01, 2026-11-27, 2026-10-12, 2026-09-07, 2026-08-31, 2026-07-01, 2026-06-26, 2026-06-16, 2026-05-09, 2026-05-07 |
| [009] | `polimi-off-011` | `RICONOSCIUTA_ALBO` | `ASSOCIAZIONE` | Polimi Data Scientists | [Sito](http://polimidatascientists.it/l) | [@polimidatascientists](https://www.instagram.com/polimidatascientists/) | 2.054 | `ATTIVA` | 0 | 23/11/10 | 1° | `1/2/1/2/2/2/2` | 2026-12-04, 2026-12-01, 2026-11-27, 2026-11-25, 2026-11-24, 2026-11-20, 2026-11-17, 2026-11-15, 2026-11-04, 2026-11-04 |
| [010] | `polimi-off-003` | `RICONOSCIUTA_ALBO` | `ASSOCIAZIONE` | Automatition Engineering Association (AEA) | [Sito](https://linktr.ee/aeapolimi) | [@aeapolimi](https://www.instagram.com/aeapolimi/) | 2.096 | `ATTIVA` | 15 | 22/28/17 | 1° | `1/1/1/1/1/2/2` | 2026-11-19, 2026-09-22, 2026-09-16, 2026-05-14, 2026-05-01, 2026-04-24, 2026-04-21, 2026-04-13, 2026-04-02, 2026-04-02 |
| [011] | `polimi-off-005` | `RICONOSCIUTA_ALBO` | `ASSOCIAZIONE` | Biomedical Engineering Association (BEA) | [Sito](https://linktr.ee/beapolimi) | [@beapolimi](https://www.instagram.com/beapolimi/) | 3.938 | `ATTIVA` | 1 | 21/20/13 | 1° | `1/2/1/2/2/2/1` | 2026-12-02, 2026-11-26, 2026-11-24, 2026-11-23, 2026-11-20, 2026-11-20, 2026-11-18, 2026-11-17, 2026-11-16, 2026-11-16 |
| [012] | `polimi-off-004` | `RICONOSCIUTA_ALBO` | `ASSOCIAZIONE` | Board of European Students of Tecnology Milan (BEST) | [Sito](https://linktr.ee/BEST_Milan) | [@best.milan](https://www.instagram.com/best.milan/) | 2.656 | `ATTIVA` | 31 | 20/31/14 | 1° | `1/1/1/1/1/1/1` | 2026-11-03, 2026-10-28, 2026-10-01, 2026-03-23, 2026-02-13, 2025-12-10, 2025-11-26, 2025-11-14, 2025-10-24, 2025-09-21 |
| [013] | `polimi-off-002` | `RICONOSCIUTA_ALBO` | `ASSOCIAZIONE` | Associazione degli Ingegneri Matematici (AIM) | [Sito](https://linktr.ee/AIM_mate) | [@aim.mate](https://www.instagram.com/aim.mate/) | 2.465 | `ATTIVA` | 6 | 20/9/5 | 1° | `1/2/2/2/2/2/2` | 2026-11-27, 2026-11-15, 2026-11-05, 2026-11-02, 2026-10-30, 2026-10-24, 2026-10-21, 2026-10-13, 2026-10-08, 2026-10-05 |
| [014] | `polimi-off-013` | `RICONOSCIUTA_ALBO` | `ASSOCIAZIONE` | Politecnico Open Unix Labs (POUL) | [Sito](https://poul.org/links/) | [@poul.polimi](https://www.instagram.com/poul.polimi/) | 1.864 | `ATTIVA` | 15 | 20/33/14 | 1° | `1/2/1/1/2/1/1` | 2026-11-19, 2026-10-28, 2026-10-13, 2026-09-21, 2026-09-18, 2026-04-29, 2026-04-16, 2026-03-19, 2026-03-07, 2026-02-17 |
| [015] | `polimi-off-010` | `RICONOSCIUTA_ALBO` | `ASSOCIAZIONE` | Nanoscience Innovation and Nanotechnology Engineering (NINE) | [Sito](https://www.nine-polimi.it) | [@nine.polimi](https://www.instagram.com/nine.polimi/) | 1.069 | `ATTIVA` | 18 | 19/17/9 | 1° | `1/1/1/2/2/1/2` | 2026-11-15, 2026-11-12, 2026-11-04, 2026-10-15, 2026-10-14, 2026-10-07, 2026-10-04, 2026-09-26, 2026-09-22, 2026-09-13 |
| [016] | `polimi-off-040` | `RICONOSCIUTA_ALBO` | `ASSOCIAZIONE` | PoliHERo | [Sito](https://linktr.ee/poli.her.o) | [@poli.her.o](https://www.instagram.com/poli.her.o/) | 2.119 | `POCO_ATTIVA` | 189 | 18/24/12 | 1° | `1/1/2/1/2/1/1` | 2026-05-28, 2026-05-19, 2026-03-15, 2026-03-08, 2026-03-04, 2026-02-26, 2026-02-17, 2025-11-20, 2025-11-18, 2025-10-09 |
| [017] | `polimi-off-028` | `RICONOSCIUTA_ALBO` | `ASSOCIAZIONE` | Erasmus Student Network (ESN) | [Sito](https://linktr.ee/esnpolimi) | [@esnpolimi](https://www.instagram.com/esnpolimi/) | 15.798 | `ATTIVA` | 0 | 16/4/2 | 1° | `1/1/2/2/2/2/1` | 2026-12-04, 2026-12-03, 2026-11-30*, 2026-11-30, 2026-11-30, 2026-11-28, 2026-11-26, 2026-11-23, 2026-11-23, 2026-11-18 |
| [018] | `polimi-off-019` | `RICONOSCIUTA_ALBO` | `ASSOCIAZIONE` | Polifonia | [Sito](https://linktr.ee/polifonia.polimi) | [@polifoniapolimi](https://www.instagram.com/polifoniapolimi/) | 2.661 | `INATTIVA` | 380 | 15/22/11 | 1° | `1/1/1/1/1/2/1` | 2025-11-18, 2025-10-08, 2025-10-02, 2025-09-24, 2025-09-15, 2025-06-02, 2025-05-31, 2025-05-29, 2025-05-20, 2025-05-19 |
| [019] | `polimi-off-009` | `RICONOSCIUTA_ALBO` | `ASSOCIAZIONE` | Milan Engineering Student Association (MESA) | [Sito](http://eestecmi.it) | [@eestec.lcmilan.mesa](https://www.instagram.com/eestec.lcmilan.mesa/) | 2.180 | `ATTIVA` | 17 | 15/24/9 | 1° | `1/1/1/1/2/2/1` | 2026-11-16, 2026-11-09, 2026-10-20, 2026-09-07, 2026-09-06, 2026-05-19, 2026-04-16, 2026-04-10, 2026-03-30, 2026-03-01 |
| [020] | `polimi-off-027` | `RICONOSCIUTA_ALBO` | `ASSOCIAZIONE` | SITPolimi | [Sito](https://luma.com/pl2pk02j) | [@sitpolimi](https://www.instagram.com/sitpolimi/) | 1.834 | `ATTIVA` | 15 | 14/19/7 | 1° | `1/1/1/1/2/1/1` | 2026-11-19, 2026-10-19, 2026-10-16, 2026-10-08, 2026-09-21, 2026-06-26*, 2026-05-14, 2026-05-14, 2026-04-21, 2026-04-03 |
| [021] | `polimi-off-036` | `RICONOSCIUTA_ALBO` | `ASSOCIAZIONE` | Analogpolimi | [Sito](https://linktr.ee/analogpolimi) | [@analogpolimi](https://www.instagram.com/analogpolimi/) | 5.579 | `ATTIVA` | 8 | 13/4/1 | 1° | `1/2/1/2/2/2/2` | 2026-11-26, 2026-11-26, 2026-11-26, 2026-11-23, 2026-11-23, 2026-11-23, 2026-11-16, 2026-11-16, 2026-11-16, 2026-11-12 |
| [022] | `polimi-off-020` | `RICONOSCIUTA_ALBO` | `ASSOCIAZIONE` | PoliMovies | [Sito](https://linktr.ee/politecnico.movies) | [@poli.movies](https://www.instagram.com/poli.movies/) | 1.458 | `ATTIVA` | 0 | 12/36/11 | 1° | `1/1/1/1/1/1/1` | 2026-12-04, 2026-12-01, 2026-11-24, 2026-11-17, 2026-11-10, 2026-11-08*, 2026-11-03, 2026-10-27, 2026-10-20, 2026-10-13 |
| [023] | `polimi-off-026` | `RICONOSCIUTA_ALBO` | `ASSOCIAZIONE` | Resilient - GAP | [Sito](https://linktr.ee/resilientgap) | [@resilient_gap](https://www.instagram.com/resilient_gap/) | 1.678 | `ATTIVA` | 9 | 11/15/6 | 1° | `1/1/1/1/1/1/1` | 2026-11-25, 2026-11-25, 2026-11-19, 2026-11-09, 2026-11-05, 2026-10-19, 2026-10-16, 2026-10-08, 2026-09-23, 2026-09-21 |
| [024] | `polimi-off-024` | `RICONOSCIUTA_ALBO` | `ASSOCIAZIONE` | Enactus Polimi | [Sito](https://linktr.ee/enactuspolimi) | [@enactuspolimi](https://www.instagram.com/enactuspolimi/) | 1.144 | `ATTIVA` | 53 | 11/26/9 | 1° | `1/1/1/1/1/2/1` | 2026-10-12, 2026-09-17, 2026-04-08, 2025-12-03, 2025-10-15, 2025-10-06, 2025-10-06, 2025-04-02, 2024-11-18, 2024-10-16 |
| [025] | `polimi-off-041` | `RICONOSCIUTA_ALBO` | `ASSOCIAZIONE` | PoliMi Social Games | [Sito](https://linktr.ee/polimisocialgames) | [@polimisocialgames](https://www.instagram.com/polimisocialgames/) | 697 | `ATTIVA` | 0 | 9/6/5 | 1° | `1/2/1/2/2/1/1` | 2026-12-04, 2026-11-27, 2026-11-21, 2026-11-10, 2026-11-01, 2026-10-21, 2026-10-16, 2026-10-07, 2026-10-02*, 2026-09-25 |
| [026] | `polimi-off-016` | `RICONOSCIUTA_ALBO` | `ASSOCIAZIONE` | CRES | [Sito](https://forms.gle/Eixy5FegYRMiqjXk9) | [@cres_polimi](https://www.instagram.com/cres_polimi/) | 684 | `ATTIVA` | 7 | 9/14/7 | 1° | `1/2/1/1/2/2/1` | 2026-11-27, 2026-11-06, 2026-10-09, 2026-10-06, 2026-09-17, 2026-09-14, 2026-08-07, 2026-07-25, 2026-07-03, 2026-06-30 |
| [027] | `polimi-off-022` | `RICONOSCIUTA_ALBO` | `ASSOCIAZIONE` | Il Teatro delle Biglie | [Sito](https://teatrodellebiglie.it) | [@teatrodellebiglie](https://www.instagram.com/teatrodellebiglie/) | 2.202 | `ATTIVA` | 9 | 8/15/6 | 1° | `1/2/1/2/2/2/1` | 2026-11-24, 2026-10-26, 2026-10-15, 2026-10-08, 2026-10-01, 2026-09-23, 2026-09-16, 2026-09-14, 2026-09-12, 2026-09-11 |
| [028] | `polimi-off-031` | `RICONOSCIUTA_ALBO` | `ASSOCIAZIONE` | Scacchi Polimi | - | [@scacchipolimi](https://www.instagram.com/scacchipolimi/) | 1.222 | `ATTIVA` | 2 | 8/3/1 | 1° | `1/1/2/2/2/2/2` | 2026-12-02, 2026-11-17, 2026-11-11, 2026-11-03, 2025-10-24, 2024-10-01, 2023-04-13, 2023-03-17, 2022-03-18, 2021-05-27 |
| [029] | `polimi-off-030` | `RICONOSCIUTA_ALBO` | `ASSOCIAZIONE` | Alpine Polimi | [Sito](http://linktr.ee/alpinepolimi) | [@alpinepolimi](https://www.instagram.com/alpinepolimi/) | 2.837 | `ATTIVA` | 12 | 6/15/4 | 1° | `1/1/1/1/1/1/2` | 2026-11-22, 2026-11-19, 2026-11-09, 2026-11-05*, 2026-11-03, 2026-10-28, 2026-10-24, 2026-05-07, 2026-04-10, 2026-03-02 |
| [030] | `polimi-off-001` | `RICONOSCIUTA_ALBO` | `ASSOCIAZIONE` | Associazione Studenti Architettura Polimi (ASAP) | [Sito](https://substack.com/@asapolimi) | [@asap.polimi](https://www.instagram.com/asap.polimi/) | 2.110 | `ATTIVA` | 0 | 4/2/1 | 1° | `1/2/1/1/2/2/2` | 2026-12-04, 2026-12-03, 2026-11-26, 2026-11-23, 2026-11-21, 2026-11-13, 2026-11-12, 2026-11-11, 2026-11-09, 2026-11-06 |
| [031] | `polimi-off-037` | `RICONOSCIUTA_ALBO` | `ASSOCIAZIONE` | Indian Students Group PoliMI - ISA | [Sito](https://forms.gle/8cEvn5F84FAr1LAr6) | [@isa.polimi](https://www.instagram.com/isa.polimi/) | 1.752 | `ATTIVA` | 22 | 4/4/2 | 1° | `2/1/1/2/2/1/2` | 2026-11-12, 2026-11-07, 2026-10-11, 2026-09-30, 2026-09-25, 2026-06-29, 2026-06-06, 2026-06-05, 2026-06-05, 2026-05-29 |
| [032] | `polimi-off-023` | `RICONOSCIUTA_ALBO` | `ASSOCIAZIONE` | Techno Optimist Polimi (TOP) | [Sito](https://forms.gle/dWamFDe9bh39ZWZL9) | [@top.polimi](https://www.instagram.com/top.polimi/) | 275 | `POCO_ATTIVA` | 205 | 4/19/4 | 1° | `1/1/1/1/2/1/2` | 2026-05-12, 2026-05-07, 2026-05-02, 2026-04-29, 2026-04-28, 2025-12-18, 2025-12-10, 2025-12-05, 2025-10-14, 2025-09-29 |
| [033] | `polimi-off-029` | `RICONOSCIUTA_ALBO` | `ASSOCIAZIONE` | Poliran | [Sito](https://forms.gle/wZseVXLsNkTbb6pT9) | [@polimi_iran](https://www.instagram.com/polimi_iran/) | 3.757 | `MODERATAMENTE_ATTIVA` | 163 | 2/0/0 | 1° | `2/2/1/2/2/2/3` | 2026-06-24, 2026-05-22, 2026-05-22, 2026-05-19, 2026-04-08, 2026-04-02, 2025-09-07, 2024-04-06, 2023-12-07, 2023-12-01 |
| [034] | `polimi-off-039` | `RICONOSCIUTA_ALBO` | `ASSOCIAZIONE` | M.A.S. Mantova Archi Students | - | [@mantovaarchistudents](https://www.instagram.com/mantovaarchistudents/) | 499 | `ATTIVA` | 28 | 2/4/2 | 1° | `2/1/2/2/2/2/2` | 2026-11-06, 2026-10-26, 2026-10-16, 2026-10-09, 2026-09-26, 2026-09-25, 2026-05-21, 2026-05-18, 2026-03-24, 2026-03-23 |
| [035] | `polimi-off-018` | `RICONOSCIUTA_ALBO` | `ASSOCIAZIONE` | Passion Lab | [Sito](https://www.passionlabpolimi.it/) | [@passionlab.polimi](https://www.instagram.com/passionlab.polimi/) | 797 | `ATTIVA` | 3 | 1/7/1 | 1° | `2/1/2/1/1/1/1` | 2026-11-30, 2026-11-28, 2026-11-20*, 2026-11-07, 2026-10-25, 2026-10-25, 2026-10-20, 2026-10-17, 2026-10-17, 2026-10-15 |
| [036] | `polimi-off-006` | `RICONOSCIUTA_ALBO` | `ASSOCIAZIONE` | DeLTA - Decentralized Leadership and Technologies Association | [Sito](http://deltapolimi.org) | [@deltapolimi](https://www.instagram.com/deltapolimi/) | 109 | `ATTIVA` | 21 | 1/2/1 | 1° | `1/2/2/2/2/2/2` | 2026-11-13, 2026-11-05, 2026-11-03, 2026-10-28, 2026-10-25, 2026-10-21, 2026-10-18, 2026-10-14, 2026-10-11 |
| [037] | `polimi-off-015` | `RICONOSCIUTA_ALBO` | `ASSOCIAZIONE` | Cattolici Popolari | - | - | - | `NON_TROVATA_SU_IG` | - | 0/0/0 | - | `-/-/-/-/-/-/-` | - |
| [038] | `polimi-off-017` | `RICONOSCIUTA_ALBO` | `ASSOCIAZIONE` | GBU Milano Politecnico | - | - | - | `NON_TROVATA_SU_IG` | - | 0/0/0 | - | `-/-/-/-/-/-/-` | - |
| [039] | `polimi-off-038` | `RICONOSCIUTA_ALBO` | `ASSOCIAZIONE` | MEAP - Mechanical Engineering and Architecture Piacenza | - | - | - | `NON_TROVATA_SU_IG` | - | 0/0/0 | - | `-/-/-/-/-/-/-` | - |
| [040] | `polimi-off-014` | `TEAM_UFFICIALE` | `TEAM_STUDENTESCO` | Skyward experimental Rocketry | [Sito](https://skywarder.eu/) | [@skyward_er](https://www.instagram.com/skyward_er/) | 9.905 | `ATTIVA` | 5 | 31/20/18 | 1° | `1/1/1/1/2/2/1` | 2026-11-28, 2026-11-27, 2026-11-15, 2026-11-11, 2026-11-09, 2026-11-09, 2026-11-09, 2026-11-09, 2026-11-09, 2026-11-05 |
| [041] | `polimi-off-012` | `TEAM_UFFICIALE` | `TEAM_STUDENTESCO` | Polispace | [Sito](https://polispace.it/) | [@polispacepolimi](https://www.instagram.com/polispacepolimi/) | 3.635 | `ATTIVA` | 4 | 25/30/17 | 1° | `1/1/1/1/1/1/1` | 2026-11-29, 2026-11-26, 2026-11-25, 2026-11-24, 2026-11-18, 2026-11-15, 2026-10-31, 2026-10-28, 2026-10-24, 2026-10-22 |
| [042] | `polimi-off-050` | `TEAM_UFFICIALE` | `TEAM_STUDENTESCO` | [R]overTech | [Sito](https://polispace.it/rovertech-team/) | [@polispacepolimi](https://www.instagram.com/polispacepolimi/) | 3.635 | `ATTIVA` | 4 | 25/30/17 | 1° | `1/1/1/1/1/1/1` | 2026-11-29, 2026-11-26, 2026-11-25, 2026-11-24, 2026-11-18, 2026-11-15, 2026-10-31, 2026-10-28, 2026-10-24, 2026-10-22 |
| [043] | `polimi-off-008` | `TEAM_UFFICIALE` | `TEAM_STUDENTESCO` | Fly-Mi | [Sito](https://linktr.ee/flymi.euroavia.milano) | [@flymi_polimi](https://www.instagram.com/flymi_polimi/) | 2.216 | `ATTIVA` | 0 | 19/23/17 | 1° | `1/2/1/1/1/1/1` | 2026-12-04, 2026-11-28, 2026-11-25, 2026-11-21, 2026-11-20, 2026-11-08, 2026-11-05, 2026-11-05, 2026-11-05, 2026-11-03 |
| [044] | `polimi-off-045` | `TEAM_UFFICIALE` | `TEAM_STUDENTESCO` | Polimi Sailing Team | [Sito](https://polimisailingteam.it/) | [@polimisailingteam](https://www.instagram.com/polimisailingteam/) | 3.914 | `ATTIVA` | 2 | 15/18/6 | 1° | `1/1/1/1/2/2/2` | 2026-12-01, 2026-11-29, 2026-11-26, 2026-11-26, 2026-11-25, 2026-11-22, 2026-11-17, 2026-11-17, 2026-11-17, 2026-11-15 |
| [045] | `polimi-off-047` | `TEAM_UFFICIALE` | `TEAM_STUDENTESCO` | Physis PEB (Polimi Energy Boat) | [Sito](http://www.physispeb.it/) | [@physis_peb](https://www.instagram.com/physis_peb/) | 2.739 | `ATTIVA` | 2 | 15/22/11 | 1° | `1/1/1/1/2/2/1` | 2026-12-01, 2026-11-20, 2026-11-02, 2026-10-16, 2026-10-13, 2026-10-07, 2026-10-02, 2026-09-18, 2026-09-17, 2026-09-14 |
| [046] | `polimi-off-043` | `TEAM_UFFICIALE` | `TEAM_STUDENTESCO` | DynamiΣ PRC | [Sito](https://www.dynamisprc.com/) | [@dynamisprc](https://www.instagram.com/dynamisprc/) | 11.660 | `ATTIVA` | 0 | 14/8/5 | 1° | `2/1/1/2/2/2/2` | 2026-12-04, 2026-11-27, 2026-11-25, 2026-11-20, 2026-11-16, 2026-11-15, 2026-11-11, 2026-11-06, 2026-11-04, 2026-10-31 |
| [047] | `polimi-off-044` | `TEAM_UFFICIALE` | `TEAM_STUDENTESCO` | PMF - Polimi Motorcycle Factory | [Sito](https://www.polimimotorcyclefactory.it/) | [@polimimotorcyclefactory](https://www.instagram.com/polimimotorcyclefactory/) | 8.842 | `ATTIVA` | 0 | 13/19/9 | 1° | `1/1/2/1/2/1/1` | 2026-12-04, 2026-12-03, 2026-12-02, 2026-11-30, 2026-11-27, 2026-11-25, 2026-11-24, 2026-11-23, 2026-11-20, 2026-11-18 |
| [048] | `polimi-off-051` | `TEAM_UFFICIALE` | `TEAM_STUDENTESCO` | PoliMOVE Autonomous Racing Team | [Sito](https://www.linkedin.com/company/polimove-autonomous-racing-team) | [@polimoveracingteam](https://www.instagram.com/polimoveracingteam/) | 2.138 | `ATTIVA` | 16 | 7/5/3 | 1° | `2/1/2/2/2/2/2` | 2026-11-17, 2026-11-13, 2026-09-16, 2026-09-11*, 2026-09-07, 2026-09-03, 2026-09-01, 2026-08-30, 2026-08-29, 2026-08-28 |
| [049] | `polimi-off-048` | `TEAM_UFFICIALE` | `TEAM_STUDENTESCO` | Green Mecc | [Sito](http://sem.mecc.polimi.it) | [@team_green_mecc](https://www.instagram.com/team_green_mecc/) | 1.782 | `ATTIVA` | 2 | 7/9/4 | 1° | `2/1/2/1/1/2/2` | 2026-12-01, 2026-11-26, 2026-11-22, 2026-11-18, 2026-11-14, 2026-11-12, 2026-11-04, 2026-10-30, 2026-10-29, 2026-09-25 |
| [050] | `polimi-off-046` | `TEAM_UFFICIALE` | `TEAM_STUDENTESCO` | Polimi FES Bike Team | [Sito](https://cybathlon.ethz.ch/en/teams/polimi) | [@polimi_fesbike](https://www.instagram.com/polimi_fesbike/) | 358 | `INATTIVA` | 435 | 5/11/5 | 1° | `2/1/2/2/2/2/2` | 2025-09-25*, 2025-05-23, 2024-12-19, 2024-11-05, 2024-10-26, 2024-10-22, 2024-07-19, 2024-07-14, 2024-06-21, 2024-05-05 |
| [051] | `polimi-off-049` | `TEAM_UFFICIALE` | `TEAM_STUDENTESCO` | Team Grasslammer | - | - | - | `NON_TROVATA_SU_IG` | - | 0/0/0 | - | `-/-/-/-/-/-/-` | - |
| [052] | `polimi-unrec-001` | `NON_RICONOSCIUTA_O_INFORMALE` | `COMMUNITY_NETWORK_SPOTTED` | PoliNetwork | [Sito](http://polinet.cc/polibook) | [@polinetwork_](https://www.instagram.com/polinetwork_/) | 7.613 | `ATTIVA` | 6 | 28/69/22 | 0° | `1/1/0/1/1/1/2` | 2026-11-27, 2026-10-30, 2026-10-14, 2026-10-12, 2026-10-05, 2026-09-23, 2026-09-10, 2026-09-07, 2026-09-01, 2026-08-31 |
| [053] | `polimi-unrec-010` | `NON_RICONOSCIUTA_O_INFORMALE` | `ASSOCIAZIONE` | ASM - PoliMi | [Sito](https://asmpolimi.it/event/networking) | [@asm.polimi](https://www.instagram.com/asm.polimi/) | 1.599 | `ATTIVA` | 1 | 21/28/11 | 1° | `1/1/1/1/1/1/1` | 2026-12-03, 2026-11-05, 2026-10-29*, 2026-07-06, 2026-06-24, 2026-03-02, 2025-10-02, 2025-06-10, 2025-06-06, 2025-05-12 |
| [054] | `polimi-unrec-011` | `NON_RICONOSCIUTA_O_INFORMALE` | `ASSOCIAZIONE` | Polimi Chinese Association | [Sito](https://forms.gle/G6BfM8wVmfCMUn6L8) | [@woshou.polimi](https://www.instagram.com/woshou.polimi/) | 972 | `INATTIVA` | 920 | 19/19/9 | 1° | `1/1/1/1/1/2/1` | 2024-05-28, 2024-05-28, 2024-05-28, 2024-04-08, 2024-03-28, 2023-12-22, 2023-12-10, 2023-12-04, 2023-11-19, 2023-11-14 |
| [055] | `polimi-unrec-012` | `NON_RICONOSCIUTA_O_INFORMALE` | `ASSOCIAZIONE` | JEMP - Junior Enterprise Milano Politecnico | [Sito](http://linktr.ee/JEMP) | [@jemp_milano](https://www.instagram.com/jemp_milano/) | 4.393 | `ATTIVA` | 3 | 18/20/7 | 1° | `1/2/1/1/1/2/1` | 2026-12-01, 2026-11-27, 2026-11-27, 2026-11-23, 2026-11-21, 2026-11-19, 2026-11-17, 2026-11-16, 2026-11-15, 2026-11-13 |
| [056] | `polimi-unrec-005` | `NON_RICONOSCIUTA_O_INFORMALE` | `CLUB_TEMATICO_SPORT_CULTURA` | Starting Finance Club PoliMi | [Sito](https://linktr.ee/sfclubpolimi) | [@sfclubpolimi](https://www.instagram.com/sfclubpolimi/) | 1.986 | `INATTIVA` | 581 | 15/16/11 | 1° | `1/2/2/1/2/2/2` | 2025-05-02, 2025-02-28, 2024-12-27, 2024-12-19, 2024-12-11, 2024-12-09, 2024-12-05, 2024-12-04, 2024-11-27, 2024-11-25 |
| [057] | `polimi-unrec-059` | `NON_RICONOSCIUTA_O_INFORMALE` | `ASSOCIAZIONE` | ESTIEM LG Milan | [Sito](https://campsite.bio/estiemlgmilan) | [@estiemlgmilan](https://www.instagram.com/estiemlgmilan/) | 578 | `INATTIVA` | 1117 | 10/21/8 | 1° | `1/1/1/1/1/2/1` | 2023-11-13, 2023-05-10, 2023-04-13, 2022-11-16, 2022-09-27*, 2022-09-23, 2022-09-14, 2022-09-13, 2022-09-13, 2022-05-13 |
| [058] | `polimi-unrec-016` | `NON_RICONOSCIUTA_O_INFORMALE` | `LISTA_RAPPRESENTANZA` | Unilab Svoltastudenti | [Sito](https://linktr.ee/unilab.svoltastudenti) | [@unilab.svoltastudenti](https://www.instagram.com/unilab.svoltastudenti/) | 2.676 | `ATTIVA` | 2 | 9/4/3 | 1° | `2/2/1/1/2/2/2` | 2026-12-01, 2026-11-25, 2026-11-16, 2026-11-10, 2026-11-07, 2026-10-28, 2026-10-21, 2026-10-19, 2026-10-08, 2026-09-29 |
| [059] | `polimi-unrec-060` | `NON_RICONOSCIUTA_O_INFORMALE` | `CLUB_TEMATICO_SPORT_CULTURA` | CRES | [Sito](https://forms.gle/LUjKuBkKvVzfBE7m7) | [@cres_cremona](https://www.instagram.com/cres_cremona/) | 1.046 | `ATTIVA` | 4 | 9/12/7 | 1° | `1/2/1/1/1/1/1` | 2026-11-30, 2026-11-14, 2026-10-22, 2026-10-14, 2026-10-11, 2026-10-02, 2026-09-27, 2026-09-15, 2026-06-30, 2026-05-30 |
| [060] | `polimi-unrec-009` | `NON_RICONOSCIUTA_O_INFORMALE` | `LISTA_RAPPRESENTANZA` | Svoltastudenti PoliMi Lecco | [Sito](http://svo.lt/a-join-us) | [@lecco.svoltastudenti](https://www.instagram.com/lecco.svoltastudenti/) | 1.576 | `ATTIVA` | 65 | 7/7/5 | 1° | `2/2/1/1/2/2/2` | 2026-09-29, 2026-09-21, 2026-09-20, 2026-09-20*, 2026-09-14, 2026-09-10, 2026-09-09*, 2026-06-05, 2026-04-22*, 2026-01-14 |
| [061] | `polimi-unrec-008` | `NON_RICONOSCIUTA_O_INFORMALE` | `LISTA_RAPPRESENTANZA` | Svoltastudenti PoliMi Piacenza | [Sito](https://svoltastudenti.it/ultimi-aggiornamenti) | [@piacenza.svoltastudenti](https://www.instagram.com/piacenza.svoltastudenti/) | 513 | `POCO_ATTIVA` | 263 | 7/6/5 | 1° | `2/2/1/1/2/2/3` | 2026-03-16, 2025-05-22, 2025-05-11, 2025-04-10, 2025-04-05, 2025-02-21, 2025-01-12, 2024-08-26, 2024-07-12, 2024-06-19 |
| [062] | `polimi-unrec-014` | `NON_RICONOSCIUTA_O_INFORMALE` | `ASSOCIAZIONE` | SoM Industrial Club PoliMi | [Sito](https://linktr.ee/IndustrialClub) | [@industrialclubpolimi](https://www.instagram.com/industrialclubpolimi/) | 257 | `INATTIVA` | 1992 | 7/10/3 | 1° | `2/1/1/2/2/2/2` | 2021-06-21, 2021-05-28, 2021-05-14, 2021-05-12, 2021-05-03, 2021-04-20, 2021-04-13, 2021-04-09, 2021-04-06, 2021-04-03 |
| [063] | `polimi-unrec-061` | `NON_RICONOSCIUTA_O_INFORMALE` | `ASSOCIAZIONE` | CRES | - | [@cres_piacenza](https://www.instagram.com/cres_piacenza/) | 215 | `ATTIVA` | 56 | 7/6/4 | 1° | `1/2/1/1/2/2/2` | 2026-10-08, 2026-05-28, 2026-05-13, 2026-03-08, 2026-02-11, 2025-12-28, 2025-10-25 |
| [064] | `polimi-unrec-019` | `NON_RICONOSCIUTA_O_INFORMALE` | `ASSOCIAZIONE` | BitPolimi | [Sito](https://linktr.ee/BitPolimi) | [@bitpolimi](https://www.instagram.com/bitpolimi/) | 518 | `INATTIVA` | 976 | 6/13/6 | 1° | `1/2/2/1/2/2/2` | 2024-04-01, 2024-02-25, 2024-01-23, 2023-05-19, 2023-05-16, 2023-05-03, 2023-04-18, 2023-03-28, 2023-03-11 |
| [065] | `polimi-unrec-022` | `NON_RICONOSCIUTA_O_INFORMALE` | `ASSOCIAZIONE` | PoliMi Women In Engineering | [Sito](https://www.linkedin.com/company/wie-polimi/) | [@wie.polimi](https://www.instagram.com/wie.polimi/) | 296 | `INATTIVA` | 1654 | 6/13/4 | 1° | `1/1/1/1/2/2/2` | 2022-05-25, 2022-02-02, 2021-07-15, 2021-07-08, 2021-06-29, 2021-06-23, 2021-05-31, 2021-05-25 |
| [066] | `polimi-unrec-017` | `NON_RICONOSCIUTA_O_INFORMALE` | `LISTA_RAPPRESENTANZA` | Internationals Svoltastudenti \| Polimi | [Sito](https://chat.whatsapp.com/FGgBu7p6TMrG6lYb5ozAhR) | [@internationals.svoltastudenti](https://www.instagram.com/internationals.svoltastudenti/) | 161 | `ATTIVA` | 0 | 6/11/5 | 1° | `1/1/2/1/2/2/2` | 2026-12-04, 2026-12-02, 2026-11-26, 2026-11-19, 2026-11-18 |
| [067] | `polimi-unrec-021` | `NON_RICONOSCIUTA_O_INFORMALE` | `ASSOCIAZIONE` | TEA - Telecommunication Engineering Association | [Sito](http://www.tea-tlc.it) | [@tea.polimi](https://www.instagram.com/tea.polimi/) | 720 | `ATTIVA` | 1 | 5/9/3 | 1° | `2/2/1/2/2/2/2` | 2026-12-03, 2026-11-27, 2026-11-13, 2026-10-20, 2026-10-06, 2026-09-18, 2026-08-09, 2026-07-24, 2026-07-02, 2026-05-29* |
| [068] | `polimi-unrec-023` | `NON_RICONOSCIUTA_O_INFORMALE` | `CLUB_TEMATICO_SPORT_CULTURA` | AESport | [Sito](https://aesport.org/super-smash-bros-april-tournament/) | [@aesport.polimi](https://www.instagram.com/aesport.polimi/) | 357 | `INATTIVA` | 1701 | 5/8/2 | 1° | `1/1/1/1/2/2/2` | 2022-04-08, 2022-03-11, 2021-11-02, 2021-10-07, 2021-10-01, 2021-10-01, 2021-08-20, 2021-06-10, 2021-04-26, 2021-04-16 |
| [069] | `polimi-unrec-064` | `NON_RICONOSCIUTA_O_INFORMALE` | `CLUB_TEMATICO_SPORT_CULTURA` | POLIFONIA CREMONA | [Sito](https://linktr.ee/polifonia.polimi) | [@polifonia_cremona](https://www.instagram.com/polifonia_cremona/) | 342 | `ATTIVA` | 14 | 5/6/4 | 1° | `1/2/1/2/2/2/2` | 2026-11-19, 2026-11-12, 2026-11-11*, 2026-11-09, 2026-11-04*, 2026-10-23, 2026-10-21, 2026-10-14, 2026-10-09, 2026-09-29 |
| [070] | `polimi-unrec-028` | `NON_RICONOSCIUTA_O_INFORMALE` | `LISTA_RAPPRESENTANZA` | Studenti PoliMi Cremona - Politecnico di Milano | [Sito](https://svoltastudenti.it/ultimi-aggiornamenti) | [@cremona.svoltastudenti](https://www.instagram.com/cremona.svoltastudenti/) | 311 | `POCO_ATTIVA` | 186 | 5/7/4 | 1° | `2/2/1/1/2/2/2` | 2026-06-01, 2025-11-16, 2025-09-14, 2025-05-22, 2025-05-11, 2025-04-10, 2025-02-22, 2025-01-12, 2024-07-12, 2024-05-20 |
| [071] | `polimi-unrec-024` | `NON_RICONOSCIUTA_O_INFORMALE` | `MEDIA_STUDENTESCO` | #polimiprojects | [Sito](https://linktr.ee/apolloreview) | [@apollo.polimi](https://www.instagram.com/apollo.polimi/) | 4.179 | `ATTIVA` | 16 | 4/8/3 | 1° | `2/1/2/1/1/1/1` | 2026-11-18, 2026-11-17, 2026-11-15, 2026-11-12, 2026-11-11, 2026-11-10, 2026-11-09, 2026-11-08, 2026-11-05, 2026-10-26 |
| [072] | `polimi-unrec-026` | `NON_RICONOSCIUTA_O_INFORMALE` | `ASSOCIAZIONE` | 28DIGITAL Polimi | [Sito](https://linktr.ee/eitdigital_polimi) | [@eitdigital_polimi](https://www.instagram.com/eitdigital_polimi/) | 509 | `INATTIVA` | 629 | 4/17/3 | 1° | `1/2/1/1/1/2/1` | 2025-03-14, 2024-04-26, 2024-04-25*, 2024-04-23, 2024-03-06*, 2023-12-23, 2022-10-14*, 2022-10-14, 2022-10-14, 2022-07-24 |
| [073] | `polimi-unrec-003` | `NON_RICONOSCIUTA_O_INFORMALE` | `LISTA_RAPPRESENTANZA` | Astra PoliMi | [Sito](http://astrapolimi.it) | [@astrapolimi_](https://www.instagram.com/astrapolimi_/) | 902 | `ATTIVA` | 0 | 3/3/1 | 1° | `2/2/2/3/3/2/3` | 2026-12-03, 2026-12-03, 2026-12-03*, 2026-11-25, 2026-11-25, 2026-11-23, 2026-11-22, 2026-11-19, 2026-11-18, 2026-11-17 |
| [074] | `polimi-unrec-034` | `NON_RICONOSCIUTA_O_INFORMALE` | `LISTA_RAPPRESENTANZA` | CSE Polimi | [Sito](http://linktr.ee/cse_polimi) | [@cse_polimi](https://www.instagram.com/cse_polimi/) | 659 | `ATTIVA` | 82 | 3/1/0 | 1° | `2/2/1/2/2/2/2` | 2026-09-13, 2026-09-13, 2026-04-05, 2026-04-05, 2025-12-23, 2025-12-05, 2025-12-05, 2025-11-19, 2025-11-04, 2023-08-24 |
| [075] | `polimi-unrec-036` | `NON_RICONOSCIUTA_O_INFORMALE` | `COMMUNITY_NETWORK_SPOTTED` | MENSA POLIMI FAN CLUB | - | [@mensapolimifanclub](https://www.instagram.com/mensapolimifanclub/) | 569 | `INATTIVA` | 1303 | 3/6/1 | 1° | `2/2/1/1/1/1/2` | 2023-05-11, 2023-03-06, 2022-12-14, 2022-12-07, 2022-11-17 |
| [076] | `polimi-unrec-027` | `NON_RICONOSCIUTA_O_INFORMALE` | `LISTA_RAPPRESENTANZA` | Aerospace students’ representatives | [Sito](https://ccs-aerospaziale.polimi.it) | [@aerostudents.polimi](https://www.instagram.com/aerostudents.polimi/) | 562 | `INATTIVA` | 543 | 3/3/2 | 1° | `2/2/1/2/2/2/2` | 2025-06-09, 2023-10-30, 2023-10-26, 2023-10-26 |
| [077] | `polimi-unrec-069` | `NON_RICONOSCIUTA_O_INFORMALE` | `CLUB_TEMATICO_SPORT_CULTURA` | aerospazzini® | - | [@aerospazzini](https://www.instagram.com/aerospazzini/) | 436 | `INATTIVA` | 2569 | 3/5/0 | 1° | `2/2/2/2/2/2/2` | 2019-11-22, 2019-11-21, 2019-11-19, 2019-11-13, 2019-10-24, 2019-10-21, 2019-10-19, 2019-10-16, 2019-10-15, 2019-10-11 |
| [078] | `polimi-unrec-031` | `NON_RICONOSCIUTA_O_INFORMALE` | `COMMUNITY_NETWORK_SPOTTED` | Spotted Automazione Polimi | - | [@spotted.automazione](https://www.instagram.com/spotted.automazione/) | 367 | `INATTIVA` | 1989 | 3/4/2 | 1° | `2/1/1/2/2/2/3` | 2021-06-24, 2021-05-19, 2021-05-11, 2021-05-02, 2021-04-11, 2021-03-30, 2021-02-22, 2021-02-02, 2021-01-09, 2020-12-22 |
| [079] | `polimi-unrec-030` | `NON_RICONOSCIUTA_O_INFORMALE` | `CLUB_TEMATICO_SPORT_CULTURA` | Polimi Runners | [Sito](https://chat.whatsapp.com/Ds2gHLP63DB9VEvQIUYgYh) | [@polimi.runners](https://www.instagram.com/polimi.runners/) | 212 | `INATTIVA` | 366 | 3/1/0 | 1° | `2/1/1/2/2/1/2` | 2025-12-03, 2025-11-26, 2025-11-17 |
| [080] | `polimi-unrec-032` | `NON_RICONOSCIUTA_O_INFORMALE` | `TEAM_STUDENTESCO` | ASTRA Team | [Sito](https://youtu.be/4RA8Tfa6Sck) | [@astrateampolimi](https://www.instagram.com/astrateampolimi/) | 716 | `POCO_ATTIVA` | 319 | 2/4/1 | 1° | `2/1/2/2/2/2/2` | 2026-01-19, 2025-03-17, 2025-03-15, 2025-03-13, 2023-07-06, 2023-02-17, 2023-02-14, 2023-01-25, 2022-11-28, 2022-07-04 |
| [081] | `polimi-unrec-038` | `NON_RICONOSCIUTA_O_INFORMALE` | `ASSOCIAZIONE` | PoliMi Turkish Society | [Sito](https://chat.whatsapp.com/DqSmgbQtKBKAeKJNlVHggw) | [@polimiturkishsociety](https://www.instagram.com/polimiturkishsociety/) | 614 | `ATTIVA` | 11 | 2/3/2 | 1° | `2/1/1/2/2/2/3` | 2026-11-22, 2026-11-15*, 2026-11-10, 2026-11-07, 2026-10-29, 2026-10-26, 2026-10-24, 2026-10-23, 2026-10-23, 2026-10-18 |
| [082] | `polimi-unrec-068` | `NON_RICONOSCIUTA_O_INFORMALE` | `ASSOCIAZIONE` | Poli Kudos · Student Run Club Milano | [Sito](https://chat.whatsapp.com/H4ETThAyOKlEZLEEXyV6xI?s=cl&p=i&mlu=4&ilr=4) | [@polikudos](https://www.instagram.com/polikudos/) | 502 | `ATTIVA` | 0 | 2/3/1 | 1° | `2/2/1/2/2/2/3` | 2026-12-04, 2026-12-03*, 2026-11-30, 2026-11-26, 2026-11-25, 2026-11-22, 2026-11-19, 2026-11-19, 2026-11-16, 2026-11-15 |
| [083] | `polimi-unrec-050` | `NON_RICONOSCIUTA_O_INFORMALE` | `COMMUNITY_NETWORK_SPOTTED` | Dizionario per matricole spaesate | [Sito](http://sorrywhatpolimi.it) | [@sorrywhat.polimi](https://www.instagram.com/sorrywhat.polimi/) | 275 | `INATTIVA` | 1177 | 2/3/1 | 1° | `2/2/2/2/2/2/3` | 2023-09-14, 2023-09-13, 2023-09-13, 2023-06-30, 2023-06-30, 2023-06-30, 2023-06-29, 2023-06-28, 2023-06-28, 2023-06-28 |
| [084] | `polimi-unrec-037` | `NON_RICONOSCIUTA_O_INFORMALE` | `COMMUNITY_NETWORK_SPOTTED` | Spotted PoliMi - Lecco | - | [@polile_spotted](https://www.instagram.com/polile_spotted/) | 254 | `INATTIVA` | 1653 | 2/3/0 | 1° | `2/1/1/2/2/2/3` | 2022-05-26, 2022-05-06, 2022-05-06, 2022-05-06 |
| [085] | `polimi-unrec-039` | `NON_RICONOSCIUTA_O_INFORMALE` | `LISTA_RAPPRESENTANZA` | Rappresentanti dello Sport - Polimi | [Sito](http://rappresentantisport.it) | [@rappresentanti.sport](https://www.instagram.com/rappresentanti.sport/) | 41 | `NESSUN_POST` | - | 2/1/0 | 1° | `2/2/2/1/1/3/3` | - |
| [086] | `polimi-unrec-004` | `NON_RICONOSCIUTA_O_INFORMALE` | `CLUB_TEMATICO_SPORT_CULTURA` | PoliMi Volley Club | - | [@polimivolley](https://www.instagram.com/polimivolley/) | 23 | `NESSUN_POST` | - | 2/2/2 | 2° | `3/3/2/3/3/3/4` | - |
| [087] | `polimi-unrec-055` | `NON_RICONOSCIUTA_O_INFORMALE` | `COMMUNITY_NETWORK_SPOTTED` | Spotted_polimi - Le spottate | [Sito](https://linktr.ee/Spottedpolimi) | [@spotted_polimi2](https://www.instagram.com/spotted_polimi2/) | 7.203 | `ATTIVA` | 0 | 1/1/0 | 2° | `2/2/2/2/3/2/3` | 2026-12-04, 2026-12-04, 2026-12-03, 2026-12-03, 2026-12-03, 2026-12-03, 2026-12-03, 2026-12-03, 2026-12-03, 2026-12-02 |
| [088] | `polimi-unrec-053` | `NON_RICONOSCIUTA_O_INFORMALE` | `ASSOCIAZIONE` | SPE PoliMi Student Chapter | [Sito](https://linktr.ee/spepolimi) | [@spe_polimi](https://www.instagram.com/spe_polimi/) | 1.025 | `POCO_ATTIVA` | 218 | 1/2/0 | 1° | `2/1/1/2/2/2/3` | 2026-04-30, 2026-03-22, 2026-01-30, 2025-05-05, 2025-04-05, 2025-04-02, 2024-05-27, 2023-09-28, 2023-06-13, 2023-05-01 |
| [089] | `polimi-unrec-045` | `NON_RICONOSCIUTA_O_INFORMALE` | `COMMUNITY_NETWORK_SPOTTED` | Lgbt spotted Polimi | [Sito](https://tellonym.me/lgbtspottedpolimi) | [@lgbtspottedpolimi](https://www.instagram.com/lgbtspottedpolimi/) | 420 | `INATTIVA` | 1147 | 1/3/0 | 1° | `2/1/1/2/2/2/2` | 2023-10-13, 2023-10-09, 2023-10-07, 2023-10-06, 2023-10-06, 2023-10-06, 2023-10-06, 2023-10-05, 2023-10-05, 2023-10-05 |
| [090] | `polimi-unrec-043` | `NON_RICONOSCIUTA_O_INFORMALE` | `TEAM_STUDENTESCO` | IPT - Politecnico di Milano | [Sito](https://ipt.science/) | [@ipteam_polimi](https://www.instagram.com/ipteam_polimi/) | 356 | `ATTIVA` | 35 | 1/1/0 | 1° | `2/2/2/3/3/2/3` | 2026-10-30, 2026-10-28, 2026-10-26, 2026-06-03, 2025-04-27, 2024-04-10 |
| [091] | `polimi-unrec-056` | `NON_RICONOSCIUTA_O_INFORMALE` | `COMMUNITY_NETWORK_SPOTTED` | Spotted PoliMi Cremona | [Sito](https://www.sondaggio-online.com/s/f915423) | [@spotted_polimi_cremona](https://www.instagram.com/spotted_polimi_cremona/) | 297 | `INATTIVA` | 2494 | 1/4/0 | 1° | `2/2/1/2/1/2/1` | 2020-02-05, 2019-12-11, 2019-12-07, 2019-11-22, 2019-11-19, 2019-11-05, 2019-10-28, 2019-10-26, 2019-10-25, 2019-10-17 |
| [092] | `polimi-unrec-048` | `NON_RICONOSCIUTA_O_INFORMALE` | `ASSOCIAZIONE` | GeopoliticalAssociationPolimi | [Sito](https://linktr.ee/geopoliticalassociationpolimi) | [@mindthegap.polimi](https://www.instagram.com/mindthegap.polimi/) | 201 | `ATTIVA` | 11 | 1/0/0 | 1° | `2/3/3/3/3/2/1` | 2026-11-23, 2026-11-04, 2026-11-02, 2026-10-09, 2026-10-07, 2026-10-05, 2026-09-30, 2026-09-28, 2026-09-23, 2026-09-21 |
| [093] | `polimi-unrec-049` | `NON_RICONOSCIUTA_O_INFORMALE` | `COMMUNITY_NETWORK_SPOTTED` | Polimi Memes Cremona | - | [@polimi_memes_cremona](https://www.instagram.com/polimi_memes_cremona/) | 175 | `INATTIVA` | 2525 | 1/2/0 | 1° | `2/2/1/2/2/2/3` | 2020-01-05, 2019-12-24, 2019-12-17, 2019-12-12, 2019-12-09, 2019-12-06, 2019-12-03, 2019-12-01, 2019-11-27, 2019-11-25 |
| [094] | `polimi-unrec-042` | `NON_RICONOSCIUTA_O_INFORMALE` | `LISTA_RAPPRESENTANZA` | Info sul PoliMi - Politecnico di Milano | [Sito](https://svo.lt/a-infopolimi) | [@infopolimi](https://www.instagram.com/infopolimi/) | 116 | `INATTIVA` | 1486 | 1/1/0 | 1° | `2/2/2/1/2/3/3` | 2022-11-08*, 2022-11-08*, 2022-11-08* |
| [095] | `polimi-unrec-057` | `NON_RICONOSCIUTA_O_INFORMALE` | `COMMUNITY_NETWORK_SPOTTED` | Spotted Design Polimi | - | [@spottedesign](https://www.instagram.com/spottedesign/) | 108 | `INATTIVA` | 3201 | 1/2/0 | 1° | `2/2/1/2/2/2/3` | 2018-02-28, 2018-02-28, 2018-02-28, 2018-02-28, 2018-02-28, 2018-02-28, 2018-02-28, 2018-02-28, 2018-02-28 |
| [096] | `polimi-unrec-044` | `NON_RICONOSCIUTA_O_INFORMALE` | `MEDIA_STUDENTESCO` | Lanterna 🏮 | - | [@lanterna.polimi](https://www.instagram.com/lanterna.polimi/) | 84 | `ATTIVA` | 12 | 1/1/1 | 1° | `2/3/3/3/3/2/1` | 2026-11-22, 2026-11-22, 2026-11-21, 2026-06-03 |
| [097] | `polimi-unrec-040` | `NON_RICONOSCIUTA_O_INFORMALE` | `ASSOCIAZIONE` | EMBS Polimi | - | [@embspolimi](https://www.instagram.com/embspolimi/) | 48 | `INATTIVA` | 2752 | 1/2/1 | 1° | `2/2/2/3/3/2/2` | 2019-05-23, 2019-05-16 |
| [098] | `polimi-unrec-058` | `NON_RICONOSCIUTA_O_INFORMALE` | `COMMUNITY_NETWORK_SPOTTED` | @uffici.polimi | - | [@uffici.polimi](https://www.instagram.com/uffici.polimi/) | 35 | `POCO_ATTIVA` | 246 | 1/5/1 | 1° | `2/1/1/1/2/2/3` | 2026-04-02, 2026-04-02, 2026-03-19, 2026-03-12, 2026-03-12, 2026-03-09, 2026-03-06 |
| [099] | `polimi-unrec-002` | `NON_RICONOSCIUTA_O_INFORMALE` | `COMMUNITY_NETWORK_SPOTTED` | PoliNetwork International | - | [@polinetwork_international](https://www.instagram.com/polinetwork_international/) | 26 | `NESSUN_POST` | - | 1/1/1 | 1° | `2/2/1/2/2/2/3` | - |
| [100] | `polimi-unrec-047` | `NON_RICONOSCIUTA_O_INFORMALE` | `CLUB_TEMATICO_SPORT_CULTURA` | MechVolleyPoliMi | - | [@mechvolleypolimi](https://www.instagram.com/mechvolleypolimi/) | 18 | `NESSUN_POST` | - | 1/3/1 | 1° | `2/1/2/2/2/2/3` | - |
| [101] | `polimi-unrec-054` | `NON_RICONOSCIUTA_O_INFORMALE` | `COMMUNITY_NETWORK_SPOTTED` | corsi e professori polimi | - | [@spotted.prof.polimi](https://www.instagram.com/spotted.prof.polimi/) | 17 | `INATTIVA` | 2116 | 1/7/0 | 1° | `2/2/1/2/2/2/2` | 2021-02-17 |
| [102] | `polimi-unrec-006` | `NON_RICONOSCIUTA_O_INFORMALE` | `ASSOCIAZIONE` | IEEE EMBS Student Branch PoliMi | - | [@ieee_embs_studentbranch_polimi](https://www.instagram.com/ieee_embs_studentbranch_polimi/) | 99 | `POCO_ATTIVA` | 198 | 0/0/0 | 2° | `2/3/2/2/2/3/2` | 2026-05-19, 2026-05-19 |
| [103] | `polimi-unrec-007` | `NON_RICONOSCIUTA_O_INFORMALE` | `COLLETTIVO_POLITICO` | Collettivo PoliMi | - | [@poli.micollettivo](https://www.instagram.com/poli.micollettivo/) | 38 | `PRIVATA_NON_VERIFICABILE` | - | 0/0/0 | - | `-/-/-/-/-/-/-` | - |
| [104] | `polimi-hub-001` | `HUB_ISTITUZIONALE` | `HUB_ISTITUZIONALE` | Politecnico di Milano (Account Ufficiale) | [Sito](https://linkin.bio/ig-polimi) | [@polimi](https://www.instagram.com/polimi/) | 202.909 | `ATTIVA` | 0 | 78/5/5 | 0° | `1/1/1/2/2/1/2` | 2026-12-04, 2026-12-03, 2026-12-02, 2026-11-30, 2026-11-28, 2026-11-25, 2026-11-25, 2026-11-23, 2026-11-19, 2026-11-18 |
| [105] | `polimi-hub-002` | `HUB_COMMUNITY_POLIMI` | `COMMUNITY_NETWORK_SPOTTED` | Studenti POLIMI | [Sito](https://linktr.ee/studenti.polimi) | [@studenti.polimi](https://www.instagram.com/studenti.polimi/) | 53.617 | `ATTIVA` | 0 | 46/10/4 | 0° | `2/0/1/1/1/2/2` | 2026-12-03, 2026-12-03, 2026-12-01, 2026-11-30, 2026-11-28, 2026-11-25, 2026-11-24, 2026-11-18, 2026-11-16, 2026-11-15 |
| [106] | `polimi-hub-006` | `HUB_ISTITUZIONALE` | `HUB_ISTITUZIONALE` | Sport - Politecnico di Milano | [Sito](https://linktr.ee/Sport_PolitecnicodiMilano) | [@sport.polimi](https://www.instagram.com/sport.polimi/) | 20.889 | `ATTIVA` | 1 | 33/9/6 | 1° | `2/1/1/2/2/2/2` | 2026-12-03, 2026-11-24, 2026-11-20, 2026-11-20, 2026-11-17, 2026-11-11, 2026-11-06, 2026-11-05, 2026-11-04, 2026-10-27 |
| [107] | `polimi-hub-004` | `HUB_COMMUNITY_POLIMI` | `COMMUNITY_NETWORK_SPOTTED` | Spotted: PoliMi | [Sito](https://linktr.ee/Spottedpolimi) | [@spotted_polimi](https://www.instagram.com/spotted_polimi/) | 39.342 | `ATTIVA` | 1 | 24/3/0 | 1° | `2/1/1/2/2/1/2` | 2026-12-03, 2026-11-28, 2026-11-19, 2026-11-13, 2026-11-12, 2026-11-05, 2026-11-03, 2026-11-02, 2026-10-30, 2026-10-29 |
| [108] | `polimi-unrec-013` | `HUB_ISTITUZIONALE` | `HUB_ISTITUZIONALE` | Polo Lecco - Politecnico di Milano | [Sito](https://linktr.ee/pololecco_polimi) | [@campus.lecco.polimi](https://www.instagram.com/campus.lecco.polimi/) | 4.550 | `ATTIVA` | 1 | 15/11/10 | 1° | `2/2/1/1/2/2/2` | 2026-12-03, 2026-12-01, 2026-11-25, 2026-11-24, 2026-11-19, 2026-11-18, 2026-11-17, 2026-11-11, 2026-11-10, 2026-11-05 |
| [109] | `polimi-hub-003` | `HUB_COMMUNITY_POLIMI` | `COMMUNITY_NETWORK_SPOTTED` | Matricole del PoliMi | [Sito](https://beta.polinetwork.org/groups) | [@matricole.polimi](https://www.instagram.com/matricole.polimi/) | 1.791 | `ATTIVA` | 73 | 8/9/4 | 1° | `1/1/1/1/2/2/2` | 2026-09-21, 2026-09-20, 2026-09-19, 2026-09-17, 2026-09-16, 2026-09-11, 2026-09-06, 2026-09-04, 2026-09-02, 2026-09-01 |
| [110] | `polimi-unrec-025` | `HUB_ISTITUZIONALE` | `HUB_ISTITUZIONALE` | Mantova Campus - Politecnico di Milano | [Sito](https://www.polo-mantova.polimi.it/) | [@campus.mantova.polimi](https://www.instagram.com/campus.mantova.polimi/) | 2.395 | `ATTIVA` | 0 | 7/6/5 | 1° | `2/2/2/2/2/2/2` | 2026-12-04, 2026-12-03, 2026-12-03, 2026-12-03, 2026-12-02, 2026-12-01, 2026-11-30, 2026-11-26, 2026-11-25, 2026-11-25 |
| [111] | `polimi-hub-005` | `HUB_COMMUNITY_POLIMI` | `COMMUNITY_NETWORK_SPOTTED` | PoliMi Agorà | [Sito](https://chat.whatsapp.com/CvjdZvi1JYk42WirDHexKw?mode=gi_t) | [@polimi.agora](https://www.instagram.com/polimi.agora/) | 5.606 | `PRIVATA_NON_VERIFICABILE` | - | 5/32/2 | 1° | `1/2/1/2/2/2/2` | - |
| [112] | `polimi-unrec-033` | `HUB_ISTITUZIONALE` | `HUB_ISTITUZIONALE` | Polo Territoriale di Piacenza | [Sito](https://www.polo-piacenza.polimi.it/) | [@campus.piacenza.polimi](https://www.instagram.com/campus.piacenza.polimi/) | 856 | `ATTIVA` | 9 | 5/4/3 | 1° | `2/2/1/2/2/2/3` | 2026-11-24, 2026-11-24, 2026-11-23*, 2026-11-18, 2026-10-30, 2026-10-29, 2026-10-13, 2026-10-13, 2026-10-12, 2026-10-12 |
| [113] | `polimi-hub-007` | `HUB_COMMUNITY_POLIMI` | `COMMUNITY_NETWORK_SPOTTED` | Poli Life&Parties | [Sito](https://chat.whatsapp.com/GIb925Z0M2kHGduFJ2SgEW?mode=ems_copy_c) | [@polimi.life](https://www.instagram.com/polimi.life/) | 6.729 | `ATTIVA` | 0 | 2/0/0 | 1° | `2/2/1/2/2/2/3` | 2026-12-03, 2026-10-09, 2026-09-18, 2026-09-08, 2026-04-13, 2026-04-09, 2026-03-30, 2026-03-24, 2026-03-18, 2026-02-27 |

## Tabella Completa dei Collegamenti Reciproci di 1° Grado (`⇄` — 278 coppie)

| # | Realtà A | Handle A | Realtà B | Handle B | Tipo Collegamento |
| ---: | :--- | :--- | :--- | :--- | :--- |
| 1 | Automatition Engineering Association (AEA) | `@aeapolimi` | ASM - PoliMi | `@asm.polimi` | `RECIPROCO_1_GRADO (⇄)` |
| 2 | Automatition Engineering Association (AEA) | `@aeapolimi` | Biomedical Engineering Association (BEA) | `@beapolimi` | `RECIPROCO_1_GRADO (⇄)` |
| 3 | Automatition Engineering Association (AEA) | `@aeapolimi` | Board of European Students of Tecnology Milan (BEST) | `@best.milan` | `RECIPROCO_1_GRADO (⇄)` |
| 4 | Automatition Engineering Association (AEA) | `@aeapolimi` | BitPolimi | `@bitpolimi` | `RECIPROCO_1_GRADO (⇄)` |
| 5 | Automatition Engineering Association (AEA) | `@aeapolimi` | Milan Engineering Student Association (MESA) | `@eestec.lcmilan.mesa` | `RECIPROCO_1_GRADO (⇄)` |
| 6 | Automatition Engineering Association (AEA) | `@aeapolimi` | Enactus Polimi | `@enactuspolimi` | `RECIPROCO_1_GRADO (⇄)` |
| 7 | Automatition Engineering Association (AEA) | `@aeapolimi` | Fly-Mi | `@flymi_polimi` | `RECIPROCO_1_GRADO (⇄)` |
| 8 | Automatition Engineering Association (AEA) | `@aeapolimi` | Nanoscience Innovation and Nanotechnology Engineering (NINE) | `@nine.polimi` | `RECIPROCO_1_GRADO (⇄)` |
| 9 | Automatition Engineering Association (AEA) | `@aeapolimi` | Polimi Data Scientists | `@polimidatascientists` | `RECIPROCO_1_GRADO (⇄)` |
| 10 | Automatition Engineering Association (AEA) | `@aeapolimi` | Polimi Sailing Team | `@polimisailingteam` | `RECIPROCO_1_GRADO (⇄)` |
| 11 | Automatition Engineering Association (AEA) | `@aeapolimi` | PoliMOVE Autonomous Racing Team | `@polimoveracingteam` | `RECIPROCO_1_GRADO (⇄)` |
| 12 | Automatition Engineering Association (AEA) | `@aeapolimi` | PoliNetwork | `@polinetwork_` | `RECIPROCO_1_GRADO (⇄)` |
| 13 | Automatition Engineering Association (AEA) | `@aeapolimi` | [R]overTech | `@polispacepolimi` | `RECIPROCO_1_GRADO (⇄)` |
| 14 | Automatition Engineering Association (AEA) | `@aeapolimi` | Starting Finance Club PoliMi | `@sfclubpolimi` | `RECIPROCO_1_GRADO (⇄)` |
| 15 | Automatition Engineering Association (AEA) | `@aeapolimi` | Skyward experimental Rocketry | `@skyward_er` | `RECIPROCO_1_GRADO (⇄)` |
| 16 | Automatition Engineering Association (AEA) | `@aeapolimi` | Spotted Automazione Polimi | `@spotted.automazione` | `RECIPROCO_1_GRADO (⇄)` |
| 17 | Automatition Engineering Association (AEA) | `@aeapolimi` | Studenti POLIMI | `@studenti.polimi` | `RECIPROCO_1_GRADO (⇄)` |
| 18 | Aerospace students’ representatives | `@aerostudents.polimi` | [R]overTech | `@polispacepolimi` | `RECIPROCO_1_GRADO (⇄)` |
| 19 | Aerospace students’ representatives | `@aerostudents.polimi` | Skyward experimental Rocketry | `@skyward_er` | `RECIPROCO_1_GRADO (⇄)` |
| 20 | AESport | `@aesport.polimi` | Poliedro | `@poliedro.polimi` | `RECIPROCO_1_GRADO (⇄)` |
| 21 | AESport | `@aesport.polimi` | Tavolo delle Associazioni | `@polimiassociazioni` | `RECIPROCO_1_GRADO (⇄)` |
| 22 | Associazione degli Ingegneri Matematici (AIM) | `@aim.mate` | Entrepreneurship Club Polimi | `@eclubpolimi` | `RECIPROCO_1_GRADO (⇄)` |
| 23 | Associazione degli Ingegneri Matematici (AIM) | `@aim.mate` | Nanoscience Innovation and Nanotechnology Engineering (NINE) | `@nine.polimi` | `RECIPROCO_1_GRADO (⇄)` |
| 24 | Associazione degli Ingegneri Matematici (AIM) | `@aim.mate` | Poliedro | `@poliedro.polimi` | `RECIPROCO_1_GRADO (⇄)` |
| 25 | Associazione degli Ingegneri Matematici (AIM) | `@aim.mate` | Skyward experimental Rocketry | `@skyward_er` | `RECIPROCO_1_GRADO (⇄)` |
| 26 | Associazione degli Ingegneri Matematici (AIM) | `@aim.mate` | Polimi Chinese Association | `@woshou.polimi` | `RECIPROCO_1_GRADO (⇄)` |
| 27 | Alpine Polimi | `@alpinepolimi` | Polifonia | `@polifoniapolimi` | `RECIPROCO_1_GRADO (⇄)` |
| 28 | Alpine Polimi | `@alpinepolimi` | Tavolo delle Associazioni | `@polimiassociazioni` | `RECIPROCO_1_GRADO (⇄)` |
| 29 | Alpine Polimi | `@alpinepolimi` | PMF - Polimi Motorcycle Factory | `@polimimotorcyclefactory` | `RECIPROCO_1_GRADO (⇄)` |
| 30 | Alpine Polimi | `@alpinepolimi` | Resilient - GAP | `@resilient_gap` | `RECIPROCO_1_GRADO (⇄)` |
| 31 | Analogpolimi | `@analogpolimi` | PoliMovies | `@poli.movies` | `RECIPROCO_1_GRADO (⇄)` |
| 32 | #polimiprojects | `@apollo.polimi` | La Terna Sinistrorsa | `@la_terna_sinistrorsa` | `RECIPROCO_1_GRADO (⇄)` |
| 33 | #polimiprojects | `@apollo.polimi` | Lista Aperta per il Diritto allo Studio | `@poli_listaperta` | `RECIPROCO_1_GRADO (⇄)` |
| 34 | #polimiprojects | `@apollo.polimi` | Svoltastudenti | `@svoltastudenti` | `RECIPROCO_1_GRADO (⇄)` |
| 35 | Associazione Studenti Architettura Polimi (ASAP) | `@asap.polimi` | PoliNetwork | `@polinetwork_` | `RECIPROCO_1_GRADO (⇄)` |
| 36 | ASM - PoliMi | `@asm.polimi` | Biomedical Engineering Association (BEA) | `@beapolimi` | `RECIPROCO_1_GRADO (⇄)` |
| 37 | ASM - PoliMi | `@asm.polimi` | Board of European Students of Tecnology Milan (BEST) | `@best.milan` | `RECIPROCO_1_GRADO (⇄)` |
| 38 | ASM - PoliMi | `@asm.polimi` | Indian Students Group PoliMI - ISA | `@isa.polimi` | `RECIPROCO_1_GRADO (⇄)` |
| 39 | ASM - PoliMi | `@asm.polimi` | Nanoscience Innovation and Nanotechnology Engineering (NINE) | `@nine.polimi` | `RECIPROCO_1_GRADO (⇄)` |
| 40 | ASM - PoliMi | `@asm.polimi` | Polifonia | `@polifoniapolimi` | `RECIPROCO_1_GRADO (⇄)` |
| 41 | ASM - PoliMi | `@asm.polimi` | [R]overTech | `@polispacepolimi` | `RECIPROCO_1_GRADO (⇄)` |
| 42 | ASM - PoliMi | `@asm.polimi` | Politecnico Open Unix Labs (POUL) | `@poul.polimi` | `RECIPROCO_1_GRADO (⇄)` |
| 43 | ASM - PoliMi | `@asm.polimi` | SITPolimi | `@sitpolimi` | `RECIPROCO_1_GRADO (⇄)` |
| 44 | ASM - PoliMi | `@asm.polimi` | Il Teatro delle Biglie | `@teatrodellebiglie` | `RECIPROCO_1_GRADO (⇄)` |
| 45 | ASM - PoliMi | `@asm.polimi` | Polimi Chinese Association | `@woshou.polimi` | `RECIPROCO_1_GRADO (⇄)` |
| 46 | Astra PoliMi | `@astrapolimi_` | PoliMi Volley Club | `@polimivolley` | `RECIPROCO_1_GRADO (⇄)` |
| 47 | ASTRA Team | `@astrateampolimi` | Skyward experimental Rocketry | `@skyward_er` | `RECIPROCO_1_GRADO (⇄)` |
| 48 | Biomedical Engineering Association (BEA) | `@beapolimi` | Board of European Students of Tecnology Milan (BEST) | `@best.milan` | `RECIPROCO_1_GRADO (⇄)` |
| 49 | Biomedical Engineering Association (BEA) | `@beapolimi` | Entrepreneurship Club Polimi | `@eclubpolimi` | `RECIPROCO_1_GRADO (⇄)` |
| 50 | Biomedical Engineering Association (BEA) | `@beapolimi` | Milan Engineering Student Association (MESA) | `@eestec.lcmilan.mesa` | `RECIPROCO_1_GRADO (⇄)` |
| 51 | Biomedical Engineering Association (BEA) | `@beapolimi` | EMBS Polimi | `@embspolimi` | `RECIPROCO_1_GRADO (⇄)` |
| 52 | Biomedical Engineering Association (BEA) | `@beapolimi` | ESTIEM LG Milan | `@estiemlgmilan` | `RECIPROCO_1_GRADO (⇄)` |
| 53 | Biomedical Engineering Association (BEA) | `@beapolimi` | PoliHERo | `@poli.her.o` | `RECIPROCO_1_GRADO (⇄)` |
| 54 | Biomedical Engineering Association (BEA) | `@beapolimi` | Polimi FES Bike Team | `@polimi_fesbike` | `RECIPROCO_1_GRADO (⇄)` |
| 55 | Biomedical Engineering Association (BEA) | `@beapolimi` | Polimi Data Scientists | `@polimidatascientists` | `RECIPROCO_1_GRADO (⇄)` |
| 56 | Biomedical Engineering Association (BEA) | `@beapolimi` | [R]overTech | `@polispacepolimi` | `RECIPROCO_1_GRADO (⇄)` |
| 57 | Biomedical Engineering Association (BEA) | `@beapolimi` | Politecnico Open Unix Labs (POUL) | `@poul.polimi` | `RECIPROCO_1_GRADO (⇄)` |
| 58 | Biomedical Engineering Association (BEA) | `@beapolimi` | Polimi Chinese Association | `@woshou.polimi` | `RECIPROCO_1_GRADO (⇄)` |
| 59 | Board of European Students of Tecnology Milan (BEST) | `@best.milan` | CRES | `@cres_polimi` | `RECIPROCO_1_GRADO (⇄)` |
| 60 | Board of European Students of Tecnology Milan (BEST) | `@best.milan` | Entrepreneurship Club Polimi | `@eclubpolimi` | `RECIPROCO_1_GRADO (⇄)` |
| 61 | Board of European Students of Tecnology Milan (BEST) | `@best.milan` | Milan Engineering Student Association (MESA) | `@eestec.lcmilan.mesa` | `RECIPROCO_1_GRADO (⇄)` |
| 62 | Board of European Students of Tecnology Milan (BEST) | `@best.milan` | Fly-Mi | `@flymi_polimi` | `RECIPROCO_1_GRADO (⇄)` |
| 63 | Board of European Students of Tecnology Milan (BEST) | `@best.milan` | JEMP - Junior Enterprise Milano Politecnico | `@jemp_milano` | `RECIPROCO_1_GRADO (⇄)` |
| 64 | Board of European Students of Tecnology Milan (BEST) | `@best.milan` | Nanoscience Innovation and Nanotechnology Engineering (NINE) | `@nine.polimi` | `RECIPROCO_1_GRADO (⇄)` |
| 65 | Board of European Students of Tecnology Milan (BEST) | `@best.milan` | Poliedro | `@poliedro.polimi` | `RECIPROCO_1_GRADO (⇄)` |
| 66 | Board of European Students of Tecnology Milan (BEST) | `@best.milan` | Tavolo delle Associazioni | `@polimiassociazioni` | `RECIPROCO_1_GRADO (⇄)` |
| 67 | Board of European Students of Tecnology Milan (BEST) | `@best.milan` | PoliNetwork | `@polinetwork_` | `RECIPROCO_1_GRADO (⇄)` |
| 68 | Board of European Students of Tecnology Milan (BEST) | `@best.milan` | Politecnico Open Unix Labs (POUL) | `@poul.polimi` | `RECIPROCO_1_GRADO (⇄)` |
| 69 | Board of European Students of Tecnology Milan (BEST) | `@best.milan` | Starting Finance Club PoliMi | `@sfclubpolimi` | `RECIPROCO_1_GRADO (⇄)` |
| 70 | BitPolimi | `@bitpolimi` | Enactus Polimi | `@enactuspolimi` | `RECIPROCO_1_GRADO (⇄)` |
| 71 | BitPolimi | `@bitpolimi` | JEMP - Junior Enterprise Milano Politecnico | `@jemp_milano` | `RECIPROCO_1_GRADO (⇄)` |
| 72 | BitPolimi | `@bitpolimi` | Poliedro | `@poliedro.polimi` | `RECIPROCO_1_GRADO (⇄)` |
| 73 | BitPolimi | `@bitpolimi` | Tavolo delle Associazioni | `@polimiassociazioni` | `RECIPROCO_1_GRADO (⇄)` |
| 74 | BitPolimi | `@bitpolimi` | [R]overTech | `@polispacepolimi` | `RECIPROCO_1_GRADO (⇄)` |
| 75 | Polo Lecco - Politecnico di Milano | `@campus.lecco.polimi` | Mantova Campus - Politecnico di Milano | `@campus.mantova.polimi` | `RECIPROCO_1_GRADO (⇄)` |
| 76 | Polo Lecco - Politecnico di Milano | `@campus.lecco.polimi` | Polo Territoriale di Piacenza | `@campus.piacenza.polimi` | `RECIPROCO_1_GRADO (⇄)` |
| 77 | Polo Lecco - Politecnico di Milano | `@campus.lecco.polimi` | Svoltastudenti PoliMi Lecco | `@lecco.svoltastudenti` | `RECIPROCO_1_GRADO (⇄)` |
| 78 | Polo Lecco - Politecnico di Milano | `@campus.lecco.polimi` | Physis PEB (Polimi Energy Boat) | `@physis_peb` | `RECIPROCO_1_GRADO (⇄)` |
| 79 | Polo Lecco - Politecnico di Milano | `@campus.lecco.polimi` | PoliHERo | `@poli.her.o` | `RECIPROCO_1_GRADO (⇄)` |
| 80 | Polo Lecco - Politecnico di Milano | `@campus.lecco.polimi` | Polifonia | `@polifoniapolimi` | `RECIPROCO_1_GRADO (⇄)` |
| 81 | Polo Lecco - Politecnico di Milano | `@campus.lecco.polimi` | Politecnico di Milano (Account Ufficiale) | `@polimi` | `RECIPROCO_1_GRADO (⇄)` |
| 82 | Polo Lecco - Politecnico di Milano | `@campus.lecco.polimi` | Polimi FES Bike Team | `@polimi_fesbike` | `RECIPROCO_1_GRADO (⇄)` |
| 83 | Polo Lecco - Politecnico di Milano | `@campus.lecco.polimi` | Sport - Politecnico di Milano | `@sport.polimi` | `RECIPROCO_1_GRADO (⇄)` |
| 84 | Polo Lecco - Politecnico di Milano | `@campus.lecco.polimi` | PoliMi Women In Engineering | `@wie.polimi` | `RECIPROCO_1_GRADO (⇄)` |
| 85 | Mantova Campus - Politecnico di Milano | `@campus.mantova.polimi` | Polo Territoriale di Piacenza | `@campus.piacenza.polimi` | `RECIPROCO_1_GRADO (⇄)` |
| 86 | Mantova Campus - Politecnico di Milano | `@campus.mantova.polimi` | M.A.S. Mantova Archi Students | `@mantovaarchistudents` | `RECIPROCO_1_GRADO (⇄)` |
| 87 | Mantova Campus - Politecnico di Milano | `@campus.mantova.polimi` | Politecnico di Milano (Account Ufficiale) | `@polimi` | `RECIPROCO_1_GRADO (⇄)` |
| 88 | Mantova Campus - Politecnico di Milano | `@campus.mantova.polimi` | Sport - Politecnico di Milano | `@sport.polimi` | `RECIPROCO_1_GRADO (⇄)` |
| 89 | Polo Territoriale di Piacenza | `@campus.piacenza.polimi` | Politecnico di Milano (Account Ufficiale) | `@polimi` | `RECIPROCO_1_GRADO (⇄)` |
| 90 | Studenti PoliMi Cremona - Politecnico di Milano | `@cremona.svoltastudenti` | Internationals Svoltastudenti \| Polimi | `@internationals.svoltastudenti` | `RECIPROCO_1_GRADO (⇄)` |
| 91 | Studenti PoliMi Cremona - Politecnico di Milano | `@cremona.svoltastudenti` | Svoltastudenti PoliMi Lecco | `@lecco.svoltastudenti` | `RECIPROCO_1_GRADO (⇄)` |
| 92 | Studenti PoliMi Cremona - Politecnico di Milano | `@cremona.svoltastudenti` | Svoltastudenti PoliMi Piacenza | `@piacenza.svoltastudenti` | `RECIPROCO_1_GRADO (⇄)` |
| 93 | Studenti PoliMi Cremona - Politecnico di Milano | `@cremona.svoltastudenti` | Unilab Svoltastudenti | `@unilab.svoltastudenti` | `RECIPROCO_1_GRADO (⇄)` |
| 94 | CRES | `@cres_cremona` | CRES | `@cres_piacenza` | `RECIPROCO_1_GRADO (⇄)` |
| 95 | CRES | `@cres_cremona` | CRES | `@cres_polimi` | `RECIPROCO_1_GRADO (⇄)` |
| 96 | CRES | `@cres_cremona` | M.A.S. Mantova Archi Students | `@mantovaarchistudents` | `RECIPROCO_1_GRADO (⇄)` |
| 97 | CRES | `@cres_cremona` | Lista Aperta per il Diritto allo Studio | `@poli_listaperta` | `RECIPROCO_1_GRADO (⇄)` |
| 98 | CRES | `@cres_cremona` | POLIFONIA CREMONA | `@polifonia_cremona` | `RECIPROCO_1_GRADO (⇄)` |
| 99 | CRES | `@cres_cremona` | Polifonia | `@polifoniapolimi` | `RECIPROCO_1_GRADO (⇄)` |
| 100 | CRES | `@cres_cremona` | Tavolo delle Associazioni | `@polimiassociazioni` | `RECIPROCO_1_GRADO (⇄)` |
| 101 | CRES | `@cres_piacenza` | Svoltastudenti PoliMi Piacenza | `@piacenza.svoltastudenti` | `RECIPROCO_1_GRADO (⇄)` |
| 102 | CRES | `@cres_piacenza` | Tavolo delle Associazioni | `@polimiassociazioni` | `RECIPROCO_1_GRADO (⇄)` |
| 103 | CRES | `@cres_piacenza` | Svoltastudenti | `@svoltastudenti` | `RECIPROCO_1_GRADO (⇄)` |
| 104 | CRES | `@cres_polimi` | Internationals Svoltastudenti \| Polimi | `@internationals.svoltastudenti` | `RECIPROCO_1_GRADO (⇄)` |
| 105 | CRES | `@cres_polimi` | Tavolo delle Associazioni | `@polimiassociazioni` | `RECIPROCO_1_GRADO (⇄)` |
| 106 | CRES | `@cres_polimi` | Polimi Data Scientists | `@polimidatascientists` | `RECIPROCO_1_GRADO (⇄)` |
| 107 | CRES | `@cres_polimi` | Svoltastudenti | `@svoltastudenti` | `RECIPROCO_1_GRADO (⇄)` |
| 108 | CRES | `@cres_polimi` | Techno Optimist Polimi (TOP) | `@top.polimi` | `RECIPROCO_1_GRADO (⇄)` |
| 109 | DeLTA - Decentralized Leadership and Technologies Association | `@deltapolimi` | Tavolo delle Associazioni | `@polimiassociazioni` | `RECIPROCO_1_GRADO (⇄)` |
| 110 | DynamiΣ PRC | `@dynamisprc` | Fly-Mi | `@flymi_polimi` | `RECIPROCO_1_GRADO (⇄)` |
| 111 | DynamiΣ PRC | `@dynamisprc` | Physis PEB (Polimi Energy Boat) | `@physis_peb` | `RECIPROCO_1_GRADO (⇄)` |
| 112 | DynamiΣ PRC | `@dynamisprc` | PMF - Polimi Motorcycle Factory | `@polimimotorcyclefactory` | `RECIPROCO_1_GRADO (⇄)` |
| 113 | DynamiΣ PRC | `@dynamisprc` | Polimi Sailing Team | `@polimisailingteam` | `RECIPROCO_1_GRADO (⇄)` |
| 114 | DynamiΣ PRC | `@dynamisprc` | Skyward experimental Rocketry | `@skyward_er` | `RECIPROCO_1_GRADO (⇄)` |
| 115 | Entrepreneurship Club Polimi | `@eclubpolimi` | Enactus Polimi | `@enactuspolimi` | `RECIPROCO_1_GRADO (⇄)` |
| 116 | Entrepreneurship Club Polimi | `@eclubpolimi` | Fly-Mi | `@flymi_polimi` | `RECIPROCO_1_GRADO (⇄)` |
| 117 | Entrepreneurship Club Polimi | `@eclubpolimi` | Tavolo delle Associazioni | `@polimiassociazioni` | `RECIPROCO_1_GRADO (⇄)` |
| 118 | Entrepreneurship Club Polimi | `@eclubpolimi` | Polimi Data Scientists | `@polimidatascientists` | `RECIPROCO_1_GRADO (⇄)` |
| 119 | Entrepreneurship Club Polimi | `@eclubpolimi` | PoliNetwork | `@polinetwork_` | `RECIPROCO_1_GRADO (⇄)` |
| 120 | Entrepreneurship Club Polimi | `@eclubpolimi` | [R]overTech | `@polispacepolimi` | `RECIPROCO_1_GRADO (⇄)` |
| 121 | Entrepreneurship Club Polimi | `@eclubpolimi` | Starting Finance Club PoliMi | `@sfclubpolimi` | `RECIPROCO_1_GRADO (⇄)` |
| 122 | Entrepreneurship Club Polimi | `@eclubpolimi` | SITPolimi | `@sitpolimi` | `RECIPROCO_1_GRADO (⇄)` |
| 123 | Entrepreneurship Club Polimi | `@eclubpolimi` | Skyward experimental Rocketry | `@skyward_er` | `RECIPROCO_1_GRADO (⇄)` |
| 124 | Entrepreneurship Club Polimi | `@eclubpolimi` | Studenti Indipendenti | `@studenti.indipendenti.polimi` | `RECIPROCO_1_GRADO (⇄)` |
| 125 | Milan Engineering Student Association (MESA) | `@eestec.lcmilan.mesa` | 28DIGITAL Polimi | `@eitdigital_polimi` | `RECIPROCO_1_GRADO (⇄)` |
| 126 | Milan Engineering Student Association (MESA) | `@eestec.lcmilan.mesa` | Fly-Mi | `@flymi_polimi` | `RECIPROCO_1_GRADO (⇄)` |
| 127 | Milan Engineering Student Association (MESA) | `@eestec.lcmilan.mesa` | PoliNetwork | `@polinetwork_` | `RECIPROCO_1_GRADO (⇄)` |
| 128 | Milan Engineering Student Association (MESA) | `@eestec.lcmilan.mesa` | Starting Finance Club PoliMi | `@sfclubpolimi` | `RECIPROCO_1_GRADO (⇄)` |
| 129 | Milan Engineering Student Association (MESA) | `@eestec.lcmilan.mesa` | Skyward experimental Rocketry | `@skyward_er` | `RECIPROCO_1_GRADO (⇄)` |
| 130 | Milan Engineering Student Association (MESA) | `@eestec.lcmilan.mesa` | Polimi Chinese Association | `@woshou.polimi` | `RECIPROCO_1_GRADO (⇄)` |
| 131 | 28DIGITAL Polimi | `@eitdigital_polimi` | Tavolo delle Associazioni | `@polimiassociazioni` | `RECIPROCO_1_GRADO (⇄)` |
| 132 | 28DIGITAL Polimi | `@eitdigital_polimi` | Polimi Data Scientists | `@polimidatascientists` | `RECIPROCO_1_GRADO (⇄)` |
| 133 | Enactus Polimi | `@enactuspolimi` | ESTIEM LG Milan | `@estiemlgmilan` | `RECIPROCO_1_GRADO (⇄)` |
| 134 | Enactus Polimi | `@enactuspolimi` | Physis PEB (Polimi Energy Boat) | `@physis_peb` | `RECIPROCO_1_GRADO (⇄)` |
| 135 | Enactus Polimi | `@enactuspolimi` | PoliMovies | `@poli.movies` | `RECIPROCO_1_GRADO (⇄)` |
| 136 | Enactus Polimi | `@enactuspolimi` | Tavolo delle Associazioni | `@polimiassociazioni` | `RECIPROCO_1_GRADO (⇄)` |
| 137 | Enactus Polimi | `@enactuspolimi` | SITPolimi | `@sitpolimi` | `RECIPROCO_1_GRADO (⇄)` |
| 138 | Enactus Polimi | `@enactuspolimi` | TEA - Telecommunication Engineering Association | `@tea.polimi` | `RECIPROCO_1_GRADO (⇄)` |
| 139 | Erasmus Student Network (ESN) | `@esnpolimi` | Tavolo delle Associazioni | `@polimiassociazioni` | `RECIPROCO_1_GRADO (⇄)` |
| 140 | Erasmus Student Network (ESN) | `@esnpolimi` | Studenti POLIMI | `@studenti.polimi` | `RECIPROCO_1_GRADO (⇄)` |
| 141 | ESTIEM LG Milan | `@estiemlgmilan` | SoM Industrial Club PoliMi | `@industrialclubpolimi` | `RECIPROCO_1_GRADO (⇄)` |
| 142 | ESTIEM LG Milan | `@estiemlgmilan` | JEMP - Junior Enterprise Milano Politecnico | `@jemp_milano` | `RECIPROCO_1_GRADO (⇄)` |
| 143 | ESTIEM LG Milan | `@estiemlgmilan` | Tavolo delle Associazioni | `@polimiassociazioni` | `RECIPROCO_1_GRADO (⇄)` |
| 144 | ESTIEM LG Milan | `@estiemlgmilan` | Polimi Data Scientists | `@polimidatascientists` | `RECIPROCO_1_GRADO (⇄)` |
| 145 | ESTIEM LG Milan | `@estiemlgmilan` | Starting Finance Club PoliMi | `@sfclubpolimi` | `RECIPROCO_1_GRADO (⇄)` |
| 146 | ESTIEM LG Milan | `@estiemlgmilan` | Polimi Chinese Association | `@woshou.polimi` | `RECIPROCO_1_GRADO (⇄)` |
| 147 | Fly-Mi | `@flymi_polimi` | Physis PEB (Polimi Energy Boat) | `@physis_peb` | `RECIPROCO_1_GRADO (⇄)` |
| 148 | Fly-Mi | `@flymi_polimi` | PoliHERo | `@poli.her.o` | `RECIPROCO_1_GRADO (⇄)` |
| 149 | Fly-Mi | `@flymi_polimi` | PoliMovies | `@poli.movies` | `RECIPROCO_1_GRADO (⇄)` |
| 150 | Fly-Mi | `@flymi_polimi` | Poliedro | `@poliedro.polimi` | `RECIPROCO_1_GRADO (⇄)` |
| 151 | Fly-Mi | `@flymi_polimi` | Polimi FES Bike Team | `@polimi_fesbike` | `RECIPROCO_1_GRADO (⇄)` |
| 152 | Fly-Mi | `@flymi_polimi` | Tavolo delle Associazioni | `@polimiassociazioni` | `RECIPROCO_1_GRADO (⇄)` |
| 153 | Fly-Mi | `@flymi_polimi` | PMF - Polimi Motorcycle Factory | `@polimimotorcyclefactory` | `RECIPROCO_1_GRADO (⇄)` |
| 154 | Fly-Mi | `@flymi_polimi` | Polimi Sailing Team | `@polimisailingteam` | `RECIPROCO_1_GRADO (⇄)` |
| 155 | Fly-Mi | `@flymi_polimi` | PoliNetwork | `@polinetwork_` | `RECIPROCO_1_GRADO (⇄)` |
| 156 | Fly-Mi | `@flymi_polimi` | [R]overTech | `@polispacepolimi` | `RECIPROCO_1_GRADO (⇄)` |
| 157 | Fly-Mi | `@flymi_polimi` | Skyward experimental Rocketry | `@skyward_er` | `RECIPROCO_1_GRADO (⇄)` |
| 158 | Fly-Mi | `@flymi_polimi` | Green Mecc | `@team_green_mecc` | `RECIPROCO_1_GRADO (⇄)` |
| 159 | SoM Industrial Club PoliMi | `@industrialclubpolimi` | Polimi Sailing Team | `@polimisailingteam` | `RECIPROCO_1_GRADO (⇄)` |
| 160 | SoM Industrial Club PoliMi | `@industrialclubpolimi` | Starting Finance Club PoliMi | `@sfclubpolimi` | `RECIPROCO_1_GRADO (⇄)` |
| 161 | Internationals Svoltastudenti \| Polimi | `@internationals.svoltastudenti` | Svoltastudenti PoliMi Lecco | `@lecco.svoltastudenti` | `RECIPROCO_1_GRADO (⇄)` |
| 162 | Internationals Svoltastudenti \| Polimi | `@internationals.svoltastudenti` | Svoltastudenti PoliMi Piacenza | `@piacenza.svoltastudenti` | `RECIPROCO_1_GRADO (⇄)` |
| 163 | Internationals Svoltastudenti \| Polimi | `@internationals.svoltastudenti` | Svoltastudenti | `@svoltastudenti` | `RECIPROCO_1_GRADO (⇄)` |
| 164 | Indian Students Group PoliMI - ISA | `@isa.polimi` | Studenti Indipendenti | `@studenti.indipendenti.polimi` | `RECIPROCO_1_GRADO (⇄)` |
| 165 | JEMP - Junior Enterprise Milano Politecnico | `@jemp_milano` | Physis PEB (Polimi Energy Boat) | `@physis_peb` | `RECIPROCO_1_GRADO (⇄)` |
| 166 | JEMP - Junior Enterprise Milano Politecnico | `@jemp_milano` | Poliedro | `@poliedro.polimi` | `RECIPROCO_1_GRADO (⇄)` |
| 167 | JEMP - Junior Enterprise Milano Politecnico | `@jemp_milano` | [R]overTech | `@polispacepolimi` | `RECIPROCO_1_GRADO (⇄)` |
| 168 | JEMP - Junior Enterprise Milano Politecnico | `@jemp_milano` | Starting Finance Club PoliMi | `@sfclubpolimi` | `RECIPROCO_1_GRADO (⇄)` |
| 169 | La Terna Sinistrorsa | `@la_terna_sinistrorsa` | Lanterna 🏮 | `@lanterna.polimi` | `RECIPROCO_1_GRADO (⇄)` |
| 170 | La Terna Sinistrorsa | `@la_terna_sinistrorsa` | PoliMi Social Games | `@polimisocialgames` | `RECIPROCO_1_GRADO (⇄)` |
| 171 | Svoltastudenti PoliMi Lecco | `@lecco.svoltastudenti` | Svoltastudenti PoliMi Piacenza | `@piacenza.svoltastudenti` | `RECIPROCO_1_GRADO (⇄)` |
| 172 | Svoltastudenti PoliMi Lecco | `@lecco.svoltastudenti` | Unilab Svoltastudenti | `@unilab.svoltastudenti` | `RECIPROCO_1_GRADO (⇄)` |
| 173 | Matricole del PoliMi | `@matricole.polimi` | Physis PEB (Polimi Energy Boat) | `@physis_peb` | `RECIPROCO_1_GRADO (⇄)` |
| 174 | Matricole del PoliMi | `@matricole.polimi` | PoliNetwork | `@polinetwork_` | `RECIPROCO_1_GRADO (⇄)` |
| 175 | Matricole del PoliMi | `@matricole.polimi` | Skyward experimental Rocketry | `@skyward_er` | `RECIPROCO_1_GRADO (⇄)` |
| 176 | Matricole del PoliMi | `@matricole.polimi` | Svoltastudenti | `@svoltastudenti` | `RECIPROCO_1_GRADO (⇄)` |
| 177 | MechVolleyPoliMi | `@mechvolleypolimi` | Sport - Politecnico di Milano | `@sport.polimi` | `RECIPROCO_1_GRADO (⇄)` |
| 178 | MENSA POLIMI FAN CLUB | `@mensapolimifanclub` | Dizionario per matricole spaesate | `@sorrywhat.polimi` | `RECIPROCO_1_GRADO (⇄)` |
| 179 | Nanoscience Innovation and Nanotechnology Engineering (NINE) | `@nine.polimi` | Poliedro | `@poliedro.polimi` | `RECIPROCO_1_GRADO (⇄)` |
| 180 | Nanoscience Innovation and Nanotechnology Engineering (NINE) | `@nine.polimi` | Tavolo delle Associazioni | `@polimiassociazioni` | `RECIPROCO_1_GRADO (⇄)` |
| 181 | Nanoscience Innovation and Nanotechnology Engineering (NINE) | `@nine.polimi` | Polimi Data Scientists | `@polimidatascientists` | `RECIPROCO_1_GRADO (⇄)` |
| 182 | Nanoscience Innovation and Nanotechnology Engineering (NINE) | `@nine.polimi` | Poli.Radio | `@poliradio` | `RECIPROCO_1_GRADO (⇄)` |
| 183 | Nanoscience Innovation and Nanotechnology Engineering (NINE) | `@nine.polimi` | Politecnico Open Unix Labs (POUL) | `@poul.polimi` | `RECIPROCO_1_GRADO (⇄)` |
| 184 | Passion Lab | `@passionlab.polimi` | Svoltastudenti | `@svoltastudenti` | `RECIPROCO_1_GRADO (⇄)` |
| 185 | Physis PEB (Polimi Energy Boat) | `@physis_peb` | Polimi FES Bike Team | `@polimi_fesbike` | `RECIPROCO_1_GRADO (⇄)` |
| 186 | Physis PEB (Polimi Energy Boat) | `@physis_peb` | Tavolo delle Associazioni | `@polimiassociazioni` | `RECIPROCO_1_GRADO (⇄)` |
| 187 | Physis PEB (Polimi Energy Boat) | `@physis_peb` | Polimi Sailing Team | `@polimisailingteam` | `RECIPROCO_1_GRADO (⇄)` |
| 188 | Physis PEB (Polimi Energy Boat) | `@physis_peb` | Poli.Radio | `@poliradio` | `RECIPROCO_1_GRADO (⇄)` |
| 189 | Physis PEB (Polimi Energy Boat) | `@physis_peb` | Green Mecc | `@team_green_mecc` | `RECIPROCO_1_GRADO (⇄)` |
| 190 | Svoltastudenti PoliMi Piacenza | `@piacenza.svoltastudenti` | Unilab Svoltastudenti | `@unilab.svoltastudenti` | `RECIPROCO_1_GRADO (⇄)` |
| 191 | PoliHERo | `@poli.her.o` | PoliMovies | `@poli.movies` | `RECIPROCO_1_GRADO (⇄)` |
| 192 | PoliHERo | `@poli.her.o` | Poliedro | `@poliedro.polimi` | `RECIPROCO_1_GRADO (⇄)` |
| 193 | PoliHERo | `@poli.her.o` | Polifonia | `@polifoniapolimi` | `RECIPROCO_1_GRADO (⇄)` |
| 194 | PoliHERo | `@poli.her.o` | Tavolo delle Associazioni | `@polimiassociazioni` | `RECIPROCO_1_GRADO (⇄)` |
| 195 | PoliHERo | `@poli.her.o` | [R]overTech | `@polispacepolimi` | `RECIPROCO_1_GRADO (⇄)` |
| 196 | PoliHERo | `@poli.her.o` | Resilient - GAP | `@resilient_gap` | `RECIPROCO_1_GRADO (⇄)` |
| 197 | PoliHERo | `@poli.her.o` | Skyward experimental Rocketry | `@skyward_er` | `RECIPROCO_1_GRADO (⇄)` |
| 198 | PoliHERo | `@poli.her.o` | Il Teatro delle Biglie | `@teatrodellebiglie` | `RECIPROCO_1_GRADO (⇄)` |
| 199 | PoliHERo | `@poli.her.o` | PoliMi Women In Engineering | `@wie.polimi` | `RECIPROCO_1_GRADO (⇄)` |
| 200 | PoliMovies | `@poli.movies` | Polifonia | `@polifoniapolimi` | `RECIPROCO_1_GRADO (⇄)` |
| 201 | PoliMovies | `@poli.movies` | Tavolo delle Associazioni | `@polimiassociazioni` | `RECIPROCO_1_GRADO (⇄)` |
| 202 | PoliMovies | `@poli.movies` | PoliMi Social Games | `@polimisocialgames` | `RECIPROCO_1_GRADO (⇄)` |
| 203 | PoliMovies | `@poli.movies` | PoliNetwork | `@polinetwork_` | `RECIPROCO_1_GRADO (⇄)` |
| 204 | PoliMovies | `@poli.movies` | Poli.Radio | `@poliradio` | `RECIPROCO_1_GRADO (⇄)` |
| 205 | PoliMovies | `@poli.movies` | Resilient - GAP | `@resilient_gap` | `RECIPROCO_1_GRADO (⇄)` |
| 206 | PoliMovies | `@poli.movies` | Il Teatro delle Biglie | `@teatrodellebiglie` | `RECIPROCO_1_GRADO (⇄)` |
| 207 | Lista Aperta per il Diritto allo Studio | `@poli_listaperta` | Svoltastudenti | `@svoltastudenti` | `RECIPROCO_1_GRADO (⇄)` |
| 208 | Poliedro | `@poliedro.polimi` | Polifonia | `@polifoniapolimi` | `RECIPROCO_1_GRADO (⇄)` |
| 209 | Poliedro | `@poliedro.polimi` | Tavolo delle Associazioni | `@polimiassociazioni` | `RECIPROCO_1_GRADO (⇄)` |
| 210 | Poliedro | `@poliedro.polimi` | PoliMi Social Games | `@polimisocialgames` | `RECIPROCO_1_GRADO (⇄)` |
| 211 | Poliedro | `@poliedro.polimi` | PoliNetwork | `@polinetwork_` | `RECIPROCO_1_GRADO (⇄)` |
| 212 | Poliedro | `@poliedro.polimi` | Politecnico Open Unix Labs (POUL) | `@poul.polimi` | `RECIPROCO_1_GRADO (⇄)` |
| 213 | Poliedro | `@poliedro.polimi` | SITPolimi | `@sitpolimi` | `RECIPROCO_1_GRADO (⇄)` |
| 214 | Poliedro | `@poliedro.polimi` | Skyward experimental Rocketry | `@skyward_er` | `RECIPROCO_1_GRADO (⇄)` |
| 215 | Poliedro | `@poliedro.polimi` | Il Teatro delle Biglie | `@teatrodellebiglie` | `RECIPROCO_1_GRADO (⇄)` |
| 216 | Poliedro | `@poliedro.polimi` | PoliMi Women In Engineering | `@wie.polimi` | `RECIPROCO_1_GRADO (⇄)` |
| 217 | Poliedro | `@poliedro.polimi` | Polimi Chinese Association | `@woshou.polimi` | `RECIPROCO_1_GRADO (⇄)` |
| 218 | POLIFONIA CREMONA | `@polifonia_cremona` | Polifonia | `@polifoniapolimi` | `RECIPROCO_1_GRADO (⇄)` |
| 219 | POLIFONIA CREMONA | `@polifonia_cremona` | Tavolo delle Associazioni | `@polimiassociazioni` | `RECIPROCO_1_GRADO (⇄)` |
| 220 | POLIFONIA CREMONA | `@polifonia_cremona` | PoliNetwork | `@polinetwork_` | `RECIPROCO_1_GRADO (⇄)` |
| 221 | Polifonia | `@polifoniapolimi` | PoliNetwork | `@polinetwork_` | `RECIPROCO_1_GRADO (⇄)` |
| 222 | Polifonia | `@polifoniapolimi` | [R]overTech | `@polispacepolimi` | `RECIPROCO_1_GRADO (⇄)` |
| 223 | Polifonia | `@polifoniapolimi` | Politecnico Open Unix Labs (POUL) | `@poul.polimi` | `RECIPROCO_1_GRADO (⇄)` |
| 224 | Poli Kudos · Student Run Club Milano | `@polikudos` | PoliMi Volley Club | `@polimivolley` | `RECIPROCO_1_GRADO (⇄)` |
| 225 | Politecnico di Milano (Account Ufficiale) | `@polimi` | PoliMOVE Autonomous Racing Team | `@polimoveracingteam` | `RECIPROCO_1_GRADO (⇄)` |
| 226 | Politecnico di Milano (Account Ufficiale) | `@polimi` | Sport - Politecnico di Milano | `@sport.polimi` | `RECIPROCO_1_GRADO (⇄)` |
| 227 | PoliMi Agorà | `@polimi.agora` | PoliMi Turkish Society | `@polimiturkishsociety` | `RECIPROCO_1_GRADO (⇄)` |
| 228 | PoliMi Agorà | `@polimi.agora` | [R]overTech | `@polispacepolimi` | `RECIPROCO_1_GRADO (⇄)` |
| 229 | Polimi FES Bike Team | `@polimi_fesbike` | PMF - Polimi Motorcycle Factory | `@polimimotorcyclefactory` | `RECIPROCO_1_GRADO (⇄)` |
| 230 | Tavolo delle Associazioni | `@polimiassociazioni` | Polimi Data Scientists | `@polimidatascientists` | `RECIPROCO_1_GRADO (⇄)` |
| 231 | Tavolo delle Associazioni | `@polimiassociazioni` | PoliMi Social Games | `@polimisocialgames` | `RECIPROCO_1_GRADO (⇄)` |
| 232 | Tavolo delle Associazioni | `@polimiassociazioni` | Poli.Radio | `@poliradio` | `RECIPROCO_1_GRADO (⇄)` |
| 233 | Tavolo delle Associazioni | `@polimiassociazioni` | [R]overTech | `@polispacepolimi` | `RECIPROCO_1_GRADO (⇄)` |
| 234 | Tavolo delle Associazioni | `@polimiassociazioni` | Politecnico Open Unix Labs (POUL) | `@poul.polimi` | `RECIPROCO_1_GRADO (⇄)` |
| 235 | Tavolo delle Associazioni | `@polimiassociazioni` | Resilient - GAP | `@resilient_gap` | `RECIPROCO_1_GRADO (⇄)` |
| 236 | Tavolo delle Associazioni | `@polimiassociazioni` | Scacchi Polimi | `@scacchipolimi` | `RECIPROCO_1_GRADO (⇄)` |
| 237 | Tavolo delle Associazioni | `@polimiassociazioni` | Starting Finance Club PoliMi | `@sfclubpolimi` | `RECIPROCO_1_GRADO (⇄)` |
| 238 | Tavolo delle Associazioni | `@polimiassociazioni` | Skyward experimental Rocketry | `@skyward_er` | `RECIPROCO_1_GRADO (⇄)` |
| 239 | Tavolo delle Associazioni | `@polimiassociazioni` | Il Teatro delle Biglie | `@teatrodellebiglie` | `RECIPROCO_1_GRADO (⇄)` |
| 240 | Tavolo delle Associazioni | `@polimiassociazioni` | Techno Optimist Polimi (TOP) | `@top.polimi` | `RECIPROCO_1_GRADO (⇄)` |
| 241 | Tavolo delle Associazioni | `@polimiassociazioni` | Polimi Chinese Association | `@woshou.polimi` | `RECIPROCO_1_GRADO (⇄)` |
| 242 | Polimi Data Scientists | `@polimidatascientists` | [R]overTech | `@polispacepolimi` | `RECIPROCO_1_GRADO (⇄)` |
| 243 | Polimi Data Scientists | `@polimidatascientists` | Starting Finance Club PoliMi | `@sfclubpolimi` | `RECIPROCO_1_GRADO (⇄)` |
| 244 | PMF - Polimi Motorcycle Factory | `@polimimotorcyclefactory` | Poli.Radio | `@poliradio` | `RECIPROCO_1_GRADO (⇄)` |
| 245 | PMF - Polimi Motorcycle Factory | `@polimimotorcyclefactory` | Politecnico Open Unix Labs (POUL) | `@poul.polimi` | `RECIPROCO_1_GRADO (⇄)` |
| 246 | PMF - Polimi Motorcycle Factory | `@polimimotorcyclefactory` | Skyward experimental Rocketry | `@skyward_er` | `RECIPROCO_1_GRADO (⇄)` |
| 247 | PMF - Polimi Motorcycle Factory | `@polimimotorcyclefactory` | Sport - Politecnico di Milano | `@sport.polimi` | `RECIPROCO_1_GRADO (⇄)` |
| 248 | PMF - Polimi Motorcycle Factory | `@polimimotorcyclefactory` | Green Mecc | `@team_green_mecc` | `RECIPROCO_1_GRADO (⇄)` |
| 249 | Polimi Sailing Team | `@polimisailingteam` | Starting Finance Club PoliMi | `@sfclubpolimi` | `RECIPROCO_1_GRADO (⇄)` |
| 250 | PoliMi Social Games | `@polimisocialgames` | Politecnico Open Unix Labs (POUL) | `@poul.polimi` | `RECIPROCO_1_GRADO (⇄)` |
| 251 | PoliMi Turkish Society | `@polimiturkishsociety` | PoliNetwork | `@polinetwork_` | `RECIPROCO_1_GRADO (⇄)` |
| 252 | PoliMOVE Autonomous Racing Team | `@polimoveracingteam` | Spotted Automazione Polimi | `@spotted.automazione` | `RECIPROCO_1_GRADO (⇄)` |
| 253 | PoliNetwork | `@polinetwork_` | PoliNetwork International | `@polinetwork_international` | `RECIPROCO_1_GRADO (⇄)` |
| 254 | PoliNetwork | `@polinetwork_` | Poli.Radio | `@poliradio` | `RECIPROCO_1_GRADO (⇄)` |
| 255 | PoliNetwork | `@polinetwork_` | [R]overTech | `@polispacepolimi` | `RECIPROCO_1_GRADO (⇄)` |
| 256 | PoliNetwork | `@polinetwork_` | Resilient - GAP | `@resilient_gap` | `RECIPROCO_1_GRADO (⇄)` |
| 257 | PoliNetwork | `@polinetwork_` | SITPolimi | `@sitpolimi` | `RECIPROCO_1_GRADO (⇄)` |
| 258 | PoliNetwork | `@polinetwork_` | Skyward experimental Rocketry | `@skyward_er` | `RECIPROCO_1_GRADO (⇄)` |
| 259 | PoliNetwork | `@polinetwork_` | Studenti POLIMI | `@studenti.polimi` | `RECIPROCO_1_GRADO (⇄)` |
| 260 | PoliNetwork | `@polinetwork_` | TEA - Telecommunication Engineering Association | `@tea.polimi` | `RECIPROCO_1_GRADO (⇄)` |
| 261 | PoliNetwork | `@polinetwork_` | Techno Optimist Polimi (TOP) | `@top.polimi` | `RECIPROCO_1_GRADO (⇄)` |
| 262 | PoliNetwork | `@polinetwork_` | @uffici.polimi | `@uffici.polimi` | `RECIPROCO_1_GRADO (⇄)` |
| 263 | Poli.Radio | `@poliradio` | [R]overTech | `@polispacepolimi` | `RECIPROCO_1_GRADO (⇄)` |
| 264 | Poli.Radio | `@poliradio` | Politecnico Open Unix Labs (POUL) | `@poul.polimi` | `RECIPROCO_1_GRADO (⇄)` |
| 265 | Poli.Radio | `@poliradio` | SITPolimi | `@sitpolimi` | `RECIPROCO_1_GRADO (⇄)` |
| 266 | Poli.Radio | `@poliradio` | Skyward experimental Rocketry | `@skyward_er` | `RECIPROCO_1_GRADO (⇄)` |
| 267 | Poli.Radio | `@poliradio` | Sport - Politecnico di Milano | `@sport.polimi` | `RECIPROCO_1_GRADO (⇄)` |
| 268 | Poli.Radio | `@poliradio` | Il Teatro delle Biglie | `@teatrodellebiglie` | `RECIPROCO_1_GRADO (⇄)` |
| 269 | Poli.Radio | `@poliradio` | Polimi Chinese Association | `@woshou.polimi` | `RECIPROCO_1_GRADO (⇄)` |
| 270 | [R]overTech | `@polispacepolimi` | Politecnico Open Unix Labs (POUL) | `@poul.polimi` | `RECIPROCO_1_GRADO (⇄)` |
| 271 | [R]overTech | `@polispacepolimi` | Skyward experimental Rocketry | `@skyward_er` | `RECIPROCO_1_GRADO (⇄)` |
| 272 | Politecnico Open Unix Labs (POUL) | `@poul.polimi` | Resilient - GAP | `@resilient_gap` | `RECIPROCO_1_GRADO (⇄)` |
| 273 | Politecnico Open Unix Labs (POUL) | `@poul.polimi` | Starting Finance Club PoliMi | `@sfclubpolimi` | `RECIPROCO_1_GRADO (⇄)` |
| 274 | Politecnico Open Unix Labs (POUL) | `@poul.polimi` | PoliMi Women In Engineering | `@wie.polimi` | `RECIPROCO_1_GRADO (⇄)` |
| 275 | SITPolimi | `@sitpolimi` | Polimi Chinese Association | `@woshou.polimi` | `RECIPROCO_1_GRADO (⇄)` |
| 276 | Skyward experimental Rocketry | `@skyward_er` | Studenti POLIMI | `@studenti.polimi` | `RECIPROCO_1_GRADO (⇄)` |
| 277 | Skyward experimental Rocketry | `@skyward_er` | Green Mecc | `@team_green_mecc` | `RECIPROCO_1_GRADO (⇄)` |
| 278 | TEA - Telecommunication Engineering Association | `@tea.polimi` | Techno Optimist Polimi (TOP) | `@top.polimi` | `RECIPROCO_1_GRADO (⇄)` |
