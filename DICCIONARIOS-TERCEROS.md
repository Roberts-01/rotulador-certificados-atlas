# Corrector ortográfico integrado

El proyecto incorpora un corrector local basado en Typo.js y el diccionario Hunspell de español de LibreOffice.

## Archivos

- `vendor/typo.js`: motor JavaScript Typo.js (encabezado de licencia BSD-3-Clause).
- `diccionarios/es_ES.aff` y `diccionarios/es_ES.dic`: reglas y vocabulario RLA-ES, variante es_ES, procedentes de LibreOffice/dictionaries.

## Atribución y licencias

- Typo.js: proyecto de cfinke, distribuido bajo BSD-3-Clause. Código fuente: https://github.com/cfinke/Typo.js
- Diccionario español RLA-ES: Santiago Bosio y colaboradores; archivos es_ES del proyecto LibreOffice/dictionaries. El diccionario se distribuye bajo licencias alternativas GPL-3.0-or-later, LGPL-3.0-or-later o MPL-1.1+. Fuente: https://github.com/LibreOffice/dictionaries/tree/master/es y https://github.com/sbosio/rla-es

El corrector se carga desde archivos locales del propio sitio. No envía los nombres escritos a un servicio externo. Las sugerencias son opcionales y nunca reemplazan automáticamente el texto del usuario.
