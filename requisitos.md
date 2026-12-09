# Catálogo de Requisitos: Modernización de la Infraestructura Informática de Noroeste Diseño S.L.

## 1. Requisitos funcionales

| ID | Ámbito | Descripción del requisito | Prioridad (MoSCoW) |
| :--- | :--- | :--- | :--- |
| **RF01** | Almacenamiento compartido | El sistema debe proporcionar un repositorio centralizado de archivos accesible en red local por los 20 puestos de trabajo, eliminando el almacenamiento disperso en ordenadores individuales. | **Must** |
| **RF02** | Almacenamiento compartido | El sistema de archivos compartidos debe gestionar el bloqueo o control de versiones de documentos para evitar conflictos y duplicidades cuando varios técnicos trabajen con archivos de gran tamaño. | **Must** |
| **RF03** | Gestión de usuarios y permisos | La solución debe permitir la creación y administración centralizada de cuentas de usuario y grupos organizados por departamentos (Administración, Técnico y Dirección/Comercial). | **Must** |
| **RF04** | Gestión de usuarios y permisos | El sistema debe aplicar control de acceso basado en permisos, restringiendo las carpetas de Administración exclusivamente a sus 4 integrantes y segmentando los recursos del resto de departamentos. | **Must** |
| **RF05** | Copias de seguridad | La infraestructura debe ejecutar copias de seguridad automatizadas y programadas de toda la información corporativa sin requerir intervención manual diaria. | **Must** |
| **RF06** | Copias de seguridad | El sistema de respaldo debe permitir la recuperación selectiva de archivos individuales y la restauración completa de volúmenes ante fallos o borrados accidentales. | **Must** |
| **RF07** | Acceso remoto | La solución debe ofrecer un canal de acceso remoto seguro que permita a los empleados conectados desde fuera de la oficina acceder a sus carpetas y recursos autorizados. | **Should** |
| **RF08** | Monitorización | El sistema debe supervisar de forma continua el estado y disponibilidad de los servicios críticos (almacenamiento, red, copias de seguridad y acceso remoto) y generar alertas ante fallos. | **Should** |
| **RF09** | Documentación y formación | Se debe entregar documentación técnica completa de la infraestructura y guías básicas de uso para el personal de la empresa. | **Could** |

---

## 2. Requisitos no funcionales

| ID | Categoría | Descripción del requisito | Prioridad (MoSCoW) |
| :--- | :--- | :--- | :--- |
| **RNF01** | Capacidad | El sistema de almacenamiento centralizado debe contar con una capacidad útil inicial superior a 4 TB (al menos el doble de los ~2 TB actuales) para absorber el crecimiento de proyectos de arquitectura e ingeniería. | **Must** |
| **RNF02** | Seguridad y confidencialidad | Todas las comunicaciones de acceso remoto deben viajar cifradas extremo a extremo y requerir autenticación individualizada para proteger los planos y datos de clientes. | **Must** |
| **RNF03** | Disponibilidad y continuidad | La migración y puesta en marcha no debe provocar interrupciones superiores a 4 horas dentro del horario laboral, garantizando la conservación del 100 % de los datos existentes. | **Must** |
| **RNF04** | Rendimiento | La transferencia de archivos de gran tamaño dentro de la red local debe aprovechar la infraestructura Ethernet Gigabit existente, evitando cuellos de botella en el trabajo simultáneo de los 12 técnicos. | **Should** |
| **RNF05** | Recuperación ante fallos | En caso de fallo crítico del almacenamiento principal, el sistema de copias de seguridad debe permitir restaurar la operatividad de los datos esenciales en un tiempo máximo (RTO) de 4 horas. | **Should** |
| **RNF06** | Escalabilidad | La arquitectura implantada debe permitir ampliar la capacidad de almacenamiento y el número de cuentas de usuario en el futuro sin necesidad de rediseñar el sistema desde cero. | **Could** |
| **RNF07** | Mantenibilidad | Dado que la empresa carece de departamento informático propio, los servicios implantados deben operar de forma autónoma y contar con una interfaz de administración sencilla. | **Could** |

---

## 3. Justificación de prioridades (Método MoSCoW)

