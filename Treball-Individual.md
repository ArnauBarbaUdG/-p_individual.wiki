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

**Mode 2**: 

**Rànquing**: Per a la realitazció del rànquing m'ha sigut clau utilitzar **sessionsStorage** i **localStorage**, que he situat al fitxer de _JavaScript_ "Load". A més a més dels Storage. per a carregar correctament les puntuacions, he hagut de situar 2 **loadpage** en el codi, un cridant a carregar el mode de joc 1 i l'altre cridant a carregar el mode de joc 2.

**Guardar/carregar partida**: Per a permetre conseguir aquesta opció per al jugador, hem creat un botó (un en cada dels dos modes) que permet guardar la partida. En fer clic al botó, es guarden les dades rellevants del joc en l'objecte partida. Seguidament, s'emmagatzema aquest objecte en l'array _arrayPartides_, que es guarda en l'emmagatzematge local (_localStorage_).

***
# CONCLUSIONS I PROBLEMES TROBATS