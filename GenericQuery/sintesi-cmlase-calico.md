# Sintesi: CMLase e l’enzima di Calico/Revel

**Fonte primaria:** Trabosh, Cravens et al., *Reversal of protein chemical aging by enzymatic deglycation*, Nature Communications (luglio 2026)  
DOI: [10.1038/s41467-026-75141-2](https://doi.org/10.1038/s41467-026-75141-2)  
**Collaborazione:** Revel Pharmaceuticals + **Calico** (Alphabet) + University of Colorado Anschutz

---

## In una frase

È stato costruito un enzima (CMLase) che **rimuove** una scoria molecolare dell’invecchiamento (CML) dalle proteine, ripristinando la lisina originale — un danno finora considerato irreversibile.

---

## Contesto: cosa sono AGE e CML

Con l’età, zuccheri e carbonili reattivi si legano alle proteine a lunga vita (collagene, elastina, cristallino) formando **AGE** (*advanced glycation end products*).

Tra questi, la **Nε-carbossimetil-lisina (CML)** è particolarmente abbondante. Non è solo “ruggine strutturale”:

- altera carica e struttura delle proteine;
- attiva il recettore **RAGE**, alimentando infiammazione cronica e stress ossidativo.

Il corpo sa smaltire i *precursori* (es. sistema gliossalasi), ma **non** sa togliere la CML già attaccata alle proteine. Farmaci come aminoguanidina/alagebrium miravano soprattutto a *prevenire* nuove AGE, non a riparare quelle accumulate in decenni.

---

## Cosa hanno fatto

1. **Screening computazionale** di ~45.000 strutture di glicina/aminoacido ossidasi.
2. Trovato un punto di partenza: glicina ossidasi di *Calidithermus roseus* (**CrGO**), con attività iniziale (debole) su CML peptidica grazie a una delezione dell’elica α9 che apre il sito attivo.
3. **Evoluzione diretta** in 5 round su **>500 milioni** di varianti, con selezione genetica in *E. coli* auxotrofo per la lisina (solo le varianti che riconvertono CML → lisina permettono la crescita).
4. Variante finale: **CrGO-897 = CMLase** (15 sostituzioni + delezione di 2 aa rispetto a CrGO).

**Meccanismo:** CMLase ossida l’azoto ε della CML → restituisce **lisina** + sottoprodotti **acido gliossilico** e **H₂O₂**.

---

## Risultati chiave

| Contesto | Riduzione CML |
|----------|----------------|
| Proteine modello (caseina, Hb, collagene, BSA, estratto retinico) | ~52–97% (ELISA) |
| Cristallino umano (donatore 64 anni) | 45% (LC-MS/MS) / 78% (ELISA) |
| Aorta umana (donatore 75 anni), sezioni ex vivo | **>70%** |
| Pelle umana anziana, sezioni ex vivo | **>55%** (livelli sotto quelli tipici di pelle ~31 anni) |

Su BSA, la proteomica ha mappato 33 siti CML: la maggior parte riparati; alcuni siti “resistenti” restano (accessibilità/contesto locale).

L’enzima è selettivo: non ossida CMA (carbossimetil-arginina) né aminoacidi canonici fuori target.

---

## Limiti (espliciti nello studio)

- Solo **ex vivo** (sezioni FFPE / proteine omogeneizzate): niente animali vivi né pazienti.
- Non è dimostrato che la riparazione chimica ripristini elasticità tissutale o spegna RAGE *in vivo*.
- Penetrazione in ECM densa e intatta: da verificare.
- Origine batterica → rischio immunogenicità se dosi ripetute.
- CML è **una** AGE; non tocca cross-link più difficili come il **glucosepano** (prossimo bersaglio dichiarato da Revel).

---

## Perché conta

Per la prima volta si mostra che un danno proteico “permanente” dell’invecchiamento può essere **riparato enzimaticamente**, non solo prevenuto.  
La piattaforma (screening + evoluzione diretta) è pensata come base per altri enzimi “taglia-scorie” su AGE diverse.

**Orizzonte clinico:** ancora lontano (test in vivo, sicurezza, regolatorio). I primi usi plausibili, se arriveranno, riguardano più complicanze AGE-correlate (es. diabete, irrigidimento vascolare) che un generico “anti-età”.

---

## Riferimenti utili

- Paper: https://www.nature.com/articles/s41467-026-75141-2  
- Proteomics deposit: PRIDE `PXD070124`  
- Coverage IT (Futuro Prossimo, 14 lug 2026): https://www.futuroprossimo.it/2026/07/un-enzima-cancella-le-scorie-che-accumuliamo-invecchiando/
