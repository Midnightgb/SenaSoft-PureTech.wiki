# Especificación de Requisitos de Software (SRS) para EcoConnect

## 1. Introducción

### 1.1 Propósito
Este documento tiene como objetivo definir los requisitos funcionales y no funcionales para la plataforma EcoConnect, un sistema integral que combina reciclaje, educación ambiental, recompensas y acción comunitaria para fomentar un estilo de vida más sostenible.

### 1.2 Ámbito del Sistema
EcoConnect es una plataforma web que permite a los usuarios registrar y rastrear sus actividades de reciclaje, aprender sobre prácticas sostenibles, ganar recompensas por sus acciones y conectarse con puntos de reciclaje locales. El sistema está diseñado para ser utilizado por recicladores individuales, centros de acopio y empresas recicladoras.

### 1.3 Definiciones, Acrónimos y Abreviaturas
- SRS: Especificación de Requisitos de Software
- UI: Interfaz de Usuario
- API: Interfaz de Programación de Aplicaciones
- JWT: JSON Web Token

### 1.4 Referencias
- Documento de Caso de Negocio: BUSINESS_CASE.md
- Documento de Idea del Proyecto: PROJECT_IDEA.md
- Documento de Decisiones Técnicas: TECHNICAL_DECISIONS.md

### 1.5 Visión General del Documento
Este documento está organizado en tres secciones principales: Introducción, Descripción General y Requisitos Específicos. La sección de Requisitos Específicos detalla los requisitos funcionales y no funcionales del sistema.

## 2. Descripción General

### 2.1 Perspectiva del Producto
EcoConnect es un sistema independiente que se integra con servicios externos como mapas y sistemas de pago para recompensas. Utiliza una arquitectura cliente-servidor con un frontend en Vue.js y un backend en Python con FastAPI.

### 2.2 Funciones del Producto
Las principales funciones incluyen:
- Registro y seguimiento de actividades de reciclaje
- Educación ambiental interactiva
- Sistema de recompensas gamificado
- Localización de puntos de reciclaje
- Generación de informes y análisis de datos

### 2.3 Características de los Usuarios
- Recicladores individuales (vulnerables y no vulnerables)
- Empleados de centros de acopio
- Representantes de empresas recicladoras
- Administradores del sistema

### 2.4 Restricciones
- El sistema debe ser desarrollado utilizando Python con FastAPI para el backend y Vue.js para el frontend
- La base de datos debe ser PostgreSQL gestionada a través de Supabase
- El despliegue debe realizarse en la plataforma Render

### 2.5 Suposiciones y Dependencias
- Se asume que los usuarios tendrán acceso a dispositivos con conexión a internet
- El sistema depende de la disponibilidad y precisión de los servicios de geolocalización

## 3. Requisitos Específicos

### 3.1 Requisitos Funcionales

#### 3.1.1 Registro y Autenticación de Usuarios
- RF1: El sistema debe permitir a los usuarios registrarse proporcionando información básica como nombre, correo electrónico y contraseña.
- RF2: El sistema debe autenticar a los usuarios utilizando JWT con refresh tokens.

#### 3.1.2 Gestión de Perfiles de Usuario
- RF3: Los usuarios deben poder actualizar su información de perfil, incluyendo su rol (reciclador individual, empleado de centro de acopio, empresa recicladora).
- RF4: El sistema debe permitir a los usuarios ver su historial de actividades de reciclaje.

#### 3.1.3 Registro de Actividades de Reciclaje
- RF5: Los recicladores deben poder registrar los materiales reciclables que tienen disponibles, especificando tipo, cantidad y peso.
- RF6: Los centros de acopio deben poder listar los materiales que pueden aceptar en un momento dado.
- RF7: Las empresas recicladoras deben poder ver la disponibilidad de materiales en diferentes centros de acopio.

#### 3.1.4 Sistema de Recompensas
- RF8: El sistema debe asignar puntos (eco-points) a los usuarios basados en la cantidad y tipo de material reciclado.
- RF9: El sistema debe proporcionar un catálogo de recompensas canjeables por eco-points.
- RF10: El sistema debe aplicar bonos de incentivo para grandes contribuyentes (50+ kilos) que sean recicladores vulnerables.

#### 3.1.5 Educación Ambiental
- RF11: El sistema debe proporcionar una guía interactiva sobre qué materiales son reciclables y cómo reciclarlos correctamente.
- RF12: El sistema debe ofrecer cuestionarios y desafíos educativos relacionados con prácticas sostenibles.

#### 3.1.6 Mapa de Puntos de Reciclaje
- RF13: El sistema debe mostrar un mapa interactivo con la localización de puntos de reciclaje cercanos.
- RF14: El mapa debe proporcionar información en tiempo real sobre la capacidad y tipos de materiales aceptados en cada punto de reciclaje.
- RF15: Los usuarios deben poder programar recogidas a domicilio para grandes cantidades de material reciclable.

#### 3.1.7 Reportes y Análisis
- RF16: El sistema debe generar reportes sobre las actividades de reciclaje para empresas y centros de acopio.
- RF17: El sistema debe proporcionar un dashboard de impacto ambiental para los usuarios.

### 3.2 Requisitos No Funcionales

#### 3.2.1 Rendimiento
- RNF1: El tiempo de respuesta para cualquier operación del sistema no debe exceder los 3 segundos bajo carga normal.
- RNF2: El sistema debe ser capaz de manejar al menos 1000 usuarios concurrentes sin degradación significativa del rendimiento.

#### 3.2.2 Seguridad
- RNF3: Todas las comunicaciones entre el cliente y el servidor deben ser encriptadas utilizando HTTPS.
- RNF4: Las contraseñas de los usuarios deben ser almacenadas de forma segura utilizando algoritmos de hashing adecuados.
- RNF5: El sistema debe implementar protección contra ataques comunes como SQL injection y cross-site scripting (XSS).

#### 3.2.3 Usabilidad
- RNF6: La interfaz de usuario debe ser intuitiva y fácil de usar, con un tiempo de aprendizaje no superior a 30 minutos para un usuario promedio.
- RNF7: El sistema debe ser accesible y usable en dispositivos móviles, implementando un diseño responsivo.

#### 3.2.4 Confiabilidad
- RNF8: El sistema debe tener un tiempo de actividad de al menos 99.9% excluyendo el mantenimiento programado.
- RNF9: El sistema debe realizar copias de seguridad automáticas de los datos al menos una vez al día.

#### 3.2.5 Mantenibilidad
- RNF10: El código fuente debe seguir las mejores prácticas de codificación y estar bien documentado.
- RNF11: El sistema debe utilizar un sistema de control de versiones (Git) con un flujo de trabajo definido para facilitar el mantenimiento y las actualizaciones.

#### 3.2.6 Portabilidad
- RNF12: El sistema debe ser compatible con los navegadores web más comunes (Chrome, Firefox, Safari, Edge) en sus versiones más recientes.

#### 3.2.7 Escalabilidad
- RNF13: La arquitectura del sistema debe permitir la adición de nuevos módulos o funcionalidades sin requerir cambios significativos en la estructura existente.

#### 3.2.8 Internacionalización
- RNF14: El sistema debe estar preparado para la internacionalización, permitiendo la fácil adición de nuevos idiomas en el futuro.