# Ejercicios: formularios y conversión de tipos en PHP

En cada ejercicio crea un fichero `.php` que contenga un formulario HTML y el
código PHP que procesa sus datos. Combina en el mismo fichero los fragmentos
HTML y PHP del enunciado. Abre la página desde el navegador mediante Apache;
no ejecutes estos programas desde la terminal con `php ejercicio.php`.

Los formularios utilizarán `method="post"`. El atributo `name` de cada campo
indica la clave con la que PHP recibe el dato en `$_POST`. Aunque el campo sea
numérico, el valor llega como texto: compruébalo con `is_numeric()` y
conviértelo a `(int)` o `(float)` antes de calcular.

Los cuatro primeros ejercicios incluyen más ayuda; a partir del ejercicio 5,
resuélvelos de forma independiente. Consulta la teoría de
[formularios, entradas y conversión de tipos](10-form-casting-teoria.md) y
[condiciones en PHP](06-condiciones-teoria.md).

## Ejercicio 1: Área de un triángulo (con mucha ayuda)

Este ejercicio sustituye el cálculo del área del rectángulo explicado en la
teoría. Pide la base y la altura de un triángulo, calcula su área con la
fórmula `base × altura / 2` y muestra el resultado.

Formulario:

```html
<form method="post" action="">
  <label for="base">Base:</label>
  <input type="number" id="base" name="base" min="0" step="any" required>
  <label for="altura">Altura:</label>
  <input type="number" id="altura" name="altura" min="0" step="any" required>
  <button type="submit">Calcular área</button>
</form>
```

Completa el código PHP que procesa el formulario:

```php linenums="1"
<?php
$enviado = $_SERVER["REQUEST_METHOD"] === "POST";
$base_texto = $_POST["base"] ?? "";
$altura_texto = $_POST["altura"] ?? "";

if ($enviado && is_numeric($base_texto) && is_numeric($altura_texto)) {
    $base = (float) $base_texto;
    $altura = (float) $altura_texto;

    // Calcula el área del triángulo.
    // ESCRIBE AQUÍ LA FÓRMULA

    // Muestra el resultado dentro de un párrafo HTML.
    // ESCRIBE AQUÍ CÓMO MOSTRAR EL ÁREA
} elseif ($enviado) {
    echo "<p>Introduce una base y una altura válidas.</p>";
}
?>
```

## Ejercicio 2: Área de un trapecio (con ayuda media)

Este ejercicio sustituye el cálculo del área del círculo de la teoría. Pide
las dos bases y la altura de un trapecio y calcula
`(base mayor + base menor) × altura / 2`.

Formulario:

```html
<form method="post" action="">
  <label for="base_mayor">Base mayor:</label>
  <input type="number" id="base_mayor" name="base_mayor" min="0" step="any" required>
  <label for="base_menor">Base menor:</label>
  <input type="number" id="base_menor" name="base_menor" min="0" step="any" required>
  <label for="altura">Altura:</label>
  <input type="number" id="altura" name="altura" min="0" step="any" required>
  <button type="submit">Calcular área</button>
</form>
```

Procesamiento en PHP:

```php linenums="1"
<?php
$enviado = $_SERVER["REQUEST_METHOD"] === "POST";
$base_mayor_texto = $_POST["base_mayor"] ?? "";
$base_menor_texto = $_POST["base_menor"] ?? "";
$altura_texto = $_POST["altura"] ?? "";

if (
    $enviado
    && is_numeric($base_mayor_texto)
    && is_numeric($base_menor_texto)
    && is_numeric($altura_texto)
) {
    $base_mayor = (float) $base_mayor_texto;
    $base_menor = (float) $base_menor_texto;
    $altura = (float) $altura_texto;

    // Calcula el área del trapecio y muestra el resultado.
    // COMPLETA EL CÁLCULO Y LA SALIDA HTML
} elseif ($enviado) {
    echo "<p>Introduce valores válidos.</p>";
}
?>
```

## Ejercicio 3: Cálculo de descuento (con poca ayuda)

