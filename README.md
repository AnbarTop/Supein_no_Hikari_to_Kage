# ［YouTubeチャンネル］スペインの光と影：心理と歴史の分析

<p align="center">
  <img src="assets/SHK_Banner.png" alt="SHK Banner" width="800">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/estado-activo-brightgreen" alt="Estado: Activo">
  <img src="https://img.shields.io/badge/licencia-CC%20BY--NC--SA%204.0-blue" alt="Licencia">
  <img src="https://img.shields.io/badge/idioma-japon%C3%A9s%20%7C%20espa%C3%B1ol-orange" alt="Idioma">
  <img src="https://img.shields.io/badge/voz-sint%C3%A9tica%20declarada-lightgrey" alt="Voz sintética declarada">
</p>

---

## 🎯 Descripción

**SHK — Supein no Hikari to Kage (スペインの光と影)** es un canal de documentales en japonés sobre España: elecciones, política, economía, migración, infraestructuras, psicología social y ética de la IA. La luz y la sombra del país, sin embellecer ni demonizar.

- **Formato:** documental largo 16:9 (7-9 min) + shorts 9:16 derivados del tema.
- **Idiomas:** capa principal en japonés; subtítulos **SIEMPRE** en japonés y español.
- **Artículo canónico:** cada vídeo tiene su artículo completo en el blog hermano [Catarsys](https://catarsys.quest) — versión japonesa (slug romaji) + traducción española enlazada, con el aparato de fuentes íntegro. El material del canal vive en su [sección SHK](https://catarsys.quest/tag/shk).
- **Voz:** locución sintética, **declarada en cada vídeo** (ficha, descripción y metadatos técnicos). Ver [docs/TRANSPARENCY.md](docs/TRANSPARENCY.md).

El objetivo del proyecto es **desmantelar los estereotipos superficiales sobre España** mediante un análisis científico, objetivo y documentado, bajo el prisma de la psicología clínica, la criminología y la antropología.

---

## 📢 Manifiesto del Canal

### Japonés
> 当チャンネルでは、一般的な観光情報やステレオタイプを超え、心理学、犯罪学、社会学の視点からスペインの歴史、文化、そして現代社会の構造を客観的に分析します。データと学術的根拠に基づき、多角的な視点でスペインの「光と影」を読み解いていく文化教養チャンネルです。

### Katakana
> トウ チャンネル デワ、イッパンテキナ カンコウ ジョウホウ ヤ ステレオタイプ オ コエ、シンリガク、ハンザイガク、シャカイガク ノ シテン カラ スペイン ノ レキシ、ブンカ、ソシテ ゲンダイ シャカイ ノ コウゾウ オ カッカンテキ ニ ブンセキ シマス。データ ト ガクジュツテキ コンコ ニ モトヅキ、タカクテキナ シテン デ スペイン ノ 「ヒカリ ト カゲ」 オ ヨミトイテ イク ブンカ キョウヨウ チャンネル デス。

### Romaji
> Tō channenu dewa, ippanteki na kankō jōhō ya sutereotaipu o koe, shinrigaku, hanzaigaku, shakaigaku no shiten kara Supein no rekishi, bunka, soshite gendai shakai no kōzō o kakkanteki ni bunseki shimasu. Dēta to gakujutsuteki konkyo ni motodzuki, takakuteki na shiten de Supein no "Hikari to Kage" o yomitotte iku bunka kyōyō channenu desu.

---

## 📚 Ejes Temáticos

Los contenidos se estructuran en tres vectores principales de análisis, evitando la opinión infundada y priorizando el marco académico:

### 1. 歴史と犯罪学 (Historia y Criminología)
- Análisis de las dinámicas de conflicto (Guerra Civil, terrorismo).
- Estudio de los sistemas de control social y el impacto de los nacionalismos desde una perspectiva sociopolítica.

### 2. 社会心理学と群集心理 (Psicología Social y de Masas)
- Explicación de la deriva hacia la polarización en la sociedad contemporánea.
- Comprensión de las costumbres y dinámicas comunitarias tradicionales frente a la modernidad.

### 3. 構造的リスクとガバナンス (Riesgo Estructural y Gobernanza)
- Evaluación de los fenómenos de corrupción institucional a través del análisis de datos públicos y criminológicos.

---

## 📖 Doctrina editorial

Las reglas completas están en [`docs/EDITORIAL_DOCTRINE.md`](docs/EDITORIAL_DOCTRINE.md). Resumen:

1. **Cada afirmación factual lleva atribución y estado de prueba.** Las atribuciones de terceros (alegaciones, sospechas) se marcan siempre como 主張・未立証 — *afirmación, no establecido* — entre comillas o reformuladas, nunca como hechos.
2. **Neutralidad activa:** todos los lados se tratan con el mismo rigor. Cada pieza cierra con la coletilla 結論と見解は、皆様が自由に出されるべきものです — *las conclusiones las saca cada cual*.
3. **Fuentes verificadas:** solo se citan URLs comprobadas (HTTP 200); si una web bloquea el acceso automatizado, se cita con su fecha de verificación y se documenta el bloqueo. Nunca se inventan URLs.
4. **Licencias de assets con jerarquía explícita:** dominio público / CC0 > CC BY con atribución > producción propia > recursos del Estado con referencia visible. Se rechazan CC BY-SA, NC, ND, editorial-only y all-rights-reserved. Ver [docs/LICENSING.md](docs/LICENSING.md).
5. **QA con verificación real:** el control de calidad automatizado valida el plan, no el vídeo; el orden real de las escenas se comprueba por muestreo de frames y las sospechas visuales se confirman a resolución completa antes de declarar un defecto.

---

## 🔄 Pipeline de Producción

Detalle completo en [`docs/PRODUCTION.md`](docs/PRODUCTION.md). Cada tema vive un ciclo:

```mermaid
graph LR
    A[G1 Investigación] --> B[G2 Guiones JA/ES + artículo]
    B --> C[G3 Producción: assets, máster, shorts]
    C --> D[G4 Publicación programada]
    D --> E[Verificación + documentación]
```

- **G1 Investigación:** fuentes primarias verificadas, informe con control de evidencia.
- **G2 Guiones:** guion largo + 4 shorts + artículo ES/JA; revisión de kana en dos pasadas.
- **G3 Producción:** mapas (Natural Earth + pase de precisión BTN100), infografías, capturas documentales con procedencia, máster y shorts; QA de dirección sobre cada entregable.
- **G4 Publicación:** YouTube con publicación programada (fecha/hora fijadas por API y re-verificadas por relectura), blog a la misma hora, portadas del artículo creadas antes de publicar, snapshot del artículo en [`articles/`](articles/) (ver [docs/ARTICLES.md](docs/ARTICLES.md)), verificación automática al día siguiente.

**Regla de locución (intocable):** la velocidad de la voz NO se toca para cuadrar tiempos — ni por tramos ni global. Si falta vídeo, se recorta vídeo o se crean piezas visuales nuevas; el ajuste de timing es problema de imagen y guion, nunca de la voz.

---

## 📁 Estructura de este repositorio

```
├── README.md                        # Este archivo
├── LICENSE                          # Licencia CC BY-NC-SA 4.0
├── CHANGELOG.md                     # Registro de cambios público
├── assets/                          # Identidad del canal
│   ├── SHK_Banner.png
│   └── SHK_Logo.png
├── articles/                        # Snapshot de publicación de cada obra
│   └── AAAA-MM-DD_<slug>/           # Texto JA/ES + manifest con URLs e IDs
└── docs/
    ├── MANIFESTO.md                 # Manifiesto + ejes temáticos
    ├── STYLE_GUIDE.md               # Gramática visual del canal
    ├── EDITORIAL_DOCTRINE.md        # Reglas editoriales vinculantes
    ├── PRODUCTION.md                # Pipeline de producción
    ├── TRANSPARENCY.md              # Declaración de uso de IA
    ├── LICENSING.md                 # Licencias de assets y créditos
    └── ARTICLES.md                  # Política de archivo de artículos
```

---

## 📄 Licencia

Este repositorio está licenciado bajo **Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International (CC BY-NC-SA 4.0)**.

Esto significa que puedes compartir y adaptar el contenido siempre que:
- **Atribuyas** adecuadamente (BY)
- **No uses** el material para fines comerciales (NC)
- **Compartas** bajo la misma licencia (SA)

Nota: los vídeos del canal, los assets de terceros y los recursos públicos que se citan en cada pieza llevan su propia licencia, documentada pieza a pieza en el artículo canónico correspondiente.

---

## 📬 Contacto

**Hidalgo Sensei (イダルゴ先生)**

- 🎥 Canal de YouTube: [Supein no Hikari to Kage](https://www.youtube.com/channel/UCg2W0vjYZj-IrWTSfCfJm5Q)
- 📧 Contacto: *supein_genjitsu@catarsys.quest*

---

<p align="center">
  <sub>Hecho con ❤️ para la divulgación académica y el aprendizaje del japonés</sub>
  <br>
  <sub>© 2026 Hidalgo Sensei — Supein no Hikari to Kage</sub>
</p>
