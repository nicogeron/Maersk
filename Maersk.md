# Analyse de l’incident de sécurité chez Maersk (NotPetya)

## L’attaque et ses conséquences pour Maersk

En juin 2017, Maersk est frappé par l’attaque NotPetya, qui entre par un système tiers et se propage très rapidement dans son réseau mondial.
A cause d'un manque de segmentation du réseau, le malware a pu se propager dans tout le réseau en quelques minutes et faire des dégats iréversibles dans l'heure.
L’entreprise doit alors réagir et essayer de continuer de tourner malgré la quasi totalité de son réseau informatique hors d'usage et a donc du rapidement trouver des solutions tierces via leurs partenaires entre autre pour résoudre le problème et continuer de travailler.
Cet incident met en évidence à quel point Maersk dépendait de son IT pour assurer son activité quotidienne.

## Points clés abordés dans la conférence

1. On ne peut pas tout empêcher
En informatique, il est impossible d'être à l'abris du à son évolution contante, que des nouvelles failles sont trouvées tous les jours et que certains acteurs ont des moyens importants.

2. La communication
Dans la conférence, il met en avant que le fait qu'ils aient été franc avec leurs partenaires au niveau de la situation leur a permis d'avoir des aides et de gérer la crise plus vite et avec plus de moyens que s'ils avaient essaié de règler ca de leur côté.

3. La résilience est aussi important que la prévention
Si on ne fait que de la prévention et qu'on a pas de plan dans le cas ou certains services tombent, l'impact est beaucoup plus important que si on a un plan de secours.
Dans le cas ici ils ont du improviser les plans de secours via les groupes whatsapp des jeunes employés par exemple pour travailler en petits groupes et augmenter l'efficacité de la gestion de la crise.

4. Architecture et segmentation
L'attaque a été si rapide en grosse partie à cause du fait que leur réseau était "trop plat" et donc le lateral mouvement était simple. S'ils avaient un réseau avec des VLANS, des services sur des réseaux séparés dont les plus critiques hors connexion, l'impact aurait été vachement moindre.

5. Backups et protection de ceux-ci
Avoir des backups c'est bien mais il faut que la restauration soit efficasse ainsi qu'ils soient protégés (un air gap hors site par exemple) afin d'éviter que ceux-ci soient aussi compromis.

6. Gouvernance et culture
- le soutien de la direction est important pour pouvoir développer les moyens suffisants
- avoir des utilisateus sensibilisés à la cybersécurité permet d'éviter certains problèmes ainsi que de les résoudres plus vite.

7. Lessons learned
Important de ne pas juste remettre tout sur pied puis de continuer comme avant mais justement de se remettre en question et mettre en place ce qu'il faut (via une analyse de risque) pour éviter que cela se reproduise ou du moins que si ca se reproduit, ils soient mieux préparer à gérer l'évènement.

## Timeline résumée de l'incident
Avant l’attaque
- Systèmes informatiques mondiaux très interconnecté
- Dépendances à des systèmes tiers
- Pas/peu de segmentation

Déclenchement
- Introduction du malware via un système tiers
- Propagation rapide dans le réseau interne
- Postes, serveurs et services critiques tombent les uns après les autres

Phase de crise
- Terminaux et systèmes de réservation fortement perturbés
- Cellule de crise IT + métier
- Procédures manuelles pour continuer un minimum d’activité + groupes whatsapp

Reconstruction
- Restauration à partir de systèmes/sauvegardes sains
- Réinstallation de nombreux postes et serveurs
- Reprise progressive des services critiques

Après-crise
- Analyse détaillée de l’incident
- Renforcement : segmentation, sauvegardes, PRA (Plan Reprise Activité) / PCA (Plan Continuité Activité)
- Mise en place d’une gouvernance et d’une culture cyber plus solides

