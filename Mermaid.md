### 420-5SH-AA — Veille et intégration technologique
## Semaine 10 — Cours 19
**Collège d'Alma**
# Exercice — Diagrammes avec Mermaid

---

## 0. Mise en contexte

Certaines informations s'expliquent mal en phrases : comment des composants communiquent entre eux, quel chemin suivre selon le résultat d'un test, dans quel ordre des messages s'échangent. Un diagramme les rend évidentes.

Cet exercice montre comment écrire un diagramme **en texte**, directement dans un fichier Markdown, avec Mermaid. Vous apprendrez à lire, corriger et produire les deux types de diagrammes les plus utiles en documentation technique.

---

## 1. Le diagramme en tant que code

### Le problème des images

Le réflexe habituel est de dessiner le schéma dans un outil graphique, de l'exporter en PNG et de l'insérer comme image. 

Cette approche a trois défauts :

- pour modifier le schéma, il faut le fichier source et le logiciel qui l'a produit ;
- Git ne montre pas ce qui a changé entre deux versions d'une image ;
- le schéma devient vite obsolète, parce que le mettre à jour demande un effort.

### Le principe de Mermaid

Mermaid inverse la démarche : on **décrit** le diagramme en texte, et le moteur de rendu le **dessine**. La description se place dans un bloc de code dont l'identifiant de langage est `mermaid` :


```mermaid
flowchart LR
    navigateur[Navigateur] --> web[Conteneur web]
```

````markdown
```mermaid
flowchart LR
    navigateur[Navigateur] --> web[Conteneur web]
```
````

Au rendu, ce bloc devient deux boîtes reliées par une flèche.

Le diagramme est du texte. Il se modifie dans n'importe quel éditeur, Git en montre les différences ligne par ligne, et il vit dans le même fichier que la documentation qu'il illustre.

### Où Mermaid est-il affiché ?

| Outil                 | Affichage des diagrammes Mermaid             |
|-----------------------|----------------------------------------------|
| GitHub et GitLab      | Oui, nativement                              |
| Obsidian              | Oui, nativement                              |
| VS Code               | Avec une extension                           |
| Plateformes de blogue | Variable : à vérifier pour chaque plateforme |
| Intelli J             | QUE DALLE !!!                                |

Quand le moteur ne connaît pas Mermaid, le lecteur voit simplement le bloc de code. 

C'est encore la notion d'implémentation du document 10_19.1.

**Pour tester sans rien installer :** l'éditeur en ligne Mermaid Live Editor affiche le rendu en temps réel et indique la ligne d'une erreur. Il permet aussi d'exporter le diagramme en SVG ou en PNG, ce qui sert de solution de rechange pour une plateforme qui n'affiche pas Mermaid.

---

## 2. Les organigrammes (flowchart)

L'organigramme sert à représenter une **architecture** (qui communique avec qui) ou une **procédure** (quel chemin suivre selon les réponses).

### La direction

La première ligne déclare le type de diagramme et sa direction :

| Déclaration | Direction |
|---|---|
| `flowchart TD` | De haut en bas (*top down*) |
| `flowchart LR` | De gauche à droite (*left to right*) |
| `flowchart BT` | De bas en haut |
| `flowchart RL` | De droite à gauche |

Une architecture se lit généralement mieux de gauche à droite (`LR`), une procédure de haut en bas (`TD`).

### Les nœuds

Un nœud a un **identifiant** et un **libellé** : `web[Conteneur web]`. L'identifiant sert à relier les nœuds dans le code ; seul le libellé est affiché. Une fois déclaré, un nœud peut être réutilisé par son identifiant seul.

La forme du libellé détermine la forme du nœud :

