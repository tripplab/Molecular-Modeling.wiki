# bmd ENZYME - SUBSTRATE MOLECULAR MODELING AND DYNAMICS
![Molecular Modeling Protocol](http://tripplab.com/img/MM_protocol.png)
# 1. Modelado del Sustrato
**input**: estructura química

**output**: estructura terciaria y potencial
## 1.a [Estructura tridimensional: 2D a 3D](https://github.com/tripplab/Molecular-Modeling/wiki/1.a-Estructura-tridimensional:-2D-a-3D)

## 1.b [Minimización estructural: _ab initio_](https://github.com/tripplab/Molecular-Modeling/wiki/1.b-Minimizaci%C3%B3n-estructural:-ab-initio)

## 1.c [Generación de valores para los parámetros del potencial: Cargas + LJ](https://github.com/tripplab/Molecular-Modeling/wiki/1.c-Generaci%C3%B3n-de-valores-para-los-par%C3%A1metros-del-potencial:-Cargas---LJ)
[Parametrización del sustrato](Parametrización-de-Sustrato)


***

# 2. Modelado de la Enzima
**input**: secuencia de amino ácidos

**output**: estructura terciaria y potencial
## 2.a por _Homología_

## 2.b _de novo_

## 2.c Reconstrucción de _loops_

## 2.d Generación de valores para los parámetros del potencial: Cargas + LJ


***

# 3. Modelado del complejo Enzima-Sustrato
**input**: estructuras tridimensionales independientes

**output**: estructura tridimensional del complejo
## 3.a [Acoplamiento Molecular (Docking)](Docking-proteina-sustrato)

## 3.b [Energía Libre de Afinidad](https://github.com/tripplab/Molecular-Modeling/wiki/3.b-Energ%C3%ADa-Libre-de-Afinidad)

***

# 4. Construcción del sistema complejo Enzima-Sustrato en solución
**input**: estructura tridimensional del complejo

**output**: estructura tridimensional del complejo en solución equilibrado termodinámicamente
## 4.a Solvatación

## 4.b Neutralización (iones - sal)

## 4.c Minimización

## 4.d Equilibración NVT

## 4.e Equilibración NPT

***

# 5. Dinámica Molecular del complejo Enzima-Sustrato y Análisis termodinámico
**input**: estructura tridimensional del complejo en solución

**output**: trayectoria de Dinámica Molecular
## 5.a Producción

## 5.b Análisis estructural
