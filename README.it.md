<img src="OneLine.png" width="96" alt="Logo di OneLine">

# OneLine

[English](README.md) · **Italiano**

Tanti strumenti per il PC in un solo programma gratuito per Windows: scheda video, rete, pulizia, diario dei cambiamenti, overlay nei giochi, isola sul desktop, aggiornamento dei programmi, salute dei dischi e invio di file ai dispositivi vicini. I moduli che non ti servono si spengono.

**[Scarica l'ultima versione](https://github.com/ShinjixDev/OneLine/releases/latest)** · Windows 10 (1809 o successivo) o Windows 11 a 64 bit · Italiano e inglese

![La Home di OneLine con temperature, memoria, spazio libero, ping e una scheda per ogni modulo](images/it/home.png)

| VoltLine: scheda video | NetLine: rete |
|:---:|:---:|
| <img src="images/it/voltline.png" width="410" alt="VoltLine con i profili, la curva di tensione e quella delle ventole"> | <img src="images/it/netline.png" width="410" alt="NetLine con il grafico del ping e i dati della connessione"> |
| **CleanLine: pulizia** | **TimeLine: cosa è cambiato** |
| <img src="images/it/cleanline.png" width="410" alt="CleanLine con lo spazio trovato in ogni categoria"> | <img src="images/it/timeline.png" width="410" alt="TimeLine indica un driver come causa di un calo di FPS"> |
| **OverLine: overlay nei giochi** | **DynamicLine: isola sul desktop** |
| <img src="images/it/overline.png" width="410" alt="OverLine con l'anteprima dell'overlay e le sue opzioni"> | <img src="images/it/dynamicline.png" width="410" alt="L'isola in tre forme: piccola, con un avviso e aperta con la musica"> |
| **WinGetLine: aggiornamenti** | **DiskLine: salute dei dischi** |
| <img src="images/it/wingetline.png" width="410" alt="WinGetLine con l'elenco dei programmi da aggiornare"> | <img src="images/it/diskline.png" width="410" alt="DiskLine con temperatura, vita rimanente e dati scritti di un disco"> |
| **SendLine: invio di file** | **Inviare dall'isola** |
| <img src="images/it/sendline.png" width="410" alt="SendLine con due file da inviare, i dispositivi preferiti e gli ultimi trasferimenti"> | <img src="images/it/isola-file.png" width="410" alt="L'isola: lascia qui i file, accetta una richiesta, scegli a chi inviare"> |

<sub>Le schermate usano dati di esempio. Cliccane una per ingrandirla.</sub>

- [Cosa sa fare](#cosa-sa-fare)
- [Installare](#installare)
- [Primi passi](#primi-passi)
- [Privacy](#privacy)
- [Aggiornamenti e sicurezza](#aggiornamenti-e-sicurezza)
- [Limiti noti](#limiti-noti)
- [Domande frequenti](#domande-frequenti)
- [Licenza e componenti di terze parti](#licenza-e-componenti-di-terze-parti)

## Cosa sa fare

### VoltLine: scheda video (solo NVIDIA)
- Mostra temperatura, frequenze, tensione, consumo, memoria e velocità delle ventole.
- Crea profili con limite di potenza, frequenza massima, offset di frequenza e memoria, limite FPS e curva delle ventole.
- Cambia profilo quando parte un gioco scelto da te, poi torna a quello di prima.
- Importa i profili di GPU Tweak III.

### NetLine: rete
- Controlla ping, jitter, pacchetti persi e traffico di ogni programma.
- Mostra il ping verso il server del gioco, segnalando quando è una stima.
- Include un test di velocità per linee fino a 5 Gb/s e il cambio dei DNS (Cloudflare, Google, Quad9).
- La **Modalità Gaming** blocca per un po' gli aggiornamenti in background con regole del firewall di Windows, solo mentre giochi.

### CleanLine: pulizia e disinstallazione
- Toglie file temporanei, resti degli aggiornamenti, crash dump e cache di shader e launcher, con l'anteprima dei file.
- Ha i profili Veloce, Completa e Gioco, e una pulizia programmata facoltativa.
- Disinstalla i programmi e poi mostra cosa hanno lasciato. Scegli tu cosa togliere.
- Gestisce i programmi che partono con Windows.

### TimeLine: cosa è cambiato nel PC
- Tiene un diario locale di programmi installati, aggiornati e tolti, driver, aggiornamenti di Windows, avvio automatico, blocchi e schermate blu.
- Registra FPS, temperatura della scheda video e scatti di ogni partita a schermo intero di almeno 5 minuti.
- Quando chiudi il gioco mostra un breve riepilogo sull'isola: durata, FPS, temperatura e scatti.
- Ti avvisa quando un gioco perde FPS e indica il cambiamento che può spiegarlo. Gli scatti vengono solo contati.

### OverLine: overlay nei giochi
- Mostra FPS, frametime, ping, CPU, RAM, VRAM e carico, temperatura, frequenza e consumo della scheda video.
- Legge le schede NVIDIA e AMD e, se vuoi, la temperatura del processore.
- Compare da solo nei giochi a schermo intero, oppure con **Alt+Shift+O**.
- Non modifica i file né la memoria del gioco.

### DynamicLine: isola sul desktop
- Mostra i comandi della musica, il volume, un mixer per ogni programma, un timer, la batteria e gli avvisi degli altri moduli.
- Ci puoi trascinare sopra i file per inviarli con SendLine, e accettare o rifiutare quelli in arrivo.
- Si nasconde quando un gioco o un video è a schermo intero.

### WinGetLine: aggiornamento dei programmi
- Trova e installa gli aggiornamenti con winget, il gestore di pacchetti di Windows.
- Aggiorna un programma o tutti, salta una versione o ignora un programma.
- Gli aggiornamenti automatici sono facoltativi e spenti all'inizio: uno alla volta, mai mentre giochi o con la finestra del programma aperta.

### DiskLine: salute dei dischi
- Mostra temperatura, vita rimanente, dati scritti, ore di accensione ed errori di SSD e hard disk.
- Avvisa solo per un problema vero: temperatura troppo alta, SSD consumato o errori nuovi.
- Legge e basta: non scrive sui dischi, non fa test e non cambia le loro impostazioni.

### SendLine: invio di file
- Invia e riceve file, cartelle e testi con i telefoni Android che hanno [SendLine Mobile](https://github.com/ShinjixDev/SendLine-Mobile), la nostra app gratuita, e con i telefoni e i computer che hanno [LocalSend](https://localsend.org), un'app gratuita di altri autori. Su questo PC LocalSend non serve.
- Segna i dispositivi preferiti con una stella e ne controlla l'identità, non solo il nome.
- **Solo preferiti** ignora tutti gli altri dispositivi della rete e non si fa trovare da loro.
- Mostra un codice QR per scaricare SendLine Mobile e un altro per abbinare il telefono.
- Se SendLine Mobile è chiusa, l'invio resta in attesa e parte quando la apri.
- Funziona nella rete di casa, senza account e senza cloud.
- Per inviare, trascina i file sull'isola o nella pagina di SendLine e scegli il dispositivo.
- Niente viene salvato finché non accetti, e i file che hai già non vengono mai sovrascritti.

### Il resto
- Manuale d'uso incluso, in italiano e in inglese. Il **?** in ogni modulo lo apre al capitolo giusto.
- Temi chiaro, scuro e OLED.
- I moduli si mettono nell'ordine che preferisci, nella colonna e nella Home.
- Backup di impostazioni e profili in un solo file, a mano o da solo una volta a settimana in una cartella scelta da te.
- I moduli spenti non consumano nulla.

## Installare

1. Apri l'[ultima versione](https://github.com/ShinjixDev/OneLine/releases/latest) e scarica `OneLine-Setup-<versione>.exe`.
2. Aprilo. Il setup non ha una firma digitale per Windows, quindi SmartScreen può mostrare un avviso: scegli **Ulteriori informazioni**, poi **Esegui comunque**.
3. Al primo avvio scegli quali moduli usare. Puoi cambiare idea dalle Impostazioni generali.

`OneLine-update.json` serve agli aggiornamenti automatici: non occorre scaricarlo. Lo SHA-256 di ogni file è nelle note della sua versione.

### Versione portable

Preferisci una chiavetta, o non vuoi installare niente? Dalla stessa pagina scarica `OneLine-Portable-<versione>.zip`, estrai tutto lo zip e apri `OneLine.exe`.

- I tuoi dati restano nella cartella `Dati`, accanto al programma, separati per ogni PC: un overclock fatto su un PC non viene mai applicato a un altro.
- La X la chiude del tutto. Se un modulo sta ancora lavorando, prima te lo chiede.
- Non parte con Windows, non fa la pulizia programmata e non installa PawnIO.
- Ti avvisa delle nuove versioni, ma si aggiorna a mano: sostituisci i file e tieni la cartella `Dati`.
- Se sullo stesso PC hai la OneLine installata, chiudila prima. Tieni la portable in una cartella che puoi cambiare solo tu, perché gira da amministratore.

OneLine parte sempre come amministratore: gli serve per regolare la scheda video, leggere gli FPS e cambiare i DNS. Per toglierlo usa **Impostazioni > App** di Windows.

## Primi passi

| Per | Fai così |
|---|---|
| Aprire il manuale | Impostazioni generali > Manuale, oppure **?** in alto in ogni modulo |
| Accendere o spegnere i moduli | Impostazioni generali > Moduli |
| Cambiare l'ordine dei moduli | Impostazioni generali > Moduli > Riordina |
| Salvare le impostazioni ogni settimana | Impostazioni generali > Backup > Seleziona una cartella |
| Avviare OneLine con Windows | Impostazioni generali > Avvio |
| Creare un profilo per la scheda video | VoltLine > Nuovo profilo, poi Applica |
| Cambiare profilo con un gioco | VoltLine > ⚙ > Giochi |
| Vedere il ping del gioco | NetLine > Gioco, con il gioco aperto |
| Liberare spazio | CleanLine > Analizza, controlla l'elenco, poi Pulisci |
| Disinstallare un programma e i suoi resti | CleanLine > Programmi |
| Mostrare o nascondere l'overlay | Alt+Shift+O |
| Vedere la temperatura del processore | Impostazioni generali > Sensori > Temperatura del processore |
| Abbinare un telefono Android | SendLine > Abbina telefono, poi inquadra il codice con SendLine Mobile |
| Inviare file al telefono | Trascina i file sull'isola e scegli il telefono, poi apri SendLine Mobile. Con LocalSend, aprilo prima |
| Ricevere file | Tieni acceso SendLine, invia dall'altro dispositivo, poi Accetta |
| Aggiornare tutti i programmi | WinGetLine > Aggiorna tutti |

## Privacy

- Nessun dato viene inviato all'autore. Non ci sono account né pubblicità.
- Il diario di TimeLine, le partite e le impostazioni restano sul tuo PC.
- **NetLine** contatta Cloudflare e Google per il ping, Cloudflare per il test di velocità, ipinfo.io per sapere dove si trova il server del gioco e, quando confronti i DNS, Quad9.
- **WinGetLine** usa le fonti online di winget.
- **SendLine** passa i file direttamente da un dispositivo all'altro, cifrati, senza passare da Internet. Mentre è acceso, i dispositivi della tua rete vedono il nome del PC; puoi cambiarlo, oppure accendere "Solo preferiti" per non farti trovare.
- **OneLine** cerca aggiornamenti su GitHub una volta al giorno. Si può spegnere.
- **PawnIO** viene scaricato da GitHub solo se accendi la temperatura del processore.

## Aggiornamenti e sicurezza

OneLine cerca una nuova versione una volta al giorno, mai durante un gioco, e non installa niente senza un tuo clic. Prima di installare controlla che l'aggiornamento sia firmato dall'autore e che il file corrisponda. La versione portable apre soltanto la pagina da cui scaricarla.

- **Scheda video:** i profili nuovi restano in prova per 10 minuti. Dopo un blocco la scheda torna alle impostazioni di fabbrica, e sopra 85 °C le ventole vanno al 100%. Se il driver video si riavvia, il profilo già provato viene riapplicato; al secondo riavvio entro 30 minuti si torna alle impostazioni di fabbrica.
- **Pulizia:** lavora solo nelle cartelle elencate e salta i file in uso. I file puliti vengono eliminati in modo definitivo.
- **Resti dei programmi:** i file vanno nel Cestino e delle chiavi di registro si salva prima una copia.
- **File ricevuti:** vengono salvati nella cartella scelta da te, segnati come scaricati da Internet e mai aperti da soli.
- **Firewall:** le regole della Modalità Gaming vengono tolte quando smetti di giocare o chiudi OneLine. Quella di SendLine viene tolta quando lo spegni o chiudi OneLine.

## Limiti noti

- **VoltLine:** supporto completo sulle schede desktop RTX e GTX 16, parziale su quelle più vecchie e sui portatili. Non usarlo insieme a MSI Afterburner o GPU Tweak. Impostazioni instabili possono bloccare i giochi o il PC.
- **Schede AMD:** sola lettura, ed è una funzione nuova. Finora è stata provata su una RX 6900 XT; altri modelli potrebbero non mostrare tutto.
- **FPS:** solo DirectX 9–12, non Vulkan o OpenGL.
- **Temperatura del processore:** provata su un Intel Core i5-14400F. Il supporto per AMD Ryzen non è ancora stato provato.
- **Salute dei dischi:** alcuni dischi e adattatori USB non danno tutti i dati. Un disco può rompersi senza preavviso: tieni sempre un backup.
- **SendLine:** i due dispositivi devono essere sulla stessa rete, e le reti per ospiti spesso lo bloccano. Mentre lo usi chiudi LocalSend su questo PC. I dispositivi che chiedono un PIN non sono supportati. SendLine Mobile è solo per Android e riceve mentre è aperta; gli invii in attesa si perdono se chiudi OneLine.
- **Test di velocità:** consuma dati veri, circa 400 MB a 300 Mb/s, 2 GB a 1 Gb/s e 5 GB a 5 Gb/s.

## Domande frequenti

**Perché Windows mostra un avviso quando apro il setup?**
Il setup non ha un certificato digitale a pagamento, quindi SmartScreen non lo riconosce. Puoi confrontare il suo SHA-256 con quello scritto nelle note della versione.

**L'overlay va bene con gli anti-cheat?**
OverLine non tocca i file né la memoria del gioco: legge gli FPS da Windows. Nessun programma può però garantire per tutti gli anti-cheat.

**Cos'è PawnIO?**
Un [driver](https://pawnio.eu) gratuito di un altro autore che permette di leggere i sensori del processore. Windows non dà quella temperatura ai programmi. All'inizio è spento e OneLine lo usa solo per leggere. Se spegni l'interruttore, o disinstalli OneLine, viene tolto, a meno che non fosse già nel PC. Se giochi su FACEIT non accenderlo: il suo anti-cheat potrebbe bloccarlo.

**Qualcosa non funziona, cosa faccio?**
[Segnalalo](https://github.com/ShinjixDev/OneLine/issues) indicando la versione di OneLine, quella di Windows e la scheda video. Nelle Impostazioni generali, **Apri la cartella dei dati** ti porta a `errori.log`, se c'è: aiuta a trovare la causa. Leggilo prima di condividerlo, perché può contenere nomi di cartelle del tuo PC.

**Dov'è il codice sorgente?**
OneLine non è open source: qui ci sono solo il setup e la versione portable.

## Licenza e componenti di terze parti

OneLine si può usare e condividere gratis, senza modificarlo. Non è permesso venderlo, modificarlo o pubblicarlo con un altro nome. Leggi la [licenza completa](LICENSE.txt).

Contiene [.NET](https://github.com/dotnet/runtime) e [TraceEvent](https://github.com/microsoft/perfview) (MIT) e due [moduli di PawnIO](https://github.com/namazso/PawnIO.Modules) ([LGPL 2.1 o successiva](Licenza%20LGPL-2.1.txt)). I dettagli sono nell'[elenco dei componenti](Componenti%20di%20terze%20parti.txt).

OneLine è un progetto indipendente, non collegato a NVIDIA, AMD, Intel, Microsoft, LocalSend o alle altre aziende citate. I marchi appartengono ai rispettivi proprietari.

Copyright © 2026 Alessandro Cavallari