| Syntaxe | Forme | Usage habituel |
|---|---|---|
| `id[Texte]` | Rectangle | Composant, étape |
| `id(Texte)` | Rectangle arrondi | Étape secondaire |
| `id([Texte])` | Stade (pilule) | Début ou fin d'une procédure |
| `id{Texte}` | Losange | Décision, question à réponse oui ou non |
| `id[(Texte)]` | Cylindre | Base de données, volume, stockage |
| `id((Texte))` | Cercle | Point de jonction |

Dans un libellé, `<br>` force un retour à la ligne.

### Les liens

| Syntaxe | Rendu | Usage habituel |
|---|---|---|
| `a --> b` | Flèche | Flux principal |
| `a --- b` | Ligne sans flèche | Association simple |
| `a -.-> b` | Flèche pointillée | Flux secondaire, optionnel ou indirect |
| `a ==> b` | Flèche épaisse | Chemin à mettre en évidence |
| `a -->\|texte\| b` | Flèche avec libellé | Préciser la nature du flux |

### Les sous-graphes

Un sous-graphe regroupe des nœuds dans un cadre : un poste, un réseau, un environnement. Il s'ouvre avec `subgraph` et se ferme avec `end`. Les sous-graphes peuvent s'imbriquer.

### Les guillemets

Les parenthèses, les accolades et les crochets servent à définir la forme des nœuds. Placés dans un libellé, ils provoquent une erreur de syntaxe. On les protège en encadrant le libellé de guillemets droits :

```text
actif{"Le conteneur est-il actif ? (podman ps)"}
```

En cas de doute, mettez le libellé entre guillemets. Ça ne coûte rien.

### Les commentaires

Une ligne qui commence par `%%` est un commentaire. Elle n'est pas affichée.

### Exemple 1 : une architecture

L'application web du document 10_19.4 : un conteneur nginx, un conteneur PostgreSQL et un volume.


```mermaid
flowchart LR
    utilisateur([Utilisateur]) -->|"HTTP, port 8080"| web

    subgraph hote["Poste hôte"]
        subgraph podman["Podman"]
            web["Conteneur web<br>nginx"]
            db["Conteneur db<br>PostgreSQL 16"]
        end
        pgdata[("Volume pgdata")]
    end

    web -->|"requêtes SQL"| db
    db --> pgdata
```
````markdown
```mermaid
flowchart LR
    utilisateur([Utilisateur]) -->|"HTTP, port 8080"| web

    subgraph hote["Poste hôte"]
        subgraph podman["Podman"]
            web["Conteneur web<br>nginx"]
            db["Conteneur db<br>PostgreSQL 16"]
        end
        pgdata[("Volume pgdata")]
    end

    web -->|"requêtes SQL"| db
    db --> pgdata
```
````

Remarquez les identifiants : `web`, `db`, `pgdata`. Des identifiants comme `A`, `B` et `C` fonctionneraient, mais le code deviendrait illisible dès la deuxième modification.

### Exemple 2 : une procédure

La hiérarchie de recherche du document 06_11.1, sous forme de décisions :


```mermaid
flowchart TD
    debut([Une commande échoue]) --> message{"Le message d'erreur<br>est-il explicite ?"}
    message -->|Oui| doc["Chercher le message dans<br>la documentation officielle"]
    message -->|Non| journaux["Consulter les journaux"]
    journaux --> doc
    doc --> trouve{"Solution trouvée ?"}
    trouve -->|Oui| fin([Appliquer et documenter])
    trouve -->|Non| issues["Chercher dans les issues GitHub"]
    issues -.-> fin
```
````markdown
```mermaid
flowchart TD
    debut([Une commande échoue]) --> message{"Le message d'erreur<br>est-il explicite ?"}
    message -->|Oui| doc["Chercher le message dans<br>la documentation officielle"]
    message -->|Non| journaux["Consulter les journaux"]
    journaux --> doc
    doc --> trouve{"Solution trouvée ?"}
    trouve -->|Oui| fin([Appliquer et documenter])
    trouve -->|Non| issues["Chercher dans les issues GitHub"]
    issues -.-> fin
```
````

