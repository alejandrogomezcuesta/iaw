# Depurar PHP con xdebug

## Instalar xdebug

Necesitamos el paquete `php-debug` que viene con debian o ubuntu, el cual instalamos únicamente con esta orden:

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install php-xdebug -y
```

Por otro lado, si queremos una instalación completa de apache con php, podemos ejecutar la siguiente orden. Solo tenemos que comprobar que **la versión de php-fpm es la 8.3**. **Puede que sea la 8.4** u otra, dependiendo del sistema operativo que tengas.

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install apache2 mariadb-server php-fpm php-mysql php-xdebug -y
sudo a2enmod proxy_fcgi setenvif; sudo a2enconf php8.3-fpm; sudo systemctl restart apache2
```

Edita el fichero siguiente (**nos aseguramos que la versión es la correcta**) con cualquier editor (nano),

```bash
sudo nano /etc/php/8.3/mods-available/xdebug.ini
```

y asegúrate que tiene el contenido que se muestra a continuación:

```text
zend_extension=xdebug.so
xdebug.mode=debug
xdebug.start_with_request=yes
xdebug.client_port=9003
xdebug.client_host=127.0.0.1
```

!!! danger "CONFIGURAR CORRECTAMENTE LA CARPETA `/var/www/html`"
    Hay que configurar correctamente la carpeta `/var/www/html` haciendo lo siguiente:

    ```bash
    sudo chmod 2755 -R /var/www/html

    ```

    De esta forma activamos *el bit sticky* para que la configuración de esa carpeta se herede en el resto de ficheros y carpetas que se creen a partir de ahí.

---

## Comprobar que xdebug está instalado

Cremosa el fichero `phpinfo.php` dentro del directorio que sirve apache (`/var/www/html`),  y le ponemos este contenido:

```php
<?php phpinfo(); ?>
```

Si nos conectamos con el navegador a esta esta dirección:

<http://localhost/phpinfo.php>

 y buscamos `xdebug`, deberíamos ver tenemos el módulo instalado.

Asegúrate que *Step debugger* está en *enabled*.

![alt text](image1.png)

Si no aparace, reinicia apache y php (mira tu versión):

```bash
sudo systemctl restart apache2  
sudo systemctl restart php8.3-fpm
```

Deberías de poder ver ahora que el depurador *step debugger* está habilitado.

---

## Configuración de Visual Studio {#configuración-de-visual-studio}

1. **Instalamos la extensión "PHP Debug"** desde el Marketplace

2. **Creamos la carpeta `.vscode`** en nuestro proyecto (si no existe)  
   **Creamos el archivo `launch.json`** dentro de `.vscode` con este contenido:  
    ```json
    {
     "version": "0.2.0",  
     "configurations": [  
       {  
         "name": "Listen for Xdebug",  
         "type": "php",  
         "request": "launch",  
         "port": 9003  
       }  
     ]  
    }
    ```

---

## Consejos adicionales

* Usamos `var_dump()`, `print_r()` o `error_log()` para depuración rápida si no tenemos Xdebug  
* Nos aseguramos que Apache esté corriendo y que no haya conflictos en el puerto 9003  
* Podemos cambiar el puerto en `launch.json` si lo necesitas

---

## Fichero “prueba.php”

Vamos a utilizar este ficheor para depurar. Así que ponlo en la carpeta `/var/wwwh/html` y abre esta carpeta con Visual Studio Code.

```php
<?php
// prueba.php
// Programa PHP que recibe dos números y las operaciones seleccionadas.

function clean($v) {
    return trim((string) $v);
}

$resultados = [];
$errores = [];

if ($_SERVER['REQUEST_METHOD'] === 'POST') {
    $num1 = clean($_POST['num1'] ?? '');
    $num2 = clean($_POST['num2'] ?? '');
    $ops = $_POST['ops'] ?? [];

    if ($num1 === '' || $num2 === '') {
        $errores[] = "Debe introducir ambos números.";
    } elseif (!is_numeric($num1) || !is_numeric($num2)) {
        $errores[] = "Los valores deben ser numéricos.";
    } elseif (empty($ops)) {
        $errores[] = "Seleccione al menos una operación.";
    } else {
        $a = (float) $num1;
        $b = (float) $num2;

        foreach ($ops as $op) {
            switch ($op) {
                case 'suma':
                    $resultados[] = "Suma: {$a} + {$b} = " . ($a + $b);
                    break;
                case 'resta':
                    $resultados[] = "Resta: {$a} - {$b} = " . ($a - $b);
                    break;
                case 'multiplicacion':
                    $resultados[] = "Multiplicación: {$a} × {$b} = " . ($a * $b);
                    break;
                case 'division':
                    if ($b == 0.0) {
                        $resultados[] = "División: error (división por cero)";
                    } else {
                        $resultados[] = "División: {$a} ÷ {$b} = " . ($a / $b);
                    }
                    break;
            }
        }
    }
}
?>
<!doctype html>
<html lang="es">
<head>
    <meta charset="utf-8">
    <title>Calculadora básica</title>
    <style>
        body { font-family: Arial, sans-serif; margin: 2rem; }
        input[type="number"] { width: 200px; }
        .error { color: #900; }
        .result { color: #060; margin-top: 1rem; }
    </style>
</head>
<body>
    <h1>Calculadora básica</h1>

    <?php if (!empty($errores)): ?>
        <div class="error">
            <?php foreach ($errores as $e) echo "<div>" . htmlspecialchars($e) . "</div>"; ?>
        </div>
    <?php endif; ?>

    <form method="post" action="">
        <label>Número 1:
            <input type="number" name="num1" step="any" value="<?php echo isset($num1) ? htmlspecialchars($num1) : ''; ?>" required>
        </label>
        <br><br>
        <label>Número 2:
            <input type="number" name="num2" step="any" value="<?php echo isset($num2) ? htmlspecialchars($num2) : ''; ?>" required>
        </label>
        <br><br>
        <fieldset>
            <legend>Operaciones (seleccione una o varias)</legend>
            <label><input type="checkbox" name="ops[]" value="suma" <?php echo (empty($ops) || in_array('suma', $ops)) ? 'checked' : ''; ?>> Suma</label><br>
            <label><input type="checkbox" name="ops[]" value="resta" <?php echo (empty($ops) || in_array('resta', $ops)) ? 'checked' : ''; ?>> Resta</label><br>
            <label><input type="checkbox" name="ops[]" value="multiplicacion" <?php echo (empty($ops) || in_array('multiplicacion', $ops)) ? 'checked' : ''; ?>> Multiplicación</label><br>
            <label><input type="checkbox" name="ops[]" value="division" <?php echo (empty($ops) || in_array('division', $ops)) ? 'checked' : ''; ?>> División</label>
        </fieldset>
        <br>
        <button type="submit">Calcular</button>
    </form>

    <?php if (!empty($resultados)): ?>
        <div class="result">
            <h2>Resultado(s)</h2>
            <ul>
                <?php foreach ($resultados as $r) echo "<li>" . htmlspecialchars($r) . "</li>"; ?>
            </ul>
        </div>
    <?php endif; ?>
</body>
</html>

```

