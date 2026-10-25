# 1. Instalación#
Instale Git desde su página oficial y actualmente en mi ordenador tengo instalada la versión 2.53.0.windows.2.
Las opciones que elegí son las misma que venian por defecto no añadí ninguna más.
# 2. Configuración# 
Mi configuración actual utiliza los siguientes parámetros:
* user.name: establece el nombre del usuario asociado a los commits
* user.email: establece el correo electrónico asociado a los commits.
* core.editor: configura Visual Studio Code como editor de Git.
# 3. Uso de Git# 
Estos son diez comandos que he utilizado:
Comando | Función
-- | --
git init | Inicializa un repositorio Git en una carpeta.
git add | Añade archivos al área de preparación de cambios.
git add . | Añade los cambios de los archivos del directorio actual al área de preparación.
git commit -m "mensaje" | Guarda los cambios preparados en el historial del repositorio local.
git status | Muestra el estado de los archivos del repositorio.
git status -s | Muestra un resumen del estado de los archivos.
git log | Muestra el historial de commits.
git log --oneline | Muestra el historial de commits de forma resumida.
git reset | Permite mover la referencia de la rama a otro commit y, según las opciones, modificar el estado de los cambios.
git push | Sube los commits locales al repositorio remoto.

# 4. Mi flujo de trabajo# 
Normalmente, trabajo con Git desde Visual Studio Code. Mi flujo de trabajo es el siguiente:
1. Abro el proyecto en Visual Studio Code.
2. Realizó los cambios necesarios en los archivos.
3. Reviso los cambios realizados.
4. Selecciono los archivos que quiero incluir en el siguiente commit.
5. Escribo un mensaje que describa los cambios.
6. Confirmó el commit para guardar los cambios en el historial local.
7. Sincronizo o subo los cambios a GitHub.
Este proceso me permite mantener el proyecto actualizado y disponer de una copia remota del código.
# 5. Un problema que tuve# 
Una vez elimine un repositorio de GitHub, pero conservé la carpeta del proyecto en mi ordenador. Cuando intenté subirlo a otro repositorio desde Visual Studio Code, tuve problemas porque parecía que el repositorio anterior seguía configurado.</span></p><p><span>Para solucionarlo, elimine la carpeta del proyecto y creé otra nueva. Después pude volver a preparar el proyecto para subirlo a GitHub.
Esta experiencia me permitió comprender que eliminar un repositorio remoto no elimina automáticamente los archivos ni la configuración local que pueda existir en el ordenador.