Pide el precio original de un producto y un porcentaje de descuento. Calcula
el importe descontado y el precio final. Muestra los importes con dos
decimales mediante `number_format()`.

Formulario:

```html
<form method="post" action="">
  <label for="precio">Precio original:</label>
  <input type="number" id="precio" name="precio" min="0" step="any" required>
  <label for="porcentaje">Descuento (%):</label>
  <input type="number" id="porcentaje" name="porcentaje" min="0" max="100" step="any" required>
  <button type="submit">Calcular precio</button>
</form>
```

```php linenums="1"
<?php
$enviado = $_SERVER["REQUEST_METHOD"] === "POST";
$precio_texto = $_POST["precio"] ?? "";
$porcentaje_texto = $_POST["porcentaje"] ?? "";

if ($enviado && is_numeric($precio_texto) && is_numeric($porcentaje_texto)) {
    $precio = (float) $precio_texto;
    $porcentaje = (float) $porcentaje_texto;

    // Calcula el descuento: precio × porcentaje / 100.
    // COMPLETA EL CÁLCULO DEL DESCUENTO

    // Calcula el precio final: precio - descuento.
    // COMPLETA EL CÁLCULO DEL PRECIO FINAL

    // Muestra el precio final con dos decimales usando number_format().
} elseif ($enviado) {
    echo "<p>Introduce un precio y un porcentaje válidos.</p>";
}
?>
```

## Ejercicio 4: Mayor de dos números (casi sin ayuda)

Pide dos números y determina cuál es el mayor. Si son iguales, indícalo.
Utiliza condiciones y muestra el resultado en la página.

Formulario:

```html
<form method="post" action="">
  <label for="numero1">Primer número:</label>
  <input type="number" id="numero1" name="numero1" step="any" required>
  <label for="numero2">Segundo número:</label>
  <input type="number" id="numero2" name="numero2" step="any" required>
  <button type="submit">Comparar</button>
</form>
```

```php linenums="1"
<?php
$enviado = $_SERVER["REQUEST_METHOD"] === "POST";
$numero1_texto = $_POST["numero1"] ?? "";
$numero2_texto = $_POST["numero2"] ?? "";

if ($enviado && is_numeric($numero1_texto) && is_numeric($numero2_texto)) {
    $numero1 = (float) $numero1_texto;
    $numero2 = (float) $numero2_texto;

    // Usa if, elseif y else para comparar los dos números.
    // Muestra cada resultado con echo y etiquetas HTML.
} elseif ($enviado) {
    echo "<p>Introduce dos números válidos.</p>";
}
?>
```

## Ejercicio 5: Velocidad media

Pide una distancia en kilómetros y el tiempo empleado en horas. Calcula la
velocidad media con la fórmula `velocidad = distancia / tiempo`. El tiempo
debe ser mayor que cero. Muestra el resultado en kilómetros por hora.

```html
<form method="post" action="">
  <label for="distancia">Distancia (km):</label>
  <input type="number" id="distancia" name="distancia" min="0" step="any" required>
  <label for="tiempo">Tiempo (h):</label>
  <input type="number" id="tiempo" name="tiempo" min="0" step="any" required>
  <button type="submit">Calcular velocidad</button>
</form>
```

```php linenums="1"
<?php
$enviado = $_SERVER["REQUEST_METHOD"] === "POST";
$distancia_texto = $_POST["distancia"] ?? "";
$tiempo_texto = $_POST["tiempo"] ?? "";

// Comprueba que se han enviado números válidos y que el tiempo es mayor que 0.
// Convierte los datos a float, calcula la velocidad y muestra el resultado.
?>
```

## Ejercicio 6: Validador de número par o impar

Pide un número entero y determina si es par o impar. Utiliza el operador
módulo (`%`) para comprobar el resto de dividirlo entre `2`.

```html
<form method="post" action="">
  <label for="numero">Número entero:</label>
  <input type="number" id="numero" name="numero" step="1" required>
  <button type="submit">Comprobar</button>
</form>
```

