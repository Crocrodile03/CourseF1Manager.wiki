# Rapport : Projet Formule 1
Travail de groupe réalisé par Arens Benjamin HE202247 2TM1, Dierickx Simon HE202205 2TL2, Lamand Cyril HE202387 2TL2, Lamand Gaylor HE202372 2TL1
## Introduction
Dans le cadre de notre cours de Systèmes d’Exploitation II, nous avons entrepris le développement d’un programme simulant un championnat de Formule 1. Ce projet représente un défi technique visant à combiner la gestion de processus, la synchronisation des données et la simulation d’un environnement dynamique, tout en respectant les spécificités du règlement de la Formule 1.

Le championnat, tel que défini dans ce projet, inclut 22 Grands Prix, avec des formats variés de week-ends de course : classiques et spéciaux. Ces formats déterminent  les différentes phases du week-end : les essais libres, les qualifications, le sprint éventuel et la course elle-même. On devait gérer des éléments comme les secteurs de circuit, les arrêts aux stands, et les classements dynamiques en temps réel. La gestion des données, qu’il s’agisse des meilleurs temps par secteur ou des classements finaux, est un aspect central du projet.
Par ailleurs, l’un des objectifs clés est de garantir la persistance des données pour permettre l’arrêt et la reprise du programme en cohérence avec la progression d’un week-end de course.

Le projet implique plusieurs dimensions techniques :

* **Simulation des épreuves de Formule 1** : gestion des essais, qualifications et courses, y compris le suivi des voitures en temps réel.

* **Gestion des classements** : mise à jour dynamique des résultats, calcul des écarts entre voitures et attribution de points pour le championnat.

* **Paramétrage flexible** : prise en compte des variations dans le format des courses et des circuits (nombre de tours et enchaînement des différentes phases).

* **Synchronisation et persistance des données** : assurer la cohérence des informations entre les séances et permettre la reprise du programme.

* **Gestion des accès concurrents à  une mémoire partagée** : garantir la synchronisation des accès et l’atomicité des updates.

Ce rapport présente l’approche méthodologique adoptée pour le développement de ce programme, les choix techniques réalisés, ainsi que les résultats obtenus. Nous décrirons également les défis rencontrés, notamment en matière de synchronisation des processus sous `Linux`, et les solutions mises en œuvre pour y répondre. Ce projet constitue une opportunité de mettre en pratique des concepts avancés de systèmes d’exploitation tout en explorant une application concrète et captivante.

## Analyse du travail d'équipe : 

### Plan d’application :

Le projet s'est déroulé avec des sessions de travail hebdomadaires le jeudi en cours pratique, où chaque membre a pu partager ses idées et sa vision du projet. Des réunions supplémentaires ont eu lieu sur Discord pendant la période de blocus. 
Nous avions prévu de découper le travail pour une répartition des tâches comme suit: 

* Benjamin : Contribution active à l'affichage des résultats du programme; aide à l'explication et la compréhension des environnements `Linux`; support pour la configuration de CLion auprès des membres de l'équipe.

* Cyril : Avancement du projet sur la gestion des courses; gestion des processus partagés; création de plusieurs cours; restructuration du code pour améliorer la compréhension au sein du groupe.

* Gaylor : Documentation du code; explication de la gestion des processus partagés; implémentation des fichiers `CSV`; recherche sur la F1.

* Simon : Initiateur du projet avec un début de programme; mise en place des processus pour la génération de temps aléatoire; collaboration étroite avec Cyril pour la suite du développement; communication claire des modifications apportées.

Etant des novices en langage C, cette répartition des taches s'est vite révélée difficile à suivre par l'ensemble du groupe.  
Nous avons donc décidé de travailler en même temps afin de mieux comprendre l’ensemble du code, plutôt que de nous limiter à des parties individuelles.

