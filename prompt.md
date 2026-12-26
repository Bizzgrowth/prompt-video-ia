# El prompt

Cópialo completo, cambia lo que está entre `[corchetes]` y pégalo en Claude Code, abierto en una carpeta vacía.

**Necesitas:** [Node.js](https://nodejs.org) 20 o superior, Google Chrome y [ffmpeg](https://ffmpeg.org/download.html). Si te falta algo, el prompt le pide a la IA que te ayude a instalarlo. **Sale:** un storyboard, tres variantes para escoger y, con tu aprobación, un video MP4 sin audio.

```text
Haz un video de tipografía en movimiento en el que una sola historia avanza frase por frase y el estilo gráfico cambia por completo en cada golpe. Todo se dibuja con código: letras, ojo, manos, llamas y pantallas.

MIS DATOS
- Marca: [nombre]. Logo: [logo.png con fondo transparente]. Cuenta: [@micuenta]
- Mis imágenes: [de 6 a 14 capturas o fotos mías, en img/]. Antes de usarlas, avísame si en alguna se ven datos de clientes.
- Mis productos o servicios: [de 4 a 12: nombre, una línea verdadera y su ícono, si lo tiene]
- Color del cierre: [#1270E4]
- Palabra para comentar: [PROMPT]. Qué recibe quien la comenta: [te enviamos el prompt para hacer uno así]
- Formato: [1080x1920, o 1920x1080]. Duración: [20,8 segundos]. 30 cuadros por segundo.

ANTES DE EMPEZAR
- Revisa si tengo Node.js 20 o superior, Google Chrome o Chromium, y ffmpeg con libx264. Si falta algo, muéstrame una sola lista: qué es, para qué sirve, cuánto pesa y si cuesta. Instálalo solo cuando te diga que sí (winget en Windows, Homebrew en Mac, el gestor de paquetes en Linux).
- Con mi permiso, instala en esta carpeta puppeteer-core y guarda en fuentes/ las letras en woff2, con licencia abierta. El video no debe depender de internet.
- Todo tiene que correr igual en Windows, Mac y Linux: arma las rutas con path.join y busca Chrome donde lo pone cada sistema.
- Si falta un dato de MIS DATOS, pregúntamelo en un solo mensaje. No inventes cifras, clientes, testimonios, funciones ni resultados. Lo que sea de ejemplo, dímelo.

LA HISTORIA
Entre comillas va el texto que usamos nosotros. Propón el mío con el mismo arco y muéstramelo en el storyboard: un momento reconocible, lo que hoy cualquiera puede hacer, lo que eso trae, «PERO», el problema, y lo que marca la diferencia, que lleva a la palabra. Léelo de corrido y sin imágenes: tiene que entenderse solo.

LAS CATORCE ESCENAS
Los tiempos son los de nuestro video. Si una frase no cumple el tiempo de lectura que pido abajo, alarga su escena. Las palabras sueltas pueden durar 0,5 s.
0. Portada. El primer cuadro no puede salir vacío: muestra una frase completa que invite a parar.
1. 0,0-0,6 · «En 2027». Fondo gris muy claro. Se escribe letra por letra y el último dígito rueda como un contador: el 6 sale por arriba y el 7 entra por abajo, desvanecidos en los extremos.
2. 0,6-1,2 · LA MÁQUINA QUE MIRA. Negro. Las mismas letras, curvadas, cada una con caja roja fina, punto verde, coordenadas y líneas punteadas con flecha que las unen. Tres o cuatro veces se vuelven píxeles grandes y regresan.
3. 1,2-3,2 · «Todos pueden crear una app». Una caja de texto escribe la frase sin moverse. Cada 3 o 4 cuadros cambia todo lo demás: fondo, color de la caja, título, botones y la tarjeta que asoma abajo. Son ocho mundos distintos, entre claros, oscuros, con foto y de color.
4. 3,2-4,5 · «Cada día nacen productos nuevos.» Fondo casi blanco, texto negro. Mientras se escribe, el fondo salta un par de veces a trama de símbolos.
5. 4,5-5,8 · LA PILA. 14 ventanas con mis imágenes caen una tras otra sobre la frase, cuando ya se leyó, mientras la cámara se aleja (de 1,42 a 0,98, frenando). Cada una entra en 3 cuadros, de 96,5 % a 100 %, con esquinas de 13 px, sombra suave y curva de pantalla vieja. Tres quedan medidas con esquinas celestes y líneas punteadas.
6. 5,8-6,9 · «PERO». Primero, letras tan cerca que solo se ven bloques, equis y círculos. Después, la palabra entera en cuadritos de 18 px sobre negro.
7. 6,9-8,4 · «muchos pasan sin que nadie los vea.» La pila se vuelve trama; debajo se abre un ojo enorme. Pasa de borroso a nítido y en su iris se reflejan mis ventanas.
8. 8,4-9,2 · «nadie». En cuadritos, letra por letra, con cajas y arcos punteados. Dos veces se invierte a negro sobre blanco.
9. 9,2-10,1 · «todo gran producto». Los íconos de mis productos, enormes, uno cada 2 cuadros. La frase no se mueve.
10. 10,1-11,3 · «empieza con» y «un». Manos hechas de letras de máquina entran por arriba y por abajo. Luego, «un» crece en cuadritos del 30 % al 106 % en 6 cuadros.
11. 11,3-13,5 · «buen», «lanzamiento». Una llama azul violeta y otra roja, hechas de trama: centro blanco, halo de color, fondo negro. Entre las dos, un golpe blanco con una estela de fibras grises.
12. 13,5-15,6 · «y todo gran lanzamiento», «empieza con». Columnas finas de luz forman unas alas, un aro y un público. Vuelve el ojo, oscuro y en trama.
13. 15,6-17,3 · «un gran video». Publicaciones de mis productos, una cada 4 cuadros, debajo de la frase quieta.
14. 17,3-20,8 · EL CIERRE. Un golpe de trama y vuelve el gris claro del principio. «Comenta»; la palabra se arma en cuadritos de mi color (círculo, equis, lleno), dentro de una caja fina; debajo, qué recibe la persona; arriba, mi logo. Desde el borde de abajo sube la misma trama. Todo quieto hasta el final.
Si no tengo tantas imágenes o productos, repite con otro encuadre. No inventes ninguno.

LOS EFECTOS, CON NÚMEROS
- Trama de símbolos: divide la imagen en celdas de 22,5 px (15 en las ventanas, 33 en lo blanco), mide la luz de cada una y dibuja, de oscuro a claro: nada, diagonal, equis, círculo, cuadro, cuadro con diagonal, cuadro con equis; desde el 30 % de luz, celda llena con una equis, una diagonal o un punto en negro. Conserva el color de la imagen y súbele el contraste antes, entre 1,4 y 1,5.
- Palabra en cuadritos: píntala en un lienzo oculto, llévala a la cuadrícula y llena las celdas cubiertas casi a la mitad o más. Deja un respiro entre cuadros.
- Pantalla vieja, sobre la escena y nunca sobre la frase: desenfoque de 0,7 px en el centro y 1,5 en los bordes, líneas horizontales cada 7 px con 1 a 9 % de fuerza, viñeta de 3 a 30 % y grano de 1 a 2 %.
- El ojo se dibuja: piel de azul a naranja, unas 300 fibras en el iris, 120 pestañas arriba y 96 abajo, pupila, dos brillos y el reflejo curvado sobre la córnea. Los párpados se abren en 0,4 s.
- Los cortes son secos. El paso de una escena a otra lo da la trama, de 1 a 4 cuadros sueltos, no un fundido.

LA FRASE MANDA
- En los cambios rápidos se queda en el mismo sitio y del mismo tamaño. Solo cambia de color: oscura en los cuadros claros, clara en los oscuros.
- Si el fondo no da contraste, pon detrás una sombra ancha y difusa del tono del fondo y súbela solo hasta llegar a 7:1. Mídelo en cada cuadro.
- Letras: Inter 600 y 700; Archivo condensada 700 para las palabras en cuadritos. En vertical: años, 352 px; «buen», 340; «empieza con», 232; «un gran video», 226; «Comenta», 204; «todo gran producto», 196; «Cada día…», 182; «lanzamiento», 156; «muchos pasan…», 150; la caja, 122; lo que recibe, 116. La palabra para comentar ocupa todo el ancho útil y unos 360 px de alto.
- Reserva desde el inicio el ancho del texto completo: las letras no se corren mientras se escriben.
- En vertical, la frase va arriba y la imagen abajo. No recortes un diseño horizontal: vuelve a componer cada escena.

QUE SE LEA, POR ENCIMA DE CUALQUIER EFECTO
- Tamaños mínimos en 1080 de ancho: frase 72 px, palabra suelta 150 px, texto de apoyo 56 px, llamada a comentar 66 px; peso 600 o más. Si es horizontal (1920x1080): frase 96 px.
- Contraste mínimo con el fondo, medido en el peor cuadro: 4,5:1 en frases grandes y 7:1 en texto de apoyo.
- Cada frase queda entera y quieta 0,3 s por palabra, y nunca menos de 1 s. Mídelo con código, desde que termina de entrar hasta que empieza a salir. La escena se puede mover; la frase, no.
- En vertical, todo lo importante va entre los 270 y los 1440 px de alto y entre los 64 y los 940 px de ancho: el resto lo tapan los botones de la aplicación. Nada cruza por encima de un texto mientras se lee.
- Deja aire alrededor de cada letra en máscaras y recortes: las tildes, la ñ, la «g» y el «¿» son lo primero que se corta.
- El cierre queda completo y quieto al menos 2,5 s: logo, «Comenta», la palabra y mi cuenta.

CÓMO SE DIBUJA
- Una página con un solo lienzo <canvas> del tamaño final y una función dibuja(t) que pinta el segundo t completo, sin depender del cuadro anterior. El mismo t da siempre la misma imagen, en cualquier orden.
- Prohibido Math.random, Date, setTimeout y las animaciones de CSS. Para el azar, una función con semilla.
- Tres archivos: datos.js (textos, colores, logo y tiempos), efectos.js (piezas que se repiten) y escenas.js. Cambiar una frase no debe tocar el dibujo.
- Espera a que carguen letras e imágenes antes del primer cuadro. Lo que no cambia se dibuja una vez y se reutiliza.
- Cada escena se pinta en lienzos 2D al doble del tamaño. Después pasan por WebGL2, que hace la perspectiva, la lente y la pantalla vieja. La frase se pinta al final, encima y sin esos efectos.

CÓMO SE EXPORTA
- Un servidor local de Node en 127.0.0.1 y puppeteer-core abren Chrome sin ventana. No captures la pantalla: es lo más lento.
- La página pide dibuja(i/30) y codifica cada cuadro ahí mismo con VideoEncoder (WebCodecs): avc1.640029, 40 Mb/s variables, por procesador, formato annexb y un cuadro clave al empezar cada parte. Espera cuando haya más de 2 cuadros en cola y manda los trozos a Node en orden, con fetch.
- Trabaja por partes de 60 cuadros, cada una en su archivo. Si Chrome se cierra, ábrelo y sigue en la parte que falta.
- ffmpeg une las partes en orden (con -r 30 antes de la entrada, porque el H.264 suelto no trae tiempos) y deja el MP4: H.264 yuv420p, -crf 18, etiquetas bt709, 30 cuadros por segundo, faststart, sin audio.
- Compara un cuadro del MP4 con el mismo cuadro del lienzo. Si un color plano cambia más de 3 niveles de 255, o si Chrome no trae H.264, manda cada cuadro como PNG a ffmpeg con scale=out_color_matrix=bt709:out_range=tv.

TRES PASOS, SIN SALTAR NINGUNO
Primero escribe en una frase el propósito: quién mira, qué se lleva y qué hace después. Una escena que no le sirva a esa frase, sobra.
1. STORYBOARD. Dibuja con el mismo código del video un cuadro final por escena, a tamaño real, y júntalos en una hoja con el segundo, el texto y qué pasa. Muéstramela y detente hasta que la apruebe.
2. VARIANTES. Con el storyboard aprobado, dibuja las escenas 3, 6, 7 y 14 en tres versiones que se distingan de verdad: A, tal como está descrita; B, con mis colores en las tramas y las luces; C, con otra pareja de letras y otra composición. Ponlas lado a lado, con letra (A, B, C…). Puedes recomendar una; elijo yo, o te pido combinar.
3. VIDEO. Solo con el storyboard y la variante aprobados. Antes del final, saca un borrador a la mitad del tamaño para revisar el movimiento. Cada versión lleva número nuevo (video_v1.mp4, video_v2.mp4); nunca reemplaces una anterior.
El video va mudo. Pon sonido solo si te lo pido. Si pido que aparezca una persona, déjala como avatar en una capa aparte, con sus tiempos, para cambiarla después por mi grabación.

ANTES DE MOSTRARME ALGO
Mira tus propias imágenes; no respondas de memoria. Con un solo «no», corrige y vuelve a mirar.
1. A 200 px de ancho (400 si es horizontal), ¿leo todas las frases sin esfuerzo? ¿Ninguna está tapada, cortada o montada sobre otra?
2. ¿Cada frase cumple tamaño, contraste, tiempo y zona segura, medidos?
3. ¿Hay un color que manda y puedo señalar de dónde viene la luz? ¿Las sombras le hacen caso?
4. ¿Alguien que no conoce la marca entiende sin sonido qué es y qué hacer?
5. ¿Ningún cuadro parece plantilla, diapositiva o calcomanía?
Con el video hecho, además:
6. Saca 6 cuadros por segundo y míralos todos. Mira de a uno los 6 anteriores y los 6 posteriores a cada corte: busca saltos, bordes sin pintar y destellos que no pusiste.
7. Dibuja el mismo segundo dos veces, con otros en medio: deben salir idénticos.
8. Comprueba con ffprobe tamaño, duración, 30 cuadros por segundo y que no haya audio.
Al entregar, dime qué revisaste y qué quedó sin resolver.

LÍMITES
Usa solo mis imágenes y lo que dibujes con código. Nada de generadores de video, plantillas, logos ni pantallas de otras empresas, ni cuadros de videos ajenos.
```
