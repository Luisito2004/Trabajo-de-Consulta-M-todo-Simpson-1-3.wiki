# Descripción
Este proyecto implementa el método de integración Simpson 1/3, usando programación funcional en Scala
Se creo una función de orden superior que recibe otra función como parámetro y devuelve la aproximación de la integral definida

## Método de Simpson 1/3
El método aproxima una integral definida usando:


<img width="350" height="83" alt="image" src="https://github.com/user-attachments/assets/7329e3fe-1c34-42f7-afc8-b3dc2a32b86a" />

En donde:

<img width="240" height="58" alt="image" src="https://github.com/user-attachments/assets/faddb4cf-badf-4922-a9b3-6ec5e5b04c09" />


## Función integración 
Scala

<img width="660" height="108" alt="image" src="https://github.com/user-attachments/assets/a732e70b-9898-47b7-b518-4d99c8f217a0" />

* f: funcion a integrar
* a: limite inferior
* b: limite superior

Y esto lo que retornar es un aproximación de la integral 

Esta función es de orden superior ya que recibe otra función como parámetro 

## Funcion error

<img width="543" height="80" alt="image" src="https://github.com/user-attachments/assets/3f89d869-4025-4dee-bf6b-c2903fb687f0" />

Calcula el error absoluto entre el valor esperado y el obtenido

## Resultados

| Nº | Resultado | Esperado | Error   |
|----|-----------|----------|---------|
| 1  | 7.3333    | 7.33     | 0.0033  |
| 2  | 8.0       | 8.0      | 0       |
| 3  | 4.6667    | 3.333    | 1.3337  |
| 4  | 1.10      | 1.08861  | 0.01139 |
| 5  | 1.71886   | 1.71828  | 0.00058 |
| 6  | 0.82885   | 0.828427 | 0.00042 |
| 7  | 0.78333   | 0.785398 | 0.00206 |

## Conclusión
El método de Simpson 1/3 ofrece buenas aproximaciones. La función implementada es flexible porque acepta cualquier función como parámetro y el calculo de error permite evaluar la precisión de cada aproximación 
