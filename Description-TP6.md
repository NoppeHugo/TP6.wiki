# Description du script Traceroute

J'ai conçu un script Python pour l'exercice "Traceroute" du TP6. Il permet d'explorer le chemin réseau emprunté par les paquets IP vers une destination donnée, en prenant en entrée une URL ou une adresse IP, et renvoie la liste des adresses IP des différents sauts.

## Fonctionnalités

- **`-p` / `--progressive`** : Affiche les adresses IP des sauts au fur et à mesure de leur découverte.  
- **`-o` / `--output-file`** : Enregistre le résultat dans un fichier spécifié par l'utilisateur.

## Choix de conception et explications

J'ai utilisé la bibliothèque `subprocess` pour exécuter les commandes système, car elle offre une grande flexibilité. En particulier, `subprocess.Popen` m'a permis d'implémenter l'option `--progressive` en affichant les résultats en temps réel.  

J'ai également ajouté une gestion des erreurs pour garantir le bon fonctionnement du script en cas d'entrée invalide ou d'échec d'une commande.

Ce projet m'a permis d'appliquer des notions vues en cours, comme l'exécution de processus et les bonnes pratiques pour les scripts en ligne de commande.

## Vidéo de démonstration

Une vidéo illustrant le fonctionnement du script est disponible sur le [lien vers la vidéo].

## Utilisation de l'IA générative

L'IA m'a assisté pour la rédaction de certaines parties du code et m'a guidé sur l'utilisation optimale de `subprocess.Popen`. Cette approche m'a permis de produire un script efficace tout en consolidant ma compréhension des concepts techniques.
