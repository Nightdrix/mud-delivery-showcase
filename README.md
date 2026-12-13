# Mud Delivery

*Een offroad-rijspel over modder, lieren en zware wagens, gemaakt in Unity 6.*
*An offroad driving game about mud, winches and heavy vehicles, built in Unity 6. The project is in Dutch; an English summary is at the bottom.*

![Oude klinkers tussen natte wei en modderbak op het Testterrein](beelden/weide-en-klinkers.jpg)

Je brengt vracht en hulp door bos, wei en modder. Wegen zijn er nauwelijks. Je kiest je wagen, je route en je uitrusting. De lier is het allerlaatste redmiddel.

**Stand:** build 43 (13 december 2026). Het spel is speelbaar. Na elke speelronde komt er een nieuwe lijst met verbeterpunten; nu wordt aan de punten van build 43 gewerkt.

---

## Wat er nu in zit

### Modder die meegeeft
- De grond vervormt onder de banden: zode, zand, klei, grind, kinderkopjes en asfalt reageren elk anders.
- Sporen blijven liggen, lopen vol water en worden dieper als je blijft spinnen.
- Gras kan stukgereden worden: eerst drassig, dan modder.
- Waden door water, met ontluchters, een boeggolf en motoren die kunnen verzuipen.

### Acht wagens, elk met een eigen rol
- Jeep (kort en lang), pick-up en servicewagen: verkennen en redden.
- Een lichte DAF-vrachtwagen (4x4), ook in een lange uitvoering: het werkpaard.
- Een 6x6-bergingstruck voor het zware werk en hoog water.
- Een trekker, en een aanhanger.

Elke wagen heeft een eigen aandrijflijn: koppeling, versnellingsbak, verdeelbak, sperren en banden per as. Je kunt hem ook slopen: een bak die verspant, een motor die oververhit raakt, een koprol met schade.

![Een jeep op een zijhelling van 36 graden, met de hellingmeter rechtsboven](beelden/jeep-op-zijhelling.jpg)

### Lieren en slepen
- Een liertrommel met lagen, warmte en een accu, en een kabel die kan breken.
- Bomen kunnen dienen als lieranker. Ze kunnen ook knakken als je te hard trekt.
- Je kunt een andere wagen als anker gebruiken of slepen.

### Een wereld om in te rijden
- Een **Testterrein** met secties voor elke grondsoort.
- **Bosparcours**, **Bergpad** en **Rivierdal**, een dal van 512 m met wegen en bruggen.
- **De Veluwe**: een gegenereerd land van 2 bij 2 km, met heide, stuifzand, beekjes, dorpjes en omgewaaide bomen.
- Dag en nacht, regen, mist, zonnestralen en koplampen.
- Wind, vogels, regen op het dak en een gesynthetiseerd dieselgeluid per motor.

### Spelen
- Opdrachten in een open wereld: vracht rijden en gestrande wagens bergen.
- Je verdient euro's en koopt onderdelen: banden, lift, bumpers, beschermplaten, een dakrek en een hellingmeter.
- Garage en werkplaats om te repareren.
- Cockpitstand met een bestuurder die echt aan de knoppen zit.
- Samen spelen op LAN.
- Mods voor wagens, grond en objecten.
- Nederlands en Engels.

![De winkel en het dashboard van de jeep](beelden/winkel-en-dashboard.jpg)

---

## Hoe het gemaakt wordt

Dit is een hobbyproject. Het spel wordt gebouwd met een team van AI-agents ([Claude Code](https://claude.com/claude-code)), elk met een eigen vak:
- rijfysica en modder;
- levels;
- licht en lucht;
- 3D-modellen;
- winkel;
- menu;
- motorgeluid.

Een manager-agent verdeelt het werk en controleert elke wijziging voordat die in het spel komt. Dat gebeurt met vaste proeven: met een functie uit moet alles bit voor bit gelijk blijven aan wat er al was. Nieuwe dingen komen eerst alleen op het Testterrein.

De code zelf is niet openbaar. Deze pagina laat zien hoe het ervoor staat.

---

## English summary

**Mud Delivery** is a hobby offroad driving game in Unity 6. Ground deforms under the tyres, and every soil type behaves differently. It has eight vehicles with a full drivetrain that can be damaged, a winch with drum layers and cable breaks, and levels up to a generated 2 × 2 km Dutch heathland. Current state: build 43 (December 2026), playable, improved after every playtest round. It is built by a team of AI agents (Claude Code), coordinated by a manager agent. The source code is private; this page shows the progress.
