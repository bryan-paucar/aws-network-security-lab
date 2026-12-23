# Laboratorio de Seguridad de Redes en AWS

## Descripción del proyecto

Diseño, implementación y validación de una arquitectura de red segura en **Amazon Web Services (AWS)**, aplicando principios de segmentación de redes, seguridad perimetral y control de acceso.

El laboratorio implementa una infraestructura basada en una Virtual Private Cloud (VPC), distribuida en subredes públicas y privadas y desplegada en dos zonas de disponibilidad. Se incorporan mecanismos de filtrado mediante Security Groups y Network ACLs, así como acceso administrativo seguro a los recursos privados mediante un servidor bastión.

**Región de AWS:** US East (N. Virginia) — `us-east-1`.

## Arquitectura de red

La infraestructura se construyó sobre una VPC con el bloque CIDR `10.20.0.0/16`, distribuida en seis subredes y dos zonas de disponibilidad.

### Diagrama de arquitectura

El siguiente diagrama representa la arquitectura de red implementada, incluyendo la segmentación de subredes, los componentes de conectividad y los mecanismos de seguridad configurados.

![Arquitectura de seguridad de red AWS](arquitectura/aws-network-security-architecture.png)

El archivo original del diagrama, editable mediante diagrams.net, también está disponible:

[Consultar o descargar el diagrama editable](arquitectura/aws-network-security-architecture.drawio).

### Componentes principales

- **Amazon VPC:** red virtual aislada para desplegar y organizar los recursos.
- **Subredes públicas:** alojan los recursos que necesitan conectividad directa con Internet.
- **Subredes privadas:** alojan recursos internos sin exposición directa mediante direcciones IP públicas.
- **Internet Gateway:** proporciona conectividad entre la VPC e Internet.
- **Tablas de rutas:** determinan el encaminamiento del tráfico de red.
- **Security Groups:** cortafuegos con estado asociados a las instancias EC2.
- **Network ACLs:** listas de control de acceso sin estado aplicadas a nivel de subred.
- **Amazon EC2:** instancias Linux utilizadas para desplegar y probar los servicios.
- **Servidor bastión:** instancia pública que permite administrar el servidor privado mediante conexiones SSH, sin necesidad de asignarle una dirección IP pública.

## Distribución de subredes

La VPC se distribuye en dos zonas de disponibilidad para organizar los recursos y separar los segmentos públicos y privados.

| Subred | Tipo | Zona de disponibilidad | CIDR |
|---|---|---|---|
| BFPAPublicNet01 | Pública | us-east-1a | `10.20.1.0/24` |
| BFPAPublicNet02 | Pública | us-east-1b | `10.20.2.0/24` |
| BFPAPrivateNet03 | Privada | us-east-1a | `10.20.3.0/24` |
| BFPAPrivateNet04 | Privada | us-east-1b | `10.20.4.0/24` |
| BFPAPrivateNet05 | Privada | us-east-1a | `10.20.5.0/24` |
| BFPAPrivateNet06 | Privada | us-east-1b | `10.20.6.0/24` |

## Infraestructura desplegada

### Servidor A — Servidor público y bastión

- Sistema operativo: Amazon Linux 2023.
- Dirección IP privada: `10.20.1.100`.
- Dirección IP pública: asignada por AWS.
- Servicio web: Apache HTTP Server.
- Acceso HTTP desde Internet.
- Función de servidor bastión para administrar el servidor privado mediante SSH.

### Servidor B — Servidor privado

- Sistema operativo: Amazon Linux 2023.
- Dirección IP privada: `10.20.4.100`.
- Sin dirección IP pública.
- Acceso administrativo SSH mediante el servidor bastión.
- Comunicación interna controlada mediante Security Groups y Network ACLs.

## Políticas de seguridad

### Security Groups

Se configuraron dos grupos de seguridad para controlar el tráfico de las instancias EC2:

- **BFPAPublicsg:** asociado al servidor público.
- **BFPAPrivatesg:** asociado al servidor privado.

Las reglas controlan:

