# WorldGuard

Fork de WorldGuard (sk89q) pour Beyond the Seas. Dépôt : https://github.com/Beyond-TheSeas/WorldGuard-BTS Le plugin protège des régions, limite le grief et désactive des mécaniques de jeu (feu, explosions, PvP, objets interdits).

Le plugin Bukkit de ce dossier est le module `worldguard-legacy`. Une adaptation locale reloge Guava 17 dans un paquet interne pour que le plugin démarre sur Mohist, dont le classloader prend le Guava 21 du serveur avant les bibliothèques du jar.

Licence d'origine : GNU LGPL v3 (`LICENSE.txt`). La documentation amont est dans `README.upstream.md`.

## Version

6.2.1-SNAPSHOT dans `worldguard-legacy/build.gradle`. Le projet Gradle racine annonce 7.0.0-SNAPSHOT. Le jar Bukkit à utiliser est celui du module legacy.

## Dépendances

- Compilation du module Bukkit : Bukkit `1.11-R0.1-SNAPSHOT`, WorldEdit Bukkit `6.1.3-SNAPSHOT`, CommandBook `2.3`, Flyway `3.0`, PRTree, SquirrelID.
- Runtime souple : WorldEdit, CommandBook.
- Java du module legacy : 7.
