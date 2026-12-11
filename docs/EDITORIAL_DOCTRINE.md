# Doctrina editorial — reglas vinculantes del canal SHK

Este documento recoge las reglas editoriales del canal. Son vinculantes para
cualquier pieza publicada bajo la marca SHK (documentales, shorts y artículos
canónicos en el blog), independientemente de quién o qué las produzca.

## 1. Atribución y estado de prueba

- Cada afirmación factual lleva **atribución + estado de prueba**.
- Las atribuciones de terceros (alegaciones, sospechas, denuncias) se marcan
  SIEMPRE como **主張・未立証** (*afirmación, no establecido*), se presentan entre
  comillas o reformuladas, y nunca se presentan como hechos establecidos.
- Los datos numéricos van acompañados de su fuente, identificada en pantalla con
  etiquetas `[n]` y listada en la descripción del vídeo y en el artículo canónico.
- **Solo se citan URLs comprobadas** (HTTP 200 en el momento de la verificación).
  Si una web bloquea el acceso automatizado (p. ej., WAF), se cita con la fecha
  de verificación humana y se documenta el bloqueo. **Nunca se inventan URLs.**
- Los recursos oficiales descargados con requisitos de acceso humano (captcha,
  formulario, confirmación manual) **no se burlan por automatización**: se obtienen
  por el procedimiento previsto y se consigna su hash (SHA-256) junto a la
  procedencia.

## 2. Neutralidad activa

- Todos los lados de un problema se tratan con el mismo rigor documental: una
  negación se documenta con el mismo detalle que una alegación.
- Cada pieza cierra con la coletilla canónica:

  > 当チャンネルでは、この問題の多角的な側面を提示いたしました。

  *(En este canal hemos presentado los aspectos multilaterales de este problema.)*

- Los titulares gana curiosidad sin mentir: el titular de portada nunca promete
  algo que la pieza no contiene ni desfigura a las personas mencionadas.

## 3. Licencias de assets

Jerarquía de preferencia (ver detalle en [LICENSING.md](LICENSING.md)):

1. Dominio público / CC0.
2. CC BY (con atribución en tarjeta o pie).
3. Producción propia del canal.
4. Recursos del Estado / oficiales, con referencia visible siempre.

**Rechazadas siempre:** CC BY-SA, CC NC, CC ND, licencias editorial-only y
all-rights-reserved (salvo cita documental con captura y procedencia).

## 4. Transparencia de voz y de imágenes

- La locución del canal es **síntesis de voz**, y se declara en:
  - la ficha del vídeo (declaración de contenido alterado/sintético),
  - la descripción pública,
  - los metadatos técnicos de la API de YouTube (`synthetic_media: true`).
- Las imágenes generadas por IA se restringen a **placas conceptuales**
  (atmósfera, composición) sin rostros reconocibles ni texto espurio; los datos
  y los hechos se ilustran con **infografías producidas desde los propios datos**.
- Ver [TRANSPARENCY.md](TRANSPARENCY.md).

## 5. Control de calidad (QA)

- **El QA automatizado valida el plan, no el vídeo.** El orden real de las
  escenas se comprueba por muestreo denso de fotogramas (p. ej., 10 fps) y las
  sospechas visuales se confirman con extracción a resolución completa antes de
  declarar un defecto — las miniaturas y los fotogramas reducidos generan falsas
  alarmas de lectura.
- Audio objetivo: -16 LUFS integrado, true peak ≤ -1.7 dBTP.
- Japonés: sin tofu (glifos ausentes), sin chino simplificado, corrección de
  kana en dos pasadas; números con 万 (10⁴) y 億 (10⁸), nunca separadores de
  miles occidentales en la capa japonesa.
- Ritmo de locución de referencia: 320 caracteres/min en japonés.

## 6. Regla de locución (intocable)

> La velocidad de la locución **NO se toca nunca** para cuadrar tiempos — ni por
> tramos ni global. Si falta vídeo para el audio, se recorta vídeo; si sobra
> vídeo porque falta audio, se crean piezas visuales adicionales desde nuevos
> assets (nunca pausas ni vacíos). El ajuste de timing es problema de imagen y
> guion, nunca de la voz.

## 7. Deuda técnica cero al publicar

Una pieza se considera publicada **solo cuando todo su ecosistema está en pie**:
vídeo programado y verificado, subtítulos en ambos idiomas, miniatura aceptada,
artículo canónico con su aparato de fuentes, portada del artículo creada
**antes** de la publicación y enlaces añadidos solo cuando el destino está
público y verificado.
