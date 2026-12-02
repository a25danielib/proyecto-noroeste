# Definición del Proyecto: Modernización de la Infraestructura Informática de Noroeste Diseño S.L.

## 1. Contexto y situación actual

**Noroeste Diseño S.L.** es una pyme dedicada al diseño y desarrollo de proyectos de arquitectura e ingeniería. Su plantilla actual está formada por **20 trabajadores** organizados en tres áreas:
* **Departamento técnico:** 12 empleados.
* **Administración:** 4 empleados.
* **Dirección y gestión comercial:** 4 empleados.

Debido a un crecimiento rápido sin planificación tecnológica previa, la empresa carece de departamento informático propio y cuenta con una infraestructura heterogénea:
* 20 puestos de trabajo equipados con Windows 11.
* 1 servidor físico con cinco años de antigüedad y 1 dispositivo NAS de 4 TB.
* Red local Ethernet Gigabit y salida a Internet mediante fibra óptica de 600 Mbps.
* Alrededor de 2 TB de datos dispersos entre los ordenadores locales de cada empleado.

Esta estructura descentralizada provoca duplicidad de archivos, descontrol en los permisos de acceso, copias de seguridad manuales e irregulares, dificultades para el teletrabajo, falta de monitorización de fallos y ausencia de documentación técnica.

---

## 2. Partes interesadas (Stakeholders)

| Parte interesada | Rol en el proyecto | Interés o necesidad principal |
| :--- | :--- | :--- |
| **Dirección de Noroeste Diseño S.L.** | Cliente / Patrocinador | Garantizar la continuidad del negocio sin cortes prolongados, proteger la información de los clientes y cumplir con el presupuesto (máx. 8.000 €) y el plazo (máx. 6 semanas). |
| **Departamento técnico (12 empleados)** | Usuarios principales | Compartir archivos pesados de forma centralizada evitando conflictos de versiones, y poder acceder de manera segura a los recursos cuando teletrabajan. |
| **Departamento de administración (4 empleados)** | Usuarios clave | Asegurar la confidencialidad y el aislamiento de la documentación administrativa y contable frente a usuarios no autorizados. |
| **Empresa de servicios informáticos (Equipo de proyecto)** | Proveedor / Equipo técnico | Definir, planificar y ejecutar la modernización cumpliendo los requisitos y restricciones acordadas, entregando una infraestructura escalable y documentada. |

---

## 3. Problemas y necesidades

| Problema identificado | Necesidad del proyecto |
| :--- | :--- |
| **Almacenamiento disperso:** Los archivos se guardan localmente en cada PC, generando duplicidades y versiones desactualizadas. | Implantar un sistema de almacenamiento centralizado y compartido accesible desde todos los puestos. |
| **Falta de control de accesos:** No existe gestión unificada de usuarios ni restricciones por departamentos. | Disponer de un sistema centralizado de autenticación y gestión de permisos basados en roles/departamentos. |
| **Copias de seguridad deficientes:** Los respaldos se hacen de forma manual y sin periodicidad fija, con alto riesgo de pérdida de datos. | Establecer un sistema automatizado y periódico de copias de seguridad que proteja los ~2 TB de datos existentes. |
| **Dificultades en el teletrabajo:** Los empleados remotos no tienen un método estandarizado y seguro para acceder a los recursos internos. | Habilitar un mecanismo de acceso remoto seguro a la red y archivos corporativos. |
| **Ausencia de supervisión:** No se detectan fallos o caídas en los servicios hasta que los usuarios reportan el problema. | Implementar un sistema de monitorización que supervise el estado de los servicios críticos y alerte ante incidencias. |
| **Falta de documentación:** No existen planos, inventarios ni manuales de la red ni de los equipos. | Elaborar documentación técnica completa sobre la arquitectura implantada y su administración. |

---

## 4. Objetivos

### Objetivo general
Modernizar y centralizar la infraestructura informática de **Noroeste Diseño S.L.** en un plazo máximo de **6 semanas** y con un presupuesto tope de **8.000 €**, garantizando la seguridad, disponibilidad y escalabilidad de los datos sin interrumpir la actividad diaria de la empresa.

