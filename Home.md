# Arquitectura.

***
### Para leer los archivos properties:  

![image](https://github.com/user-attachments/assets/633683fa-d69c-438a-9d63-f1020618b606)

***
### Estructura inicial

![image](https://github.com/user-attachments/assets/c7030236-8e96-42d3-a507-e8e8c84b3a9a)

***
### Archivos principales

src/test/java/com/example/runners/RunCucumberTest.java -> Gestionado por TESTNG y le Indicas al framework donde estan los archivos feature y los stepDefinitions

![imagen](https://github.com/user-attachments/assets/79bed76c-eb5a-49e0-a595-8d855a2af02c)

src/test/java/com/example/testScripts/SeleniumSpec.java
Van todos los metodos relacionados con Selenium Web esta extiende la clase WebDriverSetup que es la que inicializa y configura el webdriver el cual esta diseñado para ser unico por Thread, tambien es la que cierra el browser
![image](https://github.com/user-attachments/assets/afd3e4ed-e40d-48bb-b62e-cd947a751bda)




