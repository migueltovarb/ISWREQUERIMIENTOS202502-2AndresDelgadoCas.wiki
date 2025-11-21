# 5. REQUERIMIENTOS NO FUNCIONALES

## 5.1 Objetivos de Negocio

| ID | Objetivo | Métrica | Prioridad |
|----|----------|---------|-----------|
| OBJ-01 | Garantizar disponibilidad del sistema de inventario | 99% uptime mensual | Alta |
| OBJ-02 | Reducir errores en el manejo del stock | Disminución del 80% en inconsistencias manuales | Alta |
| OBJ-03 | Proteger la información del inventario y usuarios | 0 incidentes de seguridad | Crítica |
| OBJ-04 | Agilizar la consulta del inventario | Consultas en < 2 segundos | Alta |
| OBJ-05 | Detectar bajo stock oportunamente | Generación de alertas en < 5 segundos | Media |

---

## 5.2 Restricciones de Negocio

| ID | Restricción | Impacto | Justificación |
|----|------------|----------|---------------|
| C-01 | Uso obligatorio de Python + Django | Define el stack del proyecto | Lineamiento académico |
| C-02 | Tiempo de desarrollo: 3 meses | Priorización de módulos esenciales | Proyecto final |
| C-03 | Operación multiusuario (10–15 simultáneos) | Afecta rendimiento | Requisito funcional del almacén |
| C-04 | Gestión centralizada del inventario | Cambios en procesos internos | Necesidad de control en tiempo real |

---

## 5.3 Restricciones de Tecnología

### Tabla 5.3.1 — Tecnologías Permitidas

| Categoría | Tecnología | Versión | Uso Específico |
|----------|------------|---------|----------------|
| Backend | Python | 3.10+ | Lógica del sistema |
| Framework | Django | 4.0+ | MVC, seguridad, autenticación |
| Base de datos | SQLite | 3.35+ | Desarrollo / pruebas |
| Base de datos | PostgreSQL | 13+ | Producción |
| Frontend | HTML5 | — | Estructura |
| Frontend | CSS3 | — | Estilos (paleta del style tile) |
| Templates | Django Template Engine | — | Renderizado server-side |
| Seguridad | Django Security Framework | — | Protección CSRF, XSS, hashing |

---

### Tabla 5.3.2 — Tecnologías Prohibidas

| Categoría | Tecnología | Razón de Prohibición |
|-----------|------------|----------------------|
| Frontend | React, Vue, Angular | No se permite SPA; solo server-side |
| Frontend | Librerías JS de UI | Restricción arquitectónica |
| Backend | Node.js, PHP, Ruby | Stack limitado a Python |
| BD NoSQL | MongoDB, Firebase, Redis | Solo bases de datos relacionales |
| APIs externas | REST no autorizadas | Minimizar dependencias |
| Servicios | Microservicios | Arquitectura monolítica requerida |

---

### Tabla 5.3.3 — Configuraciones Técnicas Obligatorias

| Componente | Configuración | Valor | Justificación |
|------------|---------------|--------|---------------|
| Django | DEBUG | False en producción | Seguridad |
| Django | ALLOWED_HOSTS | Dominios permitidos | Evita ataques |
| Django | CSRF_COOKIE_SECURE | True | Protección CSRF |
| Django | SESSION_COOKIE_SECURE | True | Sesiones seguras |
| BD | Timeout | 30 segundos | Evitar conexiones colgadas |
| Servidor | Timezone | America/Bogota | Zona horaria |
| Seguridad | Hashing | PBKDF2 / Argon2 | Protección de contraseñas |

---

## 5.4 Requisitos Significativos de Arquitectura

### 5.4.1 Patrón Arquitectónico

- Arquitectura MVC usando Django  
- Renderizado 100% server-side  
- Formularios HTML clásicos  
- Uso de sesiones Django para autenticación  
- Signals para auditoría y actualización automática de stock  
- Sistema modular por aplicaciones (productos, proveedores, reportes, etc.)

### 5.4.2 Componentes Críticos

- Módulo de gestión de productos  
- Sistema de movimientos (entradas/salidas de inventario)  
- Motor de alertas de stock  
- Dashboard principal del inventario  
- Módulo de reportes (PDF/Excel)  
- Sistema de auditoría y trazabilidad  
- Módulo de respaldos automáticos y manuales  

---

## 5.5 ESCENARIOS DE CALIDAD

### Tabla 5.5.1 — Usabilidad del Sistema

| ID | Calidad | Versión | Fuente | Estímulo | Artefacto | Ambiente | Respuesta | Medida |
|----|---------|---------|---------|----------|------------|-----------|-----------|--------|
| EC-U01 | Usabilidad | 1.0 | Usuario final | Navegación del sistema | Interfaz web | Operación normal | Flujo sencillo | 100% funcionalidades accesibles |

---

### Tabla 5.5.2 — Diseño Responsive

| ID | Calidad | Versión | Fuente | Estímulo | Artefacto | Respuesta | Medida |
|----|---------|---------|---------|----------|------------|-----------|--------|
| EC-U02 | Responsive | 1.0 | Usuario móvil | Acceso desde dispositivos móviles | CSS3 | Adaptación visual | Compatible al 100% |

---

### Tabla 5.5.3 — Curva de Aprendizaje

| ID | Calidad | Versión | Fuente | Estímulo | Artefacto | Respuesta | Medida |
|----|---------|---------|---------|----------|------------|-----------|--------|
| EC-U03 | Facilidad de uso | 1.0 | Usuario nuevo | Primer uso | Interfaz | Aprendizaje rápido | < 3 intentos |

---

### Tabla 5.5.4 — Seguridad

| ID | Calidad | Versión | Fuente | Estímulo | Artefacto | Ambiente | Respuesta | Medida |
|----|---------|---------|---------|----------|------------|-----------|-----------|--------|
| EC-S01 | Autenticación | 1.0 | Usuario | Login | Auth Django | Normal | Acceso seguro | 100% protegido |
| EC-S02 | Protección CSRF/XSS | 1.0 | Atacante | Intento de ataque | Middleware | Bajo ataque | Bloqueo | 100% mitigado |

---

### Tabla 5.5.5 — Rendimiento

| ID | Calidad | Versión | Fuente | Estímulo | Artefacto | Respuesta | Medida |
|----|---------|---------|---------|----------|------------|-----------|--------|
| EC-R01 | Tiempo de respuesta | 1.0 | Usuario | Consulta | Sistema | Rápido | < 2 segundos |
| EC-R02 | Alertas | 1.0 | Sistema | Stock bajo | Motor de alertas | Inmediato | < 5 segundos |
| EC-R03 | Generación de reportes | 1.0 | Usuario | Solicitud de reporte | Módulo de reportes | Rápido | < 5 segundos |

---

### Tabla 5.5.6 — Respaldo de Datos

| ID | Calidad | Versión | Fuente | Estímulo | Artefacto | Ambiente | Respuesta | Medida |
|----|---------|---------|---------|----------|------------|-----------|-----------|--------|
| EC-B01 | Backup | 1.0 | Sistema | Ejecución programada | Script Python | Mantenimiento | Copia segura | Backup diario |

---

### Tabla 5.5.7 — Mantenibilidad

| ID | Calidad | Versión | Fuente | Estímulo | Artefacto | Respuesta | Medida |
|----|---------|---------|---------|----------|------------|-----------|--------|
| EC-M01 | Mantenibilidad | 1.0 | Desarrollador | Agregar módulo | Código Django | Extensión rápida | < 1 día |

---
