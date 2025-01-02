# Class Pion test unitaire

## Introduction
La classe Pion permet de gérer le déplacement d'un pion sur un plateau de jeu.

## Cas testés
### Normaux :

- Déplacement en avant d'une valeur positive
- Reculer avec une valeur valide
- Vérification de la position

### Limites :

- Reculer jusqu'à 0
- Déplacer avec des valeurs très grandes
- Déplacement avec une valeur négative


## Résultats
Tous mes test fonctionnent 
![image](https://github.com/user-attachments/assets/52de246e-5467-4269-925f-1695b272fbb9)

## Conclusion
Le code semble robuste face a la plupart des erreurs comme le déplacement négatif, cependant j'ai ajouté une condition dans ma class pion pour que le nombre de pas doit être positif
