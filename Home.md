# Wiki – War of wonders


# Propuesta de Proyecto Actualizada

Nombre del proyecto: War of Wonders

## Descripción general

Muchos ciudadanos han vivido en una misma zona durante años sin conocer plenamente los lugares de interés cercanos ni fomentar vínculos con su comunidad. War of Wonders surge como una aplicación en forma de videojuego que motiva a los usuarios a explorar su entorno, descubrir puntos de interés y compartir experiencias. La propuesta combina entretenimiento y exploración real, fortaleciendo al mismo tiempo la conexión entre los habitantes de un mismo lugar.

## Objetivo principal

El objetivo es incentivar la exploración urbana y comunitaria mediante una experiencia lúdica que invite a los usuarios a salir, conocer y disfrutar su entorno mientras interactúan con otros jugadores. De esta manera, se busca promover tanto el entretenimiento como el sentido de pertenencia a la comunidad.

## Tecnologías utilizadas

- Android Studio: entorno de desarrollo.
- Kotlin: lenguaje principal de programación.
- Jetpack Compose: creación de interfaces modernas y reactivas.
- GitHub: control de versiones y colaboración en equipo.
- Figma / Canva: diseño de prototipos y mockups.


# Diagrama de Clases Actualizado

El diagrama de clases representa la estructura principal del videojuego, donde el Jugador es el eje central. Este puede pertenecer a un Clan, comunicarse mediante Chats, Mensajes y recibir notificaciones, además de usar Recursos y domesticar Criaturas que se encuentra en el mapa en puntos específicos. Los jugadores recorren un mapa que contiene distintos puntos de interés, los cuales almacenan recursos y sirven como escenario para disputas entre clanes. Asimismo, los combates registran enfrentamientos entre jugadores o grupos, definiendo atacantes, defensores y resultados.

El Mapa contiene distintos Puntos de Interés, cada uno con características como clima, altitud y zona, que a su vez pueden almacenar recursos y ser escenario de disputas entre clanes. Las Criaturas cuentan con atributos como fuerza, salud y poderes, mientras que los recursos tienen valores de ataque, defensa, durabilidad y rareza. Por su parte, los Chats, Mensajes y Notificaciones representan los distintos medios de comunicación entre los jugadores y el sistema.

