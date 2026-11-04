&#x20;          ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

&#x20;            EXAMEN — MICROSERVICIOS, GATEWAY Y EL MONOLITO

&#x20;                               CON API

&#x20;             Tópicos Selectos de Tecnologías Web y Móvil



&#x20;                           Eduardo Alcaraz

&#x20;          ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━





Nombre: Kevin Alejandro Cuevas Crisantos Calificación :\_\_\_\_\_\_\_\_\_





Indicaciones

════════════



&#x20; Este examen \*no\* se aprueba de memoria. Casi todas las preguntas

&#x20; tienen una respuesta que «suena bien» y está mal, o dos opciones

&#x20; defendibles donde se califica el argumento.



&#x20; Reglas:



&#x20; • Expliquen el \*porqué\*. Una conclusión sin razonamiento vale la mitad

&#x20;   (o menos).

&#x20; • Cuando digan «depende», digan \*de qué\*.

&#x20; • No hace falta código que compile; sí hace falta que el diseño cierre

&#x20;   (quién llama a quién, qué pasa si algo falla, qué ve el cliente).

&#x20; • Pueden dibujar. Un dibujo contradictorio con el texto resta.



&#x20; Puntaje: \*100 puntos\* (10 × 10).





1 — La frase del compañero (10 puntos)

══════════════════════════════════════



&#x20; En el pizarrón quedó:



&#x20;       La API separa clientes del servidor; los microservicios

&#x20;       separan servidores entre sí.



&#x20; Un compañero dice: «Entonces, si mi monolito Django expone una API y

&#x20; además lo meto en Docker, ya cumplí las dos mitades de la frase.»



&#x20; a) Desarmen su argumento. ¿Qué parte de la frase cree cumplir con la API? ¿Qué parte cree cumplir con Docker? ¿En qué se equivoca en cada una?

El compañero está confundiendo dos conceptos diferentes: la separación entre el cliente y el servidor, y la separación entre los componentes internos del servidor.

\- API: permite que diferentes clientes, como una página web o una aplicación móvil, se comuniquen con el servidor mediante una interfaz definida. Sin embargo, no significa que el servidor esté dividido internamente en varios servicios.

\- Docker: permite empaquetar y ejecutar una aplicación dentro de un contenedor, facilitando su instalación, aislamiento y despliegue. Pero utilizar Docker no convierte automáticamente una aplicación en microservicios.

Por lo tanto, tener una API y utilizar Docker no significa que se hayan implementado las dos partes de la frase.



&#x20; b) Den un contraejemplo mínimo: mismo código Django, \*con\* API y \*con\* Docker, que \*sigamos\* pudiendo llamar monolito. ¿Qué tendría que añadir (o partir) para que deje de serlo?



Podemos tener un único proyecto Django que contenga usuarios, pedidos y recomendaciones dentro del mismo código fuente. Este proyecto expone diferentes endpoints mediante una API y se ejecuta dentro de un contenedor Docker.



Aunque tenga API y Docker, sigue siendo un monolito porque sus funcionalidades principales están integradas en una sola aplicación.



Para dejar de serlo, tendríamos que separar las responsabilidades en servicios independientes, por ejemplo:

\- Servicio de usuarios.

\- Servicio de pedidos.

\- Servicio de recomendaciones.



&#x20; c) ¿La frase del pizarrón habla de \*tecnologías\* (Docker, REST) o de \*límites de proceso / despliegue\*? Defiendan su lectura con lo que  vieron en clase.



REST, Django y Docker son herramientas que pueden ayudar a implementar una arquitectura, pero ninguna garantiza por sí sola que exista una arquitectura de microservicios.



Lo importante es que los servicios tengan responsabilidades separadas, puedan ejecutarse independientemente y se comuniquen mediante interfaces definidas.



2 — Tres rutas, una trampa (10 puntos)

══════════════════════════════════════



&#x20; El equipo muestra este `urls.py' de un solo proyecto Django:



&#x20; ┌────

&#x20; │ path("usuarios/", ...),

&#x20; │ path("pedidos/", ...),

&#x20; │ path("recomendar/", ...),

&#x20; └────



&#x20; y este `docker-compose.yml':



&#x20; ┌────

&#x20; │ services:

&#x20; │   api:

&#x20; │     build: .

&#x20; │     ports: \["8000:8000"]

&#x20; │     deploy:

&#x20; │       replicas: 3

&#x20; └────



&#x20; Afirman: «Tres rutas + tres réplicas = microservicios con alta

