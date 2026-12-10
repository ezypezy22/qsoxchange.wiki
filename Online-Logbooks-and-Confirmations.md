# Online logbooks and confirmations

QSOXchange works with **QRZ.com**, **Club Log** and **LoTW**. Set each up under **Settings › Integrations**. Contacts are matched by
call, band, mode (Phone, CW or Data) and time; a confirmation never adds a contact to your log.

## QRZ.com

- **Lookups**: your QRZ.com login fills in a station's name, location and grid as you type, on the Look up card, and with **Look up
  on QRZ** in the edit window. A free account gives only name and country; the grid and city need an XML subscription.
- **QRZ Logbook**: with its API key, **Upload new contacts** sends the contacts not yet there (each gets a **Q**), and contacts can
  be sent as they're logged. **Fetch from QRZ** reads the whole logbook, marking what's there and what's confirmed.

## Club Log

On clublog.org, under **Settings › API**, create a token (it starts `cl_`) and paste it in. **Test token** checks it.

- Each contact can be sent as it's logged.
- **Upload new contacts** sends the contacts without a **C**. **Re-send all** sends everything (after a second click); Club Log only
  skips a contact whose time matches to the second.
- **Fetch from Club Log** marks every contact Club Log holds (**C**), the ones it says are on LoTW (**L**), and LoTW confirmations.

Club Log allows 500 requests a day. A big log takes a few dozen; a fetch stops when 50 are left so contacts can still be sent.

## LoTW

You need **TQSL** installed, with your certificate and a **Station Location**.

- **Upload**: contacts not yet sent are signed by TQSL and uploaded (LoTW skips ones it has), and marked sent. They can also be
  uploaded as they're logged (TQSL runs in the background, so its certificate mustn't need a password).
- **Fetch confirmations** asks only for confirmations since the last fetch; **Fetch all** asks for every one again. A first fetch
  for a large log can take LoTW several minutes to prepare.

## Fetching confirmations

**Fetch confirmations**, beside the log's dates, fetches from LoTW, Club Log and the QRZ Logbook one after another. A line for each
shows what it's doing and what it found; any that isn't set up is skipped.

QSOXchange also **fetches by itself**: soon after a general log opens (if it hasn't been fetched in the last half hour) and every
six hours while it's open. Turn that off in **Settings › Confirmations**.

You can also read confirmations from an ADIF file, such as LoTW's `lotwreport.adi`, in **Settings › Confirmations**.

## Uploading from the log

Right-click a contact, or a selection, for **Upload to QRZ Logbook**, **Upload to Club Log** and **Upload to LoTW**. These send the
chosen contacts even if they're already marked sent. A note beside the search box shows progress.

## The badges

| Badge | Outlined | Filled blue |
| --- | --- | --- |
| **L** | uploaded to LoTW | confirmed by LoTW |
| **C** | sent to Club Log | confirmed by QSL card or LoTW |
| **Q** | in your QRZ Logbook | confirmed on QRZ |

ADIF exports carry the upload status (`CLUBLOG_QSO_UPLOAD_STATUS`, `QRZCOM_QSO_UPLOAD_STATUS` and the LoTW fields).
