Tanda Doloreña - ahorro rotativo vecinal con TDD

App Flutter que lleva el control de una tanda entre vecinos de Dolores Hidalgo: quién ya aportó en la ronda, cuándo se puede cerrar y a quién le toca recibir el dinero, con animaciones al entregar el turno. Construida con TDD (Rojo, Verde, Refactor) siguiendo el Manual paso a paso con TDD - Tanda Doloreña.

Reglas protegidas con pruebas: cada vecino aporta máximo una vez por ronda, solo aportan participantes reales, la ronda se cierra solo cuando todos aportaron, el turno sigue el orden acordado y al terminar ya no se aceptan aportaciones.


APK

Lista para instalar: apk/TandaDolorena.apk (43.6 MB)

Salida de Flutter: build/app/outputs/flutter-apk/app-release.apk

Para compilarla:

flutter build apk --release --target-platform android-arm64

El APK es para teléfonos arm64 (prácticamente todos los Android de los últimos años). Para instalar: copia el .apk al teléfono, ábrelo y acepta instalar apps de origen desconocido.


Estructura

lib/modelos/: participante, tanda, cierre_ronda (Dart puro).

lib/logica/: servicio_tanda, resultado_aportacion, resultado_cierre.

lib/presentation/: tanda_screen.dart (dibuja la tanda y le pregunta a ServicioTanda).

lib/main.dart: el arranque de la app.

test/servicio_tanda_test.dart: rondas del manual e integración.


Evidencia del ciclo TDD

1. Rojo: las pruebas se escriben primero y fallan.

Las pruebas de test/ se escribieron antes que el código. flutter test falla porque lib/modelos/... y lib/logica/... todavía no existen.

2. Verde: las 11 pruebas pasan.

Las 11 pruebas del proyecto pasan tras completar el ciclo de desarrollo (ver la sección Pruebas de escritorio).

3. Refactor: lo que queda por limpiar.

flutter analyze no marca errores, solo avisos de estilo en la pantalla copiada del manual: textos unidos con + en lugar de interpolación y el import de package:flutter/material.dart, que en esta versión de Flutter se recomienda cambiar por package:material_ui/material_ui.dart.

4. Compilación del APK.

El APK de liberación se compila en modo release para android-arm64.


Qué cubren las pruebas

Aportaciones: registrar una aportación, rechazar la repetida y rechazar a quien no es participante.

Cierre de ronda: puedeCerrarRonda, entregar el turno al beneficiario y avanzar, no cerrar si falta alguien.

Fin de la tanda: haTerminado, y no aceptar aportaciones después de terminar.

Integración: 3 vecinas completan una tanda de principio a fin.

Correr las pruebas:

flutter test


Pruebas de escritorio

Se corrieron en Visual Studio Code con el comando flutter test. Cada captura muestra el archivo de prueba abierto y, en la terminal, el nombre de cada prueba y el resultado. En total son 11 pruebas y todas pasan.

1. servicio_tanda_test.dart (11 pruebas): aportaciones, cierre de ronda, fin de la tanda y la simulación completa de 3 vecinas.

![](capturas/prueba_01_servicio_tanda_test.png)

2. Todas las pruebas juntas (flutter test): 11 pruebas, todas pasan.

![](capturas/prueba_02_todas_las_pruebas.png)


Capturas de la app

Tomadas en un teléfono físico con el APK instalado.

Inicio (ronda 1)

![](capturas/app_01_inicio.png)

Vecinos aportando

![](capturas/app_02_aportando.png)

Turno entregado (animación)

![](capturas/app_03_turno_entregado.png)

Ronda 2 (turno de Beto)

![](capturas/app_04_ronda2.png)

Error: cerrar con faltantes

![](capturas/app_06_error_faltan_aportaciones.png)


Qué probar en la app

Aportar: toca "Aportar" en un vecino. Resultado: el botón cambia a "Aporto" y sube la barra.

Cerrar incompleta: toca "Cerrar ronda y entregar turno" con alguien sin aportar. Resultado: aviso "Todavia faltan vecinos por aportar."

Entregar turno: aportan los 4 y cierras. Resultado: diálogo animado "Le toco a Ana esta ronda!".

Orden: repite las rondas. Resultado: Ana, Beto, Carla y Diego, en ese orden.


Cómo correr el proyecto

flutter pub get

flutter test

flutter run
