# Jeu de la vie de Conway .net

## Introduction

Ce projet entre dans le cadre du cours de .NET de la He-Arc. Il comprend un jeu de la vie de Conway développé en C# avec WPF. 


## Les automates cellulaires

Un automate cellulaire est une grille (un tableau) régulière comportant des cellules. Chaques cellules est définit par un état (mort et vivant par exemple). L'état des cellules de la grille évolues en fonction du temps. L'état au temps t+1 d'une cellule est calculé en fonction de l'état au temps t d'un certain nombre de cellules qui définissent son voisinage. A chaque incrémentation du temps, des règles sont appliquées simultanément aux cellules de la grille qui produise une nouvelle génération de cellules qui dépend entièrement de la génération précédente.

## le jeu de la vie de Conway

Il s'agit d'un automate cellulaire imaginé par John Conway en 1970. Les cellules qui composent la grille de l'automate possèdent deux états : morte ou vivante.

### Les règles d'évolution

A chaque itérations, l'évolution d'une cellule est déterminée par l'état de ces 8 cellules voisines en suivant les règles suivantes:

 - Une cellule morte possédent exactement trois voisines vivantes devient vivante (naissance d'une cellule)

 - Une cellule vivante possédant deux ou trois voisines vivantes le reste, sinon elle meurt

## Développement

Le développement du projet s'est passé principalement en pair-programming. Le contenu étant relativement petit cette méthode permettait de développer du code tout en faisant directement des reviews.

## Principe de fonctionnement 

Pour cet automate cellulaire C# il a été décidé d'utiliser une Grid remplit de bouton cliquable. Les boutons représente les cellules de l'automate et sont colorés selon leurs états, blanc s'ils sont mort et noir s'ils sont vivant. La grille est représenté par un tableau de booléen dans le code et c'est sur cette grille que l'algorithme applique les règles à chaques itérations.

### Performances

Comme le résultat final de la grille de bouton ne donnait pas entière satisfaction en terme de performances lors du redimensionnement de la fenêtre, d'autres solutions ont étés envisagées. L'une de ces solutions était de remplacer la grille de bouton par un canvas contenant des rectangles représentants une grille. Cette solution à été mise en place mais quand est venu le moment de tester ce fut la désillusion : les performances étaient catastrophique. Il y avait un délai de presque une seconde lorsque qu'une case était cliqué et l'automate avançait très péniblement. Finalement, le choix a été fais de revenir à la première version : la grille de bouton. 

Cette grille de bouton offre des performances acceptables. Le jeu tourne bien et l'évolution se fait de manière fluide. Le seul bémole, comme précisé plus haut, est le redimensionnement de la fenêtre qui créée quelques lags


## Fonctionnalités



## Guide d'utilisation

## Conclusion

Malgré le contexte actuel, nous sommes parvenus à atteindre tous nos objectifs principaux.
Le projet pourrait sans doutes être amélioré en utilisant une méthode plus performante pour l'affiche de la grille mais après avoir essayé avec un canvas il semblerait que nous faisions fasse à une limitation de WPF.

## Sources
https://fr.wikipedia.org/wiki/Automate_cellulaire

https://fr.wikipedia.org/wiki/Jeu_de_la_vie
