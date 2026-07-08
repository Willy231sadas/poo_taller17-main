# Taller 17 - Pruebas Externas y Encapsulación en Go

## Estudiante

**Nombre:** Willy Matias Mendoza Ollague 

**Materia:** Programación Orientada a Objetos

**Taller:** 17

---

# Objetivo

Comprobar el funcionamiento de la encapsulación en Go mediante la creación de pruebas externas que verifiquen el acceso a los métodos públicos del paquete `banco` y demuestren que los métodos y atributos privados no pueden ser utilizados desde otros paquetes.

---

# Archivos modificados

Se modificaron o agregaron los siguientes archivos del proyecto:

- `banco/cuenta.go`
- `banco/cuenta_test.go`
- `banco/cuenta_externo_test.go`

---

# Métodos utilizados

## Métodos públicos

- `NuevaCuenta()`
- `Depositar()`
- `ObtenerSaldo()`

## Métodos y elementos privados verificados

- `calcularInteres()`
- `nuevaCuentaPrivada()`
- `saldo`

---

# Pruebas ejecutadas

Se ejecutó el siguiente comando:

```bash
go test ./... -v
```

Resultado obtenido:

```text
=== RUN   TestAccesoPublico
=== RUN   TestAccesoPublico/Puedo_usar_función_pública_NuevaCuenta
=== RUN   TestAccesoPublico/NO_puedo_usar_función_privada_nuevaCuentaPrivada
=== RUN   TestAccesoPublico/NO_puedo_acceder_a_campo_privado_saldo
=== RUN   TestAccesoPublico/NO_puedo_usar_método_privado_calcularInteres
--- PASS: TestAccesoPublico (0.00s)

=== RUN   TestFlujoCompletoPublico
--- PASS: TestFlujoCompletoPublico (0.00s)

PASS
ok      banco
```

Todas las pruebas finalizaron correctamente.

---

# Comparación entre la ejecución anterior y la nueva

En la ejecución anterior se realizaban principalmente pruebas internas sobre la estructura `Cuenta`, incluyendo el acceso a métodos privados desde el mismo paquete.

En esta nueva ejecución se agregaron pruebas externas utilizando el paquete `banco_test`, verificando únicamente la interfaz pública del paquete y comprobando que los elementos privados no pueden ser utilizados desde otro paquete.

Las nuevas pruebas son:

- TestAccesoPublico
- TestFlujoCompletoPublico

Estas pruebas demuestran el correcto funcionamiento de la encapsulación implementada en Go.

---

# Análisis

## ¿Qué nuevas pruebas aparecen en la ejecución?

Las nuevas pruebas son:

- TestAccesoPublico
- TestFlujoCompletoPublico

Dentro de `TestAccesoPublico` también se verifican varios escenarios relacionados con el acceso a funciones públicas y privadas.

---

## ¿Qué métodos o funcionalidades adicionales se están probando?

Se prueban los métodos públicos:

- `NuevaCuenta()`
- `Depositar()`
- `ObtenerSaldo()`

Además, se verifica que no sea posible acceder a:

- `nuevaCuentaPrivada()`
- `calcularInteres()`
- `saldo`

desde un paquete externo.

---

## ¿Cómo se refleja en los resultados el hecho de que los nuevos métodos son privados?

Las pruebas muestran que únicamente pueden utilizarse los métodos públicos. Los intentos de acceder a funciones o atributos privados permanecen comentados porque, si se descomentan, el proyecto no compila. Esto demuestra que Go protege automáticamente los elementos privados de un paquete.

---

## ¿Qué diferencias observas en la cobertura de pruebas entre ambas ejecuciones?

En la ejecución anterior se evaluaban tanto los métodos públicos como los privados mediante pruebas internas.

En esta nueva ejecución únicamente se prueba la API pública del paquete, simulando el uso que tendría cualquier otro programa que importe el paquete `banco`. Esto permite comprobar que la encapsulación funciona correctamente y que la implementación interna permanece protegida.

---

## ¿Qué aprendizaje obtienes sobre la encapsulación en Go?

Aprendí que Go implementa la encapsulación mediante la visibilidad de los identificadores. Los elementos cuyo nombre comienza con letra mayúscula son públicos y pueden utilizarse desde otros paquetes, mientras que los que comienzan con letra minúscula permanecen privados. Esto protege la información interna del programa y obliga a interactuar con el paquete únicamente a través de su interfaz pública.

---

# Reflexión personal

Durante este taller comprendí mejor cómo funcionan las pruebas externas en Go y la importancia de la encapsulación entre paquetes. Aprendí que las pruebas externas representan el comportamiento real de cualquier programa que utilice el paquete, ya que únicamente tienen acceso a los métodos públicos. También reforcé el uso de pruebas unitarias para verificar el correcto funcionamiento del código y la protección de la información interna.

El uso de inteligencia artificial fue una herramienta de apoyo para comprender los conceptos, resolver dudas y organizar la documentación del proyecto. Todo el código fue revisado y comprendido antes de ser utilizado.

---

# Conclusión

Se implementaron correctamente las pruebas externas del paquete `banco`, verificando el funcionamiento de la interfaz pública y comprobando que los métodos y atributos privados permanecen protegidos. Las pruebas unitarias finalizaron exitosamente con estado **PASS**, demostrando el correcto funcionamiento de la encapsulación en Go.