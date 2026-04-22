# My Little Pet — Wiki
 
Bienvenue sur le wiki officiel de **My Little Pet**, une application web fullstack dédiée à la gestion vétérinaire.  
Ce wiki couvre l'architecture du projet, ses fonctionnalités, la base de données, et les détails techniques.
 
---
 
## À propos du projet
 
**My Little Pet** est une plateforme vétérinaire complète qui connecte les propriétaires d'animaux avec des vétérinaires. Elle propose trois espaces distincts selon le rôle de l'utilisateur : client, vétérinaire, et administrateur.
 
**Stack technique :**  
Laravel (PHP) · PostgreSQL· Blade · Tailwind · Alpine.js · Docker
 
---
 
## Les rôles utilisateurs
 
| Rôle | Description |
|------|-------------|
| **Client** | Propriétaire d'animaux qui peut consulter des vétérinaires et gérer ses rendez-vous |
| **Vétérinaire** | Professionnel vérifié ayant accès au back-office vétérinaire |
| **Administrateur** | Gère la plateforme et vérifie les comptes vétérinaires |
 
> Un vétérinaire s'inscrit d'abord comme client, puis obtient le rôle vétérinaire après vérification par un administrateur.
 
---
 
## Fonctionnalités principales
 
### Espace Client
- Inscription et connexion
- Consultation des vétérinaires disponibles avec leur profil et informations
- Gestion des animaux (ajout, modification, suppression)
- Prise de rendez-vous pour ses animaux auprès d'un vétérinaire
- Suivi des vaccinations de ses animaux
- Gestion et suivi de ses rendez-vous
 
### Back-office Vétérinaire
- Accès réservé aux vétérinaires vérifiés
- Recherche de clients par nom ou email
- Consultation du profil d'un client et de ses animaux
- Ajout ou suppression d'animaux pour un client
- Gestion des vaccinations des animaux
- Suivi des rendez-vous filtrables par statut : `En attente` · `Confirmé` · `Terminé` · `Annulé`
- Profil vétérinaire modifiable avec gestion des langues parlées
 
### Back-office Administrateur
- Gestion des comptes clients et vétérinaires
- Vérification et validation des nouveaux comptes vétérinaires
- Attribution du rôle vétérinaire après validation
 
---
 
## Pages du Wiki
 
| Page | Description |
|------|-------------|
| [Home](Home) | Vue d'ensemble du projet *(cette page)* |
| [Architecture](https://github.com/OussEng/Veterinarian-project/wiki/Architecture) | Architecture du projet |
| [Authentification](https://github.com/OussEng/Veterinarian-project/wiki/Authentification-et-r%C3%B4les) | Authentification et rôles |
| [Base de données](https://github.com/OussEng/Veterinarian-project/wiki/Base-de-donn%C3%A9es) | Base de données |
| [Diagramme de classe](https://github.com/OussEng/Veterinarian-project/wiki/Diagramme-de-classe) | Diagramme de classe |
| [Maquettage](https://github.com/OussEng/Veterinarian-project/wiki/Maquettage) | Conception visuelle de projet |

 
---
 
> Pour le guide complet d'installation, consultez la page [README](https://github.com/OussEng/Veterinarian-project?tab=readme-ov-file#readme).
 
---