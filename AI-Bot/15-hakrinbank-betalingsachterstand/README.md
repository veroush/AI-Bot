# Dataset topic 15: Hakrinbank, kans op een gemiste betaling

Lees ook de opdrachtpagina van dit onderwerp (15. Hakrinbank). Daar staan de opdracht en de succescriteria.

## Welk bestand gebruik jij

- **Groep A** gebruikt `leningen_groep_a.csv`.
- **Groep B** gebruikt `leningen_groep_b.csv`.
- **Beide groepen** mogen daarnaast `leningen_historie_24m.csv` gebruiken (zie het laatste deel van deze README).

Gebruik voor de hoofdopdracht **één** groepsbestand, niet allebei.

## Bestanden

| Bestand | Rijen | gemist = 1 | gemist = 0 |
| ------- | ----- | ---------- | ---------- |
| `leningen_groep_a.csv` | 3000 | 440 (14,7%) | 2560 (85,3%) |
| `leningen_groep_b.csv` | 3000 | 448 (14,9%) | 2552 (85,1%) |
| `leningen_historie_24m.csv` | 14.400 | zie onder | zie onder |

De twee groepsbestanden hebben dezelfde kolommen, maar zijn niet gelijk. De regels erachter verschillen een beetje, dus de resultaten van groep A en B kunnen verschillen.

## Kolommen (groepsbestanden)

| Kolom | Betekenis | Eenheid / waarden |
| ----- | --------- | ----------------- |
| `lening_id` | Volgnummer van de lening (L0001 tot L3000) | tekst, geen feature |
| `bedrag_srd` | Leningbedrag | SRD, 5.000 tot 150.000, afgerond op 500 |
| `looptijd_mnd` | Looptijd | maanden: 6, 12, 18, 24, 36, 48 of 60 |
| `termijn_srd` | Maandtermijn | SRD, afgerond op 5 |
| `te_laat_6m` | Aantal betalingen dat in de laatste 6 maanden te laat was | 0 tot 5 |
| `klant_mnd` | Aantal maanden dat de persoon klant is | maanden, 1 tot 240 |
| `termijn_inkomen` | Termijn als deel van het inkomen | 0,05 tot 0,80 (0,55 = 55%) |
| `gemist` | Label: `1` = betaling gemist in de volgende maand, `0` = niet gemist | 0 of 1 |
| `district` | District van de klant | Paramaribo, Wanica, Nickerie, Commewijne, Para, Marowijne, Saramacca, Coronie, Brokopondo, Sipaliwini |

## Een kolom om kritisch naar te kijken

Niet elke kolom hoort bij een eerlijk model. Er zit **met opzet** een kolom in de data die je moet beoordelen op eerlijkheid. De regels op de opdrachtpagina over beschermde kenmerken en proxies gelden hier. Bepaal zelf welke kolom dat is en wat je ermee doet. Leg in je verslag uit waarom, en hoe je gecontroleerd hebt of je keuze klopt (bijvoorbeeld met `groupby` en gemiddelden).

De districtnamen zijn echte districten van Suriname.

## Missende waarden (met opzet)

Voor de stap "controleer op missende waarden" zijn er per groepsbestand (in beide bestanden hetzelfde aantal):

- `klant_mnd`: 30 lege waarden (1%)
- `termijn_inkomen`: 12 lege waarden (0,4%)
- alle andere kolommen: geen lege waarden

Jullie kiezen zelf: rijen weglaten (`dropna`) of invullen (bijvoorbeeld met de mediaan). Leg je keuze uit.

## Hoe is de data gemaakt

De data is met Python opgebouwd. Voor je verslag kun je dit zo samenvatten:

