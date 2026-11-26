# MetaGo — note de réflexion archivée

> **Statut : archivé le 2026-11-02.** Ce document conserve une direction produit
> exploratoire ; il ne décrit pas une implémentation existante. Reprendre
> seulement lorsqu'un contrat d'export Frago est stable et qu'un cas réel de
> composition multi-sources exige cette couche.

## L’idée en une phrase

**MetaGo fédère des exports issus de plusieurs instances Frago et produit des vues consolidées sur des services numériques qui peuvent être composés les uns des autres.**

Frago reste l’outil qui décrit le parc d’un organisme et porte les audits selon leurs méthodes propres. MetaGo relie les services, évaluations et déclarations publiés par plusieurs Frago. Il doit pouvoir montrer à la fois les résultats de chaque audit et les résultats calculés pour un service composé.

MetaGo n’est donc ni un nouvel audit universel, ni un simple tableau qui additionne tous les scores. C’est une couche d’observatoire et de composition de résultats typés.

## Pourquoi séparer MetaGo de Frago ?

Une instance Frago a un périmètre cohérent : un organisme, son inventaire de services et les évaluations qu’il suit. Elle peut être construite depuis un dépôt local ou publiée depuis un dépôt distant, selon les choix de l’organisme.

Un observatoire a un autre périmètre : plusieurs instances, des règles de publication, des relations entre services et des rapports consolidés. Faire de MetaGo un « Frago qui appelle d’autres Frago » mélangerait ces responsabilités et ferait dépendre l’observatoire des détails internes de chaque instance.

La proposition est de garder **MetaGo comme produit distinct, consommateur et compositeur de données Frago** :

- **Frago** demeure la source des audits et de leurs résultats natifs : grille de critères, score de progression, déclaration textuelle, mesure numérique, recommandations, etc.
- **MetaGo** fédère les sources, relie leurs services et construit des résultats consolidés quand une règle de calcul explicite existe.
- Un résultat MetaGo reste traçable jusqu’aux audits et déclarations d’origine. MetaGo ne réécrit pas les constats source.

Les règles de calcul propres à un référentiel, comme une consolidation RGESN, ne doivent pas être réinventées séparément dans deux outils. Il faudra les décrire et les versionner une fois, dans une forme que Frago et MetaGo peuvent partager.

## Ce que montrent les dépôts actuels

Frago sait produire différents types d’audit et de sortie. Il expose notamment des données d’accessibilité, d’écoconception, de performance et de recommandations. Les référentiels cités pour ce projet — RGAA, RAAM, RAPDF et RGESN — doivent rester des identifiants distincts, associés chacun à un périmètre explicite. MetaGo ne doit pas déduire le type de support à partir du seul référentiel. Ces données ne sont pas toutes du même type et ne doivent pas être forcées dans une structure universelle contenant un unique champ « score ».

Dans le dépôt Frago consulté, l’export racine **index.json** présente l’organisme, les services et des résumés d’audit. La partie accessibilité de cet export est toutefois rangée sous une clé **rgaa**. Le prototype **work-fragobservatoire** reprend cette forme avec des chemins tels que *audits.accessibility.rgaa*. Cette forme est utile pour l’exemple existant, mais trop spécialisée pour fédérer proprement tous les types d’audit de Frago.

Le RGESN rend cette limite particulièrement visible : une évaluation peut produire des états de critères, un score d’avancement, des éléments de déclaration et des indicateurs numériques. Ce sont des résultats liés, mais pas interchangeables.

## Le point essentiel du RGESN : plusieurs résultats, plusieurs niveaux

Il faut distinguer au moins trois choses qui sont souvent toutes appelées « score » :

1. **Le résultat de l’évaluation des critères** : les critères applicables et leur état, avec les justifications associées.
2. **Le score d’avancement** : un indicateur de progression dans l’application du référentiel.
3. **Les indicateurs quantifiés de l’empreinte** : des valeurs déclarées ou mesurées, comme une consommation d’énergie, des émissions ou une consommation d’eau, avec leurs unités et leur périmètre.

