# Hardware y lectores

EMVy Controller aísla el hardware detrás de la abstracción `Transceiver` (ver **[[Arquitectura]]**),
así que la misma lógica EMV funciona por cualquier backend. Si falta una dependencia o el hardware,
ese backend simplemente no aporta dispositivos (**degradación elegante**).

| Backend | Dependencia | Cubre | Notas |
|---|---|---|---|
| **pcsc** | `pyscard` | chip de contacto + contactless PC/SC | requiere `pcscd` + driver `ccid` |
| **nfc** | `nfcpy` | NFC/ISO-DEP (EMV contactless, Type 4) | PN532/PN533, ACR122 (libnfc), RC-S380 |
| **msr** | `evdev` / `pyserial` | banda magnética (HID / serie) | parsea el swipe con `core.track` |
| **bombercat** | `pyserial` | EMV contactless, passthrough, magspoof, relay, emulación | Electronic Cats RP2040 |

`readers.registry` es el **único punto** que usan CLI, TUI y GUI:

```python
registry.available_backends()   # -> {backend: bool}
registry.list_all_devices()     # -> [DeviceInfo] (une PC/SC + NFC + MSR + BomberCat)
registry.open_device(dev, ...)  # -> OpenReader
registry.resolve(spec)          # -> DeviceInfo (por índice, nombre, backend o id)
```

---

## PC/SC (lectores de chip)

El backend por defecto y el más estable. Requiere el daemon `pcscd` y el driver CCID del sistema
(ver **[[Instalación]]**).

```bash
lsusb | grep -i reader        # verifica el lector (p.ej. Alcor AU9540)
emvy readers                   # lo debe listar como backend 'pcsc'
emvy atr                       # inserta una tarjeta y lee su ATR
```

El socket `pcscd.socket` lo arranca/para la app automáticamente (`systemctl` vía polkit, sin sudo en
la mayoría de setups); si no tiene permiso, actívalo a mano:
`sudo systemctl enable --now pcscd.socket`.

---

## NFC / contactless

Con `nfcpy` (extra `[nfc]`). EMV contactless habla APDUs sobre ISO-DEP, así que el mismo `core.emv`
funciona sin cambios. También lee tags **NFC Forum Type 4** (NDEF) con `emvy dump --mode nfc`.

---

## Banda magnética

Con `evdev` (lectores HID que "teclean" el swipe) o `pyserial` (lectores serie), extra `[msr]`.

```bash
emvy -r msr track --read       # lee un swipe del lector MSR
emvy track '%B476173...^DOE/JOHN^2512...?;476173...=2512...?'   # parsea una pista dada
```

Decodifica Track 1/2/3 y el Track2 EMV (tag 57) con `core.track`.

---

## BomberCat (Electronic Cats)

Placa RP2040 versátil por USB serie. Tiene su propia página: **[[BomberCat]]** (firmware, emulación
NDEF/EMV, flasheo y gotchas de Linux).

---

## Requisitos del sistema (resumen Arch Linux)

```bash
sudo pacman -S ccid                      # driver CCID (chip de contacto)
lsusb | grep -i reader                   # verifica el lector
```

Para otras distros, ver **[[Instalación]]**.
