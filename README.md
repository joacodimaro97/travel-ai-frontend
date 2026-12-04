# Travel AI Frontend

Aplicación web para interactuar con un asistente de inteligencia artificial especializado en consultas sobre coberturas y condiciones de planes de asistencia al viajero.

El frontend permite a los usuarios realizar consultas en lenguaje natural, visualizar respuestas fundamentadas y comparar información de distintos planes.

## Objetivo

Desarrollar una interfaz intuitiva y clara que permita consultar información sobre planes de asistencia al viajero sin necesidad de conocer previamente las coberturas o condiciones contractuales.

## Alcance del MVP

- Interfaz de chat para realizar consultas en lenguaje natural.
- Visualización de respuestas del asistente.
- Presentación de coberturas y montos.
- Comparación de dos o más planes.
- Visualización de fuentes y referencias documentales.
- Historial de conversación durante la sesión.
- Manejo de estados de carga y errores.
- Solicitud de aclaraciones cuando una consulta sea ambigua.

## Stack tecnológico

- **React:** biblioteca para construir interfaces.
- **Next.js:** framework de aplicación web.
- **TypeScript:** tipado estático.
- **Tailwind CSS:** estilos y diseño de componentes.
- **Backend API:** comunicación con `travel-ai-backend`.

## Experiencia de usuario

La interfaz estará orientada a una experiencia conversacional.

El usuario podrá realizar preguntas como:

- ¿Qué cobertura médica tiene el plan Europa de Cardinal Assistance?
- ¿Cuánto cubre por rotura de equipaje?
- ¿Qué diferencias de cobertura existen entre estos dos planes?
- ¿El plan incluye asistencia por enfermedades preexistentes?

Las respuestas deberán priorizar la claridad, la información relevante y la trazabilidad de las fuentes.

## Principios de diseño

1. Interfaz limpia, moderna y minimalista.
2. Diseño responsive para escritorio, tablet y dispositivos móviles.
3. Jerarquía visual clara para coberturas, importes y condiciones.
4. Respuestas fáciles de leer y comprender.
5. Fuentes documentales visibles cuando estén disponibles.
6. Estados de carga y error claros.
7. No presentar recomendaciones comerciales ni sugerir qué plan contratar.

## Integración

El frontend consumirá los endpoints REST expuestos por `travel-ai-backend`.

La lógica de negocio, las consultas a la base de datos y la interacción con los modelos de IA estarán centralizadas en el backend.

## Estado del proyecto

**Etapa:** Desarrollo inicial del MVP.

La estructura de componentes, páginas y servicios se definirá durante la implementación.
