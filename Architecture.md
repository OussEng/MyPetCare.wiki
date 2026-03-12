# Architecture du projet
 
---
 
## Stack technique
 
| Couche | Technologie | Rôle |
|--------|-------------|------|
| Backend | Laravel 12 (PHP) | Framework MVC, routing, ORM, auth |
| Base de données | PostgreSQL | Stockage relationnel |
| Frontend | Blade + Tailwind CSS | Templates serveur + styles utilitaires |
| Interactivité | Alpine.js | Réactivité légère côté client |
| Conteneurisation | Docker | Environnement reproductible |
 
---
 
## Pattern MVC
 
Le projet suit le pattern **MVC (Model – View – Controller)** imposé par Laravel.
 
![MVC Diagram](https://github.com/user-attachments/assets/dc4cc5e8-a84b-42b5-8222-a9e82f061635)
 
- **Model** — les entités métier gérées via Eloquent ORM (User, Animal, RendezVous…)
- **View** — les templates Blade qui reçoivent les données et génèrent le HTML
- **Controller** — reçoit la requête, délègue au Service, retourne la View
 
---
 
## Architecture en couches :
 
Au-delà du MVC de base, le projet applique une séparation stricte des responsabilités :

![Architicture](https://github.com/user-attachments/assets/2628cae5-9033-4380-8f99-268d3ff88920)



 
### RequestDTO — validation et sécurité des entrées
 
Chaque donnée entrante est validée via un **Form Request Laravel**. Cela centralise les règles de validation et garantit qu'aucune donnée non validée n'atteint la logique métier :
 
```php
class AnimalRequest extends FormRequest
{
    public function rules(): array
    {
       return [
            'nom' => 'required|string|max:50',
            'espece_id' => 'required|integer',
            'race' => 'nullable|string',
            'dateNaissance' => 'nullable|date',
            'poids' => 'nullable|string',
            'sexe_id' => 'required|integer',
            'user_id' => 'required|integer',
        ];
    }
}
```
### RequestDTO (exemple)
```php
class AnimalRequestDTO
{
    public function __construct(
        public string  $nom,
        public int    $espece_id,
        public ?string  $race = null,
        public ?string $dateNaissance = null,
        public ?string $poids = null,
        public ?string $sexe_id,
        public string $user_id,
    ) {}

    public static function fromArray(array $data) : self
    {
        return new self(
            $data['nom'],
            $data['espece_id'],
            $data['race'],
            $data['dateNaissance'],
            $data['poids'],
            $data['sexe_id'],
            $data['user_id'],
        );
    }

    public static function fromRequest(AnimalRequest $request): self
    {
        return self::fromArray($request->validated());
    }

    public function toArray(): array
    {
        return [
            'nom' => $this->nom,
            'espece_id' => $this->espece_id,
            'race' => $this->race,
            'dateNaissance' => $this->dateNaissance,
            'poids' => $this->poids,
            'sexe_id' => $this->sexe_id,
            'user_id' => $this->user_id,
        ];
    }
}

```

 
### ResponseDTO — données structurées
 
Le Service retourne un **ResponseDTO** plutôt que des modèles Eloquent bruts, ce qui découple la vue de la structure de la base de données :
 
```php
class AnimalResponseDTO
{
    public function __construct(
        public int               $id,
        public string            $nom,
        public ?string           $race = null,
        public EspeceResponseDTO $espece,
        public ?string           $dateNaissance = null,
        public ?string           $poids = null,
        public SexeResponseDTO   $sexe,
        public UserRequestDTO    $user,
        public Collection        $vaccinations,
    ) {}

    public static function fromModel(Animal $animal): self
    {
        return new self(
            $animal->id,
            $animal->nom,
            $animal->race,
            EspeceResponseDTO::fromModel($animal->espece),
            $animal->dateNaissance,
            $animal->poids,
            SexeResponseDTO::fromModel($animal->sexe),
            UserRequestDTO::fromModel($animal->user),
            $animal->vaccinations->map(
                fn ($v) => VaccinationResponseDTO::fromModel($v)
            )
        );
    }
```
 
---
 
## Choix techniques
 
**Blade** — rendu intégralement côté serveur. Au démarrage du projet, l'objectif était de maîtriser Laravel en profondeur avant d'y ajouter un framework JavaScript. Blade permet un rendu SSR simple et cohérent avec l'écosystème Laravel.
 
**Alpine.js** — pour les interactions dynamiques légères (menus, filtres, modals) sans introduire un framework JS complet.
 
**PostgreSQL** — choisi pour sa robustesse et son respect strict des contraintes relationnelles.
 
**Repository pattern** — découple la logique métier de la couche d'accès aux données, ce qui facilite les tests unitaires et les éventuels changements d'ORM.
 
---