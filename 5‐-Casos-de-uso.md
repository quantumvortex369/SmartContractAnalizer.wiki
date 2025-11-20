# 🏗️ Casos de Uso Comunes

## 1. Auditoría de Seguridad
```bash
# Escaneo completo de seguridad
scsecurity audit --security ./contratos/


## Integración continua

name: Security Scan
on: [push, pull_request]
jobs:
  security-scan:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v2
    - name: Run SCSecurity
      run: |
        npm install -g scsecurity
        scsecurity analyze --format github ./contracts/ >> $GITHUB_STEP_SUMMARY

## Analisis de dependencias
# Analizar dependencias del proyecto
scsecurity deps audit

# Actualizar dependencias inseguras
scsecurity deps update --insecure


## Generación de informes
# Generar informe HTML
scsecurity report --format html -o report.html

# Generar informe para equipo
scsecurity report --team --format markdown -o TEAM_REPORT.md


## Analisis de proyectos grandes
# Analizar múltiples contratos en paralelo
scsecurity analyze --parallel 4 ./src/contracts/**/*.sol

# Excluir directorios específicos
scsecurity analyze --exclude "test/,mock/" ./src/