Ces données répondent à des questions différentes. Un score d’avancement RGESN ne constitue pas à lui seul une mesure d’impact environnemental. Les indicateurs quantifiés ne sont pas non plus des critères conformes ou non conformes. Ils doivent rester des objets distincts dans l’export et dans les écrans MetaGo.

Le référentiel et son modèle de déclaration portent aussi des informations qualitatives. MetaGo doit donc savoir afficher du texte, des statuts de critères, des scores de progression et des nombres accompagnés de leurs métadonnées. La déclaration ne peut pas être réduite à un pourcentage.

Cette distinction est cohérente avec la documentation officielle de l’Arcep : elle présente le score d’avancement comme un indicateur de suivi de la mise en œuvre des critères, et l’exemple de déclaration RGESN contient séparément des indicateurs d’impact environnemental. Voir les [informations de l’Arcep sur le RGESN](https://www.arcep.fr/mes-demarches-et-services/entreprises/fiches-pratiques/referentiel-general-ecoconception-services-numeriques.html) et son [exemple de déclaration d’écoconception](https://www.arcep.fr/fileadmin/user_upload/nos-sujets/environnement/rgesn_2024_exemple_declaration_ecoconception.html).

## La pyramide d’audits : la représenter comme un graphe de composition

Dans la logique de suivi RGESN que Frago doit permettre d’exprimer, les audits ne forment pas une liste plate d’éléments indépendants. Un service numérique peut dépendre de plusieurs autres services ou composants ; chacun peut avoir sa propre évaluation et ses propres valeurs déclarées. On peut alors construire un rapport consolidé du service parent à partir des résultats de ses services enfants.

Il est utile de penser en couches :

~~~text
service numérique consolidé
├── service ou composant A
│   ├── évaluations et déclarations de A
│   └── dépendance partagée C
└── service ou composant B
    ├── évaluations et déclarations de B
    └── dépendance partagée C
~~~

Une pyramide stricte se transforme vite en arbre, alors que la même infrastructure, API ou brique partagée peut servir plusieurs services. Il est plus juste de modéliser un **graphe orienté de composition** : les nœuds représentent des services et les liens indiquent qu’un service est composé d’un autre, en dépend ou le partage. Pour une consolidation donnée, ce graphe doit être cohérent et sans boucle.

La relation entre services est une donnée à part entière. Il faut au minimum connaître l’identifiant stable de chaque service source, le type de relation, la période concernée et, quand c’est nécessaire, la règle d’allocation d’une dépendance partagée.

### Additionner des valeurs n’est pas une règle universelle

Une consolidation doit appliquer une règle par indicateur et par référentiel, pas une opération générique sur tous les nombres :

- Une quantité absolue peut être additionnée seulement si les unités, périodes et frontières de calcul sont compatibles.
- Un ratio ou un indicateur rapporté à un utilisateur ne doit pas être additionné comme une quantité absolue. Une moyenne simple peut également être trompeuse ; il faut recalculer le ratio à partir des composantes appropriées ou appliquer la méthode définie.
- Une dépendance partagée ne doit pas être comptée plusieurs fois. Il faut la compter une fois dans le périmètre consolidé ou appliquer une allocation documentée.
- Une donnée manquante n’est pas égale à zéro. Le rapport doit montrer le taux de couverture ou les composants qui n’ont pas fourni de valeur.
- Un score de progression RGESN, un score RGAA et une consommation d’énergie ne se totalisent jamais dans un score global.

Chaque valeur consolidée doit conserver ses entrées, l’unité, la période, la règle de calcul et sa version. Le lecteur doit pouvoir distinguer la valeur publiée par un Frago d’une valeur calculée par MetaGo.

## Les audits ne partagent pas tous le même type de résultat

Le contrat d’échange doit décrire le type de résultat produit, au lieu de supposer qu’un audit renvoie toujours le même objet.

Exemples de familles de résultats :

- **Grille de critères** : identifiants de critères, statuts, commentaires et éléments de preuve. C’est le cas courant pour un audit RGAA.
- **Évaluation de progression** : critères pris en compte, règles de pondération et score d’avancement.
- **Déclaration qualitative** : texte, justification, méthode, périmètre et source de l’information.
- **Indicateur quantifié** : identifiant de mesure, valeur numérique, unité, période, périmètre et méthode de mesure.
- **Rapport consolidé** : résultats dérivés d’un graphe de services, avec la règle de consolidation et les données sources.

Une même évaluation RGESN peut fournir plusieurs de ces familles à la fois. Une évaluation RGAA peut surtout fournir une grille de critères et un score calculé selon sa méthode. MetaGo doit préserver ces formes plutôt que de les transformer prématurément en un même « taux de conformité ».

Dans le JSON, une liste de résultats discriminés par leur type est préférable à des clés codées en dur telles que *accessibility.rgaa*. Ainsi un consommateur peut reconnaître un indicateur de consommation, une réponse à un critère ou un score d’avancement sans deviner sa signification à partir de son chemin.

## Proposition pour les échanges JSON

L’export **index.json** actuel est déjà consommé et il vaut mieux éviter de changer sa forme silencieusement. Frago pourrait publier, en complément, un export versionné destiné à l’observatoire, par exemple **observatory.json**.

Cet export devrait inclure :

- la version du schéma ;
- l’identifiant et le nom de l’instance source et la date de génération ;
- des identifiants stables pour les services et leurs types ;
- les évaluations avec leur référentiel, leur version, leur date et leur périmètre ;
- les résultats typés produits par chaque méthode ;
- les relations de composition internes connues de Frago ;
- les liens vers les pages de synthèse ou les exports détaillés.

Le registre MetaGo identifierait les sources Frago et, si la consolidation traverse plusieurs sources, les relations entre leurs identifiants de service. Frago reste l’autorité sur ses évaluations et son inventaire local ; MetaGo ne déclare que les liens nécessaires à l’observatoire entre sources.

L’export peut rester un fichier statique à la racine : « API » désigne ici un contrat JSON stable, pas nécessairement un serveur REST. Le contrat doit accepter l’ajout de résultats typés et évoluer par versions explicites lorsque le sens ou la structure des champs change.

## Architecture de départ

La première version peut être générée statiquement. Elle a toutefois besoin d’une vraie étape de composition avant le rendu des pages :

~~~mermaid
flowchart LR
    A[Frago organisme A] -->|export JSON typé| C[Collecte MetaGo]
    B[Frago organisme B] -->|export JSON typé| C
    C --> D[Validation et normalisation]
    D --> E[Graphe des services]
    E --> F[Règles de consolidation par référentiel]
    F --> G[Instantané avec provenance]
    G --> H[Site et exports MetaGo]
~~~

À chaque génération, un collecteur lit les sources, valide leurs versions, transforme les éléments vers le modèle commun et construit le graphe. Un module de consolidation applique seulement les règles définies pour les résultats concernés. Le site présente ensuite la valeur calculée, ses sources, son périmètre, sa date et les données manquantes.

Pour une instance publique, la collecte peut lire le JSON publié. Pour une instance locale ou privée, l’organisme peut fournir un export destiné à l’observatoire par un canal contrôlé. Les secrets d’accès à un dépôt privé ne doivent jamais se retrouver dans le site généré. Une source indisponible doit être signalée comme ancienne ou en échec de collecte.

Cette architecture ne nécessite pas initialement de base de données ou de service toujours actif. Un serveur pourra être ajouté si la fréquence, les contrôles d’accès ou les volumes le justifient. Le fait que MetaGo publie un site statique n’empêche pas d’y effectuer des calculs lors de la génération.

## Où placer le calcul RGESN ?

Il faut séparer le calcul d’une évaluation et la consolidation de plusieurs services :

- **Frago calcule et publie les résultats propres à une évaluation** selon le référentiel et la version choisis. Il connaît les réponses, preuves et déclarations d’origine.
- **MetaGo relie les services issus de plusieurs sources et calcule le rapport du service parent**, uniquement selon les règles explicites de la famille concernée.
- **Les règles RGESN de consolidation sont versionnées et partagées**, ou formalisées dans un contrat exécutable et testable commun. Il ne faut pas laisser Frago et MetaGo implémenter deux interprétations qui divergent.

Cette répartition répond au besoin d’un rapport parent consolidé sans transformer chaque Frago en agrégateur de dépôts distants. Elle laisse aussi à Frago la responsabilité de l’audit natif et à MetaGo celle de la composition inter-sources.

## Règles de comparaison

Un score RGAA, un score d’avancement RGESN et un indicateur de consommation sont de nature différente. Même pour une même famille, comparer deux valeurs exige de contrôler leur référentiel ou indicateur, leur version, leur périmètre, leur période, leur méthode et leurs unités.

MetaGo devrait donc :

- présenter séparément l’avancement du référentiel et les indicateurs d’impact ;
- ne consolider que les indicateurs avec une règle documentée ;
- conserver les valeurs sources et les valeurs calculées côte à côte ;
- indiquer la couverture des données et ne pas remplacer les absences par zéro ;
- signaler les changements de version, période, périmètre ou méthode ;
- éviter tout « score global » mélangeant critères, consommations et référentiels.

La valeur d’un observatoire est de rendre visible le parc, ses dépendances et ses trajectoires. Un nombre consolidé est utile quand sa méthode et son périmètre restent lisibles.

## Options envisagées

**Ajouter un mode observatoire dans Frago** réutiliserait ses pages, mais ferait porter à chaque instance la collecte d’autres dépôts et l’assemblage d’un graphe multi-source. Cela alourdirait Frago et multiplierait les points de configuration.

**Créer un service serveur avec base de données** pourrait gérer les collectes planifiées, les comptes et un historique dynamique. C’est une option possible, mais elle ajoute l’exploitation, les sauvegardes, la gestion des accès et des secrets avant qu’un besoin de cette ampleur soit établi.

**Créer MetaGo comme fédérateur statique avec un moteur de consolidation par méthode** garde les responsabilités distinctes, permet le graphe de services et peut exécuter les règles RGESN à la génération. C’est l’option recommandée.

## Première trajectoire proposée

1. Stabiliser le modèle d’identifiants : organismes, instances, services et relations entre services.
2. Définir les résultats typés : grille de critères, progression, déclaration, mesure numérique et consolidation.
3. Décrire quelques indicateurs RGESN avec unité, période, périmètre et méthode, puis préciser leurs règles de composition.
4. Prototyper le graphe sur un cas simple, puis sur un cas avec dépendance partagée et une valeur manquante.
5. Établir un export Frago versionné sans casser **index.json**, puis collecter un export distant et un export local.
6. Produire un rapport parent où chaque résultat calculé reste traçable jusqu’aux évaluations sources.
7. Choisir la technologie d’implémentation après validation de ce modèle et du cas RGESN.

## Décision de cadrage proposée

**MetaGo est un observatoire distinct qui fédère des Frago et compose leurs résultats selon la méthode de chaque référentiel.** Sa fonction importante n’est pas d’aplanir les audits en scores comparables : elle est de préserver leurs types, de relier les services entre eux et de calculer des rapports consolidés auditables.

La première version peut rester statique. Le RGESN doit servir de cas pilote parce qu’il met en évidence les résultats multiples et la composition quantitative. Frago reste l’outil d’audit ; MetaGo apporte le graphe inter-sources et la consolidation versionnée.

Le nom « MetaGo » ne devrait pas imposer Go comme langage. Le contrat d’échange, le modèle de composition et les règles explicables sont les décisions fondatrices.

## Questions à trancher ensuite

- Le périmètre composite et ses relations sont-ils déclarés dans Frago, dans MetaGo, ou dans les deux selon qu’ils sont internes ou inter-sources ?
- Quels indicateurs numériques RGESN doivent être consolidables en premier, et selon quelles unités, périodes et frontières ?
- Comment traiter une dépendance mutualisée entre plusieurs services : dédoublonner, répartir ou présenter séparément ?
- Quel niveau de détail d’audit et de déclaration peut être rendu public ?
- Quelle fréquence de collecte et quelle durée d’historique sont nécessaires ?
