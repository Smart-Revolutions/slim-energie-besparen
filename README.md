# Voorbeeldcode bij *Slim energie besparen*

Alle YAML uit het boek, klaar om te kopiëren. Gemaakt voor Home Assistant 2026.12.

**Kopiëren alleen is niet genoeg.** Elke installatie heeft andere namen. Vervang de namen uit de laatste kolom door die van jezelf. Je vindt ze bij **Instellingen > Apparaten en diensten > Entiteiten**.

**Lees eerst het hoofdstuk.** Een deel van deze code schakelt een boiler, laadpaal, warmtepomp, airco, zonnescherm of omvormer. In het boek staat per voorbeeld wanneer dat mag, welke instellingen je eerst nakijkt en wat je aan een installateur overlaat. Gebruik de code voor warm water nooit zonder het vangnet uit hoofdstuk 7.

## Zo gebruik je een voorbeeld

1. Maak een back-up.
2. Open het bestand en kopieer de inhoud.
3. Maak een nieuwe automatisering, open het menu met de drie puntjes en kies **Bewerken in YAML**.
4. Plak de code en vervang de namen.
5. Sla op en test. Blijf erbij als er iets schakelt.

Staat er in de tabel `configuration.yaml`, plak de code dan daar. Staat er al een regel `template:` of `sensor:`, zet de nieuwe regels dan daaronder en herhaal die eerste regel niet. Controleer daarna de configuratie bij **Hulpmiddelen > YAML**.

## Bestanden, en wat je moet vervangen

