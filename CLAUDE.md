# Python_100_days_programms

Python mācību uzdevumu repozitorijs, kurā papildus atrodas tulpju sīpolu
biznesa monitoringa infrastruktūra.

## Monitoringa aģenti

Divi Claude Code aģenti (`.claude/agents/`):

- **sipolu-monitorings** — tulpju sīpolu kopskaita monitorings. Nolasa
  `data/sipoli.xlsx`, aprēķina kopskaitu un sadalījumu pa šķirnēm/vietām,
  pieraksta vēsturi žurnālā `data/kopskaita_zurnals.csv` un ziņo par
  izmaiņām un anomālijām.
- **sutijumu-sekosana** — sūtījumu sekošana FIN un TUL sērijas rēķiniem.
  Nolasa `data/sutijumi.xlsx` un ziņo par statusiem, kavētajiem sūtījumiem,
  ceļā esošajiem sīpoliem, summām un apmaksu.

Aģentus izsauc sarunā, piem.: "palaid sipolu-monitorings aģentu" vai
"pārbaudi sūtījumus ar sutijumu-sekosana aģentu".

## Datu faili (`data/`)

- `sipoli.xlsx` — sīpolu krājumi. Kolonnas: Šķirne, Krāsa, Izmērs, Daudzums,
  Atrašanās vieta, Atjaunots. **Šo failu uztur cilvēks** — aģenti tikai lasa.
- `sutijumi.xlsx` — sūtījumi. Kolonnas: Rēķina Nr. (FIN-GGGG-NNN / TUL-GGGG-NNN),
  Rēķina datums, Statuss (gaida/ceļā/piegādāts/atcelts), Nosūtīšanas datums,
  Piegādes datums, Saturs (šķirnes), Daudzums (sīpoli), Summa EUR,
  Apmaksas statuss (apmaksāts/neapmaksāts/daļēji). **Uztur cilvēks.**
- `kopskaita_zurnals.csv` — kopskaita vēsture; **raksta tikai
  sipolu-monitorings aģents**.

Excel failus lasa ar `python3` + `openpyxl` (`pip install openpyxl`, ja nav).
Pašreizējie dati failos ir paraugdati — aizstājami ar īstajiem.
