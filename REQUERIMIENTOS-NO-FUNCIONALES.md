# 5. Requerimientos No Funcionales

Los requerimientos no funcionales describen las características de calidad, restricciones y objetivos del sistema que no están directamente relacionadas con funcionalidades específicas, pero que afectan su rendimiento, seguridad, mantenibilidad y operación.

---

## 5.1 Objetivos de Negocio

Los objetivos de negocio definen las metas estratégicas que el sistema debe cumplir para generar valor a la organización.

| ID | Objetivo | Métrica | Prioridad |
|----|----------|---------|-----------|
| OBJ-01 | Garantizar disponibilidad del sistema | 99% uptime mensual | Alta |
| OBJ-02 | Reducir errores manuales en el inventario | -80% errores de registro | Alta |
| OBJ-03 | Aumentar precisión de stock | 0 inconsistencias críticas | Crítica |
| OBJ-04 | Agilizar gestión de inventario | Consultas < 2 segundos | Alta |

---

## 5.2 Restricciones de Negocio

Las restricciones de negocio son limitaciones impuestas por la organización, el cliente o el entorno operativo.

| ID | Restricción | Impacto | Justificación |
|----|-------------|----------|---------------|
| C-01 | Uso obligatorio de Python y Django | Medio | Lineamientos del curso/proyecto |
| C-02 | Tiempo de desarrollo: 3 meses | Alto | Entrega final académica |
| C-03 | Operación local obligatoria | Medio | Funcionamiento sin internet |
| C-04 | Arquitectura monolítica | Bajo | Simplificación del proyecto |

---

## 5.3 Restricciones de Tecnología

Limitaciones técnicas, versiones de software permitidas y herramientas obligatorias.

### 5.3.1 Tecnologías Permitidas

| Categoría | Tecnología | Versión | Uso |
|-----------|------------|---------|-----|
| Backend | Python | 3.10+ | Lógica del sistema |
| Framework | Django | 4.0+ | MVC / Seguridad |
| Base de Datos | SQLite | 3.35+ | Desarrollo |
| Base de Datos | PostgreSQL | 13+ | Producción |
| Frontend | HTML5 | - | Estructura UI |
| Frontend | CSS3 | - | Estilos y maquetación |
| Templates | Django Template Engine | - | Renderizado server-side |
| Seguridad | Django Security Framework | - | Autenticación y protección CSRF |

### 5.3.2 Tecnologías Prohibidas

| Categoría | Tecnología | Motivo |
|-----------|------------|---------|
| Frontend | React, Vue, Angular | No se permite JS avanzado |
| Backend | Node.js, PHP | Restricción académica |
| Base de Datos | MongoDB, Firebase | Solo SQL permitido |
| Servicios | Microservicios externos | Arquitectura monolítica |

### 5.3.3 Configuraciones Técnicas Obligatorias

| Componente | Configuración | Valor | Justificación |
|------------|----------------|--------|---------------|
| Django | DEBUG | False en producción | Seguridad |
| Django | ALLOWED_HOSTS | Dominios permitidos | Evitar ataques |
| Cookies | SESSION_COOKIE_SECURE | True | Protección |
| Base de Datos | Timeout | 30s | Previene bloqueos |
| Servidor | Timezone | America/Bogota | Regional |

---

## 5.4 Requisitos Significativos de Arquitectura

Los requisitos arquitectónicos definen el estilo, estructura y restricciones fundamentales del sistema.

### 5.4.1 Patrón Arquitectónico
- Arquitectura **MVC** usando Django  
- Renderizado **server-side**  
- Formularios HTML sin JS avanzado  
- Manejo de sesiones nativas de Django  
- Separación modular mediante Apps (“productos”, “movimientos”, etc.)  

### 5.4.2 Componentes Críticos
- Módulo de Inventario  
- Motor de Alertas  
- Gestión de Movimientos (entradas/salidas)  
- Módulo de Reportes  
- Sistema de Auditoría  
- Control de Usuarios y Roles  

---