| Bestand | Waarvoor | Waar plak je het | Vervang of maak |
|---|---|---|---|
| `hoofdstuk_03_huisverbruik_met_batterij.yaml` | Hoofdstuk 3: Sensor *Huisverbruik met batterij* | `configuration.yaml` | `sensor.batterij_vermogen`, `sensor.huisverbruik` (zie `hoofdstuk_03_netvermogen.yaml`) |
| `hoofdstuk_03_netvermogen.yaml` | Hoofdstuk 3: Sensor *Netvermogen*, *Huisverbruik* | `configuration.yaml` | `sensor.stroom_afname`, `sensor.stroom_teruglevering`, `sensor.zonnepanelen_vermogen` |
| `hoofdstuk_04_basisverbruik.yaml` | Hoofdstuk 4: Sensor *Basisverbruik* | `configuration.yaml` | `sensor.huisverbruik` (zie `hoofdstuk_03_netvermogen.yaml`) |
| `hoofdstuk_04_basisverbruik_melding.yaml` | Hoofdstuk 4: Basisverbruik te hoog. Meldt dat er vannacht meer aanstond dan normaal. | nieuwe automatisering | `input_number.basisverbruik_grens`, `notify.mobile_app_telefoon`, `sensor.basisverbruik` (zie `hoofdstuk_04_basisverbruik.yaml`) |
| `hoofdstuk_06_was_op_zon.yaml` | Hoofdstuk 6: Genoeg zon voor de was. Eén melding als de machine klaarstaat en er zon over is. | nieuwe automatisering | `input_boolean.was_staat_klaar`, `notify.mobile_app_telefoon`, `sensor.netvermogen` (zie `hoofdstuk_03_netvermogen.yaml`) |
| `hoofdstuk_07_niet_klaar.yaml` | Hoofdstuk 7: Boiler niet op tijd klaar. Waarschuwt als het vat aan het eind van het vangnet nog verwarmt. | nieuwe automatisering | `notify.mobile_app_telefoon`, `sensor.boiler_vermogen` |
| `hoofdstuk_07_overschot_warm_water.yaml` | Hoofdstuk 7: Sensor *Overschot voor warm water* | `configuration.yaml` | `sensor.boiler_vermogen`, `sensor.netvermogen` (zie `hoofdstuk_03_netvermogen.yaml`) |
| `hoofdstuk_07_vangnet.yaml` | Hoofdstuk 7: Warm water vangnet. Elke dag warm water, ook zonder zon. | nieuwe automatisering | `input_boolean.warm_water_vangnet`, `switch.boiler` |
| `hoofdstuk_07_warm_water_op_zon.yaml` | Hoofdstuk 7: Warm water op zon. Zet de boiler aan bij genoeg overschot en weer uit bij te weinig. | nieuwe automatisering | `input_boolean.warm_water_op_zon`, `input_boolean.warm_water_vangnet`, `sensor.overschot_voor_warm_water` (zie `hoofdstuk_07_overschot_warm_water.yaml`), `switch.boiler` |
| `hoofdstuk_08_opbrengst_controle.yaml` | Hoofdstuk 8: Opbrengst valt tegen. Meldt dat het dak veel minder leverde dan verwacht. | nieuwe automatisering | `notify.mobile_app_telefoon`, `sensor.zon_vandaag` (zie `hoofdstuk_19_zelf_gebruikt.yaml`), `sensor.zonverwachting_vandaag` |
| `hoofdstuk_08_zonverwachting.yaml` | Hoofdstuk 8: Zonverwachting in de ochtend. Vertelt om acht uur of het een dag voor de grote verbruikers is. | nieuwe automatisering | `input_number.goede_zonnedag`, `notify.mobile_app_telefoon`, `sensor.zonverwachting_vandaag` |
| `hoofdstuk_09_auto_op_zon.yaml` | Hoofdstuk 9: Auto laden op zonne-overschot. Start, regelt en stopt het laden. Eén fase, 6 tot 16 ampère. | nieuwe automatisering | `binary_sensor.auto_aangesloten`, `input_boolean.laden_op_zon`, `number.laadpaal_laadstroom`, `sensor.zonne_overschot` (zie `hoofdstuk_09_zonne_overschot.yaml`), `switch.laadpaal_laden` |
| `hoofdstuk_09_zonne_overschot.yaml` | Hoofdstuk 9: Sensor *Zonne-overschot* | `configuration.yaml` | `sensor.laadpaal_vermogen`, `sensor.netvermogen` (zie `hoofdstuk_03_netvermogen.yaml`) |
| `hoofdstuk_10_starts.yaml` | Hoofdstuk 10: Sensor *Warmtepomp draait*, *Warmtepomp starts vandaag* | `configuration.yaml` | `sensor.warmtepomp_vermogen` |
| `hoofdstuk_10_warmtepomp_op_zon.yaml` | Hoofdstuk 10: Warmtepomp half graadje op zon. Verhoogt de thermostaat licht bij overschot en zet hem weer terug. | nieuwe automatisering | `climate.woonkamer`, `input_boolean.warmte_op_zon`, `input_number.normale_temperatuur`, `sensor.netvermogen` (zie `hoofdstuk_03_netvermogen.yaml`) |
| `hoofdstuk_11_airco_op_zon.yaml` | Hoofdstuk 11: Airco op zon. Koelt een warme kamer alleen als er genoeg zon over is. | nieuwe automatisering | `climate.airco`, `input_boolean.airco_door_zon`, `input_boolean.koelen_op_zon`, `sensor.netvermogen` (zie `hoofdstuk_03_netvermogen.yaml`), `sensor.temperatuur_woonkamer` |
| `hoofdstuk_11_ramen.yaml` | Hoofdstuk 11: Ramen open of dicht. Zegt wanneer buiten koeler of warmer wordt dan binnen. | nieuwe automatisering | `notify.mobile_app_telefoon`, `sensor.temperatuur_buiten`, `sensor.temperatuur_woonkamer` |
| `hoofdstuk_11_zonwering.yaml` | Hoofdstuk 11: Zonwering bij hitte. Doek naar beneden bij zon op het raam en warmte binnen. | nieuwe automatisering | `cover.zonwering`, `sensor.temperatuur_woonkamer`, `sensor.wind`, `sensor.zonnepanelen_vermogen` |
| `hoofdstuk_13_batterij_niet_in_auto.yaml` | Hoofdstuk 13: Batterij niet in de auto. Houdt de batterij vast als de auto van het net laadt. | nieuwe automatisering | `input_boolean.laden_op_zon`, `select.batterij_stand`, `sensor.laadpaal_vermogen` |
| `hoofdstuk_14_begrenzen.yaml` | Hoofdstuk 14: Begrenzen als terugleveren geld kost. Zet de begrenzing van de omvormer aan of uit op basis van de prijs. | nieuwe automatisering | `sensor.terugleverprijs` (zie `hoofdstuk_14_terugleverprijs.yaml`), `switch.omvormer_begrenzing` |
| `hoofdstuk_14_terugleverprijs.yaml` | Hoofdstuk 14: Sensor *Terugleverprijs* | `configuration.yaml` | `input_number.terugleverkosten`, `sensor.terugleververgoeding` (zie `hoofdstuk_15_prijzen.yaml`) |
| `hoofdstuk_15_knop_aan.yaml` | Hoofdstuk 15: Laden op prijs weer aan. Zet de knop elke middag klaar voor de nacht. | nieuwe automatisering | `input_boolean.laden_op_prijs`, `input_boolean.laden_op_zon` |
| `hoofdstuk_15_laden_op_prijs.yaml` | Hoofdstuk 15: Auto laden op prijs. Laadt onder je prijsgrens en begint uiterlijk op een vast tijdstip. | nieuwe automatisering | `binary_sensor.auto_aangesloten`, `input_boolean.laden_op_prijs`, `input_boolean.laden_op_zon`, `input_datetime.uiterlijk_laden`, `input_number.prijsgrens`, `number.laadpaal_laadstroom`, `sensor.stroomprijs` (zie `hoofdstuk_15_prijzen.yaml`), `switch.laadpaal_laden` |
| `hoofdstuk_15_prijzen.yaml` | Hoofdstuk 15: Sensor *Stroomprijs*, *Terugleververgoeding* | `configuration.yaml` | `sensor.beursprijs` |
| `hoofdstuk_16_regelaar.yaml` | Hoofdstuk 16: Regelaar voor zonnestroom. Verdeelt het overschot over warm water en auto. | nieuwe automatisering | `binary_sensor.auto_aangesloten`, `input_boolean.laden_op_zon`, `input_boolean.warm_water_op_zon`, `input_boolean.warm_water_vangnet`, `input_select.voorrang`, `number.laadpaal_laadstroom`, `sensor.boiler_vermogen`, `sensor.te_verdelen_zonnestroom` (zie `hoofdstuk_16_te_verdelen.yaml`), `switch.boiler`, `switch.laadpaal_laden` |
| `hoofdstuk_16_te_verdelen.yaml` | Hoofdstuk 16: Sensor *Te verdelen zonnestroom* | `configuration.yaml` | `sensor.boiler_vermogen`, `sensor.laadpaal_vermogen`, `sensor.netvermogen` (zie `hoofdstuk_03_netvermogen.yaml`) |
| `hoofdstuk_17_vocht.yaml` | Hoofdstuk 17: Vochtige kamer. Meldt dat een kamer een hele dag te vochtig is. | nieuwe automatisering | `notify.mobile_app_telefoon`, `sensor.laagste_vocht_logeerkamer` (zie `hoofdstuk_17_vocht_sensor.yaml`), `sensor.vochtigheid_logeerkamer` |
| `hoofdstuk_17_vocht_sensor.yaml` | Hoofdstuk 17: Sensor *Laagste vocht logeerkamer* | `configuration.yaml` | `sensor.vochtigheid_logeerkamer` |
| `hoofdstuk_18_stekker_uit.yaml` | Hoofdstuk 18: Televisie echt uit. Schakelt de stekker uit na een half uur stand-by. | nieuwe automatisering | `sensor.stekker_televisie_vermogen`, `switch.stekker_televisie` |
| `hoofdstuk_19_zelf_gebruikt.yaml` | Hoofdstuk 19: Sensor *Zelf gebruikt vandaag* | `configuration.yaml` | `sensor.teruglevering_totaal`, `sensor.zon_opwek_totaal` |
| `hoofdstuk_23_stille_sensor.yaml` | Hoofdstuk 23: Stille sensor. Meldt elke avond welke belangrijke metingen ontbreken. | nieuwe automatisering | `notify.mobile_app_telefoon`, `sensor.boiler_vermogen`, `sensor.laadpaal_vermogen`, `sensor.netvermogen` (zie `hoofdstuk_03_netvermogen.yaml`) |
| `project_09_weekbericht.yaml` | Project 9: Weekbericht zonnestroom. Zondagavond één bericht met de cijfers van deze week. | nieuwe automatisering | `notify.mobile_app_telefoon`, `sensor.teruglevering_deze_week` (zie `hoofdstuk_19_zelf_gebruikt.yaml`), `sensor.zon_deze_week` (zie `hoofdstuk_19_zelf_gebruikt.yaml`) |
| `project_10_vakantie.yaml` | Project 10: Vakantiestand energie. Zet warm water en laden stil en start alles weer bij thuiskomst. | nieuwe automatisering | `automation.warm_water_vangnet`, `input_boolean.laden_op_zon`, `input_boolean.vakantie`, `input_boolean.warm_water_op_zon`, `input_boolean.warm_water_vangnet`, `switch.boiler` |

Namen die beginnen met `input_` zijn helpers. Die maak je zelf bij **Instellingen > Apparaten en diensten > Helpers**. Staat er *zie* achter een naam, dan maakt dat andere bestand hem.

## Goed om te weten

- Wat er getest is, staat in [TESTSTATUS.md](TESTSTATUS.md). Bijna alles is alleen met nagebootste apparaten getest.
- De regels en prijzen in het boek gelden voor Nederland. Wijzigingen staan op [smartrevolutions.nl/boeken](https://smartrevolutions.nl/boeken).
- Zet nooit wachtwoorden, tokens of je adres in een bestand dat je deelt.

© Smart Revolutions Publishing · [smartrevolutions.nl](https://smartrevolutions.nl)

## Licentie

De voorbeeldcode valt onder de [MIT-licentie](LICENSE): je mag haar vrij gebruiken en aanpassen, zolang de copyrightvermelding erbij blijft. De tekst van het boek valt hier niet onder.
