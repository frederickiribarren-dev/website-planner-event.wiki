Especificación Técnica de Procesos: Gestión de Concurrencia e Integridad
Este documento proporciona una explicación detallada de los modelos de procesos diseñados para la plataforma de Fenrir SPA, analizando la vulnerabilidad de los métodos manuales y la robustez de la arquitectura propuesta en Laravel 12 y MySQL.

1. Escenario de Falla: Proceso Manual (AS-IS)
La Figura 1 ilustra la problemática central identificada durante la fase de diagnóstico: la Condición de Carrera (Race Condition) derivada de un flujo no transaccional.

Figura 1: Modelado de Escritura No Atómica en Registro Manual
<img width="1600" height="699" alt="Diagrama_duplicidad" src="https://github.com/user-attachments/assets/be4f3188-8bf4-4d86-af74-a6430a45c761" />

Explicación:
Acceso Concurrente: Los carriles de "Invitado A" e "Invitado B" muestran una solicitud simultánea de apertura del archivo compartido. Ambos reciben un estado desactualizado ("Regalo X Disponible") porque el sistema manual no bloquea la lectura durante la intención de compra.

Falla de Atomicidad: Debido a que el "Registro Manual" no es un motor transaccional, permite que ambos invitados realicen la "Compra Física" basándose en datos obsoletos.

Resultado: El evento final "Estado Inconsistente Detectado" confirma que el proceso manual permite que un mismo recurso sea asignado a múltiples usuarios, generando duplicidad de datos.

2. Arquitectura de Solución: Sistema Transaccional (TO-BE)
La Figura 2 detalla la implementación lógica en el backend para mitigar los fallos detectados en el modelo anterior, utilizando las capacidades nativas de Laravel 12 y  de MySQL.

Figura 2: Arquitectura de Reserva con Bloqueo de Base de Datos
<img width="1840" height="739" alt="Diagrama_reserva_regalo" src="https://github.com/user-attachments/assets/1b8cd907-3364-4bc6-89f9-fc1aa000d9db" />

Explicación:
Database Transaction (Laravel): Al recibir la petición POST, el carril de Laravel inicia un túnel transaccional ACID (BEGIN TRANSACTION). Esto asegura que todas las operaciones dentro del bloque se completen con éxito o ninguna se aplique.

Row Locking (MySQL - SELECT FOR UPDATE): El proceso clave ocurre en la comunicación con la base de datos. Se ejecuta un bloqueo exclusivo sobre la fila del regalo (FOR UPDATE), impidiendo que cualquier otro proceso lea o escriba sobre ese registro específico hasta que la transacción actual termine.

Compuerta de Decisión Atómica: El sistema valida la disponibilidad en milisegundos.

Éxito (COMMIT): Si el regalo sigue libre, se actualiza el estado y se confirma la transacción, enviando un HTTP 200 OK.

Conflicto (ROLLBACK): Si otro proceso bloqueó la fila previamente, el sistema revierte la acción y responde con un HTTP 409 Conflict, garantizando que la integridad de la lista de regalos sea absoluta.