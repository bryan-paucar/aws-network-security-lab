# Configuración de reglas de seguridad en AWS

## 1. Introducción

Este documento recoge las políticas de seguridad configuradas en la arquitectura de red de AWS durante la implementación del laboratorio.

Se utilizaron dos mecanismos principales de control del tráfico:

- **Security Groups:** cortafuegos con estado (*Stateful*) asociados a las instancias EC2.
- **Network ACLs:** listas de control de acceso sin estado (*Stateless*) aplicadas a nivel de subred.

El objetivo es controlar las comunicaciones entre los servidores, las subredes y las redes externas, aplicando principios de segmentación de red y control de acceso.

---

## 2. Security Groups

Se configuraron dos grupos de seguridad para controlar el tráfico de las instancias EC2.

### 2.1. BFPAPublicsg

Grupo de seguridad asociado a `BFPAServidorPublico`.

**Reglas de entrada (Inbound)**

| Tipo | Protocolo | Puerto | Origen | Acción |
|---|---|---|---|---|
| SSH | TCP | 22 | `0.0.0.0/0` | Permitir |
| HTTP | TCP | 80 | `0.0.0.0/0` | Permitir |
| ICMP IPv4 | ICMP | Todos | `0.0.0.0/0` | Permitir |
| HTTP | TCP | 80 | `BFPAPrivatesg` | Permitir |

**Reglas de salida (Outbound)**

| Tipo | Protocolo | Puerto | Destino | Acción |
|---|---|---|---|---|
| ICMP IPv4 | ICMP | Todos | `0.0.0.0/0` | Permitir |
| HTTP | TCP | 80 | `0.0.0.0/0` | Permitir |
| HTTPS | TCP | 443 | `0.0.0.0/0` | Permitir |
| DNS UDP | UDP | 53 | `0.0.0.0/0` | Permitir |
| DNS TCP | TCP | 53 | `0.0.0.0/0` | Permitir |
| SSH | TCP | 22 | `BFPAPrivatesg` | Permitir |

### 2.2. BFPAPrivatesg

Grupo de seguridad asociado a `BFPAServidorPrivado`.

**Reglas de entrada (Inbound)**

| Tipo | Protocolo | Puerto | Origen | Acción |
|---|---|---|---|---|
| ICMP IPv4 | ICMP | Todos | `BFPAPublicsg` | Permitir |
| SSH | TCP | 22 | `BFPAPublicsg` | Permitir |
| HTTP | TCP | 80 | `10.20.2.0/24` | Permitir |

**Reglas de salida (Outbound)**

| Tipo | Protocolo | Puerto | Destino | Acción |
|---|---|---|---|---|
| ICMP IPv4 | ICMP | Todos | `BFPAPublicsg` | Permitir |
| HTTP | TCP | 80 | `BFPAPublicsg` | Permitir |

Los Security Groups son mecanismos de filtrado con estado (*stateful*). Esto significa que el tráfico de respuesta de las conexiones autorizadas se permite automáticamente, sin necesidad de crear reglas específicas para las respuestas.

---

## 3. Network ACLs

Las Network ACLs aplican filtrado sin estado (*stateless*) a nivel de subred. Por tanto, es necesario contemplar tanto el tráfico entrante como el saliente.

Las reglas se evalúan siguiendo su número de prioridad, empezando por el número más bajo. Cuando una regla coincide con el tráfico, se aplica su acción correspondiente.

### 3.1. BFPA12acl — ACL pública

**Reglas de entrada (Inbound)**

| Nº | Tipo | Protocolo | Puerto | Origen | Acción |
|---:|---|---|---|---|---|
| 10 | SSH | TCP | 22 | `0.0.0.0/0` | ALLOW |
| 11 | HTTP | TCP | 80 | `0.0.0.0/0` | ALLOW |
| 40 | Puertos efímeros | TCP | 1024-65535 | `0.0.0.0/0` | ALLOW |
| 50 | ICMP IPv4 | ICMP | Todos | `0.0.0.0/0` | ALLOW |
| * | Regla predeterminada | Todos | Todos | Todos | DENY |

**Reglas de salida (Outbound)**

| Nº | Tipo | Protocolo | Puerto | Destino | Acción |
|---:|---|---|---|---|---|
| 10 | Puertos efímeros | TCP | 1024-65535 | `0.0.0.0/0` | ALLOW |
| 30 | SSH | TCP | 22 | `10.20.0.0/16` | ALLOW |
| 35 | HTTPS | TCP | 443 | `195.77.128.114/32` | DENY |
| 40 | HTTP | TCP | 80 | `0.0.0.0/0` | ALLOW |
| 41 | HTTPS | TCP | 443 | `0.0.0.0/0` | ALLOW |
| 45 | ICMP IPv4 | ICMP | Todos | `8.8.4.4/32` | DENY |
| 50 | ICMP IPv4 | ICMP | Todos | `0.0.0.0/0` | ALLOW |
| * | Regla predeterminada | Todos | Todos | Todos | DENY |

