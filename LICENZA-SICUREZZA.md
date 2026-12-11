# Licenza: messa in sicurezza

Obiettivo: il codice seriale non deve viaggiare in chiaro nell'URL e non deve restare salvato in chiaro sul telefono.

## Già fatto nell'app

- La verifica prova prima una richiesta `POST` con i dati nel corpo della richiesta, non nell'URL.
- Il codice non viene più salvato nel telefono: restano solo nome, dispositivo e conferma di attivazione.
- Le licenze già attivate con il vecchio formato vengono ripulite automaticamente dal codice in chiaro.
- Il campo del codice è mascherato a schermo.

Finché Google Apps Script non ha la funzione `doPost`, l'app usa temporaneamente il vecchio metodo GET come riserva, così le attivazioni non si bloccano.

## Da fare una volta su Google

1. Apri il foglio Google con i codici seriali e controlla la condivisione: deve essere visibile solo a te, non a “chiunque abbia il link”.
2. Apri Apps Script collegato alla verifica licenze.
3. Aggiungi la funzione `doPost` qui sotto, sostituendo `INSERISCI_ID_FOGLIO` con l'ID del foglio (la parte lunga nell'indirizzo del foglio tra `/d/` e `/edit`).
4. Pubblica una nuova versione dell'app web: esegui come te stessa, accesso “Chiunque” per la sola pagina di verifica. Il foglio resta privato.
5. Prova un'attivazione: se funziona, rimuovi la vecchia funzione `doGet` o falla rispondere sempre con errore, così il codice non passa più dall'URL.

## Struttura consigliata del foglio

Intestazioni in prima riga:

`Nome | Codice | Dispositivo | Stato | Data attivazione`

- `Codice`: seriale univoco, per esempio `MSP-XXXX-XXXX-XXXX`.
- `Dispositivo`: vuoto finché il codice non viene attivato; poi contiene l'identificativo del telefono.
- `Stato`: `attivo`, `revocato` o `usato`.

## Codice Apps Script da aggiungere

```javascript
const SHEET_ID = 'INSERISCI_ID_FOGLIO';
const SHEET_NAME = 'Licenze';

function doPost(e) {
  try {
    const data = JSON.parse(e.postData.contents || '{}');
    return json_(verifyLicense_(data.name, data.code, data.dev));
  } catch (err) {
    return json_({ ok: false, reason: 'dati' });
  }
}

function verifyLicense_(name, code, dev) {
  name = String(name || '').trim().toLowerCase();
  code = String(code || '').trim().toUpperCase();
  dev = String(dev || '').trim();
  if (!name || !code || !dev) return { ok: false, reason: 'dati' };

  const sheet = SpreadsheetApp.openById(SHEET_ID).getSheetByName(SHEET_NAME);
  const rows = sheet.getDataRange().getValues();

  for (let r = 1; r < rows.length; r++) {
    const rowName = String(rows[r][0] || '').trim().toLowerCase();
    const rowCode = String(rows[r][1] || '').trim().toUpperCase();
    const rowDev = String(rows[r][2] || '').trim();
    const rowState = String(rows[r][3] || '').trim().toLowerCase();

    if (rowCode !== code) continue;
    if (rowState === 'revocato') return { ok: false, reason: 'revocata' };
    if (rowName !== name) return { ok: false, reason: 'nome' };
    if (rowDev && rowDev !== dev) return { ok: false, reason: 'dispositivo' };

    if (!rowDev) {
      sheet.getRange(r + 1, 3).setValue(dev);
      sheet.getRange(r + 1, 4).setValue('usato');
      sheet.getRange(r + 1, 5).setValue(new Date());
    }
    return { ok: true };
  }
  return { ok: false, reason: 'dati' };
}

function json_(obj) {
  return ContentService
    .createTextOutput(JSON.stringify(obj))
    .setMimeType(ContentService.MimeType.JSON);
}
```

Nota: la pagina di verifica Apps Script deve restare raggiungibile dall'app, ma il foglio con i seriali non deve essere condiviso pubblicamente.
