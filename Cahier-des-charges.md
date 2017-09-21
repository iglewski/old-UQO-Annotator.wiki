# Introduction
L'application UQO-annotator permettra de modifier des fichiers .xmi avec annotations produites par l'outil [cTakes](http://ctakes.apache.org/) ([exemple](inputData.xml) d'un fichier produit par cTakes) ou annoter des fichiers texte. Dans son fonctionnement, UQO-annotator sera similaire à l'outil [brat](http://brat.nlplab.org/index.html). Ses fonctionnalités incluent création/suppression de catégories, création/suppression d'annotations, gestion d'annotateurs par projet.

L’application n’est pas réservée à un seul domaine d’application - elle sera utile dans multiples contextes où l’utilisation des annotations est nécessaire. En particulier, elle s’intègre bien dans un contexte de recherche et d’apprentissage à partir de textes écrits.
Par exemple, le département de pédiatrie d’un hôpital universitaire pourrait créer un corpus comportant les notes médicales de ses patients, puis les annoter selon les catégories “symptôme” et diverses maladies. Il serait ensuite possible, par exemple, pour un étudiant en pédiatrie de retrouver tous les symptômes associés au patients où l’annotation “diabète” apparaît dans son dossier.
Une utilisation future de l’application pourrait exploiter les bénéfices de l’apprentissage automatique afin de trouver des liens auparavant inconnus entre certains symptômes et maladies.

On suppose qu’un utilisateur type n’a pas nécessairement d’expertise particulière en informatique et le logiciel doit donc être assez intuitif.

# Spécification des exigences

1. Fonctionnement général

    1.1 L’application doit être disponible sur le web.

2. Gestion des utilisateurs

    2.1. Le système doit permettre à un utilisateur de créer un compte utilisateur avec des privilèges selon les rôles.

    2.2. L’application doit permettre à un utilisateur de se connecter grâce à son compte d’utilisateur et un mot de passe.

3. Gestion des projets

    1. L’application doit permettre de télécharger et téléverser un document;

4. Annotation des documents

    4.1. L'utilisateur doit pouvoir sélectionner un fichier à annoter si ce fichier fait parti de son projet.

    4.2. Le logiciel doit permettre à un utilisateur autorisé de modifier l’annotation.

4. Sécurité

    4.1. Connexion

        4.1.1. L’application doit permettre de restaurer le mot de passe en cas de perte.

    4.2. L'accès au documents

        4.2.1. L’application doit permettre de gérer les accès et les restrictions aux projets et documents.


1. Un même mot peut être annoté deux fois;


# Glossaire
+ Administrateur de projet
> Un utilisateur créateur d’un projet. Celui-ci peut déterminer les catégories d’annotations associées au corpus, ajouter des annotateurs au projet, et importer des fichiers textes au corpus. Tous les privilèges accordés aux annotateurs sont étendus à l’administrateur.
+ Administrateur de système
> Celui-ci peut ajouter des administrateurs de projet et est responsable des considérations techniques du système (p. ex. régler les problèmes de connexion, etc.)
+ Annotateur
> Un utilisateur ayant les droits d’accès à un corpus et ajouter des annotations aux documents du corpus selon les catégories d’annotations appartenant au projet. Tous les privilèges accordés aux lecteurs sont étendus aux annotateurs.
+ Annotation
> L’association d’une partie d’un texte à une catégorie prédéfinie dans le corpus. Dans le contexte de la présente application, une annotation produit aussi un symbole visuel sur le texte en question, soit le surlignage du texte visé et une note indiquant la catégorie spécifiée.
+ Catégorie
> Une catégorie d’annotation déterminée par l’administrateur de projet. Ces catégories sont les seules annotations possibles pour l’annotateur.
+ Corpus
> L’ensemble des utilisateurs (administrateur, annotateurs), des catégories d’annotation et des textes qui sont associés au même au projet.
+ Lecteur
> Un utilisateur quelconque qui accède à la partie publique de l’application via le web.
+ Projet
> Collection des textes (documents UIMA), avec leurs annotations respectives, comprises dans un projet.
+ Texte de corpus
> Le fichier texte ou le fichier de format UIMA.

# Évolution de l'application