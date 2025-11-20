# 🔍 Análisis de Contratos

## Tipos de Análisis

### Análisis Estático
- Detección de patrones de vulnerabilidad
- Análisis de flujo de control
- Verificación de estándares

### Análisis de Gas
- Optimización de costes
- Detección de bucles costosos
- Recomendaciones de optimización

## Comandos de Análisis

```bash
# Análisis completo
scsecurity analyze --full contrato.sol

# Solo verificación de seguridad
scsecurity analyze --security-only contrato.sol

# Análisis de rendimiento
scsecurity analyze --performance contrato.sol