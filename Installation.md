<p style="margin: 0.0px 0.0px 16.1px 0.0px; font: 24.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'TimesNewRomanPS-BoldMT'; font-weight: bold; font-style: normal; font-size: 24.00px; font-kerning: none">Installation / Instalación</span></p>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'TimesNewRomanPS-BoldMT'; font-weight: bold; font-style: normal; font-size: 20.00px; font-kerning: none">Bacus-Pkg — Installation Guide / Guía de instalación</span></p>
<ul style="list-style-type: disc">
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'TimesNewRomanPS-BoldMT'; font-weight: bold; font-style: normal; font-size: 20.00px; font-kerning: none">Project:</span><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none"> Bacus-Pkg</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; color: #0000ee; -webkit-text-stroke: #0000ee"><span style="font-family: 'TimesNewRomanPS-BoldMT'; font-weight: bold; font-style: normal; font-size: 20.00px; font-kerning: none; color: #000000; -webkit-text-stroke: 0px #000000">Repository:</span><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 12.00px; font-kerning: none; color: #000000; -webkit-text-stroke: 0px #000000"> <a href="https://github.com/ciberspar/Bacus-pkg"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; text-decoration: underline ; font-kerning: none; -webkit-text-stroke: 0px #0000ee">ciberspar/Bacus-pkg</span></a></span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'TimesNewRomanPS-BoldMT'; font-weight: bold; font-style: normal; font-size: 20.00px; font-kerning: none">Documentation languages:</span><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none"> English and Spanish</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'TimesNewRomanPS-BoldMT'; font-weight: bold; font-style: normal; font-size: 20.00px; font-kerning: none">Status:</span><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none"> Development — verify the instructions against the current source code before using them on a production system.</span></li>
</ul>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 12.0px 'Times New Roman'; color: #808080; -webkit-text-stroke: #808080; min-height: 13.8px"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 12.00px; font-kerning: none"></span><br></p>
<p style="margin: 0.0px 0.0px 14.9px 0.0px; font: 24.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'TimesNewRomanPS-BoldMT'; font-weight: bold; font-style: normal; font-size: 24.00px; font-kerning: none">1. Overview / Introducción</span></p>
<p style="margin: 0.0px 0.0px 14.0px 0.0px; font: 21.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'TimesNewRomanPS-BoldMT'; font-weight: bold; font-style: normal; font-size: 21.00px; font-kerning: none">English</span></p>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Bacus-Pkg is a modular package-management project designed to provide a common interface for package-related operations across different environments.</span></p>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">The project focuses on:</span></p>
<ul style="list-style-type: disc">
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Managing packages in the native </span><span style="font-family: 'Courier'; font-weight: normal; font-style: normal; font-size: 22.00px; font-kerning: none">.bp</span><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none"> format.</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Verifying packages before installation.</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Converting supported inputs into </span><span style="font-family: 'Courier'; font-weight: normal; font-style: normal; font-size: 22.00px; font-kerning: none">.bp</span><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none"> packages.</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Analyzing package compatibility through the bridge module.</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Providing maintainable command-line tools.</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Supporting different operating systems where the required functionality is implemented.</span></li>
</ul>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'TimesNewRomanPS-BoldMT'; font-weight: bold; font-style: normal; font-size: 20.00px; font-kerning: none">Important:</span><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none"> Cross-platform support depends on the actual operating system, available dependencies, permissions, and the implementation of each module. Not every feature is necessarily available on every platform.</span></p>
<p style="margin: 0.0px 0.0px 14.0px 0.0px; font: 21.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'TimesNewRomanPS-BoldMT'; font-weight: bold; font-style: normal; font-size: 21.00px; font-kerning: none">Español</span></p>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Bacus-Pkg es un proyecto modular de gestión de paquetes que busca ofrecer una interfaz común para las operaciones relacionadas con paquetes en distintos entornos.</span></p>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">El proyecto se centra en:</span></p>
<ul style="list-style-type: disc">
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Gestionar paquetes en formato nativo </span><span style="font-family: 'Courier'; font-weight: normal; font-style: normal; font-size: 22.00px; font-kerning: none">.bp</span><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">.</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Verificar los paquetes antes de instalarlos.</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Convertir entradas compatibles al formato </span><span style="font-family: 'Courier'; font-weight: normal; font-style: normal; font-size: 22.00px; font-kerning: none">.bp</span><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">.</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Analizar la compatibilidad mediante el módulo </span><span style="font-family: 'Courier'; font-weight: normal; font-style: normal; font-size: 22.00px; font-kerning: none">bridge</span><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">.</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Ofrecer herramientas de línea de comandos fáciles de mantener.</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Admitir diferentes sistemas operativos cuando la funcionalidad correspondiente esté implementada.</span></li>
</ul>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'TimesNewRomanPS-BoldMT'; font-weight: bold; font-style: normal; font-size: 20.00px; font-kerning: none">Importante:</span><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none"> La compatibilidad multiplataforma depende del sistema operativo, las dependencias disponibles, los permisos y la implementación de cada módulo. No todas las funciones tienen por qué estar disponibles en todas las plataformas.</span></p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 12.0px 'Times New Roman'; color: #808080; -webkit-text-stroke: #808080; min-height: 13.8px"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 12.00px; font-kerning: none"></span><br></p>
<p style="margin: 0.0px 0.0px 14.9px 0.0px; font: 24.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'TimesNewRomanPS-BoldMT'; font-weight: bold; font-style: normal; font-size: 24.00px; font-kerning: none">2. Before installing / Antes de instalar</span></p>
<p style="margin: 0.0px 0.0px 14.0px 0.0px; font: 21.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'TimesNewRomanPS-BoldMT'; font-weight: bold; font-style: normal; font-size: 21.00px; font-kerning: none">English</span></p>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Before installing or running Bacus-Pkg:</span></p>
<ol style="list-style-type: decimal">
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Open the official repository.</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Review the README and the current directory structure.</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Read the source code of the modules you intend to execute.</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Confirm which shell and external commands are required.</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Back up important data before testing installation or update operations.</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Use a disposable test environment whenever possible.</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Do not run installation scripts with administrator privileges unless the operation requires them and you understand their effects.</span></li>
</ol>
<p style="margin: 0.0px 0.0px 14.0px 0.0px; font: 21.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'TimesNewRomanPS-BoldMT'; font-weight: bold; font-style: normal; font-size: 21.00px; font-kerning: none">Español</span></p>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Antes de instalar o ejecutar Bacus-Pkg:</span></p>
<ol style="list-style-type: decimal">
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Abre el repositorio oficial.</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Revisa el README y la estructura actual de directorios.</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Lee el código fuente de los módulos que vayas a ejecutar.</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Comprueba qué intérprete de comandos y herramientas externas se necesitan.</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Haz una copia de seguridad antes de probar instalaciones o actualizaciones.</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Siempre que sea posible, utiliza un entorno de pruebas.</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">No ejecutes scripts con privilegios de administrador salvo que sean necesarios y comprendas sus efectos.</span></li>
</ol>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 12.0px 'Times New Roman'; color: #808080; -webkit-text-stroke: #808080; min-height: 13.8px"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 12.00px; font-kerning: none"></span><br></p>
<p style="margin: 0.0px 0.0px 14.9px 0.0px; font: 24.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'TimesNewRomanPS-BoldMT'; font-weight: bold; font-style: normal; font-size: 24.00px; font-kerning: none">3. Get the source code / Obtener el código fuente</span></p>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Repository / Repositorio:</span></p>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">https://github.com/ciberspar/Bacus-pkg</span></p>
<p style="margin: 0.0px 0.0px 14.0px 0.0px; font: 21.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'TimesNewRomanPS-BoldMT'; font-weight: bold; font-style: normal; font-size: 21.00px; font-kerning: none">Option A — Download from GitHub / Descargar desde GitHub</span></p>
<ol style="list-style-type: decimal">
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Open the repository.</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Select </span><span style="font-family: 'TimesNewRomanPS-BoldMT'; font-weight: bold; font-style: normal; font-size: 20.00px; font-kerning: none">Code</span><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">.</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Select </span><span style="font-family: 'TimesNewRomanPS-BoldMT'; font-weight: bold; font-style: normal; font-size: 20.00px; font-kerning: none">Download ZIP</span><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">.</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Extract the archive.</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Open the extracted directory in a terminal or compatible editor.</span></li>
</ol>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Esta opción permite revisar los archivos sin necesidad de utilizar Git desde la terminal.</span></p>
<p style="margin: 0.0px 0.0px 14.0px 0.0px; font: 21.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'TimesNewRomanPS-BoldMT'; font-weight: bold; font-style: normal; font-size: 21.00px; font-kerning: none">Option B — Clone the repository / Clonar el repositorio</span></p>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">If Git is installed, run:</span></p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 22.0px Courier; -webkit-text-stroke: #000000"><span style="font-family: 'Courier'; font-weight: normal; font-style: normal; font-size: 22.00px; font-kerning: none">git clone https://github.com/ciberspar/Bacus-pkg.git</span></p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 22.0px Courier; -webkit-text-stroke: #000000"><span style="font-family: 'Courier'; font-weight: normal; font-style: normal; font-size: 22.00px; font-kerning: none">cd Bacus-pkg</span></p>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Comprueba que estás en el directorio correcto:</span></p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 22.0px Courier; -webkit-text-stroke: #000000"><span style="font-family: 'Courier'; font-weight: normal; font-style: normal; font-size: 22.00px; font-kerning: none">pwd</span></p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 22.0px Courier; -webkit-text-stroke: #000000"><span style="font-family: 'Courier'; font-weight: normal; font-style: normal; font-size: 22.00px; font-kerning: none">ls</span></p>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">The exact directory and module names may change as the project evolves. Always compare these instructions with the current repository.</span></p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 12.0px 'Times New Roman'; color: #808080; -webkit-text-stroke: #808080; min-height: 13.8px"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 12.00px; font-kerning: none"></span><br></p>
<p style="margin: 0.0px 0.0px 14.9px 0.0px; font: 24.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'TimesNewRomanPS-BoldMT'; font-weight: bold; font-style: normal; font-size: 24.00px; font-kerning: none">4. Inspect the project / Inspeccionar el proyecto</span></p>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Before executing commands, identify the actual files in the checkout.</span></p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 22.0px Courier; -webkit-text-stroke: #000000"><span style="font-family: 'Courier'; font-weight: normal; font-style: normal; font-size: 22.00px; font-kerning: none">ls</span></p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 22.0px Courier; -webkit-text-stroke: #000000"><span style="font-family: 'Courier'; font-weight: normal; font-style: normal; font-size: 22.00px; font-kerning: none">ls bin</span></p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 22.0px Courier; -webkit-text-stroke: #000000"><span style="font-family: 'Courier'; font-weight: normal; font-style: normal; font-size: 22.00px; font-kerning: none">ls modules</span></p>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">If these directories exist, the project may contain a main command dispatcher and separate modules.</span></p>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Review the entry point before running it:</span></p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 22.0px Courier; -webkit-text-stroke: #000000"><span style="font-family: 'Courier'; font-weight: normal; font-style: normal; font-size: 22.00px; font-kerning: none">sed -n '1,240p' bin/bacusp</span></p>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Review individual modules as needed:</span></p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 22.0px Courier; -webkit-text-stroke: #000000"><span style="font-family: 'Courier'; font-weight: normal; font-style: normal; font-size: 22.00px; font-kerning: none">sed -n '1,240p' modules/verify.sh</span></p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 22.0px Courier; -webkit-text-stroke: #000000"><span style="font-family: 'Courier'; font-weight: normal; font-style: normal; font-size: 22.00px; font-kerning: none">sed -n '1,240p' modules/install.sh</span></p>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">If a file does not exist, do not assume the corresponding feature is implemented. Check the repository for its current name or implementation.</span></p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 12.0px 'Times New Roman'; color: #808080; -webkit-text-stroke: #808080; min-height: 13.8px"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 12.00px; font-kerning: none"></span><br></p>
<p style="margin: 0.0px 0.0px 14.9px 0.0px; font: 24.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'TimesNewRomanPS-BoldMT'; font-weight: bold; font-style: normal; font-size: 24.00px; font-kerning: none">5. Check shell syntax / Comprobar la sintaxis</span></p>
<p style="margin: 0.0px 0.0px 14.0px 0.0px; font: 21.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'TimesNewRomanPS-BoldMT'; font-weight: bold; font-style: normal; font-size: 21.00px; font-kerning: none">English</span></p>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">If a POSIX-compatible shell is available, syntax checks can help identify certain errors without executing the scripts.</span></p>
<p style="margin: 0.0px 0.0px 14.0px 0.0px; font: 21.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'TimesNewRomanPS-BoldMT'; font-weight: bold; font-style: normal; font-size: 21.00px; font-kerning: none">Español</span></p>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Si tienes un intérprete compatible con POSIX, puedes revisar la sintaxis sin ejecutar las operaciones de los scripts.</span></p>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Check the main entry point:</span></p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 22.0px Courier; -webkit-text-stroke: #000000"><span style="font-family: 'Courier'; font-weight: normal; font-style: normal; font-size: 22.00px; font-kerning: none">sh -n bin/bacusp</span></p>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Check the shell modules:</span></p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 22.0px Courier; -webkit-text-stroke: #000000"><span style="font-family: 'Courier'; font-weight: normal; font-style: normal; font-size: 22.00px; font-kerning: none">find modules -type f -name '*.sh' -exec sh -n {} \;</span></p>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'TimesNewRomanPS-BoldMT'; font-weight: bold; font-style: normal; font-size: 20.00px; font-kerning: none">Limitations / Limitaciones:</span></p>
<ul style="list-style-type: disc">
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">A successful syntax check does not prove that a module works correctly.</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">It does not verify package authenticity or safety.</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">It does not guarantee compatibility with every operating system.</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">It does not test downloads, installations, permissions, or external commands.</span></li>
</ul>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 12.0px 'Times New Roman'; color: #808080; -webkit-text-stroke: #808080; min-height: 13.8px"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 12.00px; font-kerning: none"></span><br></p>
<p style="margin: 0.0px 0.0px 14.9px 0.0px; font: 24.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'TimesNewRomanPS-BoldMT'; font-weight: bold; font-style: normal; font-size: 24.00px; font-kerning: none">6. First run / Primera ejecución</span></p>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Do not assume that every version has the same command names or supported options.</span></p>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Inspect the command dispatcher and look for the implemented help command. If the current version supports it, try:</span></p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 22.0px Courier; -webkit-text-stroke: #000000"><span style="font-family: 'Courier'; font-weight: normal; font-style: normal; font-size: 22.00px; font-kerning: none">sh bin/bacusp help</span></p>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">If that does not work, review the dispatcher’s help and argument-handling logic rather than guessing additional commands.</span></p>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Only run commands that are actually implemented in the version you downloaded.</span></p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 12.0px 'Times New Roman'; color: #808080; -webkit-text-stroke: #808080; min-height: 13.8px"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 12.00px; font-kerning: none"></span><br></p>
<p style="margin: 0.0px 0.0px 14.9px 0.0px; font: 24.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'TimesNewRomanPS-BoldMT'; font-weight: bold; font-style: normal; font-size: 24.00px; font-kerning: none">7. Installation methods / Métodos de instalación</span></p>
<p style="margin: 0.0px 0.0px 14.0px 0.0px; font: 21.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'TimesNewRomanPS-BoldMT'; font-weight: bold; font-style: normal; font-size: 21.00px; font-kerning: none">Source checkout / Código fuente</span></p>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">A source checkout is useful for development, inspection, and testing. It does not necessarily install Bacus-Pkg system-wide.</span></p>
<p style="margin: 0.0px 0.0px 14.0px 0.0px; font: 21.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'TimesNewRomanPS-BoldMT'; font-weight: bold; font-style: normal; font-size: 21.00px; font-kerning: none">Native package / Paquete nativo</span></p>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">A future or release-specific native package may provide a more convenient installation process. Use only packages published by a source you trust and follow the instructions supplied with that release.</span></p>
<p style="margin: 0.0px 0.0px 19.2px 0.0px; font: 20.8px Courier; -webkit-text-stroke: #000000"><span style="font-family: 'Courier'; font-weight: bold; font-style: normal; font-size: 20.82px; font-kerning: none">.bp</span></p>
<p style="margin: 0.0px 0.0px 16.4px 0.0px; font: 16.4px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'TimesNewRomanPS-BoldMT'; font-weight: bold; font-style: normal; font-size: 16.43px; font-kerning: none">package / Paquete</span></p>
<p style="margin: 0.0px 0.0px 14.0px 0.0px; font: 15.2px Courier; -webkit-text-stroke: #000000"><span style="font-family: 'Courier'; font-weight: bold; font-style: normal; font-size: 15.21px; font-kerning: none">.bp</span></p>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Bacus-Pkg is intended to support its own </span><span style="font-family: 'Courier'; font-weight: normal; font-style: normal; font-size: 22.00px; font-kerning: none">.bp</span><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none"> package format. Before installing a </span><span style="font-family: 'Courier'; font-weight: normal; font-style: normal; font-size: 22.00px; font-kerning: none">.bp</span><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none"> file, confirm that the format specification and installer implementation agree on its structure.</span></p>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Do not assume that every file ending in </span><span style="font-family: 'Courier'; font-weight: normal; font-style: normal; font-size: 22.00px; font-kerning: none">.bp</span><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none"> is valid, safe, or compatible.</span></p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 12.0px 'Times New Roman'; color: #808080; -webkit-text-stroke: #808080; min-height: 13.8px"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 12.00px; font-kerning: none"></span><br></p>
<p style="margin: 0.0px 0.0px 14.9px 0.0px; font: 24.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'TimesNewRomanPS-BoldMT'; font-weight: bold; font-style: normal; font-size: 24.00px; font-kerning: none">8. Security recommendations / Recomendaciones de seguridad</span></p>
<ul style="list-style-type: disc">
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Review the source code before executing scripts.</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Verify packages using the verification implementation provided by the installed version.</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Prefer trusted package sources.</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Treat checksums as integrity checks, not proof that a package is trustworthy.</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Treat digital signatures as meaningful only when the signing key and verification process are trusted.</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Avoid running untrusted packages with elevated privileges.</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Keep backups before system-wide changes.</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Use a test environment to evaluate installation and update features.</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Never treat a successful verification command as a guarantee that software is harmless.</span></li>
</ul>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">La verificación de un paquete reduce ciertos riesgos, pero no garantiza que el contenido sea seguro.</span></p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 12.0px 'Times New Roman'; color: #808080; -webkit-text-stroke: #808080; min-height: 13.8px"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 12.00px; font-kerning: none"></span><br></p>
<p style="margin: 0.0px 0.0px 14.9px 0.0px; font: 24.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'TimesNewRomanPS-BoldMT'; font-weight: bold; font-style: normal; font-size: 24.00px; font-kerning: none">9. Troubleshooting / Solución de problemas</span></p>
<p style="margin: 0.0px 0.0px 16.4px 0.0px; font: 24.0px Courier; -webkit-text-stroke: #000000"><span style="font-family: 'Courier'; font-weight: bold; font-style: normal; font-size: 24.00px; font-kerning: none">sh: not found</span></p>
<p style="margin: 0.0px 0.0px 14.0px 0.0px; font: 21.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'TimesNewRomanPS-BoldMT'; font-weight: bold; font-style: normal; font-size: 21.00px; font-kerning: none">or an unavailable shell</span></p>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'TimesNewRomanPS-BoldMT'; font-weight: bold; font-style: normal; font-size: 20.00px; font-kerning: none">English:</span><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none"> Check which shells are installed and whether the selected environment supports the script’s syntax.</span></p>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'TimesNewRomanPS-BoldMT'; font-weight: bold; font-style: normal; font-size: 20.00px; font-kerning: none">Español:</span><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none"> Comprueba qué intérpretes están instalados y si el entorno admite la sintaxis utilizada por el script.</span></p>
<p style="margin: 0.0px 0.0px 16.4px 0.0px; font: 24.0px Courier; -webkit-text-stroke: #000000"><span style="font-family: 'Courier'; font-weight: bold; font-style: normal; font-size: 24.00px; font-kerning: none">Permission denied</span></p>
<p style="margin: 0.0px 0.0px 14.0px 0.0px; font: 21.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'TimesNewRomanPS-BoldMT'; font-weight: bold; font-style: normal; font-size: 21.00px; font-kerning: none">/ Permiso denegado</span></p>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Check file permissions and the current user’s access. Do not automatically solve this by running every command as administrator.</span></p>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Comprueba los permisos y el acceso del usuario actual. No soluciones automáticamente el problema ejecutando todo como administrador.</span></p>
<p style="margin: 0.0px 0.0px 14.0px 0.0px; font: 21.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'TimesNewRomanPS-BoldMT'; font-weight: bold; font-style: normal; font-size: 21.00px; font-kerning: none">Command not found / Comando desconocido</span></p>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">The command may not be implemented, may have a different name, or may not be registered in the dispatcher.</span></p>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">El comando puede no estar implementado, tener otro nombre o no estar registrado en el despachador.</span></p>
<p style="margin: 0.0px 0.0px 14.0px 0.0px; font: 21.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'TimesNewRomanPS-BoldMT'; font-weight: bold; font-style: normal; font-size: 21.00px; font-kerning: none">Syntax errors / Errores de sintaxis</span></p>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Run the appropriate syntax check and inspect the reported file and line. A syntax check alone cannot detect all runtime problems.</span></p>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Ejecuta la comprobación de sintaxis correspondiente y revisa el archivo y la línea indicados. Esta comprobación no detecta todos los problemas de ejecución.</span></p>
<p style="margin: 0.0px 0.0px 14.0px 0.0px; font: 21.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'TimesNewRomanPS-BoldMT'; font-weight: bold; font-style: normal; font-size: 21.00px; font-kerning: none">Package verification fails / Falla la verificación del paquete</span></p>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Do not bypass the verification failure simply to continue. Check the file, format version, metadata, integrity information, and verification rules.</span></p>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">No ignores el error para continuar sin más. Comprueba el archivo, la versión del formato, los metadatos, la información de integridad y las reglas de verificación.</span></p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 12.0px 'Times New Roman'; color: #808080; -webkit-text-stroke: #808080; min-height: 13.8px"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 12.00px; font-kerning: none"></span><br></p>
<p style="margin: 0.0px 0.0px 14.9px 0.0px; font: 24.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'TimesNewRomanPS-BoldMT'; font-weight: bold; font-style: normal; font-size: 24.00px; font-kerning: none">10. Platform compatibility / Compatibilidad de plataformas</span></p>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Compatibility must be documented per release and feature.</span></p>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">La compatibilidad debe documentarse por versión y por función.</span></p>

