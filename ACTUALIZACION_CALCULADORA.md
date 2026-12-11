# Ajustes de calculadora — 20 noviembre 2026

Textos contrastados con la calculadora publicada en coldwellbanker.com.mx/franquicias/calculadora. Se reconoce la experiencia del dueño, su equipo y su agencia al sumar infraestructura, capacitación y conexiones Coldwell Banker. Tipografía Roboto (fallback aplicado en Landing emprendedores a partir de Figma), títulos de peso medio, énfasis itálicos y acentos azules. Favicon CB y estrella recuperado del favicon publicado.

Formulario: estado y ciudad/zona para abrir la franquicia, catálogo idéntico al de Emprendedores (58 opciones de ciudad/zona en 21 estados). Baja California disponible, Baja California Sur excluida. La ciudad permanece oculta hasta elegir estado y se borra al cambiarlo. Validación de la pareja en cliente y servidor. No se pide residencia. La ubicación de apertura se guarda como ciudad/zona, estado en la columna city existente; no se modifican registros previos.

Consentimiento: solo ejercicio implica tratamiento para ese envío, sin seguimiento. Llamada o sesión implica aceptación expresa de llamada o WhatsApp para revisar su caso. Se reinicia la aceptación al cambiar de preferencia. El registro conserva la versión del consentimiento aceptado.

Sin cambios en lib/calculator.ts, lib/parameters.json, lib/report-pdf.ts ni app/api/report/route.ts. Se conservan las cuatro preguntas, opciones, cálculo, resultados, descarga PDF, registro de solicitudes, envío por correo y selección de llamada o sesión.


## Revisión de 16 comentarios

Titulares azules en negritas; copy de experiencia, Coaching Directivo 1 a 1 permanente para el dueño, rentabilidad del equipo y suma de inventario/tecnología/metodología/capacitación/acompañamiento. Etiquetas de productividad y renta ajustadas solo en la interfaz (sin cambios de valores, fórmulas o PDF). Escena de formación en blanco con tipografía y controles de alto contraste.

Seguimiento y contacto fusionados: un solo título “Sentémonos a trabajar en tu siguiente etapa” y formulario debajo. CTA de resultados “Quiero empezar a hacerlo realidad”; cierre “Hablemos de mi plan”. Beneficios bajo “¿Aún lo estás pensando?” e inclusión de medios exclusivos para propiedades de altísimo valor. Se conservan las opciones de contacto, su consentimiento y el catálogo territorial.

## 10 de diciembre de 2026 — Formulario solo para contacto

Se retiró «Solo recibir mi ejercicio» y su registro desde el servidor. El formulario exige elegir llamada o sesión de diagnóstico, teléfono y consentimiento explícito; no hay selección de contacto predeterminada. La descarga directa en PDF sigue disponible sin datos de contacto. Se ajustaron textos y FAQ; no se modificaron cálculo, parámetros ni generación del PDF. Los registros históricos no se alteran.

### Exclusión territorial reforzada

Baja California Sur ya estaba fuera del catálogo. Se añade exclusión explícita en la lista visible de estados y en la validación del servidor, incluso ante una reintroducción accidental de un catálogo desactualizado. Baja California permanece disponible. Verificar ambos criterios al desplegar en el servidor oficial.
