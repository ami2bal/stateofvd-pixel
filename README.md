# State of VD — Pixel

Fork **pixel art** de la simulation institutionnelle vaudoise *State of* (Place du Château).

**Jouer en ligne** : [https://ami2bal.github.io/stateofvd-pixel/](https://ami2bal.github.io/stateofvd-pixel/)

## Local

```bash
python serve.py 8771
```

→ [http://127.0.0.1:8771/pixel/](http://127.0.0.1:8771/pixel/)

## Structure

| Dossier | Rôle |
|---------|------|
| `pixel/` | Runtime (carte Kenney, Mode Parcours, UI glass) |
| `main/` | Modules métier partagés (flows, inspector, flow-engine) — miroir pour l’iso-fonctionnel |

## Crédits

- Simulation & parcours : projet *State of* (Canton de Vaud / SIEL)
- Tileset : [Kenney Roguelike RPG Pack](https://kenney.nl/assets/roguelike-rpg-pack) (CC0)