```php linenums="1"
<?php
$enviado = $_SERVER["REQUEST_METHOD"] === "POST";
$numero_texto = $_POST["numero"] ?? "";

// Comprueba el dato, conviértelo a int y usa el operador %.
// Muestra si el número es par o impar.
?>
```

## Ejercicio 7: Coste de un viaje en coche

Este ejercicio sustituye el ejemplo de factura con IVA y cupón de la teoría.
Pide la distancia del viaje, el consumo del coche en litros cada 100 km y el
precio del combustible por litro. Calcula los litros consumidos y el coste
total del viaje.

Fórmulas:

- Litros consumidos: `distancia × consumo / 100`.
- Coste: `litros consumidos × precio por litro`.

```html
<form method="post" action="">
  <label for="distancia">Distancia del viaje (km):</label>
  <input type="number" id="distancia" name="distancia" min="0" step="any" required>
  <label for="consumo">Consumo (litros cada 100 km):</label>
  <input type="number" id="consumo" name="consumo" min="0" step="any" required>
  <label for="precio_litro">Precio por litro (€):</label>
  <input type="number" id="precio_litro" name="precio_litro" min="0" step="any" required>
  <button type="submit">Calcular coste</button>
</form>
```

```php linenums="1"
<?php
$enviado = $_SERVER["REQUEST_METHOD"] === "POST";
$distancia_texto = $_POST["distancia"] ?? "";
$consumo_texto = $_POST["consumo"] ?? "";
$precio_texto = $_POST["precio_litro"] ?? "";

// Comprueba los tres datos con is_numeric().
// Convierte los valores a float y calcula los litros consumidos y el coste.
// Muestra los resultados con dos decimales usando number_format().
?>
```

## Ejercicio 8: Clasificador de edades

Pide la edad de una persona y clasifícala en una de estas categorías:

- Niño: menos de 13 años.
- Adolescente: de 13 a 17 años.
- Adulto: de 18 a 64 años.
- Jubilado: 65 años o más.

Muestra la edad y la clasificación.

```html
<form method="post" action="">
  <label for="edad">Edad:</label>
  <input type="number" id="edad" name="edad" min="0" step="1" required>
  <button type="submit">Clasificar</button>
</form>
```

```php linenums="1"
<?php
$enviado = $_SERVER["REQUEST_METHOD"] === "POST";
$edad_texto = $_POST["edad"] ?? "";

// Comprueba el dato y conviértelo a int.
// Usa if, elseif y else para determinar la categoría.
// Muestra la edad y la categoría dentro de la página.
?>
```

## Ejercicio 9: Conversor de moneda con validación

Pide una cantidad en euros y una moneda de destino (`USD`, `GBP` o `JPY`).
Utiliza estos tipos de cambio:

- 1 EUR = 1,10 USD
- 1 EUR = 0,86 GBP
- 1 EUR = 130 JPY

Convierte la cantidad y muestra el resultado. Si la moneda no es una de las
tres indicadas, muestra un mensaje de error.

```html
<form method="post" action="">
  <label for="euros">Cantidad en euros:</label>
  <input type="number" id="euros" name="euros" min="0" step="any" required>
  <label for="moneda">Moneda de destino:</label>
  <select id="moneda" name="moneda">
    <option value="USD">USD</option>
    <option value="GBP">GBP</option>
    <option value="JPY">JPY</option>
  </select>
  <button type="submit">Convertir</button>
</form>
```

```php linenums="1"
<?php
$enviado = $_SERVER["REQUEST_METHOD"] === "POST";
$euros_texto = $_POST["euros"] ?? "";
$moneda = $_POST["moneda"] ?? "";

// Comprueba la cantidad con is_numeric().
// Usa condiciones para aplicar el cambio correspondiente a USD, GBP o JPY.
// Muestra un error si la moneda recibida no es válida.
?>
```

## Ejercicio 10: Calculadora de bonificación salarial

Pide el salario base de una persona y los años trabajados en la empresa.
Calcula la bonificación según esta escala:

