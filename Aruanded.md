## WebExpert'i aruandluskeskkond
- on apache/php rakendus
- ligipääsetav EMI sisevõrgus aadressil http://aruanded/we

Andmebaasis on kahte sorti aruannete tabelvaateid:
- majapidamisaruanded, mille abil korda ja puhtust pidada;
- äriaruanded avaldamiseks mõeldud arvudega.

## [Äriaruanded](https://github.com/memoriaal/repis/wiki/Andmemudel#statistika-aruanded)
- ### aruanded.pogenikud_elukoht_vanus_sugu - Põgenike aruanne valdade ja sugude kaupa.

  **Eesmärk**:
  > Saame teada, mitu meest ja mitu naist on meil enne väljarändamist ühe või teise elukohaga seotud

  **Loogika**:
  > Kirjete tabelist grupeerime II ilmasõja põgenikud (persoonid) normeeritud elukohtade ja sugude kaupa.  
  > Põgenikuks loeme persooni, kellel on linnuke lahtris `pub_wwii_ref`


## [Majapidamiseks](https://github.com/memoriaal/repis/wiki/Andmemudel#andmekvaliteedi-aruanded)

Osad neist on vigade või potentsiaalsete vigade raportid, milles ideaaljuhul ei tohiks ühtegi rida olla
- ### aruanded.surmata_kivid
  Kivitahvliga persoonid, kelle surmadaatum on nõrgalt põhjendatud - pärineb vaid RR'st ja või PR'st või on üldse põhjendamata.
- ### aruanded.vale_sooga_vanemad
  Persoonid, kes on sugulaste tabeli järgi 'ema' või 'isa' aga sugu on määratud vastupidi.
- ### aruanded.samasoolised_abikaasad
  Persoonid, kes on sugulaste tabeli järgi 'abikaasad' aga kirjetes samasoolised.
- ### aruanded.persoonikoodid ja aruanded.persoonikirjed
  Andmete ekspordiks välistesse töökeskkondadesse. Asjassepuutuvad persoonikoodid salvesta esimesse tabelisse; teisest tabelist saad ekspordikõlblikud persooniread koos asjassepuutuvate kirjetega.

  