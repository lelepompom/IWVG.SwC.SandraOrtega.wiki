Welcome to the IWVG.SwC.SandraOrtega wiki! Aquí se describen las ampliaciones del proyecto:



# Point:
Se parte de la clase Point, que maneja dos coordenadas: 'x' e 'y'. Se pide:
### Aumentar a una tercera coordenada
1. Controlar una tercera coordenada 'z': 
   * Declarar la nueva variable 'z' 
   * Adaptar los contructores de la clase.
1. Teniendo en cuenta la coordenada 'z', adaptar los métodos:
   * module()
   * phase()
   * translateOrigin()
   * toString()
1. Crear el método getZ() que devuelva la coordenada 'z'.
1. Teniendo en cuenta la coordenada 'z: 1', adaptar los test:
   * testPointIntInt()
   * testPointInt
   * testPoint()
   * testModule()
   * testPhase()
   * testTranslateOrigin() al origen (1,1,0)



# User:
Se parte de la clase User, que maneja 'id', 'name' y 'familyName'. Se pide:
### Presentar el nombre en mayúsculas
1. Crear el método nameToUpperCase() que pase 'name' a mayúsculas
1. Crear el test testNameToUpperCase() para ' name: "federico" '



# DecimalCollection:
Se parte de la clase DecimalCollection, que maneja una colección de valores decimales de tipo double. Se pide:
### Incluir el método menor
1. Crear el método lower() que:
   * Compruebe que la colección exista y no esté vacía
   * Lance una excepción en caso contrario
   * Devuelva el valor menor de la colección
1. Crear el test testLower() que:
   * Compruebe que el valor menor es '-1'
1. Crear el test testLowerArithmeticExceptionIfEmpty() que:
   * Compruebe que se lanza la excepción en la llamada a lower() si la colección está vacía




# Fraction:
Se parte de la clase Fraction, que maneja un numerador y un denominador. Se pide:
### Incluir los métodos isPropia e isImpropia 
1. Crear el método isPropia() que:
   * Devuelva true si numerador < denominador
   * Devuelva false en caso contrario
1. Crear el método isImpropia() que:
   * Devuelva true si numerador > denominador
   * Devuelva false en caso contrario
1. En FractionTest, definir una nueva fracción que sea propia, 'propiaFraction'
1. Crear el test testIsPropia() que:
   * Compruebe el valor true para 'propiaFraction'
1. Crear el test testIsImPropia() que :
   * Compruebe el valor false para 'propiaFraction'


### Incluir el método isEquivalente
1. Crear el método isEquivalent() que:
   * Devuelva true si dos fracciones son equivalentes. _Dos fracciones son equivalentes cuando el producto de extremos es igual al producto de medios_
   * Devuelva false en caso contrario
1. En FractionTest, definir una nueva fracción que sea equivalente a 'fraction', 'equivalentFraction'
1. Crear el test testIsEquivalent() que:
   * Compruebe el valor true para 'fraction' y 'equivalentFraction'


### Incluir métodos para comparar fracciones: mayor, menor
1. Crear el método higherFraction() que:
   * Compare dos fracciones
   * Devuelva la mayor
1. Crear el método lowerFraction() que:
   * Compare dos fracciones
   * Devuelva la menor
1. En FractionTest, definir la fracción 'higherFraction', mayor que 'fraction'
1. Crear el test testHigherFraction() que:
   * Compruebe que 'higherFraction' es mayor que 'fraction'
1. Crear el test testLowerFraction() que :
   * Compruebe que 'fraction' es menor que 'higherFraction'


