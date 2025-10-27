---

### 2.1 Perspectiva del Producto

El sistema es una *aplicación web autocontenida*, que reemplaza la programación manual de citas.
Se integra con los flujos de trabajo existentes, pero se enfoca en la gestión central de citas.

*Actores principales:*

* Pacientes
* Doctores
* Administradores
* (Opcional) Proveedores externos

---

### 2.2 Funciones del Producto

*Funciones principales:*

* Autenticación y roles
* Gestión de perfiles de pacientes
* Reserva, modificación y cancelación de citas
* Gestión de horarios de doctores
* Recordatorios automáticos (email / notificaciones)
* Reportes e informes
* Configuración de recursos (especialidades, turnos)

*Flujo general:*
Entradas → Sistema central → Base de datos / APIs → Salidas (confirmaciones, informes)

---

### 2.3 Clases de Usuarios y Características

| Clase de Usuario      | Frecuencia            | Expertise | Funciones Clave           | Prioridad |
| --------------------- | --------------------- | --------- | ------------------------- | --------- |
| Pacientes          | Alta (diaria/semanal) | Baja      | Reservar citas            | 🔴 Alta   |
| Doctores        | Media (diaria)        | Media     | Gestionar horarios        | 🟠 Media  |
| Administradores | Baja                  | Alta      | Control total del sistema | 🟢 Media  |
| Gerencia           | Muy baja              | Alta      | Consultar informes        | 🟢 Media  |

> 📝 Pacientes = usuarios primarios. Los demás roles son de soporte y supervisión.

---

### 2.4 Entorno de Operación

*Cliente:*

* Navegadores: Chrome 100+, Firefox 100+, Edge 100+
* Plataformas: Windows 10+, macOS 12+, Linux

*Servidor:*

* Backend: Node.js o Python (Express/FastAPI)
* BD: PostgreSQL
* Hosting: AWS EC2 o similar
* Servicios externos: SendGrid / SMTP

---

### 2.5 Restricciones de Diseño e Implementación

* API RESTful
* Cumplimiento con *HIPAA*
* Diseño *responsivo* (desktop + móvil)
* Sin operaciones paralelas fuera del async estándar
* Idiomas: *Español / Inglés*
* *Stack tecnológico:*

  * Frontend: React
  * Backend: Express.js

---

### 2.6 Documentación del Usuario

*Entregables:*

* Ayuda en línea (tooltips integrados)
* Manual en PDF
* Tutoriales en video

*Formatos:*

* Manual → PDF
* Ayuda → HTML

---

### 2.7 Suposiciones y Dependencias

*Suposiciones:*

* Conexión estable a Internet
* Servicio de email confiable

*Dependencias:*

* API de email (SendGrid)
* Fallback offline (colas locales)
* Importación inicial de datos provista por la clínica

---