![ProyectoMóvil](https://github.com/user-attachments/assets/b4b233e7-f9c1-46c7-90a8-a10371b081bd)

# Propuesta de Hardware (Sensores)

La propuesta de sensores busca integrar las capacidades del dispositivo móvil con la dinámica del videojuego para enriquecer la experiencia de los usuarios.

- Cámara: El uso de la cámara permite capturar fotografías que se asocian a puntos de interés o centros de clanes, creando además galerías personalizadas.
- GPS: Se encarga de la localización en tiempo real, lo cual facilita la creación de mapas interactivos, la ubicación de jugadores y la clasificación de criaturas según regiones o países.

<img width="669" height="372" alt="image" src="https://github.com/user-attachments/assets/c49eace7-bbae-4185-9b38-906b5fe52412" />

Otros sensores aportan mecánicas adicionales vinculadas al entorno físico.

- El barómetro, junto con el GPS, permite generar criaturas o recursos exclusivos según altitud y temperatura, agregando realismo y variabilidad geográfica.
- De forma complementaria, el acelerómetro y giroscopio registran movimientos del dispositivo para acciones activas como atrapar criaturas, además de medir pasos o distancias recorridas, lo que se traduce en recompensas dentro del juego.

<img width="669" height="374" alt="image" src="https://github.com/user-attachments/assets/45c79fed-15d7-4f1f-a232-e79e656460a5" />

- El sensor de luz y el magnetómetro amplían la interacción con el ambiente. El primero determina la aparición de criaturas nocturnas o diurnas en función de la iluminación, e incluso introduce criaturas invisibles que requieren activar la linterna.
- El segundo detecta variaciones magnéticas en el entorno, habilitando la aparición de metales o criaturas especiales, y en conjunto con el acelerómetro ayuda a orientar el dispositivo.

<img width="666" height="373" alt="image" src="https://github.com/user-attachments/assets/8988c12f-eb40-4bb8-9dac-314757971036" />


# Prototipos (Mockups)

https://www.figma.com/design/AihQsrYGmwnHi9jNKLdsrL/jueguito?node-id=0-1&t=r3LpRxBn1oKCo7k4-1

<img width="565" height="660" alt="image" src="https://github.com/user-attachments/assets/50f08d49-18d7-4ebc-9cbb-c634210a3ced" />


# Historias de Usuario

## Épica 1. Gestión de Cuentas

![Imagen de WhatsApp 2025-10-22 a las 08 49 55_2cd62772](https://github.com/user-attachments/assets/f5b05f2b-1a55-447f-b1de-b9f2d17eaf37)

Como usuario quiero poder gestionar mi cuenta dentro de la aplicación para poder acceder a las funcionalidades personalizadas del programa.

ID: 1.1  
Título: **Registro**  
Descripción: Como usuario quiero poder registrarme dando mis datos para crear una cuenta.  
Criterio de aceptación: Al completar todos los campos obligatorios, el sistema crea el perfil.

ID: 1.2  
Título: **Ingresar**  
Descripción: Como usuario quiero iniciar sesión con mis credenciales para acceder a la aplicación.  
Criterio de aceptación: Si las credenciales son correctas, se ingresa.

ID: 1.3  
Título: **Recuperar contraseña**  
Descripción: Como usuario quiero poder recuperar mi contraseña para acceder de nuevo si la olvido.  
Criterio de aceptación: Al ingresar mi email válido, el sistema envía un enlace de recuperación.

ID: 1.4  
Título: **Ver perfil**  
Descripción: Como usuario quiero poder ver mi información de perfil para consultar mis datos actuales.  
Criterio de aceptación: La pantalla muestra correctamente mi información actual.

ID: 1.5  
Título: **Editar perfil**  
Descripción: Como usuario quiero poder editar mi información para tener los datos actualizados.  
Criterio de Aceptación: Al modificar un dato y guardarlo, se actualiza correctamente.

ID: 1.6  
Título: **Cerrar sesión**  
Descripción: Como usuario quiero cerrar sesión para salir de la aplicación de manera segura.  
Criterio de Aceptación: Al hacer clic en cerrar sesión, el sistema termina la sesión y redirige a la pantalla de inicio.

## Épica 2. Funcionalidades Sociales y Comunidad

![Imagen de WhatsApp 2025-10-22 a las 08 49 55_43394820](https://github.com/user-attachments/assets/597474ef-ff5e-4aae-a0f2-a4cd6991f826)

Como usuario quiero poder interactuar con otros jugadores a través de clanes, chat y un mapa social, para formar comunidad y colaborar dentro del juego.

ID: 2.1  
Título: **Crear clan**  
Descripción: Como usuario quiero poder crear un clan asignándole un nombre y un territorio inicial.  
Criterio de aceptación:  
Si el nombre está disponible y cumple con las reglas, el clan se crea.  
Es registrado como líder del clan.

ID: 2.2  
Título: **Unirse a clan**  
Descripción: Como usuario quiero poder unirme a un clan existente para participar en su comunidad.  
Criterio de aceptación:  
La solicitud se aprueba automáticamente.  
Si el clan requiere aprobación, queda en estado “pendiente” para el líder.

ID: 2.3  
Título: **Abandonar un clan**  
Descripción: Como usuario quiero poder abandonar un clan para dejar de ser parte de esa comunidad.
Criterio de aceptación:  
Al confirmar mi decisión, ya no aparezco como miembro del clan.

ID: 2.4  
Título: **Expulsar miembros**  
Descripción: Como líder de un clan quiero poder expulsar a un miembro del clan.  
Criterio de aceptación:  
Solo los líderes pueden usar esta acción.  
El miembro expulsado recibe una notificación y deja de aparecer en la lista de miembros.

ID: 2.5  
Título: **Ver mapa de clanes**  
Descripción: Como usuario quiero ver un mapa con la ubicación de los clanes para encontrar comunidades cercanas.  
Criterio de Aceptación: El mapa muestra clanes cercanos y permite filtrarlos por nombre.

ID: 2.6  
Título: **Usar chat de clan**  
Descripción: Como miembro de un clan quiero poder enviar mensajes en un chat privado para comunicarme con los otros miembros.  
Criterio de Aceptación: Solo los miembros del clan pueden enviar y recibir mensajes.

## Épica 3. Interacción con el Entorno y el Mapa

![Imagen de WhatsApp 2025-10-22 a las 08 49 55_b55d3c7e|200](https://github.com/user-attachments/assets/7efac986-1eba-415d-8b20-7a49e6be1dd2)

Como usuario quiero explorar el mapa del juego, visualizar elementos importantes y gestionar rutas para interactuar con criaturas, recursos y objetos en el mundo.

ID: 3.1  
Título: **Ver mapa**  
Descripción: Como usuario quiero ver el mapa del mundo del juego para ubicarme y explorar.  
Criterio de aceptación: El mapa se carga correctamente y muestra mi posición.

ID: 3.2  
Título: **Ver puntos de interés**  
Descripción: Como usuario quiero ver en el mapa los puntos de interés para saber dónde interactuar.  
Criterio de aceptación:  
Los puntos de interés se muestran claramente con iconos.  
Puedo pulsar en un punto para ver detalles.

ID: 3.3  
Título: **Manejar rutas/puntos**  
Descripción: Como usuario quiero poder crear, modificar o eliminar rutas o puntos de interés propios.  
Criterio de aceptación: La base de datos se actualiza correctamente.

ID: 3.4  
Título: **Ver criaturas y recursos**  
Descripción: Como usuario quiero ver criaturas o recursos cercanos en el mapa para poder interactuar con ellos.  
Criterio de aceptación:  
Las criaturas o recursos aparecen solo en el rango visible del mapa.  
La aparición de estos ítems dependen del entorno real.

ID: 3.5  
Título: **Manejar criaturas/recursos**  
Descripción: Como usuario quiero atrapar o soltar criaturas o recursos que estén cerca en el mapa para añadirlos a mi inventario.  
Criterio de Aceptación:  
Si estoy en la ubicación adecuada, puedo atrapar el elemento.  
Al soltarlo, desaparece de mi inventario y queda en la posición actual.

ID: 3.6  
Título: **Usar ítems**  
Descripción: Como usuario quiero poder usar los ítems de mi inventario para las batallas o el clan.  
Criterio de Aceptación:  
Los dos tipos de ítems tienen funcionalidades distintas.  
Se debe poder ver información del ítem.

## Épica 4. Combates entre Clanes

Como usuario quiero participar en batallas entre clanes para competir, ganar territorio e interactuar usando recursos del juego.

ID: 4.1  
Título: **Declarar territorio**  
Descripción: Como miembro de un clan quiero reclamar un territorio como propio o de la comunidad.  
Criterio de aceptación:  
Si el territorio es terra nullius se agrega al clan o personal.  
Si tiene dueño, se inicia combate entre clanes.

ID: 4.2  
Título: **Iniciar combate o ceder**  
Descripción: Como miembro de clan puedo iniciar un combate si alguien reclama un territorio de mi propiedad, o puedo ceder el territorio.  
Criterio de aceptación:  
Si se acepta el combate, se inician las dinámicas de éste.  
Si cedo el territorio, se actualiza el mapa.

ID: 4.3  
Título: **Preparar equipo para batalla**  
Descripción: Como usuario necesito seleccionar ítems para entrar a un combate, o solicitar ayuda.  
Criterio de aceptación: Se puede elegir recursos dentro del límite permitido por batalla.

ID: 4.4  
Título: **Participar en la batalla**  
Descripción: Como integrante de una batalla quiero conocer el desarrollo de la batalla y las dinámicas a tener en cuenta.  
Criterio de aceptación: Al final de la batalla, se muestran los resultados individuales y del clan.

ID: 4.5  
Título: **Ver resultados de batalla**  
Descripción: Como usuario quiero poder ver los resultados de las batallas entre clanes para conocer estados, premios y territorios.  
Criterio de Aceptación: Se debe guardar las batallas por periodos a corto plazo.

## Épica 5. Monetización y Compras

Como usuario quiero poder acceder a una tienda dentro de la aplicación para comprar artículos y obtener recompensas viendo anuncios.

ID: 5.1  
Título: **Ver tienda**  
Descripción: Como usuario quiero ver una tienda dentro del juego para conocer los artículos disponibles y sus precios.  
Criterio de aceptación:  
La tienda muestra los artículos organizados por categoría.  
Puedo ver detalles y precios de cada artículo.

ID: 5.2  
Título: **Comprar artículos**  
Descripción: Como usuario quiero comprar artículos para personalizar mi experiencia.  
Criterio de aceptación:  
Los artículos no deben ser los mismos naturales.  
Se descuenta el costo correspondiente.

ID: 5.3  
Título: **Ver anuncios**  
Descripción: Como usuario quiero ver anuncios dentro de la app para poder obtener recompensas gratuitas.  
Criterio de aceptación: El anuncio debe verse completo para poder reclamar la recompensa.


