# Análisis de seguridad

`emvy analyze` (o el subárbol **Analizar** del Explorador) evalúa la configuración de seguridad de la
tarjeta a partir de sus TLV y genera **hallazgos** legibles. Es puro (`core.analyze.assess(tlvs)`) y
combina tres análisis: **AIP/AUC**, **CVM** y **ODA**.

```bash
emvy analyze                                          # sobre la tarjeta conectada
emvy analyze --file card.json                          # offline, sobre un dump
emvy analyze --file card.json --ca-modulus <hex>       # + verifica el cert. del emisor
```

---

## AIP / AUC (`core.emvbits`)

- **AIP** (Application Interchange Profile): qué capacidades anuncia la aplicación — si soporta SDA,
  DDA, CDA, verificación del titular (CVM), gestión de riesgo del terminal, etc.
- **AUC** (Application Usage Control): dónde/para qué se puede usar la tarjeta (nacional/internacional,
  cajero, servicios, etc.).
- También decodifica **TTQ** (Terminal Transaction Qualifiers) del lado terminal.

Cada flag se reporta con su nombre y si está activo.

---

## CVM — Cardholder Verification Method (`core.cvm`)

Decodifica la **CVM List** (tag `8E`) en reglas legibles y añade **notas de riesgo**:

- **No CVM required** → la tarjeta permite operar sin verificar al titular.
- **PIN en claro** (plaintext PIN) → riesgo de exposición.
- **Firma** → verificación débil.

Útil para detectar tarjetas/perfiles que aceptan transacciones sin PIN.

---

## ODA — Offline Data Authentication (`core.oda`)

Inventaría el soporte de autenticación offline y sus debilidades:

- **SDA / DDA / CDA**: qué esquema de autenticación offline soporta la tarjeta.
- **Claves débiles**: detecta módulos RSA cortos/obsoletos.
- **Recuperación y verificación RSA** del certificado del emisor: con `--ca-modulus <hex>` (la clave
  pública de la CA del esquema) se puede **verificar la cadena** del certificado del emisor
  recuperado de la tarjeta.

---

## Informe combinado y hallazgos

`assess(tlvs)` devuelve un informe con:

- El desglose AIP/CVM/ODA.
- Una lista de **hallazgos** con severidad (p.ej. "No CVM required", "solo SDA", "clave RSA débil").
- Un `summary()` corto para el dashboard.

En el **Explorador** (TUI/GUI), **Analizar** añade un subárbol de seguridad al árbol TLV; los
hallazgos también alimentan los PoCs (ver **[[PoCs-y-Cobros|PoCs y Cobros]]**).

---

## Búsqueda de flags (CTF)

Independiente del análisis EMV, EMVy busca **flags** en cada byte devuelto por la tarjeta:

```bash
emvy flags --file card.json          # patrón por defecto sobre un dump
emvy search 'flag\{[^}]+\}'          # regex propio
emvy info                            # resumen + flags de la tarjeta conectada
```
