<div align="center">
<img width="762" alt="FIUBA" src="https://github.com/Matias-J-Sanchez-Q/tdse-tf_2026-1erC_2-02/raw/main/Imagenes/logo-fiuba.png" />
</div>

*TA134 – Taller de Sistemas Embebidos*

# Memoria del Trabajo Final: Sistema de Monitoreo Ambiental y Seguridad para Smart House

## Autores

| **Apellido, Nombre**      | **Padrón** |
| ------------------------- | ---------- |
| Babi-Garcia, Jonathan    | 113704     |
| Baskaev, Tamerlan           | 113165     |
| Moyano, Juan Manuel    | 113613     |

*Docente:* Cruz, Juan Manuel  
*Tutor:* Lutenberg, Ariel  
*Fecha:* 2do cuatrimestre 2026  
*Curso y Grupo:* 01C-Cruz y 02

*Trabajo desarrollado en la Ciudad Autónoma de Buenos Aires, CABA.*

Código del proyecto: https://github.com/tbaskaev/tdse-tp-final_v1

---

</div>

# Índice General

- [Capítulo 1: Introducción general](#capítulo-1-introducción-general)
  - [1.1 Análisis de necesidad y objetivo](#11-análisis-de-necesidad-y-objetivo)
  - [1.2 Productos comparables disponibles](#12-productos-comparables-disponibles)
  - [1.3 Comparación con el prototipo desarrollado y alcance](#13-comparación-con-el-prototipo-desarrollado-y-alcance)
- [Capítulo 2: Introducción específica](#capítulo-2-introducción-específica)
  - [2.1 Requisitos del sistema](#21-requisitos-del-sistema)
  - [2.2 Casos de uso](#22-casos-de-uso)
  - [2.3 Descripción de módulos y tecnologías utilizadas](#23-descripción-de-módulos-y-tecnologías-utilizadas)
- [Capítulo 3: Diseño e implementación](#capítulo-3-diseño-e-implementación)
  - [3.1 Arquitectura de Hardware](#31-arquitectura-de-hardware)
  - [3.2 Diseño de Firmware (Máquinas de Estado)](#32-diseño-de-firmware-máquinas-de-estado)
  - [3.3 Esquema Eléctrico y Vistas de Cableado](#33-esquema-eléctrico-y-vistas-de-cableado)
  - [3.4 Aplicación Web](#34-aplicación-web)
- [Capítulo 4: Ensayos y resultados](#capítulo-4-ensayos-y-resultados)
- [Capítulo 5: Conclusiones](#capítulo-5-conclusiones)
- [Capítulo 6: Uso de herramientas de inteligencia artificial](#capítulo-6-uso-de-herramientas-de-inteligencia-artificial)
- [Capítulo 7: Bibliografía y referencias](#capítulo-7-bibliografía-y-referencias)

---

## Capítulo 1: Introducción general

### 1.1 Análisis de necesidad y objetivo

El objetivo del proyecto es diseñar e implementar un prototipo embebido de bajo costo para el monitoreo ambiental y seguridad en el hogar (*Smart House*), utilizando el microcontrolador STM32 como unidad central de procesamiento. Desde que el ser humano tuvo hogar, quiso asegurarse de tener las mejores condiciones posibles de ambiente. Con nuestro sistema, este sueño se realizará

El sistema adquiere señales de sensores comerciales de fácil acceso local: presencia de Gas, Dióxido de Carbono ($\text{CO}_2$), Temperatura y Humedad ambiente. Dispone de dos modos de operación definidos por la arquitectura del firmware:
1. **Modo NORMAL:** Muestreo continuo de sensores, envío de datos a una **web app propia** vía Bluetooth (módulo **HM-10**) y supervisión de umbrales para activación de alertas.
2. **Modo SET_UP:** Modo de configuración a través de la web app donde se permite ajustar:
   - La sensibilidad del Buzzer y LED para alertar (umbrales de disparo). El LED va a brillar y apagarse con PWM.
   - La variable asignada al Buzzer y LED (selección de cuál parámetro detona la alarma auditiva: Gas, $\text{CO}_2$, Temperatura, Humedad).
3. **Modo FALLA**: Al detectarse algún problema en la etapa de medición, sea ausencia de cambios o valores muy elevados, el sistema notificará al usuario vía la web app y medios físicos.

Los parámetros de configuración (`SET_UP`) se persisten en **memoria Flash interna**, garantizando la recuperación de los datos de configuración (variable a analizar y valor umbral) ante pérdidas de alimentación.

### 1.2 Productos comparables disponibles

Existen en el mercado soluciones de sensado automatizado muy populares. Un ejemplo representativo disponible en Mercado Libre es el [*Alarma Detector 5 En 1 Gas Monoxido Humo Temp Humedad 220v*](https://www.mercadolibre.com.ar/alarma-detector-5-en-1-gas-monoxido-humo-temp-humedad-220v/up/MLAU5478794301?pdp_filters=item_id:MLA4071061176#is_advertising=true&searchVariation=MLAU5478794301&backend_model=search-backend&be_origin=backend&position=4&search_layout=grid&type=pad&tracking_id=ff2da233-e6ae-4e55-9497-e3e930d4c748&ad_domain=VQCATCORE_LST&ad_position=4&ad_click_id=MTk4MzMxNjUtNTg2OC00Y2JlLTg4YzUtYmI4N2E0Y2I4NjRk) [1].

Si bien este producto es robusto y comercialmente exitoso, tiene un costo elevado que reduce su accesiblidad al hogar promedio y no tiene conexión por bluetooth a un dispositivo externo. Nuestro proyecto tiene como idea ser más accesible económicamente y por fácilidad de uso, como también tener una forma de transmitir la información sensada al celular o computadora del usuario. 

### 1.3 Comparación con el prototipo desarrollado y alcance

A diferencia del **Alarma Detector** mencionado anteriormente, el sistema prototipo fabricado incorpora conexión bluetooth con una web app que está desarrollada con la abilidad de elegir una variable umbral y visualizar la información sensada en una pantalla de cualquier dispositivo con conexión al Internet y bluetooth. Esta funcionalidad permite que no tengas que estar en la inmediata presencia del sistema.

---

## Capítulo 2: Introducción específica

En esta sección se presentan los requisitos del sistema, los casos de uso identificados durante la etapa de diseño y la descripción de los módulos y tecnologías utilizadas en el prototipo.

### 2.1 Requisitos del sistema

Durante el transcurso del diseño del proyecto, los requisitos funcionales planteados se fueron modificando. Durante la etapa de planificación, se plantearon las funcionalidades base que debía cumplir nuestro sistema de monitoreo de ambientes Smart House para garantizar un sensado correcto de las variables y avisos asegurados en caso de error o medición de valores superiores al umbral. La Tabla 2.1 detalla esta primera aproximación de los requisitos.

| Grupo | ID | Descripción |
| :--- | :---: | :--- |
| **Sensores** | 1.1 | El sistema medirá la concentración de Gas mediante un sensor analógico. |
| | 1.2 | El sistema medirá la presencia de $\text{CO}_2$ mediante un sensor analógico. |
| | 1.3 | El sistema medirá Temperatura del ambiente mediante un sensor analógico. |
| | 1.4 | El sistema medirá Humedad del ambiente mediante un sensor analógico. |
| **Periféricos** | 2.1 | Un LED indicador debe prenderse cuando el sistema funciona correctamente (modo NORMAL). |
| | 2.2 | El sistema utilizará el bus **I2C o SPI** para comunicarse con una memoria **EEPROM externa**. |
| | 2.3 | Un LED indicador se debe prender y apagar via PWM cuando una variable configurable llegue a un umbral configurable. |
| | 2.4 | Un buzzer debe sonar cuando una variable configurable llegue a un umbral configurable. |
| | 2.5 | Módulo bluetooth para conectarse a una aplicación móvil en un dispositivo. |
| | 2.6 | Un LED indicador debe prenderse en caso de entrar al modo FALLA. |
| **Sistema** | 3.1 | El firmware implementará tres modos principales de funcionamiento: `NORMAL`, `SET_UP` y `FALLA`. |
| | 3.2 | En modo `SET_UP`, el usuario podrá ajustar la sensibilidad (umbral) del Buzzer y LED. |
| | 3.3 | En modo `SET_UP`, el usuario podrá seleccionar la variable específica que activa el Buzzer y LED (Gas, $\text{CO}_2$, Temp, Humedad). |
| | 3.4 | En modo `NORMAL`, el sistema estará funcionando con las configuraciones elegidas. |
| | 3.5 | En modo `NORMAL`, el sistema medirá todas las variables y transmitirá la información al usuario en un intervalo de tiempo si detecta un dispositivo conectado. |
| | 3.6 | En modo `NORMAL`, el sistema medirá todas las variables y observará si existe alguna falla en los sensores. En tal caso, entra en modo `FALLA`. |
| | 3.7 | En modo `FALLA`, el sistema enviará una notificación al usuario de qué sensor falló. |
| **Almacenamiento Persistente** | 4.1 | Toda la estructura `SET_UP` (umbrales de sensibilidad, variable de asignación de Buzzer) se guardará en la EEPROM externa. |
| | 4.2 | Al iniciar, el STM32 leerá el `SET_UP` desde la EEPROM. Si la memoria no está inicializada, cargará valores por defecto en RAM. |
| **Aplicación** | 5.1 | La aplicación debe poder detectar y conectarse al STM32 en la inicializacion. |
| | 5.2 | La aplicación debe tener texto que muestre la información recibida del STM32 |
| | 5.3 | La aplicación debe tener un botón que hará entrar el sistema en modo `SET_UP` y mostrar las opciones de configuración.  |

<p align="center"><em>Tabla 2.1.1: Requisitos funcionales preliminares (fase de ideación).</em></p>

Conforme el avance del proyecto, se modificó dónde se almacenaría las configuraciones, cambiando de **memoria externa EEPROM** a **memoria Flash interna** del microcontrolador. Además, se agregó la opción de modificar la actualización de los datos vistos en pantalla, con el intervalo mínimo siendo 1 segundo. La Tabla 2.2 presenta la versión definitiva de los requisitos implementados.

| Grupo | ID | Descripción |
| :--- | :---: | :--- |
| **Sensores** | 1.1 | El sistema medirá la concentración de Gas mediante un sensor analógico. |
| | 1.2 | El sistema medirá la presencia de $\text{CO}_2$ mediante un sensor analógico. |
| | 1.3 | El sistema medirá Temperatura del ambiente mediante un sensor analógico. |
| | 1.4 | El sistema medirá Humedad del ambiente mediante un sensor analógico. |
| **Periféricos** | 2.1 | Un LED indicador debe prenderse cuando el sistema funciona correctamente (modo NORMAL). |
| | 2.2 | Un LED indicador se debe prender y apagar por PWM cuando una variable configurable llegue a un umbral configurable. |
| | 2.3 | Un buzzer debe sonar cuando una variable configurable llegue a un umbral configurable. |
| | 2.4 | Módulo bluetooth para conectarse a una web app desde un dispositivo. |
| | 2.5 | Un LED indicador debe prenderse en caso de entrar al modo FALLA. |
| **Sistema** | 3.1 | El firmware implementará tres modos principales de funcionamiento: `NORMAL`, `SET_UP` y `FALLA`. |
| | 3.2 | En modo `SET_UP`, el usuario podrá ajustar la sensibilidad (umbral) del Buzzer y LED. |
| | 3.3 | En modo `SET_UP`, el usuario podrá ajustar la frecuencia de transmisión y/o actualización de los datos vistos en la pantalla. |
| | 3.4 | En modo `SET_UP`, el usuario podrá seleccionar la variable específica que activa el Buzzer y LED (Gas, $\text{CO}_2$, Temp, Humedad). |
| | 3.5 | En modo `NORMAL`, el sistema estará funcionando con las configuraciones elegidas. |
| | 3.6 | En modo `NORMAL`, el sistema medirá todas las variables y transmitirá la información al usuario mediante el módulo bluetooth en un intervalo de tiempo elegido por el usuario, siendo como mínimo 1 segundo, si detecta un dispositivo conectado. |
| | 3.7 | En modo `NORMAL`, el sistema medirá todas las variables y observará si existe alguna falla en los sensores. En tal caso, entra en modo `FALLA`. |
| | 3.8 | En modo `FALLA`, el sistema enviará una notificación al usuario de qué sensor falló. |
| **Almacenamiento Persistente** | 4.1 | Toda la estructura `SET_UP` (umbrales de sensibilidad, variable de asignación de Buzzer, tiempo de actualización de datos en pantalla) se guardará en la memoria Flash interna. |
| | 4.2 | Al iniciar, el STM32 leerá el `SET_UP` desde la memoria interna. Si la memoria no está inicializada, cargará valores por defecto en RAM. |
| **Web app** | 5.1 | La web app debe poder detectar y conectarse al STM32 en la inicializacion. |
| | 5.2 | La web app debe tener texto que muestre la información recibida del STM32 |
| | 5.3 | La web app debe tener un botón que hará entrar el sistema en modo `SET_UP` y mostrar las opciones de configuración.  |

<p align="center"><em>Tabla 2.1.2: Requisitos funcionales definitivos del sistema.</em></p>

**En la sección 4.1 se detallan las pruebas realizadas para verificar el cumplimiento de estos requisitos.**

### 2.2 Casos de uso

Se identificaron tres casos de uso principales, detallados en las Tablas 2.2.3 a 2.2.5. Cada uno se corresponde con uno de los modos de operación del sistema.

La Tabla 2.2.3 describe el caso de uso más frecuente: el sensado y transmisión continuo de las variables y el posible disparo de alarma.

| Elemento | Definición |
| :--- | :--- |
| **Disparador** | El nivel medido de la variable asignada al Buzzer y LED (ej. Gas o $\text{CO}_2$) supera el umbral de sensibilidad configurado en el `SET_UP`. |
| **Precondiciones** | El STM32 ha cargado los datos del `SET_UP` desde la memoria Flash interna y los sensores están activos. El STM32 está en modo NORMAL |
| **Flujo principal** | 1. El STM32 muestrea los sensores y actualiza los datos vía la web app a través del módulo HM-10.<br>2. El firmware compara la lectura de la variable seleccionada en el `SET_UP` contra el umbral de sensibilidad asignado.<br>3. Al superar el umbral, se activa el Buzzer y el LED de alarma correspondiente.<br>4. El LED controlado por PWM conmuta a su patrón de advertencia. |
| **Flujos alternativos** | **a) La variable retorna a valores seguros:** El Buzzer y el LED se apagan automáticamente y vuelve a indicar estado normal.<br>**b) Se pierde la conectividad Bluetooth** La web app notifica al usuario avisando que se desconectó del sistema.  |

<p align="center"><em>Tabla 2.2.3: Caso de uso 1: Monitoreo continuo y disparo de alarma (Modo NORMAL)</em></p>

La Tabla 2.2.4 describe el caso de uso `SET_UP` del sistema, es decir, la configuración del mismo.

| Elemento | Definición |
| :--- | :--- |
| **Disparador** | El usuario elige desde la web app al modo `SET_UP`. |
| **Precondiciones** | El sistema está encendido, la memoria Flash interna está operativa y hay conexión bluetooth. |
| **Flujo principal** | 1. La FSM del STM32 conmuta al estado `SET_UP`.<br>2. La web app muestra el menú de configuración: "\|1. Variable de control \|2. Sensibilidad \|3. Actualización de datos".<br>3. El usuario selecciona la variable a asociar al Buzzer y LED (ej. cambiar de "Gas" a "CO2") y ajusta la sensibilidad y transmisión de datos.<br>4. Al presionar el Button "Guardar" desde la web app, el STM32 escribe los nuevos datos en la memoria Flash.<br>5. La web app confirma "Configuración Guardada" y emite un todo corto en el Buzzer. |
| **Flujos alternativos** | **a) Pérdida de alimentación o conexión Bluetooth durante el ajuste:** Al reiniciar, el STM32 recupera el último `SET_UP` guardado válidamente en la memoria.<br>**b) Valores fuera de rango recibidos por BLE:** El STM32 descarta el comando remoto. |

<p align="center"><em>Tabla 2.2.4: Caso de uso 2: Configuración del sistema (`SET_UP`) y grabado en memoria Flash</em></p>

Por último, la Tabla 2.2.5 detalla el comportamiento del sistema en modo FALLA.

| Elemento | Definición |
| :--- | :--- |
| **Disparador** | Algún sensor deja de funcionar correctamente. |
| **Precondiciones** | Está en modo NORMAL. |
| **Flujo principal** | 1. Se enciende un LED indicador de falla.<br>2. Se envía una notificación de falla al usuario vía la web app.<br>3. El STM32 entra en modo `FALLA`.  |
| **Flujos alternativos** | **a) Desconexión Bluetooth:** El STM32 continúa en modo `FALLA`.<br>**b) Sensor vuelve a funcionar correctamente:** El STM32 sale de modo `FALLA` y vuelve al modo `NORMAL`. |

<p align="center"><em>Tabla 2.2.5: Caso de uso 3: Falla en los sensores (modo FALLA)</em></p>



### 2.3 Descripción de módulos y tecnologías utilizadas

A continuación se describen los principales componentes de hardware, módulos periféricos y actuadores utilizados en la implementación física del sistema. Cada componente fue elegido para cumplir los requisitos funcionales detallados en la sección 2.1, operando bajo el control de la placa principal STM32 NUCLEO-F103RB asignada por la materia.

#### 2.3.1 STM32 NUCLEO-F103RB

La placa de desarrollo NUCLEO-F103RB, ilustrada en la Figura 2.3.1, es la unidad de procesamiento central del sistema.

<div align="center">
<p><em><img width="40%" alt="STM32" src="https://github.com/user-attachments/assets/2fe6122d-9474-4260-bb42-d9273f665efd" />
</em></p>
<p><em>Figura 2.3.1: Placa de desarrollo STM32 NUCLEO-F103RB.</em></p>
</div>

#### 2.3.2 Módulo Bluetooth HM-10

El módulo HM-10, mostrado en la Figura 2.3.2, proporciona conectividad inalámbrica BLE (*Bluetooth Low Energy*) entre el prototipo y la aplicación web de monitoreo. La comunicación con el microcontrolador se realiza mediante el periférico UART, utilizando un protocolo de comandos ASCII simple. A través de este módulo, la aplicación puede recibir el estado del sistema en tiempo real y enviar nuevos parámetros de configuración.

<div align="center">
<p><em><img width="30%" alt="modulo_bluetooth" src="https://github.com/user-attachments/assets/f42934c5-417d-4320-9ae3-df4ee477a9fc" />
</em></p>
<p><em>Figura 2.3.2: Módulo Bluetooth HM-10.</em></p>
</div>

#### 2.3.3 Módulo Sensor De Gas Metano MQ-4

  El módulo MQ-4, mostrada en la Figura 2.3.3. Se utiliza para la medición de gas metano. Toma mediciones y trasmite los datos de forma analógica.

<div align="center">
<p><em><img width="30%" alt="LDR" src="https://http2.mlstatic.com/D_NQ_NP_2X_985763-CBT119412482283_102026-F.webp" />
</em></p>
<p><em>Figura 2.3.3: Módulo MQ-4 para la medición de gas metano.</em></p>
</div>

#### 2.3.4 Módulo Sensor De Dióxido de Carbono MQ-135

  El módulo MQ-135, mostrada en la Figura 2.3.4. Se utiliza para la medición de dióxido de carbono. Toma mediciones y trasmite los datos de forma analógica.

<div align="center">
<p><em><img width="30%" alt="LDR" src="https://http2.mlstatic.com/D_NQ_NP_2X_840048-MLA40298578898_012020-F.webp" />
</em></p>
<p><em>Figura 2.3.4: Módulo MQ-135 para la medición de CO2.</em></p>
</div>

#### 2.3.5 Módulo Sensor de Temperatura y Humedad SHT-30

  El módulo SHT-30, mostrada en la Figura 2.3.5. Se utiliza para la medición de temperatura y humedad en el ambiente. A diferencia de los sensores de gas y CO2, este sensor trabaja con I2C, es decir, es digital. 

<div align="center">
<p><em><img width="30%" alt="LDR" src="https://http2.mlstatic.com/D_NQ_NP_2X_749809-MLA96415163347_102025-F.webp" />
</em></p>
<p><em>Figura 2.3.5: Módulo SHT-30 para la medición de temperatura y humedad.</em></p>
</div>

#### 2.3.6 LEDs de estado

El sistema cuenta con tres LEDs de estado, mostrados en la Figura 2.3.6: el LED NORMAL (verde), que indica que el sistema está activo y operando con normalidad, el LED ALERTA (rojo), que se activa en conjunto con el buzzer y parpadea con PWM al llegar a un valor umbral definido por el usuario, y el LED FALLA (amarillo) que indica al usuario que hubo una falla.

<div align="center">
<p><em><img width="30%" alt="led_Estado" src="https://m.media-amazon.com/images/I/51K81os0GlL.jpg" />
</em></p>
<p><em>Figura 2.3.6: LEDs indicadores de alerta, NORMAL y FALLA.</em></p>
</div>

#### 2.3.7 Buzzer

El buzzer, ilustrado en la Figura 2.3.7, proporciona retroalimentación sonora al usuario cuando el sistema llega a un valor umbral.
<div align="center">
<p><em><img width="30%" alt="buzzer" src="https://github.com/user-attachments/assets/0105794c-981d-4769-babe-3baea2fc975e" />
</em></p>
<p><em>Figura 2.3.7: Buzzer para señales sonoras de alerta.</em></p>
</div>

---

## Capítulo 3: Diseño e implementación

### 3.1 Arquitectura de Hardware

El sistema fue implementado sobre una placa *STM32 Nucleo-F103RB*. En la Figura 3.1.1 se muestra el prototipo en su etapa inicial de interconexión sobre protoboard, utilizada durante las pruebas de integración de los módulos. Las Figuras 3.1.2 y 3.1.3 muestran el ensamble final del circuito soldado en placa perforada, que constituye la entrega definitiva del hardware.

<div align="center">
<p><em><img width="70%" alt="WhatsApp Image 2026-12-11 at 16 06 17" src="https://github.com/user-attachments/assets/0a3f3841-6338-4457-b6aa-d968b07b1d17" />
</em></p>
<p><em>Figura 3.1.1: Cables y conexiones en protoboard. </em></p>
</div>

<div align="center">
<p><em><img width="70%" alt="WhatsApp Image 2026-12-11 at 16 06 17" src="https://github.com/user-attachments/assets/ba438963-d4ff-49cf-a118-2fe75fb37c6a" />
</em></p>
<p><em>Figura 3.1.2: Vista superior del circuito soldado en placa experimental. </em></p>
</div>

<div align="center">
<p><em><img width="70%" alt="WhatsApp Image 2026-12-11 at 16 06 17" src="https://github.com/user-attachments/assets/4069c9b3-862c-428f-aae7-ae8cee43a47a" />
</em></p>
<p><em>Figura 3.1.3: Vista inferior de la placa experimental soldada. </em></p>
</div>




### 3.2 Diseño de Firmware (Máquinas de Estado)

El firmware se estructuró mediante una arquitectura *super-loop* (*bare-metal*) orientada a eventos. El flujo principal recae sobre `task_system.c`, que implementa la máquina de estados principal ilustrada en la Figura 3.2.1:

<p><em><img width="100%" alt="WhatsApp Image 2026-12-11 at 16 06 17" src="https://github.com/user-attachments/assets/63665107-ff0f-459b-ba32-b568a459c739" />
</em></p>
<p align="center"><em>Figura 3.2.1: Diagrama de estados (statechart) del System — FSM principal.</em></p>

Los modos de operación implementados son los siguientes:

1. MODO_NORMAL: recepcion constante de los valores de los sensores. Se guardan dichos valores y, cuando el bluetooth está conectado, se pueden enviar vía ese medio.
2. MODO_SET_UP: Disparado por un commando bluetooth, en este modo se puede configurar la variable de monitoreo, el umbral y el período en que se le manda información a la aplicacion web.
3. MODO_FALLA: disparado por falla en algún sensor por I2C o por el ADC o por USART del bluetooth. Prende el LED amarillo y se puede resetear al estado NORMAL desde la aplicación web.

#### 3.2.1 Arquitectura de ejecución

El *super-loop* está implementado en `app.c`. El mecanismo de temporización se basa en la interrupción `HAL_SYSTICK_Callback`, que incrementa el contador atómico `g_app_tick_cnt` cada 1 ms. En `app_update()`, el *loop* principal consume un *tick* y ejecuta las cinco tareas en orden fijo:

1. `task_system_update` — Ejecuta la FSM principal mostrada más arriba.
2. `task_sensor_mq_update` — Muestrea ADC (por interrupciones) cada 1 segundo. Hace una ráfaga de 10 mediciones, las procesa y las promedia. (sensor de gas y dióxido de carbono)
3. `task_sensor_sht30_update` — Maneja el I2C para comunicarse con el SHT-30 (sensor de temperatura)
4. `task_sensor_mq10_update` —  Maneja la detección del estado de conexión vía el pin STATE del HM-10 y la recepción de datos desde la aplicación web.
5. `task_actuator_hm10` — Maneja el envío de datos desde el STM32 hacia la aplicación web vía USART.
6. `task_actuator_led` — Maneja el estado ON/OFF de los LEDs y del buzzer, usando PWM para el LED rojo indicador.

#### 3.2.2 Acondicionamiento de entradas analógicas

Los dos sensores MQ (MQ-4 y MQ-135) se conectan via un divisor resitivo de 2/3 (serie entre 10k y 20k ohms) para que su alimentacion de 5V baje a ~3.3. Se procesan en ráfagas de 10 mediciones cada 1s via ADC1 para MQ-4 y ADC2 para MQ-135 manejado por interrupt. Se promedian los valores y se acondicionan para que de en unidades ppm usando la formula plasmada en el datasheet:

$$
\text{PPM} = 10^{\left( \frac{\log_{10}(R_s / R_0) - b}{m} \right)}
$$

Para el MQ-135 ($\text{CO}_2$): $m = -0.42$, $b = 1.92$ y para el MQ-4 ($\text{CH}_4$): $m = -0.36$, $b = 1.31$. Para encontrar los valores de $R_O$ se tuvo que dejar calentar los sensores por 48 horas, y medir en un ambiente ventilado las resistencias internas y los valores del ADC para luego usar esta formula:

$$
R_s = \left( \frac{V_c - V_{\text{out}}}{V_{\text{out}}} \right) \times R_L
$$

Donde $V_c$ son 5V y $V_out$ es la salida del ADC. Este paso se hizo con Arduino ya que el STM32 no tolera 5V. Luego, para los $R_O$, para el MQ-135: $R_0 = \frac{R_s}{3.6}$ y para el MQ-4: $R_0 = \frac{R_s}{4.4}$. 

Los valores fueron para el MQ-4: Rs ~= 666.4k | Ro ~= 151.4k 
y para el MQ-135 Rs ~= 404.1k | Ro ~= 112.2k.

La datasheet también especifica una correccion por temperatura y humedad relativa. Ya que ya colectamos esta información, decidimos ajustar los valores según el estado de la tempertaura y humedad según la formula:

$$
CF_{135} = 0.00035 \cdot T^2 - 0.02718 \cdot T + 1.39538 - 0.0018 \cdot (H - 33)
$$

$$
CF_{4} = -0.00018 \cdot T^2 - 0.0046 \cdot T + 1.158 - 0.0014 \cdot (H - 65)
$$

Las resistencias corregidas pueden calcularse con esta fórmula:

$$
R_{s,\text{corrected}} = \frac{R_{s,\text{raw}}}{CF}
$$

Entonces, los valores corregidos quedan:
 * MQ-4: Ro ~= 180.1k
 * MQ-135: Ro ~= 135.3k

#### 3.2.3 Persistencia en memoria Flash Interna
**A COMPLETAR**

#### 3.2.5 Telemetría Bluetooth
**A COMPLETAR**


### 3.3 Esquema Eléctrico y Vistas de Cableado

Para documentar las conexiones físicas entre los sensores, se elaboró un diagrama de conexionado utilizando la herramienta *Wokwi*. Si bien este formato de vista de protoboard (*layout*) difiere de un diagrama esquemático simbólico tradicional, ilustra de manera clara y directa cómo se vinculan los sensores con el STM32. El diagrama de cableado se presenta en la Figura 3.3.1.

<div align="center">
<img width="100%" alt="Captura de pantalla 2026-12-24 122544" src="https://github.com/user-attachments/assets/1b72795e-0093-49e0-a7b1-67bb0d550ccd" />
  <p align="center"><em>Figura 3.3.1: Diagrama de cableado del sistema.</em></p>
</div>

> [!NOTE]
> Aclaración sobre la representación visual: los componentes mostrados en la Figura 3.3.1 (específicamente el sensor de temperatura y humedad, y el modelo de microcontrolador SMT32 que figuran en el diagrama) difieren de los usados en la placa final, dado que no estaban disponibles el sensor SHT-30, el microcontrolador SMT32 NUCLEO-F103RB, ni tampoco el módulo bluetooth HM-10. Sin embargo, las conexiones presentes en el diagrama no difieren respecto a los sensores y el micro utilizado.

### 3.4 Aplicación Web

Para poder observar la información sensada y elegir valores umbrales de las variables, se desarrolló una *web app* interactiva. El usuario puede conectarse a la placa a través de Bluetooth directamente desde su navegador web para disponer de un panel de control y monitoreo en tiempo real. La aplicación se encuentra disponible en [Sistema de Monitoreo Ambiental y Seguridad "Smart House"](https://juanmoyano05.github.io).

Desde esta interfaz, el usuario puede:
- Visualizar la información sensada (en ppm) de la temperatura, humedad, CO2 y gas natural.
- Ver la evolución temporal de una variable elegida.
- Ingresar al modo SET_UP, donde el usuario podrá elegir la variable a medir y el valor umbral de dicha variable, con qué frecuencia recibe la información sensada del dispositivo, etc. 

En las Figuras 3.4.1 a 3.4.4 se muestran capturas de pantalla del panel principal con la temperatura, humedad, CO2 y gas natural

<div align="center">
 <img width="100%" alt="media_1786112099119" src="https://github.com/user-attachments/assets/7b00d005-79e3-45d2-a004-d6c06b79acc7" />
  <p align="center"><em>Figura 3.4.1: Panel principal de la web app sin conexión al dispositivo.</em></p>
</div>

<div align="center">
 <img width="100%" alt="media_1786112099119" src="https://github.com/user-attachments/assets/ebafc227-0a72-4486-b690-451ea5b68648" />
  <p align="center"><em>Figura 3.4.2: Panel principal de la web app con conexión al dispositivo, presentando valores numéricos.</em></p>
</div>

<div align="center">
 <img width="100%" alt="media_1786112099119" src="https://github.com/user-attachments/assets/ae0aaaa9-b205-4dd3-9f9c-f9910b7fa084" />
  <p align="center"><em>Figura 3.4.3: Menú del modo SET_UP.</em></p>
</div>

<div align="center">
 <img width="100%" alt="media_1786112099119" src="https://github.com/user-attachments/assets/9c62f417-8d96-444b-8df8-873232a8729f" />
  <p align="center"><em>Figura 3.4.4: Evolución temporal de una de las variables (Temperatura).</em></p>
</div>

---

## Capítulo 4: Ensayos y resultados

A continuación se exponen las pruebas realizadas y los resultados obtenidos en el prototipo del Sistema de Monitoreo Ambiental y Seguridad para Smart House: funcionamiento de hardware y firmware, integración, consumo, tiempos de ejecución (WCET) y cumplimiento de requisitos.

### 4.1 Pruebas funcionales de Hardware
La Tabla 4.1.1 resume los ensayos funcionales de hardware realizados y su estado de validación.

**A COMPLETAR**

| Ensayo | Resultado | Estado |
| :--- | :--- | :---: |
| Integridad eléctrica del circuito (continuidad) | Validación previa a energización | ✅ |
| ADC — sensor MQ4 (Gas) | Rango 0–3.3V | ✅ |
| ADC — sensor MQ135 (CO2) | Rango 0–3.3V| ✅ |
| I2C — sensor SHT30 (Temperatura y Humedad) |  | ✅ |
| LED de estado FALLA | Enciende en MODO_FALLA, se apaga en SET_UP y NORMAL | ✅ |
| LED de estado NORMAL (verde) | Enciende en MODO_NORMAL, se apaga en SET_UP y FALLA | ✅ |
| LED ALERTA (rojo) + buzzer | Ambos prenden al llegar a un valor umbral de una de las variables sensadas, elegido por el usuario | ✅ |
| Módulo Bluetooth HM-10 (USART1) | Pairing y recepción de telemetría JSON verificados desde aplicación web | ✅ |
<p align="center"><em>Tabla 4.1.1: Ensayos funcionales de hardware.</em></p>

### 4.2 Pruebas funcionales de Firmware

**A COMPLETAR**

### 4.3 Pruebas de Integración

**A COMPLETAR**

Se validó la interacción completa entre los sensores de temperatura y humedad, gas y CO2, el prendido y apagado de cada LED y el buzzer según corresponde (FALLA, NORMAL o en caso de superar el valor umbral), la visualización de la información sensada en la web app y telemetría hacia la misma a través del HM-10.

Video de integración en funcionamiento:

### 4.4 Medición y análisis de consumo

**A COMPLETAR**

### 4.5 Análisis de uso de memoria

**A COMPLETAR**

### 4.6 Medición y análisis de WCET por tarea

**A COMPLETAR**

### 4.7 Cálculo del factor de uso de CPU

**A COMPLETAR**

### 4.8 Cumplimiento de requisitos

**A COMPLETAR**


## Capítulo 5: Conclusiones

El proyecto Sistema de Monitoreo Ambiental y Seguridad para Smart House demostró la posibilidad de medir variables ambientales y poder notificar al usuario en caso de mediciones que superan umbrales definidos, cumpliendo así la funcionalidad identificada al principio de poder sensar el ambiente de forma económica y poder transmitir la información sensada a cualquier disposivo capaz de conectarse por Bluetooth al nuestro. El desarrollo permitió aplicar conocimientos sobre sistemas embebidos vistos en la cursada como el uso de ADC por el LED que notifica si se llegó a medir valores superiores al valor umbral, comunicación I²C (digital) y analógica entre los sensores y el microcontrolador, UART (Bluetooth) y máquinas de estado no bloqueantes.

---

## Capítulo 6: Uso de herramientas de inteligencia artificial

Durante el desarrollo del proyecto, se recurrió a herramientas de inteligencia artificial (IA) generativa como asistentes de consulta técnica y codificación. Su uso se concentró en las siguientes áreas.

Desarrollo de la aplicación web: la *web app* de monitoreo remoto fue desarrollada con asistencia de herramientas de IA, tanto para la estructura del código JavaScript como para el diseño de la interfaz de usuario y la lógica de comunicación por Bluetooth.

---

## Capítulo 7: Bibliografía y referencias

[1] MercadoLibre. *Alarma Detector 5 En 1 Gas Monoxido Humo Temp Humedad 220v*. Disponible en: https://www.mercadolibre.com.ar/alarma-detector-5-en-1-gas-monoxido-humo-temp-humedad-220v/up/MLAU5478794301?pdp_filters=item_id:MLA4071061176#is_advertising=true&searchVariation=MLAU5478794301&backend_model=search-backend&be_origin=backend&position=4&search_layout=grid&type=pad&tracking_id=ff2da233-e6ae-4e55-9497-e3e930d4c748&ad_domain=VQCATCORE_LST&ad_position=4&ad_click_id=MTk4MzMxNjUtNTg2OC00Y2JlLTg4YzUtYmI4N2E0Y2I4NjRk

[2] STMicroelectronics. *Reference Manual STM32F103xB*. [En línea]. Disponible en: https://www.st.com/resource/en/reference_manual/cd00171190.pdf

[3] O. Ridao, G. Taffernaberry, G. Stark y M. Crocce, *A Beginner's Guide to Designing Embedded System Applications on Arm Cortex-M Microcontrollers*. ARM Education Media, 2022.

[4] STMicroelectronics. *STM32 Nucleo-64 Boards (MB1136) — User Manual*. [En línea]. Disponible en: https://www.st.com/resource/en/user_manual/um1724-stm32-nucleo64-boards-mb1136-stmicroelectronics.pdf

