# Examen Final Programación con Objetos I

# Sistema de Infraestructura y Gestión de Obras (S.I.G.O.)

Ante el congelamiento presupuestario nacional vigente desde 2023, las universidades nacionales deben gestionar sus obras con una escasez de recursos extrema. Con fondos operativos limitados y costos en aumento, se quiere implementar el **S.I.G.O. (Sistema de Infraestructura y Gestión de Obras)**. Dicho sistema busca centralizar la auditoría de cada intervención bajo las normas de la **C.O.N.I.F.A. (Comisión Operativa de Normas e Insumos de Fabricación Argentina)**, asegurando la optimización de las inversiones destinadas a las prioridades edilicias de la institución.

## 1. Obras

El sistema debe procesar diversos tipos de intervenciones edilicias. De todas ellas se conoce, como mínimo, su **monto base de materiales** (fijado al inicio y no cambia) y un listado de **fechas de inspección** aprobadas por la comisión. Esas intervenciones son las siguientes:

**Mantenimiento General**

- Tareas de rutina (pintura, arreglos menores). Su costo final se limita estrictamente al monto base de materiales.

**Ampliación de Aula**

- Proyectos para sostener la cursada pese al ajuste. Estas obras suman un **plus por metro cuadrado** al monto base. El valor del metro cuadrado para todos los proyectos lo establece el organismo CONIFA y puede cambiar en cualquier momento (inicialmente es 10). Como los planos suelen recortarse sobre la marcha para ajustarse a lo disponible en caja, la cantidad de **metros cuadrados** del proyecto debe ser un valor actualizable.

**Instalación de Laboratorio**

- Esta instalación tiene diversos **equipos** instalados. El costo total se calcula a partir del monto base más la suma del **valor de calibración** de cada equipo. Ante la imposibilidad de renovar instrumental, estos valores deben poder actualizarse.

## 2. Estrategias de Pago a Proveedores

La universidad busca la opción que menos castigue las arcas institucionales. Cada proveedor tiene registradas las obras en las que trabaja y se adhiere a un **plan de facturación mensual** que define el total a liquidar:

**Contingencia**

- Se factura según un **monto fijo mensual** que cubre una **cantidad de obras**. Si el proveedor excede esa cantidad, las obras adicionales se facturan por su monto base de materiales. Debido a la inflación, tanto el monto fijo como la cantidad de obras deben ser modificables.

**Emergencia**

- Sin monto fijo inicial. Se paga según lo realizado, pero si el costo de una obra individual supera un **umbral de seguridad** (valor global para todo el sistema definido por la CONIFA), se aplica un recargo del 20% por riesgo financiero.

**Fomento**

- Funciona de forma similar al de Contingencia, pero con un beneficio estatal: si la obra de mayor costo realizada en el mes supera un **límite de bono** (valor configurable en cada plan de fomento), se aplica un descuento del 15% sobre el total facturado.

## 3. Requerimientos de Software y Testing

El sistema S.I.G.O. debe resolver los siguientes puntos y además realizar sus respectivos tests unitarios:

1.  **Cálculo de Facturación:** Obtener el total a cobrar de un proveedor según su plan actual.
2.  **Auditoría de Disparidad:** El sistema SIGO debe tener registro de todos los proveedores que trabajan en la universidad y permitir calcular la diferencia de costo entre la obra más cara y la más barata de todo el sistema.
3.  **Actualización Masiva:** Se debe poder incrementar un porcentaje determinado los montos fijos de todos los planes de manera simultánea para todos los proveedores.