### Découpage en module et plan des modules principaux :
Dès le début du projet, nous avons eu beaucoup de discussions sur le résultat final attendu et comment nous allions nous répartir les tâches.  Un grand travail de recherche a été effectué, mais nous n’avions pas le sentiment d’avancer.  Finalement, un de nous a écrit des bouts de code, ce qui a permis un réel démarrage du projet.  C’est à ce moment que la décision a été prise de travailler ensemble avec des recherches plus ciblées pour chaque membre du groupe.  Avec le recul, une définition des objectifs à atteindre dans un laps de temps défini aurait permis de mettre en lumière les soucis de planning et y remédier plus rapidement. 
#### _Méthodologie de travail_
Nous avons travaillé progressivement sur les différents aspects du programme, en groupe lors des sessions en présentiel (les jeudis) ou à distance via Discord. Une phase initiale de validation d’idées a été nécessaire pour tester la faisabilité de nos concepts.
Le point de départ technique consistait à créer un programme gérant une mémoire partagée (via les fonctions `shmget` et `shmat`) et des sous-processus (via `fork`).  Les sous-processus écrivaient dans la mémoire partagée, tandis que le programme principal récupérait et affichait les données. Une version fonctionnelle initiale a été réalisée et améliorée avec l’aide de ChatGPT, ce qui nous a fourni une bonne base pour entamer le développement.
#### _Description des modules_
Le projet a été découpé en plusieurs modules, chacun ayant un rôle bien défini.

1. **Simulateur de voitures**

Le premier module développé a été un simulateur de voiture en course. Il s’agissait initialement d’envoyer des temps de parcours d’une section de circuit. Ce module a nécessité de nombreux essais et ajustements pour atteindre une version fonctionnelle. Par la suite, il a été entièrement révisé pour simuler les qualifications, où les voitures peuvent rester immobilisées aux stands, contrairement aux courses.
Une attention particulière a été apportée au simulateur pour le rendre le plus réaliste possible. Par exemple, les voitures démarrent avec une demi seconde de décalage au démarrage, le temps d’une section ne sera jamais de plus de 3 secondes de différences de la section précédente (pour simuler une certaine constance de la part du pilote).

2. **Contrôleur**

En parallèle, nous avons développé le contrôleur, qui constitue le cœur du programme. Il collecte les données des simulateurs, effectue les calculs nécessaires et gère les différentes phases de la course. Initialement, le contrôleur s’occupait également de l’affichage, mais cette approche a rapidement été abandonnée au profit d’un processus dédié : le gestionnaire d’écran.

3. **Gestionnaire d’écran**

Ce module est responsable de l’affichage des données compilées par le contrôleur. Bien que simple en apparence, il a demandé un travail important, notamment pour rendre l’affichage clair et agréable. L’utilisation des codes d’échappement ANSI a été déterminante pour gérer efficacement les positions à l’écran et les couleurs, améliorant ainsi l’affichage.

4. **Programme principal**

Le programme principal, initialement limité au lancement des sous-processus, a évolué pour intégrer des fonctions de gestion des fichiers, telles que le suivi des états du championnat ou l’enregistrement des résultats des qualifications et courses.

5. **Gestion du temps**

Un module transversal dédié à la gestion des structures temporelles a été développé progressivement. Il comprend des fonctions permettant d’additionner, soustraire, comparer et convertir les temps en chaînes de caractères.

6. **Accès mémoire partagée**

En fin de développement, nous avons révisé les accès à la mémoire partagée pour respecter l’`algorithme de Courtois`. Des fonctions spécifiques ont été créées, garantissant la clarté et la fiabilité de ces opérations.

#### _Organisation finale_

À l’issue du projet, les fonctions ont été regroupées en catégories logiques :

* **Gestion des structures de temps** : manipulation des temps (addition, comparaison, conversion).

* **Fonctions utilitaires** : calcul des points gagnés, récupération des noms des pilotes, etc.

* **Accès disque** : gestion des fichiers liés aux états du championnat et aux résultats.

* **Accès mémoire partagée** : respect de l’`algorithme de Courtois`.

* **Contrôleur** : cœur du programme, gestion de la course et des données.

* **Simulations des voitures** : simulation des courses et qualifications.

* **Gestion de l’écran** : affichage dynamique des résultats.


## Conclusion

### Êtes-vous parvenu à réaliser l’entièreté du travail demandé ?
Oui, le programme répond entièrement au cahier des charges, il permet de simuler des essais libres, des qualifications ou une course de Formule 1 en tenant compte des résultats des phases précédentes et calcul aussi les points après chaque course et tout au long du championnat. 
De plus, nous avons, par certains points, dépassé la demande initiale, avec la mise en place d’une interface graphique.  Nous trouvions plus agréable de mettre cette interface en place.  Nous voulions que le programme soit facilement utilisable pour des personnes ayant des connaissances de base en `Linux`.

### Principales difficultés rencontrées et solutions

