# Reporte de Pruebas - Sesión 12

## Pruebas ejecutadas

- ProductoControllerIntegrationTest
- Verificación de endpoint /productos
- Verificación de endpoint /productos/existe
- Pruebas de integración REST con MockMvc

---

## Resultado

BUILD SUCCESS

---

## Evidencias

### Captura de mvn test
![Maven Test](capturas/CAPTURA 3.png)

### Captura del archivo ProductoControllerIntegrationTest.java
![Integration Test](capturas/CAPTURA2.png)

### Captura del repositorio con commit realizado
![Git Commit](capturas/CAPTURA 4.png)

---

## Explicación del flujo

El flujo de pruebas funciona utilizando MockMvc para simular solicitudes HTTP hacia los endpoints REST del Controller.

1. MockMvc envía solicitudes GET, POST y DELETE.
2. El Controller recibe la petición y procesa los parámetros.
3. El Controller llama a ProductoService.
4. ProductoService ejecuta la lógica de negocio sobre la lista de productos.
5. Finalmente el resultado retorna como respuesta HTTP validada por las pruebas.

---

## Conclusión

Las pruebas de integración REST validan correctamente la comunicación entre MockMvc, Controller y Service, asegurando que los endpoints funcionen adecuadamente.