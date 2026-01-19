Esta sección describe la arquitectura completa del proyecto, mostrando cómo se organizan sus componentes, cómo se comunican entre sí y por qué se ha elegido un enfoque basado en Clean Architecture.
El objetivo es ofrecer una visión clara, profesional y fácilmente entendible para cualquier persona que revise el proyecto.

## 1. Diagrama General de Arquitectura
El siguiente diagrama conceptual resume la estructura del sistema:
```bash
┌──────────────────────────────┐
│            Frontend          │
│             (Astro)          │
└───────────────┬──────────────┘
                │ HTTP (REST)
                ▼
┌──────────────────────────────┐
│              API             │
│           (FastAPI)          │
└───────────────┬──────────────┘
                │ Casos de Uso
                ▼
┌──────────────────────────────┐
│            Dominio           │
│  Entidades • Reglas • Lógica │
└───────────────┬──────────────┘
                │ Repositorios
                ▼
┌──────────────────────────────┐
│         Infraestructura      │
│  Adaptadores • MongoDB Atlas │
└──────────────────────────────┘
```
## 2. Explicación de Capas
La arquitectura se organiza en cuatro capas principales, cada una con responsabilidades claras y separadas.

### 2.1. Frontend (Astro)
- Renderiza el portfolio y el CV.
- Consume la API mediante peticiones HTTP.
- No contiene lógica de negocio.
- Se centra en rendimiento, accesibilidad y experiencia de usuario.

**Responsabilidad clave**: mostrar datos, nunca procesarlos.

### 2.2. API (FastAPI)
- Expone endpoints REST.
- Valida entradas y salidas.
- Orquesta los casos de uso.
- No contiene reglas de negocio internas.

**Responsabilidad clave**: actuar como puente entre frontend y dominio.

### 2.3. Dominio
- Contiene entidades, reglas de negocio y casos de uso.
- No depende de frameworks ni de la base de datos.
- Define cómo funciona el sistema desde la perspectiva del negocio.

**Responsabilidad clave**: representar el corazón del sistema.

## 2.4. Infraestructura
- Implementa repositorios concretos (MongoDB).
- Gestiona conexiones, consultas y persistencia.
- Adapta datos entre dominio y base de datos.
- No contiene lógica de negocio.

**Responsabilidad clave**: almacenar y recuperar datos de forma eficiente.

## 3. Justificación de Clean Architecture
La elección de Clean Architecture se basa en los siguientes motivos:

✔ Separación clara de responsabilidades
Cada capa tiene un propósito definido, lo que facilita mantenimiento y escalabilidad.

✔ Independencia tecnológica
El dominio no depende de FastAPI, MongoDB ni Astro.
Si mañana cambias de framework o base de datos, el núcleo del sistema permanece intacto.

✔ Testeabilidad
Los casos de uso pueden probarse sin necesidad de levantar la API o la base de datos.

✔ Escalabilidad futura
Permite añadir módulos como:
- Proyectos
- Certificaciones
- Panel de administración
- Mensajes de contacto
- Sin romper la estructura existente.

✔ Profesionalismo
Demuestra que el proyecto está diseñado como un sistema real, no como un simple sitio web.

## 4. Flujo de Datos: Desde el Navegador hasta la Base de Datos
El siguiente flujo describe lo que ocurre cuando un usuario visita la página del CV:
```bash
1. El usuario accede a /cv en el navegador.
2. Astro solicita los datos a la API: GET /api/cv.
3. FastAPI recibe la petición y ejecuta el caso de uso GetCVUseCase.
4. El caso de uso solicita datos a los repositorios:
      - ProfileRepository
      - ExperienceRepository
      - SkillRepository
5. Cada repositorio consulta MongoDB y devuelve documentos.
6. El caso de uso construye el CV completo como entidad de dominio.
7. La API serializa la respuesta y la envía al frontend.
8. Astro renderiza el CV con los datos recibidos.

```
Este flujo garantiza:
- Lecturas rápidas
- Separación entre presentación y lógica
- Validaciones en cada capa
- Consistencia entre datos y reglas del dominio