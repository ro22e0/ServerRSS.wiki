#Users

##Création d'un utilisateur

Le chemin de création d'un utilisateur est `/users/sign_up`.

La requête `POST` doit contenir un JSON de la forme :
```JSON
{
  "firstname": "foo",
  "lastname": "bar",
  "email": "foobar@example.com",
  "password": "password"
}
```

Les paramètres `firstname` et `lastname` sont optionnels

En cas de succès, le client reçoit un JSON avec l'utilisateur créé :
```json
{
  "firstname": "foo",
  "lastname": "bar",
  "email": "foobar@example.com"
}
```

En cas d'erreur, un JSON avec les erreurs est envoyé :
```json
{
  "error" : "message"
}
```

## Authentification d'un utilisateur

L'authentification d'un utilisateur se fait par une requête `POST` sur le chemin `/users/sign_in`.

La requête doit contenir un JSON au format :
```json
{
  "email": "foobar@example.com",
  "password": "password"
}
```

En cas de succès, la réponse au format JSON sera :
```json
{
  "firstname": "foo",
  "lastname": "bar",
  "email": "foobar@example.com"
}
```

En cas d'erreur, la réponse sera :
```json
{
  "error": "message"
}
```

## Mise-à-jour d'un utilisateur

Afin de mettre à jour un utilisateur, il faut effectuer une requête `PUT` sur le chemin `/users` avec JSON :
```json
{
  "firstname": "foo",
  "lastname": "bar",
  "email": "foobar@example.com",
  "password": "password"
}
```

En cas de succès, la réponse au format JSON sera :
```json
{
  "firstname": "foo",
  "lastname": "bar",
  "email": "foobar@example.com"
}
```

En cas d'échec, la réponse sera :
```json
{
  "error": "message"
}
```

## Déconnexion d'un utilisateur

Afin de déconnecter un utilisateur, il faut effectuer une requête `DELETE` sur le chemin `/users/sign_out`

En cas de succès, la réponse au format JSON sera :
```json
{
  "status" : "message"
}
```

En cas d'échec, la réponse sera :
```json
{
  "error": "message"
}
```

## Suppression d'un utilisateur

Afin de déconnecter un utilisateur, il faut effectuer une requête `DELETE` sur le chemin `/users/{userId}`

En cas de succès, la réponse au format JSON sera :
```json
{
  "status" : "message"
}
```

En cas d'échec, la réponse sera :
```json
{
  "error": "message"
}
```