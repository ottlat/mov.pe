# Movistar Perú EPG

Fuente exclusiva: Movistar TV Perú (API de contenido de Telefónica, región `pe`, catálogo `28`, locale `es-PE`).

## Archivos publicados

- `epg.xml`
- `epg.xml.gz`
- `validation.json`

## Actualización

GitHub Actions ejecuta la extracción automáticamente cada 3 horas y publica los archivos en la rama `gh-pages`.

## Identificadores

Los canales se identifican con el prefijo `movistar.pe.` y un identificador normalizado derivado del nombre del canal.

Este repositorio es independiente de `ottlat/movistartv`. No modifica ni depende de las guías de Colombia, Chile o Argentina.
