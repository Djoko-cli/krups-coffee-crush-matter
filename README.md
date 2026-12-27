# Krups Coffee Crush -> Matter

Piloter une machine à café à grains **Krups Coffee Crush Experience (SA403)**
depuis Apple Maison, Siri et les automatisations, par **Matter sur Thread**,
avec un ESP32-C6.

Projet frère : [benq-screenbar-halo-matter](https://github.com/Djoko-cli/benq-screenbar-halo-matter)
(même pile : ESP32-C6 SuperMini, Arduino-ESP32 3.3.12 via pioarduino, Matter
sur Thread).

## État

**Conception terminée, rien n'est encore implémenté.** La machine n'a pas
encore été ouverte.

| Phase | Contenu | État |
|---|---|---|
| P0 | Observation de la façade, logique et simulateur testés sur l'hôte, prototype dans Maison | à faire |
| P1 | Ouverture de diagnostic, machine débranchée : bus interne ou câblage des touches | à faire |
| P2 | Premier contact : écoute du bus ou une touche et un voyant câblés | à faire |
| P3 | Intégration et essais complets | à faire |
| P4 | Mode JSON pour l'app compagnon | à faire |

## Ce que le produit fera

- Allumer et éteindre la machine.
- Lancer Espresso, Lungo, Café filtre, Cold brew ou Eau chaude, avec
  l'intensité, le volume et la température voulus.
- Afficher l'état et les alertes (réservoir, tiroir, entretien) dans Maison.
- **Jamais la vapeur à distance.**

Une limite de la machine : le marc reste dans le tiroir et doit être vidé
après chaque café. Chaque boisson lancée à distance suppose donc un passage
humain avant (tiroir vidé, tasse posée).

## Avertissement

Cette machine est un appareil **230 V**, avec un bloc de chauffe de 1,3 kW, de
l'eau et de la vapeur. L'ouvrir **annule la garantie** et la notice l'interdit.
L'électronique d'un électroménager peut être **au potentiel du secteur** : un
multimètre ne suffit pas à prouver le contraire. Ne reproduisez rien de ce
projet sans comprendre les règles de la section 7 de la conception, et jamais
machine ouverte et branchée.

## Documents

- [docs/CONCEPTION-2026-09-25.md](docs/CONCEPTION-2026-09-25.md) : la
  conception validée (architecture, représentation Maison, automate,
  garde-fous, sécurité électrique, phases, essais).
- [docs/RECHERCHE-2026-09-24.md](docs/RECHERCHE-2026-09-24.md) : recherche
  contre-vérifiée sur la machine, Matter et Apple Maison, et sur la sécurité,
  avec ses sources.

## License / Licence

**English.** [MIT](LICENSE): anyone may use, modify and sell this project, provided the copyright and license notice
is kept. The project's name and logo are not covered.

**Français.** [MIT](LICENSE) : chacun peut utiliser, modifier et vendre ce projet, à condition de garder la mention
d'auteur et de licence. Le nom et le logo du projet n'en font pas partie.
