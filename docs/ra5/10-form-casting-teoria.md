# Entrada de datos y conversión de tipos en PHP

En una aplicación web, el usuario introduce los datos en un formulario HTML.
El navegador envía esos datos al servidor y PHP los recibe, los procesa y
genera una respuesta HTML. Para probar estos ejemplos necesitas Apache con
PHP instalado y configurado; consulta la guía de
[Apache y PHP-FPM](08-configurar-apache-y-php.md).

Guarda cada ejemplo en un fichero `.php` dentro del directorio servido por
Apache y ábrelo desde el navegador mediante una dirección `http://...`. No
basta con abrir el fichero directamente desde el disco: el servidor debe
procesar el código PHP.

## 1. Formularios HTML y envío de datos a PHP

Un formulario se escribe con la etiqueta `<form>`. Cada campo necesita un
atributo `name`: ese nombre permite a PHP identificar el valor recibido. El
atributo `method` indica cómo se envían los datos. En esta unidad utilizaremos
principalmente `POST`:

```html
<form method="post" action="">
  <label for="nombre">¿Cuál es tu nombre?</label>
  <input type="text" id="nombre" name="nombre" required>
  <button type="submit">Enviar</button>
</form>
```

`action=""` envía el formulario al mismo fichero que muestra el formulario.
Cuando se pulsa el botón, el navegador envía una petición HTTP y PHP recibe los
valores en la variable superglobal `$_POST`. Por ejemplo, el campo
`name="nombre"` se consulta como `$_POST["nombre"]`.

Los valores enviados por un formulario llegan como texto (`string`), incluso
si el campo representa una edad o un precio. Además, un campo puede no estar
enviado, así que comprobaremos que existe antes de utilizarlo.

También existe el método `GET`, cuyos valores aparecen en la dirección web y
se consultan con `$_GET`. Puede ser apropiado para búsquedas; para los
formularios de esta unidad usaremos `POST`. `POST` no cifra los datos: para
proteger la comunicación cuando sea necesario se utiliza HTTPS.

Al mostrar en una página texto escrito por el usuario, utiliza
`htmlspecialchars()` para que el navegador lo trate como texto y no como
código HTML:

```php
htmlspecialchars($texto, ENT_QUOTES, "UTF-8")
```

## 2. Leer un dato de texto

El programa comprueba que la petición se ha enviado con `POST`, recoge el
campo `nombre` y muestra un saludo:

```php linenums="1"
<?php
$nombre = "";
$enviado = $_SERVER["REQUEST_METHOD"] === "POST";

if ($enviado) {
    $nombre = $_POST["nombre"] ?? "";
}
?>
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <title>Saludo</title>
</head>
<body>
  <form method="post" action="">
    <label for="nombre">¿Cuál es tu nombre?</label>
    <input type="text" id="nombre" name="nombre" required>
    <button type="submit">Enviar</button>
  </form>

  <?php if ($enviado && is_string($nombre)): ?>
    <p>¡Hola, <?= htmlspecialchars($nombre, ENT_QUOTES, "UTF-8") ?>!</p>
    <p>Qué gusto conocerte,
      <?= htmlspecialchars($nombre, ENT_QUOTES, "UTF-8") ?>.</p>
  <?php endif; ?>
</body>
</html>
```

El formulario y el código PHP pueden estar en el mismo fichero. La primera
vez que se abre, se muestra el formulario; después de enviarlo, la petición
contiene los datos y PHP también muestra el saludo.

## 3. La entrada del formulario se recibe como texto

Aunque el campo sea para escribir un número, PHP recibe el valor como una
cadena. Puedes comprobarlo con `gettype()`:

```php linenums="1"
<?php
$enviado = $_SERVER["REQUEST_METHOD"] === "POST";
$entrada = $_POST["numero"] ?? "";
?>
<form method="post" action="">
  <label for="numero">Escribe un número:</label>
  <input type="text" id="numero" name="numero" required>
  <button type="submit">Enviar</button>
</form>

<?php if ($enviado && is_string($entrada)): ?>
  <p>El valor es: <?= htmlspecialchars($entrada, ENT_QUOTES, "UTF-8") ?></p>
  <p>El tipo de dato es: <?= gettype($entrada) ?></p>
<?php endif; ?>
```

