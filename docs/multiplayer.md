# Multiplayer zonder eigen server

Zo maken we telefoonspellen waarin iedereen meedoet via een QR-code, zonder app, account of eigen server. Stiekem en Botst! werken zo. Dit document legt het principe vast, zodat een nieuw spel het in één keer goed doet.

**Snel beginnen:** kopieer het blok `createNet` uit [`multiplayer-sjabloon.html`](multiplayer-sjabloon.html) ([live](https://tommyseijkens.github.io/docs/multiplayer-sjabloon.html)). Dat is een werkend voorbeeld: een gedeelde teller, met host-overname en verbindingsbolletjes.

---

## Het principe in vijf regels

1. **Elke telefoon verbindt met drie openbare MQTT-servers tegelijk**, via beveiligde websockets.
2. **Elk bericht gaat via alle verbonden servers.** Wat dubbel binnenkomt, wordt weggefilterd.
3. **Eén telefoon is de host.** Die houdt de stand van het spel bij en stuurt hem rond. De rest stuurt alleen acties ("ik tik", "mijn antwoord is…").
4. **De host kan iedereen zijn.** Valt hij weg, dan neemt de volgende speler het automatisch over.
5. **De stand wordt 'bewaard' op de server** (retained message), zodat nieuwkomers hem meteen krijgen.

## Waarom zo, en niet rechtstreeks tussen telefoons

Stiekem begon met rechtstreekse verbindingen tussen telefoons (WebRTC via PeerJS). Dat ging mis zodra spelers op verschillende netwerken zaten. Een collega bleef hangen op "Spel zoeken…", en een vierde speler kwam er niet in. Rechtstreekse verbindingen lopen vast op de router-afscherming (NAT) van mobiele en zakelijke netwerken. De oplossing daarvoor, een TURN-doorgeefserver, vraagt een account.

Via een doorgeefserver maakt het netwerk niet uit. Elke telefoon maakt alleen een uitgaande websocketverbinding, net als een gewone website.

## De servers

| Naam | Host | Poort | Pad | Inloggen | Opmerking |
|---|---|---|---|---|---|
| EMQX | `broker.emqx.io` | 8084 | `/mqtt` | – | Wereldwijd cluster, meestal snel |
| HiveMQ | `broker.hivemq.com` | 8884 | `/mqtt` | – | Soms wisselvallig, heeft een limiet op het aantal verbindingen |
| shiftr.io | `public.cloud.shiftr.io` | **443** | `/` | `public` / `public` | Komt door strenge netwerken |

- **Altijd minstens één server op poort 443.** Werkwifi en sommige omgevingen laten alleen 443 door. Poorten als 8084 en 8884 worden daar geblokkeerd.
- **Alle drie zijn gratis testdiensten,** zonder garantie. Door ze tegelijk te gebruiken maakt het uitvallen van één of twee niet uit.
- **Het zijn openbare servers.** Wie de topicnaam kent, kan meelezen. Stuur dus niets gevoeligs, en koppel geheime antwoorden niet aan namen in berichten die iedereen ziet.
- Wil je meer zekerheid, neem dan een gratis eigen server (bijvoorbeeld EMQX Cloud of HiveMQ Cloud) en voeg die toe aan de lijst.

## Topics

Per kamer twee topics, met een vast voorvoegsel per spel en versie:

```
<spel>/<versie>/<KAMERCODE>/s   stand van het spel, verstuurd door de host, retained
<spel>/<versie>/<KAMERCODE>/c   berichten van spelers aan de host
```

Voorbeelden: `stiekem-tsg/v3/BFNJ/s`, `botst-tsg/v1/KXPT/s`.

- Verhoog de versie als het berichtformaat verandert. Dan praten oude en nieuwe versies niet langs elkaar heen.
- Alle telefoons abonneren op `/s`. **Alleen de host** abonneert op `/c`, zodat antwoorden niet bij andere spelers binnenkomen.

## Berichten

**Stand** (host → iedereen, op `/s`, retained, QoS 1):

```js
{ room:'BFNJ', gen:0, hostId:'k3j9…', seq:57, ts:1764881234567,
  players:[{id, name, j, on, seen}], jn:4,
  /* ...alles wat het spel nodig heeft... */ }
```

| Veld | Betekenis |
|---|---|
| `gen` | Generatie: gaat één omhoog bij elke host-overname |
| `hostId` | Id van de telefoon die nu host is |
| `seq` | Volgnummer, gaat omhoog bij elke verzonden stand |
| `ts` | Tijdstip van verzenden (klok van de host) |
| `players[].j` | Volgorde van binnenkomst; bepaalt wie de volgende host wordt |
| `players[].on` | Nog aanwezig (laatste teken van leven < 9 s geleden) |

**Actie** (speler → host, op `/c`, QoS 1):

```js
{ t:'ans', from:'k3j9…', mid:'q8xw2…', /* ...gegevens van de actie... */ }
```

- `t` is het soort bericht. Vaste soorten: `hello` (met `name`), `ping` (elke 2 s), `bye` (bij weggaan, ook ingesteld als *will message*, zodat de server hem verstuurt als de verbinding wegvalt).
- `from` is de id van de afzender, `mid` een uniek berichtkenmerk.

> **Valkuil (echt gebeurd):** in Stiekem heette het kenmerk eerst `x`, net als het veld met de tekst van een ingestuurde vraag. Het kenmerk overschreef de vraag, en spelers zagen vragen als "5yqv6wkdrp". **Gebruik voor het kenmerk een naam die het spel nooit gebruikt (`mid`), en voeg het toe aan een kopie van het bericht.**

## Dubbele berichten wegfilteren

- **Acties:** onthoud elke `mid` een minuut lang. Komt hij nog een keer binnen (via een andere server), negeer hem dan.
- **Stand:** accepteer een stand alleen als hij *nieuwer* is dan wat je al hebt:

```js
const newer=(a,b)=>!b ? true
  : a.gen!==b.gen ? a.gen>b.gen          // nieuwere generatie wint
  : a.hostId!==b.hostId ? a.hostId<b.hostId   // twee hosts tegelijk: laagste id wint
  : a.seq>b.seq;                          // zelfde host: hoger volgnummer
```

## De host

- **De host verwerkt alle acties** en stuurt na elke wijziging de nieuwe stand rond. Daarnaast stuurt hij **elke 2 seconden een hartslag**, ook als er niets verandert.
- **De host zet spelers op afwezig** als hij 9 seconden niets van ze hoort.
- **De host verwerkt zijn eigen acties direct,** niet via de server.
- **Houd de stand klein.** Lijsten die alleen de host nodig heeft, zoals al gebruikte vragen, bewaar je lokaal en niet in de stand.
- **Tijd:** stuur de *resterende* tijd mee (`left` in ms), niet een tijdstip. Elke telefoon rekent dat om naar zijn eigen klok.

## Host-overname

Een speler die meer dan **6 seconden** geen nieuwe stand heeft gezien, gaat ervan uit dat de host weg is:

1. **Bepaal je plek in de rij.** Neem alle aanwezige spelers behalve de oude host, gesorteerd op binnenkomst (`j`).
2. **Wacht `plek × 5 s`.** De eerste in de rij neemt meteen over, de tweede pas als na 5 seconden nog steeds niemand het heeft gedaan, enzovoort.
3. **Neem over:** start als host met de laatst bekende stand, `gen = oude gen + 1`, en zet de oude host op afwezig.
4. **Meldt zich een nieuwere stand** (volgens `newer`), dan stopt een host meteen en wordt hij gewone speler. Zo lost het zichzelf op als er per ongeluk twee hosts zijn, of als een oude host uit slaap ontwaakt.

**Voorzorgen tegen een te vroege overname:**

- **Netwerk:** neem pas over als je verbinding al minstens 2,5 seconden staat. Na het herverbinden komt de bewaarde stand namelijk meteen binnen.
- **Slaapstand:** neem niet over binnen 5 seconden nadat het scherm weer aan ging. Timers lopen in de achtergrond trager, dus de "stilte" kan schijn zijn.

**Acties die verloren kunnen gaan:**

- Spelers sturen een actie opnieuw als ze hem niet terugzien in de stand. Stiekem stuurt bijvoorbeeld een antwoord opnieuw als de speler niet in `answered` staat.
- Een nieuwe host leegt zulke lijsten bij de overname, zodat iedereen ze opnieuw opstuurt.
- Geef de nieuwe host wat extra tijd op een lopende timer (Stiekem: minstens 12 s), zodat iedereen kan bijkomen.

## Kamer maken en meedoen

**Kamercode:** 4 medeklinkers (`BCDFGHJKLMNPQRSTVWXZ`), zodat er geen woorden ontstaan. Dat geeft 160.000 mogelijkheden.

**Nieuwe kamer:**

1. Verbind en wacht 1,5 s.
2. Staat er op die code een stand van minder dan een uur oud, kies dan een andere code.
3. Is er een oudere stand, begin dan op `gen = oude gen + 1`, zodat jouw stand wint.

**Meedoen:**

1. Verbind en wacht op de stand.
2. Is de stand ouder dan 90 s, dan is de kamer verlaten: "niet gevonden".
3. Geen stand binnen 8 s na verbinden: ook "niet gevonden".
4. Geen enkele server bereikbaar: toon "geen verbinding" met de tip om 4G of 5G te proberen.

**Verder:**

- **Link en QR-code:** `https://…/spel/#KAMERCODE`. Wie scant, landt op een scherm met de code al ingevuld en hoeft alleen een naam te typen.
- **Id per tabblad in `sessionStorage`.** Ververst iemand de pagina, dan herkent de host hem en blijft zijn score staan.

## Verbindingsstatus tonen

- Laat **één bolletje per server** zien. Groen betekent verbonden, geel knipperend verbonden maar geen update van de host (overname bezig), donker niet bereikbaar.
- Tik op de bolletjes voor details: per server de status, wie host is, en hoe lang geleden de laatste update kwam.
- Dit maakt problemen bij spelers meteen zichtbaar.

## Testen

**Lokale servers** (vervangen de openbare tijdens het testen):

```js
// broker.js — npm i aedes@0.51.3 websocket-stream@5.5.2
const http=require('http'),ws=require('websocket-stream');
for(const port of [9001,9002]){
  const aedes=require('aedes')(),srv=http.createServer();
  ws.createServer({server:srv},aedes.handle);
  srv.listen(port,'127.0.0.1');
}
```

Open het spel met `?b=127.0.0.1:9001,127.0.0.1:9002`. Dan gebruikt het die servers in plaats van de openbare. Voeg een poort toe waar niets draait (bijvoorbeeld `,127.0.0.1:9999`) om een server te simuleren die uitvalt.

**Scenario's die altijd moeten slagen** (met Playwright, één browsercontext per speler):

- 7+ spelers in de lobby, op alle telefoons dezelfde spelerslijst
- een volledig potje uitspelen, met kloppende tellingen
- de host sluit zijn tabblad midden in een ronde → overname, en al gegeven antwoorden blijven
- de host bevriest (`setTimeout(()=>{while(true){}},50)`) → overname
- een nieuwkomer stapt in na een overname
- één server onbereikbaar
- acties van een *gewone* speler (niet de host) komen goed door, want de host gebruikt een andere route

## Botst! en Stiekem naast elkaar

| | Stiekem | Botst! |
|---|---|---|
| Servers | EMQX, HiveMQ, shiftr.io (443) | EMQX, HiveMQ |
| Wie is host | Volgorde van binnenkomst, met generaties | Laagste id onder de aanwezige spelers ("scheidsrechter") |
| Acties | Naar de host via `/c` | Taps via `/t`, aanwezigheid via `/p` |

Nieuwe spellen volgen de Stiekem-aanpak uit dit document. Die is het best getest, met host-overname tijdens een ronde, late nieuwkomers en uitvallende servers. Het sjabloon gebruikt deze aanpak ook.

## Variant zonder host: een lijst die dagen blijft staan

Een spel met een host werkt alleen zolang er steeds iemand zijn scherm aan heeft. Voor iets waar mensen af en toe hun telefoon voor pakken, zoals de ranglijst van [Bollenbaas](../bollenbaas/index.html), is er een variant zonder host. De servers zijn dezelfde.

- **Eén bewaard bericht per deelnemer:** `<spel>/<versie>/<CODE>/p/<id>`, retained, QoS 1. Iedereen abonneert op `<spel>/<versie>/<CODE>/p/+`.
- **Samenvoegen in plaats van overschrijven.** Elke oliebol heeft een eigen id en wordt opgeteld. Wissen is een vlaggetje dat blijft staan. De nieuwste naam wint. De volgorde van binnenkomst maakt dus niet uit, en offline toevoegen kan gewoon.
- **Elke telefoon bewaart de hele lijst** in `localStorage`. Mist een server iets of is hij leeg, dan vult de eerste telefoon die opent hem aan, na een korte willekeurige wachttijd.
- **Opnieuw verbinden na slaapstand.** Verbindingen gaan dan vaak stil dood.
- **Id in `localStorage`,** niet per tabblad. Wie zijn gegevens kwijt is, tikt op zijn eigen naam en gaat verder.
- **Code van 5 medeklinkers,** omdat lijsten langer blijven bestaan.

Niet geschikt voor geheimen of voor spellen waarin iemand moet beslissen wie eerst was. Gebruik daarvoor de aanpak met een host.
