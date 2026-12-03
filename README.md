# Nieves 2048

## 📸 Capturas de las pruebas (ciclo rojo → verde)

🔴 **Rojo**: se escribe la prueba y falla. 🟢 **Verde**: se escribe el mínimo código y pasa.

### RONDA 1 — Compactar una fila (quitar los huecos)

**🔴 Rojo** — `test/motor_2048_test.dart`

![🔴 Rojo test/motor_2048_test.dart](./img/01_rojo_motor_2048_test.png)

**🟢 Verde** — `lib/logica/motor_2048.dart`

![🟢 Verde lib/logica/motor_2048.dart](./img/02_verde_motor_2048.png)

### RONDA 2 — Fusionar pares adyacentes iguales

**🔴 Rojo** — `test/motor_2048_test.dart`

![🔴 Rojo test/motor_2048_test.dart](./img/03_rojo_motor_2048_test.png)

**🟢 Verde** — `lib/logica/motor_2048.dart`

![🟢 Verde lib/logica/motor_2048.dart](./img/04_verde_motor_2048.png)

### RONDA 3 — Mover una fila completa hacia la izquierda

**🔴 Rojo** — `test/motor_2048_test.dart`

![🔴 Rojo test/motor_2048_test.dart](./img/05_rojo_motor_2048_test.png)

**🟢 Verde** — `lib/logica/motor_2048.dart`

![🟢 Verde lib/logica/motor_2048.dart](./img/06_verde_motor_2048.png)

### RONDA 4 — Mover la cuadrícula completa hacia la izquierda

**🔴 Rojo** — `test/grid_test.dart`

![🔴 Rojo test/grid_test.dart](./img/07_rojo_grid_test.png)

**🟢 Verde** — `lib/logica/grid.dart`

![🟢 Verde lib/logica/grid.dart](./img/08_verde_grid.png)

### RONDA 5 — Mover hacia la derecha (reutilizando la lógica base)

**🔴 Rojo** — `test/grid_test.dart`

![🔴 Rojo test/grid_test.dart](./img/09_rojo_grid_test.png)

**🟢 Verde** — `lib/logica/grid.dart`

![🟢 Verde lib/logica/grid.dart](./img/10_verde_grid.png)

### RONDA 6 — Mover arriba y abajo (transponer la cuadrícula)

**🔴 Rojo** — `test/grid_test.dart`

![🔴 Rojo test/grid_test.dart](./img/11_rojo_grid_test.png)

**🟢 Verde** — `lib/logica/grid.dart`

![🟢 Verde lib/logica/grid.dart](./img/12_verde_grid.png)

### RONDA 7 — Agregar una ficha nueva al azar

**🔴 Rojo** — `test/grid_test.dart`

![🔴 Rojo test/grid_test.dart](./img/13_rojo_grid_test.png)

**🟢 Verde** — `lib/logica/grid.dart`

![🟢 Verde lib/logica/grid.dart](./img/14_verde_grid.png)

### RONDA 8 — Detectar si ya no hay movimientos posibles

**🔴 Rojo** — `test/grid_test.dart`

![🔴 Rojo test/grid_test.dart](./img/15_rojo_grid_test.png)

**🟢 Verde** — `lib/logica/grid.dart`

![🟢 Verde lib/logica/grid.dart](./img/16_verde_grid.png)

### RONDA 9 — Detectar la victoria

**🔴 Rojo** — `test/grid_test.dart`

![🔴 Rojo test/grid_test.dart](./img/17_rojo_grid_test.png)

**🟢 Verde** — `lib/logica/grid.dart`

![🟢 Verde lib/logica/grid.dart](./img/18_verde_grid.png)

### RONDA 10 — MotorJuego: integrar todo (puntaje, turnos, victoria/derrota)

**🔴 Rojo** — `test/motor_juego_test.dart`

![🔴 Rojo test/motor_juego_test.dart](./img/19_rojo_motor_juego_test.png)

**🟢 Verde** — `lib/logica/motor_juego.dart`

![🟢 Verde lib/logica/motor_juego.dart](./img/20_verde_motor_juego.png)

### 5. La interfaz gráfica: degradados de color y animaciones

**📷** — `lib/main.dart`

![📷 lib/main.dart](./img/21_captura_main.png)