Si introduces `42`, el contenido de `$entrada` sigue siendo el texto `"42"`.
Para hacer cálculos, convierte la entrada al tipo numérico que corresponda.

En PHP, el operador punto (`.`) concatena cadenas. Por ejemplo, concatena
`"5"` y `"3"` para formar `"53"`. No es lo mismo que sumar dos números:

```php linenums="1"
<?php
$texto1 = "5";
$texto2 = "3";
$concatenacion = $texto1 . $texto2;
$suma = (int) $texto1 + (int) $texto2;

echo "<p>Texto unido: {$concatenacion}</p>"; // 53
echo "<p>Suma: {$suma}</p>";                 // 8
```

Aunque PHP puede convertir automáticamente algunas cadenas numéricas en
operaciones, es mejor convertir explícitamente las entradas antes de hacer
cálculos.

## 4. Convertir texto a números

En PHP se puede convertir un valor usando un *cast* (conversión de tipo). El
cast se escribe entre paréntesis antes del valor:

| Cast | Tipo resultante | Uso habitual |
| --- | --- | --- |
| `(int)` | Entero (`int`) | Edades, cantidades enteras |
| `(float)` | Decimal (`float`) | Precios, medidas y otros valores con decimales |

Este formulario pide una edad. PHP recibe el valor como texto y lo convierte a
entero antes de realizar el cálculo:

```php linenums="1"
<?php
$enviado = $_SERVER["REQUEST_METHOD"] === "POST";
$edad_texto = $_POST["edad"] ?? "";
?>
<form method="post" action="">
  <label for="edad">¿Cuántos años tienes?</label>
  <input type="number" id="edad" name="edad" min="0" required>
  <button type="submit">Enviar</button>
</form>

<?php if ($enviado && is_numeric($edad_texto)): ?>
  <?php $edad = (int) $edad_texto; ?>
  <p>En 5 años tendrás <?= $edad + 5 ?> años.</p>
<?php elseif ($enviado): ?>
  <p>Introduce una edad válida.</p>
<?php endif; ?>
```

Utiliza `(int)` cuando esperes un número entero y `(float)` cuando la entrada
pueda tener decimales:

```php linenums="1"
<?php
$enviado = $_SERVER["REQUEST_METHOD"] === "POST";
$peso_texto = $_POST["peso"] ?? "";
$altura_texto = $_POST["altura"] ?? "";
?>
<form method="post" action="">
  <label for="peso">Peso en kg:</label>
  <input type="number" id="peso" name="peso" min="0" step="any" required>
  <label for="altura">Altura en metros:</label>
  <input type="number" id="altura" name="altura" min="0" step="any" required>
  <button type="submit">Calcular IMC</button>
</form>

<?php if (
    $enviado
    && is_numeric($peso_texto)
    && is_numeric($altura_texto)
    && (float) $altura_texto > 0
): ?>
  <?php
  $peso = (float) $peso_texto;
  $altura = (float) $altura_texto;
  $imc = $peso / ($altura ** 2);
  ?>
  <p>Tu IMC es: <?= $imc ?></p>
<?php elseif ($enviado): ?>
  <p>Introduce un peso y una altura válidos. La altura debe ser mayor que cero.</p>
<?php endif; ?>
```

El atributo `step="any"` permite introducir valores decimales, por ejemplo
`1.75`. Las funciones `intval()` y `floatval()` también convierten a entero y
decimal, respectivamente. En estos apuntes usaremos principalmente los casts
`(int)` y `(float)`.

## 5. Validar antes de convertir

No conviertas una respuesta a número sin comprobar que contiene un valor
numérico. Por ejemplo, en PHP `(int) "hola"` da `0`. La función `is_numeric()`
permite comprobar la entrada antes de convertirla:

```php linenums="1"
<?php
$enviado = $_SERVER["REQUEST_METHOD"] === "POST";
$entrada = $_POST["numero"] ?? "";
?>
<form method="post" action="">
  <label for="numero">Introduce un número:</label>
  <input type="text" id="numero" name="numero" required>
  <button type="submit">Calcular el doble</button>
</form>

<?php if ($enviado && is_numeric($entrada)): ?>
  <?php $numero = (float) $entrada; ?>
  <p>El doble es: <?= $numero * 2 ?></p>
<?php elseif ($enviado): ?>
  <p>La entrada no es un número válido.</p>
<?php endif; ?>
```

