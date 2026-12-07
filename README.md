# NOVA STREET - Copie de recette locale avec images

8 pages HTML et Design System. Les liens de navigation ont ete adaptes lors de la
premiere recette. Cette revision ajoute les 26 JPEG exportes des noeuds photo
Stitch, copies sans reencodage, et remplace les URL photo et les chemins relatifs
incorrects par ../images/. Les scripts de logique et les styles sont conserves.

## Lancement sous Windows
1. Extraire cette archive dans un nouveau dossier et conserver la version precedente.
2. Ouvrir le dossier NOVA_STREET_recette_locale dans VS Code.
3. Ouvrir accueil/code.html, puis clic droit > Open with Live Server.
4. Pour le parcours mobile, ouvrir accueil_mobile/code.html avec Live Server,
   puis utiliser le mode appareil du navigateur (390 px).
5. Utiliser le meme serveur et le meme port pour conserver le localStorage.

## Dependances et limites
Les photographies sont locales. Internet reste requis pour Tailwind CDN,
Google Fonts et Material Symbols. Aucun backend ni paiement reel.
Les liens image et la syntaxe JavaScript ont ete controles statiquement.
Les tests de rendu, navigation, galerie et accessibilite restent a effectuer.
Les JPEG proviennent du ZIP des noeuds photo Stitch (screen.jpeg) ; leur
identite bit a bit avec les ressources sources internes n'est pas verifiable.
Les fichiers image exportes sont conserves octet pour octet.
