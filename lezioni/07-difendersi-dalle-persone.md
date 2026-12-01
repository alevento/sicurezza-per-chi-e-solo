# Lezione 7 — Difendere le persone: le misure che funzionano

*Sicurezza informatica per chi è solo (o quasi) · Alessandro Manneschi · 1 dicembre 2026*

> Contro gli attacchi alle persone servono due cose insieme: qualche regola condivisa e qualche controllo tecnico. Una sola delle due non basta.

## Come difendersi

**Formazione + processi** (le persone) affiancati da **controlli tecnici**:

- **Cultura del dubbio:** verificare le richieste sospette su un **canale diverso**
  (richiamare il numero ufficiale, non quello nell'email).
- **MFA** (autenticazione a più fattori): anche se rubano la password, manca il secondo
  fattore.
- **Procedure per i pagamenti:** doppia approvazione, verifica IBAN → mitiga il BEC.
- **Protezioni email:** filtri antiphishing e i tre standard **SPF, DKIM, DMARC** che
  aiutano a bloccare le email con mittente falsificato.
- **Sicurezza fisica:** badge, tornelli, "una persona = un accesso" (anti-tailgating),
  non inserire USB trovate (anti-baiting).
- **Simulazioni di phishing** periodiche per allenare il personale.

> Principio: la sicurezza è **anche** un fatto umano e organizzativo, non solo tecnico.
## Il secondo fattore: da dove cominciare

Non serve metterlo ovunque il primo giorno. L'ordine che consiglio:

1. **Posta aziendale**, di tutti. È da lì che partono le truffe e il furto di identità.
2. **Account amministrativi**: dominio, firewall, hypervisor, gestionale cloud, console dell'antivirus.
3. **VPN e accessi da fuori**, compresi quelli dei fornitori.
4. **Gestionali e servizi cloud** dove girano soldi o dati personali.

Meglio un'app di autenticazione (codice a sei cifre che cambia ogni trenta secondi) che l'SMS: l'SMS si può intercettare o dirottare con una telefonata all'operatore. Se qualcuno ha solo il telefono fisso, esistono chiavette fisiche che costano poche decine di euro.

L'app però non ferma la pagina finta in mezzo della lezione 6 (AiTM): il codice lo scrivi tu, e la pagina lo gira al servizio vero. Lì servono una passkey o una chiave fisica, che rispondono solo al dominio vero. Comincerei dagli account amministrativi e da chi fa i pagamenti.

Il problema pratico più comune è l'**account condiviso**: `amministrazione@`, `info@`, `backup`. Con il secondo fattore non si condivide più. Si sceglie una persona responsabile, oppure si trasforma la casella condivisa in una cassetta a cui più persone accedono con il proprio account.

## SPF, DKIM e DMARC: cosa sono, senza giri

Sono tre righe nel DNS del tuo dominio. Dicono ai server di posta degli altri chi è autorizzato a scrivere a nome tuo.

| Record | Cosa fa | Come lo controlli |
|---|---|---|
| **SPF** | elenca i server che possono spedire per il tuo dominio | `nslookup -type=txt tuodominio.it` e cerchi la riga che inizia con `v=spf1` |
| **DKIM** | firma ogni messaggio in uscita, così si vede se è stato alterato | lo attiva chi gestisce la posta (Microsoft 365, Google, il fornitore) |
| **DMARC** | dice cosa fare delle mail che non passano gli altri due, e dove mandarti i rapporti | `nslookup -type=txt _dmarc.tuodominio.it` |

Un record DMARC di partenza è questo: `v=DMARC1; p=none; rua=mailto:dmarc@tuodominio.it`. Con `p=none` non blocchi niente, ma cominci a ricevere i rapporti: in un mese scopri chi spedisce a nome tuo (compresi il gestionale, il sito e qualche servizio che avevi dimenticato). Poi passi a `p=quarantine` e infine a `p=reject`.

Senza DMARC, chi riceve una mail con il tuo mittente può controllare SPF e DKIM, ma non sa cosa vuoi che faccia quando non tornano. Nel dubbio spesso la consegna.

## Simulazioni di phishing, senza umiliare nessuno

Funzionano se le fai così: avvisi prima che le farai (non quando), mandi una mail finta credibile, e poi mostri i risultati in aggregato, mai con i nomi. Chi clicca riceve una pagina che spiega cosa guardare, non una ramanzina. Il numero che conta non è quanti cliccano la prima volta, ma quanti segnalano.

## Gli errori che vedo più spesso

- **Secondo fattore solo per i dirigenti.** Le truffe passano dall'amministrazione e dalla segreteria.
- **SPF c'è, DMARC no.** È la situazione più comune: metà lavoro.
- **DMARC messo subito su `reject`** senza leggere i rapporti: per una settimana il gestionale non spedisce più le fatture.
- **La simulazione usata per punire.** Dopo, nessuno segnala più niente.

## Con l'AI, per questa lezione

**Uso 7 di 12 · Un modello che gira in azienda.** I rapporti DMARC arrivano come file XML, decine a settimana, illeggibili a occhio. Contengono gli indirizzi dei server che spediscono a nome tuo: dati che preferisci non mandare a un servizio esterno. È il caso giusto per un modello locale: con un programma gratuito come Ollama, un PC con una buona scheda grafica fa girare un modello da sette o otto miliardi di parametri, e i dati non escono.

> Scrivimi uno script in Python che legga tutti i rapporti DMARC (XML, anche compressi) in una cartella, li riassuma in una tabella (indirizzo mittente, quante mail, SPF e DKIM passati o no) e passi la tabella a un modello locale tramite Ollama chiedendogli: quali mittenti sono legittimi, quali sono probabilmente servizi che ho dimenticato, quali sembrano abusi, e se posso passare da p=none a p=quarantine.

Il modello locale è meno bravo di quelli in cloud: gli dai una tabella già fatta, non i file grezzi. Per questo lo script prima riassume e poi chiede.

## Lunedì mattina, se sei l'unico informatico

1. Attiva il secondo fattore sulla posta e su tutti gli account amministrativi. È la cosa che rende di più per il tempo che costa.
2. Controlla che il dominio aziendale abbia SPF, DKIM e DMARC. Con `nslookup -type=txt _dmarc.tuodominio.it` vedi subito se DMARC c'è.
3. Se DMARC manca, pubblicalo in sola osservazione (`p=none`) e leggi i rapporti per un mese prima di renderlo più severo.

## Glossario

Le sigle nuove di questa lezione, con due righe ciascuna: la prima per capirsi, la seconda per capire. Poi, in breve, quelle delle lezioni precedenti.

- **MFA** *(nuova)* — L'autenticazione a più fattori: oltre alla password, un codice dall'app, un SMS o una chiavetta (Multi-Factor Authentication). Si dice anche 2FA.
  *Per capirla meglio:* Se rubano la password, manca il secondo fattore. È la misura con il miglior rapporto fra costo e risultato, e si mette prima sulla posta, poi sugli account amministrativi, poi sulla VPN. Meglio l'app o la chiavetta fisica dell'SMS.
- **SPF** *(nuova)* — La riga nel DNS che elenca i server autorizzati a spedire posta a nome del tuo dominio (Sender Policy Framework).
  *Per capirla meglio:* Chi riceve una mail dal tuo dominio controlla se il server che l'ha mandata è nell'elenco. Senza SPF, chiunque può spedire con il tuo mittente. Da solo non basta: dice chi può spedire, non cosa fare con chi non può (per quello serve DMARC).
- **DKIM** *(nuova)* — Una firma digitale aggiunta a ogni mail in uscita, che permette di verificare che non sia stata alterata (DomainKeys Identified Mail).
  *Per capirla meglio:* La chiave pubblica sta nel DNS, quella privata sul server di posta. Lo attiva chi gestisce la posta (Microsoft 365, Google, il fornitore). Insieme a SPF è la base su cui DMARC decide.
- **DMARC** *(nuova)* — La riga nel DNS che dice cosa fare delle mail che non passano SPF e DKIM, e dove mandare i rapporti (Domain-based Message Authentication, Reporting and Conformance).
  *Per capirla meglio:* Si parte con p=none (solo rapporti), si passa a p=quarantine (in spam) e si arriva a p=reject (rifiutate). I rapporti ti dicono chi spedisce a nome tuo: scoprirai servizi che avevi dimenticato. Senza DMARC, SPF e DKIM sono metà lavoro.
- **DNS** *(nuova)* — Il sistema che traduce i nomi (www.azienda.it) in indirizzi IP (Domain Name System).
  *Per capirla meglio:* Nella sicurezza conta per tre motivi: nel DNS stanno SPF, DKIM e DMARC; un DNS controllato da chi attacca dirotta tutto il traffico (vedi DHCP abusivo); e le richieste DNS in uscita sono uno dei posti dove si vede un PC infetto che chiama casa.
- **XML** *(nuova)* — Un formato di testo strutturato, con i dati fra etichette (eXtensible Markup Language).
  *Per capirla meglio:* I rapporti DMARC arrivano così, compressi, decine a settimana. A occhio sono illeggibili; con uno script si trasformano in una tabella in pochi secondi, ed è il caso d'uso della lezione 7 per un modello AI in locale.

Dalle lezioni precedenti (la spiegazione completa è nella lezione in cui sono comparse):

- **CIA** — Le tre cose da proteggere: riservatezza, integrità, disponibilità (in inglese Confidentiality, Integrity, Availability). Niente a che vedere con l'agenzia americana. *(lezione 1)*
- **ransomware** — Un programma che cifra i file dell'azienda e chiede un riscatto per la chiave. Non è una sigla, ma è la parola che torna più spesso. *(lezione 1)*
- **DDoS** — Attacco che manda a un servizio più richieste di quante ne regga, finché smette di rispondere. Sta per Distributed Denial of Service. *(lezione 1)*
- **HTTPS** — La versione cifrata di HTTP, il protocollo delle pagine web. È il lucchetto nel browser. *(lezione 1)*
- **PLC** — Il computer industriale che comanda una macchina o una linea di produzione (Programmable Logic Controller). *(lezione 1)*
- **IBAN** — Il codice del conto corrente, quello che si scrive per fare un bonifico (International Bank Account Number). *(lezione 1)*
- **AI** — Intelligenza artificiale. Qui vuol dire gli assistenti con cui si parla scrivendo, e i modelli che ci stanno dietro. *(lezione 1)*
- **CVE** — Il codice univoco di una vulnerabilità nota, nel formato CVE-anno-numero (Common Vulnerabilities and Exposures). *(lezione 2)*
- **CWE** — La categoria di una debolezza del software, per esempio «SQL injection» (Common Weakness Enumeration). *(lezione 2)*
- **CVSS** — Il punteggio di gravità di una vulnerabilità, da 0 a 10 (Common Vulnerability Scoring System). *(lezione 2)*
- **NVD** — La banca dati pubblica dei CVE, gestita dal NIST americano (National Vulnerability Database). *(lezione 2)*
- **NIST** — L'ente americano degli standard (National Institute of Standards and Technology). Gestisce l'NVD e pubblica le linee guida più usate. *(lezione 2)*
- **CNA** — Gli enti autorizzati ad assegnare i codici CVE: grandi produttori, CERT nazionali, ricercatori accreditati (CVE Numbering Authority). *(lezione 2)*
- **MITRE** — L'organizzazione americana senza scopo di lucro che coordina i CVE e gestisce ATT&CK. *(lezione 2)*
- **CERT** — Una squadra che risponde agli incidenti informatici, nazionale o di settore (Computer Emergency Response Team). *(lezione 2)*
- **EPSS** — Una stima, in percentuale, della probabilità che una vulnerabilità venga sfruttata nei prossimi trenta giorni (Exploit Prediction Scoring System). *(lezione 2)*
- **AV, AC, PR, UI** — Le quattro lettere principali del vettore CVSS: da dove si attacca, quanto è difficile, se servono privilegi, se serve un'azione dell'utente. *(lezione 2)*
- **SQL** — Il linguaggio con cui si interrogano le banche dati (Structured Query Language). *(lezione 2)*
- **XSS** — Un difetto di un sito che permette di far eseguire del codice nel browser di chi lo visita (Cross-Site Scripting). *(lezione 2)*
- **VPN** — Un collegamento cifrato da fuori verso la rete aziendale, come se si fosse in ufficio (Virtual Private Network). *(lezione 2)*
- **NAS** — Un disco di rete condiviso, spesso usato per i file e per i backup (Network Attached Storage). *(lezione 2)*
- **API** — Un modo per far parlare due programmi fra loro, senza passare da una pagina web (Application Programming Interface). *(lezione 2)*
- **KEV** — Il catalogo delle vulnerabilità che vengono già sfruttate in attacchi reali, tenuto da CISA (Known Exploited Vulnerabilities). *(lezione 3)*
- **CISA** — L'agenzia americana per la sicurezza informatica e delle infrastrutture (Cybersecurity and Infrastructure Security Agency). *(lezione 3)*
- **FIRST** — L'associazione mondiale delle squadre di risposta agli incidenti, che calcola e pubblica l'EPSS (Forum of Incident Response and Security Teams). *(lezione 3)*
- **CSV** — Un file di testo con i dati in colonne separate da virgole (Comma-Separated Values). Si apre con un foglio di calcolo. *(lezione 3)*
- **ATT&CK** — Il catalogo, tenuto da MITRE, delle tattiche e tecniche che gli attaccanti usano davvero. *(lezione 4)*
- **TA0004, T1053** — I codici delle tattiche (TA) e delle tecniche (T) nel catalogo ATT&CK. *(lezione 4)*
- **C2** — Il canale con cui chi attacca comanda da remoto un computer infetto (Command and Control). *(lezione 4)*
- **OWASP** — Una comunità mondiale che pubblica materiale gratuito sulla sicurezza delle applicazioni web (Open Web Application Security Project). *(lezione 4)*
- **USB** — La presa a cui si attaccano chiavette, mouse, tastiere (Universal Serial Bus). *(lezione 4)*
- **SMS** — I messaggi di testo del telefono (Short Message Service). *(lezione 5)*
- **QR** — Il quadrato a punti che si inquadra con il telefono per aprire un indirizzo (Quick Response code). *(lezione 5)*
- **OTP** — Il codice usa e getta che arriva per SMS o che genera un'app, da inserire oltre alla password (One-Time Password). *(lezione 5)*
- **SPID** — L'identità digitale pubblica italiana, quella con cui si entra nei servizi della pubblica amministrazione (Sistema Pubblico di Identità Digitale). *(lezione 5)*
- **OT** — La tecnologia che comanda cose fisiche: frigoriferi, macchine, cancelli, impianti (Operational Technology). L'informatica che elabora dati si chiama IT. *(speciale 1)*
- **ICS, SCADA** — I sistemi che controllano impianti industriali (Industrial Control Systems), e il software di supervisione che li comanda da un posto solo (Supervisory Control And Data Acquisition). *(speciale 1)*
- **HMI** — Il pannello, fisico o web, da cui una persona legge e comanda una macchina o un impianto (Human-Machine Interface). *(speciale 1)*
- **Modbus** — Un protocollo industriale degli anni Settanta, ancora ovunque, con cui gli apparati si scambiano valori e comandi (porta 502). *(speciale 1)*
- **BACnet** — Il protocollo degli impianti dell'edificio: condizionamento, caldaie, luci, con cui i controllori si scambiano temperature, orari e allarmi (porta 47808). *(speciale 1)*
- **OPC UA** — Il protocollo moderno con cui supervisori e macchine recenti si scambiano i dati dell'impianto (porta 4840). *(speciale 1)*
- **SNMP** — Il protocollo con cui si leggono, e a volte si cambiano, le impostazioni degli apparati di rete e dei dispositivi (Simple Network Management Protocol, porta 161). *(speciale 1)*
- **UPnP** — Una funzione dei router domestici e di molti aziendali con cui un dispositivo interno si fa aprire una porta da fuori da solo, senza che nessuno la configuri (Universal Plug and Play). *(speciale 1)*
- **Shodan** — Un motore di ricerca che scandaglia tutti gli indirizzi di internet e tiene in memoria cosa risponde su ogni porta: banner, modello, a volte la schermata del pannello. Censys fa lo stesso. *(speciale 1)*
- **IEC 62443** — La norma internazionale della sicurezza dei sistemi industriali e OT, scritta per costruttori, integratori e chi gestisce l'impianto. *(speciale 1)*
- **NVR** — Il videoregistratore di rete a cui arrivano le immagini delle telecamere (Network Video Recorder). *(speciale 1)*
- **Firmware** — Il software che sta dentro un apparato e lo fa funzionare: router, telecamere, controllori, stampanti. *(speciale 1)*
- **BEC** — La truffa in cui qualcuno si finge il titolare o un fornitore via email per far fare un bonifico (Business Email Compromise). *(lezione 6)*
- **AD (amministratore delegato)** — Il capo dell'azienda. Nelle mail di truffa è lui che «scrive» chiedendo un bonifico urgente. *(lezione 6)*
- **AiTM** — Un attacco in cui una pagina finta sta in mezzo fra te e il vero login, e si tiene la sessione (Adversary-in-the-Middle). *(lezione 6)*
- **cookie di sessione** — Il gettone che il browser conserva dopo il login per non chiedere la password a ogni pagina. *(lezione 6)*
- **passkey** — Un modo di entrare senza password: la chiave sta nel telefono, nel PC o in una chiavetta, e si sblocca con l'impronta o il PIN. *(lezione 6)*
- **RCE** — Una falla che permette a chi attacca di eseguire i propri comandi su un server da remoto (Remote Code Execution). *(speciale 2)*
- **WAF** — Un filtro che sta davanti a un sito e blocca le richieste che somigliano a un attacco (Web Application Firewall). *(speciale 2)*
- **CMS** — Il programma con cui si costruisce e si aggiorna un sito senza scrivere codice: WordPress, Drupal, Joomla (Content Management System). *(speciale 2)*
- **webshell** — Un piccolo file lasciato sul server da chi è entrato, che gli permette di tornare e dare comandi dal browser. *(speciale 2)*
- **banner** — La riga con cui un servizio dichiara nome e versione a chi si collega. *(speciale 2)*
- **VPS** — Un server virtuale preso in affitto, su cui si installa quello che si vuole (Virtual Private Server). *(speciale 2)*
- **FTP, SFTP** — I modi con cui si caricano i file su un server web: il primo in chiaro, il secondo cifrato (File Transfer Protocol; SFTP passa dentro SSH, cifrato). *(speciale 2)*

---

← [Speciale 2](s2-una-falla-sul-sito.md) · [Indice](../README.md) · Lezione 8: *Indirizzi, sottoreti e VLAN: la mappa della rete* (in uscita il 9 dicembre 2026)
