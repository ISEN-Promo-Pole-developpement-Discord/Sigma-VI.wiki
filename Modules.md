
# Table Des matières
1. **[Utilisation en langage naturel](#Topic-Title)**
- [Lancer une requête](#Topic-Title)
- [Modifier une requête](#Topic-Title)
- [Mentions et réponses](#Topic-Title)

2. **[Modules actifs](#Modules-actifs)**
- [Planning](#Planning)
- [Associations](#Topic-Title)

# Modules actifs

## Planning
"Planning" est le module le plus utilisé de Sigma. Il permet d'accéder aux emplois du temps disponibles sur l'API de l'ISEN.

### Commandes
La commande /planning possède un ensemble de sous-commandes.

#### /planning date
Affiche les évènements pour une date donnée.

| **Argument** | **Description** |
|---|---|
| date | chaîne de caractères précisant la date, "aujourd'hui" par défaut |
| cible | nom, prénom et/ou mention de l'utilisateur cible, par défaut l'utilisateur émetteur |

---

#### /planning week
Affiche les évènements de la semaine donnée.

| **Argument** | **Description** |
|---|---|
| date | chaîne de caractères précisant la date d'un des jours de la semaine cible ou un indicateur relatif ("next/prochaine" pour la semaine prochaine), "aujourd'hui" par défaut |
| cible | nom, prénom et/ou mention de l'utilisateur cible, par défaut l'utilisateur émetteur |

---

#### /planning next
Affiche le prochain évènement à venir.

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
Pour obtenir le planning de la semaine, on peut utiliser l'ensemble des arguments de la requête de journée et précisant simplement semaine :
- "Planning de la semaine"
- "Planning de la semaine prochaine"
- "Cours de la semaine prochaine de Bastient"
- "Planning de la semaine du 19/03"

