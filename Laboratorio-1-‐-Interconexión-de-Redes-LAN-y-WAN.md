# Información General
## Autores
* Santiago Escobar
* Daniel Sanabria  

**Institución:** Universidad de La Sabana  

**Profesor:** Juan Manuel Aranda Lopez


# Laboratorio 1: Interconexión de Redes LAN y WAN

## 1. Introducción
El presente laboratorio tiene como objetivo diseñar e implementar una topología de red utilizando Cisco Packet Tracer [1], con el fin de simular la interconexión entre una red doméstica (Casa Pérez) y una red empresarial que representa el centro de datos de Disney+, a través de una red WAN que simula Internet mediante el uso de CloudPT.

Durante el desarrollo del laboratorio se configuraron dispositivos de red como routers, switches, access points y servidores [2], así como protocolos o servicios fundamentales tales como DHCP y DNS. Además, se realizaron pruebas de conectividad utilizando protocolos como HTTP, DNS y el comando PING y resolución de nombres de dominio.

Este ejercicio permitió comprender la interacción entre redes LAN y WAN, la arquitectura cliente-servidor, el direccionamiento IP y la aplicación práctica del modelo OSI en un entorno simulado.

## 2. Objetivos

### 2.1 Objetivo General
Diseñar e implementar una topología de red que permita la comunicación entre una red LAN doméstica y una red LAN empresarial a través de una red WAN simulada, aplicando conceptos fundamentales de redes de datos.

### 2.2 Objetivos Específicos
- Identificar y configurar dispositivos de red como routers, switches, servidores y access points [2].
- Implementar direccionamiento IP dentro de diferentes segmentos de red.
- Configurar el servicio DHCP para la asignación dinámica de direcciones IP.
- Configurar el servicio DNS para la resolución de nombres de dominio.
- Verificar la conectividad mediante pruebas de red utilizando protocolos como HTTP y DNS.
- Analizar la comunicación entre dispositivos aplicando el modelo OSI.

## 3. Descripción General de la Topología
La topología implementada en este laboratorio está compuesta por tres segmentos principales: una red LAN doméstica denominada "Casa Pérez", una red LAN empresarial que simula el centro de datos de Disney+, y una red WAN representada mediante CloudPT, la cual permite la interconexión entre ambas redes o esta red WAN también se puede considerar que esta representando lo que es el Internet.

La red Casa Pérez funciona como una LAN doméstica en la que se encuentran dispositivos cableados e inalámbricos como una Laptop ,un PC o un smartphone, conectados a través de un switch y un router que actúa como puerta de enlace (gateway) hacia la red WAN.

La red Disney+ representa una LAN empresarial tipo Data Center, en la cual se encuentran servidores dedicados que prestan servicios como DHCP, DNS y servidor web (Disney+). Esta red también cuenta con un switch central y un router que permite la conexión hacia la red WAN.

La interconexión entre ambas redes se realiza mediante enlaces seriales hacia CloudPT, el cual simula el comportamiento de Internet, permitiendo la comunicación entre la red doméstica y la red empresarial.

La topología general combina una estructura en estrella dentro de cada LAN y una interconexión WAN entre routers, formando una arquitectura híbrida que integra múltiples tipos de red y servicios.

Figura 1. Topologia general implementada en Cisco Packet Tracer 
<img width="806" height="846" alt="imagen_2026-02-21_100858241" src="https://github.com/user-attachments/assets/8135d302-f5a0-46d5-904c-39ae45f24e83" />


## 4. Red Casa Pérez (LAN Doméstica)

### 4.1 Elementos de Red 
La red Casa Pérez está compuesta por los siguientes dispositivos [2]:

- 1 Router 2811 (Router_Perez), que actúa como puerta de enlace hacia la red WAN.
- 1 Switch-PT (Switch0), que funciona como dispositivo central de conexión.
- 1 Laptop-PT (laptop-padres), conectada mediante cable de cobre al switch.
- 1 Access Point-PT (Access Point 0), conectado por cable al switch.
- 1 Smartphone (smartphone-hijo), conectado de forma inalámbrica al access point.

