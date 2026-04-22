# 🧠 Actividad 6: Arquitectura Híbrida

## 📌 Descripción
Implementación de una arquitectura de IA híbrida utilizando un LLM para extracción de conocimiento y un sistema simbólico para validación lógica.

---

## 📄 Contenido

- Dataset legal boliviano
- Extracción de entidades y relaciones (tripletas)
- Grafo de conocimiento (Mermaid)
- Código simbólico en Python
- Reflexión crítica

---

## 📊 Grafo de conocimiento

(Adjuntar imagen aquí)

---

## 💻 Código de ejemplo

```python
def califica_credito(es_persona_natural, tiene_vivienda, ingreso, tiene_deudas, capacidad_pago):
    if not es_persona_natural:
        return "No califica"
    if tiene_vivienda:
        return "No califica"
    if ingreso > 7000:
        return "No califica"
    if tiene_deudas:
        return "No califica"
    if not capacidad_pago:
        return "No califica"
    return "Califica"
``` id="readme2"
![Grafo](grafo.png)
