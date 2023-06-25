# INTRODUCCIÓ
En aquesta pràctica, hem hagut d'implementar en _Phaser.io_ el **_Memory_** que haviem mig treballat en _JavaScript_. 

El repte no ha estat solament en fer aquest canvi de llenguatge, també hem hagut d'implementar noves funcions al joc. Els exemples més clars són: la creació d'un mode nou de joc infinit (Mode 2), realitzar un sistema de guardar de les partides i la creació d'un rànquing dels majors puntatges d'aquest nou mode de joc.


***
# DESCRIPCIÓ DEL DISSENY DEL JOC
Aquest joc té dos modes de joc:

El **Mode 1** és una partida de _Memory_ tradicional. Segons de la forma en la que vulguem jugar, podem ajustar en l'apartat d'opcions, la dificultat i/o el nombre de cartes, (la dificultat consisteix en quants segons es mostren les cartes al jugador abans de començar la partida). 
Per la resta és tot com de costum, el jugador ha de triar dues cartes iguals. En cas de que ho siguin, aquestes es mantindran boca-munt i es guanyaran punts; pel cas contrari, les cartes tornaran a la seva posició inicial, i se'ns restaran punts.

En el **Mode 2**, l'inici és igual al mode anterior, no obstant, la dificultat augmenta a cadascun dels nivells  que es van succeïnt. Per a entendre-ho, aquest tindrà nivells infinits. A cada nivell que augmenti, es dificultarà en nombre de cartes i en nombre de combinacions.

***
# DESCRIPCIÓ DE LES PARTS MÉS RELLEVANTS DE LA IMPLEMENTACIÓ 
Sota el meu parer, les parts més rellevants de la implementació són 3, seguidament descriuré els mètodes utilitzats per a solventar cada una d'elles:

**Mode 2**: Aquest nou mode de joc, a l'haver de crear nivells com qui diu, infinits, he realitzat la tasca gràcies a _SetTimeout_, a "this.xxx" i a l'increment de variables en casos donats.

**Rànquing**: Per a la realitazció del rànquing m'ha sigut clau utilitzar **sessionsStorage** i **localStorage**, que he situat al fitxer de _JavaScript_ "Load". A més a més dels Storage. per a carregar correctament les puntuacions, he hagut de situar 2 **loadpage** en el codi, un cridant a carregar el mode de joc 1 i l'altre cridant a carregar el mode de joc 2.

**Guardar/carregar partida**: Per a permetre conseguir aquesta opció per al jugador, hem creat un botó (un en cada dels dos modes) que permet guardar la partida. En fer clic al botó, es guarden les dades rellevants del joc en l'objecte partida. Seguidament, s'emmagatzema aquest objecte en l'array _arrayPartides_, que es guarda en l'emmagatzematge local (_localStorage_).

***
# CONCLUSIONS I PROBLEMES TROBATS
Per concloure el document, vull destacar que li he dedicat un bon sumatori d'hores al treball, i que tot i que no estigui de 10, (en faltar-li algunes coses concretes com les opcions del Mode 2) estic bastant satisfet de tot plegat.

Un petit _bug_ que de tant en tant succeïx, és que a vegades al clicar per a jugar al Mode 1, la pantalla es queda congelada en negre i s'ha d'esperar uns segons o inclús refrescar la pàgina perquè es carregui tot correctament. Com he dit anteriorment, això succeeix molt de tant en tant, però trobava necessari comentar-ho.

Pel que fa a les cartes, i interpretant l'enunciat de forma pròpia, he triat no col·locar les pròpies cartes del _Memory_ de forma completament horitzontal com havíem fet en classes anteriors, ja que al no especificar-ho explícitament, i a l'agradar-me més la manera de mostrar-les en dos nivells diferents, he pres aquesta decisió.

El rànquing només engloba les puntuacions del Mode 2, ja que segons la meva lògica, en el Mode 1, a l'haver un sol nivell i una puntuació màxima de 100 punts, li treuria espai i visiblitat a les puntuacions realment importants, que són les que es poden elevar en nombres extremadaments alts.

En les diverses pantalles del joc, tant en Mode 1 com en Mode 2, volia col·locar un botó de "Tornar" per tenir una altre forma de sortir del joc, no obstant, el botó es situa per darrera de la pantalla que es forma per al joc, impedint així el seu funcionament. 

Finalment, he estat fent en el treball en una pantalla de grans dimensions, tanmateix, ara en executar-ho de forma ràpida en el portàtil, al ser una pantalla més petita, es veu tota la composició de la pantalla més apretada i compacta. En els primers nivells no ha d'haver-hi problema, encara que, en el Mode 2, en sumar ja uns quants nivells, pot haver sol·lapacions d'elements.