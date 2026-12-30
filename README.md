# GestionCagnotte

API REST de gestion de cagnottes : entreprises, participants et contributions, avec suivi du montant
collecté. Projet académique, janvier 2026.

**Technologies :** C#, ASP.NET Core 8, Entity Framework Core, SQL Server, AutoMapper, Swagger, Blazor.

## Architecture

| Projet | Rôle |
|---|---|
| `CagnotteParticipativeExam` | API : contrôleurs, mapping, Swagger |
| `Cagnotte.Services` | Règles métier |
| `Cagnotte.Data` | Accès aux données : `AppDbContext`, repositories, migrations |
| `Cagnotte.Domain` | Entités, énumérations et DTO |
| `CagnotteParticipative.UI` | Interface Blazor |

L'API expose 20 points d'accès répartis en quatre ressources : cagnottes, entreprises, participants
et participations.

## Règles métier

Avant d'enregistrer une contribution, le service vérifie que la cagnotte et le participant existent,
que le montant est positif et que le participant n'a pas déjà contribué à cette cagnotte.

## Lancer le projet

Il faut le SDK .NET 8 et SQL Server LocalDB. Les migrations sont appliquées au démarrage.

```bash
git clone https://github.com/lahmarons/GestionCagnotte.git
cd GestionCagnotte
dotnet run --project CagnotteParticipativeExam       # https://localhost:7293 (Swagger)
dotnet run --project CagnotteParticipative.UI        # dans un autre terminal
```