## 5.5 Escenarios de Calidad  
Los escenarios de calidad describen cómo debe comportarse el sistema ante distintos estímulos, midiendo desempeño, seguridad, usabilidad y mantenibilidad.

---

### 5.5.1 — Usabilidad del Sistema
| ID | Calidad | Versión | Fuente | Estímulo | Artefacto | Ambiente | Respuesta | Medida |
|----|---------|---------|--------|----------|------------|-----------|-----------|--------|
| EC-U01 | Usabilidad | 1.0 | Usuario final | Navegar el sistema | Interfaz web | Normal | Flujo simple | 100% accesible |

---

### 5.5.2 — Diseño Responsive
| ID | Calidad | Versión | Fuente | Estímulo | Artefacto | Respuesta | Medida |
|----|---------|---------|--------|----------|------------|-----------|--------|
| EC-U02 | Responsive | 1.0 | Usuario móvil | Cambiar tamaño | CSS | Adaptación | Correcta | 100% compatible |

---

### 5.5.3 — Curva de Aprendizaje
| ID | Calidad | Estímulo | Artefacto | Respuesta | Medida |
|----|---------|----------|------------|-----------|--------|
| EC-U03 | Facilidad | Primer acceso | Interfaz | Flujo intuitivo | < 3 intentos |

---

### 5.5.4 — Seguridad de Autenticación
| ID | Calidad | Estímulo | Artefacto | Respuesta | Medida |
|----|---------|----------|------------|-----------|--------|
| EC-S01 | Autenticación | Login | Auth Django | Acceso seguro | 100% protegido |

---

### 5.5.5 — Seguridad del Sistema
| ID | Calidad | Estímulo | Artefacto | Respuesta | Medida |
|----|---------|----------|------------|-----------|--------|
| EC-S02 | Anti-ataques | Intento malicioso | Middleware | Bloqueo | 100% mitigación |

---

### 5.5.6 — Rendimiento (Consultas)
| ID | Calidad | Estímulo | Artefacto | Respuesta | Medida |
|----|---------|----------|------------|-----------|--------|
| EC-R01 | Rendimiento | Buscar producto | Inventario | Consulta rápida | < 2s |

---

### 5.5.7 — Rendimiento (Alertas)
| ID | Calidad | Estímulo | Artefacto | Respuesta | Medida |
|----|---------|----------|------------|-----------|--------|
| EC-R02 | Alertas | Bajo stock | Motor de alertas | Notificación inmediata | < 5s |

---

### 5.5.8 — Generación de Reportes
| ID | Calidad | Estímulo | Artefacto | Respuesta | Medida |
| EC-R03 | Reportes | Solicitud | Módulo reportes | Generación rápida | < 5s |

---

### 5.5.9 — Integridad de Datos
| ID | Calidad | Estímulo | Artefacto | Respuesta | Medida |
| EC-D01 | Integridad | Fallo | Base de datos | Datos protegidos | 100% consistencia |

---

### 5.5.10 — Disponibilidad
| ID | Calidad | Estímulo | Artefacto | Respuesta | Medida |
| EC-R04 | Disponibilidad | Acceso múltiple | Sistema | Continuidad | 99% uptime |

---

### 5.5.11 — Respaldo
| ID | Calidad | Estímulo | Artefacto | Respuesta | Medida |
| EC-B01 | Backup | Ejecución | Script de backup | Copia completa | Diario |

---

### 5.5.12 — Escalabilidad
| ID | Calidad | Estímulo | Artefacto | Respuesta | Medida |
| EC-E01 | Escalabilidad | Aumento carga | Servidor | Continuidad | Sin degradación |

---

### 5.5.13 — Mantenibilidad
| ID | Calidad | Estímulo | Artefacto | Respuesta | Medida |
| EC-M01 | Mantenibilidad | Añadir módulo | Código Django | Extensión fácil | < 1 día |

---

### 5.5.14 — Modularidad
| ID | Calidad | Estímulo | Artefacto | Respuesta | Medida |
| EC-M02 | Modularidad | Integrar nueva App | Arquitectura Django | Estructura ordenada | 100% separada |

---
