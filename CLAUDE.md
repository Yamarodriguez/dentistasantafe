# Clínica dental — web nueva Astro + Netlify con SEO/AEO

## Quién manda
Yama, no técnico: castellano de España, de tú, sin jerga. Lo haces tú.
Modo autónomo: dudas juntas y numeradas al cierre de cada fase.
Cada informe termina con el estado del cambio (local / commit / subido).

## Método
`PROMPT-WEB-NUEVA-V8.md`. Al empezar una fase, leer solo la sección 1 y esa fase.
No abrir enteros `competencia/datos/`, `competencia/texto/` ni HTML bajado: grep.

## Ficha del negocio
Parcial (2026-11-12). Yama pasa el Instagram **@ignacio_vera_odontologia** (nombre:
«Ignacio Vera Odontología»; Instagram no se puede leer: bloqueado). Datos de Doctoralia
(https://www.doctoraliar.com/perfil/ignacio-vera), **sin confirmar** y marcados
[confirmar] en site.json: Od. Ignacio Vera, matrícula 3795/01, «Consultorios 7 de Marzo»,
Av. 7 de Marzo 1995, Santo Tomé → **NO es la clínica: Yama confirma SANTA FE CAPITAL**. **Dirección: 9 de Julio 3288, S3000 Santa Fe (Argentina)** y **horario lun-vie 8-20 h, sáb y dom cerrado** (ficha de Google de la clínica, captura de Yama 2026-11-13; sin barrio: no se muestra). La ficha dice: «clínica de odontología estética; nos destacamos en implantología, ortodoncia, periodoncia y odontopediatría; obras sociales y particulares» → usado en la entrada y la 1.ª sección de la portada (sin «nos destacamos»: autoelogio). Mapa = búsqueda de Google Maps hasta que Yama pase el enlace de la ficha,
obras sociales: Swiss Medical, Medifé, Galeno, Medicus, OMINT, IAPOS, AcaSalud, Federada
Salud, IOSE, Jerárquicos Salud, Sancor Salud + particulares. Sin horario, teléfono ni web.
Resto de la ficha: pendiente (plantilla en el prompt, apartado FICHA).
Clínica con sedes en Santa Fe capital y Rosario (Argentina), pero **ESTA WEB ES SOLO DE
SANTA FE** (Yama, 2026-11-12). **Rosario = otra web después**, con la misma base: copiar
el proyecto y cambiar site.json (sus datos esperan en `_rosario_para_despues`) y
«Santa Fe» → «Rosario» en paginas.json.
Palabra clave principal: **clínica dental Santa Fe** + **dentista Santa Fe** (H1 de la portada
**«Dentista Santa Fe: clínica dental en Santa Fe»** (Yama, 2026-11-16, lo eligió tras ver «Dentista y clínica dental
en Santa Fe»; no volver a proponer quitar la repetición; Portada.astro lo parte por los dos puntos; antes «Clínica Dental en Santa Fe»
como COV: lo de abajo que cite el H1 antiguo está superado). «Dentista» se concentra en la portada;
la página del equipo pasa a **/odontologos-santa-fe/** (Yama, 2026-11-16, «sí, todo»): 301 directos desde
/dentistas-santa-fe/ y /equipo/ (netlify.toml con force + astro.config), contenido/odontologos-santa-fe.json,
title «Odontólogos en Santa Fe: título y matrícula del equipo», H1 «Odontólogos en Santa Fe: nuestro equipo»,
menú y pie «Odontólogos», botones «Ver nuestros odontólogos». Lo de abajo que cite /dentistas-santa-fe/ o el
menú «Dentistas» está superado. /odontologos-santa-fe/ ya indexada en Search Console (Yama, 2026-11-30)) + odontólogo Santa Fe; sin datos de volumen. URL de tratamiento con
ciudad: `/implantes-dentales-santa-fe/`. Sin páginas de sede: contacto en `/contacto/`.
Textos de la web: español de Argentina **con vos** (recomendado, sin confirmar): «turno»,
«odontólogo», «tratamiento de conducto», «guardia», «matrícula», «ortopedia», «operatoria»,
«placas de relajación». Normativa sanitaria y legal: argentina/santafesina, no española.
**Dominio elegido: dentistasantafe.com** (Yama, 2026-11-13). Ya es la URL de site.json (canonical, sitemap, schema, llms.txt). **Comprado el 2026-11-13 en OVH** (caduca 2027-11-13; DNS de OVH: dns103/ns103.ovh.net). **Alojamiento: Netlify (Yama, 2026-11-14).** DNS ya en Netlify (dns1-4.p04.nsone.net) y certificado https emitido el 2026-11-14, **PUBLICADA el 2026-11-15** («solo git», Yama): Netlify está conectado a GitHub y publica cada push a `main` en ~1 min (un commit vacío bastó para sacarla del «Not Found»). Cada push = una publicación = créditos del plan gratuito → agrupar cambios antes de subir. **Indexación abierta el 2026-11-15 (Yama: «index a todo menos aviso legal»)**, con 126 datos pendientes aún visibles: solo /privacidad/ y /terminos/ (noindex, follow: netlify.toml + Base.astro) y la 404 quedan fuera. El navegador de la app tiene bloqueado app.netlify.com: no hay acceso al panel. /equipo/ → 301 con `force = true` (sin él, Netlify servía el /equipo/index.html de Astro). **Google Search Console (2026-11-15)**: propiedad «Prefijo de la URL» https://dentistasantafe.com, verificación por metaetiqueta (código en site.json > `google_verificacion`; Base.astro la pone en todas las páginas; no borrarla o se pierde la verificación). Con la indexación abierta: sitemap enviado y se puede pedir indexar. **Bing Webmaster (2026-11-15)**: metaetiqueta msvalidate.01 (site.json > `bing_verificacion`; no borrarla). Descartados: odontologiasantafe.net (el .com es de un competidor) y clinicadentalsantafe.com (de una clínica de Costa Rica). Libres ese día: dentistasantafe.com.ar y clinicadentalsantafe.com.ar (se pueden comprar para redirigir).
Competidor que pasa Yama: drarenzulli.com.
Webs de Valencia (dentalblanch.es, centroodontologicovalenciano.com, pilarroig.com,
clinicamanzanera.com): solo como **modelo** de estructura, no como competencia local.
**Diseño de referencia (Yama): https://centroodontologicovalenciano.com/** → analizar en FASE 2
(colores, tipografía, bloques, fotos); la plantilla de tratamiento se describe en el apartado 9 del análisis.

## Reglas (publicidad sanitaria y textos) — comprobadas 2026-11-12
- **Ley 12094 de Santa Fe (2002)**: quien anuncie servicios profesionales debe poner
  nombre, apellido y profesión; especialidades/maestrías/doctorados solo citando la
  institución oficial que dio el título; prohibido lo que pueda inducir a error o
  sugerir que otros profesionales trabajan mal. Sanción vía Código de Faltas (art. 75).
- **Colegio de Odontólogos de Santa Fe** (Ley 3950; 1ª Circunscripción en Santa Fe):
  su Código de Ética puede tener más reglas de publicidad → **pedírselo a Yama / al
  Colegio antes de publicar**. No encontrado en internet.
- Referencia nacional (Decreto 6216/67, art. 10, reglamenta Ley 17132; rige en
  jurisdicción nacional, no seguro en Santa Fe): sin términos elogiosos, superlativos
  ni **imperativos**; el centro se anuncia con el nombre con que fue habilitado.
  → Prudencia: nombre habilitado de la clínica; pendiente decidir si «Sacá turno»
  pasa a «Turnos por WhatsApp».
- Textos de salud: solo hechos de `src/data/hechos.json` (con fuente: FDA, MedlinePlus);
  lo de la clínica, [Pendiente] hasta que Yama lo dé. Autor = odontólogo con matrícula
  + fecha de revisión en cada tratamiento. Aviso «información general».
- Fase 3: texto en `src/data/contenido/<slug>.json` (secciones por H2, bloques: párrafo,
  h3 pregunta, lista, pasos, tabla, mas=enlace; faq; fuentes; autor; revisado; conteo).
  `npm run todo` incluye `todo:contenido` (`scripts/contenido.mjs`: clave exacta 6-11,
  «Santa Fe» ≥ 3, FAQ 4-10 (Yama, 2026-11-14), H3 en pregunta, 1.ª frase ≤ 35 palabras, palabras
  prohibidas, fuentes válidas). Segunda capa: un subagente revisor por página
  («buscá motivos para rechazar», sin escribir ficheros, devuelve JSON).

## Preferencias del propietario (no volver a proponer)
- **Portada = estructura de COV con «clínica dental» como clave principal** (Yama, 2026-11-12,
  segunda vez que la pega; manda sobre lo anterior): H1 Clínica Dental en Santa Fe · H2 Clínica
  dental en Santa Fe con más de [X] años de experiencia · H2 ¿Por qué elegir X como tu clínica
  dental en Santa Fe? (H3: Especialistas en cada área, +[X] años, Tecnología digital,
  Financiación personalizada) · H2 Tratamientos dentales en Santa Fe (H3 por grupo, 4 recuadros
  como COV) · H2 Obras sociales y prepagas · H2 Tu primera consulta en nuestra clínica dental ·
  Promociones* · H2 Opiniones de nuestros pacientes · H2 Nuestros dentistas en Santa Fe: título y
  matrícula · Reconocimiento* · Marcas con las que trabajamos* · H2 Preguntas frecuentes sobre
  nuestra clínica dental · H2 Cómo llegar a nuestra clínica dental en Santa Fe · H2 Solicitar
  información sobre el tratamiento que necesitás. (Añadidos del estudio inicial: obras sociales,
  primera consulta, dentistas con matrícula, FAQ, cómo llegar. Ley 12094: sin «líderes»/«avanzada»,
  infinitivo en vez de imperativo.)
- **Palabras clave (Yama, 2026-11-12): «clínica dental», «dentista» y «centro odontológico»
  + Santa Fe** en toda la web, con **tono más profesional** (sin «acá», «chicos» → «niños»;
  se mantiene el vos). Portada: title «Clínica dental en Santa Fe: dentista y centro
  odontológico»; H2 «Centro odontológico en Santa Fe con más de [X] años…», «¿Por qué elegir
  X como tu dentista en Santa Fe?», «Tratamientos de nuestra clínica dental en Santa Fe»,
  «Pedir turno con el dentista en Santa Fe». Antetítulos rotan entre las 3 claves
  (site.json > antetitulos). Tratamientos: intro con «clínica dental»/«centro
  odontológico», bloques fijos «Tu dentista en Santa Fe» y «Nuestro centro odontológico en
  Santa Fe». contenido.mjs exige las 3 en cada página con texto.
- **Dibujos propios de cada tratamiento** (src/components/Dibujo.astro, SVG en colores del
  tema): índice, portada (junto a cada tratamiento) y héroe de cada tratamiento.
- Quiere **fotos de una chica sonriendo** (pendiente: elegir de Unsplash o que Yama las pase).
- Web solo de Santa Fe; Rosario aparte (no proponer web conjunta de dos sedes).
  Estructura de 18 páginas + portada tipo COV **aprobada por Yama el 2026-11-12**
  («sí, hagamos así»).
- Portada con los H1/H2/H3 de la portada de COV adaptados (Yama los pegó el 2026-11-12):
  H1 Clínica Dental en Santa Fe · H2 Clínica dental en Santa Fe con más de [X] años de
  experiencia · H2 ¿Por qué elegir X como tu clínica dental en Santa Fe? (H3 Especialistas
  en cada área, +X años de experiencia, Tecnología digital, Financiación
  personalizada) · H2 Tratamientos dentales (H3 Implantología y prótesis, Ortodoncia,
  Estética dental, Odontología general) · Promociones destacadas* · Opiniones de nuestros
  pacientes · Reconocimiento* · Marcas con las que trabajamos* · Solicitá
  información sobre el tratamiento que necesitás. (Por ley 12094: «marcas líderes» y «avanzada» quitados; «Especialistas en cada área» solo si se citan las instituciones.) Añadidos nuestros: Obras sociales y
  prepagas, Preguntas frecuentes. *solo con datos reales. Textos de COV NO se copian.
- Las afirmaciones de COV (primera consulta gratis, radiografía incluida, +X años,
  tecnología, financiación) están en site.json con `"confirmado": false` → aviso
  [Pendiente] hasta que Yama confirme que son ciertas.
- Quiere ver la web en local: servidor `web` de `.claude/launch.json` (python http.server
  en el puerto 4403 sirviendo `dist/`; antes `npm run build`). http://localhost:4403/
- **Fotos de Unsplash descargadas con permiso de Yama (2026-11-12)**: 14 (héroe = mujer
  sonriendo; portada: consultorio, dentista con paciente, sillón, joven con alineador; una por
  tratamiento en su primer H2). La descarga directa da 401 y la web tiene control anti-robots
  (no saltárselo): se saca la URL de images.unsplash.com con WebFetch y se baja del CDN.
  Originales en marca/unsplash/ (no se suben); webp en public/img/fotos/ (sí); `scripts/imagenes.py`.
  site.json > fotos {src, alt}; créditos en /terminos/. Fotos de ambiente: nunca como pacientes.
- Foto principal (héroe): **la recepción dorada provisional** (Yama la prefiere a la de Unsplash,
  2026-11-12). Sigue sin subirse a Git → en Netlify el héroe sale sin foto hasta que Yama
  confirme que se puede publicar. «¿Por qué elegir…?»: título arriba y debajo foto | H3
  (`"disposicion": "foto-abajo"` en paginas.json).
- **Foto en cada H2 de la portada** y **nombre de archivo con la palabra clave del H2**
  (p. ej. clinica-dental-santa-fe-consultorio.webp, implantes-dentales-santa-fe.webp); alt
  descriptivo + «(imagen ilustrativa)» (son de stock: no se presentan como la clínica real).
  Tabla en scripts/imagenes.py. Tratamientos: 1 foto (primer H2); más fotos por tratamiento
  requieren descargar más (pedir permiso). **Resumen rápido** («En resumen», 4 frases de la
  lista blanca) arriba de cada tratamiento, para fragmentos de Google y buscadores con IA.
- **Foto real IMG_5694** (odontólogo en el consultorio real, 2026-11-12): convertida de HEIC con el
  decodificador de Windows (PowerShell + PresentationCore; Pillow no lee HEIC), mejorada (encuadre
  4:5, luz en sombras, contraste, tono cálido, nitidez) → marca/fotos-propias/. En local como
  provisional-odontologo-consultorio-santa-fe.webp en «Nuestros dentistas» y ficha del equipo.
  **Yama confirma (2026-11-12): es el Od. Ignacio Vera y se publica** → public/img/fotos/
  od-ignacio-vera-clinica-dental-santa-fe.webp (portada «Nuestros dentistas», equipo, schema Person.image). Recorte de retrato (cara y hombros, Yama 2026-11-12) desde marca/fotos-propias/od-ignacio-vera-retrato.jpg. Ficha del equipo (profesionales[0].foto) = la foto completa en el consultorio: od-ignacio-vera-consultorio-santa-fe.webp (Yama, 2026-11-12, **cambiado después**: ahora «Nuestros dentistas» va con el título arriba (`foto-abajo`), la foto grande = IMG_5694 completa mejorada (clinica-dental-santa-fe-od-ignacio-vera.webp) y la ficha del Od. Vera = el retrato recortado (od-ignacio-vera-clinica-dental-santa-fe.webp, también en /equipo/ y schema Person).) **Primera sección de la portada** («Clínica dental en Santa Fe con más de [X] años»): título arriba (`disposicion: foto-abajo`; sin bloque, el texto y el botón van al lado de la foto) y **la foto de stock del consultorio de siempre** (Yama probó la de IMG_5694 completa mejorada y pidió volver a la anterior, 2026-11-12; la mejorada se usa en «Nuestros dentistas»).
- Letra (Yama, 2026-11-12, captura de COV): **Open Sans** en títulos y texto; Playfair solo en
  nombres de tarjetas.
- Servicios de la portada en recuadros con dibujo (3 columnas) y obras sociales en recuadros
  con icono (pedido de Yama). Textos de los H2 que faltaban escritos (portada, obras sociales,
  primera consulta, equipo, contacto, índice); lo de la clínica va con [confirmar].

- **Menú como COV (Yama, 2026-11-12, captura)**: La clínica · Implantes dentales (2026-11-14: COV pone «Implantología»; se busca «implantes dentales») · Ortodoncia ▾ (brackets,
  invisible) · Estética dental · Obras sociales · Otros tratamientos ▾ (el resto + «Todos los
  tratamientos») · Contacto · Pedir turno. Listas MENU_* en Base.astro.
- **Estudio de 4 portadas de Madrid (2026-11-12), aplicado**: FAQ de portada = 2 de salud + 3 prácticas
  (dónde/colectivo, estacionamiento, horario; respuestas [Pendiente]); H2 «Obras sociales y prepagas en Santa Fe» (2026-11-13; «Santa Fe» ya sale 41 veces en ~1.080 palabras: no añadir más, ni en los H4 de tratamientos); «odontólogo/odontología Santa Fe» (Yama, 2026-11-13) en H2 «Odontología en Santa Fe: tratamientos dentales» y «Odontólogos en Santa Fe: título y matrícula de nuestros dentistas» + antetítulos (5 variantes; el antetítulo nunca repite la clave de su H2); H2 final «Solicitar información sobre el tratamiento odontológico en Santa Fe que necesitás» (Yama, 2026-11-13); en los H2 «Santa Fe» va con espacio irrompible (no se parte en dos líneas). **Marcas** (captura de COV, 2026-11-13; H2 «Marcas con las que trabajamos en nuestra clínica dental en Santa Fe», Yama; «clínica dental» en portada: **13 de máx. 14** (texto visible) tras pasar 2 H2 a «dentista» (Yama, 2026-11-13: «¿Por qué elegir {nombre} como tu dentista en Santa Fe?» y «Tu primera consulta con el dentista»); H2 «Obras sociales y prepagas con cobertura odontológica en Santa Fe» (sugerencias de Google AR, 2026-11-13) y «Opiniones de los pacientes de nuestra clínica dental en Santa Fe» (Yama)): sección centrada, marcas en fila (nombre en píldora o logo webp en public/img/marcas/ si existe; site.json > marcas = "Nombre" o {nombre, logo}); **visible con 4 marcas PROVISIONALES** (Yama, 2026-11-13: «agregamos y luego vemos»): Straumann, Alpha-Bio, BioHorizons, Dentsply Sirona, vistas en clínicas de Rosario/Santa Fe, sin confirmar que las use el Dr. Vera (site.json > _marcas_fuente; el texto lleva [confirmar] y bloquea --publicar). Sin «líderes». Logos de fabricantes: pedir permiso antes de descargarlos; H2 «Cómo llegar y horario de
  nuestra clínica dental en Santa Fe» (el bloque mapa muestra el horario solo en portada); cada
  tratamiento es H4 dentro de su grupo. Propuesto y sin hacer: página de cirugía oral / muelas de
  juicio (si el Dr. Vera la hace) y blog (después de publicar).
- Fotos de «Opiniones» y «Pedir turno»: **sin personas** (Yama, 2026-11-12, no le gustaron ni el cepillo
  ni las dos mujeres). **Opiniones = foto real de la sala de espera** (IMG_5927, pedida por Yama
  2026-11-12: recorte 4:5 sin la columna, luz y color; marca/fotos-propias/sala-de-espera-opiniones.jpg,
  scratchpad mejorar-sala.py). Pedir turno = bolígrafo con espigas sobre madera clara (Sibeli Velázquez).
- «¿Por qué elegir…?»: recuadros como COV (blancos, esquinas redondeadas, icono propio en círculo
  suave, título Open Sans 700 centrado, texto gris centrado). Iconos por título en Bloque.astro.
  **6 motivos (Yama, 2026-11-12)**: título a la izquierda + 2 motivos a la derecha («Obras sociales y
  prepagas», «Atención para toda la familia»); debajo, foto | los 4 de COV. Los que pasan de 4 en
  site.json > porque salen arriba (Bloque parte="arriba").

## Herramientas ya hechas
- `scripts/scrap.py` — scraper de competencia (Python estándar + bs4 + lxml;
  `requests` NO está instalado, usa urllib). Probado el 2026-11-12.
  `python -I scripts/scrap.py competencia/urls.txt --rastrear 15`
  → `competencia/datos/*.json`, `competencia/texto/*.txt`, `informes/competencia.md`.
  Respeta robots.txt, 1 s entre peticiones, marca páginas < 80 palabras (posible JS).
- `npm run todo` = build + `scripts/validar.mjs` (un H1, title ≤ 60 sin `|`, description
  ≤ 155 sin emojis, canonical absoluto con barra, 1 FAQ por página salvo legales, 0 enlaces
  rotos, 0 img sin alt; restos `[..]`/TODO = aviso, **error con `--publicar`**).
  Detalle en `informes/validacion.md`. Probado con una página rota a propósito (caza los 6 fallos).
- **Astro 5** (no 7): en este Windows, Control de aplicaciones bloquea el binario nativo
  `satteri` de Astro 7. No cambiar la seguridad de Windows; quedarse en Astro 5.

## Cómo está hecha la web (Fase 1-2)
- `src/data/site.json` = datos del negocio (sedes, profesionales, obras sociales, opiniones).
- `src/data/paginas.json` = mapa de URL (slug, tipo, clave, title, description, h1, h2s, faq,
  estado). `estado: "pendiente"` no se genera (guardia, precios).
- Un H2 es texto (se redacta en Fase 3) o `{t, bloque}` que se rellena con datos
  (`src/components/Bloque.astro`: sedes, tratamientos, obras, equipo, opiniones, faq, mapa,
  horario, turno). Dato vacío → «[Pendiente: …]», nunca inventado.
- Plantillas en `src/plantillas/` (Portada, Sede, Tratamiento, Generica); una sola ruta
  `src/pages/[...slug].astro`. Tratamiento añade siempre: quién te atiende, obra social,
  dónde te lo hacemos, opiniones, FAQ.
- `netlify.toml`: build `npm run todo`; noindex solo en legales; `"indexar": true` en site.json (desde 2026-11-15).
- Diseño (Fase 2): `src/styles/base.css` acotado a `.web`; variables desde `temas.json`;
  `npm run todo` incluye `todo:visual` (`scripts/visual.mjs`: contraste AA de cada tema,
  bandas y tintes + que exista 404). Detalle propio: línea dorada bajo cada H2 (la del
  logo). Opiniones: estrellas solo si la reseña real trae `estrellas`.

## Estado
- **Instagram (Yama, 2026-12-15)**: abajo de todo en la portada, H2 «Clínica dental Santa Fe: nuestro Instagram», enlace
  @…, perfil incrustado a 540 px y botón «Ver el perfil» (Yama probó a 1000 px sin enlace ni botón y volvió a esta) (`Instagram.astro`, «Insertar» oficial de Instagram: se
  actualiza solo, pero el nº de publicaciones lo fija Instagram) + enlace en el pie de todas las páginas. site.json >
  `instagram_videos` = enlaces de reels, si se quieren unos concretos. Más publicaciones = servicio aparte; recomendado
  LightWidget (gratis, sin límite de visitas, cada 24 h), Yama dice que sí (2026-12-15): hueco listo en site.json > `instagram_widget`, falta su código. Pide cuenta profesional y la conexión CADUCA (gratis no avisa; renovar en «Accounts»). COV no tiene bloque así.
  El navegador de la app bloquea Instagram: que se vea de verdad lo comprueba Yama.
- **Formulario por WhatsApp (2026-12-15)**: sin clave de Web3Forms, `Formulario.astro` abre el WhatsApp de la clínica con
  el pedido escrito (nombre, tratamiento, mensaje); con clave en site.json vuelve solo al envío por correo. La portada está
  en el tope de «clínica dental» (14): no añadirla en el formulario. Falta el texto de /privacidad/ (la casilla la enlaza).
- **Search Console, 1.er análisis (2026-11-30)** → `informes/search-console-2026-11-30.md`: 15-28 nov, 32 clics /
  924 impresiones; 27 clics de España (casi seguro propios), ~5 reales de Argentina (324 impr., pos. 20). Locales en
  pág. 1-3 (odontopediatra 10, ortodoncia 27, odontólogo 29). Problemas bucales = 52 % de impresiones, pos. 50-90,
  0 clics. No tocar textos aún; próxima revisión fin de diciembre con filtro País = Argentina.
- **Problemas bucales (Yama, 2026-11-16: «Sí, empieza»)**: sección informativa por síntoma para captar búsquedas de
  toda Argentina y llevar a los tratamientos. Tipo `problema` en paginas.json, plantilla `src/plantillas/Problema.astro`
  (migas › Problemas bucales, resumen, secciones, relacionados, mapa, FAQ, aviso «ante una urgencia, guardia»),
  schema MedicalWebPage + MedicalCondition (signOrSymptom, possibleTreatment). Índice /problemas-bucales/ (bloque
  `problemas`) + 6 páginas: /encias-que-sangran/, /dolor-de-muela/, /diente-roto-empaste-caido/, /flemon-dental/,
  /sensibilidad-dental/, /diente-flojo/ (URL sin ciudad; title y H1 sin «Santa Fe»). Columna en el pie y enlaces
  desde periodoncia, conducto, limpieza, blanqueamiento, bruxismo y extracciones. Fuentes nuevas: MedlinePlus
  (sangrado, dolor de muelas, absceso, periodontitis, fractura, traumatismo facial), NHS absceso, ADA sensibilidad,
  NIDCR. Sin nombres de medicamentos; la clínica no tiene guardia → señales de urgencia mandan a guardia/emergencias.
  Redactadas por 6 subagentes + 6 revisores (correcciones aplicadas). Siguientes candidatas: mal aliento, dientes
  amarillos, dolor de muela del juicio.
  **Enlazado (Yama, 2026-11-16: «que aparezca en el menú y abajo de todo… armar interlinking»)**: menú «Problemas
  bucales ▾» (para que quepa a 1280 px se quitó el enlace «Contacto» del menú, que repetía «Pedir turno», y el
  hueco del menú pasó a 1rem). `src/lib/enlazado.js` = un solo sitio: H2 distinto por página («Problemas bucales que
  pueden llevar a un implante», «…de las encías: cuándo consultar»…), sin antetítulo (`ante: false`) y sin la clave
  exacta del tratamiento; bloque `problemas-enlaces` (recuadros con dibujo y nombre, sin texto copiado). Portada:
  antes del último H2; índice, primera consulta y odontólogos: al final; tratamientos: después de la FAQ; cada
  problema: «Otros problemas bucales». Ninguna página baja de 6 enlaces desde el contenido (scratchpad enlaces.py).
  Portada (Yama, 2026-11-16): los 6 en recuadros (.tarjeta, 3 + 3) con el nombre en H3, explicación corta propia
  (enlazado.js > EXPLICACION, solo hechos de las fuentes) y «Qué hacer y cuándo consultar →». En las demás páginas
  siguen los recuadros pequeños sin texto (evita repetir texto en muchas páginas).
- **Enlaces a la portada con anclas variadas (Yama, 2026-11-16: «haz las dos maneras»)**: 1 enlace por página en el
  texto, 18 anclas distintas (dentista/clínica dental/centro odontológico + en Santa Fe / Santa Fe capital /
  santafesino/a, dentistas, consultorio…; nunca «odontólogo», que es de /odontologos-santa-fe/). En los 12
  tratamientos y 6 problemas va dentro del H2 fijo que ya existía («Nuestro centro odontológico en Santa Fe» /
  «Dónde consultar en Santa Fe»): texto propio de cada página con solo datos confirmados + «¿Necesitás visitar…?
  Podés pedir turno por WhatsApp» + foto real (sala de espera en tratamientos, Od. Vera en problemas). Generado con
  scratchpad clinica-texto.py (contenido.secciones + fotos). Sin H2 nuevo (evita bloque repetido y más «Santa Fe»).
  Logo: alt «Ignacio Vera Odontología, clínica dental en Santa Fe» (primer enlace a la portada de cada página).
- **Menú y páginas como COV (Yama, 2026-11-16: «mira el menú del COV… hacer lo mismo para todo eso»)**:
  páginas generales de grupo (`"hub": true` en paginas.json; `hubs`/`hubDe()` en datos.js; no salen en las listas de
  tratamientos, las enlaza el título del grupo en portada e índice): **/ortodoncia-santa-fe/** (general: qué es,
  cuándo, brackets u invisible, niños, adultos, duración, precio) y **/estetica-dental-santa-fe/** (NUEVA; se quitó
  su 301 a carillas en netlify.toml y astro.config). Páginas nuevas: **/brackets-santa-fe/** (tipos, pasos, molestias,
  higiene, retenedores) y **/reconstruccion-dental-santa-fe/** (resina, corona, tras endodoncia, bruxismo; grupo
  Estética). Menú: Ortodoncia ▾ (general «Ortodoncia: cómo elegir», Brackets, Invisible) · Estética dental ▾ (general,
  Blanqueamiento, Carillas, Reconstrucción, Prótesis) · Otros tratamientos ▾. Rehechas con estructura de COV +
  sugerencias de Google AR (scratchpad sugerencias-menu.txt, encargo-menu.md): invisible (conserva la ÚNICA tabla
  alineadores vs brackets), blanqueamiento, carillas (tabla resina/porcelana solo con filas con fuente), prótesis,
  implantes (solo añadidos: H1, «¿duele?», qué pasa si no se repone, turno), conducto, extracciones (nombre «Muelas de
  juicio»; sin «cirugía maxilofacial»), limpieza (nombre «Limpieza y revisiones»). Todas con H2 final «Pedir turno
  para … en Santa Fe» (bloque turno, como el «Contacto» de COV). 11 redactores + 6 revisores (rechazaron 8 de 11 por urgencias, cifras sin fuente y texto repetido entre ortodoncia y brackets; correcciones aplicadas por los mismos revisores en scratchpad/redaccion-fix e integradas). Sin confirmar en git ni subir.
- **Ortodoncia rehecha (Yama, 2026-11-16: «mirando la estructura de COV y con estudio SEO»)** →
  `informes/estudio-ortodoncia-seo.md`. H1 «Ortodoncia en Santa Fe: brackets para alinear los dientes y la mordida»,
  title «Ortodoncia en Santa Fe: brackets, ortopedia y precio». 10 H2 + «Pedir turno para una evaluación de
  ortodoncia en Santa Fe» (bloque turno, como el «Contacto» de COV): qué es y qué corrige (H3 apiñamiento, mordida
  cruzada/abierta, sobremordida), cuándo ir al ortodoncista (AAO: 7 años), brackets o alineadores (H3, enlace a
  invisible; la tabla comparativa sigue SOLO en invisible), tipos de brackets (H3 metálicos, cerámicos, autoligables,
  linguales + [confirmar: los que usa la clínica]), ortopedia en niños (expansor), adultos, paso a paso, duelen/
  comidas, retenedores, precio. Fuentes nuevas: Cleveland Clinic (maloclusión, brackets, retenedor, expansor), NHS,
  AAO (niños, adultos); 33 hechos ort2-*. Sin primera visita gratis, especialistas, premios, antes/después ni
  testimonios (sin datos reales). Revisor: aprobada con correcciones aplicadas.
- Ortodoncista/endodoncista (2026-11-16): una frase informativa con fuente (hechos mal-ortodoncista,
  con-endodoncista) en ortodoncia y conducto, sin decir que la clínica tiene ese especialista.
- **Estudio SEO completo (2026-11-16)** → `informes/seo-estudio-completo-2026-11-16.md` (web publicada, 18 páginas +
  sugerencias de Google AR). Corregido: teléfono = WhatsApp (`telefonoDe()` en datos.js: pie, contacto, schema, llms.txt)
  mientras el fijo sea [teléfono]; tarjetas sin la dirección (`resumenTarjeta()`); odontólogos sin descripciones de
  tratamiento (65 % igual al índice); foto al compartir desde los H2; HSTS y cabeceras en netlify.toml. Pendientes 144 → 120.
  Dudas abiertas: antetítulos «… en Santa Fe» (11-15 por página, posible relleno), «ortodoncista»/«endodoncista»,
  «Santa Fe capital», apartado IAPOS/Sancor en obras sociales, formulario visible sin activar.
- **Estudio de textos y negritas (2026-11-13)** → `informes/estudio-textos-seo.md` (datos en
  `informes/negritas.md`; `scripts/negritas.py`, lista `competencia/urls-textos.txt` = Madrid 6 webs,
  Valencia 12, Santa Fe 3; Crooke fuera: es de Málaga). Competencia: ~17 negritas/página, 3,4-4,6 %.
  Aplicado: negritas `**así**` en los JSON de contenido (Texto.astro, intro y entrada las pintan con
  `src/lib/texto.js`), 9-13 por página; contenido.mjs exige ≤ 8 palabras por negrita, ≤ 5 % de la
  página, nunca en títulos/resumen/FAQ. Palabras añadidas: pérdida de hueso, dientes perdidos,
  enfermedad periodontal, extracción, salud bucal (en AR, no «bucodental»).
  **2.ª pasada (Yama, 2026-11-13): FAQ y palabras derivadas.** FAQ reescritas como búsquedas reales
  (5 por tratamiento, respuesta que se entiende sola), título propio (`faq_titulo` en contenido;
  en páginas cortas, en paginas.json), negritas en las respuestas (≤ 2 por respuesta, una frase en
  negrita solo una vez por página; el schema FAQPage las quita con `sinNegrita`). Variantes repartidas:
  dentista, odontólogo, odontología, consulta / tratamiento odontológico, tratamientos dentales, salud
  bucal, cobertura odontológica. Tope: la clave de cada página sigue en 6-11 y la negrita ≤ 5 %; el
  revisor rechazó las muletillas «Entre los tratamientos dentales…» (no volver a meterlas).
  **3.ª pasada (Yama, 2026-11-14): más FAQ y análisis de H2** (172 páginas de competencia en
  competencia/datos, script en el scratchpad h2comp.py). La competencia pone la clave en el H2
  («¿Cuándo hace falta una endodoncia?», «Preguntas frecuentes sobre X»): H2 de tratamientos
  renombrados (paginas.json h2s + claves de contenido.secciones y fotos), bloques fijos «¿Lo cubre mi
  obra social o prepaga?» y «Opiniones de pacientes de nuestra clínica dental». FAQ: 8-9 por
  tratamiento (estética 6: faltan datos de carillas), portada 8. Una pregunta de la FAQ nunca repite
  un H2/H3 de la página. Hecho nuevo enc-periodontal (MedlinePlus: «otros nombres»).
  **Precios (Yama, 2026-11-14): «se informa después de la consulta»** en el H2 de precio de cada
  tratamiento + FAQ de precio en implantes, brackets y alineadores; financiación [confirmar].
  **Estudio implantes SEO/GEO (2026-11-14)** → `informes/estudio-implantes-seo-geo.md`
  (`competencia/urls-implantes.txt`, negritas en `informes/negritas-implantes.md`): en Santa Fe ninguna
  web local tiene página de implantes; en GEO vamos por delante (llms.txt, schema, robots de IA); falta
  la firma del Od. Vera (reviewedBy). Tabla «Implante, puente o prótesis removible: diferencias».
  validar.mjs: TODO solo en mayúsculas («sobre todo» contaba como resto).
  **«Sin dar ninguna cosa segura» (Yama, 2026-11-14)**: lo pendiente de implantes se rellena con
  información general con fuente (hechos cc-*, aap-*, coch-*: Cleveland Clinic, Academia Americana de
  Periodoncia, Cochrane 2013): carga inmediata, 4-6 implantes por maxilar, injerto y elevación de seno,
  anestesia y molestias; nunca «la clínica hace…» (decide el odontólogo). Obras sociales = lista
  orientativa (site.json > obrasNota; fuente en _obras_fuente), «al pedir turno se confirma si hay
  convenio». Financiación: «las formas de pago se consultan al pedir turno». Sin «all-on-4» (marca).
  Siguen pendientes y NO se inventan: firma del odontólogo, especialidades con institución, reseñas.
  **Fotos de implantes (Yama, 2026-11-14: «profesionales y bonitas»)**: 4 más de Unsplash (gratis, sin
  caras): maqueta entre dientes (¿Cuándo hace falta…?), maxilar con implantes (Tipos), tomografía en
  tableta (Tomografía y planificación), implante con corona (Paso a paso). contenido.fotos por H2;
  créditos en site.json > creditos_fotos. Sin foto en la tabla (la estrecharía). Mismo método para
  otros tratamientos si Yama lo pide. → **Hecho en todos (Yama, 2026-11-14: «sí, a todos»)**: 19 fotos
  más (2-3 por tratamiento: maquetas, brackets, alineadores, sonrisas sin ojos, instrumental, cepillos
  infantiles), elegidas con hoja de contactos; nunca en secciones con tabla ni solo [Pendiente].
  **Página de dentistas (Yama, 2026-11-14)**: /equipo/ pasa a **/dentistas-santa-fe/** (H1 «Dentistas en
  Santa Fe», clave «dentistas Santa Fe»; contenido/dentistas-santa-fe.json; redirección 301 en netlify.toml;
  schema Person con @id /dentistas-santa-fe/#…). Secciones: odontólogos (foto-abajo con la foto real),
  título y matrícula (ley 12094), tratamientos (bloque), antes de la primera consulta, FAQ (6). Botón
  «Ver nuestros dentistas» en «Tu dentista en Santa Fe» de cada tratamiento y en la portada (infinitivo).
  **WhatsApp de la clínica (Yama, 2026-11-15): +54 9 342 568-8611** (site.json > sedes[0].whatsapp). enlaceTurno() → wa.me con
  mensaje «Hola, quiero pedir un turno…»: botón flotante del móvil (icono WhatsApp), franja de turnos y bloques de turno.
  **Servicios nuevos (Yama, 2026-11-15: la clínica hace blanqueamiento, carillas, bruxismo/placas, extracciones y muelas de
  juicio, prótesis sobre implantes y sedación; NO marcó guardia)**: estética se divide en /carillas-dentales-santa-fe/ y
  /blanqueamiento-dental-santa-fe/ (301 de /estetica-dental-santa-fe/ a carillas; menú «Estética dental ▾»); nuevas
  /bruxismo-placa-de-relajacion-santa-fe/ y /extraccion-muelas-de-juicio-santa-fe/ (Odontología general); el bruxismo sale de
  limpieza (sin H2 ni FAQ propios, solo enlace). Prótesis sobre implantes y sedación: frase/FAQ con [confirmar: tipos]. Fuentes
  nuevas en hechos.json (ADA, HealthLink BC, Cleveland Clinic, MedlinePlus). Redactadas por subagentes + 1 revisor por página.
  **Canibalización 2 (2026-11-15)** → `informes/canibalizacion-enlaces-2026-11-15.md`: /dentistas-santa-fe/ = «Odontólogos en Santa Fe»
  (title y H1; la portada se queda «dentista»); migas «Clínica dental» (antes «Inicio», también en el schema); primera consulta =
  «Primera consulta odontológica en Santa Fe, paso a paso»; ortodoncia en relacionados de estética.
  **Portada y menú (2026-11-15)**: menú plegable en móvil (botón «Menú», solo con JS: clase .js en <html>; cabecera 227 → 63 px);
  mismo nombre en menú y pie (etiqueta() en Base.astro). **Experiencia: 15 años (Yama, 2026-11-15)** → H2 «…con más de 15 años de
  experiencia» y motivo «+15 años de experiencia».
  **Análisis SEO de toda la web (2026-11-15)** → `informes/seo-analisis-web-completa.md`. Aplicado: H2 de obra social con el
  tratamiento (sin la clave exacta: tope 11), «Tratamientos relacionados» (RELACIONADOS en Tratamiento.astro), H1 de
  contacto/obras/primera consulta con Santa Fe, titles cortos ampliados, «Pedir turno →» sin WhatsApp, caché en netlify.toml
  (/img/ 30 días: si se cambia una foto, cambiarle el nombre). Falta: política de privacidad (datos de la clínica).
  **Canibalización y enlaces (2026-11-14)** → `informes/canibalizacion-enlaces.md`. Una búsqueda por página
  (title/H1): portada = clínica dental/dentista; /dentistas-santa-fe/ = «Nuestros dentistas… título y
  matrícula» (equipo); contacto = «Pedir turno…»; /tratamientos/ y /obras-sociales/ sin «clínica dental» en
  el title; ortodoncia = brackets (la comparativa con tabla solo en ortodoncia invisible). Anclas: «Más sobre
  {tratamiento} →» (no «Ver tratamiento»). No volver a poner la misma clave en el title de dos páginas.
  Menú: «La clínica» → **«Dentistas»** (Yama, 2026-11-14). **Enlaces en el texto**: `[texto](/ruta/)` en los JSON
  (texto.js los pinta; schema y conteos los quitan); 25 en la primera mención de otro tratamiento;
  contenido.mjs: destino existe, no propio, uno por destino, nunca en títulos/resumen/preguntas.
  **SEO/AEO/GEO «primeros en Santa Fe» (2026-11-14)** → `informes/seo-aeo-geo-primero-santa-fe.md`. Portada:
  title de Yama SIN cambiar (dentista/odontólogo son sinónimos); «En resumen» (portada.json > resumen, speakable)
  con clínica + dirección + «donde atiende el odontólogo Ignacio Vera»; las 5 áreas SIEMPRE de la clínica, nunca
  de la persona (ley 12094). Schema: ciudad con Wikipedia + Wikidata Q44244 (no confundir con Av. Santa Fe de BA),
  descripcion/areas de la clínica (site.json), implante = SurgicalProcedure con preparation/howPerformed/followup
  (contenido > procedimiento). Dentistas: «¿Cuándo conviene ir al dentista?». llms-full: portada, dentistas,
  obras sociales y primera consulta; salta bloques sin dato real (porque, opiniones, marcas) y la matrícula
  mientras sea [confirmar]; validar.mjs revisa llms*.txt. seo.js > real(): [texto](/ruta/) es dato real.
  Héroe: sin foto (ni preload) si el archivo no existe. Lo que más falta para el 1.º puesto es FUERA de la web:
  ficha de Google + reseñas, Doctoralia con la dirección de Santa Fe, Bing Places, cartillas de obras sociales.
- **Estudio SEO/AEO (2026-11-13)** → `informes/seo-aeo-estudio.md`. Hecho: 18 robots de IA en
  robots.txt, `llms-full.txt` nuevo (texto completo de tratamientos, `src/pages/llms-full.txt.js`),
  schema Dentist + WebSite en todas las páginas (horario estructurado, availableService, speakable),
  og:image = foto de cada página, lastmod por página, 2 fotos renombradas
  (preguntas-frecuentes-…-santa-fe, sala-de-espera-clinica-dental-santa-fe), alt del retrato.
  Pendiente de decisión: 3 fotos repetidas con dos nombres (portada vs. tratamiento), héroe como
  fondo CSS, alta en Bing al publicar.
- **Análisis SEO a fondo de COV (2026-11-12)** → `informes/cov-seo.md`: ≈ 190 URL (36 páginas,
  138 blog, 16 categorías), 0 enlaces en el texto de sus tratamientos, mucha canibalización en
  el blog. El servidor de COV corta a los rastreadores: no insistir (el clasificador lo bloquea
  como saltarse el control anti-robots); usar WebFetch. Backlinks: requiere Ahrefs vía `/mcp`.
  Propuestas sin hacer: blog ordenado (después de publicar), tratamientos principales en el pie,
  enlazar Doctoralia solo cuando el perfil tenga la dirección de Santa Fe.
- **Fase 6 — Auditoría hecha (2026-11-12)** (antes de publicar): `npm run auditoria`
  (`scripts/auditoria.mjs`, solo lee) + revisor de los 10 textos juntos. Resumen con
  prioridades en `informes/auditoria-resumen.md`: 0 graves mecánicos; ALTA = servicios sin
  confirmar, firma del odontólogo, 46 datos pendientes, bloques de riesgo legal; MEDIA/BAJA
  = 13 arreglos de texto y enlaces → **hechos el 2026-11-12** (descripciones sin promesas pendientes,
  placa bacteriana / de relajación, prótesis fija/removible, retenedor tras brackets, «Cómo evitar
  que avance» en periodoncia, enlaces internos, obras sociales enlazada, siglas explicadas).
  Queda solo la firma del odontólogo. Al mes de publicar: Search Console.
- **Fase 4 — AEO técnico y conversión: hecha (2026-11-12)**, salvo lo que depende de
  datos. `robots.txt` (robots de IA nombrados y permitidos), `llms.txt` (solo datos
  reales) y `sitemap.xml` (lastmod = último commit del texto de cada página) salen de
  `src/pages/*.js`. JSON-LD en `src/lib/schema.js`: Dentist (portada y contacto),
  MedicalWebPage + MedicalProcedure (tratamientos, con citas y reviewedBy/lastReviewed
  cuando haya autor), Person (equipo), BreadcrumbList, FAQPage; lo [pendiente] se omite
  (`limpiar`). Open Graph en Base. Formulario AJAX Web3Forms (`Formulario.astro`),
  desactivado hasta `site.json > formulario.web3forms_key`. Botones en infinitivo
  «Pedir turno» (no imperativo, por prudencia legal). Imágenes webp con
  `python -I scripts/imagenes.py` (logo 88 px; fotos provisionales no se suben); foto
  del héroe precargada. Validador ampliado: JSON-LD válido y sin [..], tipos por
  página, sitemap/robots/llms, img con width/height y webp.
  Pendiente para activar: clave Web3Forms (correo de la clínica), dirección, teléfono,
  horario, mapa → el schema Dentist se completa solo.
- **Fase 3 — Textos, tanda 1 hecha (2026-11-12)**: implantes, ortodoncia, ortodoncia
  invisible, tratamiento de conducto, periodoncia. Pasan `todo:contenido` y la revisión
  de 5 subagentes (sus correcciones aplicadas: nada más allá de la fuente; procesos y
  precios de la clínica → [Pendiente]). Sin autor ni fecha de revisión (pendiente: un
  odontólogo con matrícula los revisa y firma). Tanda 2 propuesta: prótesis, estética,
  limpieza y operatoria, odontopediatra, portada → **tanda 2 hecha (2026-11-12)** con 9 fuentes nuevas (MedlinePlus, NIDCR; 81 hechos) y la revisión de 5 subagentes aplicada. Quedan sin texto: tratamientos (índice), obras sociales, primera consulta, equipo, contacto (casi todo datos de la clínica).
- Diseño: **ELEGIDO DORADO SERENO (Yama, 2026-11-12; dijo primero «oliva» y lo corrigió:
  «dorado, no oliva»)**. Solo queda el tema dorado en temas.json; unido a `main` (840f618).
  Ramas viejas (fase-1-esqueleto, fase-2-diseno, diseno-oliva, diseno-dorado) siguen en GitHub:
  el permiso para borrarlas fue denegado; las borra Yama si quiere. Estructura de COV:
  héroe con foto, primera consulta destacada y ventajas; quiénes somos con foto; por qué
  elegirnos (4); sedes; tratamientos por grupos con forma orgánica en banda crema; obras
  sociales; primera consulta; promociones/reconocimientos/marcas solo con datos reales;
  equipo; opiniones; FAQ; franja de turno; pie a color. No se copia texto de COV.
  Capturas en `capturas/` (no se suben).
  Capturas: el navegador de la app no dibuja (ventana oculta) → Edge sin ventana, un perfil
  por captura en el scratchpad; el móvil a 390 px con un iframe (Edge no baja de ~500 px).
- Fase 1 hecha (2026-11-12) salvo el despliegue de pruebas: Yama dijo «todavía no» a
  Netlify.
- Fotos: `public/img/provisional-*.jpg` = renders de recepción que pasó Yama; parecen
  hechos con IA. **No se suben** (.gitignore) ni se publican como reales sin que Yama lo
  confirme; el validador los cuenta como resto. Las `IMG_*.HEIC` no se han podido ver.
  2026-11-12: Yama dice «aún no» a subirlas → en Netlify las versiones en vivo saldrán sin
  foto en el héroe ni en «Quiénes somos». No volver a preguntarlo hasta que traiga fotos.
- Fase 0 **cerrada el 2026-11-12**: Yama aprueba la lista de páginas del apartado 13
  (dos sedes, 19 páginas + legales).
- Hecho (2026-11-12): Valencia como **modelo** (13 webs, 153 páginas,
  `competencia/urls.txt` → `informes/competencia-valencia.md`) + Santa Fe como
  **competencia local** (4 webs, `competencia/urls-santafe.txt` →
  `informes/competencia-santafe.md`). Todo sumado en `informes/analisis-competencia.md`
  (apartados 9–11; el 8 es la versión Valencia, superada).
  + Rosario (5 webs que pasa Yama, `competencia/urls-rosario.txt` →
  `informes/competencia-rosario.md`, apartado 12: confirma nivel bajo, vos,
  WhatsApp, «ortopedia», «placas de relajación», «operatoria», matrícula 0 de 9,
  obras sociales 1 de 9 y para decir que no).
  Ojo: `informes/competencia.md` = la última pasada del scraper (ahora Rosario).
- Claves: competencia argentina muy floja (webs de 1 página, sin página por tratamiento,
  sin FAQ ni schema); arriba salen directorios (Doctoralia, odontologos.com.ar) →
  web + Google Business **por sede** + Doctoralia. Hueco: **obras sociales y prepagas**.
- Arquitectura (apartado 13): páginas de sede `/santa-fe/` y `/rosario/` (posicionan
  la ciudad); **un solo** tratamiento para las dos ciudades, URL sin ciudad
  (`/implantes-dentales/`), H1 «[Tratamiento] en Santa Fe y Rosario» + H2 «¿Dónde te
  lo hacemos?». Página por tratamiento y ciudad solo si hay contenido distinto de verdad.
  Schema: organización + un `Dentist` por sede.
- Antes de redactar: comprobar con fuente oficial la normativa argentina/santafesina
  de publicidad sanitaria y datos personales (principio 2).
- Pendiente de Yama: nombre de la clínica, barrio y dirección de cada sede,
  tratamientos y profesionales por sede, obras sociales por sede, guardia sí/no,
  precios sí/no, confirmar vos, dominio, fichas de Google Maps, ficha completa.
- Git: repo `https://github.com/Yamarodriguez/dentistasantafe.git` (público), rama `main`,
  primer commit 2026-11-12. Nunca `git add .`. `informes/` y `competencia/datos|texto/`
  no se suben (.gitignore). Imágenes sueltas en la raíz (logo.jpg, IMG_*.HEIC, 2 PNG de
  recepción) sin subir: ver qué son en FASE 2 y moverlas a `marca/` o a `public/`.
