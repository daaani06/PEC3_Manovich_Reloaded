# PEC3 · Manovich Reloaded

## Dos casos de hibridación para una hipotética segunda edición de *El software toma el mando*

**Autor:** Daniel Aparicio Martin  
**Estudios:** Grado multimedia, UOC  
**Asignatura:** Cultura digital 26-27 · PEC 3  
**Fecha:** Diciembre de 2026


## Índice

1. [Planteamiento](#planteamiento)
2. [Caso 1: Figma](#caso-1-figma)
3. [Caso 2: TikTok](#caso-2-tiktok)
4. [Reflexión final](#reflexión-final)
5. [Referencias](#referencias)
6. [Licencia](#licencia)

## Planteamiento

Este repositorio es un ejercicio de ficción teórica: imagina que Lev Manovich preparase una segunda edición de *El software toma el mando* (2013) y quisiera añadir dos casos de hibridación posteriores al libro. Para decidir qué es y qué no es un híbrido uso el criterio del propio Manovich.

En su análisis, una vez que las técnicas de los medios se traducen a software, empiezan a convivir en un entorno compartido, a interaccionar, a mutar y a generar híbridos (Manovich, 2013). Eso lo diferencia del multimedia, donde los contenidos de cada medio aparecen uno junto a otro. En la hibridación se combinan además técnicas, métodos de trabajo y formas de representación, lo que Manovich llama *remezclabilidad profunda* (Manovich, 2013), y el resultado no es solo la suma de sus partes.

Con esa vara analizo dos casos: **Figma**, donde el dibujo, la maquetación, el prototipado y el código comparten un mismo espacio de trabajo, y **TikTok**, donde el vídeo, el sonido y los efectos se remezclan mediante técnicas de edición aplicadas a las obras de otras personas. En cada caso me pregunto si hay hibridación real o solo multimedia.

### Cómo reconocer una hibridación

| Concepto | Qué ocurre | Cómo reconocerlo |
|---|---|---|
| **Remediación** | Un medio nuevo representa a uno anterior | Un medio se apropia de las técnicas, formas o significación social de otro para rivalizar con él o redefinirse (Bolter y Grusin, 2000) |
| **Multimedia** | Varios medios conviven en un mismo espacio | Cada contenido aparece *uno junto a otro* sin condicionar a los demás (Manovich, 2013) |
| **Hibridación** | Las técnicas y formas de representación de distintos medios se fusionan en un entorno de software | Las técnicas interactúan y el resultado no se reduce a la suma de las partes (Manovich, 2013) |

### Guía de análisis

En cada caso respondo a estas preguntas, que salen del propio Manovich: ¿qué estrategia de hibridación observo?, ¿ofrece una nueva forma de representar o solo nuevas maneras de interactuar?, ¿qué técnicas específicas e independientes del medio aparecen?, ¿se crea un lenguaje o una plataforma nueva?, ¿es una evolución o una remezcla de medios? y, sobre todo, ¿es hibridación o solo multimedia?

## Caso 1: Figma

**En una frase:** un espacio de trabajo en el navegador donde se dibuja, se maqueta, se prototipa y se prepara el código de una interfaz, todo sobre el mismo archivo y entre varias personas a la vez.

![Figma](figma.png)

### Cómo funciona y qué medios incorpora

Figma nació como herramienta de diseño de producto, pero ha ido incorporando ilustración vectorial (Figma Draw), construcción de sitios web (Figma Sites) y generación de código a partir de descripciones o de diseños (Figma Make), según anunció la compañía en su conferencia Config de 2025 ([Figma, 2025](https://www.figma.com/blog/config-2025-press-release/)). En 2023 presentó el Dev Mode, que permite que diseñadores y desarrolladores trabajen sobre el mismo archivo con interfaces distintas y obtengan fragmentos de código CSS, iOS y Android, junto con las variables y el prototipado avanzado ([Trueman, 2023](https://www.computerworld.com/article/1629640/figma-offers-new-mode-for-developers-adds-variables-prototyping-features.html)). Según la propia empresa, más de un tercio de sus usuarios semanales se identifican como desarrolladores (Trueman, 2023).

### Qué tipo de hibridación observo (según Manovich)

Manovich clasifica los híbridos según cómo se combinan los medios (técnicas de interfaz, tipos de medios, un medio como interfaz o envoltorio de otro) y según lo que aportan: nuevas formas de representación, nuevas maneras de interactuar con formatos existentes, o ambas cosas a la vez, que es lo menos común (2013, cap. 3). Figma combina sobre todo **técnicas de interfaz** de ámbitos distintos (dibujo, maquetación, prototipado y programación) y ofrece **nuevas maneras de trabajar con un formato que ya existía**, el diseño de interfaces. Podría defenderse que además define una representación híbrida, el archivo que es a la vez dibujo, prototipo y especificación de código, es decir, nuevas herramientas y nuevo formato al mismo tiempo. Veo tres señales:

1. **Parámetros: la lógica de la programación dentro del diseño.** Manovich explica que los principios de la programación, como el uso de parámetros, se proyectan sobre la interfaz y moldean cómo trabajamos con los medios (2013, cap. 4). Las *variables* de Figma son valores que cambian según el contexto: se puede pasar un diseño de modo claro a oscuro cambiando un conjunto de variables en lugar de tocar cada elemento (Trueman, 2023). Es la «forma variable» que Manovich observa en After Effects (2013, cap. 5), aplicada al diseño de interfaces.
2. **Maquetación web dentro del dibujo.** Con *auto layout*, un elemento diseñado se comporta según reglas de maquetación adaptable, y Figma ha ampliado esa herramienta para crear diseños responsivos y, con Grid, ajustar la disposición en tiempo real ([Trueman, 2023](https://www.computerworld.com/article/1629640/figma-offers-new-mode-for-developers-adds-variables-prototyping-features.html); [Analytics India Magazine, 2025](https://analyticsindiamag.com/ai-news-updates/figma-finally-enters-the-vibe-coding-race)). El dibujo toma prestado el comportamiento de la web.
3. **El flujo de trabajo, dentro de la herramienta.** Manovich dedica un apartado a *importar/exportar*, la conectividad entre aplicaciones que sostiene el diseño contemporáneo (2013, cap. 5). Figma la lleva al interior de la propia herramienta: el Dev Mode, la conexión con GitHub o Jira y el paso de un diseño a código con Figma Make difuminan el límite entre diseñar y programar (Trueman, 2023; Figma, 2025).

### Técnicas específicas e independientes del medio

Las herramientas de dibujo vectorial son **técnicas específicas**: solo funcionan con ese tipo de datos. En cambio, copiar y pegar, buscar o el control de visualización son **técnicas independientes del medio**, válidas para cualquier elemento, y es sobre ellas donde, según Manovich, se apoya la hibridación (2013; Adell, 2024). Los enlaces entre pantallas de un prototipo funcionan, en mi interpretación, como los hipervínculos que Manovich cita entre esas técnicas.

### ¿Nuevo lenguaje, plataforma o evolución?

Más que una evolución de un programa de ilustración, veo una remezcla de técnicas de varios medios. Crea un lenguaje compartido entre diseño y desarrollo: los *design tokens*, valores únicos de referencia, como un color o un tamaño, que ambos equipos aplican de forma coherente (Trueman, 2023). Y se comporta como una plataforma, porque ya no solo sirve para diseñar, sino también para publicar sitios web y generar código (Figma, 2025).

### ¿Hibridación o multimedia?

Si Figma solo reuniera un editor de dibujo, un visor de prototipos y un editor de código, sería multimedia, herramientas una junto a otra. Lo que lo vuelve híbrido es que las técnicas se mezclan y se condicionan entre sí, un parámetro cambia el dibujo, el dibujo se comporta como maquetación web y el diseño se convierte en código, todo ello editable de forma colaborativa. No se integran medios, se fusionan técnicas.

## Caso 2: TikTok

**En una frase:** una plataforma de vídeo corto vertical donde se graba, se edita con música, texto y efectos de realidad aumentada y se remezclan los vídeos de otras personas, mientras un algoritmo decide qué ve cada usuario.

<p align="center">
<img src="tiktok.png" width="300" height="500">
</p>
### Cómo funciona y qué medios incorpora

TikTok reúne vídeo, sonido, texto superpuesto y efectos de realidad aumentada en una aplicación de móvil. Con *Stitch*, un usuario puede recortar hasta cinco segundos de otro vídeo e integrarlos en el suyo para reinterpretarlos y ampliarlos, y el nuevo vídeo atribuye al creador original con un enlace al clip ([TikTok, 2020a](https://newsroom.tiktok.com/en-us/new-on-tiktok-introducing-stitch)).Al probar Stitch en la aplicación se ve que no consiste en pegar un clip ajeno sin más: primero hay que decidir qué fragmento de la obra original se reutiliza (hasta cinco segundos) y después se graba la respuesta propia, de modo que el resultado se lee como un único vídeo en el que conviven dos voces. Los efectos tampoco los crea solo la empresa, desde 2022 cualquier creador, diseñador o desarrollador puede construir efectos con Effect House ([TikTok, 2022](https://newsroom.tiktok.com/en-us/effect-house)), con técnicas como segmentación, máscaras faciales o seguimiento de la cabeza ([TechCrunch, 2022](https://techcrunch.com/2022/04/28/camera-iq-launches-support-for-ar-effects-within-tiktoks-effect-house-platform/amp/)). Y todo se ordena en el feed «Para ti», que se construye a partir de las interacciones del usuario, la información de cada vídeo (descripciones, sonidos, hashtags) y los ajustes del dispositivo, ponderados según su valor ([TikTok, 2020b](https://newsroom.tiktok.com/en-us/how-tiktok-recommends-videos-for-you)).

### Qué tipo de hibridación observo (según Manovich)

TikTok combina **tipos de medios** (vídeo, audio, texto y realidad aumentada) y ofrece sobre todo **nuevas maneras de interactuar con un formato que ya existía**, el vídeo, que ahora puede contener a otro vídeo (Manovich, 2013). Veo tres señales:

1. **La remezcla convertida en técnica.** Manovich señala que técnicas independientes del medio como cortar y pegar pueden aplicarse a la obra de cualquiera, y que acceder a fragmentos de obras ajenas es la base de la principal estética de nuestra época, la remezcla (2013). Stitch hace de eso un botón dentro de la plataforma, con la obra original enlazada a la nueva (TikTok, 2020a).
2. **Modularidad y variabilidad.** Cada vídeo se compone de piezas reutilizables, como el sonido, el efecto o la escena ajena, y el feed es distinto para cada usuario según sus interacciones (TikTok, 2020b). Es la variabilidad que Manovich vincula con una lógica de adaptación al individuo y no de copias idénticas para todos.
3. **El acceso, automatizado.** El sistema ordena los vídeos según la probabilidad de interés del usuario y los entrega a cada «Para ti» (TikTok, 2020b). Es la automatización del acceso que Manovich describe cuando el problema deja de ser crear contenido y pasa a ser encontrarlo. En «Para ti» el orden no lo elijo yo: lo decide el sistema para cada persona, así que lo que veo no es una programación común a todos.

### Técnicas específicas e independientes del medio

Los efectos de cara o de segmentación son **técnicas específicas**: solo funcionan sobre imagen en movimiento. Cortar y pegar (Stitch) y ordenar (el ranking del feed) son **técnicas independientes del medio**, que funcionan con cualquier dato, y Manovich incluye entre ellas el ordenar, el buscar y los métodos de análisis de datos (Adell, 2024).

### ¿Nuevo lenguaje, plataforma o evolución?

Más que una evolución del vídeo, veo una remezcla de medios. En su aspecto visual, en mi lectura de la estética de la hibridez de Manovich, conviven en un mismo cuadro imagen grabada, texto, pegatinas y efectos, algo parecido al lenguaje de los gráficos en movimiento. No es una plataforma de hardware como el móvil, pero funciona como plataforma de creación y distribución, con su propio ecosistema de creadores de efectos (TikTok, 2022).

### ¿Hibridación o multimedia?

Es el caso más discutible. Si TikTok fuera solo vídeo con música y texto, sería multimedia, y buena parte de lo que circula es remezcla de *contenidos*, como memes o retos, y no de técnicas. Lo que inclina la balanza hacia la hibridación es que las técnicas se condicionan entre sí en el mismo entorno, ya que cortar y pegar es una función nativa, los efectos los construye la comunidad con una herramienta propia y un algoritmo de ordenación hace que el feed forme parte del medio. Mi conclusión es matizada, ya que TikTok es una **remezcla profunda** en sus técnicas, aunque no todo lo que ocurre en la plataforma lo sea.


## Reflexión final

*(En redacción.)*

## Referencias

- Manovich, L. (2013). *El software toma el mando*. Editorial UOC.
- Adell, F. (2024). *Remediación, multimedia e hibridación de los medios* y *«Técnicas de software», o cómo entender (hoy) el software*. Recursos de aprendizaje de Cultura digital, UOC.
- Gea, M. (2022). *Herramientas y metodología crowdsourcing para la participación y creación colectiva de conocimiento abierto*. Repositorio en GitHub: [mgea/CCpapers](https://github.com/mgea/CCpapers/tree/main/MetodologiaCrowdsourcing).
- Analytics India Magazine (2025). *Figma finally enters the vibe coding race*. [Enlace](https://analyticsindiamag.com/ai-news-updates/figma-finally-enters-the-vibe-coding-race).
- Figma (2025, 7 de mayo). *Config 2025 launches deepen Figma's design capabilities as its platform expands* [Nota de prensa]. [Enlace](https://www.figma.com/blog/config-2025-press-release/).
- Trueman, C. (2023, 21 de junio). *Figma offers new mode for developers, adds variables, prototyping features*. Computerworld. [Enlace](https://www.computerworld.com/article/1629640/figma-offers-new-mode-for-developers-adds-variables-prototyping-features.html).
- McMillan, R. (2012). *Lord of the Files: How GitHub Tamed Free Software (And More)*. Wired.
- Plantilla de partida: [mgea/PEC3_Manovich_Reloaded](https://github.com/mgea/PEC3_Manovich_Reloaded) (Gea, M.), con licencia CC BY-SA 4.0. Las aportaciones propias de este repositorio son el planteamiento, el análisis de los dos casos y la reflexión final.

## Declaración de uso de IA

He utilizado un asistente de IA (ChatGPT) para organizar la estructura del ensayo y revisar borradores.

## Licencia

El texto de este ensayo se publica bajo licencia [Creative Commons Atribución-CompartirIgual 4.0 Internacional (CC BY-SA 4.0)](https://creativecommons.org/licenses/by-sa/4.0/deed.es). El archivo `LICENSE` (MIT) procede de la plantilla original de Miguel Gea. Las imágenes y capturas de terceros conservan sus propios derechos y se citan con su procedencia.

