<p style="margin: 0.0px 0.0px 16.1px 0.0px; font: 30.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'TimesNewRomanPS-BoldMT'; font-weight: bold; font-style: normal; font-size: 30.00px; font-kerning: none">Security / Seguridad</span></p>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'TimesNewRomanPS-BoldMT'; font-weight: bold; font-style: normal; font-size: 20.00px; font-kerning: none">Bacus-Pkg — Security Model and Best Practices / Modelo de seguridad y buenas prácticas</span></p>
<ul style="list-style-type: disc">
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'TimesNewRomanPS-BoldMT'; font-weight: bold; font-style: normal; font-size: 20.00px; font-kerning: none">Project:</span><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none"> Bacus-Pkg</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'TimesNewRomanPS-BoldMT'; font-weight: bold; font-style: normal; font-size: 20.00px; font-kerning: none">Repository:</span><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none"> https://github.com/ciberspar/Bacus-pkg</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'TimesNewRomanPS-BoldMT'; font-weight: bold; font-style: normal; font-size: 20.00px; font-kerning: none">Languages:</span><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none"> English and Spanish</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'TimesNewRomanPS-BoldMT'; font-weight: bold; font-style: normal; font-size: 20.00px; font-kerning: none">Scope:</span><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none"> Package handling, verification, installation, updates, and secure development</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'TimesNewRomanPS-BoldMT'; font-weight: bold; font-style: normal; font-size: 20.00px; font-kerning: none">Status:</span><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none"> Security documentation draft</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'TimesNewRomanPS-BoldMT'; font-weight: bold; font-style: normal; font-size: 20.00px; font-kerning: none">Implementation status:</span><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none"> Individual security capabilities must be verified against the current source code and tested releases.</span></li>
</ul>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'TimesNewRomanPS-BoldMT'; font-weight: bold; font-style: normal; font-size: 20.00px; font-kerning: none">Important:</span><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none"> This page documents security principles and proposed safeguards. It does not certify that Bacus-Pkg currently implements every control described here.</span></p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 12.0px 'Times New Roman'; color: #808080; -webkit-text-stroke: #808080; min-height: 13.8px"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 12.00px; font-kerning: none"></span><br></p>
<p style="margin: 0.0px 0.0px 16.1px 0.0px; font: 30.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'TimesNewRomanPS-BoldMT'; font-weight: bold; font-style: normal; font-size: 30.00px; font-kerning: none">Part I — English</span></p>
<p style="margin: 0.0px 0.0px 14.9px 0.0px; font: 24.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'TimesNewRomanPS-BoldMT'; font-weight: bold; font-style: normal; font-size: 24.00px; font-kerning: none">1. Purpose and scope</span></p>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Security is an essential part of a package manager. Bacus-Pkg is intended to handle packages, including its native </span><span style="font-family: 'Courier'; font-weight: normal; font-style: normal; font-size: 21.00px; font-kerning: none">.bp</span><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none"> format, while supporting package inspection, verification, conversion, and installation.</span></p>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">This page establishes security terminology, identifies relevant risks, and describes recommended safeguards for the project.</span></p>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">It covers:</span></p>
<ul style="list-style-type: disc">
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Package validation and integrity.</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Package authenticity and publisher trust.</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Safe parsing and extraction.</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Installation permissions.</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Repository and update security.</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Dependency risks.</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Security testing and incident reporting.</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Proposed future security capabilities.</span></li>
</ul>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">This document does not claim that all listed controls are implemented in the current release.</span></p>
<p style="margin: 0.0px 0.0px 14.9px 0.0px; font: 24.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'TimesNewRomanPS-BoldMT'; font-weight: bold; font-style: normal; font-size: 24.00px; font-kerning: none">2. Implementation status</span></p>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">The following table separates project intentions from verified implementation details.</span></p>

Capability | Status in this document
-- | --
Native .bp package format | Project goal; exact format requires source verification
verify command | Intended command; exact checks require source verification
Package installation | Intended functionality; safety controls require testing
Package conversion | Intended functionality; supported formats require verification
Bacus Protector | Implementation and capabilities not verified
Digital signatures | Not established
Malware scanning | Not established
Sandboxing or runtime isolation | Not established
Trusted repository authentication | Not established
Automatic security updates | Not established
Security audit logs | Not established


