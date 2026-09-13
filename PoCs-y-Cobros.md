# PoCs y Cobros

## Framework de PoCs

**Runner + plugins por proyecto** (sin PoCs integrados en el core). Los PoCs viven en
`<proyecto>/pocs/*.py`, se registran con `@poc(...)`, y su resultado + evidencias se guardan en
`<proyecto>/poc_runs/<ts>-<id>/`.

```python
from emvy.poc import poc, Severity, Status
from emvy.payments import cryptogram

@poc(id="atc-replay", title="Análisis ATC/ARQC", category="emv",
     severity=Severity.HIGH, authorization="Prueba autorizada — cliente X")
def run(ctx):
    rep = cryptogram.analyze([ctx.card])          # ctx.card = EmvCard (de --card)
    ctx.save_evidence("report.txt", rep.summary())
    return ctx.result(Status.VULNERABLE if rep.replay_risk else Status.INFO, rep.summary())
```

### `PocContext` (`ctx`)

- `ctx.var(name)` / `ctx.require(name)` — variables del proyecto.
- `ctx.card` — la tarjeta como `EmvCard` (de `--card`).
- `ctx.http()` — cliente HTTP con **evidencia automática**, **solo-lectura** (salvo
  `--allow-write`/`allow=`) y soporte de `--dry-run`.
- `ctx.save_evidence()`, `ctx.finding()`, `ctx.result()`.

### CLI

```bash
emvy poc templates                              # plantillas reutilizables
emvy poc new atc-replay [--template <nombre>]   # crea un PoC (desde plantilla)
emvy poc list
emvy poc run atc-replay --card cap.json --var k=v --dry-run [--allow-write]
emvy poc runs | show
```

En la **TUI/GUI** (pestaña **PoC**) hay un **IDE integrado**: explorador de `pocs/*.py`, editor con
resaltado Python, crear desde plantilla, y **ejecutar al vuelo** eligiendo la fuente de la tarjeta
(sesión / captura guardada / lector en vivo) con dry-run/allow-write.

---

## Plantillas ISO 8583 (switch/adquirente)

`emvy.poc.templates` trae PoCs reutilizables para **cualquier switch**, configurables por variables
del proyecto (`switch_host`, `switch_port`, `switch_tls`, `tpdu`, `terminal_id`, `merchant_id`, `mcc`,
`currency`, `country`, `amount`…):

| Plantilla | Mensaje |
|---|---|
| `iso8583-signon` | 0800 (sign-on) |
| `iso8583-purchase` | 0200 → 0210 con F55/ARQC real (respeta dry-run) |
| `iso8583-reversal` | 0400 → 0410 |

```bash
emvy poc new auth --template iso8583-purchase
emvy var set switch_host <host> --user
emvy var set switch_port <puerto> --user
emvy poc run auth --card cap.json --dry-run
```

---

## Cobros (switch de primer nivel)

La pestaña **Cobros** (TUI) implementa el flujo genérico de switch/adquirente ISO 8583, sin objetivos
hardcodeados (cada proyecto apunta al suyo por configuración):

1. **Crear cobro** → **sign-on 0800**.
2. **0200** con campo 55 (F55/ARQC).
3. Seguir **F39** (response code).
4. **Reverso** si aplica.

La evidencia se guarda en `<proyecto>/transactions/`. Por debajo usa `payments.switch`
(`SwitchConfig.from_vars(get)` arma la config desde variables) e `iso_host` (cliente TCP con prefijo
de longitud).

> La herramienta es **genérica y no menciona clientes**. Los PoCs específicos de un engagement viven
> en `engagements/<cliente>/pocs/`, nunca en el core. Ver **[[Variables-y-perfiles|Variables y
> perfiles]]**.
