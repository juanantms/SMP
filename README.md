# ⚡ Sistemas con Microprocesadores

**Grado en Ingeniería Informática · Universidad de Granada · Curso 2023**

![Arduino](https://img.shields.io/badge/Arduino-00878F?logo=arduino&logoColor=white)
![C](https://img.shields.io/badge/C-A8B9CC?logo=c&logoColor=black)

Prácticas de programación de microcontroladores con Arduino y un proyecto final: **un robot de sumo autónomo**.

## 🏎️ Proyecto final · Robot "Rayo McQueen"

<div align="center">
<img src="https://github.com/juanantms/SMP/assets/156519758/da72e6a0-a0ac-4bf0-915a-340c63036e30" width="420" alt="Robot de sumo Rayo McQueen">
</div>

Robot de sumo diseñado y montado en pareja con Pablo Huertas Arroyo. Su objetivo es encontrar al rival y empujarlo fuera del tatami sin salirse él.

**Hardware**

- Arduino UNO con chasis propio, dos servomotores y batería.
- **Puente H** para controlar el sentido y la velocidad de las ruedas.
- **Sensor de ultrasonidos** para detectar al rival.
- **Dos sensores de infrarrojos**, delantero y trasero, para detectar el borde negro del tatami.

**Comportamiento**

- Si detecta el borde, retrocede y gira hacia un lado aleatorio para no salirse.
- Si el rival está a menos de 30 cm, avanza a por él. Si no, gira para buscarlo.

**Problemas que resolvimos:** cables de los infrarrojos que hacían contacto entre sí, un cortocircuito en el controlador del puente H y ruedas mal unidas a los servos, que acabamos sustituyendo.

📄 [Presentación del robot](PRESENTACION%20ROBOT%20SMP.pdf) · [Código comentado](CodigoRobotSMP.pdf)

## 📚 Prácticas

Seis prácticas de programación del Arduino UNO, de lo básico al acceso directo a registros: pulsadores y contadores, comunicación I2C, pantalla LCD y ultrasonidos, PWM e interrupciones con un codificador y, en la última, programación en C sobre los registros del AVR sin las librerías de Arduino.

| | | | | | |
| --- | --- | --- | --- | --- | --- |
| [P1](P1_SMP.pdf) | [P2](P2_SMP.pdf) | [P3](P3_SMP.pdf) | [P4](P4_SMP.pdf) | [P5](P5_SMP.pdf) | [P6](P6_SMP.pdf) |
