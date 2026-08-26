# DXFTagExtractor Demo

> **Prodotto in sviluppo:** la versione Full 1.8.0 è attualmente una **RC1**, non una release
> stabile, e non viene distribuita pubblicamente. Questo repository contiene esclusivamente la
> Preview della Demo proprietaria e il relativo materiale di valutazione.

DXFTagExtractor è un'utility desktop Windows che legge i blocchi `INSERT` dotati di attributi da
uno o più file DXF, ordina i valori, segnala i duplicati ed esporta il risultato in Excel.

![Flusso della Demo DXFTagExtractor](images/demo-workflow.svg)

## Limite della Demo

La Demo mantiene il flusso operativo della Full RC1 ma mostra ed esporta al massimo **25 righe
complessive di tag/attributi per operazione**. Il limite è cumulativo anche selezionando più file.

La Full RC1 non è inclusa e il suo sorgente rimane privato. Il repository pubblico non contiene il
codice applicativo della Demo o della Full.

## Download

Scaricare la prerelease
[`v1.8.0-demo.1`](https://github.com/DDF-Technology/DXFTagExtractor-Preview/releases/tag/v1.8.0-demo.1)
e il pacchetto `DXFTagExtractor-Demo-1.8.0-demo.1-windows-unsigned.zip`.

Il programma è portable e non firmato digitalmente: Windows può mostrare un avviso SmartScreen.
Verificare il checksum prima dell'esecuzione:

```powershell
Get-FileHash -Algorithm SHA256 .\DXFTagExtractor-Demo-1.8.0-demo.1-windows-unsigned.zip
```

SHA-256 atteso:
`0238f6004cc7de55dbc342e5b4352105983c9d6410ef07683751aa3909d23ec9`.

## Prova rapida

1. estrarre completamente il pacchetto;
2. avviare `DXFTagExtractor-Demo-1.8.0-demo.1.exe`;
3. selezionare `DXFTagExtractor-demo-sample-30-tags.dxf` come input;
4. scegliere un file `.xlsx` di destinazione;
5. premere **Anteprima** e poi **Salva**.

Il campione contiene 30 elementi: la Demo deve mostrarne ed esportarne esattamente 25, rendendo
immediatamente verificabile il limite dichiarato.

## Formati e responsabilità

- supporta file DXF, non DWG nativi;
- l'export è un workbook Excel `.xlsx`;
- i risultati devono essere verificati prima dell'uso tecnico o produttivo;
- la Demo è fornita senza assistenza durante questa fase di sviluppo.

## Proprietà e licenze

Copyright © 2026 **Fabio De Deo** — [DDF.Technology](https://www.ddf.technology/). Tutti i diritti
riservati.

DXFTagExtractor è software proprietario. Il download concede esclusivamente un diritto personale
di valutazione e non autorizza modifica, decompilazione, redistribuzione, uso commerciale o
aggiramento del limite. Consultare [LICENSE.md](LICENSE.md), [PRIVACY.md](PRIVACY.md) e
[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
