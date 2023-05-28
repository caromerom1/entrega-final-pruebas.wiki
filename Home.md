# Pros y Contras de Herramientas

## Cypress

### Pros

* Permite ejecutar pruebas directamente en el navegador, lo que se traduce en un control completo de la aplicación y una mayor visibilidad cobre el comportamiento de la prueba durante su ejecución.

* Es un framework facil de instalar y configurar, lo que le permite al desarrollador realizar las pruebas de forma más rápida y sencilla.

* Permite ver en tiempo real la ejecución de las pruebas, lo que se traduce en una mayor facilidad para detectar los errores, por otro lado permite realizar pruebas interactivas en la interfaz de usuario que es muy intuitiva.

### Contras

* Es un framework que esta limitado solo a aplicaciones web.

* Tiene soporte limitado para cietos navegadores, lo que limita la compatibilidad de esta herramienta.

* La versión gratuita de cypress no permite realizar pruebas en paralelo, lo que limita la implementación de la herramienta.

## Resemble JS

### Pros

* Soporta muchos tipos de imagen como JPG, PNG y GIF lo cual brinda flexibilidad adicional a la hora de hacer comparaciones.

* Comparación visual precisa: Se hace uso de algoritmos para analizar las diferencias visuales de cada imagen pixel por pixel lo cual permite detectar de forma precisa diferencias entre estas sin importar lo pequeños.

* Ofrece muchas facilidades para configurar la librería que permite modificar parámetros como el umbral de diferencia proporcionando un análisis tan flexible como se desee.

* Genera informes visuales tan detallados como se desee de las diferencias entre las imágenes presentados en un layout que permite comprenderlos con facilidad.

* Es sencillo adaptarlo a distintos flujos de desarrollo sin importar si poseen o no una interfaz gráfica (GUI). Esto permite integrarlo fácilmente con ambientes en el front y el back.

### Contras

* No es posible detectar cambios estructurales puesto que solamente compara respecto a la apariencia visual.

* Cualquier cambio menor como un pixel o un color puede causar diferencias significativas en los resultados del reporte.

* El rendimiento se ve considerablemente afectado en imágenes grandes

* Si la persona que trabaja con la herramienta, no conoce de JavaScript, puede llegar a afectar los resultados de las pruebas puesto que si este se deshabilita en el navegador, no será posible ejecutar las pruebas y este error no será muy fácil de resolver. Además, al ser configurado en JSON, puede que la persona tampoco conozca mucho del mismo.

## Monkey-Cypress

### Pros

* Permite detectar con anterioridad los posibles errores que haya en la aplicación

* Permite una cobertura de pruebas amplia

* Permite una mayor eficiencia en el tiempo de desarrollo

### Contras

* Se pueden presentar falsos positivos

* Tiempos de ejecución altos

* Tiene dependencia a la interfaz de usuario

* Complejidad de configuración es muy alta

## RipPuppet

### Pros

* Fácil de usar

* Captura información y genera reportes de esta

* Las pruebas son automáticas ya que no se necesita definir ningún escenario de pruebas

### Contras

* No es fácil de configurar y hay que cambiar versiones de las dependencias para hacer que funcione

* Consumo alto de recursos

* Dependencia de Chromium y Firefox

* Si el sitio web bloquea la ejecución de bots, es imposible usar esta herramienta