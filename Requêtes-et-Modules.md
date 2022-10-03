
# Table Des matières

*Sigma supporte des "modules", des supports modulaires permettant d'accéder à des APIs, des informations ou autres informations à l'aide de commandes discord ou de requêtes en langage naturel type *"@Sigma, donne-moi mon planning de la semaine"*.*
*Pour en savoir plus sur les [slash commandes discord 🔗](https://support.discord.com/hc/fr/articles/1500000368501-Slash-Commands-FAQ)*

1. **[Utilisation en langage naturel](#utilisation-en-langage-naturel)**
- [Lancer une requête](#lancer-une-requête)
- [Modifier une requête](#modifier-une-requête)

2. **[Modules actifs](#Modules-actifs)**
- [Planning](#Planning)
- [Associations](#Associations)

# Utilisation en langage naturel

## Lancer une requête

### Message privé

Le système de requêtes en langage naturel de Sigma fonctionne parfaitement en message privé.
On notera que les commandes n'y sont pas active.

On pourra simplement envoyer "donne-moi le planning de la semaine", et Sigma prendra en compte la requête.

### Mention

#### "@Sigma"

Mentionner sigma dans un message lui fera traité celui-ci comme une requête.
*Exemple : "@sigma planning"*

#### "Sigma,"

Afin de ne pas confondre les adresses directes et les discussion à propos de Sigma, celui-ci ne prend en compte qu'un nombre limité de mentions en langage naturel.
Sont notamment supportés :
- "Sigma ! Donne-moi mon edt."
- "Sigma, quel temps fait-il ?"
- "Sigma ? Ping"

> *Certains modules cités ne sont pas encore fonctionnels."*

### Réponse

En répondant à un message en mentionnant "@Sigma", celui-ci traitera le message cité comme une requête.

## Modifier une requête

Vous avez fait une faute de frappe, ou oublié de mentionner Sigma ?
Plutôt que de réécrire votre requête, modifiez votre message (raccourcis flèche du haut sur ordinateur).
Dès que vous validerez votre modification, Sigma supprimera sa réponse et vous en renverra une nouvelle à jour.

# Modules actifs

[Planning](#Planning) / [Associations](#Associations)

## Planning
**"Planning" est le module le plus utilisé de Sigma.** Il permet d'accéder aux emplois du temps disponibles sur l'API de l'ISEN.

### Commandes
La commande **/planning** possède un ensemble de sous-commandes.

#### /planning date
*Affiche les évènements pour une date donnée.*

| **Argument** | **Description** |
|---|---|
| date | chaîne de caractères précisant la date, "aujourd'hui" par défaut |
| cible | nom, prénom et/ou mention de l'utilisateur cible, par défaut l'utilisateur émetteur |

---

#### /planning week
*Affiche les évènements de la semaine donnée.*

| **Argument** | **Description** |
|---|---|
| date | chaîne de caractères précisant la date d'un des jours de la semaine cible ou un indicateur relatif ("next/prochaine" pour la semaine prochaine), "aujourd'hui" par défaut |
| cible | nom, prénom et/ou mention de l'utilisateur cible, par défaut l'utilisateur émetteur |

---

#### /planning next
*Affiche le prochain évènement à venir.*

| **Argument** | **Description** |
|---|---|
| recherche | permet de préciser une matière, un intervenant, une salle ou un autre élément d'évènement |
| cible | nom, prénom et/ou mention de l'utilisateur cible, par défaut l'utilisateur émetteur |

### Langage naturel
Voici des exemples d'utilisation du module de planning en [langage naturel](#langage-naturel).

#### Planning de la journée
Vous pouvez obtenir votre planning de la journée avec par exemple les mots-clés :
- "Planning"
- "Emplois du temps"
- "Cours"

Vous pouvez préciser une [date](#dates) spécifique ou relative :
- "Planning de demain"
- "Planning de jeudi prochain"
- "Cours du 19/03"
- "Cours du 11/02/2023"

Vous pouvez également préciser un utilisateur ou un planning source :
- "Planning de Bastient Schneider"
- "Planning de @Bastient S. demain"
- "Cours de Bastient le 19/03"

#### Planning de la semaine
Pour obtenir le planning de la semaine, on peut utiliser l'ensemble des arguments de la requête de journée et précisant simplement "semaine" :
- "Planning de la semaine"
- "Planning de la semaine prochaine"
- "Cours de la semaine prochaine de Bastient"
- "Planning de la semaine du 19/03"

#### Prochain cours et recherche
Vous pouvez récupérer le prochain cours d'un EDT :
- "Prochain cours"
- "Prochain cours de Bastient"

En précisant votre recherche, vous pouvez trouver l'événement le plus proche correspondant à votre recherche.
*L'algorithme de recherche sélectionne le résultat en prenant en compte la proximité temporelle de l'évènement et la similarité de son intitulé aux termes de la recherche. Certains raccourcis et abréviations sont supportés.*
- "Prochain cours d'électronique"
- "Prochain cours d'elec"
- "Prochain cours de SHES de Bastient"

***Si vous précisez une date avec une recherche, la date sera ignorée.***

## Associations
**Le module associatif permet une gestion automatique des rôles et des permissions liés aux différentes associations et à leurs salons respectifs**, spécifiques aux responsables ou non, tout ceci via l’intermédiaire de commandes avec Sigma.

### Commandes
La commande **/planning** possède un ensemble de sous-commandes.

#### /asso list 
*Affiche la liste des associations supportées.*

---

#### /asso join 
*Permet d'envoyer une [requête de validation](#validation) aux responsables d'une association pour en être reconnu comme membre.*

| **Argument** | **Description** |
|---|---|
| association | le nom de l'association |

---

#### /asso leave 
*Permet de quitter une association dont l'utilisateur est membre.*
| **Argument** | **Description** |
|---|---|
| association | le nom de l'association |

---

#### /asso setrole
*Permet de modifier le "grade/role" d'un membre de l'association.*
> ***Cette commande ne peut être exécutée que par un responsable d’une association ou un modérateur.***

| **Argument** | **Description** |
|---|---|
| membre | le membre de l'association à mettre à jour |
| association | le nom de l'association |
| role | nouveau grade parmis les [grades supportés](#grades-supportés) |


##### grades supportés
*Liste des grades supportés au sein des associations*
- Président 
- Vice-Président
- Trésorier
- Responsable
- Membre

---

#### /asso kick
*Permet de congédier un membre de l'association.*
> ***Cette commande ne peut être exécutée que par un responsable d’une association ou un modérateur.***

| **Argument** | **Description** |
|---|---|
| membre | le membre de l'association à congédier |
| association | le nom de l'association |

### Validation
Lors de la [demande d'un utilisateur pour rejoindre une association](#asso-join), un message est envoyé dans le [salon responsable](#salon-responsable) de la catégorie de l'association détecté par Sigma.

#### Salon responsable
Le salon responsable détecté dans la catégorie d'une association correspond au premier salon contenant les mots clés ***"respo"*** ou ***"bureau"***.
*Sont donc valides "🔒responsables", "💬│responsables", "🔒bureau-studio", "RESPOS"...*

#### Requête de validation
> Après l'envoie d'une demande, les responsables recevrons dans leur salon une demande sous forme d'emmbed.
![image](https://user-images.githubusercontent.com/31037693/193272156-ab4a4a86-ac7c-46d1-8b16-6a65caf43349.png)
- "Accepter" -> L'utilisateur sera automatiquement ajouté à l'association en temps que membre par défaut. Pour changer son grade, utilisez [/asso setrole](#asso-setrole).
- "Refuser" -> L'utilisateur sera refusé et la demande bloquée. Il n'y a pas de limite de demandes *(signalez à un modérateur les comportements abusifs)*.
> Dans les deux cas, l'utilisateur sera notifié de votre décision.