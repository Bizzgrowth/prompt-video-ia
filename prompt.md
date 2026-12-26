# El prompt

Cópialo completo, cambia lo que está entre `[corchetes]` y pégalo en Claude Code, abierto en una carpeta vacía.

**Necesitas:** [Node.js](https://nodejs.org) 20 o superior, Google Chrome y [ffmpeg](https://ffmpeg.org/download.html). **Sale:** un storyboard en imágenes y, cuando lo apruebes, un video MP4 sin audio.

```text
Haz un video de tipografía en movimiento en el que una sola frase avanza por partes y el estilo gráfico cambia por completo en cada golpe. Todo se dibuja con código. No uses generadores de video, plantillas ni Blender.

MIS DATOS
- Marca: [nombre de tu marca]. Logo: [logo.png, con fondo transparente, en esta carpeta]
- Colores: principal [#1C80F1], oscuro [#081A2E], claro [#F1F3F6]
- Letra: [Inter para los textos y Archivo para las palabras enormes]
- Qué ofrezco, en una frase: [hacemos IA para tu negocio]
- Para quién, de 3 a 5 palabras sueltas: [tienda, clínica, despacho, constructora, negocio]
- Mis imágenes: [entre 3 y 6 capturas o fotos mías, en la carpeta img/]
- Palabra que quiero que comenten: [PROMPT]
- Qué recibe quien la comenta: [el prompt para crear su propio video]
- Formato: [vertical, 1080x1920]. Duración: [17 segundos]. 30 cuadros por segundo.
Si falta un dato, pregúntamelo. No inventes cifras, clientes, testimonios ni resultados.

LA IDEA
Quien mira no debe poder adivinar el siguiente cuadro, pero sí seguir la frase sin esfuerzo. Lo que cambia es el mundo; lo que sostiene todo es la frase. Y la frase entera empuja hacia la última pantalla: la palabra que hay que comentar aparece antes, como parte de la historia, para que al final se sienta esperada.

LA FRASE
Escribe tú el guion con mis datos y muéstramelo antes de dibujar. Sigue este arco:
1. Un momento reconocible: «Llega 2027».
2. Lo que hoy cualquiera puede hacer.
3. El problema que eso trae.
4. «PERO».
5. Lo que marca la diferencia, que termina en la palabra que quiero que comenten.
6. Qué hago yo y para quién.
7. La invitación: la pregunta, la palabra y qué recibe la persona.
Frases cortas, dichas como habla la gente. Si una línea no se entiende sola y sin sonido, reescríbela.

LOS GOLPES (para 17 segundos; si cambias la duración, reparte en proporción)
0,0-1,5  EL NÚMERO QUE RUEDA. Fondo claro con puntitos en los bordes. El texto se escribe letra por letra y el último dígito gira como un contador: frena en cada número, y el anterior y el siguiente se asoman desvanecidos arriba y abajo. Si hay una palabra que lo acompaña, como «Llega», entra solo cuando el número se detiene en el último.
1,5-2,4  LA MÁQUINA QUE MIRA. Fondo oscuro. El número cae letra por letra sobre un arco. Cada letra lleva su caja fina, un punto en el centro, sus coordenadas en letra monoespaciada y líneas punteadas curvas con flecha que unen unas con otras. Durante unos pocos cuadros las letras se vuelven píxeles grandes y regresan.
2,4-4,8  LA CAJA QUE ESCRIBE. Una caja de texto, siempre en el mismo sitio y del mismo tamaño, escribe la frase con su cursor. Cada 0,2 segundos cambia todo lo demás: fondo, color de la caja y título de arriba. Dibuja con código al menos seis mundos muy distintos: papel, noche, amanecer con dunas, ciudad con ventanas, manchas de color, mar.
4,8-6,9  TODO IGUAL. Fondo claro y la frase en el centro. A su alrededor se apilan tarjetas idénticas, levemente curvas. Tres de ellas quedan marcadas con una caja y la etiqueta «igual».
6,9-7,6  PERO. La palabra enorme, hecha de cuadritos, sobre un fondo donde el golpe anterior se deshace en símbolos.
7,6-9,4  EL OJO. Un ojo muy de cerca: iris con cientos de fibras, pupila, pestañas y una ventana reflejada. Empieza convertido en trama de símbolos y se aclara desde la pupila hacia afuera, por bloques. El texto va abajo, sobre una franja oscura suave.
9,4-10,6  LA PALABRA. Fondo de mi color principal. Una nube de puntos se junta y forma, en cuadritos inclinados, la palabra que quiero que comenten. La rodean una caja y dos arcos punteados.
10,6-13,2  PARA QUIÉN. Arriba, una frase fija cuya última palabra rueda como el contador del inicio y recorre mi lista. Abajo, con cada palabra entra una imagen mía, curva como una pantalla, y se apila sobre la anterior. Recórtalas para que se vea grande lo importante: el producto trabajando, no una pantalla de inicio de sesión.
13,2-17,0  LA INVITACIÓN. Fondo claro y quieto. Mi logo se arma con cuadritos. Debajo: la pregunta, «Comenta», la palabra enorme en un botón de mi color y qué recibe la persona.

LOS EFECTOS, CON PRECISIÓN
- Trama de símbolos: reduce la imagen a una cuadrícula de celdas de unos 20 px, mide la luz de cada celda y dibuja un símbolo según esa luz, de oscuro a claro: nada, punto, diagonal, círculo, cuadro con equis, cuadro lleno. Conserva el color de la imagen.
- Texto en cuadritos: dibuja la palabra en un lienzo oculto, divídelo en celdas y pinta un cuadro donde la letra cubra casi la mitad de la celda o más. Deja una separación mínima para que se lea.
- Lámina curva: pinta la imagen en unas 90 tiras verticales, y mueve y estira cada tira según su distancia al centro. Curva leve: se nota la forma, pero se puede leer.
- Paso entre golpes: algunos cortes son secos; en otros, celdas al azar se vuelven trama durante 0,1 segundos antes y 0,1 después.
- Contador: cada cambio dura unos 0,25 segundos, con arranque y frenada suaves, y descansa antes del siguiente. Los números o palabras vecinos se desvanecen con una máscara.

LEGIBILIDAD, POR ENCIMA DE CUALQUIER EFECTO
- Una idea por pantalla y dos o tres líneas como máximo. Texto principal de 85 px o más en 1080 de ancho.
- Cada frase completa queda quieta el tiempo de leerla: cuenta 0,3 segundos por palabra y nunca menos de 0,7.
- La palabra que hay que comentar queda en pantalla al menos 2,5 segundos.
- En vertical, todo lo importante va entre los 270 y los 1440 px de alto, y entre los 64 y los 940 px de ancho: el resto lo tapan los botones de la aplicación.
- Nada se dibuja encima del texto. Si algo cruza por detrás, va una franja suave del color del fondo.
- Reserva desde el inicio el ancho del texto completo: las letras no se corren mientras se escribe.

CÓMO SE CONSTRUYE
- Un archivo HTML con un lienzo Canvas 2D del tamaño final y una función dibuja(t) que pinta el segundo t completo, sin depender del cuadro anterior.
- Tres archivos separados: datos.js con textos, colores, logo y tiempos; efectos.js con cada efecto como función propia; y escena.js con los golpes. Así cambio una frase sin tocar el dibujo.
- Si alguna escena pide 3D, usa three.js o WebGL en el mismo HTML.
- Nada de Math.random, Date, setTimeout ni animaciones de CSS. Cuando necesites azar, usa una función que dé siempre el mismo valor para el mismo número.
- Guarda las letras en la carpeta del proyecto y espera a que carguen, junto con las imágenes, antes de dibujar.
- Dibuja una sola vez lo que no cambia, como el ojo y los fondos, y reutilízalo.
- Un script de Node con puppeteer-core abre mi Chrome sin ventana, pide cada cuadro con dibuja(cuadro/30) y se lo pasa a ffmpeg. Envía cada imagen de la página a Node por un servidor local, no como texto en la respuesta: así Chrome no se cierra con cuadros pesados. Si Chrome se cierra, el script lo abre otra vez y sigue donde iba. Salida: MP4, H.264, yuv420p, faststart, sin pista de audio.
- Revisa primero que Node, Chrome y ffmpeg estén instalados. Si falta alguno, dime cómo instalarlo y espera.

PRIMERO EL STORYBOARD
Dibuja con dibuja(t) entre 10 y 12 cuadros a tamaño real y júntalos en una hoja con el segundo y una frase corta debajo de cada uno. Muéstramela y detente. No hagas el video hasta que yo lo apruebe.

ANTES DE ENTREGAR
1. Saca un cuadro cada 0,25 segundos y míralos todos. Busca texto cortado, montado o ilegible, bordes sin pintar y saltos de un solo cuadro.
2. Mira de cerca los cuadros justo antes y justo después de cada corte.
3. Dibuja el mismo segundo dos veces, con otros en medio: las dos imágenes deben ser idénticas.
4. Comprueba duración, tamaño, cuadros por segundo y que no haya pista de audio.
5. Corrige lo que encuentres y dime qué revisaste y qué quedó sin resolver.

LÍMITES
Usa solo mis imágenes y lo que dibujes con código. Nada de logos, pantallas ni personajes de otras empresas. No copies cuadros de videos ajenos.
```
