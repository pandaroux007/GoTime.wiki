![GoTime en mode clair](https://github.com/pandaroux007/GoTime/blob/main/screenshots/gotime-light-screenshot.png)

# Lancer un décompte
Pour lancer un décompte avec *GoTime*, entrez le temps que vous souhaitez démarrer dans les deux `spinbox`\* "minutes" et "secondes" puis cliquez sur le bouton "*LANCER*".
# Mettre en pause
Vous pouvez utiliser le bouton PAUSE pour stopper temporairement le décompte (il n'y a pas de *timeout*, le temps restera en pause jusqu'à ce que vous fermiez le logiciel ou que vous relanciez le décompte)
# Arrêter un décompte
Si vous souhaitez arrêter le défilement du temps pendant le décompte, vous pouvez utiliser le bouton "*ARRÊTER*". **Cela n’effacera pas le contenu des entrées**, vous pouvez relancer votre temps depuis le début en cliquant à nouveau sur le bouton "*LANCER*".

> [!NOTE]
> - Vous ne pouvez pas lancer de décompte de plus de 3h (limite volontaire).
> - Vous ne pouvez pas lancer de décompte inférieur à 5s (limite volontaire).
> - Le bouton pause, une fois pressé, est désactivé pour 1s (pour éviter [ce bug](https://github.com/pandaroux007/GoTime/commit/e87b53fc12380cf8595042885256123ced4ed9ae)). Une fois la seconde écoulée, vous pouvez à nouveau mettre en pause ou relancer un décompte.
> - Vous ne pouvez rentrer que des chiffres dans les deux `spinbox`\* (les entrées).

> [!TIP]
> \* Une `spinbox` est un widget `tkinter`, qui ressemble à une entrée (une barre de saisie) avec des flèches à droite pour augmenter ou diminuer sa valeur si c'est un nombre.