&#x20; disponibilidad.»



&#x20; a) Separen las dos ideas que mezclaron (rutas vs réplicas). ¿Qué problema resuelve cada una y cuál \*no\* resuelve?



Las rutas y las réplicas cumplen funciones diferentes.

\- Tres rutas: permiten organizar las funcionalidades de una aplicación. Por ejemplo, /usuarios/ administra usuarios, /pedidos/ administra pedidos y /recomendar/ realiza recomendaciones. Sin embargo, siguen perteneciendo al mismo proyecto Django.

\- Tres réplicas: permiten ejecutar varias instancias de una misma aplicación para distribuir solicitudes y mejorar la disponibilidad ante ciertos fallos. No separan las responsabilidades internas del sistema.

Por lo tanto, tener tres rutas no significa tener tres microservicios y ejecutar tres réplicas tampoco convierte una aplicación en una arquitectura distribuida de microservicios.



&#x20; b) Si una de las tres réplicas se cae a mitad de un `POST /pedidos', ¿el sistema dejó de ser monolito? ¿Por qué sí o por qué no?

No. El sistema sigue siendo monolítico porque las tres réplicas ejecutan el mismo proyecto Django y contienen las mismas funcionalidades.



Lo único que ocurrió fue que una instancia dejó de funcionar. Las otras podrían continuar atendiendo solicitudes si el balanceador de carga detecta el fallo y las distribuye correctamente.





&#x20; c) Rediseñen \*solo con palabras\* el `compose' para que sí ilustre microservicios (nombres de servicios y responsabilidades; no hace falta YAML perfecto). ¿Cuántas \*imágenes distintas\* mínimo y por qué esa cantidad?



Podríamos organizar el sistema de la siguiente manera:

Contenedor	Responsabilidad

Gateway	     Recibir las solicitudes del cliente y dirigirlas al    		servicio correspondiente.

Pedidos	     Registrar pedidos y administrar su información.

Usuarios	Administrar cuentas y autenticación.

Recomendar	Procesar los datos y generar recomendaciones.



Necesitaríamos como mínimo cuatro imágenes de aplicación diferentes si queremos representar los cuatro servicios con imágenes independientes.





3 — El gateway que «hace de más» (10 puntos)

════════════════════════════════════════════



&#x20; Les proponen este diseño «para no complicar»:



&#x20;       Un solo contenedor nginx+Python que: valida el JWT, elige

&#x20;       el medio con el `.joblib', guarda el pedido en SQLite,

&#x20;       manda el correo y devuelve el HTML.



&#x20; Lo llaman «API Gateway».



&#x20; a) ¿Es un gateway? Si no, ¿qué es? Usen la analogía del recepcionista (o otra) y digan qué oficios mezclaron.





Está mezclando diferentes responsabilidades:

\- Validación de autenticación mediante JWT.

\- Lógica de negocio para seleccionar el medio de transporte.

\- Persistencia de pedidos mediante SQLite.

\- Envío de correos electrónicos.

\- Generación y entrega de HTML.

Podemos compararlo con un recepcionista de una empresa. Su trabajo debería ser recibir a las personas, verificar a dónde necesitan ir y dirigirlas al departamento correspondiente.



&#x20; b) Mencionen \*tres\* consecuencias malas de ese diseño cuando el modelo pesado se reentrena cada semana y el correo empieza a fallar.



Acoplamiento: si se actualiza el modelo .joblib, habría que modificar o volver a desplegar un contenedor que también contiene otras responsabilidades.



Fallos en cadena: si el envío de correos comienza a fallar o tarda demasiado, puede afectar las solicitudes del gateway y provocar que los clientes experimenten lentitud.



Escalabilidad y mantenimiento complicados: si el modelo necesita más recursos de memoria o procesamiento, tendríamos que escalar todo el contenedor, incluyendo las funciones que no necesitan esos recursos.





&#x20; c) Partan ese contenedor en piezas. Para cada pieza digan: ¿queda en el borde (gateway) o detrás? No inventen diez servicios: el mínimo que separe borde, logística e (si hace falta) aviso.



Componente	Responsabilidad	

API Gateway	Recibir solicitudes, validar JWT y dirigir el 			tráfico.	

Pedidos	        Guardar pedidos y solicitar recomendaciones 			cuando sean necesarias.	

Recomendar	Cargar el modelo .joblib y seleccionar el medio 		de transporte.	





