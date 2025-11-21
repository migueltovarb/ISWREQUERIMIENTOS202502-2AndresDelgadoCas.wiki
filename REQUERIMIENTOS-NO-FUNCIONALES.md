## 5.5 ESCENARIOS DE CALIDAD

### 5.5.1 — Usabilidad del Sistema
| ID | Calidad | Versión | Fuente | Estímulo | Artefacto | Ambiente | Respuesta | Medida |
|----|---------|---------|--------|----------|------------|-----------|-----------|--------|
| EC-U01 | Usabilidad | 1.0 | Usuario final | Navegar el sistema | Interfaz web | Operación normal | Flujo simple y claro | 100% accesibilidad |

---

### 5.5.2 — Diseño Responsive
| ID | Calidad | Versión | Fuente | Estímulo | Artefacto | Respuesta | Medida |
|----|---------|---------|--------|----------|------------|-----------|--------|
| EC-U02 | Responsive | 1.0 | Usuario móvil | Cambiar tamaño pantalla | CSS3 | Adaptación visual | Interfaz se ajusta | 100% compatible |

---

### 5.5.3 — Curva de Aprendizaje
| ID | Calidad | Versión | Fuente | Estímulo | Artefacto | Respuesta | Medida |
|----|---------|---------|--------|----------|------------|-----------|--------|
| EC-U03 | Facilidad de uso | 1.0 | Usuario nuevo | Primer uso del sistema | Interfaz | Operación normal | Flujo intuitivo | < 3 intentos |

---

### 5.5.4 — Seguridad (Autenticación)
| ID | Calidad | Versión | Fuente | Estímulo | Artefacto | Ambiente | Respuesta | Medida |
|----|---------|---------|--------|----------|------------|-----------|-----------|--------|
| EC-S01 | Autenticación segura | 1.0 | Usuario | Login | Auth Django | Normal | Acceso seguro | 100% protección |

---

### 5.5.5 — Seguridad (CSRF, XSS, SQL Injection)
| ID | Calidad | Versión | Fuente | Estímulo | Artefacto | Ambiente | Respuesta | Medida |
|----|---------|---------|--------|----------|------------|-----------|-----------|--------|
| EC-S02 | Protección ataques | 1.0 | Atacante | Intento de explotación | Middleware Django | Bajo ataque | Bloqueo inmediato | 100% mitigación |

---

### 5.5.6 — Rendimiento (Consultas)
| ID | Calidad | Versión | Fuente | Estímulo | Artefacto | Respuesta | Medida |
|----|---------|---------|--------|----------|------------|-----------|--------|
| EC-R01 | Tiempo de respuesta | 1.0 | Usuario | Buscar producto | Sistema de inventario | Respuesta rápida | < 2 segundos |

---

### 5.5.7 — Rendimiento (Alertas de Stock)
| ID | Calidad | Versión | Fuente | Estímulo | Artefacto | Respuesta | Medida |
|----|---------|---------|--------|----------|------------|-----------|--------|
| EC-R02 | Alertas rápidas | 1.0 | Sistema | Detectar bajo stock | Motor de alertas | Inmediata | < 5 segundos |

---

### 5.5.8 — Generación de Reportes
| ID | Calidad | Versión | Fuente | Estímulo | Artefacto | Respuesta | Medida |
|----|---------|---------|--------|----------|------------|-----------|--------|
| EC-R03 | Reportes | 1.0 | Usuario | Solicitar reporte | Módulo de reportes | Generación | < 5 segundos |

---

### 5.5.9 — Integridad de Datos
| ID | Calidad | Versión | Fuente | Estímulo | Artefacto | Respuesta | Medida |
|----|---------|---------|--------|----------|------------|-----------|--------|
| EC-D01 | Integridad | 1.0 | Sistema | Fallo inesperado | Base de datos | Protección | Datos no corruptos | 100% consistencia |

---

### 5.5.10 — Disponibilidad
| ID | Calidad | Versión | Fuente | Estímulo | Artefacto | Ambiente | Respuesta | Medida |
|----|---------|---------|--------|----------|------------|-----------|-----------|--------|
| EC-R04 | Disponibilidad | 1.0 | Usuario | Acceso simultáneo | Sistema completo | Operación pico | Continuidad | 99% uptime |

---

### 5.5.11 — Respaldo y Recuperación
| ID | Calidad | Versión | Fuente | Estímulo | Artefacto | Ambiente | Respuesta | Medida |
|----|---------|---------|--------|----------|------------|-----------|-----------|--------|
| EC-B01 | Backup | 1.0 | Sistema | Ejecución programada | Scripts de respaldo | Mantenimiento | Copia generada | Backup diario |

---

### 5.5.12 — Escalabilidad
| ID | Calidad | Versión | Fuente | Estímulo | Artefacto | Respuesta | Medida |
|----|---------|---------|--------|----------|------------|-----------|--------|
| EC-E01 | Escalabilidad | 1.0 | Sistema | Aumento de productos y usuarios | Servidor Django | Adaptación | Sin pérdida de rendimiento |

---

### 5.5.13 — Mantenibilidad
| ID | Calidad | Versión | Fuente | Estímulo | Artefacto | Respuesta | Medida |
|----|---------|---------|--------|----------|------------|-----------|--------|
| EC-M01 | Mantenibilidad | 1.0 | Desarrollador | Añadir nueva funcionalidad | Código Django | Fácil extensión | < 1 día |

---

### 5.5.14 — Modularidad del Sistema
| ID | Calidad | Versión | Fuente | Estímulo | Artefacto | Respuesta | Medida |
|----|---------|---------|--------|----------|------------|-----------|--------|
| EC-M02 | Modularidad | 1.0 | Desarrollador | Crear nuevo módulo | Arquitectura Django | Organización por apps | 100% separación funcional |

---
