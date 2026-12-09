Prompt 1: menu hamburguesa accesible sin usar JS
Objetivo: Construir una barra de navegación responsive que funcione como menú desplegable en móviles (desde 320 px) y horizontal en escritorio sin usar JavaScript.
Prompt exacto:
"Actúa como un desarrollador frontend senior experto en HTML5 semántico y CSS moderno. Necesito crear un menú de navegación responsive (mobile-first desde 320px hasta escritorio en 768px) para una landing page sin usar ni una sola línea de JavaScript. Usa la técnica del input checkbox oculto y el selector de hermanos generales . Incluye buenas prácticas de accesibilidad para lectores de pantalla y navegación con teclado que use focus , usando nombres de clases en inglés y variables CSS."

Técnica aplicada: 
Armé el prompt con cuatro piezas clave para que la respuesta sirva de verdad y no quede genérica: le asigné un rol, le di el contexto del proyecto, definí una tarea concreta y puse reglas técnicas claras (nada de JavaScript, empezar pensando en móvil y nombrar las clases en inglés). Así evito tener que corregir después un código que no encaja con lo que necesito construir.

Resumen de lo que respondió la IA:
 Me dio una base de menú con su encabezado, un checkbox oculto, un botón con etiqueta para abrirlo o cerrarlo y tres líneas para el ícono de hamburguesa, junto con el menú de navegación. En los estilos usó un truco con el checkbox marcado para abrir el menú en celular y un cambio de tamaño para que en pantallas más grandes se vea en fila, usando un ejemplo básico para que luego yo lo adaptara a mi código con mis propios colores y estilos. Gracias a eso pude resolver el problema.

que conserve o cambie y porque: 
Dejé igual la estructura del HTML y el truco de CSS para que funcione sin depender de JavaScript, así me queda más fácil explicarlo y defenderlo en la sustentación. Cambié los colores y los espacios para usar las variables obligatorias del proyecto, y le puse una etiqueta extra al label para que no me marque error en la revisión de accesibilidad.
-------------------------------------------------------------------------------------------------------------------------------------
Prompt 2: Selector interactivo de testimonios con :target (sin JS)

Objetivo: Reemplazar las flechas de carrusel por 3 indicadores circulares numerados que resalten la tarjeta seleccionada en color lima sin usar JavaScript.
Prompt exacto:
"Actúa como un desarrollador frontend senior experto en HTML5 semántico y CSS moderno.Explícame paso a paso cómo implementar en HTML y CSS puro una sección de 3 testimonios donde 3 botones circulares (#testimonial-1, #testimonial-2, #testimonial-3) permitan destacar visualmente la tarjeta correspondiente usando la pseudoclase :target. Cuando una tarjeta esté seleccionada, su fondo y texto deben de cambiar. Además, indícame cómo evitar que la página dé saltos bruscos al hacer clic y cómo asegurar contraste accesible."
Tecnica aplicada : 
En vez de pedir algo suelto, le di un marco claro: le pedí que respondiera con criterio de alguien que domina el tema sin tener que ponérselo como etiqueta, que avanzara paso a paso y que respetara a rajatabla los colores, IDs y reglas visuales que ya tenía definidos. Además, le pedí que explicara la lógica detrás de cada decisión para no copiar a ciegas y poder defenderlo bien después.
Resumen de lo que me respondió la IA:
Me explicó cómo funcionan los enlaces con # apuntando al id de cada testimonio, cómo usar :target en CSS para invertir los colores de la tarjeta y sus textos internos cuando queda seleccionada, y cómo agregar un margen de desplazamiento para que el menú fijo arriba no la tape al saltar hasta ahí.

Qué conservé y qué cambié y por qué :

Dejé los estilos de :target para los textos internos de la tarjeta porque si no, el texto gris claro casi no se vería sobre el fondo lima cuando se activa. También le sumé scroll-margin-top: 96px a cada tarjeta para que, al tocar los botones circulares en el celular, el menú pegado arriba no me tape el testimonio.
-------------------------------------------------------------------------------------------------------------------------------------
prompt 3 acordeon de preguntas frecuentes 
Objetivo:
Armar la sección de preguntas frecuentes desplegables usando las etiquetas nativas del navegador y replicar el diseño de líneas divisorias y el signo + en el color de acento.

