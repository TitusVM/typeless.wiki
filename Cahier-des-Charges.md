# Typeless
Abele Titus & Peck Timothy

## Introduction

Typeless vise a réduire le temps perdu en tapant des longs mots. Chaque mot de la langue française a une certaine longueur, même si ce n'est pas forcement le nombre de lettres, mais la distance de frappe.

Cet application vise a eliminer le temps et l'énergie perdue en tapant des mots sur tout le clavier.

Lors de l'entrée d'un mot, le programme calculera sa longueur dynamiquement en se basant sur les distances entre les touche du clavier.
L'application pourra aussi donner la "longueur" d'un mot entré.

## Objectifs

- Calculer la longueur de frappe d'un mot lors de son entrée ;
- Calculer la longueur de frappe d'un mot spécifique.

## Objectifs secondaires

- Trouver le mot "le plus court" dans une liste de mot donnée.

## Algorithmes

L'implémentation graphe est utilisée pour enregistrer les touches et les distances les séparant. Initialement les pondérations sont annulés pour but de gagner du temps. En effet, le calcul de chaque combinaison de lettres est très coûteuse en temps. C'est en tapant des mots que le programme "apprend" des nouvelles combinaisons de lettres et complète progressivement le graphe avec les pondérations calculées. 

Afin de trouver un mot "court" dans une liste de mots donnée, on utilisera l'algorithme ACPC() pour trouver les chemins les plus courts.