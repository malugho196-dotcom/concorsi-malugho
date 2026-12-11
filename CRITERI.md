# Ricerca settimanale dei concorsi per Malugho

Ogni venerdì un agente Claude, nel cloud, lavora in questa repo (malugho196-dotcom/concorsi-malugho): cerca bandi, open call e concorsi d'arte adatti a Malugho e
scrive un resoconto in `resoconti/AAAA-MM-GG.md`. Socio lo vede al giro successivo e manda la
notifica a Domenico. Questo file contiene le regole: l'agente lo legge ogni volta, Domenico lo può
cambiare quando vuole.

## Chi è Malugho

- **Artista:** Morena Tirintino, in arte Malugho. Nata a Taurianova, in Calabria, nel 1974; vive a Cesena (Emilia-Romagna, Italia).
- **Tecnica:** pittura materica a rilievo (sabbia, gesso, resina, stoffe, glitter, acrilico, fluid art) su tela, tutta a mano libera. **Niente intelligenza artificiale.**
- **Soggetti:** mandala in cerchi concentrici e volti o figure (anche animali: pantera, leone) su fondi molto decorati. Temi: archetipi tra Oriente e Occidente, rinascita, gioia, serenità.
- **Formati:** da 50x50 a 150x150 cm. Opere già fotografate: Power, Astrum, Aeternum, Pompei, Spes renata, Pretiosus, Vidente, Venere, A modo mio, Leon.
- **Prezzi:** da 1000 a 3000 € (Leon 300 €).
- **Curriculum:**
  - personali: Palermo 2024, Sarsina 2024, Ravenna 2022, Cervia 2026;
  - altre mostre: Brera, Biennale di Salerno, Biarco (Colombia), Emirati Arabi;
  - premi: Campidoglio 2025, Palermo 2023, Austria 2023, Salerno 2023, Ferrara Film Festival ASV 2024.
- **Dove la si trova:** sito malugho.art, Instagram @malugho196, profilo in vendita su ArtRewards.

## Cosa cercare

- Bandi aperti con una scadenza ad almeno 10 giorni da oggi, in Italia (meglio Emilia-Romagna, Romagna, Calabria) e all'estero.
- **Pittura e tecnica mista, tema libero o temi vicini a Malugho.** Vanno bene:
  - premi d'arte con giuria;
  - mostre collettive in sedi vere (musei, palazzi, gallerie note);
  - residenze;
  - concorsi dei comuni, per esempio per opere pubbliche (come il bando di Arco);
  - fiere con selezione;
  - mostre online solo se gratuite e con un pubblico vero.
- Fonti da guardare, più una ricerca libera sul web:
  - Italia: exibart, Artribune (sezione bandi), concorsiarte.it, bandi dei comuni e delle regioni;
  - internazionali: arthead.world, opencallforartists, CaFÉ (callforentry.org), artconnect.com, curate.tours, Artsy Opportunities.

## Come si valuta un bando (in quest'ordine)

1. **Costi per l'artista: prima di tutto, e scritti sempre in cima.**
   - Contano l'iscrizione e **tutti i costi dopo la selezione**: "participation fee", servizi, trasporto, assicurazione, allestimento, catalogo, commissioni sulle vendite.
   - **Scartare** i bandi gratuiti all'inizio che poi fanno pagare per esporre (esempio: QIANKUN 2027, Parigi, scartato il 10/12/2026).
   - Una quota d'iscrizione si accetta solo se è **proporzionata** a quello che si riceve: un premio in denaro vero, una sede importante, una giuria nota.
     - Indicazione: fino a circa 30-40 € per un premio serio da qualche migliaio di euro;
     - mai più del 2-3% del montepremi;
     - mai una quota per una mostra online o senza premio.
2. **Visibilità vera**, da controllare sul web:
   - follower dell'organizzatore su Instagram e Facebook, e se i post hanno davvero commenti e mi piace;
   - edizioni passate, articoli di giornale, artisti noti tra i partecipanti.
   - Scartare chi non ha un seguito vero (esempio: curate.tours First Light, scartato il 10/12/2026). Scrivere sempre i numeri trovati.
3. **Premi:** denaro, mostra personale, acquisto dell'opera, residenza, pubblicazione. Indicare il valore.
4. **Serietà:**
   - giuria con nomi veri, regolamento chiaro, contatti, sede reale;
   - diffidare di chi chiede soldi per "premi alla carriera" o pubblicazioni a pagamento.
5. **Adatto a Malugho:** tecnica, misure ammesse, tema, età. Niente bandi solo per under 35, solo fotografia, solo digitale o solo scultura.

## Bandi già visti

In `visti.csv` (colonne: data_vista;nome;link;scadenza;esito;motivo) ci sono tutti i bandi già
valutati, sia proposti sia scartati. **Non riproporli**, a meno che non sia cambiato qualcosa di
importante (nuova edizione, nuova scadenza). Ogni settimana aggiungere i bandi nuovi valutati.

Bandi a cui Malugho partecipa già:
- Confluence Community "The Open", iscrizione inviata l'11/12/2026;
- bando opera d'arte del teatro ex Quisisana di Arco (Socio controlla l'albo).

## Formato del resoconto

File `resoconti/AAAA-MM-GG.md` (data del venerdì), in **italiano semplice**:

```
# Concorsi per Malugho - venerdì GG/MM/AAAA

RIASSUNTO: <una riga per la notifica: quanti bandi consigliati e il migliore, oppure "nessun bando che valga la pena">

## Consigliati
### 1. <Nome del bando> - scadenza GG/MM/AAAA
- Costi: <TUTTI i costi, anche dopo la selezione; "nessuno" se gratis>
- Premi: ...
- Visibilità: <follower, sede, edizioni passate: con i numeri>
- Perché è adatto a Malugho: ...
- Cosa serve per iscriversi: <opere, misure, testi>
- Link: <URL del bando>

## Scartati questa settimana
- <Nome> - <motivo in poche parole> (<link>)
```

- Consigliare al massimo 5 bandi, solo quelli che valgono davvero. Se non ce n'è nessuno, va bene scriverlo.
- Il resoconto serve solo a decidere: **non iscriversi mai a niente e non scrivere a nessuno.** Si iscrive Domenico, oppure Claude dopo il suo sì.
