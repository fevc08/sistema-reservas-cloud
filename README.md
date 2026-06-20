# ☁️ Sistema de Reservas Cloud - Arquitectura en Microservicios

## 1. Objetivo del Proyecto
El objetivo de este proyecto es diseñar una arquitectura en la nube para un sistema de reservas corporativo que sea escalable, seguro y eficiente. La solución está diseñada para adaptarse automáticamente a los picos de demanda y garantizar un tiempo de respuesta rápido, manteniendo la privacidad de la información.

## 2. Diagrama de Arquitectura
![Diagrama de Arquitectura](docs/diagrama_de_arquitectura.png)
*(Nota: El diagrama adjunto representa el Nivel 2 del Modelo C4: Contenedores, detallando las interacciones entre la interfaz, el balanceador y los servicios independientes).*

## 3. Decisiones Arquitectónicas y Justificación Técnica

Basándonos en los pilares del **AWS Well-Architected Framework** y los principios de **Sobriedad Digital**, se han tomado las siguientes decisiones de diseño:

### A. Arquitectura Orientada a Microservicios (Modularidad y Resiliencia)
El sistema monolítico tradicional se ha dividido en tres microservicios independientes (Usuarios, Reservas, Notificaciones), todos contenedorizados con **Docker**.
*   **Justificación:** Esto permite el escalado horizontal independiente. Si el servicio de reservas recibe un pico de tráfico, solo ese contenedor se escala, optimizando el uso de recursos computacionales y evitando el sobreaprovisionamiento de todo el sistema. Además, si el servicio de notificaciones falla, el motor de reservas sigue operando con normalidad (Resiliencia).

### B. Bases de Datos Segregadas por Servicio
Se implementó el patrón *Database-per-service* (Base de datos por servicio).
*   **Servicio de Usuarios (PostgreSQL):** Almacena credenciales e información personal. Se eligió una base de datos relacional para garantizar la integridad referencial, el cumplimiento normativo (ACID) y la encriptación estricta de datos sensibles.
*   **Servicio de Reservas (DynamoDB):** Se optó por una base de datos NoSQL de alta velocidad para manejar lecturas/escrituras masivas concurrentes y prevenir colisiones al verificar la disponibilidad de espacios en tiempo real.

### C. Balanceador de Carga y Escalabilidad Elástica
Toda la comunicación desde la Aplicación Web pasa por un Balanceador de Carga.
*   **Justificación:** El balanceador distribuye el tráfico equitativamente. Trabaja en conjunto con reglas de *Auto-Scaling* para inyectar nuevos contenedores Docker cuando la CPU supera el 70% de uso.

### D. Sobriedad Digital y Frontend Optimizado
La capa de presentación utiliza herramientas de bajo impacto (Vite) para la construcción rápida de la UI, distribuidas a través de una CDN global.
*   **Justificación Ecológica:** Alojar el frontend estático en una CDN reduce drásticamente las peticiones a los servidores backend. Además, el escalado elástico del balanceador de carga permite "apagar" contenedores Docker durante las horas de baja demanda nocturna, reduciendo la huella de carbono y el consumo energético (Eficiencia y Sostenibilidad).