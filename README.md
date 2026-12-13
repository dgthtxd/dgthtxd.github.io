# DGTH - Prototipo Web de Chat Embebido 

Sitio web estático publicado mediante **GitHub Pages** (`dgthtxd.github.io`) como prueba de concepto para incrustar una ventana flotante de chat conectada a un flujo webhook de **n8n** (`n8n.txdpucp.net`).

---

## Estado del Proyecto

* **Estado actual:** Inactivo / En proceso de archivo (sin modificaciones operativas por más de 12 meses).
* **Motivo de cierre:** El prototipo cumplió su etapa de evaluación técnica. Se despublica el sitio y se archiva el repositorio como referencia histórica para evitar exposición pública de endpoints.

---

## Arquitectura del Prototipo

```text
Visitante (Web) ──▶ index.html (Botón flotante + iframe) ──▶ Webhook Chat (n8n)