Environment / Entorno | What to check / Qué comprobar
-- | --
Debian and other Linux distributions | Shell, dependencies, permissions and native package integration
openSUSE | Available tools and package-manager integration
Termux | Android environment, available commands and storage permissions
a-Shell on iOS | Supported shell features and filesystem restrictions
Windows | Whether a compatible shell or a dedicated implementation is available
Other Unix-like systems | POSIX compatibility and available dependencies


<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Listing an environment here does not mean that every Bacus-Pkg feature has been tested or is supported there.</span></p>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Que un entorno aparezca en esta tabla no significa que todas las funciones de Bacus-Pkg estén probadas o sean compatibles con él.</span></p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 12.0px 'Times New Roman'; color: #808080; -webkit-text-stroke: #808080; min-height: 13.8px"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 12.00px; font-kerning: none"></span><br></p>
<p style="margin: 0.0px 0.0px 14.9px 0.0px; font: 24.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'TimesNewRomanPS-BoldMT'; font-weight: bold; font-style: normal; font-size: 24.00px; font-kerning: none">11. Reporting installation issues / Informar de problemas</span></p>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">When reporting a problem, include:</span></p>
<ul style="list-style-type: disc">
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Operating system and version.</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Bacus-Pkg version or commit.</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">The command executed.</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">The exact error message.</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Relevant logs, with private information removed.</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">The expected result and the actual result.</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Whether the issue can be reproduced.</span></li>
</ul>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Al informar de un problema, incluye el sistema operativo y su versión, la versión de Bacus-Pkg, el comando ejecutado, el error exacto, los registros relevantes sin datos privados y los pasos para reproducirlo.</span></p>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Do not include passwords, access tokens, private keys, or other secrets in public reports.</span></p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 12.0px 'Times New Roman'; color: #808080; -webkit-text-stroke: #808080; min-height: 13.8px"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 12.00px; font-kerning: none"></span><br></p>
<p style="margin: 0.0px 0.0px 14.9px 0.0px; font: 24.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'TimesNewRomanPS-BoldMT'; font-weight: bold; font-style: normal; font-size: 24.00px; font-kerning: none">12. Related pages / Páginas relacionadas</span></p>
<ul style="list-style-type: disc">
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; color: #0000ee; -webkit-text-stroke: #0000ee"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; text-decoration: underline ; font-kerning: none">Home</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; color: #0000ee; -webkit-text-stroke: #0000ee"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; text-decoration: underline ; font-kerning: none">Commands</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; color: #0000ee; -webkit-text-stroke: #0000ee"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; text-decoration: underline ; font-kerning: none">BP Format</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; color: #0000ee; -webkit-text-stroke: #0000ee"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; text-decoration: underline ; font-kerning: none">Security</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; color: #0000ee; -webkit-text-stroke: #0000ee"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; text-decoration: underline ; font-kerning: none">Repositories and Updates</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; color: #0000ee; -webkit-text-stroke: #0000ee"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; text-decoration: underline ; font-kerning: none">Compatibility</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; color: #0000ee; -webkit-text-stroke: #0000ee"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; text-decoration: underline ; font-kerning: none">Troubleshooting</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; color: #0000ee; -webkit-text-stroke: #0000ee"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; text-decoration: underline ; font-kerning: none">Development</span></li>
</ul>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 12.0px 'Times New Roman'; color: #808080; -webkit-text-stroke: #808080; min-height: 13.8px"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 12.00px; font-kerning: none"></span><br></p>
<p style="margin: 0.0px 0.0px 14.9px 0.0px; font: 24.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'TimesNewRomanPS-BoldMT'; font-weight: bold; font-style: normal; font-size: 24.00px; font-kerning: none">13. Documentation status / Estado de la documentación</span></p>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">This page describes a cautious source-based installation and inspection workflow. Exact installation commands, supported flags, dependencies, and package capabilities must be confirmed against the current source code and tested releases.</span></p>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Esta página describe un procedimiento prudente para obtener e inspeccionar el código fuente. Los comandos exactos, las opciones, las dependencias y las funciones de los paquetes deben confirmarse con el código actual y con versiones probadas.</span></p>
<br class="Apple-interchange-newline">Installation / Instalación

