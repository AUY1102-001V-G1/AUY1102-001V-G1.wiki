# AUY1102-001V-G1: Informe de Evaluación - Pruebas y Calidad de Software

Este documento presenta las evidencias del trabajo realizado siguiendo los requisitos de la evaluación, incluyendo clonación del repositorio, implementación de metodologías de prueba (TDD y BDD), análisis de cobertura, y uso de herramientas de seguridad.

---

## 📋 Requisitos de la Evaluación

1. **Usando comandos de Git**, copiar el código del repositorio [https://github.com/Fundacion-Instituto-Profesional-Duoc-UC/AUY1102-Pipeline](https://github.com/Fundacion-Instituto-Profesional-Duoc-UC/AUY1102-Pipeline) y cargarlo en el repositorio asignado a su grupo. Toda modificación de código debe usar herramientas Git.

2. **Realizar test de software y cobertura de calidad** en el código (basándose en guía 2.1.4).

3. **Utilizar 2 de las 3 metodologías de pruebas**: TDD (Desarrollo Guiado por Pruebas), BDD (Desarrollo Guiado por Comportamiento) y ATDD (Desarrollo Guiado por Pruebas de Aceptación).

4. **Realizar análisis de vulnerabilidades** utilizando:
   - Dependabot alerts y Dependabot security updates
   - CodeQL Analysis
   - Sonarqube Cloud o Snyk

5. **Realizar remediaciones** alertadas por las herramientas y analizar el código nuevamente.

---

## 🔧 1. Clonación y Configuración del Repositorio

### Paso realizado:
Se clonó el repositorio base desde la organización Duoc UC y se configuró el repositorio del grupo para trabajar con Git.

### Comandos ejecutados:
```bash
git clone https://github.com/Fundacion-Instituto-Profesional-Duoc-UC/AUY1102-Pipeline.git
cd AUY1102-Pipeline
git remote add origin https://github.com/AUY1102-001V-G1/AUY1102-001V-G1.git
git push origin main
```

### Evidencia:
![Clonación y configuración del repositorio](img/Captura-de-pantalla-2025-11-08-a-la-s-21.50.04.jpg)
*Figura 1: Comandos de clonación y configuración inicial del repositorio.*

---

## 📦 2. Instalación de Dependencias y Auditoría Inicial

### Paso realizado:
Se instalaron todas las dependencias del proyecto usando `npm install` y se realizó una auditoría inicial para detectar vulnerabilidades.

### Comandos ejecutados:
```bash
npm install
npm audit
```

### Resultado:
- Se instalaron 1827 paquetes
- Se detectaron **24 vulnerabilidades** iniciales (7 low, 13 moderate, 4 high)
- Advertencias de paquetes deprecados:
  - `chokidar@2.0.3`: No recibe actualizaciones de seguridad desde 2019
  - `fsevents@1.2.13`: Contiene binarios inseguros
  - `babel-eslint@10.1.0`: Reemplazado por `@babel/eslint-parser`

### Evidencias:
![Instalación de dependencias](img/Captura-de-pantalla-2025-11-08-a-la-s-22.05.20.jpg)
*Figura 2: Instalación exitosa de dependencias del proyecto.*

![Auditoría npm inicial](img/Captura-de-pantalla-2025-11-08-a-la-s-22.07.32.jpg)
*Figura 3: Auditoría inicial mostrando 24 vulnerabilidades detectadas.*

---

## 🧪 3. Implementación de Metodologías de Pruebas: TDD y BDD

### Metodologías aplicadas:

#### **TDD (Test-Driven Development)**
Se escribieron pruebas unitarias para validar la funcionalidad de las clases y métodos antes y después de su implementación. Los tests cubren:
- `NumberValueObject`: `isBiggerThan`, `isSmallerThan`, `equalsTo`, `isDifferentThan`
- `StringValueObject`: `hasLessCharacterThan`, `hasMoreCharacterThan`, `equalsTo`, `differentTo`, `isEmpty`, `toString`
- `EnumValueObject`: `checkValueIsValid`

#### **BDD (Behavior-Driven Development)**
Los tests están estructurados usando el patrón describe/it de Jest, describiendo comportamientos esperados en escenarios reales.

### Comandos ejecutados:
```bash
npm run test:unit
npm run test:coverage
```

### Resultados:
- **11 test suites** pasaron exitosamente
- **22 tests** pasaron sin errores
- Tiempo de ejecución: ~7-8 segundos

### Evidencias:
![Ejecución de pruebas unitarias](img/Captura-de-pantalla-2025-11-08-a-la-s-21.41.21.jpg)
*Figura 4: Ejecución exitosa de pruebas unitarias con Jest.*

![Resultado de tests](img/Captura-de-pantalla-2025-11-08-a-la-s-21.41.36.jpg)
*Figura 5: Resumen de tests ejecutados - 22 tests pasados.*

---

## 📊 4. Análisis de Cobertura de Código

### Paso realizado:
Se generó un reporte de cobertura usando Jest para identificar qué porcentaje del código está protegido por pruebas automatizadas.

### Comando ejecutado:
```bash
npm run test:coverage
```

### Resultados de cobertura:

| Archivo | % Statements | % Branch | % Functions | % Lines |
|---------|--------------|----------|-------------|---------|
| **All files** | 39.18% | 33.33% | 53.12% | 39.18% |
| src/index.ts | 62.5% | 100% | 25% | 62.5% |
| src/quality/* | 0% | 100% | 0% | 0% |
| src/value-object/* | 100% | 100% | 100% | 100% |
| src/value-object/primitives/* | 60.52% | 33.33% | 69.56% | 60.52% |

**Archivos con baja cobertura (pendientes de mejorar):**
- `src/quality/errores-object.ts`: 0%
- `src/quality/insecure-1-object.ts`: 0%
- `src/quality/insecure-2-object.ts`: 0%
- `src/value-object/primitives/date-value-object.ts`: 6.66%

### Evidencias:
![Reporte de cobertura](img/Captura-de-pantalla-2025-11-08-a-la-s-22.50.28.jpg)
*Figura 6: Reporte de cobertura de código generado por Jest.*

---

## 🔍 5. Análisis de Estilo y Linting

### Paso realizado:
Se configuró e instaló ESLint para análisis estático y asegurar buenas prácticas de código.

### Comandos ejecutados:
```bash
npm install eslint --save-dev
npx eslint --init
npx eslint src --ext .ts,.js
npx eslint src --ext .ts --fix
```

### Resultados:
- Se detectaron **30 problemas** (28 errores, 2 warnings)
- **9 errores** fueron corregibles automáticamente con `--fix`

**Principales problemas encontrados:**
- Variables no utilizadas (`githubToken`)
- Uso de `console.log` y `console.error`
- Comillas dobles en lugar de simples (Prettier)
- Archivos de test no incluidos en `tsconfig.json`
- Métodos que no usan `this`

### Evidencias:
![Errores detectados por ESLint](img/Captura-de-pantalla-2025-11-08-a-la-s-22.19.55.jpg)
*Figura 7: Análisis de ESLint mostrando 30 problemas detectados.*

![Corrección automática con ESLint](img/Captura-de-pantalla-2025-11-08-a-la-s-22.30.18.jpg)
*Figura 8: Corrección automática de errores usando --fix.*

---

## 🛡️ 6. Análisis de Vulnerabilidades

### 6.1 Dependabot Alerts

Dependabot detectó automáticamente vulnerabilidades en las dependencias del proyecto.

**Alertas detectadas:**
- **3 alertas abiertas** en total
- **18 alertas cerradas** (remediadas)
- Vulnerabilidades encontradas en: `shelljs`, `ajv`, y otras dependencias

### Evidencias:
![Dependabot - Alertas de seguridad](img/Captura-de-pantalla-2025-11-08-a-la-s-22.58.27.jpg)
*Figura 9: Panel de Dependabot mostrando 3 alertas abiertas.*

![Detalle de alertas Dependabot](img/Captura-de-pantalla-2025-11-08-a-la-s-22.58.06.jpg)
*Figura 10: Detalle de vulnerabilidades específicas detectadas por Dependabot.*

---

### 6.2 CodeQL Analysis

Se configuró y ejecutó CodeQL para análisis estático de seguridad del código fuente.

**Alertas detectadas por CodeQL:**
- **5 alertas abiertas**, **0 cerradas**
- Severidad: 1 Critical, 2 High, 2 Medium

**Alertas específicas:**
1. **Code injection (Critical)** - en `src/quality/insecure-1-object.ts:21`
2. **Clear-text logging of sensitive information (High)** - en `src/quality/insecure-2-object.ts:32`
3. **DOM text reinterpreted as HTML (Medium)** - en `coverage/lcov-report/sorter.js:102`
4. **Workflow does not contain permissions (Medium)** - en `.github/workflows/pull_request.yml:27`
5. **Workflow does not contain permissions (Medium)** - en `.github/workflows/pull_request.yml:10`

### Evidencias:
![CodeQL - Alertas de seguridad](img/Captura-de-pantalla-2025-11-08-a-la-s-22.58.13.jpg)
*Figura 11: Panel de CodeQL mostrando 5 alertas de seguridad.*

![Detalle de Code Injection](img/Captura-de-pantalla-2025-11-08-a-la-s-22.37.59.jpg)
*Figura 12: Detalle de alerta crítica de Code Injection detectada por CodeQL.*

---

### 6.3 SonarQube Cloud

Se integró SonarQube Cloud para análisis avanzado de calidad y seguridad del código.

**Resultado del Quality Gate:**
- ❌ **Quality Gate: FAILED**
- **Condiciones fallidas:**
  - Duplicación en código nuevo: 8.2% (requerido ≤ 3%)
  - Reliability Rating en código nuevo: C (requerido ≥ A)

### Evidencia:
![SonarQube Cloud - Quality Gate](img/Captura-de-pantalla-2025-11-08-a-la-s-22.37.30.jpg)
*Figura 13: Resultado de SonarQube Cloud mostrando Quality Gate fallido por duplicación de código.*

---

## 🔄 7. Remediación de Vulnerabilidades

### Paso realizado:
Se ejecutó `npm audit fix` para remediar vulnerabilidades automáticamente y `npm audit fix --force` para cambios que requieren actualizaciones mayores.

### Comandos ejecutados:
```bash
npm audit fix
npm audit fix --force
```

### Resultados:
- **Primera remediación (`npm audit fix`):**
  - Agregados: 28 paquetes
  - Removidos: 15 paquetes
  - Cambiados: 40 paquetes
  - Vulnerabilidades restantes: **24** (7 low, 13 moderate, 4 high)

- **Segunda remediación (`npm audit fix --force`):**
  - Agregados: 110 paquetes
  - Removidos: 173 paquetes
  - Cambiados: 44 paquetes
  - Vulnerabilidades restantes: **24** (7 low, 13 moderate, 4 high)

**Nota:** Algunas vulnerabilidades no pudieron remediarse automáticamente porque requieren cambios breaking en las dependencias.

### Evidencias:
![Remediación con npm audit fix](img/Captura-de-pantalla-2025-11-08-a-la-s-22.33.54.jpg)
*Figura 14: Primera ejecución de npm audit fix.*

![Remediación con --force](img/Captura-de-pantalla-2025-11-08-a-la-s-22.34.04.jpg)
*Figura 15: Segunda remediación usando --force.*

![Estado final de vulnerabilidades](img/Captura-de-pantalla-2025-11-08-a-la-s-22.34.14.jpg)
*Figura 16: Estado de vulnerabilidades después de remediación.*

---

## 📝 8. Registro de Cambios con Git

### Paso realizado:
Todos los cambios realizados (configuraciones, tests, remediaciones) fueron registrados mediante commits y pusheados al repositorio.

### Comandos ejecutados:
```bash
git add .
git commit -m "Files: actualización de archivos por pruebas locales"
git push origin main
```

### Resultado:
- **Commit exitoso:** b69e2c5
- **52 archivos modificados**
- **Nuevas alertas detectadas por GitHub:** 4 vulnerabilidades en el branch main

### Evidencias:
![Commit y push de cambios](img/Captura-de-pantalla-2025-11-08-a-la-s-22.52.14.jpg)
*Figura 17: Commit y push exitoso de cambios al repositorio.*

![Alertas de GitHub tras push](img/Captura-de-pantalla-2025-11-08-a-la-s-22.52.25.jpg)
*Figura 18: GitHub detectó automáticamente 4 vulnerabilidades tras el push.*

---

## 🤖 9. GitHub Actions y CI/CD

### Paso realizado:
GitHub Actions ejecutó automáticamente workflows para Dependabot, CodeQL y SonarQube tras cada push.

### Workflows ejecutados:
- **Dependabot:** Generó pull requests automáticos para actualizar dependencias vulnerables
- **CodeQL:** Escaneó el código en busca de vulnerabilidades de seguridad
- **SonarQube Cloud:** Analizó calidad de código, duplicación y reliability

### Evidencias:
![GitHub Actions - Workflows](img/Captura-de-pantalla-2025-11-08-a-la-s-22.37.15.jpg)
*Figura 19: Historial de ejecuciones de GitHub Actions (Dependabot, CodeQL, SonarCloud).*

![Pull Requests de Dependabot](img/Captura-de-pantalla-2025-11-08-a-la-s-22.37.22.jpg)
*Figura 20: Pull requests automáticos generados por Dependabot para actualizar dependencias.*

---

## 📈 Resumen de Resultados

### ✅ Logros alcanzados:
- Repositorio clonado y versionado correctamente con Git
- **22 tests unitarios** implementados y ejecutados exitosamente
- **Cobertura de código**: 39.18% general (100% en value-objects principales)
- Metodologías **TDD y BDD** aplicadas correctamente
- **ESLint** configurado y 9 errores corregidos automáticamente
- **Dependabot** habilitado y ejecutando automáticamente
- **CodeQL** configurado y detectando 5 alertas de seguridad
- **SonarQube Cloud** integrado y analizando calidad

### ⚠️ Pendientes y recomendaciones:
- Remediar las **5 alertas de CodeQL** (1 critical, 2 high, 2 medium)
- Mejorar cobertura de archivos en `src/quality/*` (actualmente 0%)
- Reducir duplicación de código para aprobar Quality Gate de SonarQube (8.2% → ≤3%)
- Actualizar manualmente dependencias con vulnerabilidades que no se pudieron remediar automáticamente
- Agregar permisos explícitos en workflows de GitHub Actions

---

## 🛠️ Herramientas Utilizadas

| Herramienta | Propósito | Estado |
|-------------|-----------|--------|
| **Jest** | Framework de testing | ✅ Configurado |
| **NYC** | Análisis de cobertura | ✅ Configurado |
| **ESLint** | Análisis estático y estilo | ✅ Configurado |
| **Prettier** | Formateo de código | ✅ Configurado |
| **Dependabot** | Detección de vulnerabilidades en dependencias | ✅ Activo |
| **CodeQL** | Análisis de seguridad en código | ✅ Activo |
| **SonarQube Cloud** | Análisis de calidad y seguridad | ✅ Integrado |

---

## 📚 Referencias

- [Documentación de Jest](https://jestjs.io/)
- [GitHub Dependabot](https://docs.github.com/en/code-security/dependabot)
- [GitHub CodeQL](https://codeql.github.com/)
- [SonarQube Cloud](https://sonarcloud.io/)
- [ESLint Documentation](https://eslint.org/)

---

## 👥 Autores

- **Grupo:** AUY1102-001V-G1
- **Asignatura:** AUY1102 - Duoc UC
- **Fecha:** Noviembre 2025

---

## 📄 Licencia

Este proyecto está bajo la Licencia MIT del repositorio original.
