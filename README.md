# GymFit Manager · Distribución v1.0

**Autor:** Miguel Ángel Toro Chaves  
**Módulo:** Desarrollo de Interfaces · Tema 11  
**Fecha:** 18 de diciembre de 2026  
**Sistema de trabajo:** Windows 11 de 64 bits

## 1. Descripción y descarga

GymFit Manager es una aplicación de escritorio en JavaFX para gestionar la recepción de un gimnasio. Permite registrar socios, consultar sus fichas, filtrar el listado, gestionar sus cuotas y tramitar bajas. Esta tarea parte del proyecto rediseñado en la tarea 6-7 y se centra en su distribución.

| Archivo | Descarga |
|---|---|
| Instalador de Windows 1.0 | [GymFit-Manager-Setup-1.0.exe](https://github.com/mangeltorves-debug/GymFit-Manager/releases/download/v1.0/GymFit-Manager-Setup-1.0.exe) |
| JAR firmado | [GymFit-Manager-firmado.jar](https://github.com/mangeltorves-debug/GymFit-Manager/releases/download/v1.0/GymFit-Manager-firmado.jar) |
| Publicación | [GitHub Releases v1.0](https://github.com/mangeltorves-debug/GymFit-Manager/releases/tag/v1.0) |

El instalador incorpora las bibliotecas de JavaFX y un entorno de ejecución Java de 64 bits, por lo que está diseñado para funcionar sin instalar Java por separado. El JAR descargado individualmente requiere Java 21 o superior y la carpeta de dependencias `lib`.

## 2. Empaquetado del JAR ejecutable

El proyecto utiliza Maven, Java 21 como versión de compilación y JavaFX 21.0.2. La clase que inicia la interfaz es `com.gymfit.manager.App`. Para ejecutar el JAR mediante `java -jar` he añadido `com.gymfit.manager.Launcher`, que llama al método principal de App sin heredar directamente de Application.

En el [pom.xml](pom.xml) he configurado:

- `javafx-maven-plugin`: permite ejecutar la aplicación durante el desarrollo.
- `maven-jar-plugin`: añade la clase principal Launcher y el classpath con prefijo `lib/` al manifiesto.
- `maven-dependency-plugin`: copia las dependencias de ejecución a `target/lib` automáticamente durante la fase package.

He ejecutado **clean** y **package** desde el panel Maven integrado en IntelliJ. El equivalente desde una terminal con Maven instalado es:

```bash
mvn clean package
```

El JAR incluye los recursos FXML y CSS de `src/main/resources`. Las bibliotecas de JavaFX se distribuyen en archivos separados dentro de `lib`, incluyendo los específicos de Windows.

Para comprobar el arranque utilicé:

```powershell
java -jar target/gymfit-manager-1.0-SNAPSHOT.jar
```

El empaquetado terminó correctamente y la aplicación se abrió.

<!-- Añadir captura real del JAR ejecutándose:
![JAR ejecutable](capturas/01-jar.png)
-->

## 3. Firma digital con JarSigner

He creado un almacén de claves propio mediante Keytool, utilizando el alias `gymfit`, una clave DSA de 2048 bits y el algoritmo de firma SHA256withDSA. El certificado es autofirmado y tiene una validez de 3650 días.

```powershell
keytool -genkeypair -alias gymfit -keyalg DSA -keysize 2048 -sigalg SHA256withDSA -validity 3650 -storetype PKCS12 -keystore "$HOME/gymfit-firma.p12"
```

Después he firmado el JAR y he verificado la firma:

```powershell
jarsigner -keystore "$HOME/gymfit-firma.p12" -signedjar target/GymFit-Manager-firmado.jar target/gymfit-manager-1.0-SNAPSHOT.jar gymfit
jarsigner -verify target/GymFit-Manager-firmado.jar
java -jar target/GymFit-Manager-firmado.jar
```

La verificación devolvió el resultado `jar verified`. Aparecieron advertencias porque el certificado es autofirmado y no dispone de sello de tiempo. Esto significa que la integridad de la firma se ha verificado, pero no existe una cadena de confianza pública ni una prueba temporal de la fecha de firma.

| Concepto | Explicación |
|---|---|
| Keystore | Almacén protegido donde se conservan las claves y los certificados. La clave privada se utiliza para firmar. |
| Alias | Identificador de la entrada de clave dentro del almacén; en este caso, gymfit. |
| .SF | Archivo de firma en META-INF que contiene resúmenes criptográficos de datos del manifiesto y sus entradas, empleados para verificar la integridad. |
| .DSA | Bloque binario de firma asociado al .SF, generado con la clave DSA; incorpora la firma y la información del certificado necesaria para verificarla. |

Por seguridad, el keystore está guardado fuera del proyecto y no se publican las contraseñas ni las claves privadas. La firma del JAR es independiente de una firma Authenticode de Windows: el EXE y el instalador no se han firmado con Authenticode.

<!-- Añadir captura real:
![Verificación con JarSigner](capturas/02-firma.png)
-->

## 4. Ejecutable de Windows con Launch4j

He creado una carpeta de distribución con el JAR firmado y las dependencias. En Launch4j 3.50 he configurado un ejecutable que sirve de lanzador del JAR, sin encapsularlo.

| Parámetro | Configuración |
|---|---|
| Output file | distribucion/GymFit-Manager.exe |
| Jar runtime path | GymFit-Manager-firmado.jar |
| Don't wrap the jar, launch only | Activado |
| Header | GUI |
| Icon | Archivo ICO personalizado |
| Change dir | . |
| JRE paths | jre |
| Versión mínima de Java | 21 |
| 64 bits | Requerido |

Para que el programa no dependa de Java instalado en el equipo, he utilizado jlink desde el JDK:

```powershell
New-Item -ItemType Directory -Force distribucion
Copy-Item target/GymFit-Manager-firmado.jar distribucion/
Copy-Item target/lib distribucion/ -Recurse
jlink --add-modules java.se,jdk.unsupported,jdk.crypto.ec --output distribucion/jre
```

El resultado de distribución se organiza de la siguiente manera:

```text
distribucion/
├── GymFit-Manager.exe
├── GymFit-Manager-firmado.jar
├── lib/
└── jre/
```

La configuración está en [launch4j.xml](launch4j.xml). Sus rutas absolutas y la ruta del icono deben adaptarse al equipo donde se vuelva a construir el EXE. He comprobado que el ejecutable abre la aplicación.

<!-- Añadir capturas reales de las pestañas de Launch4j y ejecución:
![Launch4j](capturas/03-launch4j.png)
-->

## 5. Asistente de instalación con Inno Setup

He utilizado Inno Setup 7.1.1 en su modalidad no comercial para crear el instalador [GymFit-Manager.iss](GymFit-Manager.iss).

El asistente se ha configurado con los siguientes datos:

- Nombre: GymFit Manager.
- Versión: 1.0.
- Autor: Miguel Ángel Toro Chaves.
- Idioma: español.
- Instalación administrativa para todos los usuarios y modo de 64 bits.
- Ruta por defecto: `C:\Program Files\GymFit Manager`, modificable por el usuario.
- Licencia: [licencia.txt](licencia.txt).
- Acceso directo en el menú Inicio y opción de acceso directo en el escritorio.
- Opción de ejecutar GymFit Manager al finalizar.
- Desinstalador integrado.

La sección Files copia el EXE y el JAR a la carpeta de instalación, las bibliotecas a `{app}\lib` y el runtime a `{app}\jre`, de forma recursiva. El instalador se compiló correctamente y se publicó en GitHub Releases. Si se recompila en otro ordenador, deben ajustarse las rutas absolutas del script.

<!-- Añadir captura real:
![Compilación en Inno Setup](capturas/04-inno-setup.png)
-->

### Cómo instalar

1. Descargar el instalador de la Release v1.0.
2. Ejecutar el archivo y aceptar la licencia.
3. Elegir la carpeta de destino o mantener la ruta por defecto.
4. Si se desea, seleccionar la creación de un acceso directo en el escritorio.
5. Pulsar Instalar y esperar a que finalice el progreso.
6. Marcar Ejecutar GymFit Manager y pulsar Finalizar.

### Cómo desinstalar

1. Cerrar GymFit Manager.
2. Abrir Configuración de Windows > Aplicaciones > Aplicaciones instaladas.
3. Buscar GymFit Manager y seleccionar Desinstalar.
4. Confirmar la desinstalación y comprobar el mensaje de finalización.

## 6. Distribución para Linux (proceso propuesto)

No he generado un paquete DEB: he trabajado en Windows 11. El siguiente procedimiento describe cómo prepararía un paquete en una distribución basada en Debian, con Java 21 y CheckInstall.

1. Instalar Maven, un JDK 21, CheckInstall y las dependencias gráficas requeridas por JavaFX para la distribución elegida.
2. Clonar el repositorio y ejecutar `mvn clean package` desde Linux. Maven descargará las bibliotecas nativas de JavaFX correspondientes a Linux; no se deben reutilizar los JAR nativos de Windows ni su runtime.
3. Preparar un script `instalar-linux.sh` que instale el JAR y su carpeta lib en `/opt/gymfit-manager/`, cree un lanzador ejecutable en `/usr/local/bin/gymfit-manager` que ejecute `java -jar /opt/gymfit-manager/gymfit-manager-1.0-SNAPSHOT.jar` y, opcionalmente, un archivo .desktop para el menú de aplicaciones.
4. Ejecutar CheckInstall para registrar las operaciones del script y empaquetarlas:

```bash
sudo checkinstall -D --install=no --pkgname=gymfit-manager --pkgversion=1.0 --pkgrelease=1 bash ./instalar-linux.sh
```

5. Revisar la información y dependencias del paquete (Java 21 y bibliotecas GTK necesarias), generar el DEB y probar la instalación y desinstalación en un sistema de pruebas. El nombre exacto del archivo generado depende de la arquitectura.

| Operación | Comando de ejemplo | Efecto |
|---|---|---|
| Instalar | `sudo dpkg -i ./gymfit-manager_1.0-1_amd64.deb` | Instala el paquete DEB local. Si faltan dependencias, deben instalarse con APT. |
| Desinstalar | `sudo apt-get remove gymfit-manager` | Elimina el paquete, conservando posibles archivos de configuración del paquete. |
| Limpiar | `sudo apt-get clean` | Borra los paquetes descargados de la caché de APT. No desinstala programas. |
| Purgar | `sudo apt-get purge gymfit-manager` | Elimina el paquete y su configuración gestionada por el gestor de paquetes. No elimina necesariamente datos del usuario. |

Documentación: [CheckInstall en Debian](https://manpages.debian.org/trixie/checkinstall/checkinstall.8.en.html) y [manual apt-get](https://manpages.debian.org/trixie/apt/apt-get.8.en.html).

## 7. Pruebas y evidencias

En Windows 11 he probado la ejecución del JAR, la firma, el EXE, la instalación y la desinstalación. La instalación mostró la carpeta de destino en Program Files, permitió elegir el acceso directo, terminó correctamente y abrió GymFit Manager. La desinstalación mostró el mensaje de finalización satisfactoria.

**Pendiente:** repetir y documentar estas pruebas en un equipo limpio o una máquina virtual. No se ha confirmado todavía que las pruebas anteriores correspondan a un equipo limpio.

<!-- Completar con capturas propias y quitar los comentarios HTML cuando estén guardadas.
Si los nombres o extensiones son distintos, modificar las rutas para que coincidan.
### Licencia
![Licencia](capturas/05-licencia.png)
### Selección de la ruta
![Selección de ruta](capturas/06-ruta-instalacion.png)
### Progreso
![Progreso de instalación](capturas/07-progreso.png)
### Instalación finalizada
![Instalación finalizada](capturas/08-instalacion-completada.png)
### Ejecución de la aplicación instalada
![GymFit Manager funcionando](capturas/09-aplicacion.png)
### Desinstalación
![Desinstalación completada](capturas/10-desinstalacion.png)
-->

## 8. Uso de IA

He utilizado ChatGPT como apoyo durante la tarea para resolver dudas, interpretar errores de Maven, JavaFX, JarSigner y Launch4j, recibir orientación sobre las configuraciones y comandos, generar un icono ICO y preparar un borrador de este README. El empaquetado, la firma, la configuración de Launch4j, la creación del instalador, las pruebas en Windows y la publicación de la Release los he realizado personalmente en mi ordenador siguiendo los pasos y comprobando los resultados. No he compartido contraseñas ni claves privadas.

## 9. Documentación técnica

- [OpenJFX](https://openjfx.io/openjfx-docs/)
- [Maven Archiver](https://maven.apache.org/shared/maven-archiver/examples/classpath.html)
- [Especificación del formato JAR](https://docs.oracle.com/en/java/javase/21/docs/specs/jar/jar.html)
- [Launch4j](https://launch4j.sourceforge.net/docs.html)
- [Inno Setup](https://jrsoftware.org/inno-setup/documentation/topic_creatinginstallations.htm)