Bacus-Pkg — Installation Guide / Guía de instalación

* Project: Bacus-Pkg
* Repository: [ciberspar/Bacus-pkg](https://github.com/ciberspar/Bacus-pkg)
* Documentation languages: English and Spanish
* Status: Development — verify the instructions against the current source code before using them on a production system.

⸻

1. Overview / Introducción

English

Bacus-Pkg is a modular package-management project designed to provide a common interface for package-related operations across different environments.

The project focuses on:

* Managing packages in the native .bp format.
* Verifying packages before installation.
* Converting supported inputs into .bp packages.
* Analyzing package compatibility through the bridge module.
* Providing maintainable command-line tools.
* Supporting different operating systems where the required functionality is implemented.

Important: Cross-platform support depends on the actual operating system, available dependencies, permissions, and the implementation of each module. Not every feature is necessarily available on every platform.

Español

Bacus-Pkg es un proyecto modular de gestión de paquetes que busca ofrecer una interfaz común para las operaciones relacionadas con paquetes en distintos entornos.

El proyecto se centra en:

* Gestionar paquetes en formato nativo .bp.
* Verificar los paquetes antes de instalarlos.
* Convertir entradas compatibles al formato .bp.
* Analizar la compatibilidad mediante el módulo bridge.
* Ofrecer herramientas de línea de comandos fáciles de mantener.
* Admitir diferentes sistemas operativos cuando la funcionalidad correspondiente esté implementada.

Importante: La compatibilidad multiplataforma depende del sistema operativo, las dependencias disponibles, los permisos y la implementación de cada módulo. No todas las funciones tienen por qué estar disponibles en todas las plataformas.

⸻

2. Before installing / Antes de instalar

English

Before installing or running Bacus-Pkg:

1. Open the official repository.
2. Review the README and the current directory structure.
3. Read the source code of the modules you intend to execute.
4. Confirm which shell and external commands are required.
5. Back up important data before testing installation or update operations.
6. Use a disposable test environment whenever possible.
7. Do not run installation scripts with administrator privileges unless the operation requires them and you understand their effects.

Español

Antes de instalar o ejecutar Bacus-Pkg:

1. Abre el repositorio oficial.
2. Revisa el README y la estructura actual de directorios.
3. Lee el código fuente de los módulos que vayas a ejecutar.
4. Comprueba qué intérprete de comandos y herramientas externas se necesitan.
5. Haz una copia de seguridad antes de probar instalaciones o actualizaciones.
6. Siempre que sea posible, utiliza un entorno de pruebas.
7. No ejecutes scripts con privilegios de administrador salvo que sean necesarios y comprendas sus efectos.

⸻

3. Get the source code / Obtener el código fuente

Repository / Repositorio:

https://github.com/ciberspar/Bacus-pkg

Option A — Download from GitHub / Descargar desde GitHub

1. Open the repository.
2. Select Code.
3. Select Download ZIP.
4. Extract the archive.
5. Open the extracted directory in a terminal or compatible editor.

Esta opción permite revisar los archivos sin necesidad de utilizar Git desde la terminal.

Option B — Clone the repository / Clonar el repositorio

If Git is installed, run:

git clone https://github.com/ciberspar/Bacus-pkg.git
cd Bacus-pkg

Comprueba que estás en el directorio correcto:

pwd
ls

The exact directory and module names may change as the project evolves. Always compare these instructions with the current repository.

⸻

4. Inspect the project / Inspeccionar el proyecto

Before executing commands, identify the actual files in the checkout.

ls
ls bin
ls modules

If these directories exist, the project may contain a main command dispatcher and separate modules.

Review the entry point before running it:

sed -n '1,240p' bin/bacusp

Review individual modules as needed:

sed -n '1,240p' modules/verify.sh
sed -n '1,240p' modules/install.sh

If a file does not exist, do not assume the corresponding feature is implemented. Check the repository for its current name or implementation.

⸻

5. Check shell syntax / Comprobar la sintaxis

English

If a POSIX-compatible shell is available, syntax checks can help identify certain errors without executing the scripts.

Español

Si tienes un intérprete compatible con POSIX, puedes revisar la sintaxis sin ejecutar las operaciones de los scripts.

Check the main entry point:

sh -n bin/bacusp

Check the shell modules:

find modules -type f -name '*.sh' -exec sh -n {} \;

Limitations / Limitaciones:

* A successful syntax check does not prove that a module works correctly.
* It does not verify package authenticity or safety.
* It does not guarantee compatibility with every operating system.
* It does not test downloads, installations, permissions, or external commands.

⸻

6. First run / Primera ejecución

Do not assume that every version has the same command names or supported options.

Inspect the command dispatcher and look for the implemented help command. If the current version supports it, try:

sh bin/bacusp help

If that does not work, review the dispatcher’s help and argument-handling logic rather than guessing additional commands.

Only run commands that are actually implemented in the version you downloaded.

⸻

7. Installation methods / Métodos de instalación

Source checkout / Código fuente

A source checkout is useful for development, inspection, and testing. It does not necessarily install Bacus-Pkg system-wide.

Native package / Paquete nativo

A future or release-specific native package may provide a more convenient installation process. Use only packages published by a source you trust and follow the instructions supplied with that release.

.bp package / Paquete .bp

Bacus-Pkg is intended to support its own .bp package format. Before installing a .bp file, confirm that the format specification and installer implementation agree on its structure.

Do not assume that every file ending in .bp is valid, safe, or compatible.

⸻

8. Security recommendations / Recomendaciones de seguridad

* Review the source code before executing scripts.
* Verify packages using the verification implementation provided by the installed version.
* Prefer trusted package sources.
* Treat checksums as integrity checks, not proof that a package is trustworthy.
* Treat digital signatures as meaningful only when the signing key and verification process are trusted.
* Avoid running untrusted packages with elevated privileges.
* Keep backups before system-wide changes.
* Use a test environment to evaluate installation and update features.
* Never treat a successful verification command as a guarantee that software is harmless.

La verificación de un paquete reduce ciertos riesgos, pero no garantiza que el contenido sea seguro.

⸻

9. Troubleshooting / Solución de problemas

sh: not found or an unavailable shell

English: Check which shells are installed and whether the selected environment supports the script’s syntax.

Español: Comprueba qué intérpretes están instalados y si el entorno admite la sintaxis utilizada por el script.

Permission denied / Permiso denegado

Check file permissions and the current user’s access. Do not automatically solve this by running every command as administrator.

Comprueba los permisos y el acceso del usuario actual. No soluciones automáticamente el problema ejecutando todo como administrador.

Command not found / Comando desconocido

The command may not be implemented, may have a different name, or may not be registered in the dispatcher.

El comando puede no estar implementado, tener otro nombre o no estar registrado en el despachador.

Syntax errors / Errores de sintaxis

Run the appropriate syntax check and inspect the reported file and line. A syntax check alone cannot detect all runtime problems.

Ejecuta la comprobación de sintaxis correspondiente y revisa el archivo y la línea indicados. Esta comprobación no detecta todos los problemas de ejecución.

Package verification fails / Falla la verificación del paquete

Do not bypass the verification failure simply to continue. Check the file, format version, metadata, integrity information, and verification rules.

No ignores el error para continuar sin más. Comprueba el archivo, la versión del formato, los metadatos, la información de integridad y las reglas de verificación.

⸻

10. Platform compatibility / Compatibilidad de plataformas

Compatibility must be documented per release and feature.

La compatibilidad debe documentarse por versión y por función.

Environment / Entorno	What to check / Qué comprobar
Debian and other Linux distributions	Shell, dependencies, permissions and native package integration
openSUSE	Available tools and package-manager integration
Termux	Android environment, available commands and storage permissions
a-Shell on iOS	Supported shell features and filesystem restrictions
Windows	Whether a compatible shell or a dedicated implementation is available
Other Unix-like systems	POSIX compatibility and available dependencies

Listing an environment here does not mean that every Bacus-Pkg feature has been tested or is supported there.

Que un entorno aparezca en esta tabla no significa que todas las funciones de Bacus-Pkg estén probadas o sean compatibles con él.

⸻

11. Reporting installation issues / Informar de problemas

When reporting a problem, include:

* Operating system and version.
* Bacus-Pkg version or commit.
* The command executed.
* The exact error message.
* Relevant logs, with private information removed.
* The expected result and the actual result.
* Whether the issue can be reproduced.

Al informar de un problema, incluye el sistema operativo y su versión, la versión de Bacus-Pkg, el comando ejecutado, el error exacto, los registros relevantes sin datos privados y los pasos para reproducirlo.

Do not include passwords, access tokens, private keys, or other secrets in public reports.

⸻

12. Related pages / Páginas relacionadas

* Home
* Commands
* BP Format
* Security
* Repositories and Updates
* Compatibility
* Troubleshooting
* Development

⸻

13. Documentation status / Estado de la documentación

This page describes a cautious source-based installation and inspection workflow. Exact installation commands, supported flags, dependencies, and package capabilities must be confirmed against the current source code and tested releases.

Esta página describe un procedimiento prudente para obtener e inspeccionar el código fuente. Los comandos exactos, las opciones, las dependencias y las funciones de los paquetes deben confirmarse con el código actual y con versiones probadas.<p style="margin: 0.0px 0.0px 16.1px 0.0px; font: 24.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'TimesNewRomanPS-BoldMT'; font-weight: bold; font-style: normal; font-size: 24.00px; font-kerning: none">Installation / Instalación</span></p>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'TimesNewRomanPS-BoldMT'; font-weight: bold; font-style: normal; font-size: 20.00px; font-kerning: none">Bacus-Pkg — Installation Guide / Guía de instalación</span></p>
<ul style="list-style-type: disc">
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'TimesNewRomanPS-BoldMT'; font-weight: bold; font-style: normal; font-size: 20.00px; font-kerning: none">Project:</span><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none"> Bacus-Pkg</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; color: #0000ee; -webkit-text-stroke: #0000ee"><span style="font-family: 'TimesNewRomanPS-BoldMT'; font-weight: bold; font-style: normal; font-size: 20.00px; font-kerning: none; color: #000000; -webkit-text-stroke: 0px #000000">Repository:</span><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 12.00px; font-kerning: none; color: #000000; -webkit-text-stroke: 0px #000000"> <a href="https://github.com/ciberspar/Bacus-pkg"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; text-decoration: underline ; font-kerning: none; -webkit-text-stroke: 0px #0000ee">ciberspar/Bacus-pkg</span></a></span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'TimesNewRomanPS-BoldMT'; font-weight: bold; font-style: normal; font-size: 20.00px; font-kerning: none">Documentation languages:</span><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none"> English and Spanish</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'TimesNewRomanPS-BoldMT'; font-weight: bold; font-style: normal; font-size: 20.00px; font-kerning: none">Status:</span><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none"> Development — verify the instructions against the current source code before using them on a production system.</span></li>
</ul>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 12.0px 'Times New Roman'; color: #808080; -webkit-text-stroke: #808080; min-height: 13.8px"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 12.00px; font-kerning: none"></span><br></p>
<p style="margin: 0.0px 0.0px 14.9px 0.0px; font: 24.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'TimesNewRomanPS-BoldMT'; font-weight: bold; font-style: normal; font-size: 24.00px; font-kerning: none">1. Overview / Introducción</span></p>
<p style="margin: 0.0px 0.0px 14.0px 0.0px; font: 21.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'TimesNewRomanPS-BoldMT'; font-weight: bold; font-style: normal; font-size: 21.00px; font-kerning: none">English</span></p>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Bacus-Pkg is a modular package-management project designed to provide a common interface for package-related operations across different environments.</span></p>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">The project focuses on:</span></p>
<ul style="list-style-type: disc">
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Managing packages in the native </span><span style="font-family: 'Courier'; font-weight: normal; font-style: normal; font-size: 22.00px; font-kerning: none">.bp</span><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none"> format.</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Verifying packages before installation.</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Converting supported inputs into </span><span style="font-family: 'Courier'; font-weight: normal; font-style: normal; font-size: 22.00px; font-kerning: none">.bp</span><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none"> packages.</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Analyzing package compatibility through the bridge module.</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Providing maintainable command-line tools.</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Supporting different operating systems where the required functionality is implemented.</span></li>
</ul>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'TimesNewRomanPS-BoldMT'; font-weight: bold; font-style: normal; font-size: 20.00px; font-kerning: none">Important:</span><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none"> Cross-platform support depends on the actual operating system, available dependencies, permissions, and the implementation of each module. Not every feature is necessarily available on every platform.</span></p>
<p style="margin: 0.0px 0.0px 14.0px 0.0px; font: 21.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'TimesNewRomanPS-BoldMT'; font-weight: bold; font-style: normal; font-size: 21.00px; font-kerning: none">Español</span></p>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Bacus-Pkg es un proyecto modular de gestión de paquetes que busca ofrecer una interfaz común para las operaciones relacionadas con paquetes en distintos entornos.</span></p>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">El proyecto se centra en:</span></p>
<ul style="list-style-type: disc">
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Gestionar paquetes en formato nativo </span><span style="font-family: 'Courier'; font-weight: normal; font-style: normal; font-size: 22.00px; font-kerning: none">.bp</span><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">.</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Verificar los paquetes antes de instalarlos.</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Convertir entradas compatibles al formato </span><span style="font-family: 'Courier'; font-weight: normal; font-style: normal; font-size: 22.00px; font-kerning: none">.bp</span><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">.</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Analizar la compatibilidad mediante el módulo </span><span style="font-family: 'Courier'; font-weight: normal; font-style: normal; font-size: 22.00px; font-kerning: none">bridge</span><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">.</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Ofrecer herramientas de línea de comandos fáciles de mantener.</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Admitir diferentes sistemas operativos cuando la funcionalidad correspondiente esté implementada.</span></li>
</ul>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'TimesNewRomanPS-BoldMT'; font-weight: bold; font-style: normal; font-size: 20.00px; font-kerning: none">Importante:</span><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none"> La compatibilidad multiplataforma depende del sistema operativo, las dependencias disponibles, los permisos y la implementación de cada módulo. No todas las funciones tienen por qué estar disponibles en todas las plataformas.</span></p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 12.0px 'Times New Roman'; color: #808080; -webkit-text-stroke: #808080; min-height: 13.8px"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 12.00px; font-kerning: none"></span><br></p>
<p style="margin: 0.0px 0.0px 14.9px 0.0px; font: 24.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'TimesNewRomanPS-BoldMT'; font-weight: bold; font-style: normal; font-size: 24.00px; font-kerning: none">2. Before installing / Antes de instalar</span></p>
<p style="margin: 0.0px 0.0px 14.0px 0.0px; font: 21.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'TimesNewRomanPS-BoldMT'; font-weight: bold; font-style: normal; font-size: 21.00px; font-kerning: none">English</span></p>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Before installing or running Bacus-Pkg:</span></p>
<ol style="list-style-type: decimal">
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Open the official repository.</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Review the README and the current directory structure.</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Read the source code of the modules you intend to execute.</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Confirm which shell and external commands are required.</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Back up important data before testing installation or update operations.</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Use a disposable test environment whenever possible.</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Do not run installation scripts with administrator privileges unless the operation requires them and you understand their effects.</span></li>
</ol>
<p style="margin: 0.0px 0.0px 14.0px 0.0px; font: 21.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'TimesNewRomanPS-BoldMT'; font-weight: bold; font-style: normal; font-size: 21.00px; font-kerning: none">Español</span></p>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Antes de instalar o ejecutar Bacus-Pkg:</span></p>
<ol style="list-style-type: decimal">
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Abre el repositorio oficial.</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Revisa el README y la estructura actual de directorios.</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Lee el código fuente de los módulos que vayas a ejecutar.</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Comprueba qué intérprete de comandos y herramientas externas se necesitan.</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Haz una copia de seguridad antes de probar instalaciones o actualizaciones.</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Siempre que sea posible, utiliza un entorno de pruebas.</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">No ejecutes scripts con privilegios de administrador salvo que sean necesarios y comprendas sus efectos.</span></li>
</ol>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 12.0px 'Times New Roman'; color: #808080; -webkit-text-stroke: #808080; min-height: 13.8px"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 12.00px; font-kerning: none"></span><br></p>
<p style="margin: 0.0px 0.0px 14.9px 0.0px; font: 24.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'TimesNewRomanPS-BoldMT'; font-weight: bold; font-style: normal; font-size: 24.00px; font-kerning: none">3. Get the source code / Obtener el código fuente</span></p>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Repository / Repositorio:</span></p>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">https://github.com/ciberspar/Bacus-pkg</span></p>
<p style="margin: 0.0px 0.0px 14.0px 0.0px; font: 21.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'TimesNewRomanPS-BoldMT'; font-weight: bold; font-style: normal; font-size: 21.00px; font-kerning: none">Option A — Download from GitHub / Descargar desde GitHub</span></p>
<ol style="list-style-type: decimal">
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Open the repository.</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Select </span><span style="font-family: 'TimesNewRomanPS-BoldMT'; font-weight: bold; font-style: normal; font-size: 20.00px; font-kerning: none">Code</span><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">.</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Select </span><span style="font-family: 'TimesNewRomanPS-BoldMT'; font-weight: bold; font-style: normal; font-size: 20.00px; font-kerning: none">Download ZIP</span><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">.</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Extract the archive.</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Open the extracted directory in a terminal or compatible editor.</span></li>
</ol>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Esta opción permite revisar los archivos sin necesidad de utilizar Git desde la terminal.</span></p>
<p style="margin: 0.0px 0.0px 14.0px 0.0px; font: 21.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'TimesNewRomanPS-BoldMT'; font-weight: bold; font-style: normal; font-size: 21.00px; font-kerning: none">Option B — Clone the repository / Clonar el repositorio</span></p>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">If Git is installed, run:</span></p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 22.0px Courier; -webkit-text-stroke: #000000"><span style="font-family: 'Courier'; font-weight: normal; font-style: normal; font-size: 22.00px; font-kerning: none">git clone https://github.com/ciberspar/Bacus-pkg.git</span></p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 22.0px Courier; -webkit-text-stroke: #000000"><span style="font-family: 'Courier'; font-weight: normal; font-style: normal; font-size: 22.00px; font-kerning: none">cd Bacus-pkg</span></p>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Comprueba que estás en el directorio correcto:</span></p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 22.0px Courier; -webkit-text-stroke: #000000"><span style="font-family: 'Courier'; font-weight: normal; font-style: normal; font-size: 22.00px; font-kerning: none">pwd</span></p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 22.0px Courier; -webkit-text-stroke: #000000"><span style="font-family: 'Courier'; font-weight: normal; font-style: normal; font-size: 22.00px; font-kerning: none">ls</span></p>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">The exact directory and module names may change as the project evolves. Always compare these instructions with the current repository.</span></p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 12.0px 'Times New Roman'; color: #808080; -webkit-text-stroke: #808080; min-height: 13.8px"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 12.00px; font-kerning: none"></span><br></p>
<p style="margin: 0.0px 0.0px 14.9px 0.0px; font: 24.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'TimesNewRomanPS-BoldMT'; font-weight: bold; font-style: normal; font-size: 24.00px; font-kerning: none">4. Inspect the project / Inspeccionar el proyecto</span></p>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Before executing commands, identify the actual files in the checkout.</span></p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 22.0px Courier; -webkit-text-stroke: #000000"><span style="font-family: 'Courier'; font-weight: normal; font-style: normal; font-size: 22.00px; font-kerning: none">ls</span></p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 22.0px Courier; -webkit-text-stroke: #000000"><span style="font-family: 'Courier'; font-weight: normal; font-style: normal; font-size: 22.00px; font-kerning: none">ls bin</span></p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 22.0px Courier; -webkit-text-stroke: #000000"><span style="font-family: 'Courier'; font-weight: normal; font-style: normal; font-size: 22.00px; font-kerning: none">ls modules</span></p>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">If these directories exist, the project may contain a main command dispatcher and separate modules.</span></p>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Review the entry point before running it:</span></p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 22.0px Courier; -webkit-text-stroke: #000000"><span style="font-family: 'Courier'; font-weight: normal; font-style: normal; font-size: 22.00px; font-kerning: none">sed -n '1,240p' bin/bacusp</span></p>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Review individual modules as needed:</span></p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 22.0px Courier; -webkit-text-stroke: #000000"><span style="font-family: 'Courier'; font-weight: normal; font-style: normal; font-size: 22.00px; font-kerning: none">sed -n '1,240p' modules/verify.sh</span></p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 22.0px Courier; -webkit-text-stroke: #000000"><span style="font-family: 'Courier'; font-weight: normal; font-style: normal; font-size: 22.00px; font-kerning: none">sed -n '1,240p' modules/install.sh</span></p>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">If a file does not exist, do not assume the corresponding feature is implemented. Check the repository for its current name or implementation.</span></p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 12.0px 'Times New Roman'; color: #808080; -webkit-text-stroke: #808080; min-height: 13.8px"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 12.00px; font-kerning: none"></span><br></p>
<p style="margin: 0.0px 0.0px 14.9px 0.0px; font: 24.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'TimesNewRomanPS-BoldMT'; font-weight: bold; font-style: normal; font-size: 24.00px; font-kerning: none">5. Check shell syntax / Comprobar la sintaxis</span></p>
<p style="margin: 0.0px 0.0px 14.0px 0.0px; font: 21.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'TimesNewRomanPS-BoldMT'; font-weight: bold; font-style: normal; font-size: 21.00px; font-kerning: none">English</span></p>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">If a POSIX-compatible shell is available, syntax checks can help identify certain errors without executing the scripts.</span></p>
<p style="margin: 0.0px 0.0px 14.0px 0.0px; font: 21.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'TimesNewRomanPS-BoldMT'; font-weight: bold; font-style: normal; font-size: 21.00px; font-kerning: none">Español</span></p>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Si tienes un intérprete compatible con POSIX, puedes revisar la sintaxis sin ejecutar las operaciones de los scripts.</span></p>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Check the main entry point:</span></p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 22.0px Courier; -webkit-text-stroke: #000000"><span style="font-family: 'Courier'; font-weight: normal; font-style: normal; font-size: 22.00px; font-kerning: none">sh -n bin/bacusp</span></p>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Check the shell modules:</span></p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 22.0px Courier; -webkit-text-stroke: #000000"><span style="font-family: 'Courier'; font-weight: normal; font-style: normal; font-size: 22.00px; font-kerning: none">find modules -type f -name '*.sh' -exec sh -n {} \;</span></p>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'TimesNewRomanPS-BoldMT'; font-weight: bold; font-style: normal; font-size: 20.00px; font-kerning: none">Limitations / Limitaciones:</span></p>
<ul style="list-style-type: disc">
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">A successful syntax check does not prove that a module works correctly.</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">It does not verify package authenticity or safety.</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">It does not guarantee compatibility with every operating system.</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">It does not test downloads, installations, permissions, or external commands.</span></li>
</ul>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 12.0px 'Times New Roman'; color: #808080; -webkit-text-stroke: #808080; min-height: 13.8px"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 12.00px; font-kerning: none"></span><br></p>
<p style="margin: 0.0px 0.0px 14.9px 0.0px; font: 24.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'TimesNewRomanPS-BoldMT'; font-weight: bold; font-style: normal; font-size: 24.00px; font-kerning: none">6. First run / Primera ejecución</span></p>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Do not assume that every version has the same command names or supported options.</span></p>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Inspect the command dispatcher and look for the implemented help command. If the current version supports it, try:</span></p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 22.0px Courier; -webkit-text-stroke: #000000"><span style="font-family: 'Courier'; font-weight: normal; font-style: normal; font-size: 22.00px; font-kerning: none">sh bin/bacusp help</span></p>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">If that does not work, review the dispatcher’s help and argument-handling logic rather than guessing additional commands.</span></p>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Only run commands that are actually implemented in the version you downloaded.</span></p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 12.0px 'Times New Roman'; color: #808080; -webkit-text-stroke: #808080; min-height: 13.8px"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 12.00px; font-kerning: none"></span><br></p>
<p style="margin: 0.0px 0.0px 14.9px 0.0px; font: 24.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'TimesNewRomanPS-BoldMT'; font-weight: bold; font-style: normal; font-size: 24.00px; font-kerning: none">7. Installation methods / Métodos de instalación</span></p>
<p style="margin: 0.0px 0.0px 14.0px 0.0px; font: 21.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'TimesNewRomanPS-BoldMT'; font-weight: bold; font-style: normal; font-size: 21.00px; font-kerning: none">Source checkout / Código fuente</span></p>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">A source checkout is useful for development, inspection, and testing. It does not necessarily install Bacus-Pkg system-wide.</span></p>
<p style="margin: 0.0px 0.0px 14.0px 0.0px; font: 21.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'TimesNewRomanPS-BoldMT'; font-weight: bold; font-style: normal; font-size: 21.00px; font-kerning: none">Native package / Paquete nativo</span></p>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">A future or release-specific native package may provide a more convenient installation process. Use only packages published by a source you trust and follow the instructions supplied with that release.</span></p>
<p style="margin: 0.0px 0.0px 19.2px 0.0px; font: 20.8px Courier; -webkit-text-stroke: #000000"><span style="font-family: 'Courier'; font-weight: bold; font-style: normal; font-size: 20.82px; font-kerning: none">.bp</span></p>
<p style="margin: 0.0px 0.0px 16.4px 0.0px; font: 16.4px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'TimesNewRomanPS-BoldMT'; font-weight: bold; font-style: normal; font-size: 16.43px; font-kerning: none">package / Paquete</span></p>
<p style="margin: 0.0px 0.0px 14.0px 0.0px; font: 15.2px Courier; -webkit-text-stroke: #000000"><span style="font-family: 'Courier'; font-weight: bold; font-style: normal; font-size: 15.21px; font-kerning: none">.bp</span></p>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Bacus-Pkg is intended to support its own </span><span style="font-family: 'Courier'; font-weight: normal; font-style: normal; font-size: 22.00px; font-kerning: none">.bp</span><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none"> package format. Before installing a </span><span style="font-family: 'Courier'; font-weight: normal; font-style: normal; font-size: 22.00px; font-kerning: none">.bp</span><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none"> file, confirm that the format specification and installer implementation agree on its structure.</span></p>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Do not assume that every file ending in </span><span style="font-family: 'Courier'; font-weight: normal; font-style: normal; font-size: 22.00px; font-kerning: none">.bp</span><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none"> is valid, safe, or compatible.</span></p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 12.0px 'Times New Roman'; color: #808080; -webkit-text-stroke: #808080; min-height: 13.8px"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 12.00px; font-kerning: none"></span><br></p>
<p style="margin: 0.0px 0.0px 14.9px 0.0px; font: 24.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'TimesNewRomanPS-BoldMT'; font-weight: bold; font-style: normal; font-size: 24.00px; font-kerning: none">8. Security recommendations / Recomendaciones de seguridad</span></p>
<ul style="list-style-type: disc">
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Review the source code before executing scripts.</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Verify packages using the verification implementation provided by the installed version.</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Prefer trusted package sources.</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Treat checksums as integrity checks, not proof that a package is trustworthy.</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Treat digital signatures as meaningful only when the signing key and verification process are trusted.</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Avoid running untrusted packages with elevated privileges.</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Keep backups before system-wide changes.</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Use a test environment to evaluate installation and update features.</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Never treat a successful verification command as a guarantee that software is harmless.</span></li>
</ul>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">La verificación de un paquete reduce ciertos riesgos, pero no garantiza que el contenido sea seguro.</span></p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 12.0px 'Times New Roman'; color: #808080; -webkit-text-stroke: #808080; min-height: 13.8px"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 12.00px; font-kerning: none"></span><br></p>
<p style="margin: 0.0px 0.0px 14.9px 0.0px; font: 24.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'TimesNewRomanPS-BoldMT'; font-weight: bold; font-style: normal; font-size: 24.00px; font-kerning: none">9. Troubleshooting / Solución de problemas</span></p>
<p style="margin: 0.0px 0.0px 16.4px 0.0px; font: 24.0px Courier; -webkit-text-stroke: #000000"><span style="font-family: 'Courier'; font-weight: bold; font-style: normal; font-size: 24.00px; font-kerning: none">sh: not found</span></p>
<p style="margin: 0.0px 0.0px 14.0px 0.0px; font: 21.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'TimesNewRomanPS-BoldMT'; font-weight: bold; font-style: normal; font-size: 21.00px; font-kerning: none">or an unavailable shell</span></p>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'TimesNewRomanPS-BoldMT'; font-weight: bold; font-style: normal; font-size: 20.00px; font-kerning: none">English:</span><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none"> Check which shells are installed and whether the selected environment supports the script’s syntax.</span></p>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'TimesNewRomanPS-BoldMT'; font-weight: bold; font-style: normal; font-size: 20.00px; font-kerning: none">Español:</span><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none"> Comprueba qué intérpretes están instalados y si el entorno admite la sintaxis utilizada por el script.</span></p>
<p style="margin: 0.0px 0.0px 16.4px 0.0px; font: 24.0px Courier; -webkit-text-stroke: #000000"><span style="font-family: 'Courier'; font-weight: bold; font-style: normal; font-size: 24.00px; font-kerning: none">Permission denied</span></p>
<p style="margin: 0.0px 0.0px 14.0px 0.0px; font: 21.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'TimesNewRomanPS-BoldMT'; font-weight: bold; font-style: normal; font-size: 21.00px; font-kerning: none">/ Permiso denegado</span></p>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Check file permissions and the current user’s access. Do not automatically solve this by running every command as administrator.</span></p>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Comprueba los permisos y el acceso del usuario actual. No soluciones automáticamente el problema ejecutando todo como administrador.</span></p>
<p style="margin: 0.0px 0.0px 14.0px 0.0px; font: 21.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'TimesNewRomanPS-BoldMT'; font-weight: bold; font-style: normal; font-size: 21.00px; font-kerning: none">Command not found / Comando desconocido</span></p>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">The command may not be implemented, may have a different name, or may not be registered in the dispatcher.</span></p>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">El comando puede no estar implementado, tener otro nombre o no estar registrado en el despachador.</span></p>
<p style="margin: 0.0px 0.0px 14.0px 0.0px; font: 21.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'TimesNewRomanPS-BoldMT'; font-weight: bold; font-style: normal; font-size: 21.00px; font-kerning: none">Syntax errors / Errores de sintaxis</span></p>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Run the appropriate syntax check and inspect the reported file and line. A syntax check alone cannot detect all runtime problems.</span></p>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Ejecuta la comprobación de sintaxis correspondiente y revisa el archivo y la línea indicados. Esta comprobación no detecta todos los problemas de ejecución.</span></p>
<p style="margin: 0.0px 0.0px 14.0px 0.0px; font: 21.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'TimesNewRomanPS-BoldMT'; font-weight: bold; font-style: normal; font-size: 21.00px; font-kerning: none">Package verification fails / Falla la verificación del paquete</span></p>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Do not bypass the verification failure simply to continue. Check the file, format version, metadata, integrity information, and verification rules.</span></p>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">No ignores el error para continuar sin más. Comprueba el archivo, la versión del formato, los metadatos, la información de integridad y las reglas de verificación.</span></p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 12.0px 'Times New Roman'; color: #808080; -webkit-text-stroke: #808080; min-height: 13.8px"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 12.00px; font-kerning: none"></span><br></p>
<p style="margin: 0.0px 0.0px 14.9px 0.0px; font: 24.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'TimesNewRomanPS-BoldMT'; font-weight: bold; font-style: normal; font-size: 24.00px; font-kerning: none">10. Platform compatibility / Compatibilidad de plataformas</span></p>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Compatibility must be documented per release and feature.</span></p>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">La compatibilidad debe documentarse por versión y por función.</span></p>

Environment / Entorno | What to check / Qué comprobar
-- | --
Debian and other Linux distributions | Shell, dependencies, permissions and native package integration
openSUSE | Available tools and package-manager integration
Termux | Android environment, available commands and storage permissions
a-Shell on iOS | Supported shell features and filesystem restrictions
Windows | Whether a compatible shell or a dedicated implementation is available
Other Unix-like systems | POSIX compatibility and available dependencies


<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Listing an environment here does not mean that every Bacus-Pkg feature has been tested or is supported there.</span></p>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Que un entorno aparezca en esta tabla no significa que todas las funciones de Bacus-Pkg estén probadas o sean compatibles con él.</span></p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 12.0px 'Times New Roman'; color: #808080; -webkit-text-stroke: #808080; min-height: 13.8px"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 12.00px; font-kerning: none"></span><br></p>
<p style="margin: 0.0px 0.0px 14.9px 0.0px; font: 24.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'TimesNewRomanPS-BoldMT'; font-weight: bold; font-style: normal; font-size: 24.00px; font-kerning: none">11. Reporting installation issues / Informar de problemas</span></p>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">When reporting a problem, include:</span></p>
<ul style="list-style-type: disc">
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Operating system and version.</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Bacus-Pkg version or commit.</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">The command executed.</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">The exact error message.</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Relevant logs, with private information removed.</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">The expected result and the actual result.</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Whether the issue can be reproduced.</span></li>
</ul>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Al informar de un problema, incluye el sistema operativo y su versión, la versión de Bacus-Pkg, el comando ejecutado, el error exacto, los registros relevantes sin datos privados y los pasos para reproducirlo.</span></p>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Do not include passwords, access tokens, private keys, or other secrets in public reports.</span></p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 12.0px 'Times New Roman'; color: #808080; -webkit-text-stroke: #808080; min-height: 13.8px"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 12.00px; font-kerning: none"></span><br></p>
<p style="margin: 0.0px 0.0px 14.9px 0.0px; font: 24.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'TimesNewRomanPS-BoldMT'; font-weight: bold; font-style: normal; font-size: 24.00px; font-kerning: none">12. Related pages / Páginas relacionadas</span></p>
<ul style="list-style-type: disc">
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; color: #0000ee; -webkit-text-stroke: #0000ee"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; text-decoration: underline ; font-kerning: none">Home</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; color: #0000ee; -webkit-text-stroke: #0000ee"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; text-decoration: underline ; font-kerning: none">Commands</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; color: #0000ee; -webkit-text-stroke: #0000ee"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; text-decoration: underline ; font-kerning: none">BP Format</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; color: #0000ee; -webkit-text-stroke: #0000ee"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; text-decoration: underline ; font-kerning: none">Security</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; color: #0000ee; -webkit-text-stroke: #0000ee"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; text-decoration: underline ; font-kerning: none">Repositories and Updates</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; color: #0000ee; -webkit-text-stroke: #0000ee"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; text-decoration: underline ; font-kerning: none">Compatibility</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; color: #0000ee; -webkit-text-stroke: #0000ee"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; text-decoration: underline ; font-kerning: none">Troubleshooting</span></li>
<li style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Times New Roman'; color: #0000ee; -webkit-text-stroke: #0000ee"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; text-decoration: underline ; font-kerning: none">Development</span></li>
</ul>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 12.0px 'Times New Roman'; color: #808080; -webkit-text-stroke: #808080; min-height: 13.8px"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 12.00px; font-kerning: none"></span><br></p>
<p style="margin: 0.0px 0.0px 14.9px 0.0px; font: 24.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'TimesNewRomanPS-BoldMT'; font-weight: bold; font-style: normal; font-size: 24.00px; font-kerning: none">13. Documentation status / Estado de la documentación</span></p>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">This page describes a cautious source-based installation and inspection workflow. Exact installation commands, supported flags, dependencies, and package capabilities must be confirmed against the current source code and tested releases.</span></p>
<p style="margin: 0.0px 0.0px 12.0px 0.0px; font: 20.0px 'Times New Roman'; -webkit-text-stroke: #000000"><span style="font-family: 'Times New Roman'; font-weight: normal; font-style: normal; font-size: 20.00px; font-kerning: none">Esta página describe un procedimiento prudente para obtener e inspeccionar el código fuente. Los comandos exactos, las opciones, las dependencias y las funciones de los paquetes deben confirmarse con el código actual y con versiones probadas.</span></p>
<br class="Apple-interchange-newline">Installation / Instalación

Bacus-Pkg — Installation Guide / Guía de instalación

* Project: Bacus-Pkg
* Repository: [ciberspar/Bacus-pkg](https://github.com/ciberspar/Bacus-pkg)
* Documentation languages: English and Spanish
* Status: Development — verify the instructions against the current source code before using them on a production system.

⸻

1. Overview / Introducción

English

Bacus-Pkg is a modular package-management project designed to provide a common interface for package-related operations across different environments.

The project focuses on:

* Managing packages in the native .bp format.
* Verifying packages before installation.
* Converting supported inputs into .bp packages.
* Analyzing package compatibility through the bridge module.
* Providing maintainable command-line tools.
* Supporting different operating systems where the required functionality is implemented.

Important: Cross-platform support depends on the actual operating system, available dependencies, permissions, and the implementation of each module. Not every feature is necessarily available on every platform.

Español

Bacus-Pkg es un proyecto modular de gestión de paquetes que busca ofrecer una interfaz común para las operaciones relacionadas con paquetes en distintos entornos.

El proyecto se centra en:

* Gestionar paquetes en formato nativo .bp.
* Verificar los paquetes antes de instalarlos.
* Convertir entradas compatibles al formato .bp.
* Analizar la compatibilidad mediante el módulo bridge.
* Ofrecer herramientas de línea de comandos fáciles de mantener.
* Admitir diferentes sistemas operativos cuando la funcionalidad correspondiente esté implementada.

Importante: La compatibilidad multiplataforma depende del sistema operativo, las dependencias disponibles, los permisos y la implementación de cada módulo. No todas las funciones tienen por qué estar disponibles en todas las plataformas.

⸻

2. Before installing / Antes de instalar

English

Before installing or running Bacus-Pkg:

1. Open the official repository.
2. Review the README and the current directory structure.
3. Read the source code of the modules you intend to execute.
4. Confirm which shell and external commands are required.
5. Back up important data before testing installation or update operations.
6. Use a disposable test environment whenever possible.
7. Do not run installation scripts with administrator privileges unless the operation requires them and you understand their effects.

Español

Antes de instalar o ejecutar Bacus-Pkg:

1. Abre el repositorio oficial.
2. Revisa el README y la estructura actual de directorios.
3. Lee el código fuente de los módulos que vayas a ejecutar.
4. Comprueba qué intérprete de comandos y herramientas externas se necesitan.
5. Haz una copia de seguridad antes de probar instalaciones o actualizaciones.
6. Siempre que sea posible, utiliza un entorno de pruebas.
7. No ejecutes scripts con privilegios de administrador salvo que sean necesarios y comprendas sus efectos.

⸻

3. Get the source code / Obtener el código fuente

Repository / Repositorio:

https://github.com/ciberspar/Bacus-pkg

Option A — Download from GitHub / Descargar desde GitHub

1. Open the repository.
2. Select Code.
3. Select Download ZIP.
4. Extract the archive.
5. Open the extracted directory in a terminal or compatible editor.

Esta opción permite revisar los archivos sin necesidad de utilizar Git desde la terminal.

Option B — Clone the repository / Clonar el repositorio

If Git is installed, run:

git clone https://github.com/ciberspar/Bacus-pkg.git
cd Bacus-pkg

Comprueba que estás en el directorio correcto:

pwd
ls

The exact directory and module names may change as the project evolves. Always compare these instructions with the current repository.

⸻

4. Inspect the project / Inspeccionar el proyecto

Before executing commands, identify the actual files in the checkout.

ls
ls bin
ls modules

If these directories exist, the project may contain a main command dispatcher and separate modules.

Review the entry point before running it:

sed -n '1,240p' bin/bacusp

Review individual modules as needed:

sed -n '1,240p' modules/verify.sh
sed -n '1,240p' modules/install.sh

If a file does not exist, do not assume the corresponding feature is implemented. Check the repository for its current name or implementation.

⸻

5. Check shell syntax / Comprobar la sintaxis

English

If a POSIX-compatible shell is available, syntax checks can help identify certain errors without executing the scripts.

Español

Si tienes un intérprete compatible con POSIX, puedes revisar la sintaxis sin ejecutar las operaciones de los scripts.

Check the main entry point:

sh -n bin/bacusp

Check the shell modules:

find modules -type f -name '*.sh' -exec sh -n {} \;

Limitations / Limitaciones:

* A successful syntax check does not prove that a module works correctly.
* It does not verify package authenticity or safety.
* It does not guarantee compatibility with every operating system.
* It does not test downloads, installations, permissions, or external commands.

⸻

6. First run / Primera ejecución

Do not assume that every version has the same command names or supported options.

Inspect the command dispatcher and look for the implemented help command. If the current version supports it, try:

sh bin/bacusp help

If that does not work, review the dispatcher’s help and argument-handling logic rather than guessing additional commands.

Only run commands that are actually implemented in the version you downloaded.

⸻

7. Installation methods / Métodos de instalación

Source checkout / Código fuente

A source checkout is useful for development, inspection, and testing. It does not necessarily install Bacus-Pkg system-wide.

Native package / Paquete nativo

A future or release-specific native package may provide a more convenient installation process. Use only packages published by a source you trust and follow the instructions supplied with that release.

.bp package / Paquete .bp

Bacus-Pkg is intended to support its own .bp package format. Before installing a .bp file, confirm that the format specification and installer implementation agree on its structure.

Do not assume that every file ending in .bp is valid, safe, or compatible.

⸻

8. Security recommendations / Recomendaciones de seguridad

* Review the source code before executing scripts.
* Verify packages using the verification implementation provided by the installed version.
* Prefer trusted package sources.
* Treat checksums as integrity checks, not proof that a package is trustworthy.
* Treat digital signatures as meaningful only when the signing key and verification process are trusted.
* Avoid running untrusted packages with elevated privileges.
* Keep backups before system-wide changes.
* Use a test environment to evaluate installation and update features.
* Never treat a successful verification command as a guarantee that software is harmless.

La verificación de un paquete reduce ciertos riesgos, pero no garantiza que el contenido sea seguro.

⸻

9. Troubleshooting / Solución de problemas

sh: not found or an unavailable shell

English: Check which shells are installed and whether the selected environment supports the script’s syntax.

Español: Comprueba qué intérpretes están instalados y si el entorno admite la sintaxis utilizada por el script.

Permission denied / Permiso denegado

Check file permissions and the current user’s access. Do not automatically solve this by running every command as administrator.

Comprueba los permisos y el acceso del usuario actual. No soluciones automáticamente el problema ejecutando todo como administrador.

Command not found / Comando desconocido

The command may not be implemented, may have a different name, or may not be registered in the dispatcher.

El comando puede no estar implementado, tener otro nombre o no estar registrado en el despachador.

Syntax errors / Errores de sintaxis

Run the appropriate syntax check and inspect the reported file and line. A syntax check alone cannot detect all runtime problems.

Ejecuta la comprobación de sintaxis correspondiente y revisa el archivo y la línea indicados. Esta comprobación no detecta todos los problemas de ejecución.

Package verification fails / Falla la verificación del paquete

Do not bypass the verification failure simply to continue. Check the file, format version, metadata, integrity information, and verification rules.

No ignores el error para continuar sin más. Comprueba el archivo, la versión del formato, los metadatos, la información de integridad y las reglas de verificación.

⸻

10. Platform compatibility / Compatibilidad de plataformas

Compatibility must be documented per release and feature.

La compatibilidad debe documentarse por versión y por función.

Environment / Entorno	What to check / Qué comprobar
Debian and other Linux distributions	Shell, dependencies, permissions and native package integration
openSUSE	Available tools and package-manager integration
Termux	Android environment, available commands and storage permissions
a-Shell on iOS	Supported shell features and filesystem restrictions
Windows	Whether a compatible shell or a dedicated implementation is available
Other Unix-like systems	POSIX compatibility and available dependencies

Listing an environment here does not mean that every Bacus-Pkg feature has been tested or is supported there.

Que un entorno aparezca en esta tabla no significa que todas las funciones de Bacus-Pkg estén probadas o sean compatibles con él.

⸻

11. Reporting installation issues / Informar de problemas

When reporting a problem, include:

* Operating system and version.
* Bacus-Pkg version or commit.
* The command executed.
* The exact error message.
* Relevant logs, with private information removed.
* The expected result and the actual result.
* Whether the issue can be reproduced.

Al informar de un problema, incluye el sistema operativo y su versión, la versión de Bacus-Pkg, el comando ejecutado, el error exacto, los registros relevantes sin datos privados y los pasos para reproducirlo.

Do not include passwords, access tokens, private keys, or other secrets in public reports.

⸻

12. Related pages / Páginas relacionadas

* Home
* Commands
* BP Format
* Security
* Repositories and Updates
* Compatibility
* Troubleshooting
* Development

⸻

13. Documentation status / Estado de la documentación

This page describes a cautious source-based installation and inspection workflow. Exact installation commands, supported flags, dependencies, and package capabilities must be confirmed against the current source code and tested releases.

Esta página describe un procedimiento prudente para obtener e inspeccionar el código fuente. Los comandos exactos, las opciones, las dependencias y las funciones de los paquetes deben confirmarse con el código actual y con versiones probadas.