FAQ / Preguntas frecuentes

Bacus-Pkg — Español · English

1. What is Bacus-Pkg? / ¿Qué es Bacus-Pkg?

English: Bacus-Pkg is a package-management project built around its own .bp package format. Its goal is to support software packaging and package management across different environments.

Español: Bacus-Pkg es un proyecto de gestión de paquetes basado en su propio formato .bp. Su objetivo es facilitar el empaquetado y la gestión de software en distintos entornos.

2. What is a .bp file? / ¿Qué es un archivo .bp?

English: A .bp file is intended to represent a Bacus-Pkg package. Its exact structure, metadata requirements, and supported contents are defined by the project’s format specification.

Español: Un archivo .bp está pensado para representar un paquete de Bacus-Pkg. Su estructura exacta, los metadatos obligatorios y el contenido admitido se definen en la especificación del formato del proyecto.

A .bp extension alone does not prove that a file is valid or safe.

La extensión .bp por sí sola no demuestra que un archivo sea válido o seguro.

3. Is Bacus-Pkg cross-platform? / ¿Bacus-Pkg es multiplataforma?

English: Cross-platform support is a project goal. Actual compatibility depends on the implementation, operating system, architecture, available tools, and testing.

Español: La compatibilidad multiplataforma es un objetivo del proyecto. La compatibilidad real depende de la implementación, el sistema operativo, la arquitectura, las herramientas disponibles y las pruebas realizadas.

Consult the Compatibility page for details.

Consultá la página Compatibility para obtener más información.

4. Can Bacus-Pkg install any application? / ¿Puede instalar cualquier aplicación?

English: No universal compatibility is guaranteed. A package may require a specific operating system, processor architecture, runtime, library, or external dependency.

Español: No se garantiza compatibilidad universal. Un paquete puede necesitar un sistema operativo, una arquitectura de procesador, un entorno de ejecución, una biblioteca o una dependencia externa específica.

5. What does install do? / ¿Qué hace install?

English: The intended purpose is to install supported packages. The exact accepted arguments and installation behavior depend on the current implementation.

Español: Su propósito es instalar paquetes compatibles. Los argumentos admitidos y el comportamiento exacto dependen de la implementación actual.

Check the Commands page before using a command.

Consultá la página Commands antes de utilizar un comando.

6. What is the difference between update and upgrade? / ¿Cuál es la diferencia entre update y upgrade?

English: In conventional package managers, update refreshes repository metadata, while upgrade updates installed packages. Bacus-Pkg’s actual behavior must be confirmed in its source code and documentation.

Español: En los gestores de paquetes tradicionales, update actualiza los metadatos de los repositorios, mientras que upgrade actualiza los paquetes instalados. El comportamiento real de Bacus-Pkg debe confirmarse en su código y documentación.

See Repositories and Updates.

Consultá Repositories and Updates.

7. Can I convert another package format to .bp? / ¿Puedo convertir otro formato a .bp?

English: The project intends to provide conversion through convert, where the source format is supported. Conversion does not automatically make an application compatible with the target operating system.

Español: El proyecto pretende ofrecer conversión mediante convert cuando el formato de origen sea compatible. Convertir un paquete no hace que una aplicación sea automáticamente compatible con el sistema operativo de destino.

See Package Development.

Consultá Package Development.

8. What is bridge? / ¿Qué es bridge?

English: bridge is intended to analyze package compatibility with a target platform. A compatibility report is not a guarantee that the package will execute successfully.

Español: bridge está pensado para analizar la compatibilidad de un paquete con una plataforma de destino. Un informe de compatibilidad no garantiza que el paquete vaya a ejecutarse correctamente.

9. Does Bacus-Pkg include malware protection? / ¿Bacus-Pkg incluye protección contra malware?

English: Do not assume that a package is safe because it uses the .bp format. Features such as Bacus Protector, malware scanning, digital signatures, and sandboxing must be verified in the implementation before they can be considered available.

Español: No supongas que un paquete es seguro por utilizar el formato .bp. Funciones como Bacus Protector, el análisis de malware, las firmas digitales y el aislamiento deben verificarse en la implementación antes de considerarse disponibles.

See Security.

Consultá Security.

10. Can I create my own .bp packages? / ¿Puedo crear mis propios paquetes .bp?

English: Package creation should follow the published format specification and the capabilities supported by the current tools. Validate your package before distributing it.

Español: La creación de paquetes debe seguir la especificación publicada y las capacidades admitidas por las herramientas actuales. Validá tu paquete antes de distribuirlo.

11. What should I do if a command fails? / ¿Qué hago si falla un comando?

English: Review the command syntax, check the error message, verify dependencies and permissions, and consult the troubleshooting guide.

Español: Revisá la sintaxis del comando, comprobá el mensaje de error y verificá las dependencias y los permisos. Después, consultá la guía de solución de problemas.

See Troubleshooting.

Consultá Troubleshooting.

12. How can I contribute? / ¿Cómo puedo contribuir?

English: Review the repository, read the relevant documentation, propose focused changes, and provide reproducible test results where possible.

Español: Revisá el repositorio, leé la documentación correspondiente, proponé cambios concretos y aportá resultados de pruebas reproducibles cuando sea posible.

13. Where can I find the development plans? / ¿Dónde encuentro los planes de desarrollo?

English: See the Roadmap page for planned goals and priorities. Roadmap items are not promises that a feature has already been implemented.

Español: Consultá la página Roadmap para conocer los objetivos y prioridades previstos. Los elementos de la hoja de ruta no significan que una función ya esté implementada.

14. Where is the official documentation? / ¿Dónde está la documentación oficial?

English: Start with the repository README and use the project Wiki for detailed documentation.

Español: Empezá por el README del repositorio y utilizá la Wiki del proyecto para consultar la documentación detallada.

⸻

Documentation policy / Política de documentación

Bacus-Pkg documentation should distinguish between implemented, tested, planned, and unsupported features. If a behavior has not been verified, it must not be presented as guaranteed.

La documentación de Bacus-Pkg debe distinguir entre funciones implementadas, probadas, planificadas y no compatibles. Si un comportamiento no fue verificado, no debe presentarse como garantizado.