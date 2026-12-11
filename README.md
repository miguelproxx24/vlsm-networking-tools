<div align="center">
  <img src="./assets/architecture.svg" alt="VLSM Networking Tools - Arquitectura" width="100%" />
</div>

<br />

<div align="center">
  <img src="https://img.shields.io/badge/HTML5-0D1117?style=for-the-badge&logo=html5&logoColor=00E5FF" alt="HTML5" />
  <img src="https://img.shields.io/badge/CSS3-0D1117?style=for-the-badge&logo=css3&logoColor=0EA5E9" alt="CSS3" />
  <img src="https://img.shields.io/badge/JavaScript-ES6%2B-0D1117?style=for-the-badge&logo=javascript&logoColor=00E5FF" alt="JavaScript" />
  <img src="https://img.shields.io/badge/Redes-IPv4_%7C_VLSM_%7C_VLAN-0D1117?style=for-the-badge&logo=cisco&logoColor=FFFFFF" alt="Redes IPv4 VLSM VLAN" />
</div>

---

## Descripción General

**VLSM Networking Tools** reúne dos herramientas web educativas y de apoyo técnico orientadas al aprendizaje y práctica de **redes informáticas**: cálculo de **subneteo IPv4**, asignación mediante **VLSM (Variable Length Subnet Mask)** y consulta rápida de comandos para **VLAN** y configuración de **switches**.

Ambas herramientas están construidas de forma autocontenida en **HTML5, CSS3 y JavaScript**, por lo que funcionan directamente en cualquier navegador moderno sin requerir servidor backend ni instalación de dependencias.

---

## Estructura del Repositorio

```text
vlsm-networking-tools/
├── assets/
│   └── architecture.svg                 # Diagrama visual de los módulos
├── src/
│   ├── calculadora-subneteo-vlsm.html   # Calculadora avanzada IPv4 y tabla VLSM con BigInt
│   └── app-redes-vlsm.html              # App web con calculadora VLSM y guías VLAN / Switch
├── .gitignore
└── README.md
```

---

## Módulos Incluidos

### 1. Calculadora de Subneteo IPv4 & VLSM (`src/calculadora-subneteo-vlsm.html`)

Herramienta interactiva de análisis de direcciones IPv4 y generación de subredes VLSM utilizando aritmética binaria con `BigInt`.

- **Entradas soportadas:**
  - Dirección IPv4 base (ej. `192.168.1.0`).
  - Máscara CIDR de red principal (`/16` a `/30`).
  - Número deseado de hosts (campo numérico).
  - Lista de hosts por subred separados por coma (ej. `100,50,25`).
- **Resultados calculados:**
  - Clasificación de red (`Clase A` a `Clase E`), tipo de dirección (`Red`, `Broadcast` o `Host`), dirección de red, dirección de broadcast, rango útil de hosts, total de IPs, hosts útiles, bits prestados/usados, máscara CIDR y octeto cambiante.
  - Tabla dinámica de subredes VLSM con número de subred, IP de red, primera IP útil, última IP útil, broadcast y máscara CIDR.

---

### 2. App Web de Redes, VLAN y Switches (`src/app-redes-vlsm.html`)

Página web modular de referencia práctica en redes y telecomunicaciones dividida en cuatro secciones:

- **Login (maqueta de interfaz):** Formulario visual de inicio de sesión *(solo interfaz HTML estática, sin autenticación backend)*.
- **Calculadora de Subneteo Avanzada:** Cálculo secuencial de subredes VLSM a partir de red principal y lista de hosts, acompañada de un ejemplo de segmentación residencial (`192.168.10.0/24`, `192.168.20.0/25`, `192.168.30.0/26`).
- **Guía de VLANs:** Introducción conceptual y pasos de configuración en **Cisco IOS** (`vlan 10`, `name ADMIN`, `switchport access vlan 10`) y en equipos **TP-Link** (`802.1Q VLAN`).
- **Configuración de Switches:** Comandos base en **Cisco IOS** (`hostname`, `interface range`, `switchport mode access`, `spanning-tree portfast`) y referencia de acceso en **TP-Link** (`192.168.0.1`).

---

## Instalación y Ejecución

No se requieren compiladores ni gestores de paquetes. Puedes ejecutar las herramientas de dos formas:

### Opción 1: Apertura directa en el navegador
1. Clona el repositorio:
   ```bash
   git clone https://github.com/miguelproxx24/vlsm-networking-tools.git
   cd vlsm-networking-tools
   ```
2. Abre directamente cualquiera de los archivos HTML en tu navegador web:
   - `src/calculadora-subneteo-vlsm.html`
   - `src/app-redes-vlsm.html`

### Opción 2: Servidor HTTP local (recomendado para desarrollo)
```bash
python -m http.server 8000
```
Luego abre en tu navegador:
- `http://localhost:8000/src/calculadora-subneteo-vlsm.html`
- `http://localhost:8000/src/app-redes-vlsm.html`

---

## Autor

**Miguel Romero** ([@miguelproxx24](https://github.com/miguelproxx24)) — Estudiante de Ingeniería en Telecomunicaciones (ESPE) · [www.miguelromero.site](https://www.miguelromero.site)