On a eu un peu de mal à savoir par où commencer mais Simon a fait des petits bouts de codes et les premières étapes de certains modules. Cela nous a encouragé et on s’est alors vraiment mis au travail.  Le travail en équipe requiert une certaine discipline que nous n’avions pas, de ce fait les délais pour la réalisation du projet ont été fortement allongés.

Comme dit plus haut nous avons essayé de segmenter le code par des petites implémentation : gestion des voitures, de l’interface graphique de l’affichage de la communication inter-processus. Cela nous a demandé beaucoup de recherche personnelle et nous avons donc pris du retard.

Nous avons aussi porté beaucoup d’importance à la compréhension de la formule 1 et nous avons donc dû nous mettre d’accord et être sûr que nous avions bien tous la même vision et compréhension.  On a pu se rendre compte de l’importance d’un bon travail d’équipe et d’une bonne communication.

Un autre problème a été la gestion du temps apporté chaque semaine au projet malgré le travail à fournir demandé par les autres cours.

Un autre point est le manque d’information technique pour l’implémentation du projet.  Nous avions une grande liberté, peut-être un peu trop grande, ce qui nous a parfois amené à de grandes discussions pour savoir comment faire ceci ou cela.  Un exemple parmi d’autres: quel algorithme utilisé pour la gestion des accès à la mémoire partagée?

Une autre source de discussion et de frustration était la cohérence du générateur aléatoire.  Dans la première version, chaque temps de section était totalement aléatoire, ce qui fait qu’un pilote pouvait être premier au tour 1 et dernier au tour 2 et redevenir premier au tour 3.  Il était quasi impossible de suivre la course ou de savoir si le programme fonctionnait correctement.  C’est pour cela que le temps des sections dépend du temps de la section précédente (à plus ou moins 2 secondes).

Pour terminer, je parlerai des commentaires dans le code.  Au début, certains commentaires étaient en français et parfois en anglais.  Après réflexion, nous avons choisi de tout mettre en anglais pour faire “pro” et nous habituer à notre future vie d’informaticien en entreprise.

### Evolution future de l’application

Dans le futur, nous pourrions ajouter: 

- Un écran festif de fin avec un podium des 3 grands gagnants. 
- De temps en temps des informations sur les pilotes 
- Gestion des conditions météos
- Système de gestion des pneus (barre de dégradation) 
- Performances des voitures tout au long de la course

### Conclusion personnelle 

**Cyril** : comme l’année dernière, il a été intéressant de travailler en groupe et de s’entraider malgré les différences de connaissances en C.  J’ai pris beaucoup de plaisir à la compréhension du sujet et cela m’a fait apprécier davantage la formule 1.
J’ai aussi aimé discuter avec les autres groupes et comparer nos différentes façons de procéder.
Je ne connaissais pas Simon et j’ai appris à le connaître, c’est une chouette rencontre par le biais de notre projet en commun.
Je me suis aussi rendu compte de l’importance de bien planifier son travail.

**Simon** : Je pense que ce projet était super chouette à coder et à mettre en place, cependant de mon point de vue je trouve que le choix du langage est un peu complexe.
Pour ma part j'ai plus fait de C depuis 2 ans donc me remettre dans le bain était une rude épreuve et en plus de ça être avec les autres cours dont certains me prenait un temps considérable donc parfois sur une semaine j'apprenais quelque chose et la semaine suivante je devais réapprendre car j'avais oublié avec le reste.
Mais c'était un projet super chouette à développer. 

**Gaylor** : J’ai aimé les défis que le programme a apporté.  J’ai dû utiliser une tout autre méthodologie car je suis habitué à d’autres langages de programmation (Javascript, python, …).  J’ai l’habitude des travaux de groupes mais c’est la première fois que j’étais dans un groupe avec mon frère et c’était une chouette expérience. 
On était une bonne équipe car parfois on était pas super concentré mais il y en avait toujours un pour nous rappeler à l'ordre sans mettre trop de pression.

**Benjamin** : "Grâce à ce projet, j’ai appris pas mal de choses sur le fonctionnement de `Linux` et la création d’interfaces graphiques en ligne de commande. Par contre, avec la charge de travail des autres cours, je n’ai pas pu m’investir autant que je l’aurais voulu dans d’autres parties du code. Heureusement, on a bien bossé en équipe : chacun a apporté sa pierre à l’édifice, et grâce à mes camarades, on a réussi à résoudre des problèmes que je n’aurais pas pu gérer tout seul. C’était vraiment un travail de groupe où on s’est bien complété."


