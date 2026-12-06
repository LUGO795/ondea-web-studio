# Ondea Web Studio — Signature visuelle premium (Obsidienne, Or & Azur)

Intervention **exclusivement additive** du 2 décembre 2026.
Aucune ligne existante n'a été modifiée, déplacée ni supprimée (vérifié par comparaison
du fichier d'origine : 0 ligne retirée, 0 ligne changée).

## Fichiers ajoutés

| Fichier | Rôle |
|---|---|
| `images/ondea-premium/ondea-premium-signature-sombre.svg` | La rosace monumentale, variante thème sombre (≈ 30 Ko) |
| `images/ondea-premium/ondea-premium-signature-clair.svg` | La même rosace, variante thème clair (≈ 30 Ko) |
| `AJOUTS-ONDEA-PREMIUM.md` | Ce compte rendu |

## Fichier complété (ajout seul)

`index.html` : **un seul bloc ajouté**, juste avant `</body>`, encadré par les commentaires
`AJOUT : SIGNATURE VISUELLE PREMIUM — OBSIDIENNE, OR & AZUR` et
`FIN AJOUT : SIGNATURE VISUELLE PREMIUM`.
Il contient uniquement une feuille de style `<style id="ondea-premium-signature">`.
Pour revenir exactement à la version précédente, il suffit de supprimer ce bloc.

- Aucun élément HTML ajouté, aucun JavaScript, aucune bibliothèque externe.
- Variables préfixées `--opx-…`, animations `ondeaPremiumLueur` et `ondeaPremiumSouffle`,
  fichiers `ondea-premium-…`.
- `politique-de-confidentialite.html`, les images, portraits, vidéos, polices et
  `conges.json` sont inchangés.

## Ce qui a été réutilisé

- **La rosace guillochée** : mêmes courbes polaires que le médaillon et que le filigrane
  `#ofFiligraneMotif` déjà présents (r = rMoy + sin(lobes·t)·amp + sin(3·lobes·t)·amp·0,18).
- **Les deux ondes du logo** (or au-dessus, azur en dessous), comme sur le sceau de la
  dernière scène.
- **La palette existante** : or champagne `#E8D3A0` / `#F2CD5C`, azur, or profond
  `#7A5A08` / `#5A4100` en thème clair.
- **Les emplacements déjà prévus** : les pseudo-éléments `::before` / `::after` des
  sections, libres jusqu'ici, sous la couche de contenu `.wrap` (z-index 1), selon la
  même logique que les filigranes et l'aurore existants.

## Les trois dispositifs

**A. Signature monumentale en filigrane.** Une grande rosace guillochée avec sa minuterie
de cadran, un anneau « ONDEA WEB STUDIO · DRAGUIGNAN · MMXXVI » et les deux ondes au
cœur. Un trait d'ombre légèrement décalé sous chaque ligne lui donne l'aspect d'une
gravure. Sur ordinateur, elle reste fixe derrière la page, décalée vers la droite, et
apparaît d'une section à l'autre. Elle n'est pas posée sur l'Identité, où le vrai
médaillon est déjà exposé, ni sur la dernière scène, qui a son propre filigrane.

**B. Lignes architecturales.** Deux filets or alignés sur les marges de la colonne de
lecture, deux lignes azur aux tiers, une trame de 12 colonnes presque invisible et des
horizontales espacées. Tous les 48 rem, une petite croix et un cercle marquent une
intersection. La rosace ajoute ses axes, ses diagonales et son cadre. Tout est fait en
dégradés CSS.

**C. Halos or et azur.** Trois lumières radiales douces par section, placées
différemment dans chacune. Elles s'allument lentement quand la section arrive à
l'écran, sur les navigateurs qui gèrent les animations liées au défilement. Ailleurs,
elles restent fixes. Dans l'en-tête, une lumière azur respire très lentement : son
opacité change sur 16 s, sans aucun clignotement. La lueur dorée qui existait déjà est
conservée.

## Accessibilité et compatibilité

- `pointer-events: none` sur toutes les couches, toujours sous le contenu. Les 84
  liens, boutons et champs testés restent cliquables, exactement comme avant.
- **Contraste renforcé et maximal** (bouton du site), **couleurs forcées** (Windows),
  `prefers-contrast: more` et **impression** : tout est retiré.
- **Moins de mouvement** : aucune animation, et la rosace défile avec la page, donc
  aucun effet de profondeur au défilement.
- **Tablettes et mobiles** : la rosace est attachée à chaque section, plus grande et à
  moitié hors champ, et la trame fine est retirée.
- Thèmes clair et sombre : une variante de rosace et des couleurs propres à chacun.
- Aucune largeur de page ajoutée (pas de défilement horizontal), aucune erreur de console
  nouvelle, tailles de texte (jusqu'à 135 %) et navigation au clavier inchangées.
