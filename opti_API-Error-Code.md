<img src="https://www.optiroom.net/optiroom.svg" alt="Optiroom's Logo" width="100%" height="70">

# Optiroom REST API
T3042 - Projet d'intégration, EPHEC - 2017/18 - Groupe 01 - Optiroom

| Code | Type   | Raison                                                                            |
|------|--------|-----------------------------------------------------------------------------------|
| S001 | SignUp | Un utilisateur avec la même adresse email est déjà présent dans la base de donnée |
| S002 | SignUp | L'adresse email entrée est invalide                                               |
| L001 | Login  | Invalid email address. The user doesn't exist                                     |
| L002 | Login  | Invalid password                                                                  |
| A001 | Data   | L'espace de travail pour lequel les infos ont été envoyée ou demandée n'existe pas|
| B001 |Conflict| La plage horaire à laquelle vous voulez reserver un workspace est déjà occupée    |