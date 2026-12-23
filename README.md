# renovate-config

Política común de actualización de dependencias para mis repos.

| Preset | Qué hace |
|---|---|
| `github>raulfdeztdo/renovate-config` | Correcciones de seguridad al momento; el resto agrupado los lunes, con 14 días de espera. Sin fusión automática. |
| `github>raulfdeztdo/renovate-config:automerge` | Añade la fusión automática de cambios menores y parches con el CI en verde. Las versiones mayores y las menores de paquetes `0.x` siguen siendo manuales. |
| `github>raulfdeztdo/renovate-config:own-runner` | Para repos cuyo CI usa un runner propio: solo GitHub Actions, y ninguna PR sin aprobarla antes en el panel, tampoco las de seguridad. |

Uso, en el `renovate.json` de cada repo:

```json
{ "extends": ["github>raulfdeztdo/renovate-config", "github>raulfdeztdo/renovate-config:automerge"] }
```

Para pausar un repo, añade `"enabled": false` a su `renovate.json`.

Validar los cambios (Node 24):

```bash
npx --yes -p node@24 -p renovate@latest -- renovate-config-validator --strict --no-global default.json automerge.json own-runner.json
```
