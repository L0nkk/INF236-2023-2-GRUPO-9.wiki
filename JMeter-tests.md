Se diseñaron pruebas de métodos POST, GET y DELETE en los endpoint del registro de Horas y Pacientes.

![imagen](https://github.com/frandanielar/INF236-2023-2-GRUPO-9/assets/120281424/a22e2257-0ef8-4b61-877b-c68741d606e6)
![imagen](https://github.com/frandanielar/INF236-2023-2-GRUPO-9/assets/120281424/a0bf676d-f095-4acc-ad97-0a9285e06528)
![imagen](https://github.com/frandanielar/INF236-2023-2-GRUPO-9/assets/120281424/a0071288-7550-4db8-afa0-1683606fc899)

Se realizaron las pruebas de ambos métodos GET:

![imagen](https://github.com/frandanielar/INF236-2023-2-GRUPO-9/assets/120281424/d18d87de-5c8a-421b-b69a-07b735d58ad0)

<img width="1135" alt="Response Time Graph Get Horas" src="https://github.com/frandanielar/INF236-2023-2-GRUPO-9/assets/120281424/92aa051f-2dbf-41de-989e-69c9f242e3cd">

La diferencia de tiempo de respuesta entre ambas pruebas se puede atribuir a que, en el momento de la prueba, la colección de pacientes cuenta con 137 elementos y la de horas tan solo con 18.

El tiempo de respuesta de GET de pacientes presenta un comportamiento ascendente, por lo que si extrapolamos los datos se puede asumir que en algún momento, con una cantidad mayor de peticiones, las HTTP Request comenzarán a fallar.