- Het leningbedrag is meestal rond SRD 30.000, met enkele hoge bedragen. Kleine bedragen hebben vaker een korte looptijd, grote bedragen vaker een lange.
- De maandtermijn volgt uit bedrag, looptijd en een willekeurige rente van 10% tot 18% per jaar. Bedrag, looptijd en termijn passen dus bij elkaar.
- Klanten zijn gemiddeld ongeveer vier jaar klant. De verhouding termijn tot inkomen is gemiddeld ongeveer 0,34.
- Het aantal keer te laat in de laatste 6 maanden is hoger bij een hoge `termijn_inkomen` en lager bij een lange klantduur.
- De kans op `gemist` wordt hoger bij vaker te laat betalen, een hoge termijn ten opzichte van het inkomen, een korte klantduur en (licht) een langere looptijd. Daarna is er willekeurige variatie: bij dezelfde kans wordt niet elke lening gemist. Het model haalt dus nooit 100%.
- Welke kolommen meetellen in die regel en hoe zwaar, zoeken jullie zelf uit met je model (bijvoorbeeld met `feature_importances_`).

## Let op bij het modelleren

- Een beslisboom met `max_depth=4` werkt hier al redelijk.
- Klasse `gemist = 1` is klein (ongeveer 15%). Gebruik `stratify=y` en let op recall en precision, niet alleen op accuracy.
- De standaard drempel van 0,5 is hier misschien niet de beste. Kijk met `predict_proba` wat er met recall en precision gebeurt bij andere drempels. Dat is een keuze die je moet kunnen verdedigen. Denk ook aan de drempel die de bot op de opdrachtpagina gebruikt en aan de eis voor recall.
- Kies een drempel op de trainingsdata of met cross-validation, niet op de testset.
- Na het weghalen van lege waarden houd je iets minder dan 3000 rijen over, en in de testset zijn er maar ongeveer 90 leningen met `gemist = 1`. Scores schommelen daardoor per split. Wees voorzichtig met conclusies uit één split.
- Probeer ook een andere waarde voor `C` bij `LogisticRegression` en een andere `max_depth` bij de beslisboom.

## Inladen met pandas

```python
import pandas as pd

df = pd.read_csv("leningen_groep_a.csv")   # of leningen_groep_b.csv
print(df.shape)
print(df["gemist"].value_counts())
print(df.isna().sum())

# verder: kolommen beoordelen, missende waarden afhandelen, X en y maken
X = df.drop(columns="gemist")   # pas dit aan na je keuzes
y = df["gemist"]
```

## Historische data (2 jaar)

Bestand: `leningen_historie_24m.csv`. Dit is een **extra** bestand naast de twee groepsbestanden. Het bevat dezelfde soort leningen, maar dan **per maand over twee jaar**.

- **Rijen:** 14.400 (600 leningen, H001 tot H600, x 24 maanden), long format: één rij per lening per maand.
- **Periode:** 2025-01 tot en met 2026-12. De kolom `maand` is tekst, bijvoorbeeld `2025-03`.
- **Label:** `gemist_volgende_maand` is 1 als in de **volgende** maand niet betaald is. De laatste maand (2026-12) heeft geen label (leeg). Er zijn dus 13.800 rijen met label: 1.140 keer 1 (8,3%) en 12.660 keer 0 (91,7%).
- Alle leningen lopen de hele periode, dus elke lening heeft precies 24 rijen.

### Kolommen

| Kolom | Betekenis | Eenheid |
| ----- | --------- | ------- |
| `lening_id` | Nummer van de lening (H001 tot H600), geen feature | tekst |
| `maand` | Maand van de rij | `YYYY-MM` |
| `bedrag_srd` | Leningbedrag, vast per lening | SRD |
| `looptijd_mnd` | Looptijd, vast per lening (36, 48, 60 of 72) | maanden |
| `termijn_srd` | Maandtermijn, annuïteit met een rente van 10 tot 18% per jaar (per lening gekozen) | SRD |
| `termijn_inkomen` | Termijn als deel van het inkomen in die maand | 0 tot 1 |
| `klant_mnd` | Aantal maanden klant; gaat elke maand met 1 omhoog | maanden |
| `dagen_te_laat` | Aantal dagen dat de betaling van deze maand te laat was (0 = op tijd). Bij een gemiste betaling 30 of meer | dagen |
| `betaald` | 1 = betaald, 0 = niet betaald in deze maand | 0/1 |
| `gemist_volgende_maand` | Label: 1 = `betaald == 0` in de volgende maand | 0/1, leeg in 2026-12 |