Le nœud de fin s'appelle `fin`, et non `end`. La raison est expliquée à la section 5.

---

## 3. Les diagrammes de séquence

Le diagramme de séquence montre des **échanges dans le temps** : qui envoie quoi à qui, et dans quel ordre. Le temps s'écoule de haut en bas. Il convient bien pour expliquer une requête qui traverse plusieurs composants, une authentification ou un appel d'API.

### La syntaxe

| Syntaxe | Signification |
|---|---|
| `sequenceDiagram` | Déclare le type de diagramme |
| `participant W as Conteneur web` | Déclare un participant, avec un alias court |
| `actor U as Utilisateur` | Même chose, représenté par un personnage |
| `A->>B: message` | Message envoyé (trait plein) |
| `B-->>A: réponse` | Réponse (trait pointillé) |
| `Note over A,B: texte` | Note qui couvre un ou plusieurs participants |
| `autonumber` | Numérote automatiquement les messages |
| `loop texte` ... `end` | Bloc répété |
| `alt condition` ... `else autre condition` ... `end` | Branches selon une condition |
| `opt condition` ... `end` | Bloc facultatif |

La convention : trait plein pour une demande, pointillé pour une réponse. Mermaid ne l'impose pas, mais le lecteur s'y attend.

### Exemple 3 : une requête vers l'application web


```mermaid
sequenceDiagram
    autonumber
    actor U as Utilisateur
    participant W as Conteneur web
    participant D as Conteneur db

    U->>W: GET /produits
    W->>D: SELECT * FROM produits
    alt Base disponible
        D-->>W: 12 lignes
        W-->>U: 200 OK, page des produits
    else Base indisponible
        W-->>U: 503 Service indisponible
    end
    Note over W,D: Même réseau Podman
```
````markdown
```mermaid
sequenceDiagram
    autonumber
    actor U as Utilisateur
    participant W as Conteneur web
    participant D as Conteneur db

    U->>W: GET /produits
    W->>D: SELECT * FROM produits
    alt Base disponible
        D-->>W: 12 lignes
        W-->>U: 200 OK, page des produits
    else Base indisponible
        W-->>U: 503 Service indisponible
    end
    Note over W,D: Même réseau Podman
```
````

Ici, `end` est un mot-clé : il ferme le bloc `alt`.

---

## 4. Lisibilité et accessibilité

### Un diagramme ne remplace pas le texte

Un diagramme seul oblige le lecteur à deviner ce qu'il doit y voir. Encadrez-le :

- **avant**, une phrase qui annonce ce que montre le diagramme ;
- **après**, une ou deux phrases sur le point important.

### Le titre et la description accessibles

Un lecteur d'écran ne peut pas interpréter un dessin. Mermaid permet d'ajouter un titre et une description, intégrés au diagramme produit sans être affichés à l'écran. Ils jouent le rôle du texte alternatif d'une image :

```text
flowchart LR
    accTitle: Architecture de l'application web
    accDescr: L'utilisateur accède au conteneur web sur le port 8080. Le conteneur web interroge le conteneur db, qui stocke ses données dans le volume pgdata.
```

Pour une description de plusieurs lignes, on retire le deux-points et on utilise des accolades :

```text
    accDescr {
        L'utilisateur accède au conteneur web sur le port 8080.
        Le conteneur web interroge le conteneur db.
    }
```

### Quelques règles

- **Une idée par diagramme.** Au-delà d'une douzaine de nœuds, découpez en deux diagrammes.
- **Des libellés courts.** Le détail va dans le texte qui accompagne le diagramme.
- **Des identifiants parlants.** `web`, `db`, `volume`, pas `A`, `B`, `C`.
- **Pas de couleurs personnalisées.** Mermaid permet de styliser les nœuds, mais GitHub affiche les diagrammes en mode clair ou sombre selon le lecteur. Une couleur choisie pour le mode clair peut devenir illisible en mode sombre.

---

