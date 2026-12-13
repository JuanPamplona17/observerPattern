# Sistema de Publicación de Noticias (Patrón Observer)

Ejemplo en Python del patrón de diseño de comportamiento **Observer (Observador)** aplicado a un sistema de noticias donde múltiples medios se suscriben para recibir actualizaciones cuando los reporteros publican nuevas noticias.

## Archivos

- `main.py`: implementa las interfaces y clases del patrón:
  - `Sujeto` (`ABC`): interfaz que define `registrar`, `eliminar` y `notificar`.
  - `Observador` (`ABC`): interfaz que define `actualizar(reportero, noticia)`.
  - `Noticias`: sujeto concreto que mantiene la lista de observadores y notifica al publicar (`publicar`).
  - `Web`, `TVChannel` y `AppMovil`: observadores concretos que reaccionan mostrando la noticia en su respectivo medio.
  - `Reportero`: publica noticias en el sistema mediante `publicar_noticia(noticia)`.

## Requisitos

- Python 3 (usa únicamente el módulo `abc` de la librería estándar).

## Cómo ejecutar

```bash
python3 main.py
```

## ¿Cómo funciona el patrón?

Cuando un `Reportero` llama a `publicar_noticia`, la instancia de `Noticias` (el sujeto) invoca `notificar`, recorriendo los observadores registrados (`Web`, `TVChannel`, `AppMovil`) y llamando a su método `actualizar` sin acoplar el sistema emisor a los medios concretos.
