# Taremi

**Tu guía para navegar el sistema de salud.** Prototipo de una app asistente con IA para personas que cuidan la salud de su familia en Colombia.

Proyecto de diseño UX/UI hecho por **Lida Alfonso** en el bootcamp de BIT (Bogotá Institute of Technology), 2026.

**Probar el prototipo:** https://taremi.vercel.app/

**Conocer el proyecto:** https://conocetaremi.vercel.app/

## Qué es

Quien cuida a alguien con una condición crónica termina convertida en administradora: fechas, órdenes, autorizaciones ante la EPS. Si se le pasa un día, puede perder meses de espera. Taremi se anticipa: te recibe con lo que tienes pendiente, te recuerda qué llevar a la cita, guarda lo que quieres preguntarle al médico y te dice qué sigue en cada trámite.

## Cómo probarlo

Está pensado para verse en el celular. En el computador se ve dentro de un marco de celular.

- **Iniciar sesión:** entras como Sonia, con su familia ya cargada: su mamá, Marta, y sus hijos, Mateo y Sofía. Escribe cualquier código de 6 números.
- **Crear cuenta:** recorres la bienvenida completa, desde la cuenta hasta que Taremi lee tus documentos y arma tu familia.
- Toca una fila de Inicio y llévala hasta el final. El camino más completo es la cirugía de Marta.
- La historia pasa el viernes 4 de diciembre de 2026, sin importar la fecha real.
- Para empezar de nuevo: **Tu cuenta › Reiniciar el prototipo**.

## Qué hace el prototipo

- Cuatro pestañas: **Inicio** (lo pendiente), **Calendario**, **Bóveda** (los documentos, por persona y por consulta) y **Tu cuenta** (familia, notificaciones y apariencia).
- Cuatro tipos de trámite: citas, exámenes con resultado, medicamentos por entregas y autorizaciones. Cada trámite es una conversación.
- Un chat con Taremi que se abre desde el botón (?) de arriba.
- Escanear o subir un documento y que Taremi diga qué entendió y de quién es.
- Guardar preguntas para la consulta y verlas el día de la cita.
- Un botón "Tengo un problema" en cada estado del trámite, con caminos para cuando la EPS se demora o dice que no.
- Un chat que dice cuándo no sabe: "Eso no lo sé, no tengo ese dato".
- Modo oscuro, alto contraste y tres tamaños de letra.

## Qué es real y qué está simulado

Es un prototipo para probar la experiencia, no una app en producción.

- **Simulado:** el paso del tiempo, el código de acceso, la lectura de los documentos y los avisos. Por eso no uses datos reales.
- **No hay servidor:** todo corre en el navegador. Lo único que sale de él es el conteo de visitas de Vercel Web Analytics, sin cookies ni datos personales.
- **Aún no hay pruebas de usabilidad formales** con personas que cuidan.

## Cómo lo hice

Yo investigué, definí qué debía resolver el diseño y tomé las decisiones. Construí el prototipo con Claude Code, bajo mi dirección: yo explico qué se necesita, la herramienta lo programa y yo lo pruebo y lo corrijo.

- Investigación: 3 entrevistas a cuidadoras, mapas de empatía, journey map y auditoría de las apps de las EPS.
- Arquitectura de información, user flows y sistema de diseño.
- Accesibilidad WCAG 2.2 AA, con contrastes medidos.
- Auditorías de usabilidad con los cinco planos de Garrett y las Leyes de UX, y auditoría de microcopy.

## Tecnología

HTML, CSS y JavaScript, sin dependencias. Para verlo en local, abre `index.html` en el navegador.

## Contacto

Lida Alfonso · [LinkedIn](https://www.linkedin.com/in/lida-alfonso-ux-designer)
