# Karabiner — Totem

`totem-ergo-vers-iso.json` (2026-12-15) : depuis le passage du Totem à Optimot **ERGO** (Windows), la rangée basse gauche
envoie des codes décalés d'un cran. Sur le Mac (Optimot **ISO**), cette règle restitue les anciens codes, pour le Totem seul
(identifiant `0x1209:0x0007`, réglé dans `config/totem.conf`) :

| Le Totem envoie | Karabiner transmet | Caractère Optimot ISO |
|---|---|---|
| `z` | `non_us_backslash` | k |
| `x` | `z` | y |
| `c` | `x` | è |
| `v` | `c` | . |
| `b` | `v` | w |

Les modificateurs tenus sont conservés (⌘. reste ⌘.).

## Installation
1. Copier le fichier dans `~/.config/karabiner/assets/complex_modifications/`.
2. Karabiner-Elements → Complex Modifications → Add predefined rule → « Totem : ERGO -> ISO » → Enable
   (profil actif, aujourd'hui « QMK »).
3. Karabiner-Elements → Devices : vérifier que le Totem (`0x1209` / `0x0007`) a « Modify events » activé.

La règle peut être activée à l'avance : elle ne vise que le nouvel identifiant, donc rien ne change tant que l'ancien
firmware (`0x1D50:0x615E`) est en place. Si macOS lance l'assistant de configuration du clavier au réappairage,
le fermer (Karabiner impose déjà un clavier virtuel ISO).
