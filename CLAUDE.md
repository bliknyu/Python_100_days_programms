# Python_100_days_programms

Python mācību uzdevumu repozitorijs, kurā papildus atrodas tulpju sīpolu
biznesa monitoringa infrastruktūra.

## Monitoringa aģenti

Divi Claude Code aģenti (`.claude/agents/`):

- **sipolu-monitorings** — tulpju sīpolu kopskaita monitorings. Nolasa
  `data/sipoli.xlsx`, aprēķina kopskaitu un sadalījumu pa šķirnēm/vietām,
  pieraksta vēsturi žurnālā `data/kopskaita_zurnals.csv` un ziņo par
  izmaiņām un anomālijām. Ja ir `data/rezerves.xlsx`, papildus ziņo
  rezervju atlikumus ("Palika") un brīdina par pārrezervētām šķirnēm.
- **sutijumu-sekosana** — pasūtījumu un sūtījumu sekošana TUL, FIN un LOVE
  kanāliem. Nolasa `data/rezerves.xlsx` un ziņo par pasūtījumu skaitu,
  apmaksas statusiem un summām, piegādes veidiem, trūkstošiem tracking
  numuriem un pārrezervētām šķirnēm.

Aģentus izsauc sarunā, piem.: "palaid sipolu-monitorings aģentu" vai
"pārbaudi sūtījumus ar sutijumu-sekosana aģentu".

## Datu faili (`data/`)

- `rezerves.xlsx` — **galvenais pasūtījumu fails (īstie dati)**. Trīs lapas:
  `TUL`, `FIN`, `LOVE` (pārdošanas kanāli). Katrā lapā: 1. rinda galvene
  (pasūtījuma lauki + ~85 šķirņu kolonnas starp `Telefons` un `Kopā gab.` +
  `Preču summa`, `Sūtījuma cena`, `Kopējā cena`, piegādes veids, `Adrese`,
  `Tracking Nr.`, `Statuss`, `Komentārs`); 2. rinda `Rezerve` (rezervētais
  daudzums pa šķirnēm); 3. rinda `Palika` (atlikums; negatīvs = pārrezervēts);
  4. rinda `Kopa pasūtīts`; 5. rinda cenas EUR/gab.; no 6. rindas pasūtījumi.
  Statusi: Apmaksāts / Gaida apmaksu / Nav apmaksāts / Neizdevās.
  **Uztur cilvēks** — aģenti tikai lasa. Failā ir klientu personas dati
  (vārdi, telefoni, adreses) — neizpaust ārpus repozitorija.
- `sipoli.xlsx` — sīpolu krājumi (pagaidām paraugdati). Kolonnas: Šķirne,
  Krāsa, Izmērs, Daudzums, Atrašanās vieta, Atjaunots. **Uztur cilvēks.**
- `kopskaita_zurnals.csv` — kopskaita vēsture; **raksta tikai
  sipolu-monitorings aģents**.

Excel failus lasa ar `python3` + `openpyxl` (`pip install openpyxl`, ja nav).
