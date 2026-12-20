# Métabole

Atlas interactif et simplifié du métabolisme humain, en français.

*An interactive, simplified map of human metabolism (in French): 21 pathways, from glycolysis to purine synthesis, on a single page.*

**Voir le site : https://1thewebwizard1.github.io/metabole/**

[![Carte de Métabole : glycolyse, cycle de Krebs, β-oxydation, cycle de l'urée et autres voies du métabolisme humain](preview.png)](https://1thewebwizard1.github.io/metabole/)

Métabole réunit 21 voies métaboliques sur une seule carte, réparties en cinq familles : glucides, énergie, lipides, acides aminés et nucléotides. Un clic sur une voie affiche son trajet, une courte explication et un lien vers la carte KEGG correspondante ; un clic sur une molécule montre toutes les voies auxquelles elle participe. La barre de recherche permet de retrouver directement une molécule ou une voie.

## Utilisation

- Faire glisser la carte pour la déplacer, utiliser la molette ou les boutons − et + pour zoomer.
- Touche `/` pour rechercher une molécule ou une voie, `Échap` pour fermer une fiche.
- Sur téléphone, la carte s'ouvre sur la glycolyse et le cycle de Krebs ; le bouton « ☰ Voies » donne accès à la liste complète.

## Limites

La carte est volontairement simplifiée : les compartiments cellulaires, les cofacteurs, la régulation et certains intermédiaires ne sont pas tous représentés. Elle sert à se repérer et à réviser, sans remplacer un cours ni les bases de données de référence.

## Sources

- KEGG, carte du métabolisme humain (hsa01100) : https://www.kegg.jp/pathway/hsa01100
- Reactome, métabolisme humain (R-HSA-1430728) : https://reactome.org/content/detail/R-HSA-1430728

## Technique

Une seule page HTML, sans bibliothèque ni framework : la carte est dessinée en SVG avec du JavaScript natif. Seules les polices (Inter et Space Grotesk) sont chargées depuis Google Fonts. Thème clair ou sombre selon le réglage de l'appareil.

## Autrice

Christina Allam, étudiante à l'Université Claude Bernard Lyon 1. Le code a été écrit avec l'aide d'un assistant IA (Claude).
