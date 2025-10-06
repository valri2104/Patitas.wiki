# Definición
Para este proyecto aplicamos las reglas de estilo de manera automatizada utilizando [Laravle Pint](https://laravel.com/docs/12.x/pint).

## Uso
Para formatear el código:
1. Ingresa a la ruta del archivo que se desea formatear. Ejemplo:
```bash

```

```bash
./vendor/bin/pint
```

* Para ejecutar con `preset` estricto:
```bash
./vendor/bin/pint --preset=laravel
```

## Configración personalizada (`pint.json`)
El proyecto incluye un archivo `pint.json` en la raíz, con reglas estrictas que garantizan la consistencia en el estilo del código:
```json
{
  "preset": "laravel",
  "rules": {
    "no_unused_imports": true,
    "ordered_imports": {
      "sort_algorithm": "alpha"
    },
    "single_quote": true,
    "array_syntax": {
      "syntax": "short"
    },
    "concat_space": {
      "spacing": "one"
    },
    "no_whitespace_before_comma_in_array": true,
    "whitespace_after_comma_in_array": true,
    "trailing_comma_in_multiline": true,
    "not_operator_with_successor_space": true,
    "binary_operator_spaces": {
      "default": "align_single_space_minimal"
    },
    "blank_line_after_namespace": true,
    "blank_line_before_statement": {
      "statements": ["return", "throw", "if", "for", "foreach", "while"]
    },
    "phpdoc_align": true,
    "phpdoc_order": true
  }
}
```

## ¿Qué hace este archivo personalizado?
* Elimina imports no utilizados.
* Ordena los imports automáticamente.
* Usa siempre comillas simples `'`.
* Arrays con sintaxis corta `[]`.
* Comas finales obligatorias en arrays multilínea.
* Estándar en espacios, saltos de línea y operadores.
* Documentación (`phpdoc`) alineada y ordenada.


***
Con esta configuración, todo el código del proyecto cumple los estándares de **Laravel** y **PSR-12**, además de reglas adicionales para reforzar la legibilidad y consistencia.
