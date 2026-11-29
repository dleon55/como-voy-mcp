# ¿Cómo voy? · conector MCP

Conector público, de sólo lectura, de [«¿Cómo voy?»](https://plataforma.lionsystems.com.mx), la plataforma de Lion Systems para preparar exámenes de admisión y de egreso en México.

Permite que un asistente de IA compatible con el Model Context Protocol pida:

| Herramienta | Qué devuelve |
|---|---|
| `listar_examenes` | Los exámenes con curso (EXANI-II, UNAM, IPN, UAM, ingreso al bachillerato, EGEL Plus, Acuerdo 286, admisión docente), con su clave y su simulador gratis sin registro. |
| `preguntas_de_practica` | De 1 a 5 preguntas de opción múltiple de un examen, con la respuesta correcta y su explicación. |
| `simulacro_nacional_gratis` | Fecha, exámenes y enlace de inscripción del Simulacro Nacional Gratis, cuando hay uno abierto. |

## Cómo conectarlo

Dirección del servidor (HTTP, sin cuenta ni clave):

```
https://plataforma.lionsystems.com.mx/mcp
```

Agrégala como servidor MCP remoto («streamable HTTP») en el asistente que uses.

## Qué entrega y qué no

- Sólo lo que ya es público en el sitio: la muestra abierta de preguntas de cada curso. No pide cuenta y no maneja datos de personas.
- Las preguntas son originales de Lion Systems, escritas para practicar; no provienen de ningún examen.
- Material de estudio independiente, sin afiliación con la UNAM, el IPN, la UAM, el Ceneval, la SEP ni las instituciones que aplican los exámenes. No asegura un lugar ni un resultado.

## English

Public, read-only MCP server with practice questions (in Spanish) and explanations for Mexican admission and exit exams. Remote endpoint: `https://plataforma.lionsystems.com.mx/mcp` (streamable HTTP, no authentication). Independent study material, not affiliated with any examining institution.

Este repositorio sólo contiene la ficha (`server.json`) con la que el conector se anota en el [registro oficial de MCP](https://registry.modelcontextprotocol.io). Contacto: soporte@lionsystems.com.mx
