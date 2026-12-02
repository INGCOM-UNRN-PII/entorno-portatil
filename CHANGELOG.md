# Changelog

## [2027-A.0] - 2026-12-02

### Documentación

- **gobernanza**: agregar LICENSE y CHANGELOG.md (`f11a4a2`)

### Otros

- aclaracion en la limpieza de credenciales (`b640089`)
- mejora en el descompactado de gh, autodetecta el subdirectorio (`d9b2b45`)
- bug en los ifs: Cambié if defined VARIABLE por if not %VARIABLE%== que es la sintaxis correcta para batch de Windows. (`90c535d`)
- Corregido typo en el nombre con el que se descarga el IDE (`b8ca6e6`)
- agregada mención a que el entorno puede usarse en computadora local y mejora del script de limpieza (`fefdd73`)
- agregado un script llamado 'limpiar datos' para resetear la parte de datos en caso de utilizar una computadora compartida (`c9489e5`)
- ahora el script busca el nombre parcialmente, para que se mas simple de usar y no dependa de renombrar los archivos (`c730580`)
- Fix propuesto: corregir variable reservada de Git y mejorar seguridad en PCs publicas Cambios: - Renombrar GIT_DIR a GIT_HOME en iniciar_entorno.bat: GIT_DIR es una   variable especial que Git interpreta como la ubicacion del directorio   .git del repositorio. Al estar seteada con la ruta de instalacion de   Git portable, todos los comandos (add, push, clone, pull) fallan   porque Git busca el repositorio en tools\git en lugar del .git real. - Agregar credential.helper "" en configurar_git_y_gh.bat: el credential   manager de Git se configura a nivel system en la instalacion de la PC   host. Sin esta linea, los tokens de acceso se guardan en la maquina   local y quedan expuestos al retirar el USB. Con credential.helper ""   se fuerza a pedir credenciales manualmente en cada operacion remota. - Agregar limpiar_credenciales.bat: script que elimina rastros de   credenciales de la PC host antes de retirar el USB (config y cache   de GitHub CLI, Git Credential Manager, archivos SSH temporales,   known_hosts, cache de credenciales Git en %TEMP%). No modifica   configuraciones permanentes de la PC, solo borra archivos temporales   y caches generados durante la sesion. Usar siempre antes de   desconectar el USB en una PC compartida. (`5bd23bf`)
- error en la ruta, se concatenaba con la original (`f5de2fe`)
- el nombre correcto es PortableGit.exe (`67de972`)
- ese paréntesis da error (`d94d69b`)
- git ahora con el autoextraible en lugar del zip (`6425659`)
- ajustes en la redacción (`dd40642`)
- agregado script para inicializar un gitbash (`8d0f3f6`)
- Typos en el readme mas refactorizaciones en los scripts (`80ea373`)
- ya estaba en readme... (`9c802e5`)
- Version inicial (`5eede40`)

## [Unreleased]

- Inicialización de registro de cambios y gobernanza.
