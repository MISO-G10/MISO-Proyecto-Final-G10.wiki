
# Flujo de trabajo y estrategia de versionamiento

Para este proyecto nos basaremos en GitFlow para el manejo de versiones y el flujo de trabajo.

![GitFlow](https://github.com/user-attachments/assets/1a6eeac3-6836-4c7c-b5d7-bd9f1af3294a)

Haremos uso de GitHub Actions para ejecutar las pruebas unitarias Web, Mobile y del Backend ya que todo se maneja desde el mismo repositorio. Esta ejecución se hará desde el archivo ci_pipeline.yml

Cada historia tendrá una rama feature asociada, una vez terminado la persona responsable creará un pull request hacia develop, se validarán las pruebas y si son ejecutadas exitosamente, el desarrollador podrá hacer merge. Una vez las funcionalidades hayan sido probadas exitosamente en develop de acuerdo a nuestro plan de pruebas, y el equipo esté listo para entregar las funcionalidades se creará un pull request de develop hacia una rama temporal release, se ejecutarán las pruebas y una vez se tenga la aprobación final de acuerdo a nuestro plan de pruebas se creará un pull request hacia master para ejecutar las funcionalidades en producción.

# Asignación de Historias de Usuario y progreso:
https://miso-uniandes-team-10.atlassian.net/jira/software/projects/SCRUM/boards/1/backlog


# Burndown Chart

## Semana 1
<img width="1160" alt="image" src="https://github.com/user-attachments/assets/cc596962-432f-4955-931e-5b40d1076362" />
<img width="1178" alt="image" src="https://github.com/user-attachments/assets/32401524-ebab-4922-a078-f72519a38328" />

## Semana 2
<img width="1178" alt="image" src="https://github.com/user-attachments/assets/928edb0e-ec27-48c1-9a77-8dbf98446e1f" />
<img width="1203" alt="image" src="https://github.com/user-attachments/assets/5c1a189a-5c8f-4ce2-8246-343d30e88f21" />

## Semana 3
<img width="1158" alt="image" src="https://github.com/user-attachments/assets/d8c298b9-2434-40b6-b272-b36687ac765e" />
<img width="1205" alt="image" src="https://github.com/user-attachments/assets/b229d9ce-6dd0-4b06-b0cd-e1c7077bf7a7" />


# Velocity Chart
Con base en los resultados de cierre del sprint:
<img width="1155" alt="image" src="https://github.com/user-attachments/assets/9d3857bf-545a-46ef-acef-d9b0862006d0" />
<img width="1171" alt="image" src="https://github.com/user-attachments/assets/6b824fec-6748-45a0-92c3-6772f78db7cb" />


# Value Chart
El siguiente cuadro se calculó con base en los valores asignados a cada historia en el campo "business value estimate" que determinan qué tan valiosa es una historia para el negocio en escala de 1 a 5. El diagrama muestra el avance semana a semana en cuanto a lo completado.

## Semana 1
![value-diagram-s5](https://github.com/user-attachments/assets/6504271b-072e-417b-b4c0-538a04fc8229)

## Semana 2
![value-diagram-sprint3-s2](https://github.com/user-attachments/assets/6fadf9f8-50d5-4fb5-b15d-6d654a82ba0a)

## Semana 3
![value-diageam-sprint-3-s3](https://github.com/user-attachments/assets/77f6b46e-275d-42f8-a0a7-7c2060571d0d)



## Ejecución de pruebas avance semana 1
[Pruebas ejecutadas en el pipeline CICD](https://github.com/MISO-G10/MISO-Proyecto-Final-G10/actions/runs/14827273123/job/41622209381)

## Ejecución de pruebas avance semana 2
[Pruebas ejecutadas en el pipeline CICD](https://github.com/MISO-G10/MISO-Proyecto-Final-G10/actions/runs/14957089236)

## Ejecución de pruebas avance semana 3
[Pruebas ejecutadas en el pipeline CICD](https://github.com/MISO-G10/MISO-Proyecto-Final-G10/actions/runs/15099141485/job/42437790562?pr=226)



#### Ejemplo de code coverage del microservicio de visitas (todos los miocroservicios se pueden ver en el link anterior)
<img width="838" alt="Screenshot 2025-05-04 at 8 15 16 PM" src="https://github.com/user-attachments/assets/b73ac825-d042-4e31-9b94-11eaac95e24b" />


## Pipelines de CI/CD
[Pipelines asociados a automatización de pruebas](https://github.com/MISO-G10/MISO-Proyecto-Final-G10/actions/runs/14827273123)

## Video demo
[Ir al video de avance Sprint 3 - semana 1](https://uniandes.voicethread.com/myvoice/thread/30722291/173455525)

[Ir al video de avance Sprint 3 - semana 2](https://uniandes.voicethread.com/myvoice/thread/30755755)

[Ir al video de avance Sprint 3 - semana 3](https://uniandes.voicethread.com/myvoice/thread/30870531)


## Retrospectiva

<img width="772" alt="image" src="https://github.com/user-attachments/assets/7088b178-379a-4596-b870-0633560aa51a" />

## Manual de usuario

[Ir al Manual de usuario](https://docs.google.com/document/d/1Fkwd5HD3X-kh9GR6aI0Ge0KiIJSqztKw)


## Video de lecciones aprendidas

[Ir al video de lecciones aprendidas](https://uniandes.voicethread.com/myvoice/thread/30870798)

## Documentación técnica

[Ir a la documentación](https://github.com/MISO-G10/MISO-Proyecto-Final-G10?tab=readme-ov-file#miso-proyecto-final---grupo-10)

## Release 3.0.0
[Ir al release](https://github.com/MISO-G10/MISO-Proyecto-Final-G10/releases/tag/release_3.0.0)