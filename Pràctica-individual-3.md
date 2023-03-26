Aquesta pràctica ha estat realitzada amb algún que altre incovnenient. El botó que redireccioni a l'index de dins de pi_3, ha estat fet sense problemes, no obstant, que el botó de d'exit tornés a l'index anterior (exterior) no he estat capaç de realitzar-ho, tot i adjuntar el mateix codi que la setamana passada, on sí que ho vaig aconseguir. 
La resta de tasques sol·licitades, han estat complertes amb èxit.

En el cas del nombre de cartes, perquè la variable "num_cards" tingui en compte el nombre de cartes configurat a les opcions, hem de passar aquest valor a través d'una propietat de dades en lloc de deixar-lo fix a 2. Per fer això, podem afegir una nova propietat anomenada "num_cards_options" " i assignar-li un valor per defecte de 2, que s'utilitzarà al mètode "created" per establir el nombre de cartes.


Per a que les cartes estiguin correctes i desrpés es donin la volta, he afegit un setTimeout en la funció created perquè, després d'1 segon, les cartes es posin en l'estat "back". Per fer-ho, he modificat el valor de la propietat texture de cada objecte a l'array current_card al moment de la creació del joc, perquè en comptes de ser "back" sigui la imatge corresponent a la carta en qüestió. Després de l'espera de 1 segon, els valors.

I ja per concloure, respecte a la dificultat, he creat una variable nomenada "difficulty" amb 3 opcioons, "easy","normal","hard", juntament amb diverses constants relacioandes que he anat associant.