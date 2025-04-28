
# Flujo de trabajo y estrategia de versionamiento

Para este proyecto nos basaremos en GitFlow para el manejo de versiones y el flujo de trabajo.

![GitFlow](https://github.com/user-attachments/assets/1a6eeac3-6836-4c7c-b5d7-bd9f1af3294a)

Haremos uso de GitHub Actions para ejecutar las pruebas unitarias Web, Mobile y del Backend ya que todo se maneja desde el mismo repositorio. Esta ejecución se hará desde el archivo ci_pipeline.yml

Cada historia tendrá una rama feature asociada, una vez terminado la persona responsable creará un pull request hacia develop, se validarán las pruebas y si son ejecutadas exitosamente, el desarrollador podrá hacer merge. Una vez las funcionalidades hayan sido probadas exitosamente en develop de acuerdo a nuestro plan de pruebas, y el equipo esté listo para entregar las funcionalidades se creará un pull request de develop hacia una rama temporal release, se ejecutarán las pruebas y una vez se tenga la aprobación final de acuerdo a nuestro plan de pruebas se creará un pull request hacia master para ejecutar las funcionalidades en producción.


# Burndown Chart

## Semana 3

![image](https://github.com/user-attachments/assets/cf8f9f10-a719-4cc1-b742-7111b9374628)
![image](https://github.com/user-attachments/assets/87b6af70-b88c-4596-ab30-6e5b282c7406)

# Velocity Chart
Se calculará con base en los resultados en el cierre del sprint 2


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


## Video demo
[Voicethread video semana 3](https://uniandes.voicethread.com/myvoice/thread/30618092/172596392)

## Retrospectiva
![image](https://github.com/user-attachments/assets/f6d99934-0561-40ba-84f7-5d1b4e672160)