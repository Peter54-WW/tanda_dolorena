Tanda Doloreña - ahorro rotativo vecinal con TDD

App Flutter que lleva el control de una tanda entre vecinos de Dolores Hidalgo: quién ya aportó en la ronda, cuándo se puede cerrar y a quién le toca recibir el dinero, con animaciones al entregar el turno. Construida con TDD (Rojo, Verde, Refactor) siguiendo el Manual paso a paso con TDD - Tanda Doloreña.

Reglas protegidas con pruebas: cada vecino aporta máximo una vez por ronda, solo aportan participantes reales, la ronda se cierra solo cuando todos aportaron, el turno sigue el orden acordado y al terminar ya no se aceptan aportaciones.

Reto del manual: barajar el orden de turnos antes de empezar.


APK

Lista para instalar: apk/TandaDolorena.apk (43.6 MB)

Salida de Flutter: build/app/outputs/flutter-apk/app-release.apk

Para compilarla:

flutter build apk --release --target-platform android-arm64

El APK es para teléfonos arm64 (prácticamente todos los Android de los últimos años). Para instalar: copia el .apk al teléfono, ábrelo y acepta instalar apps de origen desconocido.


Estructura

lib/modelos/: participante, tanda, cierre_ronda (Dart puro).

lib/logica/: servicio_tanda, resultado_aportacion, resultado_cierre.

lib/presentation/: tanda_screen.dart (solo dibuja y le pregunta a ServicioTanda).

lib/main.dart: el arranque de la app.

test/servicio_tanda_test.dart: rondas 1 a 7, reto de barajar e integración.

test/tanda_screen_test.dart: pruebas de widget.


Evidencia del ciclo TDD

1. Rojo: las pruebas se escriben primero y fallan.

Las pruebas de test/ se escribieron antes que el código. flutter test falla porque lib/modelos/... y lib/logica/... todavía no existen.

![](capturas/error_01_rojo_no_compila.png)



2. Error real atrapado por una prueba.

La pantalla se escribió tal cual el manual. Para saber quién tiene el turno, el manual hace:

final esTurnoActual = _tanda.ordenTurnos[_tanda.turnoActual] == participante.id;

Después de entregar el último turno, turnoActual vale 4 y la lista solo tiene índices 0 a 3. La prueba de widget "la pantalla no truena cuando la tanda termina" juega las 4 rondas completas y atrapó el RangeError (en el teléfono habría salido la pantalla roja de error).


Corrección: la pantalla ya no indexa la lista; le pregunta al servicio, que devuelve null cuando la tanda terminó (con su propia prueba de dominio):

Participante? beneficiarioActual() {
  if (haTerminado()) return null;
  final id = tanda.ordenTurnos[tanda.turnoActual];
  return tanda.participantes.firstWhere((p) => p.id == id);
}

final esTurnoActual = beneficiario?.id == participante.id;

Además, al terminar se muestra "Tanda terminada", se deshabilitan los botones y cerrarRondaYAvanzar() devuelve ResultadoCierre.tandaYaTermino (en el manual ese valor existía pero nunca se usaba).

3. Refactor: limpiar sin romper nada.

Las condiciones de registrarAportacion() se nombraron como reglas de negocio (Ronda 8) y flutter analyze quedó sin avisos.


4. Verde: las 21 pruebas pasan.

Las 21 pruebas del proyecto pasan tras completar el ciclo de desarrollo y correcciones.


5. Compilación del APK.

El APK de liberación se compila en modo release para android-arm64.


Qué cubren las pruebas

Aportaciones: registrar, rechazar la repetida, rechazar a quien no es participante (sin modificar la ronda).

Cierre de ronda: puedeCerrarRonda, beneficiario según el orden acordado (no por quién aportó primero), no cerrar con faltantes, monto = aportación por número de participantes.

Fin de la tanda: haTerminado, no aceptar aportaciones ni cierres después, beneficiarioActual = null.

Reto barajar: el orden barajado conserva a todos una sola vez; no se puede barajar una tanda iniciada.

Integración: 3 vecinas completan la tanda; beneficiarios p1, p2, p3.

Pantalla: ronda 1 de 4, aviso de faltantes, revelación animada del beneficiario, no truena al terminar.

Correr las pruebas:

flutter test


Pruebas de escritorio

Se corrieron en Visual Studio Code con el comando flutter test. Cada captura muestra el archivo de prueba abierto y, en la terminal, el nombre de cada prueba y el resultado.

1. servicio_tanda_test.dart: aportaciones, cierre de ronda, fin de la tanda y la simulación completa de 3 vecinas.

![](capturas/01_servicio_tanda_test.png)

2. Todas las pruebas juntas (flutter test).

![](capturas/02_todas_las_pruebas.png)


Capturas de la app

Tomadas en un teléfono físico con el APK instalado.

Vecinos aportando

![](capturas/app_02_aportando.png)

Vecinos aportando (3 de 4)

![](capturas/app_02_aportando_alt_3de4.png)

Turno entregado (animación)

![](capturas/app_03_turno_entregado.png)

Ronda 2 (turno de Beto)

![](capturas/app_04_ronda2.png)

Tanda terminada

![](capturas/app_05_tanda_terminada.png)

Error: cerrar con faltantes

![](capturas/app_06_error_faltan_aportaciones.png)


Qué probar en la app

Aportar: toca "Aportar" en un vecino. Resultado: el botón cambia a "Aporto" y sube la barra.

Cerrar incompleta: toca "Cerrar ronda" con alguien sin aportar. Resultado: aviso "Todavia faltan vecinos por aportar."

Entregar turno: aportan los 4 y cierras. Resultado: diálogo animado "Le toco a Ana esta ronda!".

Orden: repite las rondas. Resultado: Ana, Beto, Carla y Diego, en ese orden.

Fin: después de la ronda 4. Resultado: "Tanda terminada" y botones deshabilitados.


Cómo correr el proyecto

flutter pub get

flutter test

flutter run
