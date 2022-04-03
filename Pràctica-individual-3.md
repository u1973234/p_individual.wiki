He llegit la pràctica i he creat les issues corresponents. 

Després he descarregat el codi de teoria i enllaçat amb el menú principal a la pràctica 2. 

Després hem vaig possar a mirar de com enllaçar les opcions del menú amb el joc i, replicant el codi ja existent on es feia en altre cas, vaig poder aprendre a utilitzar el localStorage.

Vaig aplicar el número de cartes al created de game, canviant el dos que ve per defecte per la possible nova configuració.

Després vaig saltar directament a aplicar la dificultad, fent tres returns a la funció que retorna la puntuació amb restes que varien segons la dificultad.

Finalment i on he tingut més problemes, ha estat mostrar les cartes al principi de la partida. Vaig probar de cridar de diferents formes i en diferents llocs del codi la funció que dona la volta a les cartes amb el setTimeout(). El problema que més difícil hem va costar detectar va ser confondre game.items.lenght amb game.items.length. 

Finalment vaig deixar la crida fora del game i totalment funcional.

Com a conclusió puc dir que és una forma directa de comprendre el codi donat a classe de javaScript i experimentar amb ell. Personalment, hem costa entendre codi d'altres persones i també m'ha ajudat a millorar això.