4 — `localhost', la trampa favorita (10 puntos)

═══════════════════════════════════════════════



&#x20; Pedidos corre en un contenedor. Recomendar en otro, misma Compose.

&#x20; Alguien «arregla» la conexión así:



&#x20; ┌────

&#x20; │ RECOMENDAR\_URL=http://127.0.0.1:8002

&#x20; └────



&#x20; En su laptop, \*sin\* Docker, ese `curl' a `127.0.0.1:8002' sí

&#x20; funcionaba.



&#x20; a) Expliquen por qué en Compose ese arreglo suele fallar \*aunque\*Recomendar esté sano. ¿A qué proceso apunta `127.0.0.1' desde dentro de Pedidos?

Porque 127.0.0.1 o localhost siempre hace referencia a la propia máquina o entorno de red donde se ejecuta el proceso.



En este caso, Pedidos está dentro de un contenedor y Recomendar está dentro de otro.



Por lo tanto, cuando Pedidos intenta conectarse a:



http://127.0.0.1:8002



está buscando el puerto 8002 dentro de su propio contenedor, no dentro del contenedor de Recomendar.



Esto explica por qué puede funcionar en una laptop cuando ambos procesos se ejecutan localmente, pero fallar cuando se separan en contenedores.





&#x20; b) ¿Por qué `http://recomendar:8002' sí tiene chance de funcionar?¿Quién «inventa» el nombre `recomendar'?

Docker Compose proporciona una red interna donde los servicios pueden comunicarse utilizando sus nombres como direcciones de red.



Por ejemplo:



http://recomendar:8002



En este caso, recomendar es el nombre del servicio definido en el archivo docker-compose.yml.



Docker utiliza su mecanismo interno de resolución de nombres para localizar el contenedor correspondiente.



&#x20; c) Ahora Recomendar se muda a la laptop de otro alumno

&#x20; (`192.168.0.57'). Escriban la URL que pondrían \*y\* dos cosas quetienen que ser verdad en la WiFi para que no sea teatro (puertos, firewall, etc.). Si solo cambian la URL y nada más, ¿qué puede seguir fallando?}

Si Recomendar se encuentra en la dirección IP 192.168.0.57 y utiliza el puerto 8002, la URL sería:



http://192.168.0.57:8002



Sin embargo, para que funcione deben cumplirse algunas condiciones:

1\. Recomendar debe escuchar en una interfaz accesible desde la red, por ejemplo 0.0.0.0, y no únicamente en 127.0.0.1.

2\. El firewall de la laptop de Carla debe permitir las conexiones entrantes al puerto 8002.

3\. Ambos equipos deben poder comunicarse mediante la WiFi y no tener aislamiento entre clientes.





5 — Fallo parcial con números (10 puntos)

═════════════════════════════════════════



&#x20; Escenario medido en laboratorio (inventado pero coherente):



&#x20; • 1000 `POST /pedidos' por hora en promedio.

&#x20; • Recomendar tarda 200 ms cuando está bien.

&#x20; • El 5 % del tiempo Recomendar no responde (timeout 3 s).

&#x20; • Pedidos, si hay timeout, usa plan B (moto) y responde 200 en 50 ms.

&#x20; • El gateway añade 5 ms.



&#x20; a) En la hora «normal» (Recomendar bien), ¿el cliente espera \~200 ms o \~3 s? ¿Quién pone el tiempo dominante?

En condiciones normales, el cliente espera aproximadamente 205 ms.



Esto se debe a que Recomendar tarda 200 ms en procesar la solicitud y el gateway agrega otros 5 ms.



El tiempo dominante es el procesamiento del servicio Recomendar, porque representa la mayor parte del tiempo de respuesta.



&#x20; b) En el 5 % malo, con plan B: ¿el cliente ve error o pedido creado? ¿Qué «mentira útil» están aceptando (medio quizá no óptimo)?

Si Recomendar no responde, Pedidos utiliza el plan B, que selecciona el medio de transporte alternativo, en este caso la moto.



El cliente recibe una respuesta HTTP 200 y el pedido puede crearse correctamente, siempre que Pedidos haya guardado el pedido de manera exitosa.





&#x20; c) Un compañero dice: «Mejor que Pedidos \*reintente\* 10 veces hasta que Recomendar vuelva; así nunca usamos plan B.» ¿Qué le pasa a la cola de peticiones y al gateway si Recomendar está caído 10 minutos? ¿Plan B siempre es peor que reintentar? 

Reintentar diez veces puede empeorar la situación si Recomendar está caído durante diez minutos.