El switch actúa como el nodo central, lo que establece una topología en estrella dentro de esta LAN. 

### 4.2 Tipo de Red  
Casa Pérez corresponde a una red LAN (Local Area Network) doméstica, ya que conecta dispositivos dentro de un área geográfica limitada (una vivienda). 

Esta red combina conexión cableada e inalámbrica, permitiendo la comunicación interna entre dispositivos y el acceso a redes externas como el Internet a través del router.

### 4.3 Direccionamiento IP  
El direccionamiento IP de la red Casa Pérez fue configurado dentro del segmento 192.168.2.0/24.

El router 2811 (Router_Perez) fue configurado como puerta de enlace (gateway) principal de la red, normalmente utilizando la dirección 192.168.2.1. 

Los dispositivos finales, como la laptop y el smartphone, obtuvieron sus direcciones IP automáticamente mediante el servicio DHCP, el cual asignó direcciones dentro del mismo rango de red, garantizando que todos los dispositivos pertenecieran al mismo segmento y pudieran comunicarse correctamente.

Figura 2. Topología implementada Casa Pérez
<img width="643" height="572" alt="imagen_2026-02-21_101209550" src="https://github.com/user-attachments/assets/e9e34d7c-bf80-4b78-880d-4eea3baa766c" />


## 5. Red Disney+ (LAN Empresarial – Data Center)

### 5.1 Elementos de Red
La red empresarial Disney+ está compuesta por los siguientes dispositivos [2]:

- 1 Router 2811 (Router_Disney), encargado de la conexión hacia la red WAN.
- 1 Switch 2960-24TT (Switch1), que actúa como dispositivo central de conexión.
- 1 Servidor Web (Servidor_DisneyPlus), encargado de alojar el servicio HTTP.
- 1 Servidor DNS, encargado de la resolución de nombres de dominio.
- 1 Servidor DHCP, encargado de la asignación dinámica de direcciones IP dentro de la red.

El switch funciona como el nodo central, estableciendo una topología en estrella dentro de esta LAN empresarial.  

### 5.2 Arquitectura Cliente-Servidor 
La red Disney+ implementa una arquitectura cliente-servidor, en la cual los servidores proporcionan servicios específicos a los dispositivos clientes ubicados en la red Casa Pérez.

El servidor web permite el acceso al sitio disneyplus.com mediante el protocolo HTTP. El servidor DNS traduce el nombre de dominio en una dirección IP, y el servidor DHCP administra la asignación dinámica de direcciones IP dentro del segmento de red.

Esta arquitectura centraliza los servicios en servidores dedicados, característica típica de un entorno empresarial o centro de datos. 

### 5.3 Direccionamiento IP 
El direccionamiento IP de la red Disney+ fue configurado dentro del segmento 192.168.1.0/24.

El router empresarial fue configurado como puerta de enlace principal de la red, generalmente con la dirección 192.168.1.1. 

Los servidores fueron configurados manualmente con direcciones IP estáticas dentro del mismo rango, asegurando que cada uno mantuviera una dirección fija para garantizar la disponibilidad constante de los servicios.

Figura 3. Topologia implementada en Red Disney+

<img width="896" height="530" alt="imagen_2026-02-21_103049483" src="https://github.com/user-attachments/assets/f88c5965-62fc-4b13-b45a-33cdf3533167" />


## 6. Red WAN – Simulación de Internet (CloudPT)
La interconexión entre la red Casa Pérez y la red empresarial Disney+ se realizó mediante una red WAN simulada utilizando el dispositivo CloudPT en Cisco Packet Tracer.

Cada router (Router_Perez y Router_Disney) fue conectado al CloudPT mediante enlaces seriales, representando una conexión punto a punto típica de redes WAN. Este tipo de conexión permite la comunicación entre redes geográficamente separadas.

El CloudPT actúa como una representación del proveedor de servicios de Internet (ISP), permitiendo que ambas LAN puedan intercambiar información como si estuvieran conectadas a través de Internet real.

