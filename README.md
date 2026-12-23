# Glosario de Programación

> Base unificada y depurada para las cátedras **Algoritmos y Programación** (PSeInt y C++) y **Programación II** (Desarrollo Full-Stack MERN) — Ingeniería en Informática, UCSE DASS (2027).

## Índice

- [A](#a)
- [B](#b)
- [C](#c)
- [D](#d)
- [E](#e)
- [F](#f)
- [G](#g)
- [H](#h)
- [I](#i)
- [J](#j)
- [K](#k)
- [L](#l)
- [M](#m)
- [N](#n)
- [O](#o)
- [P](#p)
- [Q](#q)
- [R](#r)
- [S](#s)
- [T](#t)
- [U](#u)
- [V](#v)
- [W](#w)
- [X](#x)
- [Y](#y)
- [Z](#z)

## A

### ABM (Alta, Baja, Modificación)
Conjunto clásico de operaciones de gestión sobre una colección de registros en memoria o archivo: Alta (agregar con clave única), Baja (lógica o física) y Modificación (actualizar campos existentes).

### Accesibilidad Web (a11y)
Práctica de diseñar y programar sitios web utilizables por todas las personas, incluyendo quienes emplean lectores de pantalla, navegación por teclado o requieren alto contraste.

### Acumulador
Variable que va sumando o combinando valores parciales a lo largo de un ciclo (por ejemplo, `suma += nota`), inicializada habitualmente en el elemento neutro (`0` para sumas, `1` para productos).

### ADR (Architecture Decision Record)
Documento breve que registra una decisión técnica importante del proyecto junto con su contexto, alternativas evaluadas y consecuencias (usado en la bitácora del Proyecto Integrador).

### Algoritmo
Conjunto de pasos bien definidos que permiten solucionar un problema o realizar una tarea específica. Los algoritmos pueden implementarse en cualquier lenguaje de programación.

### Análisis de Complejidad
Evaluación de la eficiencia de un algoritmo en términos de tiempo de ejecución y espacio en memoria en función del tamaño de la entrada. Se suele expresar en notación Big O.

### API (Application Programming Interface)
Conjunto de definiciones y protocolos que permiten la interacción entre diferentes sistemas de software. Una API permite que una aplicación acceda a las funcionalidades o datos de otra.

### API Key
Clave de autenticación utilizada para acceder a una API. Es una forma segura de controlar el acceso a los recursos y gestionar las credenciales.

### API RESTful
Estilo de arquitectura que se utiliza para construir APIs, basado en las operaciones HTTP (GET, POST, PUT, DELETE, entre otras). Se usa para interactuar con recursos representados en un servidor.

### Argumento
Valor que se pasa a una función cuando es llamada. Este valor es procesado por la función para realizar una tarea específica.

### ARIA
Conjunto de atributos HTML (*Accessible Rich Internet Applications*) que aportan roles, estados y etiquetas a tecnologías de asistencia cuando la semántica nativa no alcanza.

### Arquitectura Von Neumann
Modelo de computadora clásica compuesto por CPU (unidad de control y ALU), memoria principal compartida para datos e instrucciones, y dispositivos de entrada/salida.

### Array (Arreglo)
Estructura de datos que almacena múltiples valores en una secuencia indexada. Los arrays permiten el acceso rápido a cualquier elemento usando su índice (que habitualmente se corresponde con el 0).

### Array decay
Comportamiento de C/C++ por el cual un arreglo estático pierde su información de tamaño al pasarse a una función y se degrada a un puntero a su primer elemento, por lo que conviene pasar el tamaño lógico aparte.

### Arreglo de registros (AoS)
Estructura *Array of Structs* donde cada posición de un vector almacena un registro (`struct`) completo con todos sus campos, permitiendo modelar listas de entidades (alumnos, productos, turnos).

### Asignación destructiva
Operación en la que guardar un nuevo valor en una variable reemplaza y elimina definitivamente el valor que contenía antes.

### Asíncrono
Modelo de ejecución que permite iniciar operaciones lentas (peticiones HTTP, acceso a base de datos o archivos) sin bloquear el hilo principal mientras se espera la respuesta.

### Async / Await
Sintaxis moderna de JavaScript construida sobre Promesas que permite escribir código asíncrono con apariencia secuencial y manejar errores mediante `try / catch`.

### Atributo
Propiedad o característica de un objeto en programación orientada a objetos. Un atributo representa el estado de un objeto.

### Autenticación
Proceso de verificar la identidad de un usuario o servicio (quién dice ser), habitualmente mediante credenciales (correo y contraseña) o un token firmado como JWT.

### Autorización
Proceso posterior a la autenticación que determina qué recursos o acciones tiene permitido ejecutar un usuario según sus roles o permisos.

## B

### BaaS (Backend as a Service)
Plataforma que proporciona a los desarrolladores todas las herramientas y servicios necesarios para conectar aplicaciones al backend sin necesidad de gestionar la infraestructura.

### Backend
Parte del desarrollo de software que se enfoca en la lógica del servidor, la gestión de bases de datos, y la manipulación de datos detrás de una aplicación. No es accesible directamente por el usuario final.

### Baja lógica y baja física
Formas de eliminar un registro en un sistema ABM. La baja lógica solo lo marca como inactivo (por ejemplo, `activo = false`); la baja física lo quita de la colección desplazando los elementos restantes (*Shift Left*).

### Balanceo de carga
Técnica que distribuye el tráfico de red entre múltiples servidores mediante un balanceador (load balancer) para mejorar el rendimiento, evitar sobrecargas y garantizar alta disponibilidad.

### Bandera (Flag)
Variable booleana que actúa como señal para recordar si ocurrió un evento o condición durante la ejecución (por ejemplo, `encontrado = true`) y controlar el flujo posterior.

### Base de datos
Sistema estructurado para almacenar, organizar y gestionar grandes cantidades de datos. Pueden ser relacionales (SQL) o no relacionales (NoSQL).

### Bcrypt
Algoritmo y librería especializada para almacenar contraseñas de forma segura mediante hashing lento y sal (*salt*) aleatoria, protegiendo contra ataques de fuerza bruta.

### Biblioteca o Librería (Library)
Colección de funciones, clases o utilidades predefinidas que pueden reutilizarse en distintos proyectos para evitar duplicar código y acelerar el desarrollo.

### Big O
Notación que describe la complejidad temporal o espacial de un algoritmo en el peor de los casos. Mide cómo el rendimiento de un algoritmo escala con el tamaño de la entrada.

### Binario
Sistema numérico en base 2, que solo utiliza los dígitos 0 y 1. Es el lenguaje fundamental de los equipos informáticos.

### Bit
Unidad mínima de información en computación que puede tener solo dos valores: 0 o 1.

### Booleano
Tipo de dato que solo puede tener dos valores posibles: verdadero (True) o falso (False). Utilizado comúnmente en expresiones condicionales.

### Box Model (Modelo de caja)
Modelo de CSS según el cual todo elemento HTML es una caja rectangular compuesta por contenido, `padding`, `border` y `margin`.

### BSON
Formato binario (*Binary JSON*) que utiliza MongoDB internamente para almacenar y transferir documentos con soporte para tipos adicionales como fechas y `ObjectId`.

### Bucles (Loops)
Estructura de control que permite repetir una secuencia de instrucciones hasta que se cumpla una condición específica. Los tipos más comunes son for, while y do while.

### Buffer
Espacio temporal en memoria que almacena datos mientras son transferidos entre diferentes partes de un programa o hardware. Los buffers se usan comúnmente para mejorar la eficiencia de entrada/salida.

### Bug
Error o fallo en el código que provoca que un programa no funcione correctamente. La depuración (debugging) es el proceso de encontrar y corregir estos errores.

### Bundler (Empaquetador)
Herramienta que procesa, resuelve dependencias y empaqueta módulos JS, CSS y recursos estáticos en archivos optimizados para el navegador (por ejemplo, Vite).

### Búsqueda binaria
Algoritmo eficiente (*O(log n)*) que encuentra un elemento en un arreglo **previamente ordenado**, descartando la mitad del rango de búsqueda en cada comparación.

### Búsqueda lineal (secuencial)
Algoritmo que recorre una colección elemento por elemento desde el inicio hasta hallar el valor buscado o llegar al final (*O(n)*). No requiere que los datos estén ordenados.

## C

### Cache
Almacenamiento temporal de datos que son accedidos con frecuencia para mejorar el rendimiento y reducir la latencia en las solicitudes repetidas.

### Callback
Función que se pasa como argumento a otra función y que es ejecutada después de que la función principal termina su tarea. Común en programación asíncrona.

### camelCase y PascalCase
Convenciones de nomenclatura para identificadores sin espacios: `camelCase` inicia en minúscula (variables y funciones) y `PascalCase` inicia cada palabra en mayúscula (por ejemplo, SubProcesos en PSeInt).

### Capacidad (Tamaño físico)
Cantidad máxima fija de elementos que puede almacenar un arreglo estático en memoria, definida al declararlo (por ejemplo, `const int CAPACIDAD = 100;`).

### Carga (Load)
Se refiere a la cantidad de trabajo que un sistema, servidor o programa está procesando en un momento dado. El manejo de carga es crucial para evitar la saturación de recursos.

### Cascada (CSS)
Algoritmo de CSS que decide qué declaración se aplica cuando varias reglas coinciden con un mismo elemento, considerando origen, importancia, especificidad y orden de aparición.

### Casting (Conversión de tipos)
Conversión explícita o implícita de un dato de un tipo a otro (por ejemplo, `static_cast<double>(a) / b` en C++ para evitar la división entera).

### Centinela
Valor especial acordado (como `-1`, `0` o `"FIN"`) que indica el final de la carga de datos en un ciclo de cantidad desconocida de iteraciones.

### Clase (Class)
Plantilla o definición para crear objetos en programación orientada a objetos. Una clase define los atributos y comportamientos que los objetos creados a partir de ella tendrán.

### Clave única (Key)
Campo de un registro (como DNI, legajo o código) que identifica de forma irrepetible a cada elemento para evitar duplicados en altas y permitir búsquedas precisas.

### CLI (Command-line interface)
Interfaz basada en texto que permite a los usuarios interactuar con el sistema operativo o el software mediante la introducción de comandos.

### Closure (Clausura)
Función que "recuerda" el ámbito en el que fue creada, incluso si se ejecuta fuera de ese ámbito. Común en lenguajes como JavaScript.

### Código fuente (Source code)
Conjunto de instrucciones y declaraciones escritas en un lenguaje de programación, que luego son compiladas o interpretadas para ser ejecutadas por una máquina.

### Código limpio (Clean Code)
Código que es fácil de leer, comprender, y mantener. Se caracteriza por una estructura clara, nombres descriptivos, y la ausencia de redundancias o complejidad innecesaria.

### Cola (Queue)
Estructura de datos que opera según el principio FIFO (First In, First Out), donde el primer elemento añadido es el primero en ser procesado.

### Colección (NoSQL)
Agrupación lógica de documentos dentro de una base de datos orientada a documentos como MongoDB (conceptualmente análoga a una tabla en SQL, pero con esquema flexible).

### Commit
Acción en un sistema de control de versiones como Git que guarda un estado específico del código en el historial del proyecto.

### Compilación (Build)
Proceso de transformar código fuente en un archivo ejecutable o artefacto listo para ejecutarse. En lenguajes compilados como C++, el compilador genera código máquina; en proyectos web modernos suele referirse al empaquetado para producción (build).

### Compilador
Programa que convierte el código fuente escrito en un lenguaje de alto nivel a un lenguaje de máquina ejecutable.

### Compilador Just-in-Time (JIT)
Compilador que traduce el código en tiempo de ejecución en lugar de hacerlo antes de que comience la ejecución del programa, optimizando su rendimiento.

### Componente
Unidad reutilizable e independiente de interfaz de usuario que encapsula estructura (JSX), lógica y estado (por ejemplo, en React).

### Comportamiento indefinido (UB)
Situación en C/C++ en la que el estándar no garantiza qué ocurrirá al ejecutar una instrucción inválida (acceder fuera de rango, usar variables sin inicializar o desbordar un entero con signo).

### Computación en la nube (Cloud Computing)
Modelo de computación que permite acceder a recursos informáticos (servidores, almacenamiento, bases de datos, etc.) a través de internet, en lugar de gestionarlos localmente.

### Concurrency (Concurrencia)
Capacidad de un sistema o programa para ejecutar múltiples tareas de forma simultánea, a menudo mejorando el rendimiento en sistemas multi-núcleo.

### Condicional
Estructura de control que permite tomar decisiones en el flujo de un programa según una condición booleana (True o False). Los condicionales comunes incluyen if, else if, else, y switch case.

### Conflicto de merge
Situación en Git donde dos ramas modificaron las mismas líneas de un archivo y el desarrollador debe elegir o combinar manualmente la versión correcta antes de confirmar.

### Constante
Identificador cuyo valor no puede modificarse después de su inicialización (por ejemplo, `const` en C++ y JavaScript). Ayuda a evitar cambios accidentales y hace más legible el código.

### Constructor
Método especial que se invoca automáticamente cuando se crea una instancia de una clase. En la mayoría de los lenguajes orientados a objetos, se usa para inicializar objetos.

### Contador
Variable entera que se incrementa o decrementa en un paso fijo (normalmente `+1`) cada vez que ocurre un suceso o se repite una iteración.

### Contenedor (Container)
Unidad de software que empaqueta el código y todas sus dependencias para que una aplicación pueda ejecutarse de manera confiable en cualquier entorno, ya sea en local o en producción.

### Context API
Mecanismo nativo de React (`createContext` / `useContext`) para compartir datos globales (usuario, tema, carrito) entre componentes sin pasar props manualmente por cada nivel.

### Contexto
Entorno en el que se ejecuta un bloque de código, que define qué variables y funciones están disponibles en ese momento.

### Control de versiones (Version Control)
Sistema que permite gestionar los cambios en el código fuente a lo largo del tiempo, facilitando la colaboración entre desarrolladores y el mantenimiento de un historial de versiones, como Git o Subversion.

### Conventional Commits
Convención estandarizada para escribir mensajes de commit con prefijos semánticos (`feat:`, `fix:`, `docs:`, `chore:`, `refactor:`) que facilita leer el historial y automatizar versiones.

### CORS (Cross-Origin Resource Sharing)
Mecanismo de seguridad que permite a un servidor especificar quién puede acceder a sus recursos desde un dominio diferente, utilizado para prevenir problemas de seguridad en aplicaciones web.

### CRUD (Create, Read, Update, Delete)
Acrónimo que describe las cuatro operaciones básicas sobre datos persistentes: Crear, Leer, Actualizar y Eliminar. En sistemas en memoria de AyP suele denominarse ABM (Alta, Baja y Modificación).

### CSS (Cascading Style Sheets)
Lenguaje utilizado para definir la apariencia y el diseño de las páginas web. Permite separar el contenido HTML de los estilos visuales, como colores, fuentes y diseño de las páginas.

### CSS Grid
Sistema bidimensional de maquetación en CSS que permite definir filas y columnas simultáneamente usando unidades como `fr`, `minmax()` y áreas nombradas.

### Custom Hook
Función en React cuyo nombre empieza con `use` y permite encapsular y reutilizar lógica con estado o efectos secundarios entre múltiples componentes.

### Custom Properties (Variables CSS)
Variables nativas de CSS definidas con el prefijo `--` (por ejemplo, `--color-primario`) y leídas con `var()`, ideales para temas y sistemas de diseño.

## D

### Delegación de eventos
Patrón del DOM que consiste en escuchar eventos en un elemento contenedor padre aprovechando el burbujeo (*bubbling*), en lugar de registrar un listener en cada elemento hijo.

### Dependencia (Dependency)
Componente o módulo externo que una aplicación necesita para funcionar. Por ejemplo, bibliotecas o paquetes que agregan funcionalidades específicas a un proyecto.

### Deploy (Despliegue)
Proceso de publicar una aplicación en un servidor o plataforma cloud (por ejemplo, Vercel para frontend y Render/Railway para backend) para que quede accesible en producción.

### Depuración (Debugging)
Proceso de identificar, rastrear y corregir errores o fallos en un programa para asegurarse de que funcione correctamente.

### Desarrollo ágil (Agile)
Metodología de desarrollo de software que se enfoca en la entrega rápida y continua de pequeñas mejoras a lo largo del tiempo. Se basa en la colaboración y la adaptación rápida a los cambios.

### Desbordamiento de pila (Stack Overflow)
Error en tiempo de ejecución que ocurre cuando se agota la memoria de la pila de llamadas (Stack), habitualmente por recursión infinita o variables locales excesivamente grandes.

### Deserialización
Proceso de convertir un formato de datos serializado (como JSON o XML) en un objeto nativo del lenguaje de programación que lo pueda manipular.

### DevOps
Práctica que combina el desarrollo de software (Dev) y las operaciones de TI (Ops) para mejorar la colaboración entre equipos y automatizar el ciclo de vida de la entrega de software.

### Diagramas de flujo
Representación gráfica de un proceso o algoritmo que muestra las decisiones, entradas, salidas y flujo de control mediante símbolos y flechas.

### Diseño descendente (Top-Down)
Estrategia de resolución que divide un problema grande y complejo en subproblemas más pequeños e independientes hasta que cada uno sea simple de implementar.

### Documento (NoSQL)
Registro individual dentro de una colección de MongoDB, almacenado en formato BSON (similar a un objeto JSON con pares clave-valor y estructuras anidadas).

### DOM (Document Object Model)
Modelo de programación que representa la estructura de una página web como un árbol de nodos, lo que permite a los lenguajes de programación manipular dinámicamente el contenido y estilo de una página web.

## E

### ECMAScript (ES6+)
Estándar oficial en el que se basa JavaScript. Desde ES6 (2015) incorporó `let`/`const`, arrow functions, clases, promesas, desestructuración y módulos ES.

### Eficiencia
Medida que representa cómo un algoritmo o programa utiliza los recursos disponibles, como su tiempo de ejecución y espacio en memoria, para resolver un problema o ejecutar una tarea.

### Elemento
Unidad individual dentro de una estructura de datos como un array o una lista. Por ejemplo, en el array [1, 2, 3], los elementos son 1, 2 y 3.

### Encapsulación
Principio de la programación orientada a objetos que oculta los detalles internos de una clase o módulo y expone solo una interfaz pública, protegiendo el estado interno de cambios accidentales o no deseados.

### Encriptación (Cifrado)
Técnica que transforma los datos en un formato ilegible para garantizar su confidencialidad. Solo quienes tienen la clave adecuada pueden descifrar y leer los datos.

### Endpoint
Punto final en una conexión de red o API. Representa un recurso específico en un servidor al que se accede para interactuar con la aplicación.

### Enlazador (Linker)
Herramienta que combina los archivos objeto generados por el compilador y las bibliotecas estándar en un único programa ejecutable.

### Ensamblador (Assembler)
Un programa que traduce código en lenguaje ensamblador (un lenguaje de bajo nivel) a código máquina, que es directamente entendible por el procesador de un ordenador.

### Entrada (Input)
Datos o información proporcionados a un programa para ser procesados. La entrada puede venir del usuario, de un archivo, de otro programa o de una base de datos.

### Escalabilidad
Capacidad de un sistema, red o proceso para manejar un incremento en la carga de trabajo añadiendo recursos, como aumentar la cantidad de servidores (escalabilidad horizontal) o mejorar los recursos de hardware (escalabilidad vertical).

### Especificidad (CSS)
Peso numérico que asigna el navegador a un selector CSS para resolver conflictos entre reglas: los IDs pesan más que clases/atributos, y estos más que etiquetas HTML.

### Esquema (Bases de datos)
Estructura que define cómo se organizan y relacionan los datos dentro de una base de datos. Describe las tablas, columnas, relaciones y restricciones de la base de datos.

### Estado (State)
Datos internos y reactivos de un componente o aplicación que, al modificarse mediante su setter o `dispatch`, disparan un nuevo renderizado de la interfaz.

### Estilo de código
Conjunto de convenciones y reglas sobre cómo debe estructurarse el código en un lenguaje de programación. Facilita la lectura y mantenimiento del código.

### Event Loop
Mecanismo del entorno de ejecución de JavaScript (navegador y Node.js) que coordina la pila de llamadas y las colas de tareas asíncronas para permitir E/S no bloqueante en un solo hilo.

### Evento
Acción o suceso que ocurre en un programa, como un clic del ratón, el envío de un formulario o la llegada de datos desde un servidor. Los eventos desencadenan respuestas predefinidas.

### Excepción (Exception)
Evento anómalo o error que ocurre durante la ejecución de un programa y que interrumpe su flujo normal. Las excepciones pueden ser gestionadas con estructuras como try/catch.

### Expresión regular (Regex)
Secuencia de caracteres que define un patrón de búsqueda. Se utiliza para la coincidencia, validación y manipulación de texto en la gran mayoría de lenguajes de alto nivel.

## F

### Fetch API
Interfaz estándar del navegador y Node.js moderno para realizar peticiones HTTP asíncronas basadas en Promesas (GET, POST, PUT, DELETE) contra APIs REST.

### FIFO (First In, First Out)
Estructura de datos en la que el primer elemento añadido es el primero en ser retirado, como en una cola.

### Firewall
Sistema de seguridad que controla y filtra el tráfico de red entrante y saliente, basado en reglas de seguridad predeterminadas. Ayuda a proteger las redes de accesos no autorizados.

### Flexbox
Sistema unidimensional de layout en CSS diseñado para alinear, distribuir y reordenar elementos a lo largo de un eje principal (fila o columna) y su eje transversal.

### Formateador (Prettier)
Herramienta automática que reescribe el código según reglas uniformes de indentación, comillas, punto y coma y longitud de línea, complementando al linter.

### FormData
Objeto web que representa los pares clave-valor de un formulario HTML de forma estructurada, útil para leer campos o enviar archivos mediante `fetch`.

### Framework
Conjunto de herramientas, bibliotecas y convenciones que ofrecen una estructura estándar para desarrollar aplicaciones de manera eficiente.

### Frontend
Parte de una aplicación o sitio web que interactúa directamente con el usuario, abarcando la interfaz gráfica y la experiencia de usuario.

### Fullstack
Desarrollador que trabaja tanto en el frontend como en el backend de una aplicación, manejando tanto la interfaz de usuario como la lógica del servidor y las bases de datos.

### Función (Function)
Bloque de código que realiza una tarea específica y que puede ser invocado múltiples veces dentro de un programa. Las funciones permiten modularizar y reutilizar el código.

## G

### Garbage Collection (Recolección de basura)
Mecanismo automático que libera memoria que ya no está en uso en entornos gestionados como JavaScript (a diferencia de C++, donde no existe un recolector automático por defecto).

### Git
Sistema de control de versiones distribuido que permite a los desarrolladores llevar un historial de cambios en el código y trabajar en colaboración en proyectos de manera eficiente.

### Git Flow
Estrategia de ramificación en Git que organiza el trabajo con ramas dedicadas para producción, desarrollo y nuevas funcionalidades (*feature branches*) integradas vía Pull Requests.

### GitHub
Plataforma en línea que permite a los desarrolladores alojar sus repositorios de Git, colaborar con otros programadores y compartir proyectos de código abierto. Entre otras funcionalidades extra.

### GUI (Graphical User Interface)
Interfaz gráfica que permite a los usuarios interactuar con un sistema mediante elementos visuales como ventanas, botones y menús, en lugar de usar solo comandos de texto.

## H

### Hashing (Hash)
Proceso de convertir datos de longitud variable en una representación de longitud fija mediante una función hash. Utilizado para búsquedas rápidas, encriptación y generación de claves únicas.

### Heap (Montículo)
Estructura de datos en la que los elementos se organizan en un árbol binario, útil para implementar colas de prioridad. El elemento con mayor prioridad siempre se encuentra en la raíz.

### Herencia (Inheritance)
Propiedad de la programación orientada a objetos que permite que una clase derive de otra, heredando sus atributos y métodos, y permitiendo la reutilización del código.

### HMR (Hot Module Replacement)
Funcionalidad de herramientas de desarrollo como Vite que actualiza en vivo los módulos modificados en el navegador sin recargar toda la página ni perder el estado actual.

### Hoisting
Comportamiento de JavaScript por el cual las declaraciones de funciones y variables `var` se procesan antes de ejecutar el código. `let` y `const` permanecen en la *Temporal Dead Zone* hasta su declaración.

### Hook (React)
Función especial de React (como `useState`, `useEffect` o `useReducer`) que permite usar estado, efectos de ciclo de vida y contexto dentro de componentes funcionales.

### HTML (HyperText Markup Language)
Lenguaje estándar para estructurar contenido en la web. Define elementos como encabezados, párrafos, enlaces, imágenes y otros componentes de una página web.

### HTTP (Hypertext Transfer Protocol)
Protocolo de comunicación utilizado para transferir datos a través de la web. Es el protocolo fundamental para la navegación en sitios web y la interacción con APIs.

### HTTPS (Hypertext Transfer Protocol Secure)
Versión segura de HTTP que utiliza encriptación para proteger la información transmitida entre el cliente y el servidor. Asegura la privacidad e integridad de los datos.

## I

### IDE (Entorno de Desarrollo Integrado)
Software que proporciona un conjunto de herramientas para facilitar el desarrollo de software, como un editor de código, un depurador y un compilador, todo en un solo entorno.

### Identificador
Nombre elegido por el programador para referenciar variables, constantes, funciones, arreglos o registros, respetando las reglas sintácticas del lenguaje.

### Índice (Index)
Posición numérica asignada a un elemento dentro de una estructura de datos como un array o lista, que permite acceder a él de manera rápida y directa.

### Inmutable
Propiedad de un objeto o dato que no puede cambiar después de su creación. Las estructuras inmutables son comunes en programación funcional y ayudan a prevenir errores relacionados con el cambio de estado.

### Instancia (Instance)
Objeto creado a partir de una clase. Una instancia representa un ejemplo específico de la clase, con sus propios valores y comportamientos.

### Instanciación
Proceso utilizado para crear un objeto a partir de una clase. Cuando se instancia una clase, se crea un nuevo objeto con los atributos y métodos definidos en la clase.

### Inyección de dependencias (Dependency Injection)
Patrón de diseño que consiste en proporcionar a un objeto sus dependencias desde fuera, en lugar de crearlas internamente. Facilita el testeo y la reutilización de código.

### Iteración
Proceso de repetir una secuencia de instrucciones o pasos en un bucle, hasta que se cumple una condición de finalización. Los bucles for y while son comunes para realizar iteraciones.

## J

### JavaScript
Lenguaje de programación interpretado que se ejecuta en el navegador para crear experiencias interactivas en la web. También se utiliza en servidores con tecnologías como Node.js.

### JSON (JavaScript Object Notation)
Formato de intercambio de datos ligero y fácil de leer tanto para humanos como para máquinas. Es ampliamente utilizado en APIs y en la transmisión de datos entre cliente y servidor a través de la red.

### JSX
Extensión de sintaxis para JavaScript usada en React que permite escribir estructura similar a HTML dentro de funciones JS para describir declarativamente la interfaz.

### JWT (JSON Web Token)
Estándar para crear tokens de acceso seguros que permiten la autenticación entre cliente y servidor. Los tokens JWT se utilizan para validar sesiones en aplicaciones web.

## K

### Key (Llave)
En bases de datos, una columna o combinación de columnas que identifica de manera única un registro en una tabla. Las claves primarias y foráneas son tipos comunes. En estructuras, el elemento que permite acceder a su valor asociado.

### Keyword (Palabra clave)
Término reservado por la sintaxis de un lenguaje de programación con un significado especial que no puede usarse como nombre de variable o función (por ejemplo, `if`, `else`, `while`, `return`, `const`).

## L

### Lambda
Función anónima, generalmente escrita en una sola línea, que se utiliza para realizar tareas simples y rápidas.

### Latencia
Tiempo que transcurre entre una solicitud y la respuesta correspondiente. En programación y redes, se refiere al retraso en la transmisión de datos.

### Lazy Loading
Técnica de optimización que retrasa la carga de imágenes, archivos u otros recursos hasta que realmente son necesarios, mejorando la velocidad de carga inicial de las aplicaciones.

### Lenguaje de Alto nivel
Lenguajes de programación que están más cerca del lenguaje humano y se abstraen de los detalles del hardware, como Python, Java, o JavaScript. Son más fáciles de entender y usar, aunque a veces menos eficientes que los lenguajes de bajo nivel.

### Lenguaje de Bajo Nivel
Lenguaje cercano al código máquina con menor abstracción del hardware, como Ensamblador o lenguajes de propósito de sistemas como C/C++.

### LIFO (Last In, First Out)
Estructura de datos en la que el último elemento añadido es el primero en salir, como en una pila.

### Linter
Herramienta de análisis estático que detecta errores potenciales, problemas de accesibilidad y malas prácticas en el código fuente (por ejemplo, ESLint o Stylelint).

### Local
Hace referencia a un entorno o recurso que se encuentra en la máquina del usuario (como un servidor, base de datos o archivo) y no en una ubicación remota.

### LocalStorage
Almacenamiento clave-valor persistente del navegador (parte de Web Storage API) cuyos datos sobreviven al cierre de la pestaña o del navegador. Solo guarda texto (se combina con JSON).

## M

### Matriz (Arreglo bidimensional)
Arreglo organizado en filas y columnas al que se accede mediante dos índices (`matriz[fila][columna]`), útil para representar tablas, grillas o tableros.

### Media Queries
Reglas CSS (`@media`) que aplican estilos condicionales según características del dispositivo o viewport, como ancho de pantalla, orientación o preferencia de movimiento reducido.

### Merge (Fusión)
Operación de Git que integra los cambios de una rama en otra combinando sus historiales de commits.

### Método (Method)
Función asociada a una clase o un objeto en programación orientada a objetos, que define un comportamiento específico.

### Microservicios
Arquitectura en la que una aplicación está dividida en pequeños servicios independientes que pueden desarrollarse, desplegarse y escalarse de manera autónoma.

### Middleware
Software que actúa como intermediario entre diferentes sistemas o aplicaciones. Permite que varios componentes se comuniquen de manera más eficiente y segura.

### Mobile First
Estrategia de diseño responsivo que maqueta primero para pantallas pequeñas y luego amplía la interfaz progresivamente mediante Media Queries `min-width`.

### Mock (Objeto simulado)
Objeto utilizado en pruebas de software para simular el comportamiento de componentes reales del sistema. Permite probar una parte del código sin tener que interactuar con el resto del sistema.

### Módulo (Module)
Unidad reutilizable de software que encapsula funciones, datos o responsabilidades relacionadas (por ejemplo, un SubProceso/archivo en PSeInt/C++ o un archivo ES Module en JavaScript).

### Monolito
Arquitectura en la que todos los componentes de una aplicación están estrechamente interconectados y se despliegan como una sola unidad. A menudo se contrasta con la arquitectura de microservicios.

### MVC (Modelo-Vista-Controlador)
Patrón arquitectónico que separa la aplicación en capas: Modelo (datos y reglas), Controlador (manejo de solicitudes y respuestas) y Vista (representación al usuario o respuesta JSON).

## N

### Namespace (Espacio de nombres)
Contexto que agrupa identificadores (variables, funciones, tipos) bajo un mismo nombre para evitar colisiones, como `std` en C++ (`using namespace std;`).

### Nested (Anidado)
Situación en la que un bloque de código, como un bucle o condicional, está contenido dentro de otro bloque. El código anidado puede aumentar la complejidad de un programa.

### Node.js
Entorno de ejecución de código abierto que permite ejecutar JavaScript fuera del navegador (en el servidor), orientado a eventos y E/S asíncrona no bloqueante.

### Normalización (Normalization)
Proceso que consiste en organizar los datos en una base de datos para reducir la redundancia y mejorar la integridad de los datos, dividiéndolos en múltiples tablas relacionadas.

### NoSQL
Tipo de base de datos que no sigue el modelo relacional tradicional. Es útil para manejar grandes volúmenes de datos no estructurados o semi-estructurados.

### Null
Valor especial que indica la ausencia de un valor o la inexistencia de un objeto. Es común en muchos lenguajes de programación para representar “sin datos”.

## O

### OAuth
Protocolo estándar de autorización que permite a los usuarios dar acceso limitado a sus recursos sin compartir sus credenciales. Común en sistemas de autenticación y APIs.

### Objeto (Object)
Instancia de una clase que contiene datos (atributos) y comportamientos (métodos) definidos en la clase. Los objetos son fundamentales en la programación orientada a objetos.

### ODM (Object Document Mapper)
Librería que mapea documentos de una base de datos NoSQL a objetos y esquemas validados en código (por ejemplo, Mongoose para MongoDB y Node.js).

### Open Source (Código abierto)
Software cuyo código fuente está disponible públicamente para que cualquiera lo use, modifique y distribuya (aunque pueden existir restricciones). Por ejemplo: Linux, Python y Git.

### OpenAPI / Swagger
Estándar OpenAPI y ecosistema de herramientas (como Swagger UI) para describir y probar interactivamente endpoints, esquemas JSON y códigos de respuesta de una API REST.

### Operador aritmético
Símbolos utilizados en la programación para realizar operaciones matemáticas básicas como suma (+), resta (-), multiplicación (*), división (/) y módulo (%).

### Operador de asignación
Símbolos usados para asignar valores a variables, siendo el más común el operador igual (=), que asigna el valor de la derecha a la variable de la izquierda.

### Operador lógico
Operador que combina o niega expresiones booleanas: AND (`Y` / `&&`), OR (`O` / `||`) y NOT (`NO` / `!`).

### Operador relacional
Operador de comparación entre dos valores cuyo resultado es booleano (`true` o `false`): igualdad, desigualdad, menor, mayor, menor o igual y mayor o igual.

### Ordenamiento (Burbuja, Selección, Inserción)
Algoritmos clásicos para ordenar un arreglo según un criterio ascendente o descendente: Burbuja intercambia adyacentes, Selección busca el extremo en cada pasada e Inserción ubica cada elemento en su posición correcta.

### ORM (Mapeo Objeto-Relacional)
Herramienta que permite interactuar con bases de datos relacionales usando objetos. Simplifica la manipulación de bases de datos al eliminar la necesidad de escribir consultas SQL manualmente.

### Out of Bounds (Índice fuera de rango)
Error que ocurre al intentar leer o escribir una posición inexistente de un arreglo (por ejemplo, índice negativo o mayor o igual a su capacidad). En C++ provoca comportamiento indefinido.

### Overflow (Desbordamiento)
Situación en la que el resultado de una operación supera el rango máximo representable por el tipo de dato numérico asignado.

### Overloading (Sobrecarga)
Capacidad de definir varias funciones con el mismo nombre pero distinta firma de parámetros (cantidad o tipo), muy utilizada en C++.

### Override (Sobrescribir)
Proceso de redefinir un método heredado de una clase base en una subclase para cambiar su comportamiento.

### OWASP
Organización sin fines de lucro que publica estándares y guías de seguridad de software, incluyendo el catálogo OWASP API Security Top 10.

## P

### PaaS (Platform as a Service)
Modelo de computación en la nube que ofrece una plataforma completa para desarrollar, ejecutar y gestionar aplicaciones sin preocuparse de la infraestructura subyacente.

### Padding (Alineación en memoria)
Bytes de relleno que el compilador inserta automáticamente entre campos de un `struct` para alinearlos en memoria RAM y acelerar el acceso del procesador.

### Paralelismo
Ejecución simultánea de múltiples tareas o procesos en diferentes hilos o procesadores, mejorando el rendimiento general del sistema.

### Parámetro (Parameter)
Variable que se pasa a una función o método para que este pueda realizar operaciones basadas en los valores proporcionados.

### Parsing (Análisis sintáctico)
Proceso de descomponer una secuencia de texto o código en sus componentes estructurales, como palabras clave y operadores, para analizar su significado o ejecutarlo.

### Pasaje por referencia (&)
Mecanismo que pasa la dirección o alias de la variable original a un subprograma, de modo que modificar el parámetro altera directamente la variable del llamador. Con `const &` evita copiar sin permitir cambios.

### Pasaje por valor
Mecanismo que entrega al subprograma una copia independiente del argumento; las modificaciones realizadas sobre el parámetro no afectan la variable original.

### Pensamiento computacional
Conjunto de habilidades para resolver problemas de forma sistemática: descomposición, reconocimiento de patrones, abstracción y diseño de algoritmos.

### Pila (Stack)
Estructura de datos que sigue el principio LIFO (Last In, First Out), donde el último elemento en entrar es el primero en salir. Se utiliza comúnmente en algoritmos y para la gestión de la memoria.

### Pipeline
Conjunto de pasos automatizados que se ejecutan en secuencia para compilar, probar y desplegar una aplicación de software. Común en sistemas de CI/CD (Integración continua y Despliegue continuo).

### Polimorfismo (Polymorphism)
Principio de la programación orientada a objetos que permite que un solo método o función se comporte de manera diferente según el objeto que lo invoque.

### POO (Programación Orientada a Objetos)
Paradigma de programación que organiza el software en clases y objetos que representan conceptos o entidades del mundo real. Promueve la reutilización del código y la modularización.

### Procedimiento (SubProceso)
Subprograma que ejecuta una tarea o modifica datos (por ejemplo, imprimir un menú o cargar valores por referencia) sin devolver un único valor mediante `return` (`void` en C++).

### Product Backlog
Lista priorizada y viva de funcionalidades, mejoras y correcciones requeridas en un producto dentro del marco ágil Scrum.

### Programación funcional
Paradigma de programación que se basa en funciones matemáticas puras, evitando cambios de estado y efectos secundarios, y promoviendo un enfoque declarativo.

### Programación imperativa
Paradigma de programación que se centra en describir los pasos necesarios para lograr un resultado, utilizando instrucciones secuenciales, bucles y cambios en el estado del programa.

### Promesa (Promise)
En JavaScript, una promesa es un objeto que representa la eventual resolución o rechazo de una operación asíncrona. Permite manejar resultados futuros de manera más ordenada que los callbacks.

### Prop Drilling
Antipatrón o incomodidad en React que consiste en pasar props a través de múltiples componentes intermedios que no las necesitan solo para hacerlas llegar a un hijo profundo.

### Props
Datos de solo lectura que un componente padre envía a un componente hijo en React para configurar su apariencia o comportamiento (incluyendo `children`).

### Prototipo de función
Declaración adelantada de la firma de una función (tipo de retorno, nombre y tipos de parámetros) antes de `main()` para que el compilador valide las llamadas aunque la definición esté más abajo.

### Prueba de escritorio (Trazabilidad)
Simulación manual paso a paso de la ejecución de un algoritmo usando una tabla con el valor de cada variable en cada línea para verificar su lógica y detectar errores.

### PSeInt
Entorno educativo para escribir, ejecutar y depurar algoritmos en pseudocódigo en español y generar diagramas de flujo. En la cátedra se utiliza con el perfil estricto.

### Pseudocódigo
Descripción informal de un algoritmo que utiliza una mezcla de lenguaje natural y sintaxis de programación. Se utiliza para planificar el código sin preocuparse por los detalles de la sintaxis.

### Pull Request
Solicitud en un sistema de control de versiones, como GitHub, para fusionar los cambios realizados en una rama del proyecto con la rama principal. Es una práctica común para la revisión de código colaborativo.

### Puntero
Variable que almacena la dirección de memoria de otra variable u objeto. En C++ los arreglos estáticos decaen a un puntero al primer elemento cuando se pasan a funciones.

## Q

### QA (Quality Assurance)
Proceso de asegurar que el software cumple con los estándares de calidad establecidos, mediante la planificación, pruebas, revisión y mejora continua a lo largo del ciclo de desarrollo.

### Query (Consulta)
Solicitud de información a una base de datos. Por ejemplo, en SQL se usa SELECT para recuperar datos específicos.

### Query string
Parte de una URL que contiene parámetros clave-valor para enviar datos a un servidor, como ?id=1&curso=prog2.

## R

### Rama (Branch)
En sistemas de control de versiones, una branch (rama) es una línea paralela de desarrollo que permite trabajar en nuevas características o corregir errores sin afectar la línea principal (llamada habitualmente main).

### Recursión
Técnica de programación en la que una función se llama a sí misma, directa o indirectamente, para resolver problemas que pueden descomponerse en subproblemas más pequeños.

### Refactorización
Proceso de reescribir y mejorar la estructura interna del código sin cambiar su comportamiento externo. Se realiza para mejorar la legibilidad, la eficiencia o la mantenibilidad.

### Registro (struct)
Tipo de dato compuesto que agrupa bajo un mismo nombre varios campos que pueden ser de distintos tipos (por ejemplo, `int legajo; string nombre; double promedio;`).

### Remoto
Hace referencia a un recurso, servidor o servicio que se encuentra en una ubicación distinta a la máquina del usuario, generalmente accesible a través de una red como internet.

### Renderizado
Proceso para generar la vista final de una página web o una aplicación. En el contexto web, puede hacerse del lado del cliente (frontend) o del lado del servidor (SSR, Server-side Rendering).

### Repositorio (Repository)
Almacén donde se guardan y gestionan los archivos y el código de un proyecto de software, generalmente utilizando un sistema de control de versiones como Git.

### Responsive Design (Diseño adaptativo)
Enfoque de diseño web que hace que una interfaz se adapte fluidamente a distintos tamaños de pantalla (móvil, tablet y escritorio) sin perder usabilidad.

### REST (Representational State Transfer)
Estilo de arquitectura para diseñar APIs que utilizan los métodos HTTP (GET, POST, PUT, DELETE) para interactuar con recursos. REST es ampliamente utilizado en la comunicación entre aplicaciones web.

### Retorno (Return)
Declaración en una función que termina su ejecución y devuelve un valor al código que llamó a esa función.

### Retrospectiva (Sprint Retrospective)
Ceremonia final de un Sprint en Scrum donde el equipo analiza qué funcionó bien, qué debe mejorar y define acciones concretas para el siguiente ciclo.

### Revisión de código
Práctica en la que otros desarrolladores revisan el código escrito por un compañero para identificar errores, mejorar la calidad del código y asegurar el cumplimiento de las buenas prácticas.

### Router (Enrutador)
Componente o módulo encargado de mapear URLs a controladores en el backend (Express Router) o a vistas en el cliente (React Router) sin recargar la página.

### Runtime (Tiempo de Ejecución)
Fase durante la cual un programa ejecuta sus instrucciones. También puede referirse al entorno que soporta dicha ejecución.

## S

### SaaS (Software as a Service)
Modelo de distribución de software en el que una aplicación se ofrece como un servicio a través de internet, sin necesidad de instalarla localmente.

### Salida (Output)
Información o resultado que produce un programa luego de procesar las entradas, ya sea por consola (`Escribir` / `cout`), interfaz gráfica o respuesta de red.

### Salt (Sal criptográfica)
Valor aleatorio único que se agrega a cada contraseña antes de aplicar hashing (como hace Bcrypt), impidiendo que dos contraseñas iguales generen el mismo hash.

### Scope (Ámbito)
Región del programa donde una variable, parámetro o función es visible y puede utilizarse. Suele distinguirse entre ámbito global, de función y de bloque.

### Script
Programa corto o secuencia de comandos que automatiza tareas específicas o agrega interactividad, habitualmente en entornos como Bash, Node.js o el navegador.

### Scrum
Metodología ágil que divide el desarrollo de software en ciclos cortos (sprints) para entregar incrementos funcionales del producto.

### SDK (Software Development Kit)
Conjunto de herramientas y bibliotecas que facilita el desarrollo de aplicaciones para una plataforma específica.

### Semántica HTML
Uso de etiquetas que describen el significado y la función del contenido (`<header>`, `<nav>`, `<main>`, `<article>`, `<button>`), mejorando accesibilidad, SEO y mantenibilidad.

### Serialización
Proceso de convertir un objeto o estructura de datos en un formato que pueda ser fácilmente almacenado o transmitido, como JSON o XML.

### Servidor Web (Web server)
Software que almacena, procesa y entrega contenido web a los navegadores mediante el protocolo HTTP.

### SessionStorage
Almacenamiento clave-valor del navegador similar a `localStorage`, pero limitado a la pestaña actual: los datos se borran al cerrar esa pestaña.

### Shell
Interfaz que permite a los usuarios interactuar con el sistema operativo mediante comandos escritos en la línea de comandos.

### Síncrono
Modelo de ejecución en el que las tareas se ejecutan de manera secuencial, esperando a que una tarea termine antes de comenzar la siguiente. Común en operaciones de entrada/salida.

### Singleton
Patrón de diseño que asegura que una clase tenga solo una instancia controlada en todo el programa. Es útil para administrar recursos compartidos como conexiones de base de datos o configuraciones globales.

### SPA (Single Page Application)
Aplicación web que carga un único documento HTML inicial y actualiza dinámicamente las vistas en el cliente mediante JavaScript sin recargar la página completa.

### Sprint
Iteración corta y de duración fija dentro de Scrum (por ejemplo, de 1 a 4 semanas) en la que el equipo construye un incremento funcional del producto.

### Sprint Review
Ceremonia al cierre de cada Sprint donde el equipo demuestra el incremento terminado ante docentes o interesados para recibir feedback y ajustar el Product Backlog.

### SQL (Structured Query Language)
Lenguaje de consulta utilizado para gestionar y manipular bases de datos relacionales. Permite realizar operaciones como insertar, actualizar, eliminar y consultar datos.

### SSH (Secure Shell)
Protocolo de red que permite la administración remota segura de servidores y otros dispositivos mediante una conexión encriptada. Se utiliza para acceder de manera segura a sistemas remotos.

### Stack Trace
Lista de las funciones o métodos que están siendo ejecutados cuando ocurre un error en un programa. Los stack traces son útiles para depurar y encontrar la causa de un error.

### Stateless (Sin estado)
Característica de una API REST o autenticación con JWT en la que el servidor no guarda sesiones en memoria entre peticiones; cada solicitud incluye toda la información necesaria.

### Status Code (Código de estado HTTP)
Número de tres dígitos en una respuesta HTTP que indica su resultado: `2xx` éxito (`200`, `201`), `4xx` error del cliente (`400`, `401`, `403`, `404`) y `5xx` error del servidor (`500`).

### Switch
Estructura de control de flujo que permite ejecutar diferentes bloques de código en función del valor de una expresión. Es una alternativa más eficiente que múltiples if-else cuando se evalúa un mismo elemento varias veces.

## T

### Tailwind CSS
Framework CSS *utility-first* que permite componer interfaces responsivas directamente en el marcado usando clases utilitarias predefinidas y tokens de diseño.

### Tamaño lógico
Cantidad real de elementos válidos cargados actualmente en un arreglo estático (`0 <= tam <= CAPACIDAD`), a diferencia de la capacidad física máxima.

### Test Unitario (Unit Test)
Prueba automatizada que verifica de forma aislada el comportamiento de una unidad pequeña de código (como una función o módulo) comprobando que produzca la salida esperada.

### Testing (Pruebas)
Proceso de evaluar software para identificar defectos y asegurar que funciona como se espera. Incluye pruebas unitarias, de integración y funcionales.

### Thread (Hilo)
Unidad más pequeña de procesamiento que puede manejarse de manera independiente dentro de un proceso. Los hilos permiten la ejecución de múltiples tareas concurrentes en un programa.

### Timeout
Periodo de tiempo máximo que se espera para que una operación o proceso finalice antes de que el sistema lo cancele. Es útil para evitar que los sistemas se bloqueen cuando una operación no responde.

### Tipado dinámico (Dynamic Typing)
Característica de lenguajes como JavaScript en los que el tipo está asociado al valor y una variable puede almacenar distintos tipos durante la ejecución.

### Tipado estático (Static Typing)
Sistema de tipos donde las variables tienen un tipo definido y verificado en tiempo de compilación, como ocurre en C++ o en el perfil estricto de PSeInt.

### Token
Unidad básica de un lenguaje de programación, como una palabra clave, un operador o un identificador. En el contexto de seguridad, también puede referirse a un token de autenticación. Puede referirse al uso de tokens para representar información sensible de manera segura.

### Truthy y Falsy
En JavaScript, clasificación de valores que se evalúan como verdaderos (`truthy`) o falsos (`falsy`: `false`, `0`, `""`, `null`, `undefined`, `NaN`) en un contexto booleano.

## U

### UI (Interfaz de Usuario)
Parte de una aplicación con la que el usuario interactúa directamente, incluyendo elementos gráficos como botones, menús, formularios, y otros componentes visuales.

### Undefined
Valor primitivo en JavaScript asignado automáticamente a variables declaradas sin inicializar, propiedades inexistentes o funciones sin `return` explícito.

### URL (Uniform Resource Locator)
Dirección única que identifica recursos en la web, como una página web o un archivo, compuesta por el protocolo (ej. http), el dominio y la ruta del recurso.

### UTF-8
Formato de codificación de caracteres que puede representar cualquier carácter en Unicode. Es ampliamente utilizado en la web para manejar texto en múltiples idiomas.

### UX (Experiencia de Usuario)
La forma en que un usuario percibe e interactúa con un sistema o aplicación, evaluada en términos de facilidad de uso, accesibilidad y satisfacción.

## V

### Validación de entrada
Verificación de que los datos ingresados por el usuario o recibidos desde el exterior cumplan el tipo, rango o formato esperado antes de procesarlos.

### Variable
Espacio de memoria con nombre que almacena un valor modificable durante la ejecución de un programa. Según el lenguaje, puede requerir un tipo fijo desde su declaración (C++) o cambiar dinámicamente (JavaScript).

### Variable de entorno (.env)
Par clave-valor externo al código fuente que almacena configuraciones sensibles o específicas de cada entorno (claves secretas, puerto, URI de MongoDB). Nunca debe subirse a Git.

### Variable Global
Variable accesible desde cualquier parte del programa. Su uso excesivo puede dificultar el mantenimiento del código y generar errores inesperados.

### Vectores paralelos
Conjunto de arreglos distintos de igual tamaño donde el mismo índice `i` relaciona datos pertenecientes a una misma entidad (por ejemplo, `nombres[i]` y `notas[i]`). Se reemplazan por arreglos de `struct`.

### Viewport
Área visible de la ventana del navegador donde se renderiza una página web; su ancho determina los breakpoints responsivos y las unidades `vw`/`vh`.

### Virtual DOM
Representación ligera en memoria del árbol DOM que usa React para comparar cambios (*diffing*) y actualizar únicamente los nodos necesarios en el DOM real.

### Virtualización
Tecnología que permite la creación de versiones virtuales de recursos físicos como servidores, redes o almacenamiento, utilizando software especializado.

### Vite
Herramienta moderna de desarrollo y bundler frontend que ofrece arranque instantáneo, HMR rápido y compilación optimizada para proyectos web y React.

## W

### WCAG
Pautas de Accesibilidad para el Contenido Web (*Web Content Accessibility Guidelines*) publicadas por el W3C. El nivel 2.2 AA establece mínimos de contraste, teclado y semántica.

### Web Storage API
API del navegador que agrupa `localStorage` y `sessionStorage` para guardar datos clave-valor en texto directamente en el cliente.

### WebSocket
Protocolo de comunicación que permite la transmisión de datos bidireccional en tiempo real entre un cliente y un servidor, manteniendo una conexión activa durante toda la sesión.

### Wireframe
Representación visual básica de una página web o aplicación, usada en la fase inicial del diseño para mostrar la disposición de elementos clave.

### Workflow (Flujo de trabajo)
Conjunto de pasos o procesos definidos para llevar a cabo una tarea o serie de tareas de manera estructurada y automatizada en un entorno de desarrollo o producción.

### Wrapper
Código que “envuelve” una función, biblioteca o componente para agregar funcionalidades adicionales o simplificar su uso.

## X

### XML (Extensible Markup Language)
Lenguaje de marcado utilizado para estructurar, almacenar y transportar datos de manera legible tanto por humanos como por máquinas. Es ampliamente utilizado en servicios web y configuraciones.

## Y

### YAML (YAML Ain’t Markup Language)
Formato de serialización de datos fácil de leer y escribir, utilizado comúnmente para archivos de configuración y almacenamiento de datos. Es más legible para humanos que JSON o XML.

## Z

### Z-index
Propiedad en CSS que determina la posición relativa de elementos superpuestos en una página web. Un valor mayor indica que el elemento está más “arriba”.