Un cast `(int)` elimina la parte decimal; por ejemplo, `(int) "3.14"` produce
`3`. Si necesitas conservar los decimales, usa `(float)`.

Los atributos HTML como `required`, `min` y `type="number"` ayudan al usuario
en el navegador, pero no sustituyen la validación en PHP: los datos que llegan
al servidor siempre se deben comprobar.

## 6. Mostrar resultados y dar formato

Puedes mostrar texto y variables concatenándolos con `.` o interpolando las
variables en una cadena con comillas dobles:

```php
echo "<p>El área es: " . $area . "</p>";
echo "<p>El área es: {$area}</p>";
```

Para mostrar una cantidad con dos decimales, puedes utilizar
`number_format()`. Sus parámetros permiten indicar el número de decimales, el
separador decimal y el separador de millares:

```php linenums="1"
<?php
$precio = 1234.5;
echo "<p>" . number_format($precio, 2, ",", ".") . " €</p>";
// 1.234,50 €
```

En una página web no necesitamos `PHP_EOL` para saltar de línea: utilizamos
etiquetas HTML como `<p>` o `<br>`.

## 7. Ejemplo: calcular el área de un rectángulo

La fórmula del área es ancho multiplicado por alto. Como las medidas pueden
tener decimales, las convertimos a valores `float`:

```php linenums="1"
<?php
$enviado = $_SERVER["REQUEST_METHOD"] === "POST";
$ancho_texto = $_POST["ancho"] ?? "";
$alto_texto = $_POST["alto"] ?? "";
?>
<form method="post" action="">
  <label for="ancho">Ancho del rectángulo:</label>
  <input type="number" id="ancho" name="ancho" min="0" step="any" required>
  <label for="alto">Alto del rectángulo:</label>
  <input type="number" id="alto" name="alto" min="0" step="any" required>
  <button type="submit">Calcular área</button>
</form>

<?php if ($enviado && is_numeric($ancho_texto) && is_numeric($alto_texto)): ?>
  <?php
  $ancho = (float) $ancho_texto;
  $alto = (float) $alto_texto;
  $area = $ancho * $alto;
  ?>
  <p>El área del rectángulo es: <?= $area ?></p>
<?php elseif ($enviado): ?>
  <p>Introduce un ancho y un alto válidos.</p>
<?php endif; ?>
```

También se pueden enviar los datos necesarios para calcular el área de un
círculo. Usa `3.14159` como aproximación de π:

```php linenums="1"
<?php
$enviado = $_SERVER["REQUEST_METHOD"] === "POST";
$radio_texto = $_POST["radio"] ?? "";
?>
<form method="post" action="">
  <label for="radio">Radio del círculo:</label>
  <input type="number" id="radio" name="radio" min="0" step="any" required>
  <button type="submit">Calcular área</button>
</form>

<?php if ($enviado && is_numeric($radio_texto)): ?>
  <?php
  $radio = (float) $radio_texto;
  $pi = 3.14159;
  $area = $pi * ($radio ** 2);
  ?>
  <p>El área del círculo es: <?= $area ?></p>
<?php elseif ($enviado): ?>
  <p>Introduce un radio válido.</p>
<?php endif; ?>
```

## 8. Ejemplo: calculadora simple

El formulario envía dos números. Después de convertirlos, los operadores
realizan las operaciones matemáticas. Comprueba que el divisor no sea cero
antes de dividir:

