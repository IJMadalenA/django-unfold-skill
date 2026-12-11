# Skill: Django Unfold (para Claude / OpenCode)

> Un skill diseñado para Claude y agentes compatibles que proporciona conocimiento profundo y actualizado sobre [django-unfold](https://github.com/unfoldadmin/django-unfold), el tema moderno de administración para Django basado en Tailwind CSS.

---

## ¿Qué es este proyecto?

Este repositorio contiene un **skill de agente IA** que permite a Claude (y agentes compatibles con MCP) generar código, depurar problemas y configurar paneles de administración de Django utilizando `django-unfold` de forma precisa y alineada con la documentación oficial.

Cubre la versión **0.112.0** de django-unfold (requiere Django >=5.2 y Python >=3.13).

---

## Versión base de django-unfold (punto de partida)

| | |
|---|---|
| **django-unfold** | **0.112.0** (tag de release, 2026-12-07) |
| Django requerido | >=5.2 |
| Python requerido | >=3.13 |
| Baseline anterior | 0.91.0 real (declarada 0.90.x); actualizada a 0.112.0 en diciembre de 2026 |

- **Fuente de verdad:** código fuente del tag 0.112.0 + documentación oficial (unfoldadmin.com/docs) + `CHANGELOG.md` upstream. Todo lo afirmado en las referencias se verificó contra esa fuente.
- La skill sigue el **tag de release**, no el `main` HEAD de upstream: las features posteriores a un tag no se documentan hasta el próximo bump de baseline.
- Tabla completa de requisitos mínimos por versión de Unfold: `references/installation.md` §8.

### Cómo actualizar la baseline en el futuro

1. Leer el `CHANGELOG.md` upstream desde la baseline actual hasta la nueva versión (nuevas features, renames, deprecations, cambios de floors).
2. Subir la baseline: esta tabla, la línea de versión de `SKILL.md`, y la tabla de floors de `installation.md` §8.
3. Verificar imports, firmas, settings y atributos contra el código fuente del nuevo tag — no fiarse de memoria ni de la doc sola.
4. Buscar términos obsoletos en la skill (nombres renombrados/eliminados según el changelog) y corregirlos.
5. Validar antes de publicar: auditoría de imports contra el tag, escaneo de sintaxis de bloques de código, y test de retrieval con agente fresco.

---

## ¿Qué es django-unfold?

[Django Unfold](https://unfoldadmin.com/docs/) es un **tema moderno de administración para Django** construido sobre Tailwind CSS. Es una mejora directa (*drop-in*) de `django.contrib.admin` — totalmente compatible con todos los patrones nativos de Django admin, pero con:

- Componentes UI ricos (tarjetas, gráficos, tablas, trackers)
- Navegación por pestañas en formularios y listados
- Acciones con diálogos de confirmación modales
- Filtros avanzados (texto, fecha, desplegable, numérico, autocompletado)
- Inlines ordenables con drag-and-drop
- Widgets WYSIWYG y ArrayWidget
- Campos condicionales con Alpine.js
- Dashboards personalizables
- Paleta de colores OKLCH
- Integraciones con paquetes de terceros

---

## Estructura del skill

El skill utiliza una arquitectura de **divulgación progresiva** en tres niveles:

### Nivel 1: Metadata (siempre en contexto)
- `SKILL.md` — nombre, descripción y compatibilidad

### Nivel 2: Cuerpo del skill (cuando se activa)
- `SKILL.md` — reglas críticas, referencias rápidas, errores comunes, red flags

### Nivel 3: Recursos empaquetados (bajo demanda)
📁 `references/` — 16 archivos de referencia especializados:

| Archivo | Contenido |
|---------|-----------|
| `installation.md` | Instalación, INSTALLED_APPS, re-registro de User/Group, collectstatic |
| `configuration.md` | Diccionario UNFOLD completo, callbacks, branding |
| `theming.md` | Paleta OKLCH, sidebar, iconos, login page, Tailwind |
| `actions.md` | actions_list, row, detail, submit_line, **dialog actions**, permisos |
| `filters.md` | Filtros: texto, fecha, desplegable, numérico, autocompletado, checkbox/radio |
| `tabs.md` | Changelist tabs, changeform tabs, fieldset tabs, inline tabs, dynamic tabs |
| `inlines.md` | StackedInline, TabularInline, sortable, paginated, nested, nonrelated |
| `decorators.md` | `@display` (header, label, dropdown) y `@action` (variant, permisos) |
| `dashboard-components.md` | Componentes de template: card, chart, table, tracker, progress, etc. |
| `component-class.md` | Clases Python con `BaseComponent` y `register_component` |
| `forms-fields.md` | Campos condicionales, secciones expandibles, datasets, crispy forms |
| `fields.md` | Autocomplete fields (`BaseAutocompleteView`), JsonField con syntax highlighting y `JSONSchemaField` |
| `widgets.md` | WysiwygWidget (Trix), ArrayWidget y color picker avanzado |
| `styles-scripts.md` | Carga CSS/JS, personalización con Tailwind 4 vs 3 |
| `advanced.md` | Páginas custom, custom sites, sortable changelist, command palette, multi-language, paginator |
| `integrations.md` | django-import-export, celery, guardian, simple-history, constance, modeltranslation, hijack, waffle, reversion, etc. |

---

## Cómo usar este skill

### En Claude Code / OpenCode
1. Coloca este repositorio en el directorio de skills de tu agente (ej. `.agents/skills/`)
2. El skill se activa automáticamente cuando Claude detecta referencias a django-unfold, admin customization, o cualquiera de los triggers definidos en la descripción

### En Claude.ai
- Empaqueta el skill con el script `package_skill.py` (si está disponible)
- Instálalo en tu entorno de Claude.ai

---

## Qué cubre el skill

- **✅ Instalación y configuración inicial** — desde `INSTALLED_APPS` hasta `collectstatic`
- **✅ Herencia correcta** — `unfold.admin.ModelAdmin`, `StackedInline`, `TabularInline`
- **✅ Personalización visual** — colores OKLCH, sidebar, login page, favicons, logos
- **✅ Dashboards** — templates, componentes, gráficos con Chart.js, tablas, KPIs
- **✅ Decoradores** — `@display` con badges coloreados, encabezados de dos líneas; `@action` con variantes y permisos
- **✅ Acciones con diálogos** — modales de confirmación y formularios custom intermedios
- **✅ Filtros avanzados** — todos los tipos de filtro de `unfold.contrib.filters`
- **✅ Tabs** — en changelist, changeform, fieldsets e inlines
- **✅ Inlines** — ordenables, paginados, anidados, nonrelated
- **✅ Widgets** — WysiwygWidget (Trix), ArrayWidget con choices
- **✅ Campos** — autocomplete fields, JsonField con syntax highlighting, `JSONSchemaField` con validación de esquema
- **✅ Formularios** — campos condicionales (Alpine.js), secciones expandibles, datasets, crispy forms
- **✅ Páginas custom** — vistas con `UnfoldModelAdminViewMixin`, navegación en sidebar
- **✅ Styling** — CSS/JS custom, integración con Tailwind 4
- **✅ Integraciones** — paquetes de terceros con configuración Unfold (import-export, hijack, waffle, reversion, guardian, constance, simple-history, celery-beat…)
- **✅ Errores comunes** — red flags y errores detectados en testing de baseline

---

## Desarrollo del skill

Este skill fue creado y refinado siguiendo el proceso del **Skill Creator**:

1. Investigación de la documentación oficial (unfoldadmin.com/docs y GitHub docs)
2. Identificación de gaps respecto a la documentación original
3. Creación de archivos de referencia especializados
4. Validación de cross-references entre archivos
5. Validación contra el código fuente del tag: auditoría de imports/firmas/settings, detección de API obsoleta o renombrada, y test de retrieval con agente fresco (ver "Cómo actualizar la baseline")

### Dependencias
- Python 3.10+
- Para empaquetar: `python -m scripts.package_skill <path>` (del skill-creator)

---

## Licencia

MIT License — véase `LICENSE.txt`

---

## Créditos

- [django-unfold](https://github.com/unfoldadmin/django-unfold) creado por unfoldadmin.com
- Este skill es una contribución comunitaria independiente, mantenida para el ecosistema de agentes IA