<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Son pruebas recomendadas, no una afirmación de que el repositorio actual ya las incluya.</span></p>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Las pruebas deben utilizar archivos desechables y entornos de prueba aislados. Las pruebas de seguridad solo deben realizarse en sistemas y datos para los que se tenga autorización.</span></p>
<p style="margin: 0.0px 0.0px 14.9px 0.0px; font: 24.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'TimesNewRomanPS-BoldMT'; font-weight: bold; font-style: normal; font-size: 24.00px; font-kerning: none">16. Informar de un problema de seguridad</span></p>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Al informar de una posible vulnerabilidad, incluye:</span></p>
<ul style="list-style-type: disc">
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">La versión o el commit de Bacus-Pkg.</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">El módulo o comando afectado.</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">El sistema operativo y entorno.</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Una descripción breve del impacto.</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Los pasos mínimos para reproducir el problema de forma segura.</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Los mensajes de error y registros relevantes, sin secretos.</span></li>
</ul>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">No incluyas contraseñas, tokens, claves privadas ni otra información confidencial en un informe público.</span></p>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Para vulnerabilidades potencialmente graves, los responsables deberían ofrecer un canal de comunicación responsable y coordinar una solución antes de publicar detalles que puedan poner en riesgo a los usuarios.</span></p>
<p style="margin: 0.0px 0.0px 14.9px 0.0px; font: 24.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'TimesNewRomanPS-BoldMT'; font-weight: bold; font-style: normal; font-size: 24.00px; font-kerning: none">17. Lista de comprobación para lanzamientos</span></p>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Antes de publicar una versión, los responsables deberían revisar esta lista.</span></p>
<ul style="list-style-type: disc">
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">☐</span><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 12.00px; font-kerning: none"> </span><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">El análisis de paquetes rechaza entradas malformadas.</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">☐</span><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 12.00px; font-kerning: none"> </span><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">La gestión de rutas impide escribir fuera del destino previsto.</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">☐</span><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 12.00px; font-kerning: none"> </span><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Los límites de recursos están definidos y probados.</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">☐</span><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 12.00px; font-kerning: none"> </span><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Los permisos de instalación están documentados.</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">☐</span><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 12.00px; font-kerning: none"> </span><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Los resultados de verificación tienen significados claros.</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">☐</span><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 12.00px; font-kerning: none"> </span><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">El comportamiento de repositorios y dependencias está documentado.</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">☐</span><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 12.00px; font-kerning: none"> </span><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Se han probado los fallos y las interrupciones.</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">☐</span><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 12.00px; font-kerning: none"> </span><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Se han revisado las dependencias sensibles para la seguridad.</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">☐</span><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 12.00px; font-kerning: none"> </span><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">La documentación coincide con la implementación real.</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">☐</span><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 12.00px; font-kerning: none"> </span><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Se publican las limitaciones de seguridad conocidas.</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">☐</span><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 12.00px; font-kerning: none"> </span><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Los cambios sensibles para la seguridad tienen pruebas de regresión.</span></li>
</ul>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Una lista de comprobación no demuestra seguridad por sí sola. Cada elemento completado debería estar respaldado por una revisión o evidencia de pruebas.</span></p>
<p style="margin: 0.0px 0.0px 14.9px 0.0px; font: 24.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'TimesNewRomanPS-BoldMT'; font-weight: bold; font-style: normal; font-size: 24.00px; font-kerning: none">18. Referencias</span></p>
<ul style="list-style-type: disc">
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; text-decoration: underline ; font-kerning: none; color: #0000ee; -webkit-text-stroke: 0px #0000ee"><a href="https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html">OWASP File Upload Cheat Sheet</a></span><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">: recomendaciones generales para validar archivos no confiables, limitar recursos y proteger el procesamiento de archivos. &lt;Cite refs={[“turn237034search0”]}/&gt;</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; text-decoration: underline ; font-kerning: none; color: #0000ee; -webkit-text-stroke: 0px #0000ee"><a href="https://owasp.org/www-project-web-security-testing-guide/">OWASP Web Security Testing Guide</a></span><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">: guía general para evaluar riesgos en sistemas que procesan archivos. &lt;Cite refs={[“turn237034search5”]}/&gt;</span></li>
</ul>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Estas referencias ofrecen orientación general de seguridad. No certifican Bacus-Pkg ni demuestran que un control concreto esté implementado.</span></p>
<p style="margin: 0.0px 0.0px 14.9px 0.0px; font: 24.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'TimesNewRomanPS-BoldMT'; font-weight: bold; font-style: normal; font-size: 24.00px; font-kerning: none">19. Declaración final</span></p>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Bacus-Pkg debería adoptar una estrategia de defensa en profundidad: validar la estructura de los paquetes, comprobar la integridad cuando esté disponible, establecer la confianza en los editores mediante mecanismos documentados cuando existan, restringir los privilegios de instalación y probar los casos de fallo.</span></p>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Ninguna comprobación aislada puede garantizar que un software sea seguro.</span></p>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">El proyecto debe diferenciar claramente entre funciones implementadas, funciones probadas, características planificadas y limitaciones. La documentación de seguridad debe actualizarse cuando cambie el comportamiento de la implementación.</span></p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 12.0px 'Times New Roman'; color: #808080; -webkit-text-stroke: #808080; min-height: 13.8px"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 12.00px; font-kerning: none"></span><br></p>
<p style="margin: 0.0px 0.0px 14.9px 0.0px; font: 24.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'TimesNewRomanPS-BoldMT'; font-weight: bold; font-style: normal; font-size: 24.00px; font-kerning: none">Historial del documento</span></p>
<ul style="list-style-type: disc">
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'TimesNewRomanPS-BoldMT'; font-weight: bold; font-style: normal; font-size: 20.00px; font-kerning: none">Borrador inicial:</span><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none"> establece los principios de seguridad, las amenazas relevantes y la distinción entre capacidades verificadas y propuestas.</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'TimesNewRomanPS-BoldMT'; font-weight: bold; font-style: normal; font-size: 20.00px; font-kerning: none">Initial draft:</span><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none"> establishes security principles, relevant threats, and the distinction between verified capabilities and proposals.</span></li>
</ul>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Las futuras revisiones deberían registrar la versión del documento, la fecha, los cambios, su impacto en la compatibilidad y el estado de aprobación.</span></p>
<br class="Apple-interchange-newline">Security / Seguridad

Bacus-Pkg — Security Model and Best Practices / Modelo de seguridad y buenas prácticas

* Project: Bacus-Pkg
* Repository: https://github.com/ciberspar/Bacus-pkg
* Languages: English and Spanish
* Scope: Package handling, verification, installation, updates, and secure development
* Status: Security documentation draft
* Implementation status: Individual security capabilities must be verified against the current source code and tested releases.

Important: This page documents security principles and proposed safeguards. It does not certify that Bacus-Pkg currently implements every control described here.

⸻

Part I — English

1. Purpose and scope

Security is an essential part of a package manager. Bacus-Pkg is intended to handle packages, including its native .bp format, while supporting package inspection, verification, conversion, and installation.

This page establishes security terminology, identifies relevant risks, and describes recommended safeguards for the project.

It covers:

* Package validation and integrity.
* Package authenticity and publisher trust.
* Safe parsing and extraction.
* Installation permissions.
* Repository and update security.
* Dependency risks.
* Security testing and incident reporting.
* Proposed future security capabilities.

This document does not claim that all listed controls are implemented in the current release.

2. Implementation status

The following table separates project intentions from verified implementation details.

Capability	Status in this document
Native .bp package format	Project goal; exact format requires source verification
verify command	Intended command; exact checks require source verification
Package installation	Intended functionality; safety controls require testing
Package conversion	Intended functionality; supported formats require verification
Bacus Protector	Implementation and capabilities not verified
Digital signatures	Not established
Malware scanning	Not established
Sandboxing or runtime isolation	Not established
Trusted repository authentication	Not established
Automatic security updates	Not established
Security audit logs	Not established