Cada solicitud que llega a Pedidos podría generar diez solicitudes adicionales hacia Recomendar. Esto incrementaría la carga y provocaría una acumulación de peticiones pendientes.



Las consecuencias serían:

\- Aumento de los tiempos de respuesta.

\- Saturación de conexiones y recursos.

\- Acumulación de solicitudes en espera.

\- Mayor carga sobre el gateway.

\- Posibilidad de que el fallo de Recomendar termine afectando también a Pedidos.

El plan B no siempre es peor que reintentar. Depende de la importancia de obtener una recomendación exacta y de si existe una alternativa válida.





6 — Apagan el «edificio equivocado» (10 puntos)

═══════════════════════════════════════════════



&#x20; Tres contenedores: gateway, pedidos, recomendar. Hacen tres

&#x20; experimentos \*por separado\*:



&#x20; 1. `docker compose stop gateway'

&#x20; 2. `docker compose stop pedidos'

&#x20; 3. `docker compose stop recomendar'



&#x20; Para \*cada\* experimento digan qué ve el navegador en `http://IP:8080/'

&#x20; (página / crear pedido) y qué sigue vivo por dentro. No basta «no

&#x20; jala»: digan \*qué\* no jala y qué sí podría seguir respondiendo si

&#x20; alguien hablara por dentro de la red.



&#x20; Luego: ¿en cuál de los tres el sistema «parece» más muerto hacia afuera aunque más piezas sigan arriba? ¿Qué les enseña eso del borde?

Experimento 1: docker compose stop gateway



Si apagamos el gateway, el navegador no podrá acceder a la aplicación mediante http://IP:8080/.



Por lo tanto, no podrá visualizar la página ni enviar solicitudes para crear pedidos.





Experimento 2: docker compose stop pedidos



En este caso, el gateway continúa funcionando y el navegador podría seguir mostrando la página principal.



Sin embargo, cuando el usuario intente crear un pedido, la solicitud fallará porque el servicio responsable de registrar los pedidos está apagado.





El gateway y Pedidos siguen funcionando.



El navegador podría seguir mostrando la página y creando pedidos, siempre que Pedidos tenga implementado un plan B para cuando Recomendar no esté disponible.



Si no existe un mecanismo alternativo, la creación del pedido podría fallar o quedar incompleta.





7 — WiFi del salón, conflicto de roles (10 puntos)

══════════════════════════════════════════════════



&#x20; Cuatro alumnos:



&#x20; • Ana: gateway + HTML

&#x20; • Beto: pedidos

&#x20; • Carla: recomendar

&#x20; • Diana: «yo también levanté un gateway en mi laptop por si Ana falla»



&#x20; Todos en la misma WiFi. El cliente (otro equipo) configura a veces la

&#x20; IP de Ana y a veces la de Diana.



&#x20; a) ¿Qué problema de \*diseño\* introdujo Diana aunque «todo responda200»? (Piensen en una sola puerta vs dos puertas.)

Diana está creando una segunda puerta de entrada al sistema, cuando el diseño originalmente contempla que Ana sea la responsable del gateway.



Esto provoca que existan dos puntos de entrada diferentes y que los clientes puedan acceder por cualquiera de ellos.



Aunque ambos respondan HTTP 200, pueden existir diferencias en las configuraciones, autenticación, rutas o versiones del sistema.



&#x20; b) Beto configuró `RECOMENDAR\_URL=http://localhost:8002' porque en su máquina desarrolló Pedidos y Recomendar juntos. En el salón Recomendarestá en la laptop de Carla. ¿Qué falla y cómo lo corrigen \*sin\* juntar otra vez los dos servicios en la laptop de Beto?

El problema es que Beto está utilizando localhost, que apunta a su propia laptop, mientras que Recomendar está ejecutándose en la laptop de Carla.



Por eso Pedidos no encuentra el servicio.



La solución es cambiar la configuración a la dirección IP de Carla: RECOMENDAR\_URL=http://IP\_DE\_CARLA:8002



&#x20; c) La WiFi del campus aísla clientes («AP isolation»). `ping' entre alumnos falla. ¿Pueden hacer la práctica tal cual? Si no, propongan\*un\* plan B de laboratorio que preserve la lección «procesosseparados» (aunque no sea WiFi del salón).



No podríamos realizar la práctica tal como está planteada porque el aislamiento de clientes impide que los equipos se comuniquen directamente entre sí, aunque estén conectados a la misma WiFi.



Un plan alternativo sería utilizar una sola computadora con Docker Compose y levantar los servicios Gateway, Pedidos y Recomendar en contenedores independientes.



