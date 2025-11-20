# ⚙️ Configuración Avanzada

## Archivo de Configuración
Crea un archivo `.scsecurityrc.json` en la raíz de tu proyecto:

```json
{
  "rules": {
    "security": {
      "reentrancy": "error",
      "integer-overflow": "warning",
      "access-control": "error"
    },
    "performance": {
      "gas-costs": "warning",
      "loop-optimization": "info"
    }
  }
}