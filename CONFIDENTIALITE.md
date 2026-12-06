# Radio DMFI — politique de confidentialité

*Dernière mise à jour : décembre 2026.*

Radio DMFI est une radio tactique pour les joueurs de la faction MilSim DMFI. Elle est
éditée à titre bénévole par les responsables de la faction. Cette page décrit les
données que l'application utilise et ce qu'elles deviennent.

## Microphone

Le micro n'est utilisé **que lorsque tu maintiens la touche d'alternat**. Ta voix est
compressée (codec Opus) puis envoyée au serveur relais de la radio, qui la retransmet
en direct aux joueurs à l'écoute de la même fréquence. **Aucune émission n'est
enregistrée** : le son n'est ni stocké ni analysé.

## Compte Discord

La connexion se fait avec Discord (OAuth2, autorisation « identify » et lecture de tes
rôles sur le serveur DMFI). La radio reçoit ton identifiant Discord, ton pseudo et tes
rôles DMFI ; elle s'en sert uniquement pour t'attribuer ton poste radio (unité,
indicatif, fréquences). Elle ne reçoit **ni ton mot de passe, ni ton adresse e-mail,
ni tes messages**.

## Journaux du serveur

Le serveur relais tient un journal technique : date et heure de connexion, adresse IP,
identifiant Discord, version de la radio, début et fin des émissions (sans le son).
Il sert à résoudre les pannes et à bloquer les abus. Il est conservé **30 jours**
puis effacé automatiquement.

## Sur ton ordinateur

Tes réglages (touche d'alternat, micro, fréquences mémorisées) et le journal de
l'application sont enregistrés dans `%APPDATA%\RadioDMFI`, sur ton ordinateur
uniquement.

## Partage

Aucune donnée n'est vendue, ni partagée avec des tiers, ni utilisée pour de la
publicité. Aucun outil de statistiques ou de pistage n'est intégré.

## Tes droits

Tu peux demander à consulter ou à effacer les données qui te concernent en écrivant
aux responsables de la faction sur le serveur Discord DMFI. Pour arrêter tout
traitement, désinstalle l'application et retire l'autorisation de « Radio DMFI » dans
Discord (Paramètres utilisateur → Applications autorisées).