Prompt Exacto:
"Como especialista en accesibilidad web y CSS, muéstrame cómo construir un acordeón de 3 preguntas frecuentes usando exclusivamente etiquetas HTML5 <details> y <summary> sin JavaScript. Necesito ocultar la flecha nativa del navegador en Chrome, Firefox y Safari, y agregar un símbolo + en color #D6F98A al extremo derecho de cada pregunta usando pseudoelementos CSS, manteniendo el enfoque con teclado (:focus-visible).".

Enfoque que apliqué:
Combiné un rol experto, una restricción clara de usar solo etiquetas nativas, compatibilidad entre navegadores y detalles visuales precisos para no perder tiempo ajustando cosas genéricas después.

Resumen de lo que me respondió la IA:
Me entregó la estructura con <details> y <summary>, las reglas para quitar la flecha nativa del navegador y el truco de acomodar el texto y el signo + a los lados usando flex y pseudoelementos, haciendo que pase a - cuando la pregunta está abierta.

Qué conservé y qué cambié (y por qué):
Dejé <details> y <summary> porque ya traen resuelta la apertura con teclado sin meter JavaScript. Además, le agregué una transición más suave y la línea divisoria inferior para que encajara bien con el diseño del Anexo A.

-------------------------------------------------------------------------------------------------------------------------------------
prompt 4 
Objetivo:
Sumar la sección #pricing usando Tailwind CSS v3.4.17 desde CDN, pero sin que su reinicio de estilos base me dañe lo que ya armé con CSS normal en el resto de la página.

Prompt exacto:
"Tengo una landing page hecha 100% con CSS vanilla propio y necesito agregar una sección #pricing de 3 tarjetas usando Tailwind CSS v3.4.17 desde su CDN oficial. Dame el bloque exacto de <script> para configurar tailwind.config desactivando preflight y extendiendo los colores (#0D121C, #1C2333, #D6F98A, #8A93A6) y la fuente Inter. Además, dame la estructura HTML de los 3 planes (Básico, Pro destacado y Empresa) usando solo utilidades de Tailwind con estados hover: y focus-visible:."

Enfoque que apliqué:
Le di el contexto de hacer convivir dos formas de estilos, la versión exacta del CDN, una configuración bien ordenada y reglas claras sobre las clases y estados que necesitaba, para que la respuesta encajara directo en el proyecto.
Resumen de lo que me respondió la IA:
Me armó el script apagando preflight, sumó mis colores y tipografía dentro de la configuración extendida, y dejó una cuadrícula adaptable que pasa de una columna en móvil a tres en pantallas más anchas, resaltando el plan Pro con borde lima y una insignia tipo píldora.
Qué conservé y qué cambié y por qué :
Dejé apagado el preflight porque era clave para no perder los espacios ni los tamaños de letra de mi styles.css. También pasé los nombres de los colores en la configuración al inglés (bg-dark, surface, accent, muted) y añadí estilos de enfoque visible en los enlaces de #faq para cumplir bien con la rúbrica.
-------------------------------------------------------------
prompt 5 Comparación y aplicación segura de una solución puntual sin romper el código existente
objetivo:
Ver si una idea o cambio que me sugieren sirve para mi menú hamburguesa actual (HTML y CSS sin JavaScript, con nombres en inglés, .sr-only, variables --color-* y :focus-visible) y arregla un fallo sin dañar el resto de la página.

prompt exacto: 
"Actúa como un revisor de código frontend senior especializado en HTML5 semántico, CSS vanilla mobile-first y accesibilidad web. Necesito que compares una solución propuesta contra mi código actual del menú hamburguesa y me indiques cómo aplicarla sin romper lo que ya funciona.
Enfoque que apliqué:
Le di el fallo, mis reglas para no dañar lo que ya funciona, los dos códigos para comparar y tres pasos claros para que la respuesta fuera directa y fácil de aplicar.

Resumen de lo que me respondió la IA:
Revisó la propuesta frente a mis reglas y mi menú, me avisó si metía JS innecesario, pisaba estilos o dañaba el menú en celular o en pantalla grande (@media (min-width: 768px)), me dio el cambio mínimo sin tocar el resto y me dijo cómo probarlo en el navegador o en el validador W3C.

Qué conservé y qué cambié y por qué:
Dejé mi menú sin JS, mis nombres en inglés y las reglas que ya funcionaban; solo apliqué el ajuste puntual que me sugirió cuando vi que no cambiaba el resto de la página ni chocaba con las reglas del proyecto.