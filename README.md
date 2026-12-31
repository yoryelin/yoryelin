# Jorge Melgarejo

Desarrollo soluciones de software orientadas a resolver problemas operativos reales, combinando **backend web en Python/Django**, **herramientas geoespaciales (QGIS / teledetección)** e **integraciones comerciales**.

---

## Proyectos destacados

### AeroCustodia — Diagnóstico Territorial Satelital *(En producción)*
Plataforma web ([aerocustodia.com.ar](https://www.aerocustodia.com.ar)) y complemento homologado para escritorio GIS ([yoryelin/aerocustodia-qgis](https://github.com/yoryelin/aerocustodia-qgis)).
- **Arquitectura híbrida:** acceso web *Zero-QGIS* con generación automatizada de **Dossiers Técnicos Satelitales en GeoPDF** mediante QGIS headless, más complemento nativo para **QGIS 3 (PyQGIS)**.
- **Integración de datos satelitales y climáticos:** Copernicus Sentinel-2 MSI (10 m), Copernicus DEM GLO-30 (30 m), NASA SMAP L4, NASA GPM / JAXA GSMaP, JRC Global Surface Water, Hansen GFC v1.13 (EUDR 2020) y OpenWeatherMap.
- **Operación comercial:** sistema de créditos y sesiones por lote en producción, con cobros integrados mediante **Mercado Pago** (ARS) y **Paddle** (USD).

### PortalWiFi — Portal Cautivo Comercial y Panel de Gestión *(Prototipo funcional — repositorio privado)*
Sistema de portal cautivo Wi-Fi y panel administrativo web para comercios minoristas.
- **Backend y portal web (Django):** autenticación de dispositivos por MAC con *cooldown*, *rate-limiting*, normalización telefónica internacional E.164 (AR/BR), interfaz responsive bilingüe (ES/PT) sin dependencias externas de CDN para compatibilidad con navegadores cautivos (iOS/Android).
- **Panel de administración:** gestión de piezas promocionales con vigencia automática y *fallback* institucional, segmentación de base de usuarios y exportación CSV.
- **Seguridad y arquitectura:** validación criptográfica de webhooks (`HMAC-SHA256`), separación de entornos y arquitectura containerizada preparada para **Docker, PostgreSQL y Caddy**, con pruebas automatizadas.

---

## Capacidades y stack técnico

| Área | Tecnologías y prácticas aplicadas |
| :--- | :--- |
| **Backend & Web** | Python, Django (ORM, autenticación, vistas, comandos de gestión, tests automatizados), APIs REST, HTML5, CSS3, JavaScript, SQLite, PostgreSQL |
| **GIS & Datos Geoespaciales** | QGIS 3, PyQGIS (desarrollo de plugins y automatización headless), generación de GeoPDF, integración de fuentes satelitales (Sentinel-2, DEM, EUDR) |
| **Integraciones & Seguridad** | Mercado Pago, Paddle, WhatsApp Cloud API, verificación de webhooks (`HMAC-SHA256`), manejo seguro de credenciales (`.env`), control de tasa y validaciones de entrada |
| **Infraestructura & Flujo de trabajo** | Git / GitHub, Docker / Docker Compose, despliegue web (Linux/Caddy/Render), evaluación técnica de redes Wi-Fi comerciales (UniFi / Omada), documentación técnica y de alcance |

---

## Forma de trabajo
- **Simplicidad operativa primero:** priorizar soluciones mantenibles y claras por sobre arquitecturas innecesariamente complejas.
- **Rigor técnico y trazabilidad:** respaldos previos a cambios críticos, verificación con pruebas automatizadas y separación explícita entre alcance implementado y fases futuras.
- **Documentación clara:** especificación funcional, criterios de seguridad y análisis de costos/viabilidad técnica antes de pasar a producción.

---

## Contacto
- **Web:** [aerocustodia.com.ar](https://www.aerocustodia.com.ar)
- **Email:** *(mccljv2024@gmail.com)*
- **LinkedIn:** *(https://www.linkedin.com/in/jorge-daniel-aerocustodia-qgis/)*
