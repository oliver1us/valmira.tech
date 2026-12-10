---
name: bitacora-valmira
description: Reglas editoriales obligatorias para crear, traducir, reorganizar o revisar entradas e índices temáticos de la bitácora técnica Valmira.
---

Valmira es, ante todo, la bitácora de configuración de su autor. Se comparte para que otras personas también puedan usarla. Decide el título, la ubicación y el orden pensando primero en esta pregunta: «Dentro de seis meses, ¿cómo encontraré este recurso y cómo sabré que me sirve?».

1. **Dar a cada nota una ruta por tema.** Debe ser posible encontrarla desde el Blog sin conocer la fecha ni el título exacto. Reutiliza los temas existentes (por ejemplo, `Kubernetes`, sin crear un duplicado `k8s`). Usa el índice de la etiqueta cuando ya agrupe el contenido deseado. Añade una sección nueva solo cuando tenga contenido.
2. **Escribir para volver a consultar.** Nombra la tarea y el recurso con palabras reconocibles. Abre con el resultado y los requisitos. En una guía larga, ofrece un índice y encabezados que lleven al manifiesto, comando o verificación concreta. Identifica qué valores se sustituyen, con qué identidad se ejecutan los pasos y cómo reconocer el resultado esperado.
3. **Conectar las entradas donde la relación sea útil.** Conserva una sola nota por tarea aunque pertenezca a varios temas. Las etiquetas sirven para agrupar; un enlace en el cuerpo debe explicar por qué consultar la otra nota. Usa referencias Hugo al contenido en el idioma actual. Esos enlaces servirán al futuro grafo y sus backlinks; no inventes relaciones para llenar el grafo.
4. **Ofrecer la misma herramienta en español e inglés.** Mantén ambas versiones en la misma carpeta. Localiza títulos, descripciones y explicaciones; conserva el alcance, los ejemplos y los resultados esperados.
5. **Publicar la configuración reutilizable.** Especifica los requisitos que sí importan y declara una vez los valores que el lector debe elegir. Usa datos sintéticos y comandos copiables. Revisa también lo que aparece en terminales e imágenes: ningún ejemplo debe revelar clientes, infraestructura interna, datos personales ni credenciales.
6. **Distinguir explicación de evidencia.** Un diagrama explica una relación. Una captura documenta un resultado observado: conserva el comando como texto y describe qué demuestra la imagen y en qué laboratorio se obtuvo. No presentes una transcripción como una captura de la interfaz ni una salida esperada como una prueba ejecutada.

Antes de dar una entrada por lista, comprueba en el sitio generado que se llega desde su tema, que sus referencias e índice llevan al recurso anunciado y que el selector de idioma abre la misma nota traducida.