A feature must not be described as available merely because it appears in a roadmap, help page, module name, or design proposal.

Before claiming a security feature is implemented, maintainers should identify its code, document its behavior, and provide relevant test evidence.

3. Security terminology

Security features solve different problems and should not be treated as interchangeable.

3.1 Structural validation

Checks whether a package follows the supported container and metadata rules.

Structural validation may detect malformed or incomplete packages. It does not establish that their application code is safe.

3.2 Integrity

Checks whether package content matches expected integrity information.

An integrity check can help detect corruption or modification, but its protection depends on how the expected value is obtained and protected.

3.3 Authenticity

Checks whether a package can be associated with a trusted publisher or signing identity.

Authenticity requires a trustworthy verification mechanism and a defined trust model. A package name or repository URL alone is not proof of publisher identity.

3.4 Malware detection

Attempts to identify known or suspected malicious content through a separate analysis mechanism.

No detection method can guarantee that all malicious software will be identified.

3.5 Sandboxing

Restricts what an application can access or change while it runs.

A sandbox is not the same as validating a package, and it is not established as a Bacus-Pkg feature by this document.

3.6 Security policy

Defines which packages and operations are allowed under specified conditions.

A security policy may consider package origin, integrity, authenticity, platform compatibility, permissions, and user approval.

⸻

4. Threat model

A package manager processes data that may come from outside the user’s trusted environment. Its design should therefore consider malicious, malformed, or unexpected inputs.

4.1 Assets to protect

Bacus-Pkg should aim to protect:

* User documents and personal files.
* System configuration.
* Installed applications.
* Package databases and installation records.
* Repository credentials and trust information.
* System availability and storage capacity.
* The integrity of package-manager operations.

4.2 Trust boundaries

Important trust boundaries include:

1. The user and the package manager.
2. The package manager and an external package source.
3. The package parser and untrusted package data.
4. The installer and the target filesystem.
5. The package manager and native operating-system tools.
6. An application and the privileges granted to it.

Each boundary requires explicit validation and permission rules.

4.3 Threat categories

Threat	Potential impact	Recommended defense
Malformed package	Parser failure or unexpected behavior	Strict parsing and negative tests
Path traversal	Writing outside the intended directory	Normalized path validation
Oversized package	Excessive memory or storage use	Input and resource limits
Modified package	Installation of altered content	Integrity verification
Untrusted publisher	Installation of unwanted software	Trust policy and authenticity checks
Dependency confusion	Installing an unintended dependency	Explicit source and version policies
Privilege misuse	Unauthorized system changes	Least privilege and confirmation
Interrupted installation	Inconsistent application state	Transactional operations or recovery
Compromised repository	Distribution of untrusted packages	Repository authentication and incident procedures
Vulnerable application	Harmful runtime behavior	Updates, review, and operating-system protections

These are general risks relevant to package managers. Their presence does not imply that Bacus-Pkg has been tested against each one.

5. Package verification

The verify command is intended to validate supported packages. Its exact behavior must be established from the current implementation.

5.1 Recommended verification stages

A future robust verifier should consider the following stages:

1. Check whether the input file exists and can be read.
2. Identify a supported package-format version.
3. Validate container boundaries and metadata structure.
4. Reject malformed or ambiguous entries.
5. Validate file paths and declared sizes.
6. Check required metadata.
7. Verify integrity information, if the format supports it.
8. Verify signatures, if an implemented and trusted signature system exists.
9. Report unsupported features and failed checks clearly.
10. Return an appropriate result that automation can interpret.

These are recommendations, not a description of confirmed behavior in the current verify module.

5.2 Verification outcomes

A future implementation should distinguish outcomes such as:

* Valid structure.
* Invalid structure.
* Integrity verified.
* Integrity check failed.
* Trusted signature verified.
* Signature invalid.
* Signature absent.
* Signature verification unavailable.
* Unsupported format version.

A single message such as “safe” is too broad unless its meaning is precisely defined.

5.3 Verification is not a safety guarantee

Even if a package passes all implemented checks, it may still contain harmful application behavior.

Users should review the package source and origin, consider its requested permissions, and evaluate whether it is appropriate for the target system.

6. Package integrity and digital signatures

6.1 Integrity checks

A future BP specification should define whether package integrity is supported and, if so:

* Which content is covered.
* Which algorithm is used.
* How expected values are stored or obtained.
* How metadata and payload changes are detected.
* How failures are reported.

Current status: This document does not establish a specific hash algorithm or confirm that the current implementation performs all these checks.

6.2 Digital signatures

Digital signatures could help establish that package content was signed by a holder of a particular signing key.

A complete signature system requires more than a signature field. It needs documented rules for:

* The signed data.
* Signature algorithms and accepted parameters.
* Public-key representation.
* Publisher identity and trust establishment.
* Key rotation and revocation.
* Unsupported or invalid signatures.
* Trust-store protection.

Current status: Digital-signature support is not verified here and must not be advertised as implemented without evidence.

6.3 Checksums versus signatures

A checksum can help detect changes only when the expected checksum is obtained through a trustworthy process.

An attacker who can replace both a package and its unauthenticated checksum may be able to replace both values.

A verified signature can provide stronger publisher-authentication properties, but only when the key and verification process are trusted.

7. Safe package parsing and extraction

Package parsing and extraction should treat package data as untrusted input.

7.1 Path validation

An extractor should ensure that package entries remain inside the designated destination directory.

The specification and implementation should address:

* Absolute paths.
* Parent-directory traversal.
* Platform-specific path separators.
* Duplicate paths.
* Case-insensitive collisions.
* Symbolic links.
* Reserved filenames.
* Unexpected file types.
* Unsafe permission changes.

Validation should account for the normalized destination path and the behavior of the target filesystem.

7.2 Resource limits

A future implementation should consider limits for:

* Total package size.
* Number of entries.
* Individual file size.
* Total extracted size.
* Metadata size.
* Path length.
* Parsing time and memory use.

