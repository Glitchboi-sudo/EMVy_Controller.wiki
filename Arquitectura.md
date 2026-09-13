# Arquitectura

El principio rector es **programación funcional**: un **núcleo puro** sin IO ni estado global, y los
**efectos en los bordes** (lectores, disco, terminal). La lógica se escribe como **funciones
reutilizables** que reciben sus dependencias como argumentos.

```
emvy/
├── core/        ── PURO (sin IO): calculable y testeable sin tarjeta ni lector
│   ├── hexutil.py   to_hex/from_hex/hexdump/ascii_printable/chunk
│   ├── apdu.py      APDU/Response/TraceEvent, status words, make_transceiver()
│   ├── tlv.py       BER-TLV parse()/encode() + DOL parse/build
│   ├── tags.py      diccionario de tags EMV
│   ├── aids.py      AIDs/RIDs conocidos, nombres PSE/PPSE
│   ├── atr.py       describe_atr()
│   ├── track.py     pistas de banda magnética (Track 1/2/3) + Track2 EMV (tag 57)
│   ├── emv.py       flujo EMV sobre un `send`: discover/select/GPO/AFL/records/GET DATA
│   ├── rawscan.py   escaneo CRUDO (cualquier ISO 7816) + NDEF Type 4
│   ├── ndef.py      NDEF puro: parse_records()/find_ndef_tlv()/summarize()
│   ├── cardwrite.py ESCRITURA: UPDATE RECORD/BINARY, PUT DATA, APPEND
│   ├── cardfuzz.py  plantillas de fuzzing (banda / registro EMV / NDEF)
│   ├── emvbits.py   decodificadores de bits: AIP/AUC/TTQ
│   ├── cvm.py       CVM List (8E) → reglas + notas de riesgo
│   ├── oda.py       ODA: claves débiles y verificación RSA del cert. del emisor
│   ├── analyze.py   assess(tlvs) → informe combinado (AIP/CVM/ODA) + hallazgos
│   ├── intercept.py motor de reglas MITM (reescribe tag/valor, set-sw)
│   └── search.py    búsqueda de flags/regex
├── readers/     ── EFECTOS: transporte hacia el hardware
│   ├── types.py     Transceiver, OpenReader, DeviceInfo, Capability, ReaderError
│   ├── registry.py  descubrimiento unificado + open_device() + resolve()
│   ├── pcsc.py      backend PC/SC (chip contacto + contactless PC/SC)
│   ├── nfc.py       backend NFC (nfcpy/PN532)
│   ├── msr.py       backend banda magnética (evdev HID / pyserial)
│   └── bombercat.py backend BomberCat (serie)
├── payments/    ── PURO: helpers de pago (EmvCard, iso8583, iso_host, cryptogram, switch)
├── session/     ── captura de tarjeta sobre `send` (CardDump serializable a JSON)
├── project/     ── proyectos + variables de entorno (persistencia) + perfiles
├── poc/         ── framework de PoCs (runner + plugins del proyecto)
├── tui/         ── interfaz TUI (Textual)
├── gui/         ── interfaz GUI de escritorio (PySide6/Qt)
├── cli.py       ── CLI (argparse) sobre todo lo anterior
└── config.py    ── rutas XDG (datos/config)
```

---

## La abstracción clave: `Transceiver`

```python
Transceiver = Callable[[APDU | bytes], Response]
```

**Toda** la lógica EMV de `core.emv` recibe una función `send`, no un objeto con estado. Esto:

- **Desacopla** la lógica EMV del backend de lector: PC/SC, NFC y BomberCat dan el mismo `send`, así
  que el **mismo** `core.emv` funciona por cualquiera sin cambios (EMV contactless habla APDUs sobre
  ISO-DEP igual que el chip de contacto).
- La hace **testeable** con un `send` falso: `tests/fakecard.py` es una tarjeta Mastercard simulada
  que permite ejercitar todo el flujo sin hardware.

`core.apdu.make_transceiver(transmit, on_event=None)` compone un `transmit` de bajo nivel
(`bytes -> (data, sw1, sw2)`, que aporta cada backend) en un `Transceiver` de alto nivel que resuelve
solo los `61xx` (GET RESPONSE) y `6Cxx` (Le). Lo comparten PC/SC y NFC.

---

## Un lector abierto es un registro de funciones

`OpenReader` (frozen) agrupa callables `transceive` / `atr` / `read_swipe` / `close` — **composición
en vez de herencia**. Los campos que no aplican al tipo de lector quedan en `None` (p.ej. un lector
de banda magnética no tiene `transceive`; uno de chip no tiene `read_swipe`).

```python
from emvy.readers import registry
from emvy.core import emv

dev = registry.list_all_devices()[0]
with registry.open_device(dev) as rdr:
    for app in emv.discover(rdr.transceive):   # <- le pasamos la función send
        print(app.aid, app.scheme)
```

---

## Principios (por qué está así)

- **Funcional primero**: `core/` es puro; nada de IO ni estado global. Las funciones reciben sus
  dependencias (`send`, `profile`, rutas) como argumentos.
- **Inmutabilidad**: `Application`, `Record`, `Variable`, `Project`, `DeviceInfo`, `OpenReader` son
  `@dataclass(frozen=True)`. Para "modificar" se usa `dataclasses.replace` y se devuelve una copia.
- **Efectos en los bordes**: el IO de hardware vive en `readers/`; el de disco en `project/store` y
  `session`; la presentación (color/Textual/Qt) en `term.py`/`tui/`/`gui/`.

La wiki de arquitectura completa para contribuir es
[`CLAUDE.md`](https://github.com/Glitchboi-sudo/EMVy_Controller/blob/main/CLAUDE.md).
