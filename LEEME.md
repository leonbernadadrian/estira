# Cuerpo · gimnasio y estiramientos

App web sin cuentas ni instalación de tiendas. Funciona en iPhone y en el ordenador, y una vez instalada en el móvil
funciona sin internet. Al abrirla aparecen dos opciones:

- **Gimnasio** (`gimnasio.html`): rutina de cuatro días, apuntar series, descansos con temporizador, historial,
  medidas, perfil y fuerza estimada. Los datos se guardan **solo en el dispositivo**.
  Cada ejercicio tiene «Solo hoy: − serie / + serie / Quitar ejercicio», y debajo de la lista se puede añadir un
  ejercicio de otro día. Esos cambios se guardan con la fecha de hoy (`rutina-hoy` en el almacenamiento local) y
  no tocan la rutina: al día siguiente sale como siempre.
  Cada ejercicio muestra una **sugerencia para hoy** (doble progresión): si la última vez llegaste al tope de repeticiones
  en todas las series con el peso más alto, propone subir un escalón (2,5 kg; 2 kg en mancuernas de press; 5 kg en
  dominadas, remo en polea y prensa) con un botón «Usar»; si no, mismo peso y una repetición más.
  El **Historial** lleva un calendario con los días entrenados (relleno = entrenamiento terminado, claro = anotado sin
  terminar, color según el día de la rutina). Solo mira al pasado: no hay planes a futuro. Tocar un día muestra solo ese día.
  **Descansos:** en los entrenos de «1 h» y «Completo», 3 minutos en los ejercicios pesados (press, dominadas, remo en T,
  prensa, rumano; el remo en polea se queda en 2:30) y 1:30 en el aislamiento. Los entrenos de 20 y 40 min descansan menos.
  **Rutina:** el Día 3 empieza con la prensa (4 × 8–12) en lugar de la sentadilla, y el Día 4 termina con curl de muñeca
  (2 × 12–15) para el antebrazo. Las anotaciones antiguas de sentadilla siguen saliendo en el Historial.
  **Saltos (meta: el mate):** el Día 3 empieza con un bloque sin material que progresa solo según los días de salto
  hechos (no según el calendario): fase 1, saltitos de tobillo, sentadilla con salto con pausa y salto vertical; desde el
  día 5 de salto entra el salto con carrera; desde el día 9 los saltos seguidos sustituyen a la sentadilla con salto.
  Solo repeticiones (vienen ya escritas, basta tocar ✓), con descansos propios de 45 a 90 s. En Perfil, «Camino al mate»
  usa la medida «Toque saltando» (cm) y dice cuánto falta para la red, el tablero, el aro y el mate. En el código, `SALTO`
  y `FASES` al principio de `gimnasio.js`.
  **Máquina o variante y apunte:** cada ejercicio tiene un bloque plegable donde puedes escribir la máquina o variante
  (vacío = la de siempre) y un apunte corto. Se guardan dentro de la anotación del día (campos opcionales `variante` y
  `nota`; las anotaciones antiguas no los tienen y cuentan como «la de siempre»). La «Última vez», la sugerencia de peso,
  el calentamiento, los récords y la ficha de Fuerza comparan **solo con la misma variante**.
  **Copiar resumen:** al terminar el entrenamiento (y en cada día del Historial) hay un botón que copia al portapapeles un
  texto con la fecha, los ejercicios, series, variante, apuntes, la última vez y los récords, para pegarlo en un chat con
  Claude. El Historial también copia el resumen de las últimas 4 semanas. En el móvil sale además «Compartir…».
  Si el navegador no deja copiar, se muestra el texto ya seleccionado para copiarlo a mano.
  **Duración real y cierre automático:** cada anotación guarda la hora de su primera serie (`ts`) y de la última (`ult`).
  Al terminar, el entrenamiento **cuenta hasta tu última serie**, no hasta que pulsas «Finalizar». Si dejas de apuntar,
  la app lo cierra sola: a los **20 min** si ya hiciste todas las series que tocaban (según el plan de hoy, que se guarda
  como foto en `rutina-plan-hoy` cada vez que apuntas), a los **60 min** si te quedaba algo, y nunca mientras corre el
  descanso. Una app web no puede hacer nada con el móvil bloqueado, así que lo comprueba al abrir la app, al volver a ella
  y, si la dejas abierta sin tocarla 5 min, cada minuto. El cierre es retroactivo (acaba en la hora de la última serie) y
  muestra un aviso con «Vale» y «Seguía entrenando» (reabre el entreno; la inactividad cuenta desde ese momento). Solo se
  cierran solos los entrenos con anotaciones hechas desde esta versión (las antiguas no tienen `ult`, no se sabe cuándo
  acabaron). En Perfil se puede desactivar y elegir entre tres redacciones del aviso (`rutina-cierre-cfg`). Un entreno
  que cruza la medianoche cuenta como dos, uno por fecha.
  **Recordatorio:** al guardar la última serie que tocaba (según el plan de hoy), no arranca el descanso y sale abajo una
  barra «Has hecho todo lo de hoy» con «Finalizar entrenamiento» y «Aún no» (vuelve a salir al recargar si el entreno
  sigue abierto; se puede desactivar en Perfil).
  **Entrenos antiguos sin cerrar:** si hay días pasados con anotaciones sin cerrar y sin `ult`, Perfil muestra la lista
  y un botón que los cierra con **duración estimada** (`estimado: true`, se ve como «≈ 40 min»): final = hora del último
  ejercicio apuntado + sus series restantes × ~4,3 min (grandes) o ~3,5 min (resto), medido en los entrenos cerrados a
  mano. No cambia ni borra ninguna anotación.
