LTNews consiste en una lector RSS enriquecido con la integración de algoritmos de inteligencia artificial. Al ser un lector RSS general, se puede elegir cualquier fuente de sindicación de contenido. La información que esta va generando a lo largo del tiempo se va guardando en la aplicación. Además, por cada noticia, se hace Web Scrapping al artículo original, y este texto (en vez de la descripción del RSS) el que se analiza. A cada noticia se le añade metacontenido que nos hace posible relacionarla con otras, así como con usuarios. Por ello, la aplicación puede hacer lo siguiente:
1. Comparar y contrastar noticias con otros diarios.
2. Extracción de temas de las noticias.
3. Seguir una cronología de la misma noticia en dicho diario.
4. Análisis de las noticias que se publican en un día para hacer un resumen diario.
5. Extracción del perfil de los usuarios en base a las noticias que leen.
6. Extracción del perfil del periódico, en base a las noticias que publica.
7. Búsqueda de noticias en base a cada uno de los campos que se posee.


Dado que es una continuación del Trabajo Fin de Grado, se propone como avance de este los siguientes cambios:
- Con respecto al BackEnd:
  - Cambiar de la versión de Django de 1.11 a 2.0.
  - Cambiar Whoosh a ElasticSearch.
- Con respecto al FrontEnd:
  - Utilizar un framework JS: VueJS.
  - Utilizar un librería de Gráficos más profesional: D3 u otras.
  - Realizar un rediseño más profesional a la aplicación.
- Con respecto a la lógica de la aplicación:
  - Ampliar el perfil usuarios de aplicación:
    - Lector: puede elegir periódicos, ver noticias y buscarlas, además de algunas características IA.
    - Periodista: además de lo anterior, posee un dashboard por periódicos, zonas de referencia o temáticas.
  - Con respecto a los dashboard:
    - Crear pantallas para ver cuadros de mando por lugares, secciones y periódicos.
    - Los KPI puedes ser tipo de lector, preferencias de este, noticias leídas y destacadas, temáticas recurrentes.