
# Flujo de trabajo y estrategia de versionamiento

Para este proyecto nos basaremos en GitFlow para el manejo de versiones y el flujo de trabajo.

![GitFlow](https://github.com/user-attachments/assets/1a6eeac3-6836-4c7c-b5d7-bd9f1af3294a)

Haremos uso de GitHub Actions para ejecutar las pruebas unitarias Web, Mobile y del Backend ya que todo se maneja desde el mismo repositorio. Esta ejecución se hará desde el archivo ci_pipeline.yml

Cada historia tendrá una rama feature asociada, una vez terminado la persona responsable creará un pull request hacia develop, se validarán las pruebas y si son ejecutadas exitosamente, el desarrollador podrá hacer merge. Una vez las funcionalidades hayan sido probadas exitosamente en develop de acuerdo a nuestro plan de pruebas, y el equipo esté listo para entregar las funcionalidades se creará un pull request de develop hacia una rama temporal release, se ejecutarán las pruebas y una vez se tenga la aprobación final de acuerdo a nuestro plan de pruebas se creará un pull request hacia master para ejecutar las funcionalidades en producción.


# Burndown Chart

## Semana 1
imagen


# Velocity Chart
Se calculará con base en los resultados en el cierre del sprint 3


# Value Chart
El siguiente cuadro se calculó con base en los valores asignados a cada historia en el campo "business value estimate" que determinan qué tan valiosa es una historia para el negocio en escala de 1 a 5. El diagrama muestra el avance semana a semana en cuanto a lo completado.

[Business Value Historias MVP](https://miso-uniandes-team-10.atlassian.net/issues/?filter=10001)

## Semana 1
![WhatsApp Image 2025-03-30 at 5 19 18 PM](https://github.com/user-attachments/assets/0a1d7fcd-749d-44e7-875d-0a9e14ae0b4e)


## Semana 2 - final de sprint 1
<img width="813" alt="valor-negocio-sprint-1" src="https://github.com/user-attachments/assets/377f6b45-88f1-4bdc-a06f-78d444ced456" />


## Ejecución de pruebas Release 1.0.0
[Pruebas web,mobile,backend ejecutadas en el pipeline](https://github.com/pbohorqueza/MISO-Proyecto-Final-G10/pull/116/checks)

## Code coverage
Cobertura pruebas backend [en el siguiente link](https://github.com/pbohorqueza/MISO-Proyecto-Final-G10/actions/runs/14300519530/job/40074082374?pr=116)
Ejemplo usuarios
<img width="837" alt="image" src="https://github.com/user-attachments/assets/6f34c4d1-1e65-42fe-a95d-419f47acefd8" />


## Video demo
[Voicethread video](https://uniandes.voicethread.com/myvoice/thread/30515546/171826956)

## Retrospectiva
<img width="965" alt="image" src="https://github.com/user-attachments/assets/41943bae-9cb5-437b-a01b-71bad25c929f" />
