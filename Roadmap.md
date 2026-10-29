Roadmap / Hoja de ruta

Project / Proyecto: Bacus-Pkg
Repository / Repositorio: ciberspar/bacus-pkg
Languages / Idiomas: English and Spanish

⸻

1. Vision / Visión

English

Bacus-Pkg aims to become a lightweight, modular, bilingual, and portable package-management system centered on the .bp package format.

The project intends to make software packaging and package management accessible across different operating systems and environments, while keeping resource usage low and documenting compatibility honestly.

Español

Bacus-Pkg busca convertirse en un sistema de gestión de paquetes ligero, modular, bilingüe y portable, centrado en el formato de paquetes .bp.

El proyecto pretende facilitar la creación, distribución e instalación de software en distintos sistemas operativos y entornos, manteniendo un consumo reducido de recursos y documentando la compatibilidad de forma honesta.

Important / Importante: This roadmap describes development goals, not guarantees or proof of implementation.

Esta hoja de ruta describe objetivos de desarrollo, no garantías ni pruebas de que las funciones ya estén implementadas.

⸻

2. Phase 1 — Core and reliability / Fase 1 — Núcleo y confiabilidad

Priority / Prioridad: Critical / Crítica

Goals / Objetivos

* [ ]	Establish a reliable command-line entry point.
* [ ]	Establecer un punto de entrada confiable para la línea de comandos.
* [ ]	Document the actual commands and their arguments.
* [ ]	Documentar los comandos existentes y sus argumentos.
* [ ]	Standardize error messages and exit statuses.
* [ ]	Estandarizar los mensajes de error y los códigos de salida.
* [ ]	Handle missing files, invalid arguments, and permission errors.
* [ ]	Manejar archivos ausentes, argumentos inválidos y errores de permisos.
* [ ]	Add reproducible tests for implemented functionality.
* [ ]	Agregar pruebas reproducibles para las funciones implementadas.

Completion criteria / Criterios de finalización

The documented commands work as specified, invalid inputs are handled safely, and the test results can be reproduced.

Los comandos documentados funcionan según lo especificado, las entradas inválidas se manejan de forma segura y los resultados de las pruebas pueden reproducirse.

⸻

3. Phase 2 — The .bp package format / Fase 2 — Formato de paquetes .bp

Priority / Prioridad: Critical / Crítica

Goals / Objetivos

* [ ]	Define and document a consistent .bp format specification.
* [ ]	Definir y documentar una especificación coherente del formato .bp.
* [ ]	Define package metadata, file layout, dependencies, and versioning.
* [ ]	Definir los metadatos, la estructura de archivos, las dependencias y el versionado.
* [ ]	Specify how package contents and paths are validated.
* [ ]	Especificar cómo se validan el contenido y las rutas de los paquetes.
* [ ]	Provide example packages and validation fixtures.
* [ ]	Proporcionar paquetes de ejemplo y casos de prueba para validación.
* [ ]	Establish compatibility rules for future format versions.
* [ ]	Establecer reglas de compatibilidad para futuras versiones del formato.

Completion criteria / Criterios de finalización

Independent developers can create and inspect a .bp package using the published specification, and validation behavior is documented and tested.

Desarrolladores independientes pueden crear e inspeccionar un paquete .bp usando la especificación publicada, y el comportamiento de la validación está documentado y probado.

⸻

4. Phase 3 — Installation and package management / Fase 3 — Instalación y gestión de paquetes

Priority / Prioridad: High / Alta

Goals / Objetivos

* [ ]	Implement or complete installation from .bp packages.
* [ ]	Implementar o completar la instalación desde paquetes .bp.
* [ ]	Record installed package information when supported.
* [ ]	Registrar información de los paquetes instalados cuando esté implementado.
* [ ]	Define safe removal and file ownership behavior.
* [ ]	Definir un comportamiento seguro para la eliminación y la propiedad de archivos.
* [ ]	Handle dependencies and dependency conflicts.
* [ ]	Gestionar dependencias y conflictos entre dependencias.
* [ ]	Define how failed installations are reported and recovered from.
* [ ]	Definir cómo informar y recuperar operaciones de instalación fallidas.

Completion criteria / Criterios de finalización

Installation and removal behave predictably, preserve unrelated files, and report failures accurately.

La instalación y la eliminación se comportan de manera predecible, preservan los archivos ajenos al paquete e informan correctamente los errores.

⸻

5. Phase 4 — Repositories and updates / Fase 4 — Repositorios y actualizaciones

Priority / Prioridad: High / Alta

Goals / Objetivos

