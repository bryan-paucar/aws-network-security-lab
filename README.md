# Laboratorio de Seguridad de Redes en AWS

## Descripción del proyecto

Diseño e implementación de una arquitectura de red segura en Amazon Web Services (AWS), aplicando principios de segmentación de red, control de acceso y seguridad perimetral.

La infraestructura utiliza una red privada virtual (VPC) distribuida en varias subredes públicas y privadas, con mecanismos de filtrado de tráfico y acceso remoto seguro mediante un servidor bastión.

**Región:** US East (N. Virginia).

## Arquitectura de red

Se implementó una VPC con el rango de direcciones `10.20.0.0/16`, distribuida en seis subredes y dos zonas de disponibilidad.

### Componentes principales

- **VPC:** red privada virtual para aislar los recursos.
- **Subredes públicas:** permiten alojar servicios accesibles desde Internet.
- **Subredes privadas:** aíslan los recursos internos y evitan su exposición directa.
- **Internet Gateway:** proporciona conectividad entre la VPC e Internet.
- **Tablas de rutas:** controlan el encaminamiento del tráfico.
- **Security Groups:** aplican reglas de filtrado con estado a las instancias.
- **Network ACLs:** filtran tráfico entrante y saliente a nivel de subred.
- **Instancias EC2:** alojan los servidores Linux.
- **Servidor bastión:** permite administrar recursos privados mediante SSH.

## Distribución de subredes

| Subred | Tipo | Zona de disponibilidad | CIDR |
|---|---|---|---|
| PublicNet01 | Pública | us-east-1a | 10.20.1.0/24 |
| PublicNet02 | Pública | us-east-1b | 10.20.2.0/24 |
| PrivateNet03 | Privada | us-east-1a | 10.20.3.0/24 |
| PrivateNet04 | Privada | us-east-1b | 10.20.4.0/24 |
| PrivateNet05 | Privada | us-east-1a | 10.20.5.0/24 |
| PrivateNet06 | Privada | us-east-1b | 10.20.6.0/24 |

## Infraestructura desplegada

### Servidor A — Público

- Sistema operativo: Amazon Linux.
- Dirección IP privada: `10.20.1.100`.
- Servicio web: Apache HTTP Server.
- Acceso HTTP desde Internet.
- Función de bastión para administrar el servidor privado.

### Servidor B — Privado

- Sistema operativo: Amazon Linux.
- Dirección IP privada: `10.20.4.100`.
- Sin dirección IP pública.
- Acceso administrativo SSH a través del servidor A.

## Políticas de seguridad

### Security Groups

Se configuraron reglas de entrada y salida para controlar las comunicaciones de las instancias:

- Acceso SSH para administración remota.
- Acceso HTTP al servidor web.
- Tráfico ICMP para pruebas de conectividad.
- Comunicación controlada entre los servidores público y privado.
- Restricción de conexiones según origen, destino y protocolo.

### Network ACLs

Se implementaron listas de control de acceso sin estado a nivel de subred:

- Reglas de entrada y salida.
- Permisos específicos para SSH, HTTP, HTTPS e ICMP.
- Control de puertos TCP.
- Bloqueo selectivo de destinos y tráfico.
- Aplicación de reglas mediante prioridades numéricas.

## Pruebas y validación

Se realizaron comprobaciones para verificar la conectividad y el funcionamiento de las políticas de seguridad:

| Prueba | Resultado |
|---|---|
| Ping desde el equipo local al servidor A | Correcto |
| Acceso HTTP al servidor A | Correcto |
| Ping desde A hacia B | Permitido |
| Ping hacia 8.8.8.8 | Permitido |
| Ping hacia 8.8.4.4 | Bloqueado |
| HTTPS hacia raices.madrid.org | Bloqueado |
| HTTPS hacia www.madrid.org | Permitido |
| Acceso SSH al servidor B mediante bastión | Correcto |
| Ping desde B hacia A | Permitido |

## Tecnologías utilizadas

- Amazon Web Services (AWS).
- Amazon VPC.
- Amazon EC2.
- Security Groups.
- Network ACLs.
- Internet Gateway.
- Amazon Linux.
- Apache HTTP Server.
- SSH y ProxyCommand.
- TCP/IP, ICMP, HTTP y HTTPS.

## Estructura del repositorio

```text
aws-network-security-lab/
├── README.md
├── arquitectura/
│   └── diagrama-red.png
├── capturas/
│   ├── 01-vpc-subredes.png
│   ├── 02-puerta-enlace.png
│   ├── 03-tablas-rutas.png
│   ├── 04-grupos-seguridad.png
│   ├── 05-acl-red.png
│   ├── 06-instancias-ec2.png
│   └── 07-pruebas-conectividad.png
└── configuracion/
    └── reglas-seguridad.md
```

## Estado del proyecto

**Implementación y pruebas completadas.**

La infraestructura se eliminó tras finalizar las comprobaciones para evitar costes innecesarios en AWS. Este repositorio conserva la documentación técnica y las evidencias de la configuración y validación.

---

*Laboratorio de arquitectura cloud, segmentación de redes y seguridad perimetral en AWS.*
