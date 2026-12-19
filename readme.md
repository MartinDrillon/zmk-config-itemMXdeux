<h1 align="center">ITEMX2</h1>



ITEMX2 est un clavier en deux parties de 46 touches fonctionnant avec [ZMK](https://github.com/zmkfirmware/zmk) et utilisant une SEEED XIAO BLE comme microcontrolleur. Il a été conçu avec KiCad et Rhino.


C’est la cinquième itération d’un projet dont le but est de créer un clavier ergonomique ayant 5 touches de pouces par main et utilisant une répartition des caractères adaptés du [BÉPO](https://bepo.fr/wiki/Accueil).


![IteMX2](IMG_20260218_210346.jpg)
![IteMX2](IMG_20260218_210424.jpg)

Pour plus de détail sur le projet, voir ici : [https://github.com/MartinDrillon/ITEMX](https://github.com/MartinDrillon/ITEMX)

## Couche musicale `music_layer` (MetaClavicore)

En plus des couches bureautiques BÉPO, `config/diteMX.keymap` embarque une
couche musicale `music_layer` destinée au compagnon PC `bridge/` (clavicore) :

- **45 codes HID simples et uniques** sur les 45 touches de jeu
  (`A..Z`, `N1..N9` sur les 35 doigts `0..10, 12..35` ; `F13..F22` sur les 10
  pouces `36..45`) : aucun modificateur, aucun tap-hold, aucun doublon —
  0 ms de latence pendant le jeu.
- **Bascule de couche sur `ç` (position 11)** : maintien ≥ **350 ms**
  (`flavor = "tap-preferred"`) bascule `default_layer ↔ music_layer` et envoie
  une impulsion `F24` (entrée) / `F23` (sortie) détectée par `bridge/` ;
  un appui bref tape `ç` normalement en couche bureautique.
- Les **22 combos bureautiques actifs** (dont `bt_profile_0..2` et
  `bt_clear`) sont restreints aux couches bureautiques
  (`layers = <default lower raise>;`) : ils ne se déclenchent jamais en
  `music_layer`.
- **Couche flèches `arrow_layer` (index 4)** : le combo **`combo_unicode_arrow`**
  (`33 34`, `c` + `z`, restreint à `layers = <default>;`, `timeout-ms = 70`,
  `require-prior-idle-ms = 150`) déclenche `<&sl_arrows arrows>` (sticky layer
  de 5 s, `quick-release`, `bindings = <&mo>`). Les 10 positions prévues (pos `0`
  et pouces `36, 37, 39..45`) appellent 10 macros `uni_*` générées par
  `UNI(NAME, D1..D4)` (`wait-ms = 20`, `tap-ms = 20`) qui envoient
  `<&macro_tap &kp K_APP &kp BP_U &kp D1 &kp D2 &kp D3 &kp D4 &kp ENTER>` :
  saisie Unicode `U+XXXX` via **WinCompose** (pré-requis : WinCompose installé
  avec `unicode_input = True` et touche Compose réglée sur `Menu`/`Apps` =
  `VK.APPS`, sous layout BÉPO Windows ; aucun fichier `.XCompose`, aucune
  dépendance à Verr Num ni à `bridge/`). Mapping : `0→↮ (U+21AE)`,
  `36→⥢ (U+2962)`, `37→↼ (U+21BC)`, `38→&trans (e)`, `39→⥔ (U+2954)`,
  `40→⥣ (U+2963)`, `41→⥥ (U+2965)`, `42→⥙ (U+2959)`, `43→⥎ (U+294E)`,
  `44→⇁ (U+21C1)`, `45→⥤ (U+2964)` ; `&trans` sur toutes les autres positions.
  Compatible avec `bt_profile_2` (`33 34 35`, 50 ms) : 3 touches < 50 ms =
  profil Bluetooth 2, `33+34` seuls = couche flèches (fenêtre complète de
  70 ms). Tant que `arrow_layer` est active, les 22 combos bureautiques
  restent inactifs.
- **Aucune note musicale dans ZMK** : l'iteMX2 n'embarque aucune connaissance
   du keymap du Clavicore ; modifier `clavicore/.../keymap.c` ou la
   configuration PC `bridge/` ne nécessite jamais de reflasher l'iteMX2.
- Compilation inchangée : **GitHub Actions** (`build.yaml`) produit les
  `.uf2` `diteMX_left` / `diteMX_right` (`xiao_ble//zmk`) à chaque push.





