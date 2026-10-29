Repositories and Updates / Repositorios y actualizaciones

Project / Proyecto: Bacus-Pkg
Status / Estado: Documentation and design guide / Guía de documentación y diseño
Languages / Idiomas: English and Spanish

Implementation notice: This page describes repository and update concepts. The actual capabilities of Bacus-Pkg must be confirmed against its source code and tests before being advertised as implemented.

Aviso de implementación: Esta página describe conceptos de repositorios y actualizaciones. Las capacidades reales de Bacus-Pkg deben comprobarse en el código fuente y mediante pruebas antes de anunciarlas como implementadas.

⸻

🇬🇧 English

1. Purpose

Repositories and Updates describes how a package manager can discover packages, retrieve package information, and manage updates.

The intended goals are to:

* Organize packages into identifiable sources.
* Make package discovery consistent.
* Separate repository metadata refresh from installed-package upgrades.
* Track package versions and dependencies.
* Reduce risks associated with untrusted or outdated packages.
* Support maintainable package-management workflows across compatible systems.

These goals do not mean every feature is currently available in Bacus-Pkg.

2. What is a repository?

A package repository is a source that provides package files and information about available packages.

Depending on the repository design, it may contain:

* Package names and versions.
* Descriptions and metadata.
* Supported operating systems and architectures.
* Dependency information.
* Download locations.
* Checksums or other integrity information, if supported.
* Publisher or signature information, if implemented.

A repository may be hosted on a server or distributed through another supported mechanism. Bacus-Pkg must explicitly implement the relevant protocol before a repository type can be considered supported.

3. Repository metadata

Repository metadata helps a package manager discover and evaluate available packages without downloading every package first.

A repository index may describe:

* Package identifiers.
* Available versions.
* Package descriptions.
* Dependencies.
* Compatibility information.
* Package download locations.
* Integrity or authenticity data, if available.

Metadata should be validated before it is trusted. A valid index format alone does not prove that its publisher is authentic or that the listed packages are safe.

4. update versus upgrade

These commands commonly have different purposes in package managers. Their exact behavior in Bacus-Pkg must be confirmed from the implementation.

update

The intended role of update is to refresh local information about packages available from configured repositories.

A typical design may:

1. Read the configured repository list.
2. Retrieve current repository indexes.
3. Validate the retrieved data.
4. Store updated local metadata.
5. Report failed or unavailable repositories.

Refreshing metadata does not necessarily install or upgrade any applications.

upgrade

The intended role of upgrade is to update installed packages to newer compatible versions.

A typical design may:

1. Read the installed-package database.
2. Compare installed versions with available versions.
3. Check dependencies and compatibility.
4. Present the proposed changes.
5. Obtain the required confirmation.
6. Apply the selected updates.
7. Report success or failure.

Upgrading packages can change files on the system. The implementation should explain the planned changes before applying them, especially when elevated permissions are required.

Important: The descriptions above are general design expectations, not verified claims about the current Bacus-Pkg commands.

5. Package installation and dependencies

Before installing a package from a repository, a package manager should establish:

* Which package will be installed.
* Which version will be selected.
* Which dependencies are required.
* Whether the package is compatible with the current system.
* Which files or system components may be changed.
* Whether additional permissions are necessary.

Dependency resolution should detect missing dependencies and conflicting version requirements. If automatic dependency resolution is not implemented, documentation must clearly state the limitation.

A dependency must not be treated as trustworthy solely because another package requires it.

6. Repository configuration

Repository configuration should make the origin of packages understandable to the user.

A configuration design may include:

* A repository identifier.
* A repository location.
* Whether the repository is enabled.
* Supported platforms or architectures.
* The method used to validate downloaded metadata.
* Optional priority settings, if supported.

The actual configuration filename, syntax, and management commands must be documented only after they have been verified in Bacus-Pkg.

Never publish credentials, private tokens, or private keys in a public repository configuration.