```php linenums="1"
<?php
$enviado = $_SERVER["REQUEST_METHOD"] === "POST";
$numero1_texto = $_POST["numero1"] ?? "";
$numero2_texto = $_POST["numero2"] ?? "";
?>
<form method="post" action="">
  <label for="numero1">Primer número:</label>
  <input type="number" id="numero1" name="numero1" step="any" required>
  <label for="numero2">Segundo número:</label>
  <input type="number" id="numero2" name="numero2" step="any" required>
  <button type="submit">Calcular</button>
</form>

<?php if ($enviado && is_numeric($numero1_texto) && is_numeric($numero2_texto)): ?>
  <?php
  $numero1 = (float) $numero1_texto;
  $numero2 = (float) $numero2_texto;
  ?>
  <p><?= $numero1 ?> + <?= $numero2 ?> = <?= $numero1 + $numero2 ?></p>
  <p><?= $numero1 ?> - <?= $numero2 ?> = <?= $numero1 - $numero2 ?></p>
  <p><?= $numero1 ?> * <?= $numero2 ?> = <?= $numero1 * $numero2 ?></p>

  <?php if ($numero2 != 0): ?>
    <p><?= $numero1 ?> / <?= $numero2 ?> = <?= $numero1 / $numero2 ?></p>
  <?php else: ?>
    <p>No se puede dividir entre cero.</p>
  <?php endif; ?>
<?php elseif ($enviado): ?>
  <p>Introduce dos números válidos.</p>
<?php endif; ?>
```

## 9. Conceptos para los ejercicios

Los ejercicios combinan la entrada de formularios con conversiones, expresiones
y condiciones. Algunos recordatorios:

`**` eleva un número a una potencia, como en `$altura ** 2`; `%` obtiene el
resto de una división entera, que es `0` cuando un número es par.

Para decisiones se utilizan `if`, `elseif` y `else`. Las condiciones llevan
paréntesis y los bloques llaves; cada instrucción termina con `;`:

```php linenums="1"
<?php
if ($valor < 10) {
    echo "<p>Menor que 10</p>";
} elseif ($valor <= 20) {
    echo "<p>Entre 10 y 20</p>";
} else {
    echo "<p>Mayor que 20</p>";
}
```

Las comparaciones de cadenas se pueden hacer con `===`. Por ejemplo, un
formulario puede ofrecer una respuesta de sí o no con un menú:

```html
<form method="post" action="">
  <label for="subtotal">Subtotal de la factura:</label>
  <input type="number" id="subtotal" name="subtotal" min="0" step="any" required>
  <label for="cupon">¿Tienes un cupón?</label>
  <select id="cupon" name="cupon">
    <option value="no">No</option>
    <option value="si">Sí</option>
  </select>
  <button type="submit">Calcular total</button>
</form>
```

PHP recibe la respuesta en `$_POST["cupon"]`. Para una factura con cupón,
primero calcula el total con IVA y después aplica el descuento solo si la
respuesta es `"si"`:

```php
<?php
$subtotal = $_POST["subtotal"] ?? "";
$cupon = $_POST["cupon"] ?? "no";

if (is_numeric($subtotal) && in_array($cupon, ["si", "no"], true)) {
    $total = (float) $subtotal * 1.21;

    if ($cupon === "si") {
        $total = $total * 0.90;
    }

    echo "<p>Total: " . number_format($total, 2, ",", ".") . " €</p>";
}
```

Un descuento del 10 % se calcula multiplicando el importe con IVA por `0.10`
y restando ese descuento. En el ejemplo se obtiene el mismo resultado al
multiplicar el total por `0.90`.

## Comprueba lo aprendido

- ¿Dónde escribe el usuario los datos de una aplicación web? En los campos
  de un formulario HTML.
- ¿Qué atributo identifica cada dato que se envía? `name`.
- ¿Dónde recibe PHP los valores de un formulario enviado con `POST`? En
  `$_POST`; los valores llegan como cadenas de texto.
- ¿Cuál es la diferencia entre `(int)` y `(float)`? El primero convierte a
  entero y el segundo permite conservar los decimales.
- ¿Qué ocurre al convertir `"hola"` con `(int)`? El resultado es `0`; utiliza
  `is_numeric()` para validar el dato antes de convertirlo.

## Resumen

- Los formularios HTML recogen datos; `method="post"` los envía al servidor
  sin incluirlos en la dirección web.
- Cada campo debe tener un atributo `name`; PHP accede a sus valores mediante
  `$_POST["nombre_del_campo"]`.
- Los valores llegan como texto. Comprueba con `is_numeric()` las entradas
  numéricas antes de convertirlas con `(int)` o `(float)`.
- Utiliza `htmlspecialchars()` al mostrar texto enviado por el usuario.
- Usa `.` para concatenar texto, `+` para sumar números y `number_format()`
  para presentar cantidades decimales.
- Aplica `if`, `elseif` y `else` para tomar decisiones según los datos
  recibidos.