### Objetivos específicos (SMART)
1. **Centralización y migración de datos:** Consolidar el 100 % de los aproximadamente 2 TB de información dispersa en un repositorio centralizado antes de finalizar la semana 4, logrando que los 20 empleados trabajen sobre una única versión actualizada de cada documento.
2. **Gestión de identidades y permisos:** Configurar en un plazo máximo de 3 semanas un directorio centralizado de usuarios y grupos que restrinja el acceso a las carpetas de Administración exclusivamente a sus 4 integrantes y segmente los permisos del resto de departamentos.
3. **Automatización de copias de seguridad:** Implantar antes de la semana 5 un sistema de respaldo automático diario para el 100 % de los datos críticos, verificando mediante una prueba de restauración exitosa que el tiempo de recuperación no supera las 4 horas.
4. **Acceso remoto y monitorización:** Habilitar antes de finalizar la semana 6 un canal de acceso remoto cifrado para los trabajadores en remoto y un panel de supervisión activo que registre la disponibilidad de los servicios críticos las 24 horas del día.
5. **Documentación y continuidad operativa:** Entregar al cierre del proyecto (semana 6) el 100 % de los manuales técnicos y de usuario, asegurando que las tareas de despliegue hayan supuesto menos de 4 horas de corte efectivo dentro del horario laboral.

---

## 5. Alcance del proyecto

### Elementos incluidos
* Análisis de la infraestructura actual y diseño de la arquitectura de red y servicios modernizada.
* Implantación y configuración del sistema centralizado de almacenamiento y de gestión de usuarios/permisos.
* Migración íntegra de los ~2 TB de datos existentes hacia el nuevo entorno centralizado.
* Configuración del sistema automatizado de copias de seguridad y realización de pruebas de restauración.
* Configuración del acceso remoto seguro para teletrabajo y del sistema de monitorización de servicios.
* Elaboración de la documentación técnica de la infraestructura y formación básica inicial para los usuarios.

### Elementos excluidos
* **Sustitución de los 20 equipos cliente:** Los ordenadores actuales con Windows 11 funcionan correctamente y se mantendrán.
* **Desarrollo de software a medida o ERP/CAD:** El proyecto cubre infraestructura y servicios de red, no el desarrollo o compra de aplicaciones específicas de arquitectura/ingeniería.
* **Mantenimiento informático continuo tras la entrega:** Las tareas operativas diarias o soporte técnico indefinido quedan fuera del encargo inicial (requerirían un contrato de mantenimiento aparte).
* **Obra civil o recableado estructural completo:** Se aprovechará la red Ethernet Gigabit existente salvo ajustes menores imprescindibles.

---

## 6. Entregables

1. **Documento de definición, análisis y diseño del proyecto:** Documentación inicial con el alcance, requisitos, planificación y esquema lógico de la nueva infraestructura.
2. **Infraestructura y servicios desplegados y operativos:** Entorno centralizado de archivos, gestión de usuarios, acceso remoto, copias de seguridad automáticas y sistema de monitorización funcionando en producción con los datos migrados.
3. **Informe de pruebas y validación:** Registro de las pruebas de funcionamiento, conectividad remota, permisos y restauración de copias de seguridad realizadas antes del cierre.
4. **Manuales técnicos y de usuario:** Guía de administración de la nueva infraestructura (inventario, configuración, políticas de backup) y manuales básicos de uso para los trabajadores (acceso a carpetas y conexión remota).

---

## 7. Restricciones

* **Presupuesto limitado (máximo 8.000 €):** Condiciona la selección de equipamiento y licencias, obligando a priorizar soluciones con buena relación coste-eficacia y a reutilizar hardware existente siempre que sea viable.
* **Plazo estricto (máximo 6 semanas):** Exige una planificación ajustada por fases y paralelizar tareas (como la preparación de equipos en laboratorio antes de instalarlos en la oficina) para no sufrir retrasos.
* **Continuidad del negocio (mínimas interrupciones):** Al no poder detener la actividad durante varios días, las migraciones de datos y cortes de red deberán planificarse fuera del horario laboral o de forma escalonada por departamentos.
* **Conservación íntegra de la información:** Impone realizar copias de seguridad previas y verificaciones exhaustivas antes de mover o eliminar los datos alojados actualmente en los 20 puestos de trabajo.
* **Reutilización de equipamiento y escalabilidad futura:** Limita la compra de hardware nuevo innecesario (aprovechando los 20 PCs, la red Gigabit y evaluando el estado del NAS/servidor), pero exige que la solución elegida permita ampliar capacidad y usuarios a medio plazo sin rediseñar todo el sistema.
* **Ausencia de personal informático interno:** Como la empresa no tiene técnicos propios, la solución implantada debe ser estable, fácil de mantener y quedar perfectamente documentada.