Cada contenedor tendría su propio proceso y se comunicaría con los demás mediante la red interna de Docker.





8 — El front que conoce demasiado (10 puntos)

═════════════════════════════════════════════



&#x20; El HTML hace esto al enviar el formulario:



&#x20; ┌────

&#x20; │ await fetch("http://192.168.1.20:8002/sugerir", { ... }); // Recomendar

&#x20; │ await fetch("http://192.168.1.30:8001/pedidos", { ... }); // Pedidos

&#x20; └────



&#x20; El autor dice: «Más rápido: me salto el gateway.»



&#x20; a) Listen \*tres\* problemas (seguridad, cambio de IP, orden de

&#x20; llamadas, consistencia del folio, CORS, etc.).

Seguridad: el navegador conoce las direcciones internas de los servicios y podría exponer información de infraestructura. Además, habría que gestionar correctamente la autenticación y autorización en cada servicio.



Cambio de direcciones: si cambia la IP de Recomendar o Pedidos, tendríamos que modificar el código del frontend y volver a desplegarlo.



Consistencia y orden de llamadas: el navegador tendría que coordinar las respuestas de ambos servicios. Si Recomendar funciona, pero Pedidos falla, podríamos terminar con una recomendación calculada sin que exista un pedido registrado.



&#x20; b) Rediseñen la secuencia correcta con gateway: \*una\* llamada desde el navegador. ¿Quién habla con Recomendar y por qué no el navegador?

* Frontend:

Envía datos del carrito y modelo seleccionado



* API Gateway:

Valida y dirige la solicitud



* Pedidos



Solicita recomendación y registra el pedido



* Recomendar



Selecciona el medio mediante el modelo .joblib



* Pedidos → Gateway → Frontend



Regresa el folio y el resultado al cliente



* API Gateway



Valida y dirige la solicitud





* Pedidos



Solicita recomendación y registra el pedido



* Recomendar



Selecciona el medio mediante el modelo .joblib



* Pedidos → Gateway → Frontend



Regresa el folio y el resultado al cliente





&#x20; c) El selector de modelo (`arbol=|=bosque=|=red') va en el JSON. Si el front llama directo a Recomendar \*y\* a Pedidos, ¿quién debería crear el folio para no duplicar lógica? ¿Qué invariante rompen si los dos «crean» algo?

El folio debe ser creado por el servicio Pedidos, porque es el responsable de registrar y administrar los pedidos.



Recomendar solamente debe recibir los datos necesarios, procesarlos con el modelo seleccionado y devolver el medio de transporte recomendado.





9 — El LLM vendedor (10 puntos)

═══════════════════════════════



&#x20; Producto: tienda + envíos.



&#x20; • Modelo `.joblib': medio de transporte.

&#x20; • LLM: texto para convencer al cliente en la ficha del producto.



&#x20; Un arquitecto propone \*un solo\* microservicio `cerebro' que: recibe el

&#x20; carrito, elige el medio con el árbol \*y\* genera el pitch de ventas con

&#x20; el LLM, todo en la misma petición `/inteligente'.



&#x20; a) Critiquen el nombre y el corte. ¿Qué dos oficios distintos

&#x20; mezclaron? ¿Qué falla cuando el LLM tarda 8 s y el despacho necesita responder en < 500 ms?

El problema es que se están mezclando dos responsabilidades diferentes dentro de un mismo servicio:

1\. Recomendación logística: utiliza el modelo .joblib para seleccionar el medio de transporte más conveniente según los datos del pedido.

2\. Generación de contenido comercial: utiliza un LLM para generar textos persuasivos que ayuden a vender productos.



&#x20; b) Propongan dos endpoints (o dos servicios) y digan cuál usa el\*front de tienda\* y cuál el \*flujo de pedido/envío\*.



Servicio	Endpoint					Responsabilidad

Recomendar	/recomendar/transporte			Seleccionar el medio de transporte utilizando el modelo .joblib.

Ventas LLM	/ventas/generar-descripcion			Generar textos comerciales para los productos utilizando el LLM.



El frontend de la tienda utilizaría el servicio de Ventas LLM para mostrar descripciones atractivas de los productos.





&#x20; c) El LLM vive en un server con GPU en otra red. El front de tienda¿apunta a la GPU o al gateway? Si mañana cambian de proveedor LLM(otro host), ¿qué archivo/config quieren tocar \*una sola vez\*?

El frontend debe comunicarse con el API Gateway y no directamente con el servidor GPU.



