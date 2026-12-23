# Evidencias del laboratorio AWS

Este directorio contiene las evidencias visuales de la arquitectura de red implementada en AWS, la configuración de los mecanismos de seguridad y las pruebas realizadas para validar su funcionamiento.

Se incluyen **26 capturas**, organizadas por categorías para facilitar su consulta y seguimiento.

## 1. Arquitectura de red y VPC

| Nº | Evidencia | Descripción |
|---|---|---|
| 01 | [VPC y mapa de recursos](01-vpc-y-mapa-de-recursos.png) | Vista general de la VPC y sus recursos asociados. |
| 02 | [Listado de subredes](02-listado-de-subredes.png) | Subredes públicas y privadas desplegadas. |
| 03 | [Internet Gateway](03-internet-gateway-bfp%20aigw.png) | Puerta de enlace de Internet asociada a la VPC. |

## 2. Tablas de rutas

| Nº | Evidencia | Descripción |
|---|---|---|
| 04 | [Tabla de rutas pública](04-tabla-rutas-publica.png) | Rutas de las subredes públicas y salida hacia Internet. |
| 05 | [Asociaciones de subredes públicas](05-asociaciones-subredes-publicas.png) | Subredes asociadas a la tabla de rutas pública. |
| 06 | [Tabla de rutas privada](06-tabla-rutas-privada.png) | Configuración de rutas de las subredes privadas. |
| 07 | [Asociaciones de subredes privadas](07-asociaciones-subredes-privadas.png) | Subredes asociadas a la tabla de rutas privada. |

## 3. Security Groups

### Grupo de seguridad público

| Nº | Evidencia | Descripción |
|---|---|---|
| 08 | [Reglas de entrada](08-reglas-entrada-security-group-publico.png) | Permisos de tráfico entrante del servidor público. |
| 09 | [Reglas de salida](09-reglas-salida-security-group-publico.png) | Permisos de tráfico saliente del servidor público. |

### Grupo de seguridad privado

| Nº | Evidencia | Descripción |
|---|---|---|
| 10 | [Reglas de entrada](10-reglas-entrada-security-group-privado.png) | Permisos de tráfico entrante del servidor privado. |
| 11 | [Reglas de salida](11-reglas-salida-security-group-privado.png) | Permisos de tráfico saliente del servidor privado. |

## 4. Instancias EC2

### Servidor público

| Nº | Evidencia | Descripción |
|---|---|---|
| 12 | [Instancia EC2 pública](12-instancia-ec2-servidor-publico.png) | Detalles de la instancia que actúa como servidor público y bastión. |
| 13 | [Seguridad del servidor público](13-seguridad-instancia-servidor-publico.png) | Grupo de seguridad y reglas asociadas a la instancia. |

### Servidor privado

| Nº | Evidencia | Descripción |
|---|---|---|
| 14 | [Instancia EC2 privada](14-instancia-ec2-servidor-privado.png) | Detalles de la instancia ubicada en la subred privada. |
| 15 | [Seguridad del servidor privado](15-seguridad-instancia-servidor-privado.png) | Grupo de seguridad y reglas asociadas a la instancia. |

## 5. Network ACLs

### ACL privada

| Nº | Evidencia | Descripción |
|---|---|---|
| 16 | [Reglas de entrada](16-acl-privada-reglas-entrada.png) | Filtrado del tráfico entrante en las subredes privadas. |
| 17 | [Reglas de salida](17-acl-privada-reglas-salida.png) | Filtrado del tráfico saliente en las subredes privadas. |

### ACL pública

| Nº | Evidencia | Descripción |
|---|---|---|
| 18 | [Reglas de entrada](18-acl-publica-reglas-entrada.png) | Filtrado del tráfico entrante en las subredes públicas. |
| 19 | [Reglas de salida](19-acl-publica-reglas-salida.png) | Filtrado del tráfico saliente en las subredes públicas. |

## 6. Pruebas de conectividad y seguridad

| Nº | Evidencia | Descripción |
|---|---|---|
| 20 | [Acceso HTTP al servidor público](20-prueba-acceso-http-servidor-publico.png) | Verificación del acceso al servidor web desde Internet. |
| 21 | [Ping del servidor público al privado](21-prueba-ping-servidor-publico-a-privado.png) | Comprobación de conectividad ICMP entre ambas instancias. |
| 22 | [ICMP permitido y bloqueado](22-prueba-ping-icmp-permitido-y-bloqueado.png) | Verificación del filtrado de tráfico ICMP hacia diferentes destinos. |
| 23 | [HTTPS permitido](23-prueba-https-permitido.png) | Comprobación de acceso HTTPS a un destino autorizado. |
| 24 | [HTTPS bloqueado](24-prueba-https-bloqueado.png) | Comprobación del bloqueo HTTPS a un destino restringido. |
| 25 | [SSH mediante servidor bastión](25-prueba-ssh-bastion-y-conectividad-privado-publico.png) | Acceso SSH al servidor privado a través del servidor público. |
| 26 | [Ping desde el equipo local](26-prueba-ping-desde-equipo-local-servidor-publico.png) | Verificación de conectividad desde el equipo local al servidor público. |

---

**Nota:** Las capturas constituyen las evidencias de la configuración y las pruebas realizadas durante el laboratorio. La infraestructura AWS fue eliminada tras finalizar las comprobaciones para evitar costes innecesarios.
