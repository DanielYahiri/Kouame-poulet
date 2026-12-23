# Kouamé Poulet

Application de gestion que j'ai conçue et développée pour un éleveur de San Pedro, en Côte d'Ivoire. Il tient deux fermes : l'une de poulets de chair, l'autre de poules pondeuses. L'application est en service chez lui depuis 2026.

**Projet client · 2026 · React · Supabase / PostgreSQL · PWA**

> Ce dépôt est une vitrine. Le code de production appartient au client et reste privé. Les captures ont été réalisées sur un jeu de données fictif : aucune donnée personnelle ni donnée du client n'a été utilisée.

📄 Présentation complète : [français](presentation_FR.pdf) · [English](presentation_EN.pdf)

<p>
  <img src="captures/tableau-de-bord.png" width="32%" alt="Accueil">
  <img src="captures/saisie-du-jour.png" width="32%" alt="Saisie du jour">
  <img src="captures/bilan-par-lot.png" width="32%" alt="Bilan par lot">
</p>

## Le point de départ

**Avant.** Le suivi tenait dans des cahiers et des messages WhatsApp. Les employés notaient les morts et l'aliment du jour ; le propriétaire gardait les ventes et les dettes des clients sur papier, parfois de mémoire.

**Le problème.** En fin de lot, personne ne savait vraiment ce qu'il avait rapporté. Le stock d'œufs par calibre était approximatif, et les clients en retard de paiement étaient relancés au hasard.

**Ce que j'ai fait.** J'ai recueilli le besoin auprès du propriétaire, modélisé la base de données, puis développé une application qui s'installe sur téléphone. Les employés saisissent leur journée en une minute ; le propriétaire suit ses stocks, ses ventes et ce que rapporte chaque lot.

**La refonte de décembre 2026.** Après quelques mois d'usage, j'ai repris toute l'interface pour le téléphone : une barre d'onglets en bas de l'écran, un bouton retour qui ramène là où l'on était, un mode sombre et une visite guidée.

## Les modules

| Module | Contenu |
| --- | --- |
| Saisie du jour | Morts, température, œufs ramassés par calibre, aliment, eau donnée, vaccins et médicaments |
| Stocks | Aliment, œufs par calibre, poulets abattus ; chaque saisie et chaque vente les met à jour |
| Ventes et paiements | Commandes modifiables, paiements en plusieurs fois, avances des clients, situation de paiement envoyée en PDF |
| Clients | Groupes de fidélité, impayés par ancienneté, ventes par quartier sur une carte |
| Dépenses | Achats par poste et par fournisseur, aliment rattaché au lot qu'il nourrit, salaires, dépenses à venir |
| Bilans et rappels | Bilan par lot, comparé aux cinq derniers (coût d'un poulet, ventes en gros et au détail, reste à encaisser) ; rappels de vaccins, d'échéances et de relevés oubliés |

## Ce que les données apportent à l'éleveur

Tout part de ce que l'équipe saisit chaque jour. La ferme n'a ni capteurs ni objets connectés.

**Le lot en cours est-il dans la norme ?** Mortalité, aliment par poulet et indice de consommation (kg d'aliment pour 1 kg de poulet) sont comparés aux lots précédents au même âge. Au 30ᵉ jour, on voit déjà si le lot dérive.

**Combien a rapporté chaque lot ?** Chaque vente revient au lot d'où vient le poulet ou l'œuf. Le coût d'un poulet se compte sur les poulets élevés, vendus ou non, et les ventes se lisent en gros et au détail plutôt qu'en prix moyen. Chez les pondeuses, l'aliment compte quand il est mangé.

**Quels clients rappeler cette semaine ?** J'ai testé quatre méthodes de regroupement sur les vrais clients : k-means, CAH, mélange gaussien et DBSCAN. Le k-means sur récence, fréquence et montant sépare le mieux les groupes (silhouette 0,40, contre 0,37 et 0,26). L'application en tire chaque semaine une courte liste de clients à appeler.

**Quand vend-on, et qui doit encore ?** Le calendrier des ventes fait ressortir les jours forts de la semaine. Les impayés sont classés par ancienneté, pour relancer d'abord les dettes les plus vieilles.

<p>
  <img src="captures/suivi-du-lot.png" width="32%" alt="Suivi du lot comparé aux lots précédents">
  <img src="captures/clients-a-relancer.png" width="32%" alt="Clients à relancer">
  <img src="captures/calendrier-ventes.png" width="32%" alt="Calendrier des ventes">
</p>

## Des chiffres justes, parce que la saisie l'est

Les règles métier sont dans la base PostgreSQL, pas seulement à l'écran. Une vente, une ponte ou une correction passe par une fonction ou un déclencheur qui met à jour, dans la même transaction, le stock, l'effectif du lot et le reste à payer. Une vente qui dépasse le stock est refusée.

Chaque modification est gardée dans un journal (qui, quoi, quand, avant et après). Les droits sont vérifiés ligne par ligne selon le rôle (Row Level Security). Ce journal a déjà servi : un écart sur le stock d'œufs a été expliqué en reprenant l'historique des ventes, des annulations et des corrections de ponte.

## Architecture

```
Téléphone                    Supabase                         Analyse
React (Vite), installable  → PostgreSQL : tables, vues,     → Export en un clic : CSV,
comme une app, hébergée      déclencheurs, fonctions, RLS ;   bilan de chaque lot et
sur Cloudflare Pages         authentification, notifications  carnet Jupyter (pandas)
```

En chiffres : 2 fermes, 12 écrans, 3 profils d'accès, 1 export pour l'analyse.

## La suite

Avec quelques mois d'historique, je prévois une alerte de mortalité qui croise les relevés quotidiens et la météo, et une estimation du nombre de jours d'aliment restant.

---

YAHIRI Boh Daniel · Master 2 Data Science & IA, Université Félix Houphouët-Boigny · [LinkedIn](https://linkedin.com/in/yahiri-boh-daniel-35a532392)
