# Simulación de ALU con Memorias RAM en Proteus

## Descripción general
Este proyecto consiste en el diseño y simulación de una Unidad Aritmético-Lógica (ALU) implementada en Proteus, complementada con dos memorias RAM que permiten almacenar tanto los operandos de entrada como los resultados de las operaciones. La arquitectura del sistema está pensada para mostrar el funcionamiento interno de una ALU a nivel lógico-digital, integrando componentes como multiplexores, decodificadores, registros y displays de siete segmentos para visualizar los datos.

## Funcionamiento
Las entradas de datos se obtienen a partir de dos memorias RAM que almacenan los valores que representan las entradas A y B. Estas se cargan mediante interruptores o registros configurables. La ALU puede ejecutar operaciones como suma, resta, AND, OR, XOR y comparación, dependiendo de la configuración de las líneas de control. Los resultados se muestran en displays de siete segmentos controlados por decodificadores, permitiendo observar los valores de entrada y el resultado final. El sistema cuenta con señales de lectura y escritura (W/R) y selección de dirección para determinar qué datos se almacenan o se leen en cada momento.

## Componentes principales
- **Memorias RAM (2 unidades):** almacenamiento de operandos y resultados.  
- **ALU:** implementada con compuertas lógicas y circuitos combinacionales.  
- **Decodificadores y multiplexores:** manejo del flujo de información entre módulos.  
- **Displays de siete segmentos:** salida visual de los datos procesados.  
- **Registros y pulsadores:** interfaz de entrada para los valores y comandos de control.

## Objetivo del proyecto
El propósito de esta simulación es comprender el flujo de datos dentro de un sistema digital que combina memoria y procesamiento, mostrando cómo la ALU interactúa con las memorias RAM para realizar operaciones de manera estructurada y controlada.
