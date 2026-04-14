# Ancien Portfolio (Vue.js)

## Contexte

Ce projet est un ancien portfolio développé en **2021**, lorsque j’apprenais encore les bases du développement VueJS.

L’objectif était de créer une expérience interactive avec animations et navigation structurée.
La structure du site était générée dynamiquement à partir de données stockées en base **MySQL**, exposées via une API personnalisée.

Le projet incluait également :

- un backend complet (PHP)
- une interface d’administration développée sur mesure

---

## Stack technique

- Vue.js (Vue CLI)
- Vue Router
- Vuex
- GSAP (animations)
- SCSS / CSS

---

## Objectifs du projet

- Construire un portfolio dynamique
- Expérimenter avec les animations (GSAP)
- Structurer une application front-end (routing, composants, services)
- Améliorer mes compétences en UI/UX

---

## Les limites aujourd'hui

Le projet utilise aujourd’hui une stack datée (Vue 2, PHP sans framework moderne). Une refonte serait nécessaire pour une mise en production actuelle.

Sur le plan sécurité, cette version ne comportait pas de protection contre les injections SQL ni de sanitation des contenus HTML dynamiques. Dans une version moderne, cela serait corrigé via librairie de sanitization type DOMPurify.

La version publiée actuellement sert uniquement de démonstration statique et ne repose plus sur son backend.

---

[Voir la démo](https://allanpinot.kesug.com/demos/portfolio/).
