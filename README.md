# Experto en INTERPOL

Guía independiente en español para consultar notificaciones y difusiones, entender el tratamiento de datos y preparar borradores de solicitudes ante la Comisión de Control de los Ficheros (CCF). Sin afiliación con INTERPOL.

[Descargar el complemento en ZIP](https://github.com/xPerk/experto-interpol/releases/latest/download/INTERPOL-2.1.1-Compartible.zip) · [Consultar el índice de decisiones](plugins/experto-interpol/skills/experto-interpol/references/decisiones.md) · [Ver las fuentes](plugins/experto-interpol/skills/experto-interpol/references/catalogo.md)

## Instalación

**ChatGPT con importación desde GitHub.** Si tu espacio tiene habilitada esta función, el administrador puede importar el catálogo desde `xPerk/experto-interpol`, rama `main`, dejando vacío el campo de ruta. Una vez disponible en el directorio, instala «Experto en INTERPOL». Consulta la [guía de importación de OpenAI](https://learn.chatgpt.com/docs/enterprise/plugin-management) para comprobar permisos y disponibilidad.

**Codex CLI.** Ejecuta estos comandos y abre una conversación nueva.

```sh
codex plugin marketplace add xPerk/experto-interpol
codex plugin add experto-interpol@interpol-xperk
```

El ZIP de la publicación contiene el complemento con `plugin.json` en la raíz. El ZIP que ofrece el botón Code de GitHub contiene el repositorio y su catálogo. La descarga por sí sola no instala el complemento.

## Primera consulta

> Usa $experto-interpol y solo las fichas locales. Compara los casos 2026-05 y 2026-06 de la CCF. ¿Qué diferencia hay entre eliminar los datos y actualizar una notificación tras denegar una extradición?

## Cobertura y privacidad

Edición 2.1.1 · 18 de diciembre de 2026. Incluye 20 bloques temáticos, un índice de 72 extractos públicos de la CCF, modelos de escritos, glosario y referencias sobre extradición. Las fichas se consultan localmente sin búsquedas web. El uso de un modelo en la nube puede requerir conexión.

La edición pública contiene síntesis e índices. Los PDF originales y sus transcripciones quedan fuera del paquete. La cobertura nacional es parcial. Falta el apéndice 1 de GA-2026-94-REP-01. No utilices las ediciones anteriores como texto consolidado de los artículos reformados.

El complemento no accede a registros policiales, no verifica alertas activas ni presenta solicitudes. Utiliza datos ficticios o anonimizados. No publiques datos personales, documentos judiciales ni credenciales en incidencias de GitHub. Para un asunto concreto, solicita asesoramiento profesional.
