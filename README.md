<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/jesuscorner/jesuscorner/main/assets/profile-header-dark.png?v=3">
  <img src="https://raw.githubusercontent.com/jesuscorner/jesuscorner/main/assets/profile-header-light.png?v=3" alt="Jesús Martínez Marín, cofundador de Dynaptia. IA en producción, no en una demo." width="1280">
</picture>

# Jesús Martínez Marín

**Cofundador de [Dynaptia](https://www.dynaptia.es/) · Ingeniero de software e IA aplicada**

Convierto problemas de operación en software y sistemas de IA que funcionan en producción. Mi trabajo abarca arquitectura, desarrollo backend, evaluación, despliegue y operación diaria.

En Dynaptia construyo agentes de IA, sistemas de generación aumentada por recuperación (RAG) y automatizaciones conectadas a los datos de la empresa, sus APIs y sus flujos de ERP.

## Qué construyo

- **Agentes de IA y sistemas de conocimiento**: asistentes que usan herramientas, flujos de recuperación, búsqueda semántica y memoria persistente, con evaluación y observabilidad.
- **Backend e integraciones**: APIs, flujos de datos, integraciones con Odoo y otros ERP, y automatización entre sistemas de negocio y canales de comunicación.
- **Infraestructura de producción**: servicios Linux, contenedores, pasarelas de API, monitorización y despliegues fiables.

Me importa que los sistemas sean útiles, mantenibles y comprensibles para quienes los operan.

## Herramientas con las que trabajo

**Backend y datos:** Python · FastAPI · PostgreSQL · pgvector · Qdrant<br>
**Integración y operación:** Odoo · APIs REST · Linux · Docker · Apache APISIX · Git

## Proyectos abiertos

- [Memory Hub](https://github.com/jesuscorner/memory-hub): capa de memoria para agentes de IA con Postgres, pgvector y Qdrant opcional, aislamiento entre clientes en la propia base de datos, búsqueda híbrida, servidor MCP y SDK en TypeScript. Incluye un [estudio técnico](https://github.com/jesuscorner/memory-hub/blob/main/docs/STUDY.md) reproducible que lo compara con mem0 en el benchmark LoCoMo. La construí para los agentes internos de Dynaptia, donde estuvo en producción.
- [odoo-mcp-readonly](https://github.com/jesuscorner/odoo-mcp-readonly): servidor MCP para que asistentes como Claude o ChatGPT consulten Odoo sin poder escribir, con lista de modelos y campos permitidos, límites y OAuth. Sale del MCP que usamos en producción en Dynaptia.

## Base en seguridad

También vengo de las comunicaciones seguras y el análisis de protocolos. Estos repositorios públicos reúnen trabajo sobre seguridad en dispositivos con recursos limitados y verificación formal:

- [uOSCORE-uEDHOC](https://github.com/jesuscorner/uOSCORE-uEDHOC): entornos y herramientas para trabajar con implementaciones de OSCORE y EDHOC.
- [edhoc-formal-verification](https://github.com/jesuscorner/edhoc-formal-verification): modelos de EDHOC y scripts de verificación basados en la investigación original que se cita en el repositorio.

## Contacto

¿Te interesa colaborar en IA aplicada, automatización o software en producción?

[Dynaptia](https://www.dynaptia.es/) · [LinkedIn](https://www.linkedin.com/in/jmartinezmarin/) · [X](https://x.com/_jsuscorner_)
