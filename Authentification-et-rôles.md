# Authentification et rôles
 
---
 
## Authentification
 
L'authentification est gérée par **Laravel Breeze**, qui fournit les fonctionnalités essentielles :
 
- Inscription avec validation des champs
- Connexion avec session sécurisée
- Déconnexion
 
Les routes d'authentification sont définies dans `routes/auth.php` et les contrôleurs dans `app/Http/Controllers/Auth/`.
 
---
 
## Les trois rôles
 
| Rôle | Description |
|------|-------------|
| `client` | Rôle attribué par défaut à l'inscription |
| `veterinarian` | Attribué manuellement par un administrateur |
| `admin` | Compte créé manuellement, pas d'inscription publique |
 
Les rôles sont gérés via une **table pivot `role_user`** entre les tables `users` et `roles`.
 
---
 
## Parcours d'un vétérinaire
 
![inscription vétérinaire](https://github.com/user-attachments/assets/cbbe02b8-4c71-4e1c-9da2-9d78cb2a7aca)


---
 
## Contrôle d'accès par Middleware
 
Chaque espace est protégé par un middleware qui vérifie le rôle de l'utilisateur connecté avant de laisser passer la requête :
 
```php
// app/Http/Middleware/VeterinaireMiddleware.php
public function handle(Request $request, Closure $next): Response
    {
        if (!auth()->check() || !auth()->user()->isVet() || !auth()->user()->hasRole('veterinarian') ) {
            abort(403, "Vous n'etes pas un vétérinaire");
        }

        return $next($request);
    }
```
 
Application par groupe de routes :
 
```php
// routes/web.php

Route::middleware(['auth', 'veterinaire'])->group(function () {
    // back-office vétérinaire
});

Route::middleware(['auth', 'admin'])->group(function () {
    // back-office administrateur
});
```
 
---
 
## Sécurité
 
Le projet s'appuie sur plusieurs mécanismes complémentaires pour sécuriser les données et les échanges :
 
**Injection SQL** — l'utilisation exclusive d'Eloquent ORM sérialise automatiquement les entrées utilisateur, ce qui protège contre les injections SQL sans écrire une seule requête brute.
 
**Validation des entrées (DTO + Form Request)** — chaque donnée reçue est validée via un `FormRequest` avant d'atteindre la logique métier. Aucune donnée non validée ne peut entrer dans le système.
 
**XSS** — Blade échappe automatiquement toutes les variables affichées avec `{{ }}`, ce qui empêche l'injection de scripts malveillants dans les vues.
 
**CSRF** — Laravel génère et vérifie un token CSRF sur chaque formulaire grâce à la directive `@csrf`. Toute requête sans token valide est rejetée.
 
```blade
<form method="POST" action="/creer-animal">
    @csrf
    {{-- champs du formulaire --}}
</form>
```