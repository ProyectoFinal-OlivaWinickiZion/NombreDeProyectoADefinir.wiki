**-En el primer inicio**: Introducción a la app, con opción de Usuario experto y Usuario principiante. La primera lleva directo a la interfaz de tips para quisquillosos, y la segunda opción a un seteo de configuraciones para proveer una mejor UX.

**-Seteo de configuraciones**: se recomendará que un usuario avanzado asista al básico, pero se tiene la intención de que sea sencillo también para ellos. Debe haber un botón en el margen inferior que diga “Ya sé esto” y saltee la lección. 
-Ajustar el tamaño de la letra para que sea legible.
-Clase de botones físicos/digitales del teléfono. 
-Para qué sirven y dónde están ubicados. Se deberá decir si están en el costado izquierdo o derecho. Ejemplo, Motorola tiene los botones de volumen y desbloqueo en el costado derecho, mientras que Samsung los tiene en el costado izquierdo a los de volumen y al de desbloqueo en el derecho.
-Clase de simbología. 
-Lista de símbolos a enseñar:
-Flecha hacia atrás (para volver)
-Home (para ir al home)
-Papelera (de eliminados)
-Lápiz (para editar)
-Lupa (para buscar)
-Cruz (para eliminar)
-El “+” (de creación de contenido)
-Engranaje/Llave francesa (de configuración)
-Corazón (de “me gusta”)
-Estrella (de “favorito/s”)
-Speaker (de volumen)
-Los 3 puntos (de opciones)
-Clip (de adjuntar archivo)
-Globo de diálogo (de comentarios)
-Teléfono (de telefonía)
-Micrófono (para grabar audio)
-La “i” (de información/más información)

**-Las lecciones**: la metodología que se utilizará para enseñar al usuario consistirá un sistema de paso a paso en activities superpuestas a la aplicación de la que se tiene que enseñar. Como no se puede usar en simultáneo nuestra aplicación junto con la que se tiene que enseñar, utilizaremos un sistema con una notificación siempre activa, que cambiará acorde a lo que esté sucediendo en nuestra app de forma nativa. A modo explicativo, esto es lo que sucedería si el usuario quisiera iniciar la lección de cómo tomar una foto:
-Dentro de nuestra app, una vez apretado el botón de “aprender”, llevará directamente a la aplicación de cámara.
-El usuario luego tendrá que abrir la barra de notificaciones, y por encima de todas las demás, estará una notificación siempre activa de nuestra aplicación. 
-En la misma, deberá presionar donde diga “Iniciar lección”.
-Se abrirá una activity nuestra por encima de la aplicación de la cámara, que indicará con texto y flechas qué tiene que hacer el usuario para sacar una foto.
-Una vez que el usuario haya entendido qué tiene que hacer, tendrá que apretar el botón de “entendido”, que cerrará la activity y dejará la de la cámara abierta disponible para que el usuario haga lo que se le indicó previamente. 
-Para ir al siguiente paso, deberá volver a abrir el panel de notificaciones, y seguir con la lección.
-Si el usuario siente que no está sucediendo lo que debería pasar, tendrá la opción de volver un paso atrás, adelantar uno, o reiniciar la lección por completo, lo que haría lo mismo que el botón “Aprender” de nuestra aplicación. 
-Una vez terminado, la notifiación permanente pasa a ser un acceso directo a la aplicación.

**-Panel de lecciones básicas**: estará dividido en dos tabs, una siendo la de las lecciones en sí, y la otra con las lecciones recomendadas. 
-Ambas partes tendrán un slideview vertical.
-El tab de lecciones estará dividido en categorías puntuales que serán definidas en base a cómo el usuario desee organizar las lecciones. 
-Forma 1: Mensajería (lecciones de uso de WhatsApp, Mensajería, Teléfono, Mensajes de Facebook, etc), Telefonía (), Redes sociales (Facebook, Instagram), Organización (toma de notas en Google Keep, uso de calendario, recordatorios, alarmas),  Configurar el dispositivo (conectar a una red Wi-Fi, activar rotación de pantalla, cambiar fondo de pantalla), Fotografía y video (sacar fotos y videos, ver la galería, y enviar fotos a través de WhatsApp).
-El tab de lecciones recomendadas será en base a los temas de las búsquedas más realizadas. Por ejemplo, si busca cosas de mensajería, se mostrarán cosas de mensajería antes que de fotografía.

**-Panel de tips para quisquillosos**: será una activity que contendrá tips y consejos de las aplicaciones más reconocidas, así como las últimas funcionalidades de sus actualizaciones. El fin que tiene es el de ayudar a personas que ya tienen experiencia con el manejo de smartphones, pero desconocen funcionalidades que le podrían ser útiles. 
-Las lecciones no serán como las del panel de lecciones básicas, sino que será mucho más sencillo y dinámico, ya que contamos con que quienes quieran aprender tips y consejos ya manejan celulares con eficacia. 
-Debe haber una notificación que en el caso de que el usuario haya actualizado una nueva versión de una aplicación, y que dentro de esa versión haya cambios, le notifique que si desea aprenderlos, puede hacerlo en la aplicación. 

**-Panel de preguntas y respuestas de la comunidad**: será un activity en el cual se podrán formar preguntas sobre cosas que el usuario desee hacer. Saldrá derivado de cuando el usuario no encuentre lo que está buscando. Nos basaremos en el formato de StackOverflow, y se buscará recompensar a los usuarios que respondan y sean los mejores puntuados en cuestión de calidad de respuesta. Tiene que haber una función que permita habilitar notificaciones de cuando respondan una pregunta ajena que el usuario haya marcado, o se cambie la respuesta mejor puntuada. 

**-Configuración**: 
-Encender/apagar notificaciones diarias de lecciones recomendadas
-Selección de personaje entre el perro Albert (default), la gata Atenea, y el búho Winston. 
-Cambiar el nombre con el cual el personaje se dirige al usuario
-Cambiar comportamiento de las notificaciones del panel de preguntas y res





