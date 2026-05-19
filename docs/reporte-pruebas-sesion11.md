# Reporte de Pruebas - Sesión 11

## Pruebas ejecutadas
- ProductoControllerIntegrationTest
- ProductoServiceConcurrencyTest
- ProductoApiConcurrencyTest (opcional)

## Resultado
BUILD SUCCESS

## Evidencias

### Captura de mvn test
![Maven Test](capturas/Captura de pantalla 2026-05-19 072317.png)

### Captura del endpoint /productos
![Endpoint Productos](capturas/Captura de pantalla 2026-05-19 072835.png)

## Conclusión
La API responde correctamente y el servicio mantiene consistencia básica ante solicitudes concurrentes.