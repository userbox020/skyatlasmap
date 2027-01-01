# SkyAtlas Map: guía para explorar el cielo desde el móvil

[Volver a la presentación del proyecto](../README.md)

Tu ubicación y la hora determinan **qué hay por encima del horizonte**. Los sensores del móvil indican **hacia dónde apuntas**. También puedes explorar el mapa a mano, sin brújula ni cámara.

> **Seguridad al observar el Sol:** Nunca mires directamente al Sol. No apuntes hacia él con prismáticos, telescopios ni cámaras sin la protección solar adecuada para cada instrumento. Nunca uses el Sol para alinear el mapa. La imagen superpuesta de realidad aumentada (RA) no protege la vista.

## 1. Primeros pasos en el móvil

Abre [SkyAtlas Map](https://skyatlasmap.web.app/) y toca **Abrir mapa**. Para activar el seguimiento automático, permite el acceso a la ubicación y a los sensores de movimiento. Apunta al cielo con la parte trasera del móvil y busca en la pantalla las estrellas brillantes que ves.

Puedes seguir usando el navegador o tocar **Instalar app** en la página de inicio. Si el navegador no te ofrece la instalación automáticamente:

- **Android:** En Chrome, abre el menú **⋮** y elige **Instalar y crear acceso directo**, **Instalar aplicación** o **Añadir a pantalla de inicio**, según la versión. Confirma la instalación.
- **iPhone:** En Safari, toca **Compartir → Añadir a pantalla de inicio**. Activa **Abrir como app web** si aparece esa opción y toca **Añadir**.

**Comprueba el nombre del lugar.** Si ves Greenwich con la indicación *Ubicación de ejemplo*, no es una posición obtenida por GPS. Toca el nombre para elegir **Usar mi ubicación**, buscar una ciudad o introducir coordenadas en grados decimales. El norte y el este son positivos; el sur y el oeste, negativos. En el ordenador puedes guardar el lugar en el propio dispositivo.

En el móvil, **≈** indica la ciudad más cercana del catálogo en un radio de 30 km de la ubicación detectada automáticamente. El mapa usa tu posición, no el centro de la ciudad.

Si el móvil proporciona la altitud, el mapa la usa. Es una medida aproximada respecto al elipsoide WGS84 y puede diferir de la altitud sobre el nivel medio del mar. Sin ese dato, el mapa usa 0 m, aunque aparezca **≈**. Si eliges una ciudad, el mapa usa la altitud aproximada de GeoNames o una estimación del terreno (DEM), según los datos disponibles.

Vuelve a tocar el nombre del lugar para introducir o corregir la altitud en metros. Puedes usar valores negativos o dejar el campo en blanco para indicar 0 m. Aplica los cambios al mapa.

## 2. Buscar un objeto y seguirlo

Arrastra el mapa para explorarlo a mano y toca **Brújula** para reanudar el seguimiento. Con el teclado, usa las flechas y mantén pulsada la tecla **Mayús** para avanzar en pasos más pequeños. Para cambiar el zoom, junta o separa dos dedos, gira la rueda del ratón o usa **+ / −**. Toca el valor del zoom o pulsa **0** para restablecerlo.

Prueba **Buscar → M31** (la galaxia de Andrómeda, también llamada **NGC 224**). Puedes introducir nombres, números de estrellas del catálogo Hipparcos (HIP), números Messier (M) y designaciones NGC.

1. Abre un resultado o toca un símbolo del mapa para consultar la dirección, la altura y, si hay datos, el brillo o la distancia.
2. Toca el marcador para guardar el objeto en **Favoritos** en este dispositivo. Si la sincronización está disponible, puedes iniciar sesión para usarla.
3. Elige **Localizar en el cielo**. En la vista manual, el mapa gira hacia el objetivo. Con el seguimiento activo, sigue el indicador de dirección. Una altura negativa significa que el objeto está por debajo del horizonte.

Los ángulos que ves corresponden **al objetivo seleccionado**. Quita la selección para consultar hacia dónde apuntas.

## 3. Planificar una noche o cambiar la hora

Abre **Observar → El cielo de esta noche → Destacados**. Fíjate en la hora de observación. Si aún es de día, el planificador elige una hora después de que el Sol descienda a −12°, o el momento en que alcance su punto más bajo si eso ocurre antes. Sugiere hasta seis objetivos a 10° de altura como mínimo: planetas, estrellas con nombre y, si el cielo está más oscuro, objetos de cielo profundo. En cada grupo da prioridad a los más altos y brillantes.

- **Viaje en el tiempo:** En **Observar**, adelanta una hora y elige **Aplicar al mapa** para ver cómo se desplaza M31. Las horas se muestran en **la zona horaria de tu dispositivo**, incluso si eliges una ciudad lejana. Toca **En vivo** para volver a la hora actual.
- **Mi noche:** Elige el equipo y la duración, decide si quieres dar prioridad a tus favoritos y consulta las paradas en el mapa. Las **Visitas guiadas** solo incluyen paradas a 15° de altura como mínimo y ajustan la hora del mapa a medida que avanzas.
- **Próximos eventos:** Elige una hora para ver cómo estará el cielo o toca la campana para crear un recordatorio. Los avisos requieren que la app esté abierta y pueden retrasarse en segundo plano. Para recibirlos con la app cerrada, importa el archivo `.ics` en tu calendario.
- **Asistente del cielo:** Pregunta «¿Dónde está Júpiter?». Las respuestas se basan en el lugar y la hora del mapa al abrir el asistente. Las preguntas escritas y los cálculos se quedan en el dispositivo. Las explicaciones opcionales con IA pueden requerir una descarga grande y contener errores.

## 4. De las coordenadas del catálogo a la dirección en el cielo

La **ascensión recta (AR)** y la **declinación** son parecidas a la longitud y la latitud, pero en el cielo. La AR aumenta hacia el este: 24 horas equivalen a 360°, así que 6 horas equivalen a 90°. La declinación va de −90° a +90° con respecto al ecuador celeste.

Las posiciones de las estrellas, las líneas de las constelaciones y los objetos de cielo profundo se expresan en grados en el sistema de referencia **J2000**. Astronomy Engine transforma esas direcciones para tu lugar y hora teniendo en cuenta la rotación terrestre y los lentos cambios de orientación y oscilaciones del eje de la Tierra (precesión y nutación). El mapa no extrapola el movimiento de cada estrella por el espacio, lo que limita la precisión al retroceder o avanzar varios siglos.

El mapa usa la altitud del lugar en metros para calcular las posiciones desde tu punto de observación. No tiene en cuenta cómo el relieve y los edificios ocultan el horizonte.

La **altura** de un astro es un ángulo: 0° en el horizonte geométrico y 90° justo sobre tu cabeza. El **acimut** aumenta hacia el este a partir del norte geográfico: este 90°, sur 180°, oeste 270°.

**Ejemplo:** Imagina que estás a 40° de latitud norte y que las coordenadas de una estrella para esa fecha son AR 6 h y declinación +10°. Cuando la hora sidérea local (la AR que pasa por tu meridiano) llega a 6 h, el ángulo horario de la estrella es 6 h − 6 h = 0. En ese paso superior por el meridiano, la estrella está justo al sur, con un acimut de **180°** y una altura de **90° − |40° − 10°| = 60°**.

Si descompones una dirección en sus componentes hacia el este, el norte y arriba, la altura es `atan2(arriba, √(este² + norte²))` y el acimut es `atan2(este, norte)`. Convierte ambos ángulos a grados y ajusta el acimut al intervalo de 0 a 360°. En el cenit, justo sobre tu cabeza, el acimut no está definido.

## 5. Por qué el mapa y la cámara se ven distintos

Al igual que una cámara, el mapa proyecta las direcciones sobre una pantalla plana. La distancia horizontal al centro es la escala focal multiplicada por `derecha / adelante`. Al duplicar el zoom normal del mapa, se duplica esa distancia y ves una porción menor del cielo.

En **Ajustes del cielo → Perspectiva con brújula**, la opción **Natural** empieza en 2,25× y **Amplia** en 1×. La opción **Personalizada** usa la medida del lado corto de la pantalla y la distancia entre tus ojos y la pantalla. Las vistas simuladas de prismáticos y telescopio parten de 7° y 1,5°, respectivamente. Muestran el encuadre, no el nivel de detalle que permite distinguir un instrumento concreto.

La **Cámara RA** superpone las posiciones previstas al vídeo en directo; no identifica estrellas en la imagen. Usa el campo visual de la cámara y tiene en cuenta el recorte de la imagen. Si el centro coincide, pero los símbolos quedan demasiado separados cerca de los bordes, aumenta el **Campo visual de la cámara**. Desactiva la RA para usar el zoom del mapa o simular instrumentos ópticos.

## 6. Brújula, movimiento y norte geográfico

El navegador indica la orientación del dispositivo. SkyAtlas Map calcula hacia dónde apunta la cámara trasera teniendo en cuenta la inclinación y el giro de la pantalla. El suavizado adaptativo reduce las vibraciones. En Android, si la lectura del norte se queda fija durante un giro, **Brújula + movimiento** puede combinar el movimiento relativo con una lectura anterior del norte. El giroscopio permite seguir un giro, pero no determina el norte por sí solo y puede acumular errores.

En **Referencia de la brújula → Automática**, la app interpreta como magnéticos los rumbos de la brújula de WebKit y las lecturas absolutas de Chromium en Android. Para convertirlos en rumbos geográficos, suma la declinación magnética local. Por ejemplo, 85° de rumbo magnético más 5° de declinación este dan 90° de rumbo geográfico. El modelo WMM2025 usa la fecha real, no la del viaje en el tiempo. Solo se aplica en 2025–2029 y donde la componente horizontal del campo magnético es suficiente. Elige **Norte geográfico** si tu dispositivo ya corrige el rumbo.

**Para alinear el mapa:** Vuelve a la hora actual, indica tu ubicación y activa la brújula. En **Ajustes del cielo → Calibración del rumbo**, elige la Luna o una estrella brillante de la lista y toca **Apuntar en el mapa**. Centra el *objeto real*, mantén el móvil quieto y toca **Alinear**. Esto sustituye la corrección de rumbo anterior. No soluciona un bloqueo del sensor ni una escala incorrecta de la cámara.

## 7. Interpretar el pronóstico y el índice de observación

Abre **Clima → Obtener pronóstico** para pedir a Open-Meteo el pronóstico de tres días. La solicitud envía la latitud y la longitud redondeadas a 0,1°. Los resultados se conservan en memoria y se reutilizan durante un máximo de una hora. Toca una hora para comparar las condiciones. El índice usa el pronóstico de la hora más cercana si la diferencia no supera los 30 minutos; en caso contrario, excluye los datos meteorológicos.

**El índice indica si las condiciones favorecen la observación, no la probabilidad de que el cielo esté despejado.** Multiplica entre sí los siguientes factores, multiplica el producto por 100 y redondea el resultado. Limita cada proporción al intervalo de 0 a 1.

- **Oscuridad:** Divide por 18° los grados que el Sol ha descendido bajo el horizonte y eleva el resultado al cuadrado. De día el factor vale cero; a −9° vale 0,25 y a −18° o menos vale 1.
- **Luna:** Multiplica la fracción iluminada por la raíz cuadrada del seno de la altura lunar. Si la Luna está bajo el horizonte, usa cero. Redondea este impacto al punto porcentual más cercano. El factor es `1 − 0,65 × impacto`, con el impacto expresado como fracción.
- **Luz artificial:** Cuando haya datos, multiplica por `1 − 0,75 × índice de luz local`, con un índice de 0 a 1. Las imágenes de Black Marble 2016 de la NASA sirven de referencia, no son una medición actual ni una clasificación en la escala de Bortle.
- **Clima:** Multiplica por la fracción de cielo despejado y por `1 − 0,6 × probabilidad de lluvia`. Si la visibilidad es inferior a 15 km, multiplica también por la visibilidad dividida por 15 km. La humedad entre el 75 % y el 100 % reduce el índice hasta un 20 % y el viento entre 15 y 50 km/h, hasta un 30 %. Ambas reducciones son lineales.

Por ejemplo, con oscuridad total, la Luna bajo el horizonte, sin penalización por luz artificial, un 20 % de nubosidad, un 10 % de probabilidad de lluvia y sin otras penalizaciones, el índice es **100 × 0,80 × 0,94 = 75,2 → 75**.

**Mejores horas para observar** selecciona hasta tres horas con los índices más altos de las próximas 24 horas a partir de ahora y las muestra en orden cronológico. El Sol debe estar a −12° o más bajo, el índice debe ser como mínimo de 20 y ni la nubosidad ni la probabilidad de lluvia pueden llegar al 100 %.

## 8. Qué puedes saber con las predicciones

**Estrellas y cielo profundo.** Cuanto menor es la magnitud, más brillante es el objeto. Al ampliar el mapa aparecen estrellas más débiles. La luz del día, la luz lunar y el mayor espesor de atmósfera que atraviesa la luz cerca del horizonte reducen el contraste. La magnitud 3,4 de M31 suma la luz repartida por toda la galaxia, así que espera ver una mancha tenue. D3-Celestial, de Olaf Frohn, aporta estrellas y constelaciones; HYG v4.1, de David Nash, añade estrellas y distancias. Los datos de las ciudades proceden de GeoNames.

**Planetas y Luna.** Astronomy Engine calcula las posiciones para la fecha elegida desde tu lugar de observación, no desde el centro de la Tierra. Este desplazamiento aparente, llamado paralaje, importa sobre todo en el caso de la Luna por su cercanía. El porcentaje iluminado indica qué parte de su disco recibe luz. Las alturas del mapa no incluyen la refracción atmosférica. Para calcular la salida y la puesta del Sol y de la Luna se usa el borde superior del disco y se aplica una corrección atmosférica. No se tienen en cuenta montañas ni edificios.

**Eventos.** Las sugerencias para observar lluvias de meteoros tienen en cuenta el máximo anual previsto, la oscuridad y la altura del radiante, la dirección de la que parecen venir los meteoros. No predicen meteoros individuales. Las conjunciones planetarias de la lista corresponden a una misma longitud eclíptica y una separación de 6° como máximo, no necesariamente al momento de mayor acercamiento aparente. Los eclipses solares se buscan para tu ubicación. En los lunares se comprueba si la Luna está sobre tu horizonte en el momento del máximo.

**Satélites.** Están activados de forma predeterminada. Puedes activarlos o desactivarlos en **Observar**. Abre **El cielo de esta noche → Pasos de la ISS** para planificar una observación. Satellite.js calcula posiciones anteriores o posteriores a partir de los datos orbitales de CelesTrak. Si la diferencia con la hora de referencia de la órbita supera las 48 horas, las posiciones se marcan como basadas en datos antiguos; si supera los siete días, se omiten. La búsqueda de pasos de la ISS abarca hasta 72 horas. La estación debe estar totalmente iluminada por el Sol y a 10° de altura como mínimo, y el Sol, al menos 6° bajo tu horizonte. El brillo no está garantizado.

**Cometas, asteroides y Ceres.** Para el periodo 2025–2031 (UTC), el mapa estima las posiciones intermedias a partir de las posiciones y velocidades que proporciona Horizons (NASA/JPL). En **Actualizaciones orbitales** puedes obtener estimaciones recientes de Miriade, del IMCCE, sin enviar tu ubicación. El mapa convierte las posiciones respecto al centro de la Tierra en posiciones respecto a tu lugar de observación. El cálculo se hace en tu dispositivo. Un marcador indica la dirección prevista, no el brillo del cometa ni la longitud de su cola.

## 9. Uso sin conexión, privacidad y solución de problemas

Antes de viajar, carga el mapa con conexión a Internet y prueba el modo avión. El mapa guardado en caché y los cálculos integrados pueden funcionar sin conexión. Las fotos y las texturas de los globos pueden necesitar una primera carga con conexión. Para actualizar el pronóstico, descargar datos orbitales y sincronizar favoritos necesitas Internet.

Compartir datos de uso es opcional. La búsqueda por voz puede enviar audio al servicio de reconocimiento de voz del navegador. **Observar → Captura** exporta el mapa sin la imagen de la cámara, la etiqueta de ubicación ni las notas del diario.

- **¿El cielo no coincide?** Comprueba la ubicación y el reloj del dispositivo y toca **En vivo**. Compara la posición de un objeto brillante que esté bastante alto sobre el horizonte.
- **¿El seguimiento se ha quedado bloqueado?** Quita el objetivo y activa **Diagnóstico en el mapa**. Mantén el móvil en vertical apuntando al horizonte. Gira el cuerpo y el móvil un cuarto de vuelta a la derecha sin cambiar la inclinación. El acimut debería aumentar unos 90° (de 320° a 50°, por ejemplo). No basta con girar la pantalla para ponerla en horizontal. Si el cambio es correcto pero hay un desfase constante, revisa la alineación. Si apenas cambia, puede haber un problema con el sensor. Aléjate de objetos metálicos, quita las fundas magnéticas, comprueba los permisos de movimiento y desactiva y vuelve a activar la brújula.
- **¿La cámara no está disponible?** Comprueba el permiso de la cámara y cierra otras aplicaciones que la estén usando. La vista manual funciona incluso sin acceso a los sensores.

[Haz una pregunta](https://github.com/userbox020/skyatlasmap/issues/new?template=question-es.yml) o [informa de un error](https://github.com/userbox020/skyatlasmap/issues/new?template=bug-es.yml). GitHub requiere iniciar sesión y las publicaciones son **públicas**. Indica el modelo del dispositivo, el navegador y los pasos para reproducir el problema. Nunca compartas coordenadas ni información privada, tampoco en las capturas de pantalla.
