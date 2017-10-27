# Standard de codage
Le standard de codage est conçu de manière à respecter les différentes directives mis en place par Angular 4.  Ces directives décrivent un ensemble cohérent de conventions de codage, de nommage et d'espaces dans le code. 
## 1. Conventions de fichiers
1.1 Extension de fichier
L’utilisation des raccourcis est recommandée Les extensions .ts , .html , .spec.ts et .css ou .scss sont utilisés pour représenter les différents fichiers.
Par exemple :  login.component.ts , login.component.html ,login.component.css
1.2 Conventions de nommage de fichier
Les conventions de nommage devraient simplement aider à trouver le code désiré plus rapidement et le rendre plus facile à comprendre. Les noms des dossiers et des fichiers doivent clairement exprimer leur intention.  Angular 4 recommande un modèle qui décrit la fonction du symbole puis son type.  Les symboles doivent utiliser des noms cohérents. Le modèle recommandé est fonctionnalité.type.extension.

Par exemple:  app / login / login.component.ts peut contenir un composant qui gère la connexion des utilisateurs.

Fonctionnalité: est une description de la fonction qu’un fichier représente.  Par exemple : login, admin, users, connexion, s’enregistrer, etc.

Type: le type fournissent un moyen cohérent d'identifier rapidement ce qui se trouve dans le fichier. Les noms de type fournissent une correspondance de modèle pour les tâches automatisées.  Notamment, Angular 4 recommande d'utiliser .service, .component, .pipe, .module et .directive. Aussi, il est possible d’inventer des noms de types supplémentaires mais de faire attention à ne pas en créer trop. 
 	
Extension: est un suffixe de nom de fichier fait pour identifier son format.
Angular 4 recommande l’extension .ts, .html, .css, .scss.


## 2. Principe de responsabilité SRP 
Angular propose d’appliquer le principe de responsabilité unique (SRP) à tous les composants, services et autres symboles. Cela permet de rendre l'application plus propre, plus facile à lire et à maintenir, et plus testable. 

### 2.1.Règle d'un Style
Il est recommandé d'envisager de limiter les fichiers à 400 lignes de code pour faciliter la lecture, la maintenance et l'évitement des collisions avec les équipes dans le contrôle des sources. 

Il est recommandé de définir des petites fonctions et de les limiter à 75 lignes pour qu’un composant soit plus facile à tester, surtout quand il sert à un seul but. Les petites fonctions favorisent la réutilisation.

De plus, les petites fonctions permettent d'éviter les bogues cachés associés à de grandes fonctions qui partagent des variables avec une portée externe, créent des fermetures non désirées ou un couplage indésirable avec des dépendances.

Un composant par fichier évite les bogues cachés qui surviennent souvent lors de la combinaison de composants dans un fichier où ils peuvent partager des variables, créer des fermetures non désirées ou un couplage indésirable avec des dépendances. 

Un seul composant peut être l'exportation par défaut pour son fichier, ce qui facilite le chargement paresseux avec le routeur. La clé est de rendre le code plus réutilisable, plus facile à lire et moins sujet aux erreurs.
## 3 Conventions de codage
### 3.2 Les classes
3.2.1 Symboles et noms de fichiers
Pour le nommage d’une classe, la conventions recommande d'utiliser des noms cohérents pour tous les éléments nommés d'après ce qu'ils représentent. Cela facilite l'identification et la référence rapide d'actifs de différents types.
