# Teststatus voorbeeldcode v0.3

Getest in december 2026 met Home Assistant 2026.12.3 in een wegwerpinstallatie met nagebootste apparaten. De tekst hieronder is die uit het boek.

| Voorbeeld | Resultaat |
|---|---|
| `hoofdstuk_03_netvermogen.yaml` | Met een nagebootste meter en omvormer en met verkorte wachttijden: 4 van 4 controles geslaagd. Niet getest met een echte meter. |
| `hoofdstuk_03_huisverbruik_met_batterij.yaml` | Met nagebootste apparaten: 1 van 1 controle geslaagd. Niet getest met echte apparaten. |
| `hoofdstuk_04_basisverbruik.yaml`<br>`hoofdstuk_04_basisverbruik_melding.yaml` | Met een nagebootste meter en met verkorte wachttijden: 2 van 2 controles geslaagd. Ook getest met een echte slimme meter en telefoon: de melding kwam om zes uur en het getal klopte met de meter. De sensor was daar in het scherm gemaakt, niet in `configuration.yaml`. |
| `hoofdstuk_06_was_op_zon.yaml` | Met een nagebootste meter en telefoon en met verkorte wachttijden: 3 van 3 controles geslaagd. Niet getest met een echte wasmachine. |
| `hoofdstuk_07_overschot_warm_water.yaml`<br>`hoofdstuk_07_warm_water_op_zon.yaml`<br>`hoofdstuk_07_vangnet.yaml` | Met een nagebootste zon, meter en boiler en met verkorte wachttijden: 10 van 10 controles geslaagd. Niet getest met een echte boiler. |
| `hoofdstuk_07_niet_klaar.yaml` | Met nagebootste apparaten: 1 van 1 controle geslaagd. Niet getest met echte apparaten. |
| `hoofdstuk_08_zonverwachting.yaml` | Met een nagebootste zonverwachting en met verkorte wachttijden: 3 van 3 controles geslaagd. Niet getest met een echte verwachtingsdienst. |
| `hoofdstuk_08_opbrengst_controle.yaml` | Met een nagebootste zonverwachting en teller en met verkorte wachttijden: 2 van 2 controles geslaagd. Niet getest met echte panelen. |
| `hoofdstuk_09_zonne_overschot.yaml`<br>`hoofdstuk_09_auto_op_zon.yaml` | Met een nagebootste zon, meter en laadpaal en met verkorte wachttijden: 12 van 12 controles geslaagd. Niet getest met een echte laadpaal of auto. |
| `hoofdstuk_10_starts.yaml` | Met een nagebootste warmtepomp en met verkorte wachttijden: 1 van 1 controle geslaagd. Niet getest met een echte warmtepomp. |
| `hoofdstuk_10_warmtepomp_op_zon.yaml` | Met een nagebootste meter en thermostaat en met verkorte wachttijden: 5 van 5 controles geslaagd. Niet getest met een echte warmtepomp. |
| `hoofdstuk_11_zonwering.yaml`<br>`hoofdstuk_11_ramen.yaml` | Met een nagebootste zon, wind, zonwering en temperatuur en met verkorte wachttijden: 8 van 8 controles geslaagd. Niet getest met een echt zonnescherm. |
| `hoofdstuk_11_airco_op_zon.yaml` | Met een nagebootste zon, meter en airco en met verkorte wachttijden: 6 van 6 controles geslaagd. Niet getest met een echte airco. |
| `hoofdstuk_13_batterij_niet_in_auto.yaml` | Met een nagebootste laadpaal en batterij en met verkorte wachttijden: 4 van 4 controles geslaagd. Niet getest met een echte thuisbatterij. |
| `hoofdstuk_14_terugleverprijs.yaml`<br>`hoofdstuk_14_begrenzen.yaml` | Met een nagebootste prijs en omvormer en met verkorte wachttijden: 4 van 4 controles geslaagd. Niet getest met een echte omvormer. |
| `hoofdstuk_15_prijzen.yaml`<br>`hoofdstuk_15_laden_op_prijs.yaml` | Met een nagebootste prijs en laadpaal en met verkorte wachttijden: 7 van 7 controles geslaagd. Niet getest met echte prijzen of een echte laadpaal. |
| `hoofdstuk_15_knop_aan.yaml` | Met verkorte wachttijden: 1 van 1 controle geslaagd. Niet getest met een echte laadpaal. |
| `hoofdstuk_16_te_verdelen.yaml`<br>`hoofdstuk_16_regelaar.yaml` | Met een nagebootste zon, meter, boiler en laadpaal en met verkorte wachttijden: 11 van 11 controles geslaagd. Niet getest met echte apparaten. |
| `hoofdstuk_17_vocht_sensor.yaml`<br>`hoofdstuk_17_vocht.yaml` | Met een nagebootste sensor en telefoon en met een verkort etmaal: 4 van 4 controles geslaagd. Ook getest met een echte vochtsensor en telefoon: de melding kwam om negen uur en het getal klopte met de sensor. De sensor met het laagste vocht was daar in het scherm gemaakt, niet in `configuration.yaml`. |
| `hoofdstuk_18_stekker_uit.yaml` | Met een nagebootste stekker en met verkorte wachttijden: 1 van 1 controle geslaagd. Niet getest met een echte televisie. |
| `hoofdstuk_19_zelf_gebruikt.yaml` | Met nagebootste tellers en met verkorte wachttijden: 1 van 1 controle geslaagd. Niet getest met een echte meter. |
| `project_09_weekbericht.yaml` | Met nagebootste tellers en een nagebootste telefoon en met verkorte wachttijden: 1 van 1 controle geslaagd. Niet getest met een echte telefoon. |
| `project_10_vakantie.yaml` | Met een nagebootste boiler en met verkorte wachttijden: 2 van 2 controles geslaagd. Niet getest met echte apparaten. |
| `hoofdstuk_23_stille_sensor.yaml` | Met een nagebootste meter en telefoon en met verkorte wachttijden: 5 van 5 controles geslaagd. Niet getest met echte apparaten. |