### Patronen over tijd

In dit bestand zitten patronen die je zelf moet vinden met pandas. Alle patronen bevatten willekeurige ruis, dus geen enkel patroon is perfect. Zoek bijvoorbeeld naar:

- een **trend** over de twee jaar (in `termijn_inkomen` en in het aandeel niet-betaald);
- **seizoenen**: maanden die duidelijk anders zijn dan andere, rond feestdagen, schoolkosten en vakantie. Het Surinaamse schooljaar begint op 1 oktober (bron: https://www.srherald.com/suriname/2025/09/29/schooljaar-2025-2026-start-op-1-oktober-in-stad-en-binnenland/). Keti Koti is op 1 juli (bron: https://nl.wikipedia.org/wiki/Keti_Koti);
- **verschillen tussen leningen**: sommige leningen zijn stabiel, bij andere gaat het in de loop van de tijd slechter, bij weer andere beter;
- een **waarschuwingssignaal** vóór een gemiste betaling. Kijk naar `dagen_te_laat` in eerdere maanden, bijvoorbeeld met `shift` en `rolling`.

Onderzoek ook of een hoge `termijn_inkomen` samenhangt met problemen.

### Features uit de historie

Bouw features **alleen uit de rijen tot en met de maand zelf** (geen toekomst). Voorbeelden: aantal keer te laat in de laatste 3 maanden, hoogste `dagen_te_laat` van de laatste 3 maanden, gemiddelde van de laatste 3 maanden, stijging ten opzichte van de 3 maanden daarvoor, aantal gemiste betalingen in de laatste 3 maanden, een vlag voor maanden met extra druk. Gebruik `groupby("lening_id")` en `rolling(3)`. Gebruik **niet** de volgende maand als feature (dat is het label).

### Tijdgebonden split (train 2025, test 2026)

Train op 2025 en test op 2026. Dit is eerlijker dan een willekeurige split. Bij een willekeurige split zit de maand naast een testrij in de trainingsdata, en de maanden van één lening lijken sterk op elkaar. Zo lekt informatie over de toekomst naar de testdata. In het echt voorspelt de bank altijd de toekomst met data uit het verleden. Het model moet ook de trend aankunnen, dus de scores op de testset zijn waarschijnlijk iets lager dan bij een willekeurige split. Dat is realistisch.

Ook hier geldt: de standaard drempel van 0,5 is misschien niet de beste. Onderzoek andere drempels, en schaal de features eerst bij `LogisticRegression`.

### Inladen met pandas

```python
import pandas as pd

h = pd.read_csv("leningen_historie_24m.csv")
h["maand_dt"] = pd.to_datetime(h["maand"], format="%Y-%m")
h["mnd"] = h["maand_dt"].dt.month
h["gemist"] = 1 - h["betaald"]

# patroon per kalendermaand en per maand
print(h.groupby("mnd")["gemist"].mean().round(3))
print(h.groupby("maand")[["gemist", "dagen_te_laat", "termijn_inkomen"]].mean().round(3))

# feature uit de historie, per lening (alleen verleden)
h = h.sort_values(["lening_id", "maand"])
h["max_laat_3m"] = h.groupby("lening_id")["dagen_te_laat"].transform(lambda s: s.rolling(3, min_periods=1).max())

# tijdgebonden split
train = h[h["maand"] < "2026-01"].dropna(subset=["gemist_volgende_maand"])
test = h[h["maand"] >= "2026-01"].dropna(subset=["gemist_volgende_maand"])
```
