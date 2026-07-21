# Classificazione Razze di Gatti — Premio G.F. Marilli (Sorint)

Progetto di Machine Learning per prevedere la razza di un gatto a partire da alcune sue caratteristiche (peso, età, colore del pelo, livello di attività, ecc.).

##  Cosa fa il progetto

A partire da un dataset con informazioni su circa 950 gatti, il modello impara a riconoscere 5 razze:

- Siamese
- Maine Coon
- Bengala
- Persiano
- British Shorthair

Il risultato finale è un file `predictions.csv` con le razze previste per un nuovo gruppo di gatti (il test set).

##  Struttura del repository

```
├── progetto_gatti.ipynb    → notebook con tutto il codice ed i risultati
├── predictions.csv         → previsioni finali sul test set
├── grafici/                → immagini generate durante l'analisi
└── README.md
```

##  Il dataset era "sporco"

Il file di partenza conteneva diversi errori ed è stato necessario pulirlo prima di allenare il modello:

- una razza finta, "Alien", che non esiste davvero (rimossa)
- alcune righe con i valori scambiati di colonna (rimosse)
- pesi scritti senza il punto decimale (es. `646` invece di `6.46`, corretto)
- età impossibili per un gatto, come 52 anni (corrette)
- scritte incoerenti tra maiuscole/minuscole e trattini (uniformate)

Tutti i dettagli di questa pulizia sono spiegati nel notebook.

##  Il modello

È stata usata una **rete neurale** (TensorFlow/Keras). La scelta è dovuta sia a motivi tecnici (il tipo di dati si presta bene a questo approccio) sia al fatto che questo strumento era già stato usato con buoni risultati per un altro progetto, **EcoSortAI**, sviluppato durante un hackathon.

Gli iperparametri del modello (numero di layer, neuroni, dropout, learning rate) sono stati ottimizzati automaticamente con **Keras Tuner**.

##  Risultati

Il modello raggiunge sul validation set:

- **Accuracy**: ~99%
- **F1-score**: ~99%

Il grafico della matrice di confusione (dentro `grafici/`) mostra che il modello sbaglia pochissimo, quasi mai tra razze diverse.

## Come eseguire il progetto

Il progetto è pensato per girare su **Google Colab**:

1. Apri il notebook `progetto_gatti.ipynb` su [Google Colab](https://colab.research.google.com)
2. Carica i file `cats_dataset.csv` e `test_set.csv` quando richiesto
3. Esegui tutte le celle in ordine (`Runtime > Esegui tutto`)
4. Il file `predictions.csv` verrà generato automaticamente e potrai scaricarlo

##  Librerie usate

- pandas, numpy → gestione dati
- matplotlib, seaborn → grafici
- scikit-learn → preprocessing (encoding, scaling) e metriche
- TensorFlow / Keras → modello di rete neurale
- Keras Tuner → ottimizzazione degli iperparametri

---