These controls can help prevent malformed or deliberately excessive inputs from exhausting system resources.

The appropriate limits may depend on the platform and the use case.

7.3 Safe failure

If parsing or extraction fails, the implementation should avoid leaving a partially installed application in a state that appears successful.

Where possible, it should use staging directories, verify the planned changes, and implement reliable cleanup or recovery.

7.4 No implicit execution

Inspecting or verifying a package should not require executing its payload.

Installation and execution are separate operations and should have distinct permission and confirmation rules.

8. Installation permissions

The principle of least privilege means granting only the access required for a specific operation.

8.1 User-level installation

Where supported, installing into a user-controlled location may reduce the need for administrator privileges.

This does not eliminate risks to the user’s files or account.

8.2 System-level installation

Operations that modify protected system locations may require elevated privileges.

Before performing such operations, an installer should clearly identify the intended changes and explain why additional privileges are required.

8.3 Confirmation and transparency

A robust installer should provide a readable summary of:

* Files to be created, replaced, or removed.
* Dependencies to be installed.
* Permissions required.
* Configuration changes.
* Operations requiring elevated access.

The user should be able to review the plan before irreversible or privileged changes are made, where the platform permits it.

8.4 Uninstall behavior

Removal should use installation records rather than indiscriminately deleting files based on a package name.

It should avoid deleting user-created documents, unrelated files, or resources shared with other applications.

9. Repository security

Package repositories are part of the software supply chain.

A repository may provide package files, metadata, version information, and dependency information. The trustworthiness of these materials matters.

9.1 Recommended repository controls

A future repository implementation should consider:

* Clearly identifying repository sources.
* Validating downloaded metadata.
* Authenticating repository information where supported.
* Defining how package versions are selected.
* Protecting credentials.
* Handling redirects and download failures safely.
* Detecting incomplete downloads.
* Preventing untrusted metadata from silently overriding trusted sources.
* Providing a documented way to remove or disable a source.

9.2 Repository trust

A repository URL is not, by itself, a guarantee that all packages from that source are safe.

Users should understand which sources they have enabled and what authority each source has.

9.3 Current implementation status

This page does not establish that Bacus-Pkg currently has authenticated repositories, signed repository metadata, a trust store, or automatic repository security checks.

These capabilities must be verified in the source code before being documented as available.

10. Dependency security

Dependencies can introduce vulnerabilities or unintended software into an installation.

A robust dependency system should define:

* Package identity rules.
* Version constraints.
* Source selection.
* Conflict handling.
* Missing dependency behavior.
* Dependency cycles.
* Optional dependencies, if supported.
* Whether dependency changes require confirmation.

A package should not silently substitute a similarly named package from an unexpected source.

Dependency declarations also do not prove that a dependency is safe or that its stated version is correct.

Automatic dependency resolution is a separate capability that must be implemented and tested.

11. Updates and rollback

Updates can fix vulnerabilities, but they can also introduce regressions or unwanted changes.

A future update mechanism should consider:

* Showing the packages and versions to be changed.
* Validating update metadata.
* Checking compatibility and dependencies.
* Handling interrupted downloads.
* Avoiding incomplete installation records.
* Recording successful changes.
* Explaining when rollback is possible and when it is not.
* Distinguishing application updates from operating-system updates and driver updates.

Rollback must not be promised unless the implementation has a tested recovery mechanism.

Current status: The actual behavior of update and upgrade, including any operating-system or driver integration, must be verified separately.

12. Bacus Protector

Bacus Protector has been discussed as a possible security-related component of Bacus-Pkg.

However, this page does not establish that a working implementation exists or specify its current capabilities.

Before documenting Bacus Protector as an available feature, maintainers should establish:

1. Where its source code lives.
2. Which operations it performs.
3. Whether it validates packages, checks integrity, scans content, or performs another defined task.
4. Which threats it can and cannot address.
5. How its results are reported.
6. How it is tested.
7. Whether installation depends on an external service or database.
8. Its performance and resource requirements.

A future component could provide one or more security checks, but its name alone does not demonstrate malware detection, digital-signature support, sandboxing, or any other specific capability.

13. Malware scanning and sandboxing

13.1 Malware scanning

Malware scanning is a separate capability that attempts to identify known or suspected harmful content.

If introduced, Bacus-Pkg should document:

* Which scanner or engine is used.
* Whether detection is local or relies on an external service.
* How signatures or detection databases are updated.
* What data is sent to external services, if any.
* How false positives and missed detections are handled.
* What happens when scanning is unavailable.

No scanning engine or detection guarantee is established by this page.

13.2 Sandboxing

A sandbox can restrict an application’s access to files, devices, processes, and network resources.

A reliable sandbox requires platform-specific isolation mechanisms, a defined policy, and tests showing which boundaries are enforced.

Current status: This document does not claim that Bacus-Pkg executes applications in a sandbox.

13.3 External scanning services

Sending package contents or identifiers to an external scanning service may expose information about private software or development activity.

Any future integration should disclose what is transmitted and require an appropriate privacy and consent model.

14. Logs and privacy

Security-related logs can help users diagnose failures, but logs should not expose secrets unnecessarily.

A future implementation should consider recording:

* Operation type.
* Timestamp.
* Package identifier and version, when available.
* Verification result.
* Failure category.
* Changes successfully applied.

Logs should avoid storing passwords, access tokens, private keys, and other secrets.

The project should define log locations, retention behavior, and whether users can disable or clear logs.

Current status: This page does not confirm that Bacus-Pkg currently implements a security audit log.

15. Security testing

Security claims should be backed by repeatable tests.

A recommended test plan includes:

Test category	Objective
Malformed packages	Confirm invalid inputs are rejected safely
Truncated files	Confirm incomplete inputs do not cause unsafe behavior
Path handling	Confirm extraction cannot escape its destination
Duplicate entries	Confirm ambiguous package contents are handled safely
Resource limits	Confirm oversized inputs are bounded
Integrity checks	Confirm altered content is detected where integrity checking exists
Signature checks	Confirm valid, invalid, and unsupported signatures are distinguished if implemented
Permission handling	Confirm privileged operations require appropriate authorization
Interrupted operations	Confirm failure recovery does not falsely report success
Compatibility	Confirm unsupported formats and platforms are reported accurately

