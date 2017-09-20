# Introduction
L'application UQO-annotator permettra de modifier des fichiers avec annotations produites par l'outil [cTakes](http://ctakes.apache.org/) ([exemple](inputData.xml) d'un fichier produit par cTakes). Dans son fonctionnement, UQO-annotator sera similaire à l'outil [brat](http://brat.nlplab.org/index.html).

[comment]: #
 <!-- 
Brat est un outil basé sur le net qui permet l’annotation d’un texte. Il est conçu spécialement pour une annotation structurée, ou les notes ne sont pas du texte en format libre, mais plutôt en format fixe qui est automatiquement traité et interprété par un ordinateur. Brat prend en format d'entrée un fichier texte et comme format de sortie un UIMA. Il peut aussi prendre un fichier UIMA en entrée pour faire une modification si besoin. Par contre, il ne prend en compte que des fichiers de sa base de données et donc pas de fichiers internes utilisés par d’autres outils, d'où l’objectif de notre projet afin de pouvoir utiliser des fichiers internes. -->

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