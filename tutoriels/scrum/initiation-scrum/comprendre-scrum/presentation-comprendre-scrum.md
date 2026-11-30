---
marp: true
theme: default
size: 16:9
paginate: true
---

<!-- _class: lead -->

# Comprendre Agile et Scrum

### Application à un projet de gestion de restaurant

---

# Plan

1. Cascade et Agile
2. Valeurs et piliers
3. Les rôles Scrum
4. Les événements Scrum
5. Application au projet de restaurant

---

# Cascade : une progression en étapes

- Analyse des besoins
- Conception et développement
- Tests puis livraison

**Limite :** les retours arrivent souvent tard et les changements sont difficiles à intégrer.

---

# Agile : avancer par cycles courts

- Développer une partie du système
- Présenter régulièrement le résultat
- Adapter les priorités selon les retours

**Objectif :** créer de la valeur progressivement.

---

# Les 4 valeurs Agile

- Individus et interactions
- Logiciel opérationnel
- Collaboration avec le client
- Adaptation au changement

Les éléments de droite gardent aussi leur valeur.

---

# Les 3 piliers de Scrum

| Pilier | Idée clé |
|---|---|
| Transparence | Rendre le travail visible |
| Inspection | Vérifier régulièrement |
| Adaptation | Ajuster selon les résultats |

---

# Les 3 responsabilités Scrum

**Product Owner**
- Maximise la valeur du produit
- Ordonne le Product Backlog

**Scrum Master**
- Aide à appliquer Scrum
- Favorise l'efficacité de l'équipe

**Développeurs**
- Développent les fonctionnalités
- Créent un incrément opérationnel

---

# Les 5 événements Scrum

1. **Sprint** — période de travail
2. **Sprint Planning** — préparer le Sprint
3. **Daily Scrum** — inspecter l'avancement
4. **Sprint Review** — examiner le résultat
5. **Sprint Retrospective** — améliorer l'équipe

Le Sprint contient les quatre autres événements.

---

# Notre projet : Gestion de Restaurant

**Objectif :** gérer les restaurants, les catégories et les plats proposés aux clients.

**Entités principales :**

- **Restaurant** — informations du restaurant
- **MenuItem** — plats proposés
- **Category** — catégories alimentaires

Un propriétaire peut gérer plusieurs restaurants. Un plat peut appartenir à plusieurs catégories.

---

# Premier Sprint : objectif

**Objectif du Sprint**

Permettre au propriétaire de gérer les catégories alimentaires de son restaurant.

**Travail sélectionné**

- Ajouter une catégorie alimentaire
- Afficher la liste des catégories
- Modifier une catégorie
- Supprimer une catégorie

---

# Le Sprint en pratique

| Événement | Exemple dans notre projet |
|---|---|
| Planning | Choisir la gestion des catégories |
| Daily | Suivre le développement |
| Review | Présenter le CRUD des catégories |
| Retrospective | Identifier les améliorations |

**Sprint :** une semaine dans cet exemple.

---

# Incrément et Definition of Done

**Incrément :** module de gestion des catégories fonctionnel.

**DoD — terminé lorsque :**

- Les catégories peuvent être ajoutées
- La liste s'affiche correctement
- La modification fonctionne
- La suppression fonctionne
- Les validations sont réussies
- L'interface est utilisable

---

# Conclusion

- Agile favorise l'adaptation
- Scrum organise le travail en Sprints
- Chaque Sprint produit un incrément
- Les retours permettent d'améliorer le produit

**Notre premier résultat : un module de gestion des catégories alimentaires fonctionnel.**