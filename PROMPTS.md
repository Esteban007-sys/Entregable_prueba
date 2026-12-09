# Registro de Uso Responsable de IA (`PROMPTS.md`)

En este documento se detallan las consultas puntuales realizadas a herramientas de inteligencia artificial como apoyo durante el desarrollo de la landing page de **Valhalla**.

---

### Prompt 1
Aquí pedí ayuda a la IA del navegador para que me extrajera todas las fuentes y tipografías listas para pegar:

![Referencia de tokens y paleta](image.png)

> *"Toma esta imagen de referencia y genérame la sección de `@theme` que va en el `<head>`, con la intención de solo copiar y pegar la paleta de colores en el archivo y llamarlos bajo el mismo nombre cuando se requieran."*

---

### Prompt 2
En este punto tuve que pedir ayuda a la IA porque no logré hacer funcionar por mi cuenta el botón móvil para desplegar la navegación en la misma página:

> *"Lee y dime por qué no funciona el botón del `navbar` cuando se activa el modo mobile-first."*

**Respuesta de la IA:**

> *"El botón móvil no funciona porque era un `<button>` decorativo sin lógica. Para hacerlo 100 % funcional solo con HTML y CSS (y responder la pregunta clave de tu defensa: '¿Cómo resolviste el menú sin una sola línea de JavaScript?'), usa el patrón Checkbox Hack (`<input type="checkbox">` + `peer`)."*

---

### Prompt 3
En este punto quise poner a prueba la IA para construir bloques enteros. Ya que tenemos claro que no todo el contenido va en el `<main>` y la importancia del HTML semántico, le pedí ayuda a la IA de Google con una imagen de referencia para el punto 6 de la prueba. El resultado fue sorprendentemente bueno; no tuve que modificarle muchas cosas, pero con esta prueba técnica me hago consciente de lo responsables que debemos ser con la manera en que damos instrucciones al utilizar agentes o IA de búsqueda.

---

### Prompt 4
Otro uso amplio que hice de la IA fue para las indentaciones y sangrías. Le pedí a un agente de inteligencia artificial:

> *"Por favor, deja todo el contenido exactamente igual; solamente debes modificar las indentaciones y sangrías para que todo el documento quede con una sangría uniforme de 2 espacios."*


### Prompt 5
Al inicio tuve inconveneintes con las ramas remotas de otras personas, con ayuda de IA le dije que me generara unos comandos para resetear los repositorios/logins vinculados a esta terminal, a demás de hacer un uso mas agil de las ramas de github.