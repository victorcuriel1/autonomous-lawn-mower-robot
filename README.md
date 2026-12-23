# Robot cortacésped autónomo

> Robot móvil con ROS 2, visión artificial y aplicación móvil para el corte autónomo de césped.

| Materia o contexto | Año | Equipo | Plataforma |
|---|---|---|---|
| Robótica II | 2026 | 4 personas | Raspberry Pi 4 + ESP32 |

<p align="center">
  <img src="media/robot.jpg" alt="Robot cortacésped autónomo CaptainP" width="480">
</p>

## Descripción

Prototipo funcional de robot cortacésped, llamado *CaptainP*, que integra navegación, percepción del entorno, control de actuadores y supervisión remota.

El sistema separa las decisiones de alto nivel, que se ejecutan en una Raspberry Pi 4 con ROS 2, del control en tiempo real de motores y sensores, a cargo de un ESP32.

## Características principales

- Modos de navegación perimetral, por líneas paralelas, aleatorio y manual.
- Seguimiento GPS y cerco virtual definido desde la aplicación.
- Detección de pasto para habilitar el corte y detección de obstáculos por cámara.
- Aplicación móvil con control manual, mapa, sensores y video en vivo.
- Parada de emergencia y detección de inclinación, levantamiento y colisión.

## Arquitectura

```mermaid
flowchart LR
    APP[Aplicación Flutter] <-->|WebSocket| RPI[Raspberry Pi 4: ROS 2]
    CAM[Cámara] --> RPI
    GPS[GPS] --> RPI
    RPI <-->|Serial| ESP[ESP32: control de bajo nivel]
    ESP --> ACT[Tracción, cuchilla y trimmer]
    SEN[Ultrasonidos, IMU y batería] --> ESP
```

| Paquete ROS 2 | Función |
|---|---|
| `pkg_esp32_bridge` | Comunicación serial con el ESP32 |
| `pkg_navegacion` | Modos de navegación, cerco virtual y seguimiento GPS |
| `pkg_vision` | Cámara, detección de pasto y de obstáculos |
| `pkg_sensores` | GPS y finales de carrera |
| `pkg_actuadores` | Motores, cuchilla y buzzer |
| `pkg_bringup` | Inicio coordinado de los nodos |

## Tecnologías

| Área | Herramientas |
|---|---|
| Alto nivel | ROS 2, Python, rosbridge |
| Firmware | C++, Arduino, PlatformIO |
| Visión | YOLOv8, TensorFlow Lite, OpenCV, Roboflow |
| Aplicación | Flutter, Dart, OpenStreetMap |
| Hardware | Raspberry Pi 4, ESP32, GPS NEO-M8, MPU6050, HC-SR04, motor brushless |

## Estructura del repositorio

```text
autonomous-lawn-mower-robot/
├── app/                    Aplicación móvil (Flutter)
├── firmware/               Firmware modular del ESP32 (PlatformIO)
│   ├── include/
│   └── src/
├── raspberry-pi/           Nodos ROS 2
│   ├── pkg_actuadores/
│   ├── pkg_bringup/
│   ├── pkg_esp32_bridge/
│   ├── pkg_navegacion/
│   ├── pkg_sensores/
│   └── pkg_vision/
├── vision/
│   ├── models/             Modelos TensorFlow Lite
│   └── training-models/    Modelos entrenados (.pt)
├── docs/Project_Report.ipynb
└── media/
```

## Puesta en marcha

1. **Firmware:** abrir `firmware/` con PlatformIO y cargarlo al ESP32.
2. **Raspberry Pi:** integrar los nodos de `raspberry-pi/` en un workspace de ROS 2 e iniciarlos con `robot_bringup.launch.py`.
3. **Aplicación:** abrir `app/` con Flutter y configurar la IP del robot desde la pantalla de configuración.

## Resultados

- Prototipo de 420 × 480 mm y aproximadamente 7 kg, con tracción diferencial.
- Los cuatro modos de navegación se probaron sobre el robot real.
- La exportación de los modelos a TensorFlow Lite redujo la latencia de la visión en la Raspberry Pi.
- La detección de obstáculos por cámara se visualiza en la aplicación.

## Documentación

- [Informe completo del proyecto (Jupyter Notebook)](docs/Project_Report.ipynb)
- [Video de demostración de la aplicación](https://www.youtube.com/watch?v=RoeXswWy8GY)

## Autores

- Victor Gabriel Curiel Gonzalez
- Judith Giselle Jacquet Boschi
- Fabrizzio Sebastian Bianchini Morel
- Ximena Lujan Quenhan Riveros

Ingeniería Mecatrónica, Facultad de Ingeniería, Universidad Nacional de Asunción (FIUNA).

## Licencia

Distribuido bajo la licencia [MIT](LICENSE).