## 5. Les pièges fréquents

| Piège | Symptôme | Correction |
|---|---|---|
| Bloc sans l'identifiant `mermaid` | Le code s'affiche tel quel | ```` ```mermaid ```` |
| Parenthèses, accolades ou crochets dans un libellé sans guillemets | Erreur de syntaxe | `id["Texte (détail)"]` |
| Nœud nommé `end` en minuscules dans un organigramme | Erreur de syntaxe : `end` est un mot-clé | `fin`, ou `End` avec une majuscule |
| `subgraph` sans `end` | Erreur de syntaxe | Fermer chaque sous-graphe |
| Identifiant qui commence par `o` ou `x`, collé à un lien (`web---ops`) | Le lien se termine par un cercle ou une croix, et le nœud est renommé (`ps`) | Ajouter un espace : `web --- ops` |
| Guillemets typographiques (« » ou “ ”) autour d'un libellé | Les guillemets ne protègent pas le texte | Guillemets droits `"` |

Le dernier piège est fréquent quand on copie un libellé depuis un traitement de texte. C'est le même problème qu'avec les commandes copiées depuis Word (document 10_19.1).

---

## 6. L'exercice

### Partie A — Lire un diagramme

Sans l'afficher, lisez ce code et répondez aux questions.

```text
flowchart LR
    push([Push sur la branche main]) --> tests["Exécuter les tests"]
    tests --> reussis{"Tests réussis ?"}
    reussis -->|Oui| image["Construire l'image"]
    reussis -->|Non| echec([Notifier l'équipe])
    image --> registre[("Registre d'images")]
    registre -.->|"déploiement manuel"| prod["Serveur de production"]
```

1. Décrivez en deux phrases ce que représente ce diagramme.
2. Combien de chemins mènent du début à une fin ?
3. Pourquoi le registre a-t-il une forme différente des autres nœuds ?
4. Que signale la flèche pointillée ?

Collez ensuite le code dans une note Obsidian, dans un bloc `mermaid`, et vérifiez vos réponses avec le rendu.

### Partie B — Corriger un diagramme

Ce diagramme, placé dans une note Markdown, ne s'affiche pas. Il contient **quatre** erreurs. Trouvez-les, corrigez-les, et notez pour chacune le message d'erreur ou le symptôme observé.

~~~markdown
```
flowchart TD
    debut([Balise ne répond pas]) --> actif{Le conteneur est-il actif (podman ps) ?}
    actif -->|Non| journaux[Consulter les journaux]
    actif -->|Oui| port[Tester le port 3000]
    subgraph diagnostic[Diagnostic]
        journaux --> end
    port --> resolu([Problème résolu])
```
~~~

**Conseil :** corrigez une erreur à la fois et vérifiez le rendu entre chaque correction. Un message d'erreur Mermaid n'indique que la première erreur rencontrée.

### Partie C — Produire les diagrammes de Balise

Les trois diagrammes s'ajoutent à la documentation du dépôt `balise-docs`.

**1. L'architecture, dans `README.md`.** Placez-la sous la description, avant la table des matières. Elle doit représenter la description suivante :

- l'utilisateur consulte le tableau de bord dans son navigateur, sur le port 3000 ;
- sur le poste hôte, Podman exécute le conteneur `balise` ;
- le conteneur lit le fichier `config.yaml`, monté en lecture seule depuis le dossier `~/.config/balise` du poste ;
- le conteneur enregistre l'historique des vérifications dans le volume `balise-data` ;
- toutes les 60 secondes, le conteneur interroge les sites surveillés, sur Internet ;
- quand un site ne répond pas, le conteneur envoie une alerte au webhook.

Exigences :

- `flowchart LR` ;
- un sous-graphe pour le poste hôte, et un sous-graphe pour Podman à l'intérieur ;
- un cylindre pour le volume ;
- une flèche pointillée pour le montage en lecture seule ;
- au moins trois liens avec un libellé ;
- un `accTitle` et un `accDescr` ;
- une phrase avant le diagramme et une phrase après.

