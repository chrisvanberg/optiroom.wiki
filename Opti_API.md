<img src="https://www.optiroom.net/optiroom.svg" alt="Optiroom's Logo" width="100%" height="70">

# Optiroom REST API
T3042 - Projet d'intégration, EPHEC - 2017/18 - Groupe 01 - Optiroom

## Gestion des locaux
A partir de ce point, l'appellation de "client" représente une application (WebApp, Raspberry), la notion de "serveur" représente l'API en elle même.

### Cahier des charges (Sprint 1)

- [ ] Résolution de nom pour accéder à l'api : `api.optiroom.net.`
- [ ] L'API doit fonctionner uniquement sur une communication sécurisée (SSL)
- [ ] L'API doit pouvoir vérifier que le client est bien un service officiel d'Optiroom (Clef publique/privée ?) et rejetter toutes les requêtes qui ne proviennent pas d'une sources authentifiée
- [ ] (Sprint 2) L'API doit pouvoir vérifier que l'utilisateur qui demande l'accès (lecture ou écriture) possède les droits suffisant pour effectuer une opération
- [ ] L'API doit garantire l'atomicité des opérations
- [ ] Les données renvoyé par l'API doivent être formaté en JSON
- [ ] `GET` L'API doit pouvoir retourner une liste des locaux
- [ ] `GET` L'API doit pouvoir retourner toutes les informations sur un local demandé
- [ ] `GET` L'API doit pouvoir retourner l'état d'un local `AVALIABLE`, `BUSY`, `CLOSED`, `N/A`
- [ ] `GET` L'API doit pouvoir retourner l'état général du système
- [ ] `GET` MOTD (à remplir)
- [ ] `POST` L'API doit pouvoir créer un nouveau local et s'assurer qu'il soit unique et non présent dans le système

- [ ] `POST` L'API doit pouvoir mettre à jour les informations d'un local et s'assurer que les informations soient correctement mise à jour
- [ ] `DELETE` L'API doit pouvoir supprimer un local et s'assurer que la suppression soit faite correctement et proprement
- [ ] A terme, L'accès à l'api doit formatté en cette forme : `api.optiroom.net/{AUTHCLIENT}/{AUTHUSER}`
### `GET`
- `/rooms` renverra une liste des locaux
- `/rooms/full` renverra une liste des locaux et leurs spécificité
- `/room/{roomID}/` renverra les informations complète sur un local
- `/room/{roomID}/state` renverra l'état du local
- `/room/{roomID}/{spécificité}` renverra la valeur lié à la spécificité renseignée
- `/system` renverra l'état de l'installation

### `POST`


### `DELETE`
