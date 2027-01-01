WELCOME TO MIAMI - version 1.4
(Version francaise plus bas)

Replaces the city's made-up brands with the real ones, and Vice City / Leonida with Miami / Florida.
This package leaves the cars alone: for them there is the "Real car logos" mod, which works together
with this one.

WHAT CHANGES
- Signs, raised letters and shop fronts: banks (Chase, Citi, TD Bank, Wells Fargo, Truist), fast food and
  restaurants (McDonald's, Burger King, Taco Bell, Popeyes, Arby's, Dunkin', Starbucks, Pollo Tropical...),
  stores and malls (Sawgrass Mills, Dolphin Mall, Bayside, Nike, Foot Locker, Macy's, Victoria's Secret...),
  hotels, famous bars of Ocean Drive and Calle Ocho.
- New in 1.1: many more mall stores (Bath & Body Works, Hollister, H&M, Coach, Sephora, Pandora,
  Cinnabon...) and the shops of the towns (Louis Vuitton, Gucci, Tiffany & Co., Zara, GameStop, Best Buy,
  CVS, Walgreens, Waffle House, IHOP...).
- New in 1.3: clothes, shoes, bags and watches you can wear (Nike, adidas, Levi's, Louis Vuitton,
  Gucci, Rolex, Omega...), team shirts, a complete Nike store, and real products in groceries, bars and
  pharmacies (Pepsi, Fanta, Monster, Lay's, Doritos, Budweiser, Corona, Advil...).
- New in 1.4: real names of places and shops on the map (838 names), works with CNF, a much lighter
  loader, the clothes that were missing from 1.3, no more old names engraved
  under the new logos, and more than a thousand pictures redone (murals, groceries, bars, tobacco,
  pharmacy, electronics, payment logos).
- Gas stations: Shell, Exxon, Gulf, Sunoco, 76, Citgo, Buc-ee's, 7-Eleven, with their 3D letters.
- Billboards and posters all over the state, in the style of the game's own ads.
- The city: Miami flags, banners and seals, Miami-Dade Transit metro, Kaseya Center, Hard Rock Stadium,
  highway signs with the real names, Florida plates.
- The Sahara depot at the airport becomes Amazon.
- Props: ATM screens, drink machines and fridges (Sprite, Coca-Cola, Dr Pepper, Monster), beer cans and
  posters (Stella Artois, Busch, Modelo, Corona), pumps and oil cans (7-Eleven, Exxon, Mobil, Pennzoil),
  Miami Dolphins jerseys, Rolex watches, Marlboro packs, Fox News microphones, Telemundo screens.
- Signs seen from far away show the real brands too (156 more far models in 1.1).

YOU NEED
- the game, Xbox version 1.0.2.1 (with another version, see "OTHER GAME VERSION" below);
- a launcher that loads the .dll files of its "mods" folder: VIctory Suspect, VIctory, Vodka, Larp,
  Bandaid, LMB (0.9 too), BEER, Hustler, Tequila. Seen in game with LMB 0.8.1 and BEER; LMB 0.9,
  Hustler and Tequila were only tested outside the game. Another launcher of this kind may work too;
  Also CNF, with cnf-loader: see "WITH CNF" below;
- about 12 GB free on the drive of the mods folder.

INSTALL
1. Close the game and its launcher.
2. Unzip the whole folder somewhere (not in the mods folder).
3. Run Install.bat, give the game folder (the one with game_scarlett_master.exe), then the mods
   folder. Building takes about ten minutes.
4. Empty your launcher's cache if it has one (see below).

WITH CNF
1. CNF does not load mods by itself: install cnf-loader first (free, by scarlettdoppler, not included here):
   https://github.com/scarlettdoppler/cnf-loader/releases
2. Run Install.bat and give the CNF folder instead of a mods folder. The installer finds bin\mods, and
   tells you if cnf-loader is missing.
3. Empty CNF's caches: settings, System tab. Or close the game and empty the texture_cache and zlib_cache
   folders in %LOCALAPPDATA%\cnf. Otherwise old brands stay on screen, often until you come close.
   Do it again after each update.

UPDATE
Do the same: the installer replaces the older version.

REMOVE
Run Uninstall.bat: the mods folder goes back to what it was.

OTHER GAME VERSION, OR GAME FILES CHANGED BY ANOTHER MOD
The installer no longer refuses. It tells you what is different and asks "Continue anyway? (y/n)":
- y installs everything that still matches your game. The rest keeps the game's original look, and the
  installer lists it at the end;
- n changes nothing.
Your game files are never written, and Uninstall.bat removes the mod in every case. If only one thing is
listed and you never changed your game, check or repair the game files: one of them may be damaged.

GOOD TO KNOW
- No game file is modified. This package holds neither the game's models nor its pictures, only the
  changes: the installer builds the patches from YOUR game.
- Offline only: the loader turns the archive signature check off in memory.
- Another carswap mod changing the same buildings or pictures may conflict. The installer warns you.
- With the car mod (Real Car Logos 2.2 or later): both share carswap.dll, installed and removed in any order.
- Windows may show a warning, because the program is not signed.
- Cache: LMB keeps a cache of the game files in its cache\dstorage folder, Beer in
  %LOCALAPPDATA%\beer\cache-v07\dstorage, VIctory Suspect too (folder
  named in cache-folder.txt next to the launcher). After installing, close the game and empty that
  dstorage folder, or old signs can come back from afar.
- Not in this package: phone app names and icons, clothing names in the shop menus, car names, truck and bus liveries (they are in the
  car mod).
- Dialogue, subtitles and most mission texts keep the original names, and so do a few made-up towns on the map.
- With Real Car Logos, update both mods: 2.4 and 1.4 share the text table that holds the names.
- Some painted signs keep the old name from afar, most of them tiny. About fifty small shops and a few
  posters are still the game's own.
- Where a logo could not be redone cleanly (gothic or engraved letters, picture too small), the original
  is kept.
- If nothing shows, look at mods\carswap\carswap.log.

------------------------------------------------------------------------------------------------

WELCOME TO MIAMI - version 1.4

Remplace les marques fictives de la ville par les vraies, et Vice City / Leonida par Miami / Florida.
Ce paquet ne touche pas aux voitures : pour elles, il y a le mod "Vrais logos pour les voitures",
qui marche en meme temps que celui-ci.

CE QUI CHANGE
- Enseignes, lettres en relief et devantures : banques (Chase, Citi, TD Bank, Wells Fargo, Truist),
  fast-foods et restaurants (McDonald's, Burger King, Taco Bell, Popeyes, Arby's, Dunkin', Starbucks,
  Pollo Tropical...), magasins et centres commerciaux (Sawgrass Mills, Dolphin Mall, Bayside, Nike,
  Foot Locker, Macy's, Victoria's Secret...), hotels, bars connus d'Ocean Drive et de Calle Ocho.
- Nouveau en 1.1 : beaucoup plus de boutiques des centres commerciaux (Bath & Body Works, Hollister, H&M,
  Coach, Sephora, Pandora, Cinnabon...) et les boutiques des villes (Louis Vuitton, Gucci, Tiffany & Co.,
  Zara, GameStop, Best Buy, CVS, Walgreens, Waffle House, IHOP...).
- Nouveau en 1.3 : vetements, chaussures, sacs et montres a porter (Nike, adidas, Levi's, Louis
  Vuitton, Gucci, Rolex, Omega...), maillots d'equipes, un magasin Nike complet, et de vrais produits dans les
  epiceries, bars et pharmacies (Pepsi, Fanta, Monster, Lay's, Doritos, Budweiser, Corona, Advil...).
- Nouveau en 1.4 : vrais noms de lieux et de magasins sur la carte (838 noms), compatible avec CNF, un
  chargeur bien plus leger, les vetements qui manquaient dans la 1.3, plus d'anciens noms
  graves sous les nouveaux logos, et plus de mille images refaites (fresques, epicerie, bars, tabac,
  pharmacie, electronique, moyens de paiement).
- Stations-service : Shell, Exxon, Gulf, Sunoco, 76, Citgo, Buc-ee's, 7-Eleven, avec leurs lettres en 3D.
- Panneaux publicitaires et affiches dans tout l'etat, dans le style des pubs du jeu.
- La ville : drapeaux, banderoles et sceaux de Miami, metro Miami-Dade Transit, Kaseya Center,
  Hard Rock Stadium, panneaux d'autoroute avec les vrais noms, plaques de Floride.
- L'entrepot Sahara de l'aeroport devient Amazon.
- Objets du decor : ecrans des distributeurs de billets, distributeurs et frigos de boissons (Sprite,
  Coca-Cola, Dr Pepper, Monster), canettes et affiches de bieres (Stella Artois, Busch, Modelo, Corona),
  pompes et bidons d'huile (7-Eleven, Exxon, Mobil, Pennzoil), maillots des Miami Dolphins, montres Rolex,
  cigarettes Marlboro, micros Fox News, ecrans Telemundo.
- Les enseignes vues de loin montrent aussi les vraies marques (156 modeles lointains de plus en 1.1).

IL TE FAUT
- le jeu en version Xbox 1.0.2.1 (pour une autre version, voir "AUTRE VERSION DU JEU") ;
- un lanceur qui charge les fichiers .dll de son dossier "mods" : VIctory Suspect, VIctory, Vodka, Larp,
  Bandaid, LMB (0.9 aussi), BEER, Hustler, Tequila. Vu en jeu avec LMB 0.8.1 et BEER ; LMB 0.9, Hustler
  et Tequila n'ont ete testes que hors du jeu. Un autre lanceur de ce genre peut marcher aussi ;
  Aussi CNF, avec cnf-loader : voir "AVEC CNF" ;
- environ 12 Go libres sur le disque du dossier mods.

INSTALLER
1. Ferme le jeu et son lanceur.
2. Dezippe tout le dossier quelque part (pas dans le dossier mods).
3. Lance Install.bat, donne le dossier du jeu (celui qui contient game_scarlett_master.exe)
   puis le dossier mods. La fabrication prend une dizaine de minutes.
4. Vide le cache de ton lanceur s'il en a un (voir plus bas).

AVEC CNF
1. CNF ne charge pas de mods tout seul : installe d'abord cnf-loader (gratuit, de scarlettdoppler, pas fourni ici) :
   https://github.com/scarlettdoppler/cnf-loader/releases
2. Lance Install.bat et donne le dossier de CNF a la place du dossier mods. L'installeur trouve bin\mods
   et previent si cnf-loader manque.
3. Vide les caches de CNF : reglages, onglet System. Ou, jeu ferme, vide les dossiers texture_cache et
   zlib_cache de %LOCALAPPDATA%\cnf. Sinon d'anciennes marques restent a l'ecran, souvent jusqu'a ce que
   tu t'approches. A refaire apres chaque mise a jour.

METTRE A JOUR
Fais pareil : l'installeur remplace l'ancienne version.

ENLEVER
Lance Uninstall.bat : le dossier mods redevient comme avant.

AUTRE VERSION DU JEU, OU FICHIERS DU JEU CHANGES PAR UN AUTRE MOD
L'installeur (en anglais) ne refuse plus. Il dit ce qui est different et demande "Continue anyway? (y/n)" :
- y installe tout ce qui correspond encore a ton jeu. Le reste garde l'apparence d'origine, et
  l'installeur en donne la liste a la fin ;
- n ne change rien.
Tes fichiers du jeu ne sont jamais ecrits, et Uninstall.bat enleve le mod dans tous les cas.

BON A SAVOIR
- Aucun fichier du jeu n'est modifie. Ce paquet ne contient pas les modeles ni les images du jeu, seulement
  les changements : l'installeur fabrique les patchs a partir de TON jeu.
- Hors ligne uniquement : le chargeur coupe en memoire le controle de signature des archives.
- Un autre mod carswap qui change les memes batiments ou images peut entrer en conflit. L'installeur previent.
- Avec le mod des voitures (2.2 ou plus) : les deux partagent carswap.dll et s'installent ou s'enlevent dans
  n'importe quel ordre.
- Windows peut afficher un avertissement, car le programme n'est pas signe.
- Cache : LMB garde un cache des fichiers du jeu dans son dossier cache\dstorage, Beer dans
  %LOCALAPPDATA%\beer\cache-v07\dstorage, VIctory Suspect aussi
  (dossier indique dans cache-folder.txt a cote du lanceur). Apres une installation, ferme le jeu et vide
  ce dossier dstorage, sinon d'anciennes enseignes peuvent revenir de loin.
- Pas dans ce paquet : les noms des applis du telephone et leurs icones, les noms des vetements dans les menus, les noms des voitures, les
  livrees des camions et bus (elles sont dans le mod des voitures).
- Les dialogues, les sous-titres et la plupart des textes de mission gardent les noms d'origine, comme quelques villes fictives de la carte.
- Avec Real Car Logos, mets les deux mods a jour : la 2.4 et la 1.4 partagent la table de textes qui contient les noms.
- Certaines enseignes peintes gardent l'ancien nom de loin, la plupart minuscules. Une cinquantaine de petites
  boutiques et quelques affiches restent celles du jeu.
- Quand un logo ne pouvait pas etre refait proprement (lettres gothiques ou gravees, image trop petite),
  l'original est garde.
- Si rien n'apparait, regarde mods\carswap\carswap.log.