La ACL pública contiene reglas específicas de denegación para determinados destinos. Estas reglas tienen prioridad sobre las reglas generales de permiso debido a su número de orden inferior.

### 3.2. BFPA34acl — ACL privada

**Reglas de entrada (Inbound)**

| Nº | Tipo | Protocolo | Puerto | Origen | Acción |
|---:|---|---|---|---|---|
| 100 | SSH | TCP | 22 | `10.20.1.100/32` | ALLOW |
| 110 | ICMP IPv4 | ICMP | Todos | `10.20.0.0/16` | ALLOW |
| * | Regla predeterminada | Todos | Todos | Todos | DENY |

**Reglas de salida (Outbound)**

| Nº | Tipo | Protocolo | Puerto | Destino | Acción |
|---:|---|---|---|---|---|
| 100 | ICMP IPv4 | ICMP | Todos | `10.20.0.0/16` | ALLOW |
| 110 | Puertos efímeros | TCP | 1024-65535 | `10.20.1.100/32` | ALLOW |
| * | Regla predeterminada | Todos | Todos | Todos | DENY |

Las asociaciones concretas de las ACL con las subredes no se detallan en este documento porque no disponemos de evidencias suficientes para identificar todas ellas.

---

## 4. Explicación de las políticas de seguridad

### 4.1. Acceso SSH mediante servidor bastión

El servidor público actúa como punto de entrada administrativo hacia la infraestructura privada.

El acceso SSH al servidor privado se permite desde el grupo de seguridad público y desde la dirección IP privada del servidor bastión (`10.20.1.100/32`) mediante las reglas correspondientes de la ACL privada.

De esta manera, el servidor privado no necesita una dirección IP pública para permitir su administración remota.

### 4.2. Publicación del servicio web

El servidor público ejecuta Apache HTTP Server y permite conexiones HTTP a través del puerto TCP 80.

La regla de entrada correspondiente permite acceder al servicio web desde Internet.

### 4.3. Control de conectividad ICMP

Se utilizaron reglas ICMP para comprobar la comunicación entre servidores y destinos externos.

La ACL pública permite ICMP de forma general, pero incluye una regla específica de denegación para `8.8.4.4/32`.

Como las reglas se evalúan por prioridad numérica ascendente, la denegación específica se aplica antes que la regla general de permiso.

### 4.4. Filtrado HTTPS

Se configuró una regla de denegación HTTPS (TCP 443) para el destino `195.77.128.114/32`, seguida de una regla general de permiso HTTPS.

Se realizaron pruebas con `curl` hacia diferentes dominios:

- `raices.madrid.org`: la conexión terminó por tiempo de espera agotado (*Connection timed out*).
- `www.madrid.org`: se obtuvo una respuesta HTTP 200.

Estas pruebas permitieron comprobar el comportamiento del filtrado HTTPS configurado.

---

## 5. Resultados de las pruebas

| Prueba | Resultado esperado | Resultado obtenido |
|---|---|---|
| Ping al servidor público desde el equipo local | Permitido | Correcto |
| Acceso HTTP al servidor público | Permitido | Correcto |
| Ping desde el servidor A hacia el servidor B | Permitido | Correcto |
| Ping a `8.8.8.8` | Permitido | Correcto |
| Ping a `8.8.4.4` | Bloqueado | Correcto |
| HTTPS a `raices.madrid.org` | Bloqueado | Connection timed out |
| HTTPS a `www.madrid.org` | Permitido | HTTP 200 |
| Acceso SSH al servidor privado mediante bastión | Permitido | Correcto |
| Ping desde el servidor B hacia el servidor A | Permitido | Correcto |

---

## 6. Consideraciones técnicas

- Los Security Groups son mecanismos de filtrado con estado (*stateful*).
- Las Network ACLs son mecanismos de filtrado sin estado (*stateless*).
- Las reglas de las ACL se procesan por orden numérico ascendente.
- La regla `*` representa la denegación predeterminada.
- Los puertos TCP 1024-65535 se utilizaron para permitir tráfico de respuesta en las comunicaciones correspondientes.
- Las reglas de seguridad deben analizarse conjuntamente para comprender el tráfico permitido o bloqueado.
- El acceso SSH al servidor público estaba permitido desde `0.0.0.0/0`, por lo que una posible mejora sería restringirlo a una dirección IP administrativa concreta.

## 7. Estado de la configuración

La configuración descrita corresponde a las reglas implementadas y probadas durante el laboratorio en AWS.

Las instancias EC2 utilizaban Amazon Linux 2023 y la infraestructura se eliminó posteriormente para evitar costes de mantenimiento.

Este documento conserva las reglas, decisiones de seguridad y resultados de las pruebas realizadas durante la implementación.