| Años trabajados | Bonificación |
| --- | --- |
| Menos de 2 | 0 % |
| De 2 a 5 | 5 % |
| De 6 a 10 | 10 % |
| Más de 10 | 15 % |

Muestra el salario base, el importe de la bonificación y el salario total.

```html
<form method="post" action="">
  <label for="salario">Salario base (€):</label>
  <input type="number" id="salario" name="salario" min="0" step="any" required>
  <label for="anos">Años trabajados:</label>
  <input type="number" id="anos" name="anos" min="0" step="1" required>
  <button type="submit">Calcular salario</button>
</form>
```

```php linenums="1"
<?php
$enviado = $_SERVER["REQUEST_METHOD"] === "POST";
$salario_texto = $_POST["salario"] ?? "";
$anos_texto = $_POST["anos"] ?? "";

// Comprueba los datos y conviértelos al tipo adecuado.
// Usa condiciones para seleccionar el porcentaje de bonificación.
// Calcula el importe y el salario total; muestra el desglose.
?>
```

## Ejercicios adicionales: clasificación por rangos

En estos ejercicios debes recoger el valor en un formulario y clasificarlo
usando `if`, `elseif` y `else`. Comprueba los límites de cada tramo para que
ningún valor quede sin clasificar.

### Ejercicio 11: Clasificación de un número entero

Pide un número entero y clasifícalo en uno de estos tramos:

- Menor que `0`: negativo.
- Igual a `0`: cero.
- Mayor que `0` y menor que `100`: positivo menor que cien.
- `100` o más: cien o más.

```html
<form method="post" action="">
  <label for="numero">Número entero:</label>
  <input type="number" id="numero" name="numero" step="1" required>
  <button type="submit">Clasificar</button>
</form>
```

```php linenums="1"
<?php
$enviado = $_SERVER["REQUEST_METHOD"] === "POST";
$numero_texto = $_POST["numero"] ?? "";

// Comprueba el valor, conviértelo a int y clasifícalo con condiciones.
?>
```

### Ejercicio 12: Consumo mensual de datos móviles

Pide el consumo mensual en gigabytes (GB) y clasifícalo:

- Menor que `0`: valor no válido.
- Desde `0` hasta menos de `2`: consumo bajo.
- Desde `2` hasta menos de `10`: consumo moderado.
- Desde `10` hasta menos de `20`: consumo alto.
- `20` o más: consumo muy alto.

```html
<form method="post" action="">
  <label for="consumo">Consumo mensual (GB):</label>
  <input type="number" id="consumo" name="consumo" step="any" required>
  <button type="submit">Clasificar</button>
</form>
```

```php linenums="1"
<?php
$enviado = $_SERVER["REQUEST_METHOD"] === "POST";
$consumo_texto = $_POST["consumo"] ?? "";

// Comprueba el valor, conviértelo a float y clasifícalo con condiciones.
?>
```

### Ejercicio 13: Clasificación del nivel de ruido

Pide un nivel de ruido en decibelios (dB) y clasifícalo:

- Menor que `30`: muy bajo.
- Desde `30` hasta menos de `60`: bajo.
- Desde `60` hasta menos de `85`: moderado.
- `85` o más: alto.

```html
<form method="post" action="">
  <label for="ruido">Nivel de ruido (dB):</label>
  <input type="number" id="ruido" name="ruido" min="0" step="any" required>
  <button type="submit">Clasificar</button>
</form>
```

```php linenums="1"
<?php
$enviado = $_SERVER["REQUEST_METHOD"] === "POST";
$ruido_texto = $_POST["ruido"] ?? "";

// Comprueba el valor, conviértelo a float y clasifícalo con condiciones.
?>
```

## Repaso

En estos ejercicios practicarás:

- Crear formularios HTML con `method="post"` y campos con `name`.
- Recibir datos desde PHP mediante `$_POST`.
- Comprobar y convertir entradas a enteros y decimales.
- Aplicar fórmulas con datos enviados por el usuario.
- Usar comparaciones y condiciones para clasificar o validar datos.
- Mostrar resultados de cálculos y conversiones en una página web.
