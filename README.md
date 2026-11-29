# Menyer
 Mi Plan de Comidas 🍽️

App web progresiva (PWA) para planificar tus comidas semanales, gestionar la compra y cocinar en batch cooking — todo orientado a tus objetivos nutricionales.

Características
Planificación semanal — elige tus platos para cada día repartidos en 5 comidas (desayuno, comida, cena y 2 snacks). La app bloquea combinaciones que no cumplan tus macros.
75+ recetas con instrucciones detalladas, ingredientes y macronutrientes calculados por ración.
Complementos automáticos — si los platos no alcanzan los objetivos, se añaden ingredientes sueltos (fruta, aguacate, aceite, nueces) para ajustar las macros.
Autorrelleno inteligente — rellena un día o toda la semana con un solo botón, respetando los rangos de tolerancia.
Lista de la compra dinámica — se genera a partir de las recetas seleccionadas, con las cantidades ajustadas a las raciones. Puedes tachar lo que vas comprando en el supermercado y lo comprado se mueve a tu despensa.
Batch cooking — planifica cuántos días quieres cocinar, cuántas raciones preparar de cada plato y cuánto congelar.
Congelador — gestiona tus raciones congeladas y úsalas directamente al planificar la semana.
Cocina — visualiza lo que toca cocinar en los próximos 7 días, marca como cocinado y la despensa se actualiza automáticamente.
Progreso — seguimiento de peso y estadísticas mensuales de cumplimiento de macros.
Shake de proteínas — añade un batido extra al día con sus macros.
100% offline — los datos se guardan en localStorage, no necesita servidor ni conexión.
Diseño mobile-first — optimizada para usarla con el móvil en la cocina o en el supermercado.
Capturas
Plan semanal	Recetas	Lista de compra
Vista de día con anillo de calorías y barras de macros	Libro de recetas con iconos y filtros	Compra dinámica con despensa
Cómo usar
Abre index.html directamente en tu navegador o despliega en GitHub Pages.
Ajusta tus objetivos de macros en ⚙️ Ajustes.
Empieza a planificar tu semana en la pestaña Plan.
Tecnología
HTML, CSS y JavaScript vanilla — un solo archivo index.html, sin dependencias ni bundlers.
Tipografía: Figtree (Google Fonts).
PWA-ready con meta tags para instalación en móvil.
Datos nutricionales por cada 100 g, cálculo automático por ración.
Personalización

Puedes editar directamente los arrays FOODS0 y RECIPES0 dentro de index.html para:

Añadir o quitar alimentos de la base de datos nutricional.
Crear tus propias recetas con ingredientes, cantidades e instrucciones.
Ajustar los slots disponibles (desayuno, principal, snack, postre).
Backup

En ⚙️ Ajustes puedes:

Copiar backup — copia todos tus datos al portapapeles en formato JSON.
Restaurar backup — pega un backup previo para recuperar tus datos.
Despliegue

Solo necesitas servir el archivo index.html. Opciones:

GitHub Pages — sube el archivo y activa Pages en la configuración del repositorio.
Local — abre el archivo directamente en el navegador.
Licencia

Proyecto personal. Uso libre.
