# Reporte de Cobertura - Sesión 14

## Herramienta utilizada
JaCoCo Maven Plugin

## Clase evaluada
CalidadService

## Pruebas ejecutadas
- clasificaCoberturaAlta
- clasificaCoberturaMedia
- clasificaCoberturaBaja
- rechazaCoberturaNegativa
- rechazaCoberturaMayorACien

## Resultado
BUILD SUCCESS

## Cobertura obtenida
Cobertura total aproximada del proyecto: 90%.

La clase CalidadService alcanzó cobertura completa en sus caminos principales y manejo de excepciones.

## Evidencias

### BUILD SUCCESS
![Build](capturas/Captura 7.png)

### Reporte JaCoCo
![JaCoCo](capturas/Captura 8.png)

### CalidadServiceTest
![Tests](capturas/Captura 9.png)

## Conclusión
El uso de JaCoCo permitió verificar la cobertura de pruebas y asegurar que los distintos escenarios del servicio fueron evaluados correctamente.
## Comparación de cobertura

Antes de agregar las pruebas adicionales,
la cobertura total del proyecto era aproximadamente 90%.

Después de agregar pruebas para escenarios MEDIA,
BAJA y casos inválidos, la cobertura aumentó a:

- 97% de cobertura total
- 95% de cobertura de ramas

La clase que presentó mayor mejora fue:
- CalidadService

El método clasificarCobertura() alcanzó cobertura completa
de líneas y ramas gracias a la validación de todos los caminos posibles.

## Evidencia de mejora de cobertura

### Reporte JaCoCo actualizado
![Cobertura Mejorada](capturas/Captura 10.png)

## Umbral mínimo de cobertura

Se configuró JaCoCo para exigir un mínimo de 70%
de cobertura de líneas.

Actualmente el proyecto alcanza:
- 97% cobertura total
- 95% cobertura de ramas

Por lo tanto, Maven ejecuta las pruebas correctamente
sin generar errores de calidad.

## Evidencia de ejecución exitosa

### BUILD SUCCESS con validación de cobertura
![BUILD SUCCESS](capturas/Captura 11.png)
