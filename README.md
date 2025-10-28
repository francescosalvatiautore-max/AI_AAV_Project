# 🧬 AI_AAV_Project  
**Pipeline AI per la progettazione e l’analisi di vettori AAV**

---

## 📘 Descrizione  
Questo progetto combina **biologia molecolare** e **intelligenza artificiale** per ottimizzare la progettazione di vettori **Adeno-Associated Virus (AAV)**, utilizzati in terapia genica.  
Integra strumenti computazionali per:

- la **predizione strutturale** delle proteine capsidiche (AlphaFold2 / ColabFold)  
- la **generazione di mutazioni plausibili** tramite modelli neurali (ProteinMPNN)  
- la **valutazione di stabilità e immunogenicità** (Rosetta / FoldX / IEDB / NetMHCpan)  
- l’**analisi di promoter e cassette geniche** con reti neurali (Keras / TensorFlow)

L’obiettivo è creare una pipeline **AI-assisted AAV design**, capace di proporre nuove varianti capsidiche o cassette espressive più stabili, meno immunogeniche e con tropismo mirato.

---

## ⚙️ Struttura della repository  

| Cartella | Contenuto |
|-----------|------------|
| `01_Python/` | Notebook base per analisi di sequenze (Biopython, codon usage, GC%) |
| `02_Biopython/` | Script e tabelle di ottimizzazione codonale |
| `03_ColabFold/` | Predizioni strutturali con AlphaFold2 (PDB, immagini, score pLDDT) |
| `04_ProteinMPNN/` | Mutazioni generate e verifica strutturale |
| `05_IEDB/` | Analisi epitopica MHC I/II e immunogenicità |
| `06_PromoterAI/` | Reti neurali per predizione forza promotore |
| `07_Pipeline_Final/` | Notebook integrato per design completo AI-AAV |

---

## 🧠 Tecnologie utilizzate  
- **Python 3.10+**  
- **Google Colab / Jupyter Notebook**  
- **Biopython**, **Pandas**, **Matplotlib**  
- **ColabFold (AlphaFold2)**  
- **ProteinMPNN (Baker Lab)**  
- **Rosetta / FoldX**  
- **IEDB.org / NetMHCpan**  
- **Keras / TensorFlow**

---

## 🔬 Output previsto  
1. Varianti capsidiche AAV generate in silico e validate strutturalmente.  
2. Report di immunogenicità comparativa (WT vs mutanti).  
3. Mini-modello AI per la predizione della forza promotore.  
4. Pipeline finale integrata (design → predizione → valutazione).

---

## 📈 Obiettivi futuri  
- Validazione sperimentale in vitro su modelli cellulari.  
- Integrazione con sistemi di ottimizzazione evolutiva.  
- Pubblicazione open-source della pipeline AI-AAV.

---

## 👨‍🔬 Autore  
**Francesco Salvati**  
PhD Candidate – IRCCS Ospedale San Raffaele / IUSS Pavia  
📧 *francesco.salvati.autore@gmail.com*   

---

## 📜 Licenza  
Attualmente **nessuna licenza specificata** (uso personale e di ricerca).  
Per eventuali collaborazioni o licenze, contattare l’autore.

---
