# Pipeline de producción — canal SHK

Cada tema del canal vive un **ciclo de producción** con verificación en cada fase.
El ciclo está dirigido por el editor (Anton Barrera Mora) con asistencia de
agentes de IA; las decisiones de dirección las aprueba siempre una persona.

```mermaid
graph LR
    A[G1 Investigación] --> B[G2 Guiones JA/ES + artículo]
    B --> C[G3 Producción: assets, máster, shorts]
    C --> D[G4 Publicación programada]
    D --> E[Verificación + documentación]
```

## G1 — Investigación

- Selección del tema y búsqueda de fuentes **primarias** (BOE, INE, Ministerio del
  Interior, congresos, informes oficiales, prensa de referencia).
- Cada URL se comprueba (HTTP 200) o se documenta su bloqueo con fecha de
  verificación humana; el informe lleva control de evidencia numerado (E-001…).
- Cifras con corte de fecha explícito (los datos de un recuento electoral cambian
  cada día: el corte es parte del dato).

## G2 — Guiones y artículo

- Guion largo japonés (7-9 min ≈ 2.500-2.900 caracteres a 320 car./min) + cuatro
  shorts 9:16 derivados + artículo canónico en japonés con traducción española.
- Revisión de kana en dos pasadas (motsu/pitsu compuestos, homófonos) y verificación
  de que no hay glifos ausentes (tofu) ni chino simplificado.
- Acta de validación cuando el editor aprueba el material (la validación es
  explícita: "aprobado" o no se publica).

## G3 — Producción

- **Fases encadenadas**, cada una con un brief de trabajo de 17-22 líneas
  (objetivo, materiales de entrada, límites, entrega esperada):
  - *A* — tramo de referencia visual (validación de estilo por el editor).
  - *B* — infografías (mapas, documentos, franjas temporales, mosaicos de fuentes).
  - *C* — capturas documentales con procedencia (URL + fecha + hash).
  - *D* — placas conceptuales (IA, sin rostros ni texto espurio).
  - *E* — máster (render por escenas + QA automatizado).
  - *F* — fixes (con reglas intocables; la voz nunca se re-tiempo).
  - *G* — shorts 9:16 re-maquetados.
- **QA de dirección** sobre cada entregable: hoja de contacto por pieza, lectura
  del japonés a resolución completa, reserva inferior, sellos de estado, licencias
  visibles.
- **Regla de locución (intocable):** la velocidad de la voz no se toca para cuadrar
  tiempos; si falta vídeo se recorta vídeo o se crean piezas nuevas desde assets.

## G4 — Publicación

- YouTube: subida en privado + fecha/hora de publicación fijadas por API
  (`publishAt`), **relectura obligatoria** de la API para confirmar el
  programado; subtítulos ja/es; miniatura; declaración de voz sintética
  (`synthetic_media: true`).
- Descripción: máx. 5.000 caracteres; intro japonesa con las cifras clave;
  bloque de datos con etiquetas `[n]`; aviso legal si hay atribuciones de
  terceros; créditos de assets; coletilla de neutralidad.
- Blog (Catarsys): par JA/ES publicado programado a la misma hora que el vídeo,
  con grupo i18n (alternates hreflang), portada del artículo creada antes de
  publicar, y **sin enlaces a los vídeos hasta que estén públicos y verificados**.
- Shorts: calendario escalonado (p. ej., cada 48 h a la misma hora local del
  público), cada uno con su propia descripción completa (fuentes incluidas).
- **Verificación al día siguiente** (automática + humana): publicación efectiva,
  artículo visible, sitemap actualizado.

## Después del ciclo

- Todo lo aprendido que sea regla (no anécdota) se documenta en el repositorio:
  doctrine, guía de estilo, licencias y transparencia. El registro operativo
  (qué se hizo cada día) queda en el control de versiones interno del canal.