* [ ]	Define a repository metadata format.
* [ ]	Definir un formato para los metadatos de los repositorios.
* [ ]	Implement repository metadata refresh.
* [ ]	Implementar la actualización de los metadatos de los repositorios.
* [ ]	Implement package version comparison.
* [ ]	Implementar la comparación de versiones de paquetes.
* [ ]	Implement package upgrade workflows.
* [ ]	Implementar los procesos de actualización de paquetes instalados.
* [ ]	Define repository trust and integrity policies.
* [ ]	Definir políticas de confianza e integridad de los repositorios.
* [ ]	Document network failures and offline behavior.
* [ ]	Documentar los errores de red y el funcionamiento sin conexión.

Completion criteria / Criterios de finalización

Users can determine where package metadata comes from, identify available versions, and understand what an update or upgrade operation will change.

Los usuarios pueden identificar el origen de los metadatos, consultar las versiones disponibles y comprender qué cambios realizará una operación de actualización.

⸻

6. Phase 5 — Security / Fase 5 — Seguridad

Priority / Prioridad: Critical / Crítica

Goals / Objetivos

* [ ]	Establish a documented security model.
* [ ]	Establecer un modelo de seguridad documentado.
* [ ]	Validate package metadata and archive paths.
* [ ]	Validar los metadatos y las rutas de los archivos comprimidos.
* [ ]	Define package integrity verification.
* [ ]	Definir la verificación de integridad de los paquetes.
* [ ]	Evaluate cryptographic signatures and key management.
* [ ]	Evaluar las firmas criptográficas y la gestión de claves.
* [ ]	Evaluate safe inspection and isolation mechanisms.
* [ ]	Evaluar mecanismos seguros de inspección y aislamiento.
* [ ]	Publish a vulnerability-reporting process.
* [ ]	Publicar un proceso para informar vulnerabilidades.

Completion criteria / Criterios de finalización

Security features have explicit threat models, documented limitations, and tests appropriate to their claims.

Las funciones de seguridad tienen modelos de amenazas explícitos, limitaciones documentadas y pruebas acordes con lo que afirman ofrecer.

Note / Nota: Features such as Bacus Protector, malware scanning, digital signatures, or sandboxing must remain marked as planned until their implementation and effectiveness have been verified.

Funciones como Bacus Protector, el análisis de malware, las firmas digitales o el aislamiento deben figurar como planificadas hasta que se hayan verificado su implementación y eficacia.

⸻

7. Phase 6 — Conversion and Bridge / Fase 6 — Conversión y Bridge

Priority / Prioridad: High / Alta

Goals / Objetivos

* [ ]	Define the supported inputs for convert.
* [ ]	Definir los formatos de entrada admitidos por convert.
* [ ]	Convert supported source formats into .bp packages.
* [ ]	Convertir formatos de origen compatibles en paquetes .bp.
* [ ]	Report unsupported files without pretending conversion succeeded.
* [ ]	Informar cuando un archivo no sea compatible sin fingir que la conversión tuvo éxito.
* [ ]	Define bridge as a compatibility-analysis tool.
* [ ]	Definir bridge como una herramienta de análisis de compatibilidad.
* [ ]	Distinguish metadata conversion from actual binary compatibility.
* [ ]	Diferenciar la conversión de metadatos de la compatibilidad real de los binarios.
* [ ]	Document which formats require external tools or platform-specific dependencies.
* [ ]	Documentar qué formatos requieren herramientas externas o dependencias específicas de una plataforma.

Completion criteria / Criterios de finalización

Supported conversions are tested, unsupported conversions are clearly reported, and compatibility results explain their limitations.

Las conversiones admitidas están probadas, las no compatibles se informan claramente y los resultados de compatibilidad explican sus limitaciones.

⸻

8. Phase 7 — Portability / Fase 7 — Portabilidad

Priority / Prioridad: High / Alta

Target environments / Entornos objetivo

* Linux distributions / Distribuciones Linux
* Debian and ChiquiOS / Debian y ChiquiOS
* openSUSE
* Termux on Android
* a-Shell on iOS, subject to its available permissions and tools / a-Shell en iOS, según sus permisos y herramientas disponibles
* Unix-like systems / Sistemas tipo Unix
* Windows, where a compatible implementation or execution environment is available / Windows, cuando exista una implementación o entorno de ejecución compatible
* Other environments evaluated individually / Otros entornos evaluados individualmente

Goals / Objetivos

