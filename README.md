# Pong – modo local y multijugador cliente-servidor en red LAN

Proyecto Integrador – Primer Nivel (UIDE). Juego Pong en Python con pygame, con dos modos:

- **Modo local:** dos jugadores en el mismo computador (`juego.py`).
- **Modo multijugador:** arquitectura cliente-servidor con sockets TCP en red LAN (`server.py` y `client.py`).

Autoras: Samantha Orna y Kamila Galindo (paralelo B).

## Cómo ejecutarlo

Requisitos: Python 3.10 o superior y pygame (`pip install pygame`).

**Modo local**

    python juego.py

Abre la ventana con un menú de inicio estilo neón con tres opciones: `1` JUGAR (modo local), `2` MULTIJUGADOR (en red)
y `3` SALIR. Se escribe la opción y se pulsa Enter; si no es 1, 2 o 3 avisa «Opción inválida» o «Escribe un número» y la
vuelve a pedir. Con `1` se escriben los nombres de los dos jugadores dentro de la misma ventana y empieza la partida.
Con `python juego.py --consola` el mismo menú se usa en la terminal. Gana quien llega primero a 5 puntos. Pong se juega hasta ese
puntaje, por eso siempre hay un ganador y no existe el empate.

| Acción | Jugador 1 | Jugador 2 |
|---|---|---|
| Mover la paleta | `W` / `S` | flecha arriba / flecha abajo |
| Emotes (¡Jaja!, ¡Wow!, ¡GG!, ¡Uy!) | `1` `2` `3` `4` | `7` `8` `9` `0` |

`R` inicia la revancha y `ESC` vuelve al menú. Si un jugador manda un emote antes de que pase 1 segundo desde
el anterior, aparece un aviso en rojo con la jugada inválida.

**Modo multijugador (dos máquinas virtuales en la misma red)**

Se puede elegir desde el menú de `juego.py` (opción `2` MULTIJUGADOR) o con los archivos sueltos.

*Desde el menú (en las dos máquinas se ejecuta `python juego.py`):*

1. En la VM 1: opción `2` MULTIJUGADOR y luego `1` CREAR PARTIDA. Se escribe el nombre y el puerto (Enter = 5000).
   La pantalla queda esperando y muestra la IP del servidor.
2. En la VM 2: opción `2` MULTIJUGADOR y luego `2` UNIRSE A PARTIDA. Se escribe el nombre, la IP que mostró la VM 1 y el
   puerto (Enter = 5000).
3. Si el puerto no es un número, está fuera de 1024-65535, está ocupado o la IP está vacía, el menú lo avisa en rojo y
   deja corregirlo. Si no conecta, revisa la IP y permite el puerto 5000 en el firewall de la VM del servidor.
4. `ESC` en la partida vuelve al menú.

*Con los archivos sueltos:* en la VM 1 `python server.py [puerto]` y en la VM 2 `python client.py IP_DEL_SERVIDOR [puerto]`.

El servidor usa `W` / `S` y el cliente las flechas; los dos usan `1` `2` `3` `4` para los emotes.

## Organización del código

| Archivo | Qué contiene |
|---|---|
| `game_logic.py` | Toda la lógica en funciones, sin `input`, `print`, pygame ni red. El estado de la partida vive en **un diccionario**. |
| `juego.py` | Menú principal (jugar local, multijugador o salir) y la interacción del modo local. Importa las funciones de `game_logic.py`, `server.py` y `client.py`. |
| `server.py` | Servidor: crea el socket, espera al cliente, recibe su jugada y envía el estado. Usa **las mismas funciones** de `game_logic.py`. |
| `client.py` | Cliente: se conecta al servidor, envía la jugada y muestra el estado recibido. |
| `interfaz.py` | Dibujo de la pantalla con pygame: menú de inicio neón, fondo negro en la partida, paletas de colores, pelota blanca, marcador y emotes (caritas dibujadas con formas de pygame, con su texto). |

Las funciones que sirven para los dos jugadores son una sola: reciben `jugador` (1 o 2) como parámetro.
Los controles de cada jugador están en el diccionario `CONTROLES` de `juego.py`.

## Tabla de funciones

