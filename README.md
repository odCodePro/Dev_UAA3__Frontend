# DeskReserve -- Maintenance & Corrections

## Contexte

Dans le cadre du test **UAA3 -- Développeur Web**, une analyse et une
intervention ont été réalisées sur l'application **DeskReserve**, une
application de réservation d'espaces de coworking.

L'application est composée de :

- **Backend** : ASP.NET Core (C#) + MSSQL
- **Frontend** : React (Vite)
- **Architecture Backend** :
  - Domain
  - ApplicationCore
  - Infrastructure
  - Presentation

Le client a remonté plusieurs problèmes et demandes d'évolution.

---

# Analyse des demandes client

Le client a formulé 4 demandes :

1.  Double réservation d'un bureau le même jour\
2.  Bug lors de l'annulation d'une réservation (écran blanc)\
3.  Envoi d'un email de confirmation lors d'une réservation\
4.  Publication d'une application mobile

Après analyse, seules **les demandes 1 et 2 relevaient d'une correction
immédiate dans le code existant**.

Les demandes **3 et 4 nécessitent des informations supplémentaires ou
une planification projet**.

---

# Corrections réalisées

## 1. Correction du problème de double réservation

### Problème

Plusieurs utilisateurs pouvaient réserver **la même salle pour la même
date**.

La vérification existante contrôlait :

- le nom de la réservation
- le membre
- la salle
- la date

Cela permettait à deux membres différents de réserver la même salle le
même jour.

### Correction

La règle métier correcte est :

> Une salle ne peut être réservée qu'une seule fois pour une date
> donnée.

La méthode de vérification a été modifiée pour vérifier uniquement :

    RoomId + DateReserved

Exemple de correction :

```csharp
public bool CheckReservationExists(Reservation reservation)
{
    return _dbContext.Reservations.Any(r =>
        r.RoomId == reservation.RoomId &&
        r.DateReserved.Date == reservation.DateReserved.Date
    );
}
```

### Sécurisation supplémentaire

Un **index unique** a été ajouté côté base de données :

    (RoomId, DateReserved)

Cela garantit qu'aucune double réservation ne peut être créée.

---

# 2. Correction du bug lors de l'annulation

### Problème observé

Lorsqu'un utilisateur annulait une réservation :

- la réservation était supprimée en base
- mais l'application affichait un **écran blanc**

### Cause

L'API retourne une réponse :

    HTTP 204 No Content

Cependant le frontend tentait d'accéder à :

    result.room.name

Or la réponse ne contient aucune donnée, ce qui provoquait une erreur
JavaScript.

### Correction

Modification du fichier :

    src/pages/reservation/ReservationList.page.jsx

Ancien code :

```javascript
toast(`Reservation supprimée pour la salle ${result.room.name}`);
```

Nouveau code :

```javascript
toast("Reservation supprimée");
```

---

# Demandes nécessitant des informations complémentaires

## Envoi d'un email de confirmation

La mise en place de cette fonctionnalité nécessite :

- un serveur SMTP
- une adresse email expéditeur
- un template email

Une proposition technique est possible avec :

- **MailKit**
- **smtp4dev** pour l'environnement de développement

Cependant ces éléments doivent être validés avec l'équipe ou le client.

---

# Demande hors périmètre

## Application mobile

La publication d'une application sur :

- Apple App Store
- Google Play Store

nécessite :

- développement mobile (React Native / Flutter)
- configuration des stores
- pipeline de build mobile

Cette demande dépasse le cadre d'une maintenance backend et nécessite
une planification projet.

---

# Résumé des actions

Action Statut

---

Correction double réservation
Correction bug annulation
Analyse email confirmation En attente d'informations
Application mobile Hors périmètre

---

# Améliorations possibles

- Ajout de **tests unitaires**
- Mise en place d'un **service d'email**
- Gestion centralisée des **exceptions**

---

# Auteur

Travail réalisé dans le cadre du **test technique UAA3 -- Développeur
Web**.
