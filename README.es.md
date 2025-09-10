
# 🧠 Agentes de Modernización Legacy para migrar COBOL a Java desarrollados con Semantic Kernel Process Function

Este framework de migración fue desarrollado para demostrar las capacidades de agentes de IA para convertir código legacy como COBOL a Java. Cada agente tiene una "persona" que puede editarse según el resultado deseado. La migración utiliza Semantic Kernel Process Function, donde se analiza el código COBOL y sus dependencias. Esta información se usa para convertir a Java Quarkus.

## Reconocimientos de colaboración
Este proyecto es una colaboración entre el equipo Global Black Belt de Microsoft y [Bankdata](https://www.bankdata.dk/). Si quieres saber más sobre la colaboración y el contexto del proyecto, revisa [este](https://aka.ms/cobol-blog) y [este](https://www.bankdata.dk/about/news/microsoft-and-bankdata-launch-open-source-ai-framework-for-modernizing-legacy-systems) artículo.

## Llamado a la acción
Buscamos código COBOL real para mejorar este framework. Si quieres colaborar, abre un issue en este repositorio. - Gustav Kaleta & Julia Kordick

## Tabla de Contenidos
- [Inicio Rápido](#-inicio-rápido)
	- [Requisitos](#requisitos)
	- [Dev Container](#dev-container)
- [Cómo Funciona - Arquitectura y Flujo Completo](#cómo-funciona---arquitectura-y-flujo-completo)
- [Problemas conocidos](#problemas-conocidos)
- [Ideas de proyecto](#ideas-de-proyecto)
	- [Mejoras](#mejoras)
- [Descargo de responsabilidad](#descargo-de-responsabilidad)
- [Resumen](#resumen)

## 🚀 Inicio Rápido

### Requisitos
- .NET 8.0.x
- Semantic Kernel SDK
- Cuenta de Azure OpenAI con modelo GPT-4.1 desplegado
- GPT-4.1 soporta hasta 1M Token por minuto, debes editar en https://oai.azure.com/

> **INFO:** Lee todo el repositorio para entender el proyecto y cómo puedes usarlo en tu base de código.

### Dev Container
Este proyecto incluye configuración de dev container para Visual Studio Code, asegurando un entorno consistente para todos los colaboradores.

> **Nota sobre Java:** El proyecto usa Java 17 en el dev container porque es la última versión disponible en los repositorios estándar de Debian Bookworm. El dev container se basa en `mcr.microsoft.com/devcontainers/dotnet:8.0`.

#### Requisitos para usar el Dev Container
- Docker instalado
- Visual Studio Code con la extensión "Dev Containers"

#### Cómo empezar con el Dev Container
1. Clona este repositorio
2. Abre la carpeta del proyecto en Visual Studio Code
3. Cuando se te solicite, haz clic en "Reabrir en Contenedor" o ejecuta "Dev Containers: Reopen in Container" desde la paleta de comandos
4. Espera a que el contenedor se construya e inicialice (puede tardar unos minutos la primera vez)
5. El contenedor incluye todas las dependencias necesarias:
	 - .NET 8.0
	 - Java 17 con Maven
	 - Azure CLI
	 - Extensiones requeridas de VS Code

Después de construir el contenedor, el proyecto se restaurará y construirá automáticamente.

### 🔐 Configura credenciales de Azure OpenAI

El proyecto usa un sistema seguro de configuración en dos archivos:

1. **`Config/ai-config.env`** - Plantilla con valores por defecto (✅ seguro para commit)
2. **`Config/ai-config.local.env`** - Tus credenciales reales (❌ nunca hacer commit)

**Configura tus credenciales:**

```bash
# 1. Copia la plantilla para crear tu config local
cp Config/ai-config.local.env.example Config/ai-config.local.env

# 2. Edita tu config local con valores reales
nano Config/ai-config.local.env
```

**En `Config/ai-config.local.env`, actualiza estas líneas:**
```bash
AZURE_OPENAI_ENDPOINT="https://TU-RECURSO.openai.azure.com/"
AZURE_OPENAI_API_KEY="tu-api-key-de-32-caracteres"
AZURE_OPENAI_DEPLOYMENT_NAME="gpt-4.1"
```

**Cómo encontrar tus valores de Azure OpenAI:**
- **Endpoint**: Portal de Azure → Tu recurso OpenAI → "Resource Management" → "Keys and Endpoint" → Endpoint
- **API Key**: Portal de Azure → Tu recurso OpenAI → "Resource Management" → "Keys and Endpoint" → Key 1
- **Deployment Name**: Azure AI Foundry → Nombre de tu despliegue (debe ser "gpt-4.1")

**Ejemplo de `ai-config.local.env` con valores reales:**
```bash
AZURE_OPENAI_ENDPOINT="https://mi-empresa-openai.openai.azure.com/"
AZURE_OPENAI_API_KEY="1234567890abcdef1234567890abcdef"
AZURE_OPENAI_DEPLOYMENT_NAME="gpt-4.1"
AZURE_OPENAI_MODEL_ID="gpt-4.1"
```

**⚠️ IMPORTANTE**:
- El endpoint debe terminar en `/`
- La API key debe tener 32 caracteres
- El nombre de despliegue debe ser exactamente "gpt-4.1"

### Configuración y ejecución
```bash
# 1. Valida tu configuración
./doctor.sh doctor

# 2. Prueba la configuración
./doctor.sh test

# 3. Agrega tus archivos COBOL a cobol-source/ (o usa los ejemplos incluidos)
cp tus-archivos-cobol/* ./cobol-source/

# 4. Ejecuta la migración
./doctor.sh run
```

### ⚠️ Solución de problemas de configuración

Si ves errores de configuración:

```bash
# Verifica lo configurado
./doctor.sh doctor

# Ejecuta la configuración interactiva
./doctor.sh setup

# Problemas comunes:
# ❌ "test-api-key-for-validation" → Debes poner una API key real
# ❌ "test-resource.openai.azure.com" → Debes poner un endpoint real
# ❌ Modelo no encontrado → Verifica que el nombre de despliegue coincida con Azure
```

### Gestión todo-en-uno
El script `doctor.sh` consolida toda la funcionalidad:
- `./doctor.sh setup` - Configuración interactiva
- `./doctor.sh test` - Validación del sistema
- `./doctor.sh run` - Inicia la migración
- `./doctor.sh doctor` - Diagnóstico
- `./doctor.sh resume` - Reanuda migración interrumpida
- `./doctor.sh help` - Muestra todos los comandos

## Cómo Funciona - Arquitectura y Flujo Completo

El proceso de Semantic Kernel se usa para construir un sistema de migración COBOL a Java impulsado por IA, usando el framework de Microsoft Semantic Kernel para orquestar múltiples agentes especializados. Así funciona:

## 🔄 Flujo del Proceso de Migración (6 pasos principales)

(Ver diagrama y descripción en el README original)

## 🧠 Cómo Semantic Kernel orquesta los agentes de IA

(Ver diagrama y descripción en el README original)

## 🎯 Componentes principales explicados

### 1. **Program.cs - Punto de entrada**
- **Propósito**: Interfaz de línea de comandos y configuración
- **Funciones clave**:
	- Analiza argumentos de línea de comandos (`--cobol-source`, `--java-output`, `--config`)
	- Carga configuración desde JSON
	- Inicializa Semantic Kernel con Azure OpenAI u OpenAI
	- Configura HTTP client para archivos grandes
	- Crea y configura el proceso principal de migración

### 2. **MigrationProcess.cs - Orquestador**
- **Propósito**: Orquestador principal del flujo de trabajo
- **Responsabilidades clave**:
	- Inicialización de agentes
	- Descubrimiento de archivos COBOL (.cbl) y copybooks (.cpy)
	- Análisis de dependencias
	- Análisis de COBOL
	- Conversión a Java Quarkus
	- Generación de archivos
	- Creación de reportes

### 3. **Agentes de IA - Expertos especializados**

#### **CobolAnalyzerAgent**
- Experto en análisis de COBOL
- Prompt especializado para entender la estructura COBOL
- Salida: análisis estructurado (divisiones, variables, lógica, copybooks)

#### **JavaConverterAgent**
- Experto en conversión COBOL a Java Quarkus
- Prompt especializado para generación de código Java
- Salida: clases Java completas, tipos modernos, integración Quarkus, buenas prácticas

#### **DependencyMapperAgent**
- Experto en análisis y visualización de dependencias
- Analiza relaciones COBOL, uso de copybooks, genera diagramas Mermaid, calcula métricas

### 4. **Servicios auxiliares**

#### **FileHelper**
- Maneja operaciones de archivos
- Escaneo, lectura, escritura, creación de directorios, guardado de reportes

#### **EnhancedLogger**
- Logging avanzado con seguimiento de llamadas API
- Métricas de rendimiento, barras de progreso, análisis de costos y tokens

#### **ChatLogger**
- Registra conversaciones de IA
- Exporta logs en Markdown y JSON, estadísticas de mensajes y tokens

## 🔧 Configuración y ajustes

### **Estructura de appsettings.json**
```json
{
	"AISettings": {
		"ServiceType": "AzureOpenAI",
		"Endpoint": "https://tu-recurso.openai.azure.com/",
		"ApiKey": "tu-api-key",
		"DeploymentName": "gpt-4.1",
		"ModelId": "gpt-4.1",
		"CobolAnalyzerModelId": "gpt-4.1",
		"JavaConverterModelId": "gpt-4.1",
		"DependencyMapperModelId": "gpt-4.1"
	},
	"ApplicationSettings": {
		"CobolSourceFolder": "cobol-source",
		"JavaOutputFolder": "java-output"
	}
}
```

## 📊 Rendimiento y métricas

### **Estadísticas reales de migración**
- **📁 Archivos fuente**: 102 archivos COBOL procesados
- **☕ Archivos generados**: 99 archivos Java creados
- **🔗 Dependencias**: Mapeo complejo de relaciones
- **⏱️ Tiempo de procesamiento**: ~1.2 horas para migración completa
- **💰 Costo IA**: $0.31 por migración completa
- **📞 Llamadas API**: 205 llamadas a Azure OpenAI
- **🎯 Tasa de éxito**: 97% conversión exitosa

### **Artefactos generados**
1. **Paquetes Java**: Organizados por funcionalidad
	 - `com.example.*` - Lógica de negocio (85 archivos)
	 - `org.example.*` - Procesadores batch (5 archivos)
	 - `com.company.*` - Lógica específica de dominio (2 archivos)
	 - `com.enterprise.*` - Servicios empresariales (2 archivos)
	 - `model.*` - Modelos de datos (2 archivos)

2. **Documentación**:
	 - `dependency-map.json` - Análisis completo de dependencias
	 - `dependency-diagram.md` - Visualización Mermaid
	 - `migration-report.md` - Resumen de migración
	 - `migration-conversation-log.md` - Conversaciones de agentes IA

3. **Directorio Logs**:
	 - Logs de llamadas API
	 - Logs de pasos de procesamiento
	 - Logs de errores y advertencias
	 - Métricas de rendimiento

## 🎯 Beneficios clave de la arquitectura Semantic Kernel

1. **🧠 Orquestación IA**: Gestiona múltiples modelos y prompts
2. **🔄 Gestión de flujo de trabajo**: Procesos complejos multi-paso
3. **📊 Observabilidad**: Seguimiento completo de interacciones IA
4. **🎚️ Configurabilidad**: Cambio fácil entre proveedores/modelos
5. **🧪 Extensibilidad**: Fácil agregar agentes/capacidades
6. **🛡️ Manejo de errores**: Mecanismos robustos de recuperación
7. **📈 Escalabilidad**: Procesamiento eficiente de grandes bases COBOL

¡Esta arquitectura basada en Semantic Kernel transforma la migración COBOL a Java en un proceso automatizado, observable y altamente efectivo! 🚀

## 📍 Dónde se usan las Process Functions de Semantic Kernel

(Ver ejemplos de código y explicación en el README original)

## Trabajo en progreso y consideraciones
- El proyecto crea una carpeta Java-output y un reporte de migración con resumen de archivos generados, análisis de dependencias, métricas, etc.
- La carpeta Logs contiene análisis, apiCalls, ConversionesOutput y el log completo de la conversión en markdown.
- Según el tamaño de los archivos COBOL puedes ajustar el tamaño de tokens. GPT-4.1 tiene límite de ~32768 tokens, por eso ese ajuste.
- Puedes probar diferentes modelos, solo recuerda cambiar la configuración.
- Puedes cambiar la "persona" de los agentes para modificar el resultado.
	- Por ejemplo, si no quieres convertir a Java, puedes cambiarlo a .NET
	- Si solo quieres documentación, cambia la persona del agente Java o crea uno nuevo
	- Si quieres que se enfoque en migración DB2 a PostgreSQL, agrega eso a la persona del agente
	- Si quieres que la estructura Java refleje Maven, agrega esa instrucción
	- Si quieres salida .NET, cambia el agente Java
	- (Experimental) Si tienes otro lenguaje legacy, puedes usar el mismo enfoque (ejemplo: APL)
		- Reemplaza COBOL por APL y actualiza los agentes
		- Crea un agente nuevo para el lenguaje deseado

### ℹ️ Resultado deseado
> Discute la "persona" de los agentes IA para reflejar el resultado que buscas

### Problemas conocidos
Se actualizarán según avance el proyecto.
- El filtrado de contenido puede detener llamadas a Azure OpenAI.
- No aumentes el tamaño de tokens por encima del ajuste de los agentes.

## Ideas de proyecto
### Mejoras
- tbd
- contribuye con ideas y mejoras

## Descargo de responsabilidad
### Importante

Este software se proporciona solo con fines demostrativos. No se debe confiar en él para ningún propósito. Los creadores no hacen representaciones ni garantías de ningún tipo, expresas o implícitas, sobre la integridad, precisión, confiabilidad, idoneidad o disponibilidad respecto al software o la información, productos, servicios o gráficos relacionados contenidos en el software para cualquier propósito. Cualquier confianza que deposites en dicha información es bajo tu propio riesgo.

**Resumen:** ¡Las process functions de Semantic Kernel son el motor central que potencia cada interacción de IA en la herramienta de migración, proporcionando una forma consistente, observable y gestionable de orquestar flujos de trabajo complejos de IA entre agentes especializados! 🚀

MIT License

		Copyright (c) Microsoft Corporation.

		Permission is hereby granted, free of charge, to any person obtaining a copy
		of this software and associated documentation files (the "Software"), to deal
		in the Software without restriction, including without limitation the rights
		to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
		copies of the Software, and to permit persons to whom the Software is
		furnished to do so, subject to the following conditions:

		The above copyright notice and this permission notice shall be included in all
		copies or substantial portions of the Software.

		THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
		IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
		FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
		AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
		LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
		OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
		SOFTWARE
