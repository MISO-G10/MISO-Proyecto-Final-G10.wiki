
# Flujo de trabajo y estrategia de versionamiento

Para este proyecto nos basaremos en GitFlow para el manejo de versiones y el flujo de trabajo.

![GitFlow](https://github.com/user-attachments/assets/1a6eeac3-6836-4c7c-b5d7-bd9f1af3294a)

Haremos uso de GitHub Actions para ejecutar las pruebas unitarias Web, Mobile y del Backend ya que todo se maneja desde el mismo repositorio. Esta ejecución se hará desde el archivo ci_pipeline.yml

Cada historia tendrá una rama feature asociada, una vez terminado la persona responsable creará un pull request hacia develop, se validarán las pruebas y si son ejecutadas exitosamente, el desarrollador podrá hacer merge. Una vez las funcionalidades hayan sido probadas exitosamente en develop de acuerdo a nuestro plan de pruebas, y el equipo esté listo para entregar las funcionalidades se creará un pull request de develop hacia una rama temporal release, se ejecutarán las pruebas y una vez se tenga la aprobación final de acuerdo a nuestro plan de pruebas se creará un pull request hacia master para ejecutar las funcionalidades en producción.

## Historias de Usuario detalladas del Sprint 2

[Ir a Jira](https://miso-uniandes-team-10.atlassian.net/jira/software/projects/SCRUM/boards/1)


# Burndown Chart

## Semana 3

![image](https://github.com/user-attachments/assets/cf8f9f10-a719-4cc1-b742-7111b9374628)
![image](https://github.com/user-attachments/assets/87b6af70-b88c-4596-ab30-6e5b282c7406)

## Semana 4
<img width="1066" alt="image" src="https://github.com/user-attachments/assets/b0f7e30c-4334-45a3-800b-bebd1467e7eb" />
<img width="1092" alt="image" src="https://github.com/user-attachments/assets/317fba51-3081-4611-a854-642bb53796b9" />
<img width="1090" alt="image" src="https://github.com/user-attachments/assets/a387be1c-4fe3-419d-83cb-68e5258a5185" />


# Velocity Chart
Se calcula con base en los resultados en el cierre del sprint 2
<img width="1070" alt="image" src="https://github.com/user-attachments/assets/4ce30235-8f8d-4f92-b497-df5412c005b1" />


# Value Chart
El siguiente cuadro se calculó con base en los valores asignados a cada historia en el campo "business value estimate" que determinan qué tan valiosa es una historia para el negocio en escala de 1 a 5. El diagrama muestra el avance semana a semana en cuanto a lo completado.
[Business Value Historias MVP](https://miso-uniandes-team-10.atlassian.net/issues/?filter=10001)

## Semana 3
<img width="920" alt="Value chart semana 3" src="https://github.com/user-attachments/assets/0b2f402f-b392-4437-aef4-bae6f53f7ea5" />

## Semana 4 - Cierre sprint 2
![Gráfico de valor Sprint 2](https://github.com/user-attachments/assets/759b76f1-f8b7-42f3-a0f9-f02646fb4c4c)


## Ejecución de pruebas semana 3
[Avance configuración de Locust (Pruebas de Desempeño)](https://github.com/MISO-G10/MISO-Proyecto-Final-G10/tree/develop/Backend/frameworks-pruebas)

[Pipelines de automatización de pruebas (Web, y backend)](https://github.com/MISO-G10/MISO-Proyecto-Final-G10/actions)

## Code coverage

Ejemplo code coverage actual para componente de Inventario 
<img width="611" alt="code-coverage" src="https://github.com/user-attachments/assets/bf4611aa-ed7d-4cf0-8830-0a23a418b32e" />

[Ir a pruebas y detalles de code coverage para todos los componentes](https://github.com/MISO-G10/MISO-Proyecto-Final-G10/actions/runs/14427447001/job/40458152987) 


## Pipelines de automatización - Sprint 2
[Pipelines de automatización de pruebas (Web, backend y mobile) y. CICD](https://github.com/MISO-G10/MISO-Proyecto-Final-G10/actions/runs/14699102907)

[Avance configuración de Locust (Pruebas de Desempeño)](https://github.com/MISO-G10/MISO-Proyecto-Final-G10/tree/develop/Backend/frameworks-pruebas)

## Ejecución de pruebas semana 4 - cierre sprint 2
<img width="635" alt="usuarios" src="https://github.com/user-attachments/assets/9f514c8c-5616-46ad-981b-d235eadcf40b" />
<img width="637" alt="fabricantes" src="https://github.com/user-attachments/assets/c38aeb4f-5081-4212-913d-771b99e6eac3" />
<img width="789" alt="inventarios" src="https://github.com/user-attachments/assets/9c22c2cc-1716-4aca-9b43-ef582f3fb469" />
<img width="782" alt="visitas" src="https://github.com/user-attachments/assets/01f0183f-f64f-4afb-b439-cbaa3d0cacc1" />

[Ir a pruebas y detalles de code coverage para todos los componentes](https://github.com/MISO-G10/MISO-Proyecto-Final-G10/actions/runs/14427447001/job/40458152987)

## Video demo - Semana 3
[Voicethread video semana 3](https://uniandes.voicethread.com/myvoice/thread/30618092/172596392)

## Video demo - cierre sprint 2
[Voicethread video cierre sprint 2](https://uniandes.voicethread.com/myvoice/thread/30689427)

## Retrospectiva Sprint 2
![image](https://github.com/user-attachments/assets/f6d99934-0561-40ba-84f7-5d1b4e672160)

## Planeación Sprint 3 - HU detalladas
https://miso-uniandes-team-10.atlassian.net/jira/software/projects/SCRUM/boards/1/backlog?epics=visible&selectedIssue=SCRUM-73