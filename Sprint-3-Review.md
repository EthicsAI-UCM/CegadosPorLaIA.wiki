# 📝 Sprint 3 Review: Implicaciones Sociales, Sesgos y Diseño Ético

## 🎯 Resumen del Sprint
El Sprint 3 se centró en la dimensión **ética y social** del proyecto, abordando los desafíos éticos y las implicaciones sociales de la IA a gran escala, a la par que se aplicaron mejoras estructurales clave en el repositorio de GitHub. El objetivo principal fue fortalecer la postura argumental del equipo y la trazabilidad documental, integrando las lecciones aprendidas en el debate anterior.

---

## 1. Implicaciones Sociales y Diseño Ético
* Se elaboró el documento de **Desafíos Éticos**, profundizando en riesgos de errores sistemáticos, dependencia, privacidad masiva y problemas regulatorios globales.
* Se definieron las **Posturas "Macro"** del equipo (Accelerationist, Safetyist, Skeptic), adoptando una posición intermedia alineada con los límites éticos del proyecto.
* Se establecieron **límites estrictos para la personalización**, permitiendo solo personalización funcional (velocidad, detalle) y prohibiendo la interpretativa, ideológica o aquella que pudiera reforzar sesgos.
* Se adoptó una política explícita de **"seguridad del tercero no usuario"** para proteger a terceros involuntariamente grabados.

---

## 2. Preparación para el Pitch y el Debate
* Se elaboró el documento de **Profundización del Proyecto tras el Debate**, abordando sistemáticamente las 6 principales debilidades detectadas en el Sprint 2 (viabilidad institucional, dependencia tecnológica, actualizaciones, gestión de errores, sostenibilidad económica e inconsistencia de licencias).
* Se reforzó la **viabilidad tecnológica** con un plan escalonado (plan B) que incluye optimización del modelo mediante *quantization* y *distillation*.
* Se detalló el sistema de **actualizaciones centralizadas** basado en reportes anónimos y datos sintéticos, coherente con la política de no almacenar imágenes.

---

## 3. Aspectos Técnicos y de Viabilidad
* Se calculó el **hardware necesario y el coste aproximado del entrenamiento** del sistema multimodal (estimado en $2000 - $3000 USD y 624 GPU·h), con una justificación clara de por qué se asume un factor ×3 en el tiempo de entrenamiento.
* Se definieron los **datasets necesarios** (MS COCO, VizWiz, Ego4D) y los datos faltantes que se necesitarían crear mediante colaboración con asociaciones.
* Se establecieron **Criterios de Calidad y Go/No-Go** para la evaluación del modelo (ej. CIDEr, Recall de obstáculos críticos $\ge 99\%$, SUS $\ge 80$).

---

## 4. Estándares de GitHub y Documentación
* Se cumplió el objetivo de reescritura y ampliación del **README**, que ahora incluye propósito, arquitectura y estado del proyecto.
* Se **reorganizó el repositorio**, creando directorios para cada Sprint (`/Sprint 1`, `/Sprint 2`, `/Sprint 3`), mejorando la trazabilidad.
* La **Wiki** se actualizó con las nuevas secciones del Sprint 3.
* Se justificó la coherencia del **sistema de licencias** (**Open Core** con MIT + Modelo entrenado con CC BY-NC) como un compromiso ético y legal.

---

## 🧩 Resultados y Entregables

### Entregables principales
* Documento de **Desafíos Éticos** (entregado en campus).
* Documento de **Entrenamiento del Sistema** (hardware, coste, datasets, evaluación).
* Documento de **Profundización del Proyecto tras el Debate** (plan B, viabilidad, legalidad).
* **README** del repositorio ampliado y profesionalizado.
* **Repositorio GitHub** con estructura por Sprints.
* **Wiki** actualizada.

### Aspectos cumplidos del Sprint Goal
* ✅ Respuestas a puntos débiles del debate anterior elaboradas y documentadas.
* ✅ Análisis completo de Implicaciones Sociales, Sesgos y Diseño Ético.
* ✅ Límites de personalización éticos y funcionales definidos.
* ✅ README reescrito y completo.
* ✅ Repositorio reorganizado en carpetas por Sprints (cumpliendo la recomendación explícita).
* ✅ Cálculo de costes de entrenamiento y datasets justificados.

---

## 💬 Retroalimentación del Debate
El debate se centró en la **viabilidad tecnológica a escala global** y la **coherencia técnica/económica** de las decisiones del proyecto.

* El equipo defendió de forma sólida la adaptabilidad del modelo a diferentes culturas mediante múltiples datasets globales y la opción de *fine-tuning* local.
* Se identificó una **falla de coherencia grave** en los documentos previos al citar "caída de servidor" en un sistema que se afirma que es puramente local (lo que el equipo reconoció como un error pendiente de corregir).
* Hubo desacuerdo y preguntas sobre la **subestimación del coste de entrenamiento** del modelo y el cálculo de FLOPS, lo que indica que la justificación económica y técnica necesita aún más rigor.
* El equipo no profundizó en la definición de **"fallo crítico"** a pesar de que este concepto es central para la seguridad del sistema.
* La decisión de no hacer juicios de valor fue defendida, pero no se exploró suficientemente la relevancia de las expresiones emocionales para un usuario ciego.
* El equipo mostró unidad en la adopción de una postura "macro" intermedia.

---

## 🧠 Conclusión del Sprint Review
El Sprint 3 ha dotado al proyecto de una **robusta fundamentación ética, social y legal**, con un análisis profundo de los sesgos y los riesgos de la IA a gran escala. La corrección estructural de GitHub y la profundización argumental de las debilidades previas son un avance significativo. Sin embargo, persisten fragilidades en la **coherencia conceptual** (local vs. servidor), el **rigor económico-técnico** (coste y FLOPS) y la **definición de seguridad** (fallo crítico), que deben ser priorizadas.