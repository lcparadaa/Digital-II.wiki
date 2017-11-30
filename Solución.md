**Análisis desde un enfoque técnico**

El proyecto se basa en el procesador LM32 y 3 periféricos. 2 de ellos harán uso del protocolo UART, mientras que el tercero utilizará el protocolo SPI. En la figura 2 se puede observar el diagrama estructural del proyecto en el que se especifican las direcciones y la conexión de cada protocolo con los periféricos. El UART0 se conecta al módulo WIFI, el UART1 al módulo Bluetooth, el UART 2 a la pantalla Nextion y el SPI a un convertido análogo-digital que se conectará al sensor de monóxido de carbono. En la figura 2 también se encuentran las referencias comerciales que se utilizarán. 

![](https://www.overleaf.com/docs/10799693pjhddhzgyfqj/atts/59616024)

En la figura 4 se pueden ver las entradas y salidas utilizadas en el protocolo SPI, en la entrega previa, se hacia uso de la referencia ADC0831, dado que no se obtuvo el resultado esperado se hizo un cambio a MCP3008.

![](https://www.overleaf.com/docs/10799693pjhddhzgyfqj/atts/66969484

En la figura 5 se observa la respuesta en el osciloscopio de el reloj y la salida al dispositivo MOSI.

![](https://www.overleaf.com/docs/10799693pjhddhzgyfqj/atts/66972724)

En la figura 6 se puede ver el diagrama de bloques para el Uart2, es decir las entradas y salidas para conectar la pantalla. 

![](https://www.overleaf.com/docs/10799693pjhddhzgyfqj/atts/67046917)

Es necesario aclarar, que dada la disponibilidad del tiempo, el módulo de Bluetooth fue retirado del plan de trabajo, asumiendo como periférico de comunicación único, el periférico de WiFi, que se desarrollara como diagrama de bloque en la figura 7. 

![](https://www.overleaf.com/docs/10799693pjhddhzgyfqj/atts/67047184)

Como se puede contrastar en la figura 3 y los bloques individuales de funcionamiento, se hicieron algunos cambios. El primero fue suprimir el módulo de Bluetooth y el segundo el cambio de conversor análogo-digital. 

**Análisis desde un enfoque digital**

Para la realización de este análisis se tienen en cuenta varios factores, fundamentalmente señalados en el diagrama de flujo funcional, dónde se describe a grandes rasgos la función operativa del sistema y a partir de esto se puede proceder a la etapa de diseño digital.

En primer lugar el sistema de detección e información de CO, está compuesto por una serie de requerimientos de cara a la construcción de la alarma, que implica la transmisión de datos vía Wi-Fi de una información recogida por el sensor de gas y traducida a señales digitales por medio del conversor análogo-digital. Adicional a esto en la presentación gráfica en sí del sistema, se presenta la interfaz de usuario y su respectiva señal visual de alarma.

![](https://www.overleaf.com/docs/10799693pjhddhzgyfqj/atts/55917480)

Todo este diseño se encuentra implementado por medio del procesador LM32 (Lattice-Micco 32), como se encuentra descrito en el diagrama de bloques de la Figura 3, en dónde los periféricos son conectados por medio del bus de datos wishbone al procesador mismo.