El gateway será responsable de dirigir las solicitudes al servicio de Ventas LLM, que se encargará de comunicarse con el servidor donde se encuentra el modelo.



Si mañana cambiamos de proveedor LLM o de servidor GPU, solamente deberíamos modificar la configuración de conexión del servicio de Ventas LLM, o su configuración centralizada de infraestructura.





10 — El inversionista y la semana imposible (10 puntos)

═══════════════════════════════════════════════════════



&#x20; Hoy:



&#x20; • Panel interno: monolito Django (funciona, poco tráfico).

&#x20; • App clientes: gateway + pedidos + recomendar.

&#x20; • Idea: LLM de ventas (aún no).

&#x20; • Equipo: 5 personas.

&#x20; • Inversionista: «Todo a microservicios en 7 días, incluido el panel,

&#x20;   o no hay dinero.»



&#x20; a) Escriban la respuesta al inversionista (máx. 8 líneas) con postura\*y\* riesgo concreto si obedecen a ciegas.



Consideramos que migrar todo el sistema a microservicios en solamente siete días representa un riesgo innecesario.

Actualmente, el panel Django funciona correctamente y tiene poco tráfico, por lo que dividirlo no representa una prioridad.

Preferimos invertir el tiempo en mejorar la seguridad, disponibilidad y comunicación entre los servicios que ya tenemos.

Una migración apresurada puede generar errores de integración, pérdida de información y dificultades de mantenimiento.

Proponemos realizar una migración gradual, separando únicamente los componentes que realmente lo necesiten.

De esta manera podemos mantener la estabilidad del sistema y reducir los riesgos para el negocio.



&#x20; b) Ordenen \*estas cuatro\* iniciativas de más a menos urgente para \*esta\* semana y justifiquen el orden (no el catálogo soñado):



&#x20; 1. Partir el panel Django en 6 microservicios.

&#x20; 2. Sacar el reentrenamiento del `.joblib' a un pipeline que no tumbe

&#x20;    Pedidos.

&#x20; 3. Meter auth + rate limit en el gateway público.

&#x20; 4. Subir el LLM de ventas a producción sin timeouts ni plan B.



1\.

Iniciativa 3: Auth + rate limit en el gateway público



Es la prioridad porque el gateway es la puerta de entrada de la aplicación. Necesitamos proteger los servicios contra accesos no autorizados y exceso de solicitudes. Si no protegemos este punto, podemos comprometer todo el sistema.



2\.

Iniciativa 2: Pipeline de reentrenamiento del .joblib



Es importante porque el reentrenamiento del modelo no debería detener el servicio Pedidos. Separar este proceso permitirá actualizar el modelo sin interrumpir las operaciones de los clientes.



3\.

Iniciativa 1: Dividir el panel Django en seis microservicios



No es una prioridad porque actualmente el panel funciona correctamente y tiene poco tráfico. Dividirlo sin una necesidad comprobada aumentaría la complejidad y los costos de mantenimiento.



4\.

Iniciativa 4: Subir el LLM de ventas a producción



Es la última prioridad porque todavía no existe una implementación estable. Antes de publicarlo necesitamos establecer límites de tiempo, controlar errores y tener un plan alternativo para evitar que afecte la experiencia del cliente.



&#x20; c) Inventen \*una\* métrica que les diga «ya toca partir X del monolito» (no «porque está de moda»). Tiene que ser observable (tiempo, errores, despliegues, equipo…).

Una métrica que utilizaría sería el tiempo de respuesta del componente y su impacto en el resto del sistema.



Por ejemplo:



Si el módulo de recomendaciones provoca que el 95 % de las solicitudes de pedidos tarde más de 500 ms durante varias semanas, y además sus necesidades de procesamiento son mucho mayores que las del resto de la aplicación, sería una señal para considerar separarlo.



También observaría si necesita desplegarse con mucha más frecuencia que los demás módulos.



De esta manera, la decisión de dividirlo estaría basada en datos observables y problemas reales de rendimiento, mantenimiento o despliegue, no solamente en adoptar una arquitectura porque está de moda.



&#x20; d) Cierren con una frase propia (no copien el apunte) que capture:¿microservicios son el objetivo o la herramienta?

Los microservicios no son el objetivo de un sistema, sino una herramienta para resolver problemas de organización, escalabilidad y mantenimiento. Una buena arquitectura no es la que tiene más servicios, sino la que resuelve las necesidades del proyecto con la menor complejidad posible.



