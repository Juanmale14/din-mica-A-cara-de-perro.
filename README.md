DINÁMICA “A CARA DE PERRO” - Reflexiones sobre IA

Aplicación web interactiva en tiempo real diseñada para el ámbito educativo y docente. Esta herramienta permite dinamizar debates colaborativos sobre el uso de la Inteligencia Artificial por parte del alumnado, clasificando las reflexiones en aspectos positivos (pros) y negativos (contras), mostrando visualmente estadísticas y facilitando la proyección en aula.

🌟 Características Principales

1. Pizarra Digital para Usuarios (Alumnado / Participantes)

Visualización en dos columnas:

Aspectos Positivos: Recoge las ventajas y oportunidades del uso de la IA.

Aspectos Negativos: Muestra los riesgos, retos y desventajas identificadas.

Interactividad: Los participantes pueden marcar con un "corazón" (like) aquellas aportaciones de sus compañeros con las que coincidan.

Gráfico de Balance: Muestra en tiempo real el porcentaje relativo entre comentarios positivos y negativos.

Modal de Instrucciones: Guía de participación clara y accesible desde la propia pizarra sin mostrar información administrativa.

2. Modo Proyección en Pantalla Grande

Diseñado para proyectores, PDI (Pizarras Digitales Interactivas) o pantallas de aula.

Presentación en 3 diapositivas claras:

Diapositiva 1: Aspectos Positivos.

Diapositiva 2: Aspectos Negativos.

Diapositiva 3: Gráfico general de balance.

Controles intuitivos: Navegación mediante botones en pantalla o con el teclado (Flecha Derecha, Flecha Izquierda, Escape).

Fondo de alto contraste claro optimizado para proyección en sala.

3. Panel de Administración (Profesorado / Facilitadores)

Espacio protegido: Acceso resguardado mediante credencial de seguridad privada.

Enlaces directos:

Enlace directo al Formulario de Google para el alumnado.

Enlace a la Base de Datos (Google Sheet) para gestionar o depurar respuestas.

Exportación de Datos:

Excel (.xlsx): Descarga automática de la tabla de datos formateada mediante SheetJS.

PDF: Generación de documento resumido de la pizarra mediante html2pdf.

Gestión de Conexión: Configuración manual o guardado persistente de la URL de Google Apps Script.

Código Apps Script integrador: Muestra el script listo para copiar y pegar en Google Sheets.

🛠️ Tecnologías Utilizadas

HTML5 / CSS3: Estilo personalizado sin dependencias externas de frameworks (sin Tailwind CSS) con diseño moderno en tonos pastel rojos.

JavaScript (Vanilla ES6+): Lógica de interacción, gestión de estado y peticiones asíncronas (fetch).

Chart.js: Renderizado de gráficos estadísticos circulares.

SheetJS (xlsx): Exportación a hojas de cálculo.

html2pdf.js: Exportación de la vista a documento PDF.

FontAwesome: Iconografía vectorial.

🚀 Conexión con Google Sheets & Google Forms

La aplicación está preparada para recibir automáticamente los datos introducidos por el alumnado a través de un Formulario de Google vinculado a una Hoja de Cálculo de Google.

Estructura de la Hoja de Cálculo:

Columna 1 (A): Marca temporal (generada por el formulario).

Columna 2 (B): ASPECTOS POSITIVOS (se muestra en la Columna 1 de la pizarra).

Columna 3 (C): ASPECTOS NEGATIVOS (se muestra en la Columna 2 de la pizarra).

Pasos de Configuración Rápidos:

En tu Hoja de Cálculo, accede a Extensiones > Apps Script.

Copia el código doGet() proporcionado en el panel de administración o en la guía de conexión.

Despliega como Aplicación Web fijando el acceso en "Cualquier persona" (Anyone).

Pega la URL resultante en la sección de administración de la web app o grábala directamente en la variable gasWebUrl del archivo index.html.

📄 Licencia y Créditos

Elaborada por El loco de la mochila en 2026. https://blogsaverroes.juntadeandalucia.es/ellocodelamochila/