- **Estiramientos** (`estira.html`): sesiones guiadas por zonas del cuerpo con tiempos y dibujos. La mayoría de posturas son
  sobre esterilla (a cuatro apoyos, tumbado, sentado en el suelo) y de yoga, de 30 a 50 segundos cada una según la duración.
  Nunca repite una postura dentro de una sesión. Opcional y apagada de serie: una **voz** que dice el nombre de cada
  postura, cuándo cambiar de lado y el cierre (usa las voces en español del dispositivo, sin descargar nada y baja la
  música mientras habla). Se activa con su interruptor, que trae un botón «Probar la voz» y un selector de voz. La música es la tuya: se añade desde la propia app y se guarda solo en el
  dispositivo (no se sube a internet).

## Tus datos
Todo se guarda en el propio dispositivo (no hay servidor ni cuenta). El móvil y el ordenador son independientes.
**Ojo:** si quitas la app de la pantalla de inicio y la vuelves a añadir, la nueva empieza vacía (iOS guarda los datos de
cada instalación por separado). No hace falta reinstalarla para actualizar: se actualiza sola al abrirla con internet.
Por si acaso, en **Gimnasio → Perfil → Código de historial** puedes **generar un código** (un texto largo con todo tu
historial, entrenamientos, medidas y perfil: formato `CUERPO1.` + copia comprimida), copiarlo y guardarlo en Notas; en la
app nueva se pega en el mismo apartado y «Restaurar historial» lo une a lo que haya, sin borrar ni duplicar nada. Cada vez
que se genera sale uno nuevo, y la app recuerda cuándo fue el último y cuántas anotaciones has añadido desde entonces.
El código no está cifrado: guárdalo donde guardarías tus notas privadas.
En **Gimnasio → Perfil → Copia de seguridad** puedes descargar tus datos a un archivo e importarlos en otro dispositivo.
Hazlo de vez en cuando: si se borran los datos del navegador, se pierden.

## Ponerla en el iPhone
1. Abre la dirección de la app en **Safari**.
2. Compartir → **Añadir a pantalla de inicio** (deja marcada "Abrir como app web").
3. Ábrela una vez con internet: se guarda todo y después funciona sin conexión.

## Probar rápido (Estiramientos)
Añade `?rapido` a la dirección de `estira.html` y todo va 10 veces más deprisa.

## Archivos
- `index.html`: pantalla de inicio con las dos opciones.
- `gimnasio.html`, `gimnasio.css`, `gimnasio.js`: el gimnasio.
- `estira.html`, `styles.css`, `app.js`, `audio.js`, `data.js`: estiramientos (`audio.js` guarda y reproduce tu música).
- `sw.js`, `registro-sw.js`, `manifest.webmanifest`, `icons/`: instalación y modo sin conexión.
  Si cambias archivos de la app, sube el número de `CACHE` en `sw.js` para que se vuelvan a guardar.
- `img/`: dibujos de las posturas.

## Música incluida y créditos
La app trae dos packs de música relajante que se descargan al dispositivo con su botón «Añadir este pack»
(Estiramientos → Mi música): «Piano y meditación» (7 piezas cortas, unos 55 minutos, 96 kbps) y «Zen largo»
(8 piezas largas de flauta, arpa, lluvia y fondos suaves, 80 kbps). Los packs se definen en `PACKS_MUSICA` y
`MUSICA_INCLUIDA` (campo `grupo`) de `data.js`. Son de **Kevin MacLeod (incompetech.com)**, licencia
**Creative Commons: By Attribution 4.0** (http://creativecommons.org/licenses/by/4.0/). Se ajustaron el volumen y el peso.
Están en `musica/` y los créditos en `musica/CREDITOS.txt`. Las canciones que añadas tú no se suben a ningún sitio.
