# Artículos — política de archivo

El directorio [`articles/`](../articles/) guarda un **snapshot de publicación**
de cada obra del canal: lo que se publicó, tal y como salió, con su fecha.

## Principios

1. **Snapshot, no espejo.** La copia se hace en el momento de la publicación y
   NO se actualiza con cada cambio posterior del blog. La versión viva de
   cualquier artículo es siempre la del blog (catarsys.quest); este archivo
   documenta el estado de publicación — eso es lo que le da valor de evidencia.
2. **Una carpeta por obra** (una obra = el artículo con todas sus versiones de
   idioma), nombrada `AAAA-MM-DD_<slug-principal>/` con la fecha de publicación:
   - `<codigo-idioma>.md` — fuente markdown del artículo tal como se publicó.
   - `manifest.md` — título, URL pública, fecha, portada e IDs de los vídeos
     vinculados de cada versión.
3. **Solo material del canal:** los artículos SHK (los publicados en la sección
   SHK del blog). Los artículos de investigación del blog no pertenecen a este
   repositorio.
4. **Quién y cuándo:** el perfil que ejecute la publicación del ciclo hace la
   copia como paso final del Gate 4 — un commit por obra, en el momento del alta.
   No hay sincronización automática: es un acto deliberado, como la portada del
   artículo.

## Correcciones posteriores

Si un artículo publicado se corrige en el blog de forma sustancial, el commit de
actualización es opcional y manual, con el cambio documentado en el `manifest.md`
(fecha de corrección y motivo en una línea). Las correcciones menores (enlaces,
formato) no se reflejan aquí.
