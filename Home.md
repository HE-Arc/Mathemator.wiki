# Mathemator

## Description

Le projet se base sur la demande d’un enseignant d’avoir un site permettant de générer des exercices pour l’école secondaire (cycle 3). Cela permettrait à l'enseignant de pouvoir permettre à l’élève de pouvoir travailler à son rythme même en dehors des leçons. 

Le sites serait basé sur le système romand et sur la pédagogie de Bloom, où l’apprentissage passe par les étapes suivantes: validation des prérequis, lecture de la théorie, pratique des exercices, évaluation  formative, consolidation des connaissances, éventuellement remédiation et finalement évaluation sommative. Il voudrait églement mettre en place tout un système de gestion des élèves, de leur progression et de leurs difficultés. Malheureusement le temps à disposition pour ce projet ne nous permettra pas de mettre en place l'entièreté du souhait. Nous nous concentrons donc sur la partie générateur de quelques exercices dans divers thèmes du programme romand de math du cycle 3. 

Il existe notamment GoMath (gratuit), mais qui est plutôt adapté à un niveau primaire (cycle 2) et biceps (payant), qui est simplement une base de donnée d’exercices adaptées au système romand (PER). Réaliser ce site peut donc être utile pour les enseignants, en tant que base de donnée adaptée et triée d’exercices en fonction d’un sujet d’enseignement précis, mais également pour les élèves, pour leur permettre de faciliter leur apprentissage. 


## Objectifs 

Nous nous concentrerons sur la génération des exercices de maths ainsi que l’accès des exercices en fonction des pré requis des élèves.

### Objectifs principaux
* créer un système d’enregistrement
* créer un système d’authentification
* mettre en place la base de donnée
* * Notamment la relation pour les exercices prérequis (N-N)
* mettre en place les différentes pages du site
* gérer les exercices disponibles à l’étudiant en fonction des exercices pré requis réussi
* mettre en place quelques générateur d’exercices dans la liste
* * générer aléatoirement l’exercice
* * générer la solution de l’exercice
* * gérer la correction de l’exercice
* permettre à l’utilisateur de voir son profil, c’est-à-dire l’historique des exercices faits. 

### Objectifs secondaires
* Créer un système de demande de création d’un compte enseignant
* Mettre en place plus de générateurs d’exercices
* Mettre en place une base de donnée d’exercice fixe pour des objectifs dont les exercices ne peuvent pas être généré aléatoirement
* permettre à l’enseignant de voir le profil des étudiants d’un groupe/classe
* permettre à l’enseignant d’ajouter un élève à un groupe /classe

## Listes d’exercice qui peuvent être générés

Pour la version zéro confort, nous nous contenterons de faire la génération des 4 opérations de base(multiplication, soustraction, division, addition). En fonction, de notre temps à disposition, nous ajouterons des exercices plus complexes. 

## Maquettes du site

Base du site

![image](https://user-images.githubusercontent.com/55545596/72238093-15529680-35dd-11ea-8447-d107f8521aac.png)

Contenu du site avec un exemple d'exercice

![image](https://user-images.githubusercontent.com/55545596/72238149-387d4600-35dd-11ea-90b2-c04bceb4b0b1.png)

Page de login

![image](https://user-images.githubusercontent.com/55545596/72238159-4337db00-35dd-11ea-8043-e348b8ca527f.png)

Page de profil
![image](https://user-images.githubusercontent.com/55545596/72238173-4f239d00-35dd-11ea-884c-d5d775f32310.png)

## Schéma de la base de donnée

Cette base de données montrent tous les tables des objectifs primaires et secondaires. Nous commencerons par créer les tables Student, ExerciseDone, Exercise et Pré requis. Dans un second temps, nous ajouterons les tables restante, qui permette la gestion des groupes d’élèves (classes) par les enseignants.

![image](https://user-images.githubusercontent.com/55545596/72238242-84c88600-35dd-11ea-8cbe-a8387c288654.png)


