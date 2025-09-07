### Vista de Componentes (o Funcional)
<img width="1705" height="772" alt="modelo componentes-2 drawio-2" src="https://github.com/user-attachments/assets/dc491005-d981-42d0-a6aa-0270efa044e5" />

#### Mecanismo de Monitoreo en el gateway

Un mecanismo de **"Monitoreo"** en el Gateway es esencial para el proyecto **MediSupply**, principalmente por las siguientes razones:

##### 1. Alta Disponibilidad 
Es crucial para que toda la solución (aplicativo web, API, base de datos y aplicación móvil) alcance una **disponibilidad mensual ≥ 99.95%**.  
Un *Monitor* permite la **detección temprana de fallas**, facilitando la redirección del tráfico a instancias funcionales y asegurando la continuidad operativa.

Si el backend no está disponible, el frontend puede informarlo proactivamente, evitando que el usuario intente acciones que fracasarán.

### Diagrama de componentes

<img width="100%" alt="image" src="https://github.com/user-attachments/assets/126efa3e-0956-44d8-81aa-c4b870d258e3" />


Se mostrará el detalle de cada componente principal de la operación a continuación:

![Proyecto Final](https://github.com/user-attachments/assets/efc41f2d-f09a-4e43-99fc-e88d81d93f8c)

### Descripción general

Todos los componentes se comunican entres sí para intercambiar información de la operación, especialmente lo relativo a productos. En las operaciones interviene siempre el sistema de seguridad y auditoría para regular el acceso y llevar registro de las operaciones importantes.

#### Servicio de compras y proveedores

<img width="100%" alt="image" src="https://github.com/user-attachments/assets/9caa84fb-4998-47d4-ac0c-fdc62b0bb2cf" />

Este servicio contiene 3 componentes:

- Componente de proveedores: Es el encargado del registro y gestión de proveedores
- Componente de productos: Es el encargado de registrar los productos con su información detallada.
- Componente de procesador de archivos: Es el encargado de procesar los archivos para cargas masivas.

#### Servicio de seguridad y auditoría

<img width="100%" alt="image" src="https://github.com/user-attachments/assets/03aa7cf5-9b5d-40d7-be5b-34417842d255" />

Este servicio contiene 2 componentes:

- Componente de control de accesos: Es el componente que regula el control de accesos. Maneja los usuarios y el acceso a nivel de roles para cada una de las operaciones que se realicen en el sistema.
- Componente de auditoría: Es el encargado de registrar las operaciones realizadas para tener trazabilidad de las mismas.

#### Servicio de rutas y seguimiento de flotas

<img width="100%" alt="image" src="https://github.com/user-attachments/assets/c535ff7e-1743-4d2f-9d07-f4af268e2e35" />

Este servicio contiene 3 componentes

- Componente de rutas: Es el encargado de gestionar todas las rutas de los camiones y de hacer la recomendación y optimización de rutas.
- Componente de vehículos: Gestiona las flotas disponibles con todos sus datos.
- Componente de de condiciones especiales de entrega: Es el encargado de gestionar pedidos especiales tales como los que involucran cadena de frío.

#### Servicio de logística e inventario

<img width="100%" alt="image" src="https://github.com/user-attachments/assets/e9dd8dc8-16a3-4bd0-8223-7b1d012c8f3b" />

Este servicio contiene 3 componentes:

- Componente de bodegas: Es el encargado de gestionar la información de las bodegas donde se almacenan los productos.
- Componente de inventarios: Es el encargado de registrar el inventario; los productos y sus disponibilidades respectivas.
- Componente de operaciones logísticas: Es el encargado de gestionar las acciones que se realizan con cada uno de los productos y el inventario de las bodegas.

#### Servicio de fuerza de ventas 

<img width="100%" alt="image" src="https://github.com/user-attachments/assets/6ea17eb3-d730-4362-b20b-51943ba3f3d2" />

Este servicio contiene 7 componentes:

- Componente de territorios: Gestiona la información de cada uno de los territorios a los cuales está asignado un vendedor.
- Componente de vendedores: Gestiona la información de los vendedores que hacen parte de la fuerza de ventas.
- Componente de cliente institucional: Gestiona la información de los clientes institucionales con los que puede tener contacto la fuerza de ventas.
- Reportes: Encargado de generar reportes para medir la operación de la fuerza de ventas.
- Visitas: Encargado de llevar registro de las visitas realizadas por el vendedor a los clientes.
- Ventas: Encargado del registro de ventas realizadas por la fuerza de ventas a clientes.
- Multimedia: Encargado del registro de evidencia multimedia de las visitas por parte de los vendedores.
