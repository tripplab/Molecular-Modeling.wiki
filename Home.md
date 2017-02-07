# Modelado de la Enzima
input: secuencia de amino ácidos

output: estructura terciaria y potencial
## por _Homología_

## _de novo_

## Reconstrucción de _loops_

## Generación de valores para los parámetros del potencial: Cargas + LJ


***

# Modelado del Sustrato
input: estructura química

output: estructura terciaria y potencial
## Estructura tridimensional: 2D a 3D

## Minimización estructural: _ab initio_

## Generación de valores para los parámetros del potencial: Cargas + LJ
[Parametrización del sustrato](Parametrización-de-Sustrato)


***

# Modelado del complejo Enzima-Sustrato
input: estructuras tridimensionales independientes

output: estructura tridimensional del complejo en solución
## Acoplamiento Molecular [Docking](Docking-proteina-sustrato)

## Energía Libre de Afinidad

## Construcción del sistema complejo Enzima-Sustrato en solución


***

# Dinámica Molecular del complejo Enzima-Sustrato en solución
input: estructura tridimensional del complejo en solución

output: trayectoria de Dinámica Molecular
## Minimización

## Equilibración NVT

## Equilibración NPT

## Producción
