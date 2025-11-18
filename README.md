[![Doodba deployment](https://img.shields.io/badge/deployment-doodba-informational)](https://github.com/Tecnativa/doodba)
[![Last template update](https://img.shields.io/badge/last%20template%20update-v9.0.4-informational)](https://github.com/Tecnativa/doodba-copier-template/tree/v9.0.4)
[![Odoo](https://img.shields.io/badge/odoo-v19.0-a3478a)](https://github.com/odoo/odoo/tree/19.0)
[![BSL-1.0 license](https://img.shields.io/badge/license-BSL--1.0-success})](LICENSE)
[![pre-commit](https://img.shields.io/badge/pre--commit-enabled-brightgreen?logo=pre-commit&logoColor=white)](https://pre-commit.com/)

# Scenes: Proyecto para construir escenas técnicas y practicar la resolución de problemas reales de odoo

Scenes es un entorno basado en Doodba pensado para crear “escenarios” autocontenidos con los que instructores y alumnos pueden recrear situaciones reales sobre Odoo y practicar su resolución.

## Uso

### Instructores

1. Clonar el repositorio.
2. Crear un branch de trabajo, por ejemplo: `git checkout -b performance-01`.
3. Inicializar la base de datos con los módulos requeridos:  
   `docker compose run --rm odoo odoo --stop-after-init -i base`
4. Configurar la instancia según el escenario y ejecutar `invoke take-backup` para congelarla.
5. Confirmar que se creó `backups/devel_yyyymmdd_hhmm.sql.xz`.
6. Añadir los cambios al repositorio, hacer commit y publicar el branch.

NOTA: En caso de querer reiniciar la escena a cero utilizar `docker compose down -v`

### Alumnos

1. Clonar el repositorio.
2. Cambiar al branch correspondiente: `git checkout performance-01`.
3. Restaurar la base de datos inicial con `invoke ingest-backup`.
  3.1 Si existe más de un backup, indica cuál usar con `invoke ingest-backup --backup-path backups/devel_yyyymmdd_hhmm.sql.xz`.
4. Levantar los servicios necesarios para resolver el ejercicio: `docker compose up -d`.

NOTA: En caso de querer reiniciar la escena a cero utilizar `docker compose down -v`