- Acceso SSH para administración remota.
- Acceso HTTP al servidor público.
- Tráfico ICMP para pruebas de conectividad.
- Comunicación controlada entre los servidores público y privado.
- Tráfico DNS y HTTPS de salida.

Los Security Groups son mecanismos de filtrado con estado (*stateful*), por lo que permiten automáticamente el tráfico de respuesta de las conexiones autorizadas.

### Network ACLs

Se configuraron listas de control de acceso a nivel de subred para complementar la protección proporcionada por los Security Groups:

- **BFPA12acl:** ACL utilizada para el filtrado de tráfico de la red pública.
- **BFPA34acl:** ACL utilizada para el filtrado de tráfico de la red privada.

Las reglas implementadas incluyen:

- Filtrado de tráfico entrante y saliente.
- Permisos específicos para SSH, HTTP, HTTPS e ICMP.
- Control de puertos TCP y puertos efímeros.
- Permisos y bloqueos selectivos según direcciones IP.
- Aplicación de reglas mediante prioridades numéricas.

Las Network ACLs son mecanismos sin estado (*stateless*), por lo que es necesario controlar tanto el tráfico de entrada como el de salida.

La configuración detallada de las reglas se encuentra en [`configuracion/reglas-seguridad.md`](configuracion/reglas-seguridad.md).

## Pruebas y validación

Se realizaron pruebas prácticas para comprobar la conectividad entre instancias, el acceso a los servicios y el funcionamiento de las políticas de seguridad.

| Prueba | Resultado |
|---|---|
| Ping desde el equipo local al servidor A | Correcto |
| Acceso HTTP al servidor A | Correcto |
| Ping desde A hacia B | Permitido |
| Ping hacia `8.8.8.8` | Permitido |
| Ping hacia `8.8.4.4` | Bloqueado |
| HTTPS hacia `www.madrid.org` | Permitido (HTTP 200) |
| HTTPS hacia `raices.madrid.org` | Bloqueado (Connection timed out) |
| Acceso SSH al servidor B mediante bastión | Correcto |
| Ping desde B hacia A | Permitido |

Las pruebas permitieron verificar el funcionamiento de la segmentación de red, el filtrado de tráfico y el acceso administrativo mediante el servidor bastión.

Las evidencias de estas comprobaciones están disponibles en la carpeta [`capturas/`](capturas/README.md).

## Tecnologías y servicios utilizados

- Amazon Web Services (AWS).
- Amazon VPC.
- Amazon EC2.
- Security Groups.
- Network ACLs.
- Internet Gateway.
- Tablas de rutas.
- Amazon Linux 2023.
- Apache HTTP Server.
- SSH y ProxyCommand.
- Protocolos TCP/IP, ICMP, HTTP y HTTPS.

## Estructura del repositorio

```text
aws-network-security-lab/
│
├── README.md
│
├── arquitectura/
│   ├── aws-network-security-architecture.png
│   └── aws-network-security-architecture.drawio
│
├── capturas/
│   ├── README.md
│   ├── 01-vpc-y-mapa-de-recursos.png
│   ├── 02-listado-de-subredes.png
│   ├── ...
│   └── 26-prueba-ping-desde-equipo-local-servidor-publico.png
│
└── configuracion/
    └── reglas-seguridad.md
```

La carpeta `arquitectura/` contiene el diagrama visual de la infraestructura AWS y su archivo fuente editable.

La carpeta `capturas/` contiene 26 evidencias visuales de la infraestructura desplegada, la configuración de seguridad y las pruebas de conectividad. Su archivo README incluye un índice para facilitar la consulta de cada evidencia.

## Estado del proyecto

**Implementación, pruebas y documentación técnica completadas.**

La infraestructura desplegada en AWS fue eliminada después de completar las comprobaciones, con el objetivo de evitar costes innecesarios.

El repositorio conserva las evidencias visuales y la documentación técnica del laboratorio.

---

*Laboratorio práctico de arquitectura cloud, segmentación de redes y seguridad perimetral en Amazon Web Services.*