# Benchmark di ProfileMetaNanni 1.3.0: che cosa è stato provato

Questa pagina dice che cosa è stato provato nel benchmark della versione 1.3.0, con quali versioni e dati, e da dove viene ogni tabella. Il benchmark è descritto in una nota tecnica (Technical Note) inviata a una rivista. Le prove precedenti sono in fondo, come prove distinte.

English version: [benchmark_EN.md](benchmark_EN.md).

## 1. In breve

Nel benchmark riportato, ProfileMetaNanni ha completato tutte e due le procedure di profilazione tassonomica per due campioni di salame e un campione di kefir su un portatile con Windows 11, 32 GiB di RAM fisica e un SSD NVMe. Il gruppo di processi Linux in WSL2 era limitato a 8 GiB, con lo swap disattivato.

Il benchmark ha due esperimenti separati:

- **Esperimento A, confronto appaiato su Google Colab.** Confronta ProfileMetaNanni con la procedura classica a riga di comando su una macchina con molta memoria. Misura la concordanza dei profili. Non è una prova con poca memoria.
- **Esperimento B, prove di fattibilità sul portatile.** Usa solo ProfileMetaNanni, con il limite di memoria scritto sopra. Mostra che le analisi finiscono dentro quel limite.

Due cose non sono state provate: un PC con 8 GB di RAM fisica, e la procedura classica dentro il limite di 8 GiB.

MetaPhlAn e Kraken 2 con Bracken sono due metodi con riferimenti e denominatori diversi. In questa pagina i loro risultati sono sempre riportati separati.

## 2. Versione del programma

| Che cosa | Valore |
|---|---|
| Versione | 1.3.0, costruita il 29 novembre 2026 |
| Commit | `4919b2e65134921787332e0bdb28bb771148d2de` |
| Tag | `v1.3.0`, sullo stesso commit |
| Sorgente a quel commit | <https://github.com/GiampieroFederici/profilemetananni/tree/4919b2e65134921787332e0bdb28bb771148d2de> |
| Come si controlla | `git rev-parse 'v1.3.0^{commit}'` deve scrivere il commit qui sopra |

Questa pagina è stata aggiunta dopo quel commit. Non cambia nessun file del programma: il commit e il tag restano come sono.

Nell'esperimento B il motore è stato lanciato dalla riga di comando (`pmn-motore esegui`), da una copia del sorgente a quel commit. L'installatore e le finestre dell'app non facevano parte del benchmark.

## 3. Strumenti e versioni

Le versioni sono fissate nei file di blocco del commit, in [`installer/lock/`](../installer/lock).

| Passo | Strumento | Versione |
|---|---|---|
| Pulizia delle read | fastp | 1.4.0 |
| Controllo di qualità delle read | FastQC, MultiQC | 0.13.0, 1.35 |
| Rimozione delle read dell'ospite | Bowtie 2, samtools | 2.5.5, 1.24 |
| Profilo con geni marcatori | MetaPhlAn, con Bowtie 2 | 4.3, 2.5.5 |
| Profilo per k-mer | Kraken 2, Bracken | 2.17.2, 3.1 |
| Scarico delle read pubbliche (solo nella dimostrazione) | SRA Toolkit | 3.4.1 |
| Più campioni | R, vegan | 4.5.3, 2.7-5 |

## 4. Indici e riferimenti usati davvero