**2. La procédure de dépannage, dans `docs/depannage.md`.** Placez-la sous le titre, avant la première section. Le diagramme guide le lecteur vers la bonne section à partir du symptôme « Balise ne répond pas ».

Exigences :

- `flowchart TD` ;
- un nœud de début et des nœuds de fin en forme de stade ;
- au moins deux décisions (losanges) ;
- chaque fin porte le titre exact d'une des trois sections du dépannage ;
- sous le diagramme, une liste de liens vers ces trois sections (ancres du document 10_19.8).

**3. Le cycle de vérification, dans `docs/verification.md`.** Ajoutez une section `## Fonctionnement` qui explique, par un diagramme de séquence, ce que fait Balise à chaque vérification. Les participants sont Balise, le site surveillé et le webhook.

Exigences :

- `autonumber` ;
- un bloc `loop` pour la répétition toutes les 60 secondes ;
- un bloc `alt` avec deux branches : le site répond en moins de 10 secondes, ou il ne répond pas ;
- une `Note` qui rappelle le paramètre de configuration concerné ;
- une phrase avant le diagramme.

**4. Publier et comparer.**

1. Faire un `commit` et un `push`.
2. Comparer le rendu de chaque diagramme sur GitHub et dans Obsidian.
3. Sur GitHub, passer du mode clair au mode sombre (**Settings → Appearance**) et vérifier que les diagrammes restent lisibles.

---

## 7. Questions de compréhension

1. Pourquoi un diagramme Mermaid peut-il s'afficher comme un simple bloc de code ? Que prévoir dans ce cas ?
2. Quel avantage un diagramme Mermaid offre-t-il, par rapport à une image PNG, quand on suit les versions avec Git ?
3. Quelle différence de sens y a-t-il entre `->>` et `-->>` dans un diagramme de séquence ?
4. Pourquoi faut-il accompagner un diagramme d'un texte, même s'il est très clair ?
5. Dans un organigramme, `end` provoque une erreur, mais pas dans un diagramme de séquence où on l'écrit pourtant souvent. Pourquoi ?

---

## 8. Liste de vérification

- [ ] Les trois diagrammes s'affichent sur GitHub et dans Obsidian.
- [ ] Chaque diagramme est précédé d'une phrase qui annonce ce qu'il montre.
- [ ] Les identifiants des nœuds sont parlants.
- [ ] Les formes sont cohérentes : stade pour début et fin, losange pour décision, cylindre pour stockage.
- [ ] Le diagramme d'architecture a un `accTitle` et un `accDescr`.
- [ ] Les fins du diagramme de dépannage correspondent aux titres des sections, et les liens vers ces sections fonctionnent.
- [ ] Les diagrammes restent lisibles en mode sombre sur GitHub.
- [ ] Les quatre erreurs de la partie B sont corrigées et expliquées.


---

## Sources et références

| Auteur | Titre | URL | Année |
|---|---|---|---|
| Mermaid | *Flowcharts — Basic Syntax* | https://mermaid.js.org/syntax/flowchart.html | 2026 |
| Mermaid | *Sequence diagrams* | https://mermaid.js.org/syntax/sequenceDiagram.html | 2026 |
| Mermaid | *Accessibility Options* | https://mermaid.js.org/config/accessibility.html | 2026 |
| Mermaid | *Mermaid Live Editor* | https://mermaid.live | 2026 |
| GitHub | *Creating diagrams* | https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams | 2026 |
| Obsidian | *Advanced formatting syntax — Diagram*, Obsidian Help | https://help.obsidian.md/advanced-syntax | 2026 |
| Collège d'Alma | *Notes de cours 06_11.1 — Expérimentation : fonctionnalités de base* (hiérarchie de recherche) | — | 2026 |

Utilisation de Claude Opus 5.5
