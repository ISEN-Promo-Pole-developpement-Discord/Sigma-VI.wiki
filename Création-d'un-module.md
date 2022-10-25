Un module est constitué d'un ensemble de fichiers d'interfaces.
- [#keys.json](#keysjson)
- [#tests.json](#testsjson)
- [core.js](#corejs)
- [command.js](#commandjs)
- [mod.js](#modjs])

# #keys.json

Ce fichier JSON à pour but de guider le gestionnaire de requêtes vers le bon module.
Il associe chaque clé à une valeur de 0 à 100, qu'on peut se représenter comme le pourcentage de chances que si la clé est présente dans une requête, c'est que cette requête concerne le module courant.

> ***Par exemple :***
> #keys.json du module planning.
> ```json
>{
>    "planning":100,
>    "cours":100,
>    "agenda":100,
>    "edt":70,
>    "ent":70,
>    "evenement":70,
>    "prochain":30,
>    "salle":10,
>    "amphitheatre":30,
>}
>```
> Si ma requête contient "planning", comme par exemple "planning de la semaine", on peut être sûr à 100% du fait que c'est bien du module planning qu'on parle, donc on as *"planning":100* dans le #keys.json du module planning.
> Le terme "prochain" par contre, pourrais être utilisé dans un autre contexte. On lui associe donc un poids plus faible.
>
> Ainsi, quand une requête comme "prochain cours" sera traitée, le module obtiendra un score de 130 (prochain:30, cours:100) est sera sélectionné pour traiter la requête.

On essayera de supporter un maximum de termes qui peuvent être utilisés dans notre module, tout en limitant au maximum les termes génériques pour éviter les faux positifs. Il faut également prendre en compte le système d'autocorrection qui associera un score aux mots qui ressemblent à plus de 60% à un élément de requête, proportionnellement à la similarité.

# #tests.json

Le fichier JSON #tests.json doit contenir une liste de requêtes qui **doivent** être traiter par le module courant.
Au lancement, Sigma vérifie son système de redirection de requêtes avec ces tests, et notifie si un test serait assigné au mauvais module avant de se bloquer.

Il est donc important de renseigner un maximum de requêtes de tests afin de garantir la robustesse du système de traitement des requêtes.
> ***Par exemple :***
> #test.json du module planning.
> ```json
>{
>    "Quand est mon prochain cours d'electronique avec Mme Gadenne ?",
>    "Quand est mon prochain cours de mathématiques avec M. MARIE ?",
>    "Cours de la journee",
>    "Cours jeudi 15 mai",
>    "Planning de la semaine",
>    "Planning de la journee",
>    "planning",
>    "cours",
>    "!cours",
>    "!planning",
>    "?cours",
>    "?planning",
>    "cours demain",
>    "cours lundi",
>    ...
>}
>```
> Si un seul de ces éléments de renvoie pas au module planning, une erreur sera émise.

Les tests ne sont pas sensibles à la case et les accents/ponctuations sont ignorés.

# command.js

Commands.js sert d'interface pour la création et le traitement des Slash Commands du module. 

> Command.js exporte un couple : [SlashCommandBuilder](https://discord.js.org/#/docs/builders/main/class/SlashCommandBuilder), async execute(interaction)
> - [Pour en savoir plus sur cette méthode de gestion de modules.](https://discordjs.guide/slash-commands/response-methods.html#command-response-methods)
> - [Exemple de command.js fonctionnel](https://github.com/ISEN-Promo-Pole-developpement-Discord/Sigma-VI/blob/production/bot/requests/modules/planning/command.js)

Command.js doit transformer les entrées en Slash Commands pour les rendre compatibles avec les entrées du CORE.