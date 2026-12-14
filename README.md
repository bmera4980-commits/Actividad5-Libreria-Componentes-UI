# Sistema UI — Gestión de Refugio y Bienestar Animal

Sistema de diseño modular desarrollado con **HTML5 semántico** y **CSS3 puro**, utilizando variables en `:root`, `box-sizing: border-box`, componentes reutilizables y diseño adaptable (*responsive*).

## Archivos del proyecto

- `index.html`: Demostración visual de los componentes con casos de ejemplo del refugio.
- `style.css`: Variables del Design System (`:root`), estilos base y clases de componentes.
- `README.md`: Guía de uso de los componentes y flujo de trabajo con Git/GitHub.

## Configuración del Design System (`:root`)

En `style.css` se definen las variables globales para mantener coherencia visual:

- **Colores corporativos:** `--color-primary` (primario) y `--color-secondary` (secundario).
- **Colores semánticos:** `--color-success` (éxito), `--color-warning` (advertencia) y `--color-error` (error/emergencia).
- **Tipografía y base:** `--font-sans`, `--font-size-base`, `--line-height-base` y regla global `*, *::before, *::after { box-sizing: border-box; }`.

## Guía de uso de componentes

### 1. Botones
Utiliza la clase base `.btn` junto con una variante y sus estados `:hover` y `:focus`:

```html
<button type="button" class="btn btn-primary">Nuevo ingreso</button>
<button type="button" class="btn btn-secondary">Consultar historial</button>
<button type="button" class="btn btn-danger">Alerta médica</button>