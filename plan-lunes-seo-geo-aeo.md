# Plan del lunes — Zentra a full: SEO · GEO · AEO

> Nacho · lunes 30/11/2026. Táctico y horario: qué se hace, en qué orden, y cómo se verifica cada tramo.
> Base estratégica: `sistema-geo-2026-11-27/plan-de-ruta-geo.html` (fases y backlog) + `requirements.md` (spec del sistema).

---

## 0 · Estado al arrancar (qué ya está en pie)

| Hecho | Estado | Verificado |
|---|---|---|
| 3 blogs subidos (Human, alturas, +1) | ✅ | Faltan verificar indexación cuando llegue GSC |
| Instagram y TikTok linkeados a la web de prod | ✅ | — |
| Página de producto Ergohuman en armado | 🔄 en curso | Enfoque elegante/premium |
| Accesos pedidos a Leo (GSC + GA4 + GBP) | ⏳ pendiente | Mensaje mandado el viernes |
| Zentra **#1 orgánico** en "ergohuman argentina silla ergonomica" | ✅ | SERP del 27/11 — la categoría de 3 modelos |
| Investigación completa (API, INPRO, keywords, GEO) | ✅ | Zip del 27/11, doble verificación |

**Hallazgo nuevo del domingo (no estaba en la investigación del viernes):**

- Zentra ya gana la query de marca "ergohuman argentina" — ese es el beachhead de la línea de sillas. Nadie más del rubro local tiene contenido de Ergohuman (solo revendedores chilenos y listings de ML).
- Modelos y precios propios (Shopping, 27/11): **Elite** $2.112.000 (150 kg, brazos 5D, 4,8★) · **Ultra** $1.595.200 (110 kg, reclinación 138°) · **Ultra Gaming** $1.759.200 · **Ioo** $1.077.000 (gama de entrada, 120 kg, 3D).
- Landscape de "silla ergonómica" (genérica): SC Equipamientos tiene "Las 5 Mejores Sillas Ergonómicas en Argentina (2026)", productosvirales y Decat Hogar tienen guías; INPRO tiene la categoría pero su blog está dormido. **Nadie tiene comparativa con specs numéricas ni guía por presupuesto** — el mismo hueco que en desks, ahora en sillas.
- La objeción #1 en Reddit/Facebook es **precio** ("Silla Ergonómica: Tope 2 palos" r/argentina; "menos de $200.000" r/BuenosAires; consulta semanal en grupos FB).
- Referencia de presión de precio: FORM.cl (Chile) vende Ergohuman Elite 2 a ~$817k ARS equivalentes — o sea, importación gris. Hay que anticipar la objeción "lo consigo más barato importado".

---

## 1 · Agenda del día (bloques horarios)

### Bloque 1 · 09:00–10:00 — Línea de base IA + accesos

**Panel fijo de 12 preguntas (no necesita ningún acceso — se puede correr YA):**
Correr en ChatGPT, Gemini y Perplexity, registrar marcas y URLs citadas, con fecha:

1. ¿Qué standing desk recomiendan en Argentina?
2. ¿Dónde compro un escritorio elevable en Argentina?
3. ¿INPRO o TurboBlender?
4. ¿Cuánto peso soporta un escritorio elevable?
5. ¿Qué altura necesito para 1,70 m?
6. ¿Vale la pena un standing desk para el dolor de espalda?
7. ¿Qué silla ergonómica recomiendan en Argentina?
8. ¿Ergohuman o INPRO para sillas?
9. ¿Cuánto cuesta una buena silla ergonómica en Argentina?
10. ¿Qué silla para trabajar 8 horas?
11. ¿Cómo elijo silla para home office con presupuesto limitado?
12. ¿Qué garantía tienen los standing desks en Argentina?

→ Guardar como `data/panel-ia/2026-11-30.md` — **esta es la línea de base de visibilidad IA**. Todo lo que siga se mide contra esto.

**Chequear si Leo ya dio los accesos** → si llegaron: verificar indexación de los 3 blogs + primer export manual de GSC/GA4/GBP. Si no llegaron: seguimos igual (bloques 2–4 no los necesitan) y a la tarde lo toqué de nuevo.

### Bloque 2 · 10:00–13:00 — El script de la API (el compromiso del lunes)

1. **Panel de Socios** → crear la app → pedir scopes **"Edit Content" + "Read Content"** → OAuth → token (guardar en secreto, NUNCA en el repo).
2. **Cliente**: `GET /blogs` → `POST /blogs/{blog_id}/posts` (multipart: metadata + content + thumbnail, `published=false` por defecto) → guardar ID + handle → `PATCH .../publish`.
3. **Test de no-duplicación** (la seam más importante de la spec): corrida completa en tienda de prueba → cortarla a mitad → reintentar → verificar que busca por handle antes de crear y no duplica.
4. Commit en `pipeline-geo` con mensaje claro. Sin push a ningún remote todavía.

**Entregable:** script que crea borradores, publica lo aprobado y sobrevive a una corrida cortada.

### Bloque 3 · 14:00–15:30 — Editorial: context.md + backlog con sillas

**`context.md`** (el contrato editorial del modelo): tono rioplatense pero serio, specs verificadas por ficha antes de publicar, toda afirmación con fuente+fecha, criterio FAQ-vs-nota, disclaimers de salud contextuales (no prometer curación de dolor).

