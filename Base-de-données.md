# Base de données
 
---
 
## Schéma relationnel
![digramme BDD](https://github.com/user-attachments/assets/485e501c-7955-4552-9f8e-5604483bb20f)
---
## Gestion des rôles
 
Les rôles ne sont pas stockés directement sur l'utilisateur mais via une **table pivot `role_user`** entre les tables `users` et `roles`. Cette approche est plus flexible et évolutive qu'un simple champ `role` en base.

![relation user role](https://github.com/user-attachments/assets/19205124-21f3-438a-ac6e-8fbf95a7ed2c)

---
 
## Contraintes d'intégrité
 
Les clés étrangères sont définies avec `onDelete('cascade')` pour éviter les données orphelines. Par exemple, supprimer un animal supprime automatiquement ses vaccinations et rendez-vous associés.
 
---
 