These are recommended tests, not claims that the current repository already contains them.

Testing should use disposable files and isolated test environments. Security testing should not be performed against systems or data without authorization.

16. Reporting a security issue

When reporting a potential vulnerability, include:

* The Bacus-Pkg version or commit.
* The affected module or command.
* The operating system and environment.
* A concise description of the impact.
* The minimum steps needed to reproduce the issue safely.
* Relevant error messages and logs, with secrets removed.

Do not include passwords, tokens, private keys, or other confidential information in a public report.

For potentially serious vulnerabilities, maintainers should provide a responsible reporting channel and coordinate a fix before publishing details that could put users at risk.

17. Security release checklist

Before releasing a version, maintainers should review the following checklist.

* [ ]	Package parsing rejects malformed input.
* [ ]	Path handling prevents writes outside the intended destination.
* [ ]	Resource limits are defined and tested.
* [ ]	Installation permissions are documented.
* [ ]	Verification results have clear meanings.
* [ ]	Repository and dependency behavior is documented.
* [ ]	Failure and interruption handling has been tested.
* [ ]	Security-sensitive dependencies have been reviewed.
* [ ]	Documentation matches the actual implementation.
* [ ]	Known security limitations are published.
* [ ]	Security-related changes have regression tests.

A checklist is not proof of security by itself. Each completed item should be supported by review or test evidence.

18. References