7. Repository trust and security

Repository security is an important part of package management.

Recommended safeguards include:

* Using authenticated and encrypted connections where supported.
* Validating repository metadata.
* Checking package integrity when supported.
* Authenticating publishers through a defined signature system, if implemented.
* Avoiding unexpected changes of package origin.
* Reporting unavailable or invalid repository data.
* Keeping repository configuration under user control.

A checksum can help detect unexpected changes when compared against a trusted value, but it does not independently establish publisher identity.

Digital signatures can help verify authenticity only when the signature format, trust policy, and key-validation process are correctly implemented.

Do not claim that Bacus-Pkg supports repository signatures, trusted keys, or authenticated publishers unless the corresponding functionality has been verified.

8. Failed updates and recovery

Network failures, unavailable servers, invalid metadata, and incompatible packages may interrupt an update process.

A robust implementation should:

* Report which repository or operation failed.
* Avoid treating incomplete metadata as a successful refresh.
* Preserve usable local data when appropriate.
* Avoid leaving the package database in an inconsistent state.
* Explain whether an installation or upgrade partially completed.
* Provide recovery guidance based on the actual capabilities of the program.

Automatic rollback must not be promised unless it is implemented and tested.

9. Compatibility

Package availability does not guarantee compatibility.

Compatibility may depend on:

* Operating system.
* CPU architecture.
* Required runtime.
* System libraries.
* Dependency versions.
* File-system layout.
* Permissions and security policies.

A repository should identify supported targets accurately. Bacus-Pkg should not assume that a package built for one operating system can run on another.

10. Recommended update workflow

A user-facing update workflow should clearly distinguish these stages:

1. Refresh repository information, if supported.
2. Review available package updates.
3. Inspect dependencies and compatibility.
4. Show the proposed changes.
5. Ask for confirmation when appropriate.
6. Apply the selected operations.
7. Report the outcome and any remaining problems.

The exact workflow depends on the commands and capabilities actually implemented in Bacus-Pkg.

11. Implementation status checklist

Before describing a feature as implemented, verify it in the source code and test it.

* [ ]	Repository configuration is supported.
* [ ]	Repository metadata can be retrieved.
* [ ]	Metadata validation is implemented.
* [ ]	Package search uses repository information.
* [ ]	update refreshes the intended metadata.
* [ ]	upgrade identifies applicable installed-package updates.
* [ ]	Dependency handling is implemented and documented.
* [ ]	Compatibility checks are performed.
* [ ]	Network and repository failures are reported.
* [ ]	Package integrity checks work as documented.
* [ ]	Repository authentication or signature verification is tested, if claimed.
* [ ]	Partial failures do not silently report success.

An unchecked item should be treated as unverified, not assumed to exist.

12. Related documentation

* Home
* Commands
* Installation
* BP-Format
* Package-Development
* Security
* Compatibility
* Troubleshooting

⸻

🇪🇸 Español

1. Propósito

Repositorios y actualizaciones explica cómo un gestor de paquetes puede encontrar paquetes, obtener información sobre ellos y gestionar sus actualizaciones.

Los objetivos previstos son:

* Organizar los paquetes en fuentes identificables.
* Facilitar búsquedas coherentes de paquetes.
* Separar la actualización de los índices de repositorios de la actualización de los paquetes instalados.
* Llevar un registro de versiones y dependencias.
* Reducir los riesgos relacionados con paquetes antiguos o fuentes no confiables.
* Permitir flujos de gestión mantenibles en distintos sistemas compatibles.

Estos objetivos no significan que todas las funciones estén disponibles actualmente en Bacus-Pkg.

2. ¿Qué es un repositorio?

Un repositorio de paquetes es una fuente que proporciona archivos e información sobre los paquetes disponibles.

Según su diseño, puede incluir:

* Nombres y versiones de paquetes.
* Descripciones y metadatos.
* Sistemas operativos y arquitecturas compatibles.
* Información sobre dependencias.
* Ubicaciones de descarga.
* Sumas de comprobación u otros datos de integridad, si están admitidos.
* Información de publicadores o firmas, si está implementada.

Un repositorio puede alojarse en un servidor o distribuirse mediante otro mecanismo compatible. Bacus-Pkg debe implementar explícitamente el protocolo correspondiente para considerar compatible un tipo de repositorio.

3. Metadatos de repositorios

Los metadatos permiten descubrir y evaluar paquetes disponibles sin descargar primero todos sus archivos.

Un índice de repositorio puede describir:

* Identificadores de paquetes.
* Versiones disponibles.
* Descripciones.
* Dependencias.
* Información de compatibilidad.
* Ubicaciones de descarga.
* Datos de integridad o autenticidad, si existen.

Los metadatos deben validarse antes de confiar en ellos. Que un índice tenga un formato válido no demuestra que su publicador sea auténtico ni que los paquetes enumerados sean seguros.

4. Diferencia entre update y upgrade

Estos comandos suelen tener finalidades distintas en los gestores de paquetes. Su comportamiento exacto en Bacus-Pkg debe confirmarse revisando la implementación.

update

La función prevista de update es actualizar la información local sobre los paquetes disponibles en los repositorios configurados.

Un diseño típico puede:

1. Leer la lista de repositorios configurados.
2. Obtener los índices actuales.
3. Validar los datos recibidos.
4. Guardar los metadatos locales actualizados.
5. Informar sobre repositorios inaccesibles o con errores.

Actualizar los metadatos no significa necesariamente instalar o actualizar aplicaciones.

upgrade

La función prevista de upgrade es actualizar los paquetes instalados a versiones compatibles más recientes.

Un diseño típico puede:

1. Leer la base de datos de paquetes instalados.
2. Comparar las versiones instaladas con las disponibles.
3. Comprobar dependencias y compatibilidad.
4. Mostrar los cambios propuestos.
5. Solicitar la confirmación necesaria.
6. Aplicar las actualizaciones seleccionadas.
7. Informar del resultado.

Actualizar paquetes puede modificar archivos del sistema. La implementación debería explicar los cambios previstos antes de aplicarlos, especialmente si requiere permisos elevados.

Importante: Estas descripciones representan expectativas generales de diseño, no afirmaciones verificadas sobre los comandos actuales de Bacus-Pkg.

5. Instalación de paquetes y dependencias

Antes de instalar un paquete desde un repositorio, el gestor debería determinar:

* Qué paquete se instalará.
* Qué versión se seleccionará.
* Qué dependencias necesita.
* Si es compatible con el sistema actual.
* Qué archivos o componentes del sistema podrían modificarse.
* Si se necesitan permisos adicionales.

La resolución de dependencias debería detectar dependencias ausentes y requisitos de versiones incompatibles. Si la resolución automática no está implementada, la documentación debe indicar claramente esa limitación.

Una dependencia no debe considerarse confiable solamente porque otro paquete la necesita.

6. Configuración de repositorios

La configuración debe permitir que el usuario comprenda de dónde proceden los paquetes.

Un diseño de configuración puede incluir:

* Identificador del repositorio.
* Ubicación del repositorio.
* Estado habilitado o deshabilitado.
* Plataformas o arquitecturas compatibles.
* Método de validación de los metadatos descargados.
* Prioridades opcionales, si están admitidas.

El nombre del archivo de configuración, su sintaxis y los comandos para gestionarlo solo deben documentarse después de verificarlos en Bacus-Pkg.

Nunca publiques credenciales, tokens privados ni claves privadas en la configuración de un repositorio público.

7. Confianza y seguridad de los repositorios

La seguridad de los repositorios es una parte importante de la gestión de paquetes.

Las medidas recomendadas incluyen:

