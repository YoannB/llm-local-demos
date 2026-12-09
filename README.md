# Démos de jeux générés par des LLM en local

Mis à jour le 9 décembre 2026. Modèle en cours de test : Qwen 4 35B A3B, sorti le 4 décembre 2026.

Des petits jeux en HTML (snake, tetris, mini Minecraft) écrits par des modèles qui tournent en local, sur un PC de jeu grand public. Les fichiers sont publiés tels que les modèles les ont produits, sans retouche.

Page des démos : `index.html` (GitHub Pages).

## Matériel

- RTX 3080 Ti 12 Go de VRAM, 32 Go de RAM
- LM Studio 0.4.30, modèle utilisé depuis un autre PC via LM Link
- Contexte : 65 536 tokens

## Le chemin jusqu'ici

Pourquoi ces trois jeux : si un modèle local ne sait déjà pas faire une page HTML dans un simple chat, il n'a aucune chance de faire mieux en agent, dans OpenCode, avec un vrai projet. Ces tests m'évitent de perdre du temps en agentique pour rien.

- **Mai à août 2026, la prise en main** : Qwen 3.5 9B, Qwen 3.6 27B, Gemma 4 E4B et 12B, Bonsai 27B. Des tests de vitesse ([mon post de mai sur les IA en local](https://www.linkedin.com/feed/update/urn:li:activity:7466170246505287681/)), puis, fin août, une classe JavaScript à coder avec ses tests : trop simple pour départager, chaque modèle fait un peu ce qu'il veut, sans rien tester pour valider.
- **Fin août 2026, Gemma 4 12B** : rapide et agréable, mais pas assez puissant. Sans rôle d'agent, il rate le snake ; avec le rôle qu'il a lui-même écrit, il réussit le snake et le tetris mais rate le Minecraft ; sans le rôle, il finit par sortir un petit Minecraft très vide.
- **Fin août et septembre 2026, Qwen 3.8 27B** : j'ai suivi sa sortie, mais je n'ai pas réussi à le faire tourner correctement sur ma config. La version officielle plafonnait à 5 à 7 tokens/s, et la version 2 bits ratait le tetris.
- **Septembre 2026, Gemma 4 E4B en version JEV** : jevify-gemma4-e4b en Q8_0, environ 100 tokens/s, pour de l'analyse de textes et d'images, sans test de jeu ([mon post du 22 septembre](https://www.linkedin.com/feed/update/urn:li:activity:7508135151663587330/)).
- **Décembre 2026, Qwen 4 35B A3B** (sorti le 4 décembre) : il réussit les trois jeux, à 40 à 70 tokens/s selon la quantification.

## Les prompts

Les modèles codent et testent avec l'outil js-code-sandbox fourni avec LM Studio.

Le même début pour les trois jeux :

> en utilisant l'outil de code interpreter, est-ce que tu peux me coder un snake game en html et javascript ? tu dois tester de ton côté avant de me donner le code final

- Tetris : avec les pièces par défaut, meilleur score, pièce suivante, combos (x2, x3 ou x4 tetris), bouton démarrer, bouton recommencer après une défaite, clavier AZERTY avec les flèches.
- Mini Minecraft : les fonctionnalités minimales, avec des arbres, de la pelouse, des rochers, un ciel avec un soleil, et des outils.

## Qwen 4 35B A3B

Un MoE : 35B de paramètres, environ 3B actifs par token (8 experts sur 256 par couche, plus 1 expert partagé). L'attention de toutes les couches reste sur le GPU, une partie des experts passe en RAM, et un cache en VRAM garde les experts les plus utilisés.

| Quantification           | Taille   | Vitesse en session longue | Tests courts     |
| ------------------------ | -------- | ------------------------- | ---------------- |
| IQ2_M (Unsloth)          | 28,40 Go | environ 62 tokens/s       | 65 à 75 tokens/s |
| Q4_K_M (paquet officiel) | 36,98 Go | environ 42 tokens/s       | 50 à 55 tokens/s |

Premier essai en IQ2_M, avec les réglages par défaut : 14 à 15 tokens/s.

### Réglages (onglet Load de LM Studio)

| Réglage                                                  | Valeur                                                   |
| -------------------------------------------------------- | -------------------------------------------------------- |
| GPU Offload                                              | 41/41 couches, réglé à la main                           |
| Number of layers for which to force MoE weights onto CPU | 34                                                       |
| MoE Expert Cache                                         | 3072 Mo (à 4096 Mo, la RAM commence à saturer en Q4_K_M) |
| Speculative Decoding (MTP)                               | 1 token de draft                                         |
| Evaluation Batch Size / Physical Batch Size              | 2048 / 1024                                              |
| Cache K et V                                             | Q8_0                                                     |
| Flash Attention                                          | activé                                                   |
| mmap                                                     | activé                                                   |
| Number of Experts                                        | 8 (valeur par défaut du modèle)                          |

### La méthode

1. Forcer le GPU Offload au maximum : LM Studio surestime la mémoire nécessaire pour ce modèle (une table d'embeddings lue à la volée, comptée en VRAM) et ne mettait que 18 couches sur 41 sur le GPU.
2. Fixer à 30 les couches « MoE sur CPU » et mettre le cache MoE à 1024 Mo. Charger le modèle, regarder le Gestionnaire des tâches, et baisser le nombre de couches jusqu'à ce que la VRAM soit proche de sa limite sans que rien ne passe en mémoire partagée (environ 11,3 Go sur 12).
3. Ensuite, augmenter ce nombre de 2 ou 4 couches et doubler le cache MoE : la mémoire utilisée reste à peu près la même, et le cache compte plus pour la vitesse (c'est mon avis). Après des tests de vitesse à chaque niveau, j'ai gardé 34 couches et 3072 Mo. En dessous de 1024 Mo, la vitesse s'effondre ; à 4096 Mo, la RAM commence à saturer en Q4_K_M.
4. MTP à 1 token : à 2, la vitesse baisse (63,6 contre 70,8 tokens/s).

Après un message court, il reste environ 10 Go de RAM libre en IQ2_M, et environ 4 en Q4_K_M.

![Gestionnaire des tâches et statistiques de LM Studio à la fin du Minecraft en Q4_K_M](assets/perf-minecraft-q4_k_m.png)

Fin du Minecraft en Q4_K_M, le 9 décembre : 45 tokens/s sur la dernière réponse, VRAM à 11,5 sur 12 Go, RAM à 30,1 sur 31,8 Go, presque rien en mémoire partagée (0,3 Go), et 340 043 tokens de conversation pour un contexte de 65 536. La conversation a dépassé plus de 5 fois le contexte réglé, et le modèle a tenu jusqu'au bout, corrections comprises. Les 340k sont le total de la conversation, pas le contexte. Avec le réglage Truncate Middle de LM Studio, le modèle ne voyait qu'environ 64k tokens à la fois. Sur mes autres tests, je n'avais jamais dépassé 100 % du contexte sans plantage.

### Les démos

| Jeu       | Quantification | Réglages                  | Vitesse (médiane / max) | Remarque                                       |
| --------- | -------------- | ------------------------- | ----------------------- | ---------------------------------------------- |
| Snake     | IQ2_M          | 30 couches, cache 2048 Mo | 36 / 53 tokens/s        | avant les réglages finaux                      |
| Tetris    | IQ2_M          | réglages finaux           | 63 / 79 tokens/s        |                                                |
| Minecraft | IQ2_M          | réglages finaux           | 61 / 73 tokens/s        | contexte plein avant la fin de la conversation |
| Snake     | Q4_K_M         | cache 1024 Mo             | 35 / 39 tokens/s        |                                                |
| Tetris    | Q4_K_M         | cache 1024 Mo             | 34 / 39 tokens/s        |                                                |
| Minecraft | Q4_K_M         | réglages finaux           | 42 / 57 tokens/s        | après 4 corrections, 340 000 tokens au total   |

## Les deux Minecraft de Qwen 4, vus par Claude Opus 5.5

J'ai demandé à Claude Opus 5.5 de lire et comparer le code des deux versions. Son avis :

- **IQ2_M (2 bits), du premier coup, 49 100 tokens : le moteur le mieux conçu.** Monde découpé en chunks de 16 x 16 avec seulement les faces visibles dessinées, textures dans un atlas généré par le code, ombrage par face, trois outils (pioche, hache, pelle) qui accélèrent chacun certains blocs, bloc visé encadré qui se fissure pendant le minage, nuages qui dérivent. Il manque le craft : les outils sont donnés d'office.
- **Q4_K_M, après 3 corrections, 198 500 tokens : le plus de jeu.** Un début de craft (bois, planches avec C, pioche avec 3 planches et 2 bois), la pierre qui exige une pioche, des feuilles qui donnent parfois du bois, la course avec Maj, des messages à l'écran, la lumière du soleil. En revanche, tous les blocs sont dessinés, même cachés, et chaque bloc cassé reconstruit tous les blocs du même type : ça passe sur un monde de 64 x 64, mais c'est moins bien conçu.

Mon avis : la version 2 bits est sympa, mais la Q4 a un début de craft. Un essai chacun ne suffit pas pour dire qu'une quantification code mieux que l'autre.

## Bonus : le pélican à vélo

Le test « Generate an SVG of a pelican riding a bicycle », découvert récemment, fait avec Qwen 4 35B A3B en Q4_K_M le 7 décembre 2026 : 2 879 tokens, à 14 tokens/s, avant mes réglages finaux. Les réglages changent la vitesse, pas le résultat.

![Pélican à vélo en SVG par Qwen 4 35B A3B](assets/pelican-q4_k_m.svg)

## Tous les modèles

Dans chaque case : le nombre de tokens écrits par le modèle pour arriver au jeu, corrections comprises (toutes les générations de la conversation). Une case « Échec » veut dire que le modèle n'a pas réussi à produire un jeu qui fonctionne, ou n'a pas pu le finir.

| Date               | Modèle                                               | Vitesse observée    | Premier test                                             | Snake          | Tetris         | Mini Minecraft |
| ------------------ | ---------------------------------------------------- | ------------------- | -------------------------------------------------------- | -------------- | -------------- | -------------- |
| mai 2026           | Qwen 3.5 9B                                          | environ 90 tokens/s | discussion                                               | non testé      | non testé      | non testé      |
| mai 2026           | Qwen 3.6 27B                                         | environ 4 tokens/s  | discussion                                               | non testé      | non testé      | non testé      |
| mai et juin 2026   | Gemma 4 E4B                                          | 107 à 129 tokens/s  | discussion, vitesse, premiers essais avec OpenCode       | non testé      | non testé      | non testé      |
| juin 2026          | Gemma 4 12B                                          | environ 59 tokens/s | discussion                                               | non testé      | non testé      | non testé      |
| août 2026          | Bonsai 27B                                           | 28 à 71 tokens/s    | classe TypeScript, puis classe JavaScript avec ses tests | non testé      | non testé      | non testé      |
| août et sept. 2026 | Gemma 4 12B QAT, prompt standard                     | 68 à 75 tokens/s    | classe JavaScript avec ses tests                         | Échec (37 800) | non testé      | 4 700          |
| août 2026          | Gemma 4 12B QAT, avec un rôle d'agent                | 68 à 75 tokens/s    | non testé                                                | 4 200          | 22 100         | Échec (83 800) |
| août 2026          | Qwen 3.8 27B (paquet officiel)                       | 5 à 7 tokens/s      | discussion                                               | 9 600          | n/a (déduit)   | 14 400 (bugué) |
| août et sept. 2026 | Qwen 3.8 27B IQ2_XXS                                 | 19 à 42 tokens/s    | non testé                                                | 2 800          | Échec (62 400) | n/a (déduit)   |
| sept. 2026         | Gemma 4 E4B en version JEV (jevify-gemma4-e4b, Q8_0) | 90 à 104 tokens/s   | analyse de textes et d'images                            | non testé      | non testé      | non testé      |
| déc. 2026          | Qwen 4 35B A3B IQ2_M                                 | environ 62 tokens/s | vitesse                                                  | 9 600          | 44 300         | 49 100         |
| déc. 2026          | Qwen 4 35B A3B Q4_K_M                                | environ 42 tokens/s | vitesse, un pélican à vélo en SVG                        | 13 100         | 54 600         | 198 500        |

- **Vitesse observée** : pour Qwen 4, la médiane sur de longues sessions avec les réglages finaux ; pour les autres, la plage relevée sur mes tests d'août et septembre, avec une version plus ancienne de LM Studio. Ce ne sont pas des mesures faites dans les mêmes conditions.
- **Le cheminement avec Gemma 4** : (1) snake avec le prompt standard, trois essais ratés, qui ne donnent pas envie de passer au tetris ; (2) je demande à Gemma d'écrire lui-même un rôle d'agent, en anglais, que j'ajoute en tête du prompt : le snake passe ; (3) avec ce rôle, le tetris passe aussi, mais le Minecraft échoue, deux fois ; (4) le 8 septembre, je reteste le Minecraft sans le rôle : il tourne, mais il est très vide.
- **déduit** : la conversation n'a pas été exportée ; le modèle est déduit des dates et des autres conversations du même jour.
- Le Minecraft de Qwen 3.8 officiel se lance, mais on apparaît sous la map ; la correction demandée a été interrompue.

Le prompt de départ de chaque jeu, mes interventions telles qu'écrites et leur résultat sont dans `data/demos.json`, et s'affichent avec le bouton « i » de la page (les données sont aussi intégrées dans `index.html`, pour que la page fonctionne même ouverte en local).

Les tokens lus (le contexte relu à chaque étape) sont bien plus nombreux : par exemple 3,5 millions pour le Minecraft en Q4_K_M.

## Limites

- Les vitesses dépendent de la machine, de la conversation et du cache : ce sont des mesures personnelles, pas un benchmark.
- La qualité en 2 bits reste à juger sur des tâches réelles.
- Les jeux ont été demandés et testés sur ordinateur, avec un clavier et une souris : sur mobile, ils risquent de ne pas être jouables.
- Le mini Minecraft de Gemma 4 vient d'un essai du 8 septembre, retrouvé dans une conversation : il tourne, mais le monde est très vide et les déplacements ne fonctionnent bien que dans une direction.
- D'un essai à l'autre, le même prompt peut donner un résultat différent : ces démos sont un essai chacune, pas une moyenne.
- Les mini Minecraft chargent three.js depuis un CDN : il faut une connexion.

---

Tests et page : Yoann Barbier · [ezjsdev](https://ezjsdev.netlify.app)
