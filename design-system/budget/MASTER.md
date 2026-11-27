# Système de design — Budget, ambiance « Nature »

Référence unique pour le style des écrans. Ambiance choisie par Fred le 2026-11-13 parmi trois
maquettes (Douceur, Nature, Nuit calme). Les valeurs vivent dans `public/static/style.css`
(variables en tête de fichier) ; le mouvement dans `public/static/app.js`.

## Intention

Une appli où l'on peut passer du temps sans stress : tons de sauge et d'argile, aplats, formes
rondes, rien qui brille ni qui clignote. Le mouvement accompagne, il ne distrait pas.

## Origine

Pistes trouvées avec le skill `ui-ux-pro-max` (`.claude/skills/ui-ux-pro-max/`) :

```bash
S=.claude/skills/ui-ux-pro-max/scripts/search.py
python3 $S "calm soft relaxing wellness friendly" --domain style     # Soft UI Evolution, Nature Distilled
python3 $S "soft organic warm cozy rounded" --domain style           # Nature Distilled, Organic Biophilic
python3 $S "micro interactions easing duration feedback" --domain ux
```

Retenu : « Nature Distilled » / « Organic Biophilic » (tons terreux atténués, coins de 16 à 24 px,
courbes d'arrivée naturelles). Écarté : textures de grain et parallaxe (décor sans utilité ici),
le beige crème et la police à empattements (remplacés par une base sauge et une police sans
empattements, plus lisible pour des chiffres).

## Jetons

| Rôle | Valeur | Contraste |
|---|---|---|
| Fond | `#EDF1E6` | |
| Carte | `#FBFCF7` | |
| Texte | `#22301F` | 12,1:1 sur le fond |
| Texte secondaire | `#57664F` | 5,4:1 sur le fond, 4,8:1 sur le bandeau |
| Bandeau de l'épargne | `#DDE8CC` | |
| Vert feuille (boutons, barres, « fait ») | `#3F6B3A` | blanc dessus : 6,2:1 |
| Argile (dépassement, rappel) | texte `#96481F`, aplat `#B8623A`, fond `#F7E7DC` | 5,4:1 |
| Rouge (risque de découvert seulement) | `#A8261E` sur `#FBE9E6` | 6,1:1 |
| Trait | `#D9E0CD` | |

- **Toujours clair** : pas de thème sombre, quel que soit le réglage de l'appareil (décision de Fred).
- **Police** : Figtree 400 à 800, hébergée dans `public/static/fonts/` (licence OFL). Chiffres tabulaires.
- **Formes** : cartes 22 px, petits blocs 14 px, boutons et étiquettes en pilule. Pas d'ombre.
- **Espacement** : rythme 4 / 8 px (4, 8, 12, 16, 24, 32).
- Les couleurs des banques ne font pas partie du système : elles se règlent dans `config/settings.toml`.

## Ton et couleur

- **Le rouge est réservé au vrai risque** : matelas dépassé, budget supérieur au salaire.
- Un dépassement de poste, un chèque oublié, un crédit en retard sur son objectif : **argile**, et une phrase posée
  (« Le matelas a absorbé 77 €. Tout va bien, il est là pour ça. »).
- Une proposition d'ajustement se présente comme une idée : « Oui, ajuster » / « Plus tard ».
- L'écran du mois s'ouvre sur l'épargne du mois, en grand.
- Un écart porte toujours son signe (`+` ou `−`), un message porte une icône : la couleur ne fait que renforcer.

## Écran du mois

- En tête : bandeau « Ce que je dois » (fond sauge) : total dû en grand, une ligne par crédit ; un objectif de date pas tenable passe en argile, un crédit soldé porte une coche.
- Juste dessous, deux blocs compacts : épargne du mois, et matelas disponible avec un petit anneau (argile quand il est vide).

## Achats et matelas

- Le bouton « Ajouter un achat » est sous le bandeau de l'épargne ; sur téléphone, le champ photo ouvre l'appareil photo.
- Écran d'ajout : la photo et son résultat de lecture en haut, puis montant, date, libellé, « Payé avec » (matelas en premier, postes groupés par compte).
- Matelas à zéro : bandeau et anneau en ton argile, phrase posée (« Le matelas a servi en entier ce mois-ci »). Rouge seulement en dessous de zéro.
- Un imprévu sans photo montre une pastille vide de la même taille que la miniature, pour garder l'alignement.

## Connexion et réglages

- Mise en route, connexion et code à 6 chiffres : une carte étroite centrée, un seul champ principal mis en avant ; le champ du code est grand, centré, chiffres espacés.
- Réglages : une carte par sujet (connexion, sauvegarde, restauration, import), action principale en bouton vert ; tant que le second facteur est désactivé, un rappel en ton argile le propose.
- Codes de secours affichés une seule fois, en grille de deux colonnes, avec la consigne de les ranger ailleurs que sur le téléphone.

## Mouvement

| Élément | Comportement | Durée |
|---|---|---|
| Changement de page | Fondu enchaîné (`@view-transition`) | 260 ms |
| Blocs de la page | Arrivent en cascade, de 12 px plus bas | 600 ms, décalage de 50 ms |
| Montants clés (`data-count`) | Montent de 0 à leur valeur | 1,2 s |
| Anneau du matelas (`data-ring`) | Se remplit | 1,4 s |
| Barres d'avancement (`data-bar`) | Se remplissent l'une après l'autre | 0,9 s |
| Virement coché | Petit rebond, ligne qui s'estompe, sans rechargement | 380 ms |
| Boutons | Se tassent légèrement à l'appui | 180 ms |
| Message de confirmation | S'efface seul après 4,5 s | 600 ms |

- Courbe unique : `cubic-bezier(.22, 1, .36, 1)` (arrivée douce).
- **Amélioration progressive** : la page est complète et au repos sans script ; le serveur rend toujours la valeur finale.
- `prefers-reduced-motion` coupe tout mouvement.

## Enveloppes et tri par banque

- Carte **« Mes enveloppes »** sur l'écran du mois : matelas en premier, puis chaque enveloppe avec une barre fine « dépensé / prévu » et son reste. Enveloppe dépassée : barre et texte en argile, « X pris sur le matelas ».
- Chaque poste porte une étiquette discrète **Facture** ou **Enveloppe** ; une enveloppe affiche « Dépensé … · reste … » à la place du champ Réel.
- Bascule segmentée `.seg` **Par catégorie / Par banque** au-dessus des postes ; lien simple, marche sans script.

## Contraintes techniques

- CSS simple, pas de dépendance, pas de service tiers.
- Pas de style ni de script en ligne dans les gabarits (CSP `default-src 'self'`) ; `app.js` est un fichier local.
- Cibles tactiles de 44 px au moins, focus visible, téléphone d'abord.
