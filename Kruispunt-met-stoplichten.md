# Het Kruispunt
Het kruispunt bestaat uit 5 verschillende stoplichten. Vier van deze lopen altijd in een loop. Ook zijn er twee knoppen, eentje is voor de voetgangers, en eentje is voor de buslijn. Als de knop voor de buslijn ingedrukt word, word de loop gelijk gestopt, en het onderste stoplicht wordt op groen gezet. Dit betekent dat de bus van boven aan komt, en rechtdoor kan rijden, na een paar seconden gaat dat stoplicht weer op rood en gaat de loop verder waar het was. Als de knop voor de voetgangers ingedrukt wordt, dan wacht het programma totdat de loop van de normale stoplichten compleet voorbij is, en pauzeert daarna de loop, om zo het voetgangers stoplicht aan te zetten. Hierna gaat de loop weer verder bij het begin

## De code
### Het opstarten
De code is erg simpel. Als het programma opstart, dan worden alle groene leds uit gezet, en de rode leds worden aan gezet. Ook worden er twee 'attachInterrupt' commando's uitgevoerd, deze zorgen ervoor dat er een interrupt aan de code toegevoegd word. Deze interrupts zijn constant aan het checken of er een signaal door een pin binnen komt, dit signaal komt dus binnen door een van de knoppen in te drukken.

### De Interrupts
Wanneer het programma word opgestart worden er dus twee interrupts toegevoegd aan de code. Met het commando waarmee we de interrupt toe voegen, word gelijk aangegeven welke pin de Interrupt moet checken, hierdoor hoef je dus geen digitalRead commando te gebruiken. 
Als de interrupt een Input van de aangegeven pin detecteert, word een variabele naar 1 omgezet. Van deze variabele maakt de loop gebruik, en kan de loop zo zien of er een knop ingedrukt is.

### De loop
In de loop worden alle 4 stoplichten geschakeld. De boven gedefinieerde stoplichten gaan als eerste aan, daarna de rechter stoplichten, dan de onderste stoplichten, en als laatste de linker stoplichten.
 
Tussen elke schakeling van stoplichten zit er een if-else commando dat kijkt of het 'busRequest' variabele 1 is. Als het busRequest variabele 1 is dan word de busCycle geactiveerd, en worden alle stoplichten uitgeschakeld, en word het onderste stoplicht op groen gezet zodat de bus door kan rijden. Daarna word busRequest word op 0 gezet en gaat de stoplicht-cyclus weer verder.

Aan het einde van de loop zit er nog een if-else commando, en deze checkt of het 'walkRequest' variabele 1 is, als deze 1 is dan word de walkCycle uitgevoerd. In deze cycle word het aparte voetgangersstoplicht op groen gezet, en daarna weer uit. Als deze volledige cycle uitgevoerd is word walkRequest weer op 0 gezet en begint de loop weer opnieuw.

## pinout van de stoplichten!
[stoplichten pinout](https://raw.githubusercontent.com/Alberdingk-Thijm-College/4-vwo-arduino-2018-2019-sweder-thijmen/master/vwo4%20stoplichten%20pinout%20Thijmen%20%26%20Sweder.png)

toen we de pinout maakten probeerden we het zo mooi mogelijk te maken zodat het niet alle draden door elkaar gaan en je niet meer weet welke draad waar naartoe gaat, daarom zijn de draden buiten het breadbord gemaakt. Ook de draadkleuren hebben we geordend,  de rode Ledjes hebben rode draden en de groenen Ledjes hebben groene draden, de draden voor de knoppen zijn blauw en de stroomaanvoer is geel en de aarding is oranje. Zo vonden wij dat het draden makkelijker uit elkaar te houden zijn.