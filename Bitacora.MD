Nombre del proyecto: vallhala landing
Coder: Felipe Londoño Abad
Clan: Nakamoto
Cohorte 8+
repositorio: https://github.com/Felipe022911/valhalla-landing-felipe-abad.git
github pages: https://felipe022911.github.io/valhalla-landing-felipe-abad

-----------------------------------------------------------------
Análisis y organización

Revisé el documento de la prueba técnica de Valhalla para anotar lo que pedían sí o sí: hacer una página de una sola vista (index.html), poner los estilos en css/styles.css, no usar JavaScript en la base del sitio y respetar los textos oficiales. Ordené las carpetas que pedía el enunciado (css/, assets/img/,README.md y PROMPTS.md).
Desarrollo con HTML y CSS
-------------------------------------------------------------------------
Decisiones tecnicas
-Decidi para ahorrar tiempo del trabajo usar de base como el "esqueleto" del html de la prueba el codigo que ya teniamos subido de rueda libre con css para poder tener ya una "base" para empezar a realizar modificaciones y optimizar el tiempo para poder realizar todas las actividades pedidas mas los pluses siendo la idea solo modificar variables para poder realizar el trabajo de forma mas agil 

-Menú en celular sin JavaScript: Puse un input type="checkbox" escondido conectado a su <label> y usé #menu-toggle:checked ~ .main-nav para abrir y cerrar el menú en pantallas pequeñas, pasándolo a horizontal desde 768px. Así cumplo la regla de cero JavaScript y es fácil de defender en la sustentación.

-Etiquetas semánticas y opciones nativas del navegador: Usé header, nav, main, section, article y footer para darle orden a la página. En las preguntas frecuentes usé <details> y <summary> porque ya abren y cierran incluso con teclado sin meter JS, y en testimonios usé enlaces con # (#testimonial-1, #testimonial-2, #testimonial-3) y :target para resaltar la tarjeta seleccionada.

-Flexbox y Grid: Usé Flexbox cuando necesitaba alinear cosas en fila o columna (como el encabezado, los ítems de servicios, las tarjetas de precios y el pie de página), y Grid para acomodar bloques en columnas y filas (como las secciones de dos columnas, los testimonios y la grilla de precios).
--------------------------------------------------------

Extra A y uso de IA

Hice el Plus A, que es la sección #pricing con los tres planes (Básico, Pro destacado y Empresa), usando Tailwind CSS v3 (3.4.17) por CDN. Lo elegí para esa parte porque me dejó armar rápido la grilla adaptable, los bordes, la etiqueta del plan Pro y los estados de foco y hover sin llenar styles.css de clases nuevas. Además, apagué preflight (corePlugins: { preflight: false }) y agregué mis colores y la fuente Inter para que no me dañara los estilos que ya tenía hechos.
------------------------------------------
¿Usé IA? Sí.

¿En qué la usé? Como apoyo puntual para sacar borradores de código y de documentación (el menú sin JS, el :target de testimonios, el acordeón con <details> y la base de #pricing con Tailwind), revisando y ajustando después todo a mano para entender cómo funciona y que encajara con el sitio
¿Dónde está documentado? Esta todo documentado en prompt.md
--------------------------------------------------------------

Retos encontrados y cómo los resolvi

-Evitar que Tailwind dañara los estilos propios: Gracias a la ayuda de la IA al agregar Tailwind v3.4.17 por CDN, desactivé preflight y pasé los nombres de colores de la configuración a inglés (darkBg, surface, accent, muted) para no perder los espacios ni los tamaños de letra de styles.css, sumando también estilos visibles de :focus-visible

-Contraste y menú fijo en testimonios: En : con apoyo en la ia logre que target dejé las reglas para cambiar también el color de los textos internos de la tarjeta, porque el gris (--color-muted) casi no se leería sobre el fondo lima (--color-accent). Además, agregué scroll-margin-top: 96px en .testimonial-card para que el header fijo arriba no tape la tarjeta al tocar los números

Ajustes visuales y pendientes: Puse aria-label en el botón del menú, quité la flecha nativa de <summary> (list-style: none y ::-webkit-details-marker) reemplazándola por + y − con pseudoelementos y línea abajo, y dejé anotado como pendiente pasar el HTML final por validador, terminar de subir todo a GitHub y GitHub Pages con el README.md y revisar cómo se ve en 320 px, 375 px, 768 px y 1440 px cuando ya estén puestas todas las imágenes.

momento de comprobacion con el validator: al pasar la pagina por el validator me salio el error de que en la linea 51 habian aria labels que no estaban asociadas con un elemento con la ayuda de la ia logre ver cual era el problema y solucione este error



--------------------------------------------------------------------------------


donde se equivoco la IA?

la ia llego un punto donde pregunte por como podria incluir los icons de forma que no se vieran como na imagen que tape fondo y me dio la respuesta de usar unos datos creados por defecto los cuales me di cuenta despues al revisar esa seccion cuando la solucion ideal era tomarlos como png y ponerlos en la seccion icons de nuestra carpeta 
