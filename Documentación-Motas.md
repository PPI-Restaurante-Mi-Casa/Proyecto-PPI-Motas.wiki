# Documentación Oficial del Proyecto Motas

## 1. Contexto y Problema a Resolver
La veterinaria Motas, ubicada en Itagüí, cuenta con aproximadamente 70 clientes activos[cite: 12]. Actualmente, la clínica enfrenta desafíos en la gestión de citas y en la atención de emergencias, lo que ocasiona desorden en los turnos y citas duplicadas[cite: 12]. Además, los clientes carecen de un canal de comunicación centralizado para acceder a información rápida sobre los servicios o actuar de manera oportuna ante situaciones críticas con sus mascotas[cite: 12].

## 2. Objetivos del Sistema
* Desarrollar una plataforma digital (utilizando HTML, CSS, JavaScript y Python) para el registro y control eficiente de citas y clientes[cite: 12].
* Reducir los tiempos de espera mediante un sistema de agendamiento digital que evite conflictos de horarios[cite: 12].
* Implementar una base de datos segura para almacenar la información de los usuarios, las mascotas y la clínica[cite: 12].
* Diseñar una interfaz intuitiva y accesible (bajo estándares WCAG) para usuarios de todas las edades[cite: 12].

## 3. Alcance y Limitaciones
El aplicativo web será una plataforma integral que ofrecerá:
* Una línea de emergencia 24/7 y enlace a Google Maps para la ubicación física de la sede[cite: 12].
* Formularios de contacto directos enviados al correo de la veterinaria[cite: 12].
* Gestión estructurada de servicios, veterinarios, citas, clientes y mascotas mediante tablas relacionales[cite: 12].

**Limitaciones del sistema:**
* No se procesarán pagos a través de la aplicación[cite: 12].
* No se ofrecerá un chat de comunicación directa en tiempo real dentro de la plataforma[cite: 12].

## 4. Requisitos Principales
### Funcionales
* **Gestión de Roles:** El sistema permite el inicio de sesión para roles de "Veterinario" (administración de servicios y adopciones) y "Cliente" (agendamiento y visualización)[cite: 12].
* **Agendamiento:** Los clientes pueden agendar citas web y los veterinarios pueden ver, modificar o eliminar estas citas[cite: 12].
* **Seguridad:** El sistema cifra y almacena las contraseñas de los usuarios de forma segura[cite: 12].
* **Contenido:** Se incluye una sección de noticias/blog sobre la salud de las mascotas, administrable por los veterinarios[cite: 12].

### No Funcionales
* **Tecnología:** Desarrollo backend en Python con bases de datos MySQL (migrable a AWS RDS)[cite: 12].
* **Diseño UI/UX:** Interfaz amigable con paleta de colores azul y rosado, adaptable a dispositivos móviles y computadoras de escritorio[cite: 12].
* **Rendimiento y Seguridad:** Tiempos de respuesta rápidos en la carga y mecanismos seguros de recuperación de contraseñas[cite: 12].

<br>