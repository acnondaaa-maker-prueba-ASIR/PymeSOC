# PymeSOC — Despliegue de un SOC y Simulación de Amenazas

![Ciclo](https://img.shields.io/badge/Ciclo-1%C2%BA%20ASIR-1B365D)
![Centro](https://img.shields.io/badge/Centro-IES%20El%20Camin%C3%A0s-2B547E)
![Stack](https://img.shields.io/badge/Stack-100%25%20Open--Source-0F766E)
![Módulo](https://img.shields.io/badge/M%C3%B3dulo-Proyecto%20Intermodular%20I-0284C7)

> **Autor:** Antonio Castañ Nebot  
> **Ciclo Formativo:** 1º CFGS Administración de Sistemas Informáticos en Red (ASIR)  
> **Centro Educativo:** IES El Caminàs (Castelló de la Plana)

---

## Elevator Pitch

**PymeSOC** es un **sistema de vigilancia y defensa de redes** diseñado para **pequeñas y medianas empresas** que necesitan **detectar y frenar ciberataques en tiempo real sin paralizar su negocio**. A diferencia de las plataformas corporativas, costosas y complejas, **nuestra solución combina herramientas libres con simulaciones controladas de intrusión**, ofreciendo seguridad profesional accesible y verificada.

---

## Producto Mínimo Viable (MVP v1.0)

El alcance inicial se centra exclusivamente en los cinco pilares funcionales imprescindibles (`Must-have`), evitando el *feature creep* y garantizando su despliegue completo en 2º de ASIR:

### Must-have (Imprescindible para v1.0)
- **Topología de red corporativa virtualizada y segmentada por VLANs (802.1Q):** aislamiento lógico entre `VLAN Clientes`, `VLAN Servidores`, `VLAN Gestión SOC` y `Red Externa` atacante.
- **Firewall perimetral con políticas `deny-by-default` y motor IDS/IPS:** despliegue de `pfSense / OPNsense` con filtrado restrictivo inter-VLAN/WAN y motor `Suricata` activo.
- **Servidor SIEM operativo y recolección centralizada de logs:** implementación de `Wazuh` (*Manager, Indexer y Dashboard*), recepción `Syslog` desde el firewall e instalación de agentes en endpoints Linux y Windows (visibilidad frente a movimientos laterales internos).
- **Correlación de alertas críticas, FIM y respuesta activa básica:** detección de escaneos, bloqueo automático de IPs ante fuerza bruta SSH/RDP mediante `Active Response` y monitorización de integridad de archivos críticos (`FIM`).
- **Batería de simulación controlada de amenazas:** ejecución segura desde `Kali Linux` (`Nmap`, `Hydra` y modificación de ficheros de prueba) validando el 100 % de los eventos en el SIEM.

### Nice-to-have (Backlog futuro — fuera de v1.0)
- Orquestación SOAR avanzada (`Shuffle` / `TheHive`).
- Notificaciones multicanal en tiempo real mediante bots de `Telegram` / `Slack`.
- Clúster SIEM en Alta Disponibilidad (`HA`).
- Exportación periódica automatizada de informes ejecutivos en PDF.
- Honeypots internos, autenticación `2FA/SSO` y personalización estética del panel.

---

## Gestión Ágil y Enlaces del Proyecto

- **Tablero Kanban oficial (Trello):** [Acceder al tablero Kanban de PymeSOC](https://trello.com/invite/b/6b1b1f58d0794457c673c3dc/ATTIfdb87ae246243c35c114a36416ccc0c1E600C671/pymesoc-despliegue-soc-y-simulacion-de-amenazas)
- **Flujo de trabajo configurado:** `Backlog` → `To Do` → `In Progress` → `Review` → `Done`
- **Etiquetas:** `Must-have / MVP` (rojo) y `Nice-to-have` (azul)

---

## Arquitectura y Recursos del Laboratorio

| Nodo / Máquina virtual | Software principal | vCPU | RAM | Disco (din.) |
| :--- | :--- | :---: | :---: | :---: |
| **Firewall + IDS/IPS** | `pfSense / OPNsense` + `Suricata` | 2 | 2 GB | 15 GB |
| **Servidor SIEM (SOC)** | `Ubuntu Server` + `Wazuh` | 2–4 | 4–6 GB | 40 GB |
| **Servidor corporativo** | `Ubuntu / Windows Server` + Agente Wazuh | 1–2 | 2 GB | 25 GB |
| **Puesto cliente** | `Windows 10/11` o `Linux` + Agente Wazuh | 1–2 | 2 GB | 25 GB |
| **Nodo atacante** | `Kali Linux` (red externa aislada) | 2 | 2 GB | 20 GB |
| **Total laboratorio** | **Anfitrión recomendado: 16 GB RAM, SSD** | **8 (comp.)** | **12–14 GB** | **125 GB máx.** |

---

## Estructura Prevista del Repositorio

```text
PymeSOC/
├── docs/                 # Memoria del proyecto, topología de red y documentación
├── configs/
│   ├── firewall/         # Esquema de VLANs, reglas de filtrado y config. Suricata
│   └── wazuh/            # Reglas de alertas personalizadas, FIM y Active Response
├── simulations/          # Guiones de pruebas controladas de intrusión (entorno aislado)
├── .gitignore            # Exclusión de credenciales (.env, claves SSH), VMs y logs
└── README.md             # Documentación principal del repositorio
```

---

## Métricas de Validación (QA)

- **Tiempo medio de detección (MTTD):** `< 15 segundos` desde el ataque simulado hasta el registro en Wazuh.
- **Eficacia de detección y bloqueo:** `100 %` de los vectores simulados detectados y bloqueo de fuerza bruta en `< 30 segundos`.
- **Control de falsos positivos:** tasa inferior al `5 %` durante tráfico legítimo habitual.

---

## Aviso Ético

Todas las pruebas ofensivas y simulaciones de amenazas se ejecutan exclusivamente dentro de un entorno virtualizado y aislado de laboratorio con fines académicos y defensivos.