Inicialmente se presentaron dificultades en la configuración del CloudPT, por lo que se utilizó temporalmente un router 1941 para simular la conexión WAN. Posteriormente, tras realizar ajustes en la configuración y la visalización de videos tutoriales en Youtube [3], [4] y por medio la asistencia de una herramienta de Inteligencia Artifial  [5] , se logró establecer correctamente la comunicación utilizando CloudPT.

## 7. Servicios Implementados

### 7.1 DHCP 
El servicio DHCP (Dynamic Host Configuration Protocol) fue implementado para permitir la asignación automática de direcciones IP a los dispositivos clientes.

En la red Casa Pérez, los dispositivos finales como la laptop y el smartphone obtuvieron su dirección IP dinámicamente, lo que facilitó la configuración y evitó conflictos de direccionamiento.

El uso de DHCP permitió administrar de forma centralizada los parámetros de red como dirección IP, máscara de subred y puerta de enlace predeterminada. 

### 7.2 DNS
El servicio DNS (Domain Name System) fue configurado en la red empresarial Disney+ con el objetivo de permitir la resolución de nombres de dominio.

Cuando el usuario ingresó el nombre "disneyplus.com" en el navegador, el servidor DNS tradujo dicho nombre en la dirección IP correspondiente del servidor web, permitiendo establecer la conexión correcta.

Este servicio es fundamental en redes modernas, ya que facilita el acceso a recursos utilizando nombres en lugar de direcciones IP numéricas.  

### 7.3 HTTP  
El protocolo HTTP (HyperText Transfer Protocol) fue utilizado para permitir el acceso al servidor web de Disney+.

Una vez que el nombre de dominio fue resuelto por el servidor DNS, el cliente estableció una conexión HTTP con el servidor web, permitiendo visualizar el contenido alojado en el servidor.

Este proceso demuestra la interacción entre múltiples servicios de red para lograr una comunicación exitosa entre cliente y servidor.

## 8. Protocolos Utilizados
Durante el desarrollo del laboratorio se utilizaron diversos protocolos de red que permitieron la comunicación entre los dispositivos:

- **IP (Internet Protocol):** Encargado del direccionamiento lógico de los dispositivos dentro de cada red.
- **ICMP (Internet Control Message Protocol):** Utilizado para verificar conectividad mediante el comando ping.
- **TCP (Transmission Control Protocol):** Protocolo de transporte confiable utilizado en la comunicación HTTP.
- **HTTP (HyperText Transfer Protocol):** Protocolo de aplicación utilizado para acceder al servidor web de Disney+.
- **DNS (Domain Name System):** Utilizado para la resolución de nombres de dominio a direcciones IP.
- **DHCP (Dynamic Host Configuration Protocol):** Protocolo encargado de la asignación dinámica de direcciones IP.

Estos protocolos trabajan en conjunto siguiendo el modelo TCP/IP, permitiendo que la comunicación entre redes LAN y WAN se realice de manera estructurada y eficiente.

## 9. Modelo OSI Aplicado al Laboratorio
El laboratorio permitió observar la aplicación práctica del Modelo OSI en el proceso de comunicación entre dispositivos.

- **Capa 1 – Física:** Representada por los cables de cobre, conexiones seriales y señal inalámbrica utilizada entre dispositivos.
- **Capa 2 – Enlace de Datos:** Implementada por los switches, que permiten la comunicación dentro de cada red local mediante direcciones MAC.
- **Capa 3 – Red:** Gestionada por los routers mediante el uso de direcciones IP, permitiendo la comunicación entre diferentes redes (192.168.2.0/24 y 192.168.1.0/24).
- **Capa 4 – Transporte:** Utilización del protocolo TCP para garantizar la entrega confiable de datos en la comunicación HTTP.
- **Capa 7 – Aplicación:** Uso de protocolos como HTTP y DNS para acceder al servidor web mediante el nombre de dominio disneyplus.com.

La interacción de estas capas permitió que un dispositivo en la red doméstica pudiera acceder correctamente a un servidor ubicado en una red empresarial a través de una red WAN simulada.

## 10. Desarrollo del Laboratorio
El desarrollo del laboratorio se realizó en varias etapas.

