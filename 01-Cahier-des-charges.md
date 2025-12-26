# Projet gpiodzero

## 1. Présentation générale

Nom du projet : gpiodzero
Auteur : Jeremie Nsenda
Statut : Projet personnel / pédagogique
Domaine : Informatique – systèmes embarqués – GPIO Linux

### 1.1 Contexte

Le projet gpiodzero vise à créer une bibliothèque Python facilitant la gestion des GPIO sous Linux, en s’appuyant sur la bibliothèque moderne gpiod (libgpiod), tout en offrant une API simple et intuitive inspirée de gpiozero.

Le projet s’inscrit dans une démarche d’apprentissage approfondi :

de Python (programmation orientée objet),

de la gestion bas niveau des GPIO,

de la conception de bibliothèques logicielles structurées et documentées.

###  1.2 Problématique

La bibliothèque gpiozero, bien que simple à utiliser, repose historiquement sur des mécanismes aujourd’hui dépréciés (sysfs). De son côté, gpiod est plus moderne et robuste, mais son API est plus complexe pour les débutants.

Le problème est donc le suivant :

Comment proposer une bibliothèque moderne basée sur gpiod tout en conservant la simplicité et l’ergonomie de gpiozero ?

---

##  2. Objectifs du projet

### 2.1 Objectif principal

Développer une bibliothèque Python nommée gpiodzero, offrant une abstraction haut niveau des GPIO Linux, basée exclusivement sur gpiod, tout en reproduisant et étendant les fonctionnalités de gpiozero.

### 2.2 Objectifs secondaires

Comprendre en profondeur le fonctionnement de gpiod (Chip, Line, LineRequest, etc.)

Mettre en œuvre la programmation orientée objet en Python

Créer une architecture logicielle claire et maintenable

Fournir une documentation complète et pédagogique

Ajouter des fonctionnalités inexistantes dans gpiozero

---

## 3. Périmètre du projet

.............

### 3.1 Plateforme et environnement

Système d’exploitation : Linux

Matériel principal : Raspberry Pi (dont Raspberry Pi 5)

Langage : Python 3

Backend GPIO : libgpiod

---

## 4. Architecture générale

### 4.1 Organisation du projet

Noyau GPIO (abstraction gpiod)

Classes de composants (LED, Button, Buzzer, RGBLED, etc.)

Utilitaires communs

Tests unitaires

Documentation

Exemples

###  5. Principes de conception

API simple et lisible

Comportement explicite (pas de magie cachée)

Séparation claire des responsabilités

Code documenté et testé

---

## 6. Composants logiciels

### 6.1 Composants de base

...........

### 6.2 Composants avancés 

...........

---

## 7. Qualité et validation

### 7.1 Tests

...........

### 7.2 Documentation

...........

---

## 8. Contraintes

### 8.1 Contraintes techniques

* Utilisation exclusive de gpiod

* Compatibilité multi-version de gpiod

* Code clair, pédagogique et commenté

* Respect des bonnes pratiques Python

