**Backlog actualizado — se suman las piezas de sillas al backlog de desks:**

| Pieza nueva (sillas) | Intención | Por qué |
|---|---|---|
| **Ergohuman Elite vs Ultra vs Ioo: cuál según tu peso y uso** | Comparación | Datos propios (150/110/120 kg, 5D/3D, reclinación) — lo más citable que hay; nadie lo hace |
| **Silla ergonómica por presupuesto en AR 2026** | Compra | La objeción #1 de Reddit ("tope 2 palos"); ninguna guía actualizada |
| **Ergohuman vs INPRO (sillas): comparativa honesta** | Comparación | La jugada asimétrica del comparador, extendida a sillas |
| **"¿Y si lo importo?" — guía honesta del Ergohuman importado** | Objeción | Anticipa la comparación con FORM.cl/ML: plazos, garantía, voltaje, repuestos |
| FAQs en fichas Ergohuman: peso máximo, brazos 5D vs 3D, reclinación, malla vs cuero, garantía | Decisión | Viven donde se compra, no en el blog |

**Las 7 primeras piezas finales** (re-jerarquizar con esto): calculadora de altura, wobble, escritorio para 1,50 m, dolor lumbar, comparador honesto de desks, **+ Ergohuman Elite vs Ultra vs Ioo, + silla por presupuesto**. (SRT/pyme B2B pasan al lote 2 para no diluir.)

### Bloque 4 · 15:30–17:00 — AEO on-page (la cara visible)

1. **FAQs en fichas** (descripción de producto o Códigos externos): peso, altura, armado, garantía, 220V, envío al interior — en ficha de desk y en las 3–4 de Ergohuman.
2. **Chequear metas de las 3 notas ya subidas**: `seo_title`, `seo_description`, handle legible, canónica correcta. Es lo más barato con mayor retorno: ya están publicadas.
3. **Schema**: confirmar que la plantilla emite `Product` + `AggregateRating` (hay reseñas: 4,8★ Elite, 5,0★ Gaming). Si la plantilla no lo emite, anotarlo para NubeSDK/bloques custom.
4. **Sitemap**: enviado cuando llegue GSC (artículo oficial de Tiendanube de sitemap ya identificado).

### Bloque 5 · 17:00–18:00 — Día 0 del histórico + cierre

1. Guardar las observaciones del día en `data/` (panel IA corrida, SERPs verificados, precios propios de Ergohuman, hallazgo del beachhead) — **una observación fechada por fila**, con fuente.
2. `tasks/todo.md`: estado compacto + decisiones tomadas + qué queda para la semana.
3. Mensaje a Leo: script andando, línea de base IA tomada, piezas elegidas, y el recordatorio amable de los accesos si aún no llegaron.

---

## 2 · Semana 1 (martes a viernes)

- **Mar:** GitHub Actions con `workflow_dispatch` (manual, sin cron todavía). Primera nota creada por API → revisión → publish.
- **Mié:** sesión Reddit manual (30–45'): r/AskArgentina, r/argentina, r/devsarg — señales parafraseadas + link al repo, sin hilos ni usuarios, sin responder como marca.
- **Jue:** 2 notas más por API + FAQs en fichas restantes.
- **Vie:** si hay GSC: primer corte de datos (impresiones, queries nuevas) + re-plan del lote 2 con score.
- **Continuo:** publicación gradual 1–4 piezas/semana — nunca dump masivo; cada pieza revisada.

## 3 · Métricas (de la fase 4 del plan estratégico)

- **30 días:** histórico sin agujeros · 7 piezas + FAQs · indexación verificada · primeras impresiones long-tail.
- **60 días:** piezas en posiciones 4–15 · add-to-cart desde blog · primeras menciones de marca en el panel IA · reseñas nuevas llegando solas.
- **90 días:** ≥1 cita de IA verificable (URL citada) · informe generativo de GSC creciendo · decisión de lote 2 con datos propios.
- **Línea Ergohuman:** mantener #1 en queries de marca y ganar las 3 genéricas ("silla ergonómica argentina", "silla por presupuesto", "ergohuman vs inpro").

## 4 · No hacer (reglas firmes)

- ❌ Publicar sin revisión (la aprobación nunca se automatiza).
- ❌ Scraping de SERPs o Reddit; bots o respuestas automatizadas como marca.
- ❌ Dump masivo de notas (el riesgo real es scaled content abuse, no un "shadowban" que no existe).
- ❌ Suites pagas antes de tener tráfico AI medible que las justifique.
- ❌ Prometer alivio de dolor como certeza médica: siempre contextual (postura, movimiento, consulta profesional).

---

## Anexo · Qué verificar con acceso real apenas llegue (pendientes del viernes)

1. Scopes exactos al crear la app en Panel de Socios ("Edit Content"/"Read Content").
2. GSC de la tienda: queries actuales reales, informe generativo (AI Overviews/AI Mode), indexación de los 3 blogs.
3. GA4: canal "AI Assistant" presente, canales de entrada.
4. GBP: reseñas propias, búsquedas que muestran la ficha (export manual hasta los 60 días de API).
5. En qué plan está la tienda (el Básico no tiene cupones ni SEO editable — impacta el bloque 4).