* [OWASP File Upload Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html) — general guidance for validating untrusted files, limiting resource use, and protecting file processing.
* [OWASP Web Security Testing Guide: Testing for Malicious Files](https://owasp.org/www-project-web-security-testing-guide/) — guidance on assessing risks in file-processing systems.

These references provide general security guidance. They do not certify Bacus-Pkg or establish that any particular security control is implemented.

19. Final statement

Bacus-Pkg should adopt a defense-in-depth approach: validate package structure, check integrity where supported, establish publisher trust through a documented mechanism where available, restrict installation privileges, and test failure paths.

No single check can guarantee that software is safe.

The project must distinguish clearly between implemented capabilities, tested capabilities, planned features, and limitations. Security documentation should be updated whenever implementation behavior changes.

⸻

Parte II — Español

1. Propósito y alcance

La seguridad es una parte esencial de cualquier gestor de paquetes. Bacus-Pkg pretende gestionar paquetes, incluido su formato nativo .bp, y ofrecer operaciones de inspección, verificación, conversión e instalación.

Esta página establece la terminología de seguridad, identifica riesgos relevantes y describe las protecciones recomendadas para el proyecto.

Incluye:

* Validación e integridad de paquetes.
* Autenticidad y confianza en los editores.
* Análisis y extracción segura.
* Permisos de instalación.
* Seguridad de repositorios y actualizaciones.
* Riesgos de dependencias.
* Pruebas e informes de incidentes.
* Propuestas para futuras capacidades de seguridad.

Este documento no afirma que todos los controles descritos estén implementados en la versión actual.

2. Estado de implementación

La siguiente tabla separa los objetivos del proyecto de los detalles de implementación verificados.

Capacidad	Estado en este documento
Formato nativo .bp	Objetivo del proyecto; la estructura exacta requiere verificar el código
Comando verify	Comando previsto; las comprobaciones exactas requieren verificación
Instalación de paquetes	Funcionalidad prevista; los controles de seguridad deben probarse
Conversión de paquetes	Funcionalidad prevista; los formatos admitidos deben comprobarse
Bacus Protector	Implementación y capacidades no verificadas
Firmas digitales	No establecido
Análisis de malware	No establecido
Aislamiento o sandbox	No establecido
Autenticación de repositorios confiables	No establecido
Actualizaciones de seguridad automáticas	No establecido
Registros de auditoría de seguridad	No establecido

Una función no debe describirse como disponible solo porque aparezca en una hoja de ruta, página de ayuda, nombre de módulo o propuesta de diseño.

Antes de afirmar que una función de seguridad está implementada, los responsables deben identificar su código, documentar su comportamiento y aportar pruebas pertinentes.

3. Terminología de seguridad

Las funciones de seguridad resuelven problemas diferentes y no deben tratarse como equivalentes.

3.1 Validación estructural

Comprueba si un paquete cumple las reglas admitidas para el contenedor y los metadatos.

La validación estructural puede detectar paquetes incompletos o malformados. No demuestra que el código de la aplicación sea seguro.

3.2 Integridad

Comprueba si el contenido del paquete coincide con la información de integridad esperada.

Puede ayudar a detectar corrupción o modificaciones, pero su protección depende de cómo se obtiene y protege el valor esperado.

3.3 Autenticidad

Comprueba si un paquete puede asociarse con un editor o una identidad de firma confiable.

La autenticidad requiere un mecanismo de verificación confiable y un modelo de confianza definido. El nombre del paquete o la URL de un repositorio no prueban por sí solos la identidad del editor.

3.4 Detección de malware

Intenta identificar contenido malicioso conocido o sospechoso mediante un mecanismo de análisis independiente.

Ningún método de detección puede garantizar que se identifique todo el software malicioso.

3.5 Aislamiento o sandbox

Restringe aquello a lo que una aplicación puede acceder o que puede modificar mientras se ejecuta.

Un sandbox no equivale a validar un paquete y este documento no establece que sea una función de Bacus-Pkg.

3.6 Política de seguridad

Define qué paquetes y operaciones se permiten bajo determinadas condiciones.

Una política puede considerar el origen, la integridad, la autenticidad, la compatibilidad, los permisos y la aprobación del usuario.

⸻

4. Modelo de amenazas

Un gestor de paquetes procesa datos que pueden proceder de fuera del entorno confiable del usuario. Por ello, su diseño debe contemplar entradas maliciosas, malformadas o inesperadas.

4.1 Activos que deben protegerse

Bacus-Pkg debería intentar proteger:

* Documentos y archivos personales.
* Configuración del sistema.
* Aplicaciones instaladas.
* Bases de datos de paquetes y registros de instalación.
* Credenciales y datos de confianza de repositorios.
* Disponibilidad del sistema y espacio de almacenamiento.
* Integridad de las operaciones del gestor de paquetes.

4.2 Límites de confianza

Entre los límites de confianza importantes se encuentran:

1. El usuario y el gestor de paquetes.
2. El gestor de paquetes y una fuente externa.
3. El analizador y los datos no confiables del paquete.
4. El instalador y el sistema de archivos de destino.
5. El gestor de paquetes y las herramientas nativas del sistema operativo.
6. Una aplicación y los privilegios que recibe.

Cada límite necesita reglas explícitas de validación y permisos.

4.3 Categorías de amenazas

Amenaza	Impacto posible	Protección recomendada
Paquete malformado	Fallo del analizador o comportamiento inesperado	Análisis estricto y pruebas negativas
Escape de rutas	Escritura fuera del directorio previsto	Validación de rutas normalizadas
Paquete excesivo	Consumo excesivo de memoria o almacenamiento	Límites de entrada y recursos
Paquete modificado	Instalación de contenido alterado	Verificación de integridad
Editor no confiable	Instalación de software no deseado	Política de confianza y autenticidad
Confusión de dependencias	Instalación de una dependencia no deseada	Reglas explícitas de origen y versión
Uso indebido de privilegios	Cambios no autorizados en el sistema	Privilegios mínimos y confirmación
Instalación interrumpida	Estado incoherente de la aplicación	Operaciones transaccionales o recuperación
Repositorio comprometido	Distribución de paquetes no confiables	Autenticación del repositorio y procedimientos de incidentes
Aplicación vulnerable	Comportamiento dañino durante la ejecución	Actualizaciones, revisión y protecciones del sistema operativo

Son riesgos generales de los gestores de paquetes. Su inclusión no significa que Bacus-Pkg haya sido probado contra cada uno.

5. Verificación de paquetes

El comando verify está destinado a validar los paquetes admitidos. Su comportamiento exacto debe establecerse a partir de la implementación actual.

5.1 Etapas de verificación recomendadas

Un verificador futuro debería considerar estas etapas:

1. Comprobar que el archivo de entrada existe y puede leerse.
2. Identificar una versión admitida del formato.
3. Validar los límites del contenedor y la estructura de los metadatos.
4. Rechazar entradas malformadas o ambiguas.
5. Validar las rutas y los tamaños declarados.
6. Comprobar los metadatos obligatorios.
7. Verificar la integridad, si el formato la admite.
8. Verificar firmas, si existe un sistema implementado y confiable.
9. Informar claramente de las funciones no admitidas y las comprobaciones fallidas.
10. Devolver un resultado apropiado que puedan interpretar otras herramientas.

Estas son recomendaciones, no una descripción del comportamiento confirmado del módulo verify actual.

5.2 Resultados de verificación

Una implementación futura debería distinguir resultados como:

* Estructura válida.
* Estructura inválida.
* Integridad verificada.
* Fallo de integridad.
* Firma confiable verificada.
* Firma inválida.
* Firma ausente.
* Verificación de firmas no disponible.
* Versión del formato no compatible.

Un mensaje genérico como «seguro» es demasiado amplio si no se define exactamente qué significa.

5.3 La verificación no garantiza la seguridad

Aunque un paquete supere todas las comprobaciones implementadas, puede contener comportamientos dañinos.

Los usuarios deberían revisar su origen y contenido, considerar los permisos solicitados y evaluar si es apropiado para el sistema de destino.

6. Integridad y firmas digitales

6.1 Comprobaciones de integridad

Una futura especificación BP debería definir si admite comprobaciones de integridad y, en ese caso:

* Qué contenido se comprueba.
* Qué algoritmo se utiliza.
* Cómo se almacenan u obtienen los valores esperados.
* Cómo se detectan modificaciones en los metadatos y el contenido.
* Cómo se notifican los errores.

Estado actual: Este documento no establece un algoritmo hash concreto ni confirma que la implementación actual realice todas estas comprobaciones.

6.2 Firmas digitales

Las firmas digitales podrían ayudar a demostrar que el contenido fue firmado por quien posee una clave de firma determinada.

Un sistema completo requiere más que un campo de firma. Necesita reglas documentadas para:

* Los datos firmados.
* Los algoritmos y parámetros aceptados.
* La representación de las claves públicas.
* La identidad del editor y el establecimiento de confianza.
* La rotación y revocación de claves.
* Las firmas no admitidas o inválidas.
* La protección del almacén de confianza.

Estado actual: Este documento no verifica el soporte de firmas digitales y no debe anunciarse como implementado sin pruebas.

6.3 Diferencia entre checksums y firmas

Un checksum puede ayudar a detectar cambios solo cuando el valor esperado se obtiene mediante un proceso confiable.

Un atacante que pueda sustituir tanto un paquete como su checksum no autenticado podría sustituir ambos valores.

Una firma verificada puede proporcionar mejores garantías de autenticidad del editor, pero solo si se confía en la clave y en el proceso de verificación.

7. Análisis y extracción segura

El análisis y la extracción deben tratar los datos del paquete como entradas no confiables.

7.1 Validación de rutas

El extractor debería garantizar que las entradas permanezcan dentro del directorio de destino designado.

La especificación y la implementación deberían contemplar:

* Rutas absolutas.
* Intentos de subir a directorios superiores.
* Separadores específicos de cada plataforma.
* Rutas duplicadas.
* Colisiones en sistemas que no distinguen mayúsculas.
* Enlaces simbólicos.
* Nombres de archivo reservados.
* Tipos de archivo inesperados.
* Cambios de permisos inseguros.

La validación debería considerar la ruta de destino normalizada y el comportamiento del sistema de archivos de destino.

7.2 Límites de recursos

Una implementación futura debería considerar límites para:

* Tamaño total del paquete.
* Número de entradas.
* Tamaño individual de cada archivo.
* Tamaño total extraído.
* Tamaño de los metadatos.
* Longitud de las rutas.
* Tiempo y memoria de análisis.

Estos controles pueden ayudar a evitar que entradas malformadas o excesivas agoten los recursos del sistema.

Los límites adecuados pueden depender de la plataforma y del uso previsto.

7.3 Fallos seguros

Si falla el análisis o la extracción, la implementación debería evitar dejar una aplicación parcialmente instalada que parezca funcionar correctamente.

Cuando sea posible, debería utilizar directorios temporales de preparación, verificar los cambios previstos e implementar una limpieza o recuperación fiable.

7.4 Sin ejecución implícita

Inspeccionar o verificar un paquete no debería requerir ejecutar su contenido.

La instalación y la ejecución son operaciones distintas y deberían tener reglas propias de permisos y confirmación.

8. Permisos de instalación

El principio de privilegios mínimos consiste en conceder únicamente el acceso necesario para una operación específica.

8.1 Instalación para el usuario

Cuando sea compatible, instalar en una ubicación controlada por el usuario puede reducir la necesidad de privilegios de administrador.

Esto no elimina los riesgos para sus archivos o cuenta.

8.2 Instalación en el sistema

Las operaciones que modifican ubicaciones protegidas del sistema pueden requerir privilegios elevados.

Antes de realizarlas, el instalador debería identificar claramente los cambios previstos y explicar por qué necesita privilegios adicionales.

8.3 Confirmación y transparencia

Un instalador robusto debería mostrar un resumen legible de:

* Archivos que se crearán, reemplazarán o eliminarán.
* Dependencias que se instalarán.
* Permisos requeridos.
* Cambios de configuración.
* Operaciones que requieren acceso elevado.

Cuando la plataforma lo permita, el usuario debería poder revisar el plan antes de realizar cambios privilegiados o irreversibles.

8.4 Desinstalación

La eliminación debería utilizar los registros de instalación en lugar de borrar indiscriminadamente archivos por el nombre del paquete.

Debería evitar eliminar documentos creados por el usuario, archivos ajenos o recursos compartidos con otras aplicaciones.

9. Seguridad de repositorios

Los repositorios forman parte de la cadena de suministro de software.

Un repositorio puede proporcionar paquetes, metadatos, información de versiones y dependencias. La confiabilidad de estos materiales es importante.

9.1 Controles recomendados

Una futura implementación de repositorios debería considerar:

* Identificar claramente las fuentes.
* Validar los metadatos descargados.
* Autenticar la información del repositorio cuando sea posible.
* Definir cómo se seleccionan las versiones.
* Proteger las credenciales.
* Gestionar redirecciones y fallos de descarga de forma segura.
* Detectar descargas incompletas.
* Evitar que metadatos no confiables sustituyan silenciosamente a fuentes confiables.
* Proporcionar un mecanismo documentado para quitar o desactivar una fuente.

9.2 Confianza en los repositorios

La URL de un repositorio no garantiza por sí sola que todos sus paquetes sean seguros.

Los usuarios deberían saber qué fuentes han habilitado y qué autoridad tiene cada una.

9.3 Estado de la implementación actual

Esta página no establece que Bacus-Pkg disponga actualmente de repositorios autenticados, metadatos firmados, un almacén de confianza o comprobaciones automáticas de seguridad de repositorios.

Estas capacidades deben comprobarse en el código antes de documentarlas como disponibles.

10. Seguridad de dependencias

Las dependencias pueden introducir vulnerabilidades o software no deseado.

Un sistema robusto de dependencias debería definir:

* Reglas de identidad de paquetes.
* Restricciones de versión.
* Selección de fuentes.
* Gestión de conflictos.
* Comportamiento ante dependencias ausentes.
* Ciclos de dependencias.
* Dependencias opcionales, si están admitidas.
* Si los cambios de dependencias requieren confirmación.

Un paquete no debería sustituir silenciosamente una dependencia por otra de nombre parecido procedente de una fuente inesperada.

Las declaraciones de dependencias tampoco demuestran que una dependencia sea segura o que su versión declarada sea correcta.

La resolución automática de dependencias es una función independiente que debe implementarse y probarse.

11. Actualizaciones y recuperación

Las actualizaciones pueden corregir vulnerabilidades, pero también introducir regresiones o cambios no deseados.

Un futuro mecanismo de actualización debería considerar:

* Mostrar los paquetes y versiones que cambiarán.
* Validar los metadatos de actualización.
* Comprobar compatibilidad y dependencias.
* Gestionar descargas interrumpidas.
* Evitar registros de instalación incompletos.
* Registrar los cambios realizados correctamente.
* Explicar cuándo es posible volver a una versión anterior y cuándo no.
* Diferenciar actualizaciones de aplicaciones, sistema operativo y controladores.

No debe prometerse una reversión si no existe un mecanismo de recuperación probado.

Estado actual: El comportamiento real de update y upgrade, incluidas las integraciones con el sistema operativo o los controladores, debe verificarse por separado.

12. Bacus Protector

Bacus Protector se ha planteado como posible componente de seguridad de Bacus-Pkg.

Sin embargo, esta página no establece que exista una implementación funcional ni especifica sus capacidades actuales.

Antes de documentarlo como función disponible, los responsables deberían determinar:

1. Dónde se encuentra su código.
2. Qué operaciones realiza.
3. Si valida paquetes, comprueba integridad, analiza contenido o realiza otra tarea definida.
4. Qué amenazas puede abordar y cuáles no.
5. Cómo presenta sus resultados.
6. Cómo se prueba.
7. Si depende de un servicio o base de datos externos.
8. Cuáles son sus requisitos de rendimiento y recursos.

Un futuro componente podría realizar una o varias comprobaciones de seguridad, pero su nombre no demuestra que detecte malware, admita firmas digitales, utilice aislamiento o disponga de otra capacidad específica.

13. Análisis de malware y aislamiento

13.1 Análisis de malware

El análisis de malware es una capacidad independiente que intenta identificar contenido dañino conocido o sospechoso.

Si se incorpora, Bacus-Pkg debería documentar:

* Qué motor o herramienta se utiliza.
* Si el análisis es local o depende de un servicio externo.
* Cómo se actualizan las firmas o bases de detección.
* Qué datos se envían a servicios externos, si los hay.
* Cómo se gestionan falsos positivos y detecciones fallidas.
* Qué ocurre cuando el análisis no está disponible.

Esta página no establece que exista un motor de análisis ni garantiza resultados de detección.

13.2 Aislamiento o sandbox

Un sandbox puede restringir el acceso de una aplicación a archivos, dispositivos, procesos y recursos de red.

Un aislamiento fiable requiere mecanismos específicos de la plataforma, una política definida y pruebas que demuestren qué límites se aplican.

Estado actual: Este documento no afirma que Bacus-Pkg ejecute aplicaciones en un sandbox.

13.3 Servicios externos de análisis

Enviar contenido o identificadores de paquetes a un servicio externo puede revelar información sobre software privado o actividad de desarrollo.

Cualquier integración futura debería informar de los datos transmitidos y contar con un modelo apropiado de privacidad y consentimiento.

14. Registros y privacidad

Los registros relacionados con la seguridad pueden ayudar a diagnosticar fallos, pero no deberían exponer secretos innecesariamente.

Una implementación futura debería considerar registrar:

* Tipo de operación.
* Fecha y hora.
* Identificador y versión del paquete, cuando estén disponibles.
* Resultado de la verificación.
* Categoría del fallo.
* Cambios aplicados correctamente.

Los registros deberían evitar contraseñas, tokens de acceso, claves privadas y otros secretos.

El proyecto debería definir la ubicación de los registros, su retención y si los usuarios pueden desactivarlos o borrarlos.

Estado actual: Esta página no confirma que Bacus-Pkg implemente actualmente registros de auditoría de seguridad.

15. Pruebas de seguridad

Las afirmaciones de seguridad deben respaldarse con pruebas reproducibles.

Un plan de pruebas recomendado incluye:

Categoría	Objetivo
Paquetes malformados	Confirmar que se rechacen de forma segura
Archivos truncados	Confirmar que las entradas incompletas no causen comportamiento inseguro
Gestión de rutas	Confirmar que la extracción no salga del destino
Entradas duplicadas	Confirmar que el contenido ambiguo se gestione de forma segura
Límites de recursos	Confirmar que las entradas excesivas estén limitadas
Integridad	Confirmar que se detecte contenido alterado cuando exista esta función
Firmas	Distinguir firmas válidas, inválidas y no compatibles, si está implementado
Permisos	Confirmar que las operaciones privilegiadas requieran autorización adecuada
Operaciones interrumpidas	Confirmar que la recuperación no declare un éxito falso
Compatibilidad	Confirmar que los formatos y plataformas no compatibles se indiquen correctamente

Son pruebas recomendadas, no una afirmación de que el repositorio actual ya las incluya.

Las pruebas deben utilizar archivos desechables y entornos de prueba aislados. Las pruebas de seguridad solo deben realizarse en sistemas y datos para los que se tenga autorización.

16. Informar de un problema de seguridad

Al informar de una posible vulnerabilidad, incluye:

* La versión o el commit de Bacus-Pkg.
* El módulo o comando afectado.
* El sistema operativo y entorno.
* Una descripción breve del impacto.
* Los pasos mínimos para reproducir el problema de forma segura.
* Los mensajes de error y registros relevantes, sin secretos.

No incluyas contraseñas, tokens, claves privadas ni otra información confidencial en un informe público.

Para vulnerabilidades potencialmente graves, los responsables deberían ofrecer un canal de comunicación responsable y coordinar una solución antes de publicar detalles que puedan poner en riesgo a los usuarios.

17. Lista de comprobación para lanzamientos

Antes de publicar una versión, los responsables deberían revisar esta lista.

* [ ]	El análisis de paquetes rechaza entradas malformadas.
* [ ]	La gestión de rutas impide escribir fuera del destino previsto.
* [ ]	Los límites de recursos están definidos y probados.
* [ ]	Los permisos de instalación están documentados.
* [ ]	Los resultados de verificación tienen significados claros.
* [ ]	El comportamiento de repositorios y dependencias está documentado.
* [ ]	Se han probado los fallos y las interrupciones.
* [ ]	Se han revisado las dependencias sensibles para la seguridad.
* [ ]	La documentación coincide con la implementación real.
* [ ]	Se publican las limitaciones de seguridad conocidas.
* [ ]	Los cambios sensibles para la seguridad tienen pruebas de regresión.

Una lista de comprobación no demuestra seguridad por sí sola. Cada elemento completado debería estar respaldado por una revisión o evidencia de pruebas.

18. Referencias

* [OWASP File Upload Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html): recomendaciones generales para validar archivos no confiables, limitar recursos y proteger el procesamiento de archivos. <Cite refs={[“turn237034search0”]}/>
* [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/): guía general para evaluar riesgos en sistemas que procesan archivos. <Cite refs={[“turn237034search5”]}/>

Estas referencias ofrecen orientación general de seguridad. No certifican Bacus-Pkg ni demuestran que un control concreto esté implementado.

19. Declaración final

Bacus-Pkg debería adoptar una estrategia de defensa en profundidad: validar la estructura de los paquetes, comprobar la integridad cuando esté disponible, establecer la confianza en los editores mediante mecanismos documentados cuando existan, restringir los privilegios de instalación y probar los casos de fallo.

Ninguna comprobación aislada puede garantizar que un software sea seguro.

El proyecto debe diferenciar claramente entre funciones implementadas, funciones probadas, características planificadas y limitaciones. La documentación de seguridad debe actualizarse cuando cambie el comportamiento de la implementación.

⸻

Historial del documento

* Borrador inicial: establece los principios de seguridad, las amenazas relevantes y la distinción entre capacidades verificadas y propuestas.
* Initial draft: establishes security principles, relevant threats, and the distinction between verified capabilities and proposals.

Las futuras revisiones deberían registrar la versión del documento, la fecha, los cambios, su impacto en la compatibilidad y el estado de aprobación.