Inicialmente, se diseñó la topología básica conectando la red doméstica Casa Pérez con la red empresarial Disney+ mediante el dispositivo CloudPT para simular la conexión a Internet.

En la red Casa Pérez se conectaron los dispositivos finales (laptop y access point) al switch, y este al router 2811, el cual actuaría como puerta de enlace hacia la WAN. El smartphone fue configurado para conectarse de forma inalámbrica al access point.

En la red empresarial Disney+ se conectaron los tres servidores (Servidor Web, DNS y DHCP) al switch 2960-24TT, y este al router empresarial 2811.

Posteriormente, se configuró el direccionamiento IP de cada red, asignando el segmento 192.168.2.0/24 para Casa Pérez y 192.168.1.0/24 para Disney+. Los servidores fueron configurados con direcciones IP estáticas, mientras que los dispositivos clientes obtuvieron su configuración mediante DHCP.

Durante la fase inicial se presentaron dificultades al intentar establecer la conexión WAN mediante CloudPT. Como alternativa temporal, se utilizó un router 1941 para simular la interconexión entre redes. Finalmente, tras realizar los ajustes necesarios en la configuración serial y un trabajo de investigación usando algunas herramientas de Inteligencia Artificial [5] o el análisis de algunos videos encontrados en Youtube [3], [4], se logró establecer correctamente la comunicación utilizando CloudPT.

Una vez completada la configuración, se realizaron pruebas de conectividad y acceso al servidor web mediante la resolución del dominio disneyplus.com.

## 11. Pruebas de Conectividad
Para verificar el correcto funcionamiento de la red, se realizaron diversas pruebas de conectividad.

Primero, se utilizó el comando ping para comprobar la comunicación entre dispositivos dentro de la misma red (LAN), confirmando que los equipos podían intercambiar paquetes correctamente.

Posteriormente, se realizó una prueba de conectividad entre redes, verificando que la red Casa Pérez pudiera comunicarse con la red empresarial Disney+ a través de la WAN simulada.

Finalmente, se probó el acceso al servidor web ingresando el dominio disneyplus.com en el navegador del dispositivo cliente. El proceso incluyó:

1. Resolución del nombre mediante el servidor DNS.
2. Establecimiento de la conexión HTTP con el servidor web.
3. Visualización del contenido alojado en el servidor.

Las pruebas confirmaron que la configuración de direccionamiento IP, servicios de red y enrutamiento fue implementada correctamente.

