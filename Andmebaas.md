- Andmebaas on hostitud `arendus-mi.rik.ee`
  Ligipääs sinna on vaid EMI sisevõrgust ja võtmega.
- Keldris asub hooldusmasin mihkel-ubnt:
  - \* * * * * /home/michelek/Documents/scripts/repis2web/repis_increment.sh >> /home/michelek/Documents/scripts/o.out
  - 42 * * * * /home/michelek/Documents/repis/repis2git.sh 2>&1 | tee -a /home/michelek/Documents/repis/o.out


# Asjassepuutuvad andmebaasid
* ## repis
  Põhifunktsionaalsust kandev andmebaas, olulisi tabeleid:
  * kirjed
  * allikad
  * desktop
  * emaisalaud
  * sugulased
  * episoodid
  * log_msg
  * z_queue

* ## import
  Erinevatest allikatest pärit andmebaasid, olulisi tabeleid:
  * pereregister
  * rahvastikuregister
  * repr_kart

* ## aruanded
  Baas, mis koosneb tabelvaadetest (aruandetabelid) ja funktsioonidest. Mõned näited:
  * ### Andmekvaliteedi aruanded:
    * eesnimeta_persoonid
    * hermafrodiidid - nimed, mida on kasutatud nii meeste, kui naiste puhul
    * topelt_kivikirjed
    * [surmata_kivid](https://github.com/memoriaal/repis/wiki/Aruanded#aruandedsurmata_kivid)

  * ### [Statistika aruanded](https://github.com/memoriaal/repis/wiki/Aruanded#%C3%A4riaruanded):
    * [pogenikud_elukoht_vanus_sugu](https://github.com/memoriaal/repis/wiki/Aruanded#aruandedpogenikud_elukoht_vanus_sugu---p%C3%B5genike-aruanne-valdade-ja-sugude-kaupa)

* ## asukohad39
  '39 aasta haldusreformi asukohad. Tabelid:
  * asukohad39 - asukohtade indeks
  * PR_vs_asukohad39 - Pereregistri omavalitsuste vastavustabel
  * aadressid_vs_asukohad39 - meelevaldsete asukohatekstide vastavustabel

* ## pub
  Avaldamiseks mõeldud agregatsioonitabelid - kogu info, mis siia satub, peab tohtima olla avalik

* ## backups
* ## maintenance