| Función | Archivo | Recibe | Devuelve | Diagrama de la Fase 2 |
|---|---|---|---|---|
| `crear_estado` | game_logic.py | nombre1, nombre2 | diccionario con el estado | DF1 (inicio de la partida) |
| `reiniciar_partida` | game_logic.py | estado, con_intro | nada (modifica el estado) | DF1 (inicio y revancha) |
| `iniciar_cuenta` | game_logic.py | estado | nada | DF1 |
| `sacar_pelota` | game_logic.py | estado, dirección | nada | DF1 |
| `limpiar_nombre` | game_logic.py | texto, valor por defecto | nombre limpio (texto) | DF2 (validación) |
| `validar_movimiento` | game_logic.py | estado, jugador, dirección | `(ok, motivo)` | DF2 (formato y reglas) |
| `mover_paleta` | game_logic.py | estado, jugador, dirección | `(ok, motivo)` | DF1 y DF2 |
| `validar_emote` | game_logic.py | estado, jugador, número | `(ok, motivo)` | DF2 (formato y reglas) |
| `enviar_emote` | game_logic.py | estado, jugador, número | `(ok, motivo)` | DF2 |
| `colisiona_con_paleta` | game_logic.py | estado, jugador | `True` o `False` | DF1 |
| `rebotar_en_paleta` | game_logic.py | estado, jugador | nada | DF1 |
| `mover_pelota` | game_logic.py | estado | nada | DF1 (ciclo de la partida) |
| `anotar_punto` | game_logic.py | estado, jugador | nada | DF3 (marcador) |
| `determinar_ganador` | game_logic.py | estado | 0 (nadie), 1 o 2 | DF3 (fin de la partida) |
| `actualizar_temporizadores` | game_logic.py | estado | nada | DF1 |
| `avanzar_fase` | game_logic.py | estado | nada | DF1 (cuenta regresiva) |
| `actualizar` | game_logic.py | estado | nada | DF1 (un cuadro de la partida) |
| `estado_publico` | game_logic.py | estado | diccionario para la pantalla y la red | DF1 (mostrar el estado) |
| `validar_puerto` | game_logic.py | texto | `(ok, puerto, motivo)` | Fase 5 (validación de datos de red) |
| `menu_grafico` | juego.py | pantalla, fuentes, aviso | `("local", n1, n2)`, `("crear", nombre, puerto)`, `("unir", nombre, ip, puerto)` o `("salir",)` | DF1 (menú de la ventana con validación, `try/except`) |
| `jugar_en_red` | juego.py | ventana, elección | aviso de error o `None` | Red (arranca servidor o cliente desde el menú) |
| `pedir_opcion` | juego.py | modo (`principal` o `red`) | `1`, `2` o `3` (número) | DF1 (menú de la consola con validación, `try/except`) |
| `pedir_puerto_consola` | juego.py | nada | puerto válido | Fase 5 (validación en la consola) |
| `pedir_ip_consola` | juego.py | nada | IP o `None` | Fase 5 (validación en la consola) |
| `mostrar_menu` | juego.py | modo | nada (imprime el menú) | DF1 (menú de la consola) |
| `abrir_ventana` | juego.py | nada | `(pantalla, fuentes)` o `None` | Fase 5 (error de ventana) |
| `main_consola` | juego.py | nada | nada | DF1 (modo consola) |
| `pedir_nombre` | juego.py | texto, valor por defecto | nombre limpio | Fase 5 (entrada cerrada) |
| `procesar_eventos` | juego.py | estado | `(seguir, error)` | DF1 y DF2 |
| `mover_paletas` | juego.py | estado | nada | DF1 |
| `jugar_partida` | juego.py | pantalla, fuentes, nombre1, nombre2 | nada | DF1 (partida completa) |
| `ClienteRemoto._recibir` | server.py | conexión | nada | DF2 (valida los mensajes del cliente) |
| `pedir_puerto` | server.py | nada (usa `sys.argv`) | número de puerto | Fase 5 (validación) |
| `crear_socket_servidor` | server.py | puerto | socket (o `OSError`) | Red (servidor) |
| `jugar_servidor` | server.py | pantalla, fuentes, socket, nombre, puerto | nada | Red (partida del Jugador 1) |
| `pedir_datos` | client.py | nada (usa `sys.argv` y teclado) | `(ip, puerto, nombre)` | Fase 5 (validación) |
| `conectar` | client.py | ip, puerto, nombre | socket conectado (o `OSError`) | Red (cliente) |
| `jugar_cliente` | client.py | pantalla, fuentes, socket | nada | Red (partida del Jugador 2) |

## Protocolo de comunicación

Mensajes JSON, uno por línea, sobre TCP:

