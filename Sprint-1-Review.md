# **Sprint Review – Sprint 1: "Especificación, Diseño y Privacidad"**

**Proyecto:** Cegados por la IA  
**Equipo:** Grupo 1  
**Duración del Sprint:** 08/10/2025 – 21/10/2025  
**Sprint Goal:** Reforzar la especificación del proyecto con mock-ups funcionales y un análisis de privacidad exhaustivo, estableciendo una base sólida para el desarrollo futuro.  

---

## 🎯 **Resumen del Sprint**

Durante este primer sprint, el equipo se centró en tres ejes principales:

1. **Gestión y metodología Scrum:**  
   - Se asignaron los roles del equipo y se definieron las responsabilidades de cada miembro (Product Owner, Scrum Master, Experto Git y Desarrollador/Investigador).  
   - Se documentó la planificación del sprint en la wiki del proyecto, estableciendo un flujo de trabajo colaborativo y transparente.

2. **Refinamiento del proyecto y creación de mock-ups:**  
   - Se amplió la especificación inicial tras el debate en clase, reforzando los puntos débiles detectados (privacidad, procesamiento local, supervisión humana y sostenibilidad).  
   - Se elaboró un **diagrama de flujo funcional** que muestra los componentes principales del sistema:  
     **Cámara → Chip de Procesamiento Local → Modelo Multimodal → Salida de Audio.**  
     Este esquema ayudó a comunicar la arquitectura interna de las gafas de forma clara y accesible.

3. **Análisis y entrega de privacidad:**  
   - Se seleccionaron los tres aspectos de privacidad a desarrollar:  
     1. Mapa de datos y minimización.  
     2. Cumplimiento del IA Act.  
     3. Retención y borrado de datos.  
   - Se completó el análisis normativo conforme al **GDPR**, **LOPDGDD** y **IA Act**, identificando riesgos y proponiendo estrategias de mitigación específicas.  
   - Se elaboró el documento final del sprint (“Análisis de Privacidad y Cumplimiento Normativo”), que resume el cumplimiento legal, las bases jurídicas y las medidas técnicas del sistema.

---

## 🧩 **Resultados y Entregables**

**Entregables principales:**
- Documento de Especificación y Análisis de Privacidad.  
- Diagrama de flujo del sistema (mock-up funcional).  
- Registro de roles, responsabilidades y planificación Scrum.  

**Aspectos cumplidos del Sprint Goal:**
- ✅ Se reforzó la especificación del proyecto.  
- ✅ Se desarrollaron los mock-ups funcionales.  
- ✅ Se completó el análisis de privacidad, cumplimiento y mitigación de riesgos.  
- ✅ Se documentaron todos los resultados en la wiki del proyecto.

**Aspectos pendientes o a mejorar:**
- Falta pulir la conexión entre el diseño técnico (mock-ups) y la implementación futura.  
- Se detectó que la definición del **ciclo de vida de los datos** necesita mayor detalle para garantizar trazabilidad y transparencia.  
- Es necesario preparar un **esquema de validación del sistema** para comprobar que la supervisión humana sea efectiva.

---

## 💬 **Retroalimentación del debate en clase**

Durante el debate se plantearon críticas y preguntas clave que ayudaron al equipo a mejorar el enfoque ético y técnico del proyecto:

- **Privacidad ilusoria:** se reforzó la idea de no almacenar ni transferir datos, aplicando difuminado de rostros de terceros.  
- **Procesamiento local vs nube:** se aclaró que todo el procesamiento ocurre “on the edge”, sin conexión externa.  
- **Reentrenamiento del modelo:** se decidió que las mejoras se harán a través de reportes, no mediante recopilación de datos reales.  
- **Supervisión humana y dependencia:** se incorporó un plan de formación al usuario y testeo previo al lanzamiento.  

Estas aportaciones fueron incorporadas en el documento final, elevando el nivel de madurez del proyecto.

---

## 🧠 **Conclusión del Sprint Review**

El equipo logró cumplir con el objetivo del sprint, entregando una documentación sólida, una estructura técnica coherente y un análisis normativo riguroso.  
La combinación entre **privacidad por diseño**, **procesamiento local** y **supervisión humana efectiva** sienta las bases para el desarrollo futuro del sistema.  
El siguiente paso será validar los componentes técnicos, mejorar la trazabilidad del ciclo de vida de los datos y preparar la fase de implementación.
