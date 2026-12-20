# Kata  - 

## Objetivo de la entrega
La kata 7 consiste en automatizar la integración y entrega de un proyecto usando Github Actions, definiendo un workflow que prepara el entorno y ejecuta las pruebas. Al añadir un nuevo tag de release sube de forma automática el programa.

## Dependencias y versión de JDK
JDK Version 27

io.javalin 7.3.0
org.slf4j 2.0.20
com.google.code.gson 2.15.0
org.junit.jupiter 5.11.4

## Estructura de la entrega y clases principales
```
.
├── applications
│   ├── fibonacci-client
│   │   ├── pom.xml
│   │   └── src
│   │       ├── main
│   │       │   └── java
│   │       │       └── kata5
│   │       │           ├── FibonacciClient.java
│   │       │           └── Main.java
│   │       └── test
│   │           └── java
│   │               └── kata5
│   │                   └── FibonacciClientTest.java
│   └── fibonacci-service
│       ├── pom.xml
│       └── src
│           ├── main
│           │   └── java
│           │       └── kata5
│           │           ├── Fibonacci.java
│           │           ├── Main.java
│           │           └── Webservice.java
│           └── test
│               └── java
│                   └── kata5
│                       ├── FibonacciTest.java
│                       └── WebserviceTest.java
└── pom.xml
```

## Evidencias de verificación o pruebas realizadas
Verificación comprobable desde la ventana de Github Actions.