| Che cosa | Usato nel benchmark | Dove |
|---|---|---|
| Marcatori di MetaPhlAn | `mpa_vJan25_CHOCOPhlAnSGB_202503` | tutti e due gli esperimenti |
| Indice di MetaPhlAn in un solo file | solo la procedura classica | esperimento A |
| Indice di MetaPhlAn in sei parti | ProfileMetaNanni | esperimenti A e B |
| Database di Kraken 2 | PlusPF completo del 26 giugno 2026 (`k2_pluspf_20260626`, MD5 dell'archivio `0e77cb8d6de14e083727555b6097d319`) | tutti e due gli esperimenti |
| Bracken | livello di specie, distribuzione a 150 nt, almeno 10 read; confidence di Kraken 2 a 0,5 | tutti e due gli esperimenti |
| Riferimenti dell'ospite | maiale Sscrofa11.1 (GCF_000003025.6) per il salame; bovino ARS-UCD1.2 (GCF_002263795.1) per il kefir; uomo GRCh38.p14 (GCF_000001405.40) per tutti i campioni. Il controllo è stato filtrato solo contro l'uomo | tutti e due gli esperimenti |

L'indice unico e le sei parti insieme contengono gli stessi 11.412.945 nomi di marcatori (stessa SHA-256 delle due liste ordinate, `ec8203f045074571655f0e402d40bf18c355555849154d4d3f9782fc54422f0c`).

Non usati nel benchmark: l'indice rapido di Kraken 2 (PlusPF-8), i riferimenti di pecora e vite, un ospite aggiunto dall'utente, il database `vJan26` di MetaPhlAn.

## 5. Dati pubblici

Tutti i campioni sono corse di sequenziamento pubbliche, prese come file FASTQ dall'European Nucleotide Archive (ENA).

| Corsa | Campione | BioProject | Coppie di read depositate | Coppie di read dopo il filtro | Esperimento A (Colab) | Esperimento B (portatile) |
|---|---|---|---|---|---|---|
| SRR4875279 | Salame a fermentazione spontanea, giorno 7 (S_7_A) | PRJNA352236 | 3.240.847 | 984.860 | 3 confronti appaiati (ripetizioni tecniche) | sì |
| SRR4875292 | Salame a fermentazione spontanea, giorno 40 (S_40_B) | PRJNA352236 | 12.002.733 | 2.072.074 | 1 confronto appaiato | sì |
| ERR4757815 | Kefir di latte (FS12) | PRJEB35321 | 4.232.345 | 3.574.488 | 1 confronto appaiato | sì |
| ERR4757841 | Kefir da latte pastorizzato (FS43) | PRJEB35321 | 2.632.345 | 2.123.247 | 1 confronto appaiato | no |
| ERR2984773 | Controllo ZymoBIOMICS D6300, lotto ZRC190633 | PRJEB29504 | 8.785.731 | 7.919.116 | 1 confronto appaiato | no |

Studi di origine: salame, Ferrocino et al. 2018, doi:10.1128/AEM.02120-17; kefir, Leech et al. 2020, doi:10.1128/mSystems.00522-20; read del controllo, Nicholls et al. 2019, doi:10.1093/gigascience/giz043.

## 6. Esperimento A: confronto appaiato su Google Colab

**Macchina.** Google Colab Enterprise, istanza `n2-highmem-32`: 32 CPU virtuali, 256 GiB di memoria nominale, disco dati SSD da 400 GiB. Ogni corsa aveva 4 CPU logiche. Il database di Kraken 2 era tenuto in memoria.

**Disegno.** Sette confronti appaiati, 14 corse. In ogni coppia la procedura classica a riga di comando e ProfileMetaNanni hanno usato gli stessi file di read nella stessa sessione. In tutte e sette le coppie le read filtrate delle due procedure avevano la stessa SHA-256.

**MetaPhlAn.** In ogni coppia le due procedure hanno riportato le stesse specie.

| Campione | Specie in tutte e due le procedure | Differenza massima per specie (punti percentuali) |
|---|---|---|
| Salame, giorno 7 (3 coppie) | 27 | 0,001063 |
| Salame, giorno 40 | 30 | 0,001351 |
| Kefir FS12 | 6 | 0,000661 |
| Kefir FS43 | 6 | 0,001892 |
| Controllo D6300 | 9 | 0,000350 |

La memoria del passo di MetaPhlAn (massimo campionato della quota proporzionale di memoria dei processi, proportional set size o PSS) è stata da 34,62 a 34,82 GiB con l'indice unico e da 4,44 a 4,45 GiB con le sei parti. Nel controllo circa il 5 % delle assegnazioni fra read e marcatore era diverso fra le due procedure (781.684 in comune, su 822.464 e 822.954). Questa misura riguarda solo il controllo.

**Kraken 2 con Bracken.** In tutte e sette le coppie i report di Kraken 2 e i profili di Bracken erano identici al byte. Il massimo campionato della PSS in questo passo è stato da 103,85 a 108,87 GiB in tutte e due le procedure, perché il database era tenuto in memoria.

## 7. Esperimento B: prove di fattibilità sul portatile

**Macchina e limiti.**

| Che cosa | Valore |
|---|---|
| Computer | portatile con Windows 11, Intel Core Ultra 9 275HX, 32 GiB di RAM fisica, SSD NVMe |
| Linux | WSL2 |
| Limite di memoria | 8 GiB (8.589.934.592 byte) sul gruppo di processi Linux, messo con `systemd-run` (`MemoryMax`) |
| Swap | disattivato (`MemorySwapMax=0`) |
| Processori | 4 CPU logiche |
| Thread | Bowtie 2: 4. Kraken 2: 16 (il programma moltiplica per quattro i thread chiesti quando la tabella principale del database è più grande della memoria che Linux dichiara) |
| Database di Kraken 2 | letto dal disco con la mappatura dei file in memoria (memory mapping), con la libreria di accesso al disco del programma (`motore/pmn_casuale.c`) attiva |

**Risultati.** ProfileMetaNanni ha completato le tre corse: codice di uscita zero, due profili leggibili, nessun evento di memoria esaurita, swap mai usato.

| Corsa | Campione | Tempo fino ai due profili | Picco di memoria del gruppo di processi Linux | Massimo campionato della PSS |
|---|---|---|---|---|
| F2_W01_B_T02 | Salame, giorno 7 (SRR4875279) | 16 min 08 s | 7,23 GiB | 6,70 GiB |
| F2_W02_B_T01 | Salame, giorno 40 (SRR4875292) | 31 min 47 s | 7,24 GiB | 6,71 GiB |
| F2_W03_B_T01 | Kefir FS12 (ERR4757815) | 21 min 33 s | 7,22 GiB | 6,69 GiB |

Il picco del gruppo di processi comprende la cache dei file attribuita al gruppo. Il tempo parte dalla pulizia delle read e finisce quando si chiude l'ultima tabella in uscita. Non comprende l'installazione né lo scarico di read e database.

**MetaPhlAn.** La memoria attribuita al gruppo durante questo passo è arrivata a 7,04-7,15 GiB (massimo campionato). Ogni profilo è stato confrontato con il profilo di ProfileMetaNanni dello stesso campione nell'esperimento A: tutte le righe numeriche erano identiche (92 su 92, 92 su 92 e 29 su 29). Le impronte dei file sono diverse.

**Kraken 2 con Bracken.** La memoria attribuita al gruppo durante questo passo è arrivata a 7,21-7,23 GiB (massimo campionato). I report di Kraken 2 e i profili di Bracken erano identici al byte a quelli dello stesso campione nell'esperimento A.

**Che cosa questo esperimento non mostra.**

- Il portatile aveva 32 GiB di RAM fisica. Il limite vale per il gruppo di processi Linux. Non è la prova di un PC con 8 GB di RAM fisica.
- La procedura classica non è stata provata dentro il limite. C'è una sola diagnosi della procedura classica, limitata a Kraken 2 e a 6 GiB: è stata fermata prima che Kraken 2 scrivesse un report, con zero eventi di memoria esaurita. Non è un confronto sullo stesso portatile a 8 GiB.
- Il kefir FS43 e il controllo sono stati analizzati solo su Colab.
- Il disco era un SSD NVMe. Altri tipi di disco non sono stati provati.

## 8. Spazio su disco

Lo spazio su disco è un requisito separato dalla memoria.

| Che cosa | Valore | Fonte |
|---|---|---|
| Tabella principale del database di Kraken 2 (`hash.k2d`) | 117.958.174.752 byte, circa 110 GiB | dimensione del file registrata prima delle corse sul portatile |
| Database da scaricare | 139,0 GB | somma di [`installer/catalogo.tsv`](../installer/catalogo.tsv) |
| Database dopo l'estrazione | 169,3 GB | somma di [`installer/catalogo.tsv`](../installer/catalogo.tsv) |
| Spazio libero che chiede l'installatore | circa 180 GB | [README](../README.md#requisiti) |

## 9. Prove precedenti con 8 GB assegnati (prove distinte)

Queste prove sono state fatte prima del benchmark, con versioni precedenti della 1.3.0. Quelle versioni usavano MetaPhlAn 4.2.4 e toglievano le read dell'ospite in un solo passaggio. Non sono la configurazione del benchmark e sono riportate a parte.

| Prova | Configurazione | Versione | Parti del programma coperte | Esito |
|---|---|---|---|---|
| Ubuntu in macchina virtuale, 10 novembre 2026 | Ubuntu 24.04 in WSL2, sullo stesso portatile (32 GiB di RAM fisica). Tutta la macchina virtuale WSL2 era limitata a 4 processori e 8 GB di memoria con 2 GB di swap; poi 6 GB senza swap; poi 4 GB con 1 GB di swap | commit `3d0aad5` e `3122362` | installatore per Ubuntu da zero, motore, app. Tutti i passi dell'analisi, con il database completo di Kraken 2 | Salame intero SRR4875279 completato nelle tre impostazioni (24 min, 26 min, 29 min 30 s con lo scarico delle read). I 13 file in uscita erano identici al byte a quelli della versione 1.2. Controllo ERR2984773 completato con 8 GB e 2 GB di swap (2 h 34 min) |
| Windows in macchina virtuale, 10 e 11 novembre 2026 | macchina virtuale con Windows 11 pulito sullo stesso portatile, 8.192 MB di memoria fissa, 4 processori, virtualizzazione annidata. Linux dentro la WSL riceveva 4.010.548 kB di memoria e 1 GB di swap | zip dal commit `a8143cb` | installatore per Windows con lo scarico vero, prova finale, app. Tutti i passi dell'analisi, con il database completo di Kraken 2 | Installazione VERDE in 3 h 28 min. Salame intero SRR4875279 dall'app in 59 min 8 s. 13 file in uscita identici al byte al riferimento. Nessun processo chiuso dal kernel. Swap usato fino al 75 % |
| Portatile fisico con Ubuntu, 12 novembre 2026 | Ubuntu 26.04, Intel Core i7-1165G7, 15,3 GB di memoria, 0,5 GB di swap, disco NVMe | versione 1.3.0, versione precedente | installatore per Ubuntu con lo scarico vero, prova finale, app, analisi del campione d'esempio (200.000 coppie) | Installazione completata. Analisi dell'esempio dall'app in 3 min 50 s, memoria usata fino a 5,6 GB |

In queste prove la macchina virtuale aveva 8 GB assegnati, ma il computer sotto aveva 32 GiB di RAM fisica. Non sono prove di un PC con 8 GB di RAM fisica.

## 10. Da dove vengono le tabelle

I numeri di questa pagina vengono dal materiale supplementare della nota tecnica.

| Contenuto | Tabella supplementare |
|---|---|
| Campioni, codici pubblici, impronte dei file di read | S5 |
| Le 17 corse completate, con impostazioni, tempi e memoria | S6a |
| Tre registrazioni fuori dal benchmark (due tentativi fermati prima del cronometro, una diagnosi) | S6b |
| Memoria per corsa e per passo | S6c, anche come `Stage_Memory.tsv` |
| Concordanza per metodo, 30 confronti | S7 |
| Composizione del controllo e assegnazioni ai marcatori | S8 |
| Controlli del modulo per più campioni | S9 |
| Risultati nativi riga per riga | S10 |

Le tabelle supplementari, gli script di lancio e i registri delle corse del benchmark non sono in questo deposito. Le tabelle fanno parte del materiale supplementare della nota tecnica. L'autore conserva gli script di lancio e i registri completi.

## 11. Che cosa richiederebbe un nuovo benchmark

- ProfileMetaNanni su un PC con 8 GB di RAM fisica, con Windows 11 e con Ubuntu.
- La procedura classica dentro un limite di 8 GiB sullo stesso portatile.
- Il kefir FS43 e il controllo dentro il limite di 8 GiB.
- Un disco che non sia un SSD NVMe.
- Installazione e analisi dall'app con la versione del benchmark, dentro lo stesso limite.
- Altri tipi di campione e altri riferimenti dell'ospite.