Figura 4. Prueba funcionamiento servidor DNS y conexión HTTP
![WhatsApp Image 2026-02-21 at 09 00 28](https://github.com/user-attachments/assets/17b971a2-83aa-46f3-8edd-5d27e003de40)



## 12. Problemas y Desafíos Encontrados
Durante el desarrollo del laboratorio se presentaron diversas dificultades técnicas relacionadas principalmente con el uso del dispositivo CloudPT en Cisco Packet Tracer.

### 12.1 Limitación en la creación de puentes Ethernet

La CloudPT solo permite la creación de puentes entre interfaces de diferente tipo. Al intentar conectar el Home Router y el Switch utilizando puertos Ethernet, el sistema no mostraba los puertos disponibles para la conexión, impidiendo establecer el enlace deseado.

### 12.2 Error “Overlaps with Vlan1”

Al configurar el Home Router con una dirección IP del rango 192.168.0.x en el puerto WAN, se generó el mensaje de error “overlaps with Vlan1”. Este error ocurre cuando se intenta asignar una dirección IP que pertenece al mismo segmento utilizado por la interfaz LAN del router, provocando un conflicto de redes superpuestas.

Este problema evidenció la importancia de utilizar segmentos de red diferentes en cada interfaz del router para evitar conflictos de direccionamiento.

### 12.3 La CloudPT no realiza enrutamiento

Se identificó que la CloudPT no funciona como un router, sino como un puente transparente (bridge). Esto significa que no enruta tráfico entre redes distintas, sino que únicamente permite el paso de tráfico dentro del mismo segmento de red.

En consecuencia, cuando se intentó comunicar dispositivos pertenecientes a redes diferentes (por ejemplo, 192.168.1.x y 10.0.0.x), la comunicación no fue posible directamente a través de la Cloud.

### 12.4 Fallo en solicitudes DHCP

Se presentó el error “DHCP request failed” cuando los dispositivos cliente estaban en un segmento de red distinto al servidor DHCP. Debido a que la CloudPT no enruta solicitudes entre redes diferentes, las peticiones DHCP no podían alcanzar el servidor, impidiendo la asignación automática de direcciones IP.

### 12.5 Solución Implementada

Como alternativa temporal, se utilizó un router 1941 para simular la interconexión WAN entre ambas redes, permitiendo el enrutamiento adecuado entre segmentos distintos. Posteriormente, tras realizar ajustes en la configuración de interfaces y segmentación IP además del asesoramiento de herramientas de Inteligencia Artificial [5] y la búsqueda de videos tutoriales en YouTube [3], [4], se logró establecer correctamente la comunicación utilizando CloudPT de manera funcional.

## 13. Conclusiones
El desarrollo de este laboratorio permitió comprender de manera práctica la interconexión entre redes LAN y WAN, así como la implementación de una arquitectura cliente-servidor en un entorno simulado.

Se logró establecer comunicación entre una red doméstica y una red empresarial utilizando segmentación IP diferente, servicios como DHCP y DNS, y protocolos como HTTP e ICMP. Esto permitió evidenciar cómo múltiples capas del modelo OSI interactúan para permitir la comunicación exitosa entre dispositivos.

Los problemas encontrados durante la configuración del CloudPT reforzaron la importancia de comprender la diferencia entre dispositivos de enrutamiento y dispositivos de puenteo, así como la correcta planificación del direccionamiento IP para evitar conflictos de red.

En conclusión, el laboratorio no solo permitió aplicar conceptos teóricos de redes de datos, sino también desarrollar habilidades de análisis, resolución de problemas y configuración práctica en Cisco Packet Tracer [1]![alt](url).

## 14. Referencias (Norma IEEE)
[1] Cisco Packet Tracer, Version 9.0. Cisco Networking Academy.

[2] Cisco Networking Academy, “Introduction to Networks,” NetAcad Course Materials.

[3] “Cómo conectar Cloud-PT en Cisco Packet Tracer,” YouTube. Disponible en: https://www.youtube.com/watch?v=Xy7zTGzaHeA

[4] “Configuración de Cloud en Cisco Packet Tracer,” YouTube. Disponible en: https://www.youtube.com/watch?v=gMCzE0ZAroM

[5] Claude, asistente de Inteligencia Artificial generativa, Anthropic.

## 15. Declaración de Uso de Inteligencia Artificial
Durante el desarrollo del presente laboratorio se utilizó el asistente de Inteligencia Artificial Claude como herramienta de apoyo para resolver dudas técnicas relacionadas con la simulación y configuración de la red en Cisco Packet Tracer.

El uso de la IA se limitó a la consulta de conceptos técnicos y orientación en la solución de errores específicos encontrados durante la práctica. Entre las consultas realizadas se incluyen:

Funcionamiento de la Cloud-PT y sus limitaciones.

Motivo del error “overlaps with Vlan1” al configurar el Home Router.

Causas del mensaje “DHCP request failed” cuando existen redes diferentes.

Configuración correcta de un servidor con IP estática y servicio DHCP.

Diferencia entre el comportamiento de la Cloud-PT y un router real.

Verificación de direccionamiento IP y segmentación de red.

La información proporcionada por el asistente fue validada mediante pruebas prácticas dentro del entorno de simulación, revisión del direccionamiento IP configurado y contraste con el material oficial del curso. Las soluciones sugeridas coincidieron con el comportamiento observado en Cisco Packet Tracer, lo que permitió corregir errores de configuración y completar exitosamente la topología propuesta.

El asistente fue utilizado únicamente como herramienta de apoyo académico y no como sustituto del proceso de aprendizaje ni del desarrollo propio del laboratorio.