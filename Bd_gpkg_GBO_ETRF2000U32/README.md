# Azione QGIS – RVE_CTRN da GitHub

Azione Python per QGIS che carica gli elementi della **CTRN del Veneto** (cartella
`Bd_gpkg_GBO_ETRF2000U32` di questo repository) cliccando sul quadro di unione.
I layer arrivano già vestiti con la legenda a colori (`_CO`) o in bianco/nero (`_BN`).

Progetto QGis: [`GitHub_CTRN_ETRF2000U32.zip`](GitHub_CTRN_ETRF2000U32.zip)

Azione già precaricata nei layer: `ctr_10000_2019` e `CTR_5000_10000_DB` con il pulsante 'Esegui azione su elemento' - 'Run feature action'

## Come funziona

Al clic su un riquadro del quadro di unione l'azione legge i campi `FOGLIO`,
`ELEMENTO` e `SEZIONE` e carica, nell'ordine:

1. l'elemento cliccato (es. `016142o`)
2. se non esiste, la sua sezione 1:10.000 (es. `016140o`)
3. se si è cliccata una sezione che non ha un file proprio, i suoi 4 elementi
   (`…1o`, `…2o`, `…3o`, `…4o`), quelli disponibili

Ogni elemento è composto da tre file nella cartella del foglio IGM:

```
Bd_gpkg_GBO_ETRF2000U32/016/016090o.gpkg
Bd_gpkg_GBO_ETRF2000U32/016/016090o_CO.qlr
Bd_gpkg_GBO_ETRF2000U32/016/016090o_BN.qlr
```

Se un elemento è già presente nel progetto, non viene caricato una seconda volta.

## Installazione

1. Carica in QGIS il quadro di unione `Bd_gpkg_GBO_ETRF2000U32/Inquadramento_ETRF2000U32.gpkg`
   (layer `ctr_5000_2019`, `ctr_10000_2019` o `CTR_5000_10000_DB`).
2. Proprietà del layer → **Azioni** → nuova azione:
   - Tipo: **Python**
   - Ambito: **Feature** e **Canvas**
   - Testo dell'azione: incolla il contenuto di `azione_ctrn_github.py`
3. Esegui l'azione una prima volta su un riquadro qualsiasi (vedi sotto).

## Primo avvio e variabili di progetto

Al primo clic l'azione crea le variabili di progetto che mancano, mostra un
avviso con l'elenco e **si ferma**. Controlla i valori in
*Progetto → Proprietà → Variabili*, **salva il progetto** e ripeti il clic.

| Variabile | Predefinito | Significato |
|---|---|---|
| `RVE_CTRN_CACHE` | `RVE_CTRN_cache` | Cartella locale dove salvare i file |
| `RVE_CTRN_STILE` | `CO` | `CO` = colore, `BN` = bianco/nero |
| `RVE_CTRN_Group` | `RVE_CTRN` | Gruppo del pannello layer dove caricare (creato se manca) |
| `RVE_CTRN_AGGIORNA` | `0` | Modalità di lettura (vedi sotto) |

### `RVE_CTRN_CACHE`

- **Percorso completo** (es. `D:\test_CTRN`): la cartella deve già esistere.
  Se non c'è, l'azione mostra un avviso e si ferma senza scaricare nulla.
- **Solo un nome** (es. `RVE_CTRN_cache`): la cartella viene creata nel profilo
  utente di QGIS, di solito
  `C:\Users\<utente>\AppData\Roaming\QGIS\QGIS3\profiles\default\RVE_CTRN_cache`

Dentro la cartella i file sono organizzati per foglio IGM (`016\`, `017\`, …).

### `RVE_CTRN_AGGIORNA`

| Valore | Comportamento |
|---|---|
| `0` | Usa la cartella locale. Se manca anche uno solo dei tre file (gpkg, `_CO.qlr`, `_BN.qlr`), li scarica tutti da GitHub. Dopo il primo download funziona anche senza internet. |
| `1` | Riscarica sempre i tre file da GitHub e sovrascrive la copia locale. Se l'elemento è già caricato nel progetto il gpkg è bloccato da Windows: l'azione avvisa e non lo sovrascrive. |
| `2` | Sola lettura da GitHub: il QLR viene letto in memoria e i layer puntano al gpkg online (`/vsicurl/`). Non salva nulla su disco e non usa `RVE_CTRN_CACHE`. |

Con la modalità `2` un progetto salvato resta collegato a GitHub: per riaprire
quei layer serve internet. Per lavorare senza rete usa la modalità `0`.

Con qualsiasi modalità si possono cambiare `RVE_CTRN_STILE` e caricare la
versione a colori o in bianco/nero dello stesso elemento: con la modalità `0`
non serve riscaricare, perché i due QLR sono già nella cartella locale.

## Controlli

L'azione si ferma con un avviso se:

- mancano variabili (primo avvio);
- `RVE_CTRN_STILE` non è `CO` o `BN`;
- `RVE_CTRN_AGGIORNA` non è `0`, `1` o `2`;
- `RVE_CTRN_CACHE` è un percorso completo che non esiste;
- il riquadro cliccato non ha file nel repository.

## Note tecniche

- I download usano le impostazioni di rete di QGIS (proxy compreso).
- I file vengono scritti prima come `.part` e poi rinominati: un download
  interrotto non lascia file incompleti nella cartella locale.
- Indirizzo usato: `https://raw.githubusercontent.com/bettellam/CTRN_VENETO/main/Bd_gpkg_GBO_ETRF2000U32`
  (scritto nello script, costante `GITHUB_URL`).
- Sistema di riferimento dei dati: RDN2008 (ETRF2000) / UTM 32N, EPSG:6707.