* [ ]	Document platform-specific requirements.
* [ ]	Documentar los requisitos específicos de cada plataforma.
* [ ]	Minimize unnecessary external dependencies.
* [ ]	Minimizar las dependencias externas innecesarias.
* [ ]	Separate portable logic from operating-system-specific operations.
* [ ]	Separar la lógica portable de las operaciones específicas del sistema operativo.
* [ ]	Test each claimed platform independently.
* [ ]	Probar cada plataforma declarada de forma independiente.

Completion criteria / Criterios de finalización

Compatibility claims are supported by platform-specific tests and clearly distinguish native support, compatibility layers, partial support, and unsupported environments.

Las afirmaciones de compatibilidad están respaldadas por pruebas específicas y distinguen claramente entre soporte nativo, capas de compatibilidad, soporte parcial y entornos no compatibles.

⸻

9. Phase 8 — Developer experience / Fase 8 — Experiencia para desarrolladores

Priority / Prioridad: Medium / Media

Goals / Objetivos

* [ ]	Publish package-development documentation.
* [ ]	Publicar documentación para desarrollar paquetes.
* [ ]	Provide templates and valid example packages.
* [ ]	Proporcionar plantillas y paquetes de ejemplo válidos.
* [ ]	Document internal modules and supported interfaces.
* [ ]	Documentar los módulos internos y las interfaces admitidas.
* [ ]	Consider editor tooling for .bp files.
* [ ]	Evaluar herramientas de edición para archivos .bp.
* [ ]	Improve diagnostics and validation messages.
* [ ]	Mejorar los diagnósticos y los mensajes de validación.

Completion criteria / Criterios de finalización

Contributors can understand the package format, create valid examples, and follow documented contribution guidelines.

Los colaboradores pueden comprender el formato, crear ejemplos válidos y seguir las pautas documentadas de contribución.

⸻

10. Phase 9 — User interfaces / Fase 9 — Interfaces de usuario

Priority / Prioridad: Medium / Media

Goals / Objetivos

* [ ]	Maintain a usable command-line interface (CLI).
* [ ]	Mantener una interfaz de línea de comandos (CLI) utilizable.
* [ ]	Evaluate a text-based user interface (TUI).
* [ ]	Evaluar una interfaz de usuario basada en texto (TUI).
* [ ]	Evaluate a graphical user interface (GUI).
* [ ]	Evaluar una interfaz gráfica de usuario (GUI).
* [ ]	Keep interfaces optional where practical.
* [ ]	Mantener las interfaces como opciones independientes cuando sea práctico.
* [ ]	Ensure core package operations do not require a graphical desktop.
* [ ]	Asegurar que las operaciones principales no requieran un escritorio gráfico.

Completion criteria / Criterios de finalización

Each released interface has documented requirements and uses the same verified package-management behavior.

Cada interfaz publicada tiene requisitos documentados y utiliza el mismo comportamiento de gestión de paquetes verificado.

⸻

11. Release and quality policy / Política de versiones y calidad

A feature should not be considered complete merely because its code exists.

Una función no debe considerarse terminada únicamente porque exista su código.

Before marking a feature complete:

1. Implement the functionality.
2. Document expected behavior and limitations.
3. Test normal and failure cases.
4. Review security implications.
5. Record the tested platforms.
6. Update the relevant Wiki page.
7. Mark the feature complete only when evidence supports that status.

Antes de marcar una función como terminada:

1. Implementar la funcionalidad.
2. Documentar el comportamiento esperado y sus limitaciones.
3. Probar los casos normales y los errores.
4. Revisar las implicaciones de seguridad.
5. Registrar las plataformas probadas.
6. Actualizar la página correspondiente de la Wiki.
7. Marcar la función como terminada únicamente cuando existan pruebas que lo respalden.

⸻

12. How to read this roadmap / Cómo interpretar esta hoja de ruta

The checkboxes represent development goals. They should be checked only after implementation and verification.

Las casillas representan objetivos de desarrollo. Deben marcarse únicamente después de implementar y verificar cada función.

The order is a suggested development sequence, not a promise of release dates. Priorities may change as the project evolves.

El orden es una secuencia de desarrollo sugerida, no una promesa de fechas de lanzamiento. Las prioridades pueden cambiar a medida que evoluciona el proyecto.

⸻

13. Current status / Estado actual

The actual status of each goal must be determined from the repository source code, documentation, and reproducible tests.

El estado real de cada objetivo debe determinarse a partir del código fuente, la documentación y las pruebas reproducibles del repositorio.

Until verified, items should remain unchecked. No release date or compatibility guarantee is implied by this roadmap.

Hasta que se verifiquen, los objetivos deben permanecer sin marcar. Esta hoja de ruta no implica fechas de lanzamiento ni garantías de compatibilidad.