* Utilizar conexiones cifradas y autenticadas cuando estén disponibles.
* Validar los metadatos de los repositorios.
* Comprobar la integridad de los paquetes cuando esté admitido.
* Autenticar a los publicadores mediante un sistema de firmas definido, si está implementado.
* Evitar cambios inesperados en el origen de los paquetes.
* Informar sobre datos de repositorio inválidos o inaccesibles.
* Mantener la configuración de repositorios bajo el control del usuario.

Una suma de comprobación puede ayudar a detectar cambios inesperados cuando se compara con un valor confiable, pero no demuestra por sí sola quién publicó el paquete.

Las firmas digitales pueden ayudar a verificar la autenticidad únicamente si el formato de firma, la política de confianza y la validación de claves están correctamente implementados.

No afirmes que Bacus-Pkg admite firmas de repositorios, claves confiables o publicadores autenticados sin haber verificado esas funciones.

8. Errores de actualización y recuperación

Los fallos de red, los servidores inaccesibles, los metadatos inválidos y los paquetes incompatibles pueden interrumpir una actualización.

Una implementación robusta debería:

* Informar qué repositorio u operación falló.
* Evitar tratar metadatos incompletos como una actualización exitosa.
* Conservar los datos locales utilizables cuando corresponda.
* Evitar dejar la base de datos de paquetes en un estado incoherente.
* Explicar si una instalación o actualización quedó incompleta.
* Proporcionar instrucciones de recuperación basadas en las capacidades reales del programa.

No prometas una reversión automática si no está implementada y probada.

9. Compatibilidad

Que un paquete esté disponible no garantiza que sea compatible.

La compatibilidad puede depender de:

* Sistema operativo.
* Arquitectura del procesador.
* Entorno de ejecución necesario.
* Bibliotecas del sistema.
* Versiones de dependencias.
* Organización del sistema de archivos.
* Permisos y políticas de seguridad.

Los repositorios deberían identificar correctamente las plataformas admitidas. Bacus-Pkg no debe asumir que un paquete creado para un sistema operativo puede ejecutarse en otro.

10. Flujo de actualización recomendado

El proceso de actualización debería distinguir claramente estas etapas:

1. Actualizar la información de los repositorios, si está admitido.
2. Revisar las actualizaciones de paquetes disponibles.
3. Examinar las dependencias y la compatibilidad.
4. Mostrar los cambios propuestos.
5. Solicitar confirmación cuando corresponda.
6. Aplicar las operaciones seleccionadas.
7. Informar del resultado y de los problemas pendientes.

El flujo exacto depende de los comandos y las funciones realmente implementados en Bacus-Pkg.

11. Lista de comprobación de implementación

Antes de anunciar una función como implementada, verificá su presencia en el código y probala.

* [ ]	Se admite la configuración de repositorios.
* [ ]	Se pueden obtener los metadatos de los repositorios.
* [ ]	La validación de metadatos está implementada.
* [ ]	La búsqueda de paquetes utiliza información de repositorios.
* [ ]	update actualiza los metadatos previstos.
* [ ]	upgrade identifica actualizaciones aplicables a los paquetes instalados.
* [ ]	La gestión de dependencias está implementada y documentada.
* [ ]	Se realizan comprobaciones de compatibilidad.
* [ ]	Se informan los errores de red y de repositorios.
* [ ]	Las comprobaciones de integridad funcionan como indica la documentación.
* [ ]	La autenticación o verificación de firmas se prueba, si se anuncia.
* [ ]	Los fallos parciales no se presentan silenciosamente como éxitos.

Un elemento sin marcar debe considerarse no verificado, no una función que se supone existente.

12. Documentación relacionada

* Home
* Commands
* Installation
* BP-Format
* Package-Development
* Security
* Compatibility
* Troubleshooting

⸻

Documentation principle / Principio de documentación: Describe como implementadas únicamente las funciones verificadas. Identificá las funciones propuestas y documentá con precisión las limitaciones actuales.