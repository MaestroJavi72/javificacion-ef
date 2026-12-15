# Javificación EF — web de Educación Física de Javi (5ºA y 6ºA)

Javi es maestro especialista de Educación Física. Desde diciembre de 2026 está en un colegio nuevo con **5ºA y 6ºA**, solo EF. Esta web es la versión EF de su Javificación anterior (repo privado `MaestroJavi72/sobres`, que era de otro colegio: no copiar de allí datos de alumnos). Se publica con **GitHub Pages** en `https://maestrojavi72.github.io/javificacion-ef/`. Todo en español, para la pizarra digital.

Cada módulo es una carpeta con su `index.html` autocontenido, sin build, que carga `comun/javi.js`. Para cambiar algo: editar, probar en local (launch config «javificacion-ef», puerto 8766, en `Desktop/CLAUDE/.claude/launch.json`; en localhost no se envía nada a la Hoja) y subir a `main` **solo cuando Javi lo diga**.

## Privacidad (decisión de Javi, 14/12/2026)
- Los alumnos van por **apodo** (y número de lista en `num`), nunca por su nombre real. En pantalla salen como «nº · apodo» con `JAVI.conNum(nombre, grupo)` (15/12/2026); es solo para mostrar: en la Hoja, localStorage y los `value` de los select va siempre el apodo. La web y la Hoja son públicas.
- El apodo es la clave en la Hoja: no cambiarlo cuando ya tenga puntos (el panel del profe guarda el nombre anterior en `antes`).
- No poner el nombre del colegio ni apellidos.

## Qué hay
| Ruta | Para qué |
|---|---|
| `index.html` | Portada: puertas **Educación Física** (5ºA · 6ºA, con el mundo del trimestre) y **Planificación** (con `?profe`); bloque **Hoy** según `data/horario.json`. |
| `ef/` | Coevaluación, la clase y **Mercader de EF** (cartas). |
| `boveda/` | Autoevaluación de la clase, galeones de todos y recompensas de clase. |
| `sorteos/` | Responsable del día y capitanes (sin repetir). |
| `sesion/` | Sesión por fases y Ruleta de preguntas. |
| `ef/teoria/` | Teoría de EF para días de lluvia (`data/ef-teoria.json`; 8 temas reescritos para 5º-6º el 14/12/2026 siguiendo el Plan Lector del cole (Instrucciones de 21/6/2023): ANTES preguntas + palabras clave, DURANTE lectura en voz alta por párrafos (con «¿Quién lee?») y a veces tabla/etiqueta, DESPUÉS comprensión literal/inferencial/crítica + debate; cada pregunta de la prueba lleva `nivel` L/I/C), notas por criterio de 5º/6º. |
| `ef/aula.html`, `ef/azucar.html`, `ef/tiempo.html` | EF en el aula, experimento del azúcar, tiempo para bajar (30 min). |
| `sda/?id=maleficio-ef` | SA «El Maleficio de la Discordia» (hecha para 3º-4º; sin programar en el horario: `grupos: []` en `data/sda/indice.json`). |
| `planificacion/`, `resumen/`, `profe/` | Planificación (solo EF), resumen de la semana, panel del profe (alumnos, mundo, enlaces). |
| `comun/` | `javi.js` (datos, alumnos, temas, código para guardar), `cierre.js` (cierre fuera de horario, L-V 8-14, con contraseña; `CERRADA_HASTA_AVISO` en cierre.js y javi.js cierra a todas horas), `musica.js`, `efectos.js`, `fiesta.js`. |

## Datos
- Formulario «Javificación EF 5º-6º · Registro» (escribir) + Hoja «Javificación EF 5º-6º · Hoja» publicada como CSV (leer). Las direcciones están en `comun/javi.js`, `ef/index.html` y `boveda/index.html`. Mismas columnas que antes: Alumno, Accion, CartaId, Tipo, Carta.
- Claves de localStorage con prefijo `jef-` (el dominio maestrojavi72.github.io lo comparten todas sus webs).
- `data/alumnos.json`: 5ºA y 6ºA (`sistema: ef`). `data/criterios.json`: EF 3er ciclo, textos `"5"` y `"6"`. `data/horario.json`: **pendiente** (Javi tiene que pasar su horario).

## Reglas del juego (como en la Javificación anterior, con estos cambios)
- **Poco tiempo con ellos (Javi, 14/12/2026): recompensas baratas y con ofertas.** Cartas de EF y recompensas de la Bóveda a la **mitad de precio**; niveles a la mitad de puntos (0,2,3,5,8,11,14,18,23,28,33,39,45).
- **Ofertas en el Mercader de EF:** 🏷️ *oferta del día* (una carta por día y clase, −1, mínimo 1) y ⚡ *oferta relámpago* (botón del profe: una carta al azar a mitad de precio durante 5/10/15 min con cuenta atrás; se guarda en el aparato, `localStorage oferta-rel|clase`). La compra cobra el precio con oferta.
- Multiverso por trimestre: Harry Potter (sept-dic) → Vengadores (ene-mar) → Pokémon (abr-jun).
- Coevaluación: 1 ficha por sesión (+1/−1), máx. 3 positivas y 3 negativas recibidas al día; Compi del día (+2) lo elige el profe. Ser responsable o capitán no da puntos.
- Bóveda: la clase puntúa de 1 a 10 sus ítems; la media redondeada son los galeones de la clase; una vez al día.
- Ruleta: acierto +1, fallo no resta, máximo un rebote.
- Las cartas de EF son originales; no usar personajes ni logotipos con derechos.