* **RF01 y RF04 (Must - Imprescindible):** La centralización del almacenamiento y la restricción estricta de permisos para Administración responden directamente al núcleo del encargo y a las exigencias críticas manifestadas en la reunión (evitar versiones duplicadas en el área técnica y garantizar la confidencialidad de los datos administrativos). Sin estos requisitos el proyecto carece de sentido.
* **RF07 y RF08 (Should - Importante):** El acceso remoto seguro y la monitorización de servicios aportan un gran valor operativo y preventivo, pero la empresa puede seguir operando internamente en la oficina si su despliegue se realiza en una segunda fase o con funcionalidades básicas iniciales.
* **RNF06 (Could - Deseable):** Garantizar una fácil escalabilidad a futuro es muy conveniente para acompañar el crecimiento de la empresa, pero no bloquea la puesta en marcha inmediata ni la resolución de los problemas urgentes actuales dentro del presupuesto de 8.000 €.

---

## 4. Restricciones del proyecto

1. **Presupuesto máximo de 8.000 €:** Limita la inversión en nuevo hardware y licencias de pago recurrente, obligando a dimensionar con precisión los recursos y priorizar soluciones con buena relación coste-beneficio.
2. **Plazo máximo de ejecución de 6 semanas:** Impone un calendario ajustado que exige planificar las compras, la configuración previa y las pruebas sin margen para retrasos en suministros.
3. **Reutilización del equipamiento existente:** Obliga a auditar y aprovechar los 20 ordenadores con Windows 11, la red Ethernet Gigabit, la fibra óptica de 600 Mbps y, en la medida de lo posible, el NAS de 4 TB o el servidor físico de 5 años si su estado técnico lo permite.
4. **Cero pérdida de datos y mínima parada operativa:** Como señaló la Dirección, la empresa no puede detener su actividad durante días ni perder información de clientes; esto obliga a realizar migraciones fuera de horario laboral (tardes o fines de semana) y mantener respaldos íntegros antes de cada cambio.
5. **Ausencia de personal informático propio:** Condiciona la complejidad de la solución, descartando arquitecturas difíciles de operar que requieran administración diaria especializada.

---

## 5. Criterios de aceptación

* **Criterio para RF04 (Gestión de permisos por departamento):**
  * *Prueba a realizar:* Iniciar sesión con una cuenta de usuario del **Departamento técnico** y otra del **Departamento de administración** desde distintos puestos Windows 11, intentando acceder a las carpetas compartidas de Administración.
  * *Condición de éxito:* El usuario de Administración puede leer, crear y modificar archivos en su carpeta departamental, mientras que el usuario técnico recibe un mensaje de acceso denegado y no puede visualizar ni abrir el contenido.
* **Criterio para RF05 y RF06 (Copias de seguridad automatizadas y restauración):**
  * *Prueba a realizar:* Verificar la ejecución automática programada de una copia de seguridad completa sin intervención manual, eliminar intencionadamente un archivo de prueba de gran tamaño del repositorio compartido y ejecutar el proceso de recuperación.
  * *Condición de éxito:* El registro del sistema confirma que el respaldo se completó sin errores y el archivo eliminado se restaura íntegramente en su ubicación original manteniendo su contenido intacto.
* **Criterio para RF07 y RNF02 (Acceso remoto seguro):**
  * *Prueba a realizar:* Establecer una conexión desde una red externa (fuera de la oficina) utilizando las credenciales de un trabajador autorizado e intentar abrir y guardar un documento compartido.
  * *Condición de éxito:* El acceso requiere autenticación válida, el tráfico viaja cifrado y el usuario accede únicamente a las carpetas para las que tiene permisos en la red local.

---

## 6. Información pendiente de confirmar con el cliente

Antes de pasar al diseño técnico definitivo de la solución, es necesario aclarar con **Noroeste Diseño S.L.** los siguientes puntos:

1. **Estado técnico del hardware actual:** ¿Cuál es el estado real del servidor físico de 5 años (procesador, memoria RAM, estado de los discos, garantía) y del dispositivo NAS de 4 TB (modelo exacto, número de bahías disponibles, configuración RAID actual)?
2. **Volumen de teletrabajo simultáneo y aplicaciones utilizadas:** ¿Cuántos de los 20 empleados necesitan conectarse de forma remota al mismo tiempo y qué tipo de software utilizan desde casa (solo acceso a documentos ofimáticos/PDF o apertura directa de archivos pesados de CAD/arquitectura)?
3. **Política de retención y ubicación externa de copias de seguridad:** ¿Cuánto tiempo histórico de versiones antiguas necesitan conservar por requisitos legales o de proyectos (semanas, meses, años) y si disponen de un segundo emplazamiento físico o preferencia por almacenamiento externo/nube para proteger las copias frente a incendios o robos en la oficina?
4. **Ventanas horarias disponibles para la implantación:** ¿Qué franjas horarias exact