| Dirección | Mensaje | Cuándo |
|---|---|---|
| Cliente → servidor | `{"nombre": "Ana"}` | Una vez, al conectarse |
| Cliente → servidor | `{"move": -1\|0\|1, "emote": 0\|1\|2\|3\|4}` | En cada cuadro |
| Servidor → cliente | Resultado de `estado_publico`: posiciones, marcador, ganador, fase, nombres, emotes y aviso de punto | En cada cuadro |

El servidor valida cada mensaje, ignora los inválidos y, si el cliente se desconecta, pausa la partida
y espera una nueva conexión sin cerrarse.

## Cambios desde la Fase 3

- La lógica pasó de una clase `PongGame` a **funciones sueltas** en `game_logic.py`, con el estado en un diccionario.
- Las funciones de validación devuelven `(ok, motivo)` en lugar de ignorar la jugada en silencio; `juego.py` muestra
  el motivo en un aviso en rojo.
- Una sola función para los dos jugadores (`mover_paleta`, `enviar_emote`, `colisiona_con_paleta`...) y un diccionario
  `CONTROLES` para el teclado, para no repetir código.
- `juego.py` quedó solo con el menú y la interacción; `game_logic.py` no usa `input` ni `print`.
- `server.py` y `client.py` usan las mismas funciones de `game_logic.py` (no repiten la lógica).

## Fase 5: pruebas y corrección de errores

Documento de pruebas: `PI_Fase5_Logica_Grupo11.pdf` (plan de pruebas, registro de errores y manejo de errores).
Se ejecutaron 19 casos de prueba reales sobre el código final y los 19 pasan.

Errores corregidos:

- **Menú (`juego.py`):** el menú de la ventana (y el de la consola) convierte la opción con `int()` dentro de `try/except ValueError`; texto, entrada vacía o un número
  fuera de 1-2 muestran un mensaje que dice qué escribir. Si la entrada se cierra (Ctrl+D) o se pulsa Ctrl+C, el juego
  se despide sin mostrar un error técnico.
- **Multijugador en el menú:** el menú principal tiene la opción `2` MULTIJUGADOR con un submenú para crear una partida
  (servidor) o unirse a una (cliente). `server.py` y `client.py` ahora tienen funciones (`jugar_servidor`, `jugar_cliente`)
  que el menú usa con la misma ventana, y siguen funcionando por separado desde la terminal.
- **Puerto (`server.py` y `client.py`):** `validar_puerto` rechaza texto y números fuera de 1024-65535; un puerto ocupado
  o una IP vacía también tienen su mensaje.
- **Desconexión del cliente (`server.py`):** si el cliente se cierra o se cae, el servidor muestra "Cliente desconectado",
  pausa la partida y queda esperando una reconexión.
- **Cliente congelado:** el servidor usa un tiempo máximo de envío (`TIEMPO_ENVIO`, 2 s). Si el cliente no responde, se corta
  esa conexión en lugar de dejar el servidor bloqueado.
- **Mensajes enormes:** el servidor limita el tamaño del mensaje recibido (`MAX_BUFFER`, 64 KB).

## Video de avance

[PEGAR AQUÍ EL ENLACE DEL VIDEO]

## Licencia

Este proyecto se distribuye bajo la licencia de código abierto **MIT** (ver el archivo `LICENSE`).

## Créditos y declaración de autoría

- **Autoras:** Samantha Orna y Kamila Galindo (paralelo B).
- **Librería de terceros:** [pygame](https://www.pygame.org), con licencia LGPL, para la ventana y el dibujo.
- **Módulos estándar de Python:** `socket`, `threading`, `json`, `random`, `math` y `sys`.
- **Uso de inteligencia artificial:**
  - **Herramienta:** Claude (Anthropic).
  - **Para qué la usamos:** para generar el código base (lógica del juego en funciones, servidor, cliente, interfaz
    con emotes y pantalla de presentación) y para redactar este README.
  - **Qué cambiamos o revisamos nosotras:** con la ayuda de la IA, nosotras probamos que los `try` y `except` agregados funcionaran (texto donde va un número, entradas vacías, opciones inexistentes, puertos incorrectos y cierre del cliente a mitad de la partida), revisamos que los mensajes se entendieran y que el servidor siguiera funcionando, y podemos explicar el código..
- **Recursos visuales y sonoros:** no se usaron imágenes ni sonidos de terceros; todo se dibuja con formas de pygame.
