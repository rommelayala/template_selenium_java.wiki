# Arquitectura.

***
### Para leer los archivos properties: 
![imagen](https://github.com/user-attachments/assets/a04c81ef-742d-4615-aa20-cf4e8b09e4be)
 
Desde este metodo: initializeProperties() Se cargan los properties al System

src/test/java/com/example/properties/EnvironmentProperties.java

Tienes getSystemProperty y setSystemProperty para guardar variables al Syystem

***
### Estructura 

![imagen](https://github.com/user-attachments/assets/b1b8a22b-87f8-4454-83bf-8f7b33d2d37d)


***
### Archivos principales

src/test/java/com/example/runners/RunCucumberTest.java -> Gestionado por TESTNG y le Indicas al framework donde estan los archivos feature y los stepDefinitions

![imagen](https://github.com/user-attachments/assets/79bed76c-eb5a-49e0-a595-8d855a2af02c)

src/test/java/com/example/testScripts/SeleniumSpec.java
Van todos los metodos relacionados con Selenium Web esta extiende la clase WebDriverSetup que es la que inicializa y configura el webdriver el cual esta diseñado para ser unico por Thread, tambien es la que cierra el browser
![image](https://github.com/user-attachments/assets/afd3e4ed-e40d-48bb-b62e-cd947a751bda)




