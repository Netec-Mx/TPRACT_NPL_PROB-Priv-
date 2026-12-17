# Prerrequisitos

Este archivo es para quien prepara el equipo **antes** del taller. La persona participante no instala programas ni ejecuta los comandos de esta página.

El taller se realiza en **Windows Server**, con **Visual Studio Code** ya abierto en ese equipo (por ejemplo, por Escritorio remoto). Todo el ejercicio corre en el propio servidor: no usa base de datos, contenedor, API ni servicios externos.

## Equipo

| Condición | Valor |
|---|---|
| Sistema operativo | Windows Server con escritorio |
| Procesador | 64 bits, al menos 2 núcleos a 2.0 GHz |
| Memoria | Mínimo 8 GB; se recomiendan 16 GB |
| Disco libre | Al menos 5 GB |
| Pantalla | Resolución mínima de 1366x768 |
| Internet | Solo durante esta preparación |
| Permisos | La cuenta puede instalar programas para sí misma y crear carpetas en su perfil |

## Programas que deben quedar instalados

| Programa | Versión |
|---|---|
| Visual Studio Code | Actual |
| Python | 3.11.9 |
| pip | 23.3.2 |
| NumPy | 1.26.4 |
| pandas | 2.2.0 |
| matplotlib | 3.8.2 |
| scikit-learn | 1.4.0 |
| ipykernel | 6.29.0 |

Extensiones de Visual Studio Code, para la misma cuenta:

- Python (Microsoft)
- Jupyter (Microsoft)
- Spanish Language Pack (recomendado, para que los menús coincidan con la guía)

`python` debe responder en PowerShell sin activar un entorno. Al escribir `python --version` debe aparecer `Python 3.11.9`.

## Instalación

Haga esta preparación una sola vez, con la cuenta que usará el participante. Los comandos se escriben en **PowerShell**. Un comando es una instrucción de una línea: se escribe, se pulsa Enter y se espera a que el cursor vuelva a quedar libre antes de escribir la siguiente.

### 1. Abrir PowerShell

1. En el escritorio del servidor, abra el menú Inicio.
2. Escriba `PowerShell`.
3. Abra **Windows PowerShell**.

El título de la ventana debe decir PowerShell. Si dice Símbolo del sistema, ciérrela y abra PowerShell.

### 2. Permitir la descarga segura

Este comando le indica a Windows que use una conexión cifrada actual al descargar los instaladores. No instala nada.

```powershell
[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12
```

No muestra un resultado. Si el cursor queda libre y no aparece texto en rojo, continúe.

### 3. Instalar Python 3.11.9

Este comando descarga el instalador oficial de Python 3.11.9 y lo guarda en la carpeta temporal del usuario.

```powershell
Invoke-WebRequest -Uri "https://www.python.org/ftp/python/3.11.9/python-3.11.9-amd64.exe" -OutFile "$env:TEMP\python-3.11.9-amd64.exe" -UseBasicParsing
```

Espere a que termine. La ventana no muestra una barra de avance; el cursor vuelve cuando el archivo ya está guardado.

Este comando instala Python solo para el usuario actual, incluye pip y agrega `python` a la ruta de programas. No pide confirmar pantallas.

```powershell
Start-Process -FilePath "$env:TEMP\python-3.11.9-amd64.exe" -ArgumentList "/quiet", "InstallAllUsers=0", "PrependPath=1", "Include_pip=1", "Include_test=0" -Wait
```

La instalación puede tardar unos minutos. Cuando el cursor vuelva, Python ya está en el equipo.

Este comando actualiza, en la ventana ya abierta, la lista de programas disponibles. Así PowerShell reconoce `python` sin cerrar la ventana.

```powershell
$env:Path = [System.Environment]::GetEnvironmentVariable("Path", "User") + ";" + [System.Environment]::GetEnvironmentVariable("Path", "Machine")
```

Compruebe la versión. Debe imprimir `Python 3.11.9`.

```powershell
python --version
```

Si PowerShell dice que no reconoce `python`, cierre la ventana, ábrala de nuevo y repita `python --version`.

Si aparece otra versión, por ejemplo `Python 3.12.1`, el equipo ya tenía otro Python que se encuentra antes en la ruta de programas. Este comando muestra todas las copias de Python, en el orden en que Windows las busca:

```powershell
where.exe python
```

La primera línea debe terminar en `\Python311\python.exe`. Si no es así, desinstale la otra versión desde **Configuración > Aplicaciones** o quítela de la variable `Path`, cierre PowerShell, ábralo de nuevo y repita `python --version`.

### 4. Instalar pip 23.3.2 y las librerías

> **Importante: use una conexión por cable.** En este paso se descargan pip y varias librerías, en total más de 100 MB. Por wifi (inalámbrica) la descarga puede tardar mucho o cortarse. Conecte el equipo a la red con cable de red (Ethernet) antes de empezar. Si solo hay wifi, acérquese al módem y no cierre la ventana de PowerShell mientras descarga.

pip es el programa que agrega librerías a Python. Este comando deja pip en la versión 23.3.2. La opción `--disable-pip-version-check` evita que pip revise si hay versiones más nuevas, para que no aparezcan avisos de actualización; no cambia lo que se instala.

```powershell
python -m pip install --upgrade pip==23.3.2 --disable-pip-version-check
```

Al final debe verse una línea parecida a `Successfully installed pip-23.3.2`.

Este comando instala las librerías que usa el cuaderno: tablas, números, gráficos, el separador de datos y el motor que ejecuta las celdas.

```powershell
python -m pip install numpy==1.26.4 pandas==2.2.0 matplotlib==3.8.2 scikit-learn==1.4.0 ipykernel==6.29.0 --disable-pip-version-check
```

Espere hasta ver `Successfully installed`. Si alguna librería ya estaba en esa versión, el mensaje puede decir que el requisito ya está cumplido. En ambos casos puede seguir.

> **Aviso sobre lo que verá en pantalla:**
>
> - La línea `Successfully installed` es larga: además de las cinco librerías, menciona otros paquetes que ellas necesitan (por ejemplo `scipy`, `ipython` o `pyzmq`), cada uno con su propio número de versión. Es normal. Lo importante es que en esa lista aparezcan `numpy-1.26.4`, `pandas-2.2.0`, `matplotlib-3.8.2`, `scikit-learn-1.4.0` e `ipykernel-6.29.0`.
> - **No actualice pip ni las librerías.** Si en algún momento ve un mensaje que sugiere una versión más reciente, ignórelo. El taller se probó con las versiones que instalan estos comandos (pip 23.3.2 y las librerías indicadas); use esas.

### 5. Registrar Python en Visual Studio Code

Este comando registra el Python instalado como kernel de Jupyter, con el nombre **Python 3.11**. Así Visual Studio Code lo reconoce para ejecutar las celdas del cuaderno.

```powershell
python -m ipykernel install --user --name nlp-bancario-py311 --display-name "Python 3.11"
```

Debe aparecer una ruta que termina en `nlp-bancario-py311` y un texto de instalación correcta.

Si PowerShell responde que no puede ejecutar scripts porque la ejecución está deshabilitada, aplique este permiso solo en la ventana actual y vuelva a lanzar el comando anterior:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
```

Ese cambio se pierde al cerrar la ventana. No cambia la política del servidor.

### 6. Instalar Visual Studio Code

Este comando descarga el instalador de Visual Studio Code para el usuario actual.

```powershell
Invoke-WebRequest -Uri "https://update.code.visualstudio.com/latest/win32-x64-user/stable" -OutFile "$env:TEMP\VSCodeUserSetup.exe" -UseBasicParsing
```

Este comando lo instala sin abrir el editor al terminar. También agrega el comando `code`, que sirve para instalar extensiones desde PowerShell.

```powershell
Start-Process -FilePath "$env:TEMP\VSCodeUserSetup.exe" -ArgumentList "/VERYSILENT", "/NORESTART", "/MERGETASKS=!runcode" -Wait
```

Vuelva a cargar la lista de programas y compruebe que el editor responde:

```powershell
$env:Path = [System.Environment]::GetEnvironmentVariable("Path", "User") + ";" + [System.Environment]::GetEnvironmentVariable("Path", "Machine")
code --version
```

La primera línea debe ser un número de versión, por ejemplo `1.95.0`. Cualquier versión reciente de la edición estable sirve.

### 7. Instalar las extensiones

Cada comando agrega una extensión. Espere el texto `was successfully installed` antes de pasar al siguiente.

La extensión Python permite elegir el intérprete y ejecutar código:

```powershell
code --install-extension ms-python.python
```

La extensión Jupyter abre los cuadernos `.ipynb` y muestra el botón de ejecutar celda:

```powershell
code --install-extension ms-toolsai.jupyter
```

El paquete de idioma deja los menús en español, como en la guía del taller:

```powershell
code --install-extension MS-CEINTL.vscode-language-pack-es
```

### 8. Dejar los menús en español

1. Abra Visual Studio Code desde el menú Inicio.
2. Pulse Ctrl+Mayús+P.
3. Escriba `Configure Display Language` y pulse Enter.
4. Elija **español (es)**.
5. Pulse **Restart** cuando lo pida.

Al volver a abrir, los menús deben estar en español. Confirme que existe **Terminal > Nueva terminal**.

## Comprobar que el equipo está listo

Cierre PowerShell, ábralo de nuevo con la misma cuenta y ejecute una línea cada vez:

```powershell
python --version
python -m pip --version
python -c "import numpy, pandas, matplotlib, sklearn; print('librerias listas')"
```

Resultado esperado:

- `Python 3.11.9`
- una línea de pip que mencione `23.3.2`
- el texto `librerias listas`

Después, en Visual Studio Code, cree un cuaderno de prueba:

1. Seleccione **Archivo > Nuevo archivo**.
2. En la lista que aparece, seleccione **Jupyter Notebook**.
3. Guarde el archivo con **Archivo > Guardar como**, en el **Escritorio**, con el nombre `prueba.ipynb`.
4. En la parte superior derecha del cuaderno, haga clic en **Seleccionar kernel**.
5. Seleccione **Entornos de Python** (Python Environments).
6. Busque y seleccione **Python 3.11**. Aparece con la versión `3.11.9` y una ruta que termina en `Python311\python.exe`. Después, arriba a la derecha del cuaderno se ve esa versión en lugar de **Seleccionar kernel**.
7. Pulse **+ Código**, pegue `print("listo")` en la celda y pulse el triángulo de ejecutar que está a la izquierda de la celda. Debe aparecer `listo` debajo de la celda.
8. Pulse otra vez **+ Código**, pegue este código en la nueva celda y ejecútelo:

   ```python
   import sys
   print(sys.version)
   ```

   Debajo de la celda debe aparecer un texto que empieza con `3.11.9`, seguido de datos entre paréntesis, por ejemplo `3.11.9 (tags/v3.11.9:...) [MSC v.1938 64 bit (AMD64)]`. Esto confirma que el cuaderno usa Python 3.11.9 y no otra versión instalada en el equipo.

9. Cierre el cuaderno. En el Escritorio, haga clic derecho en `prueba.ipynb` y elija **Eliminar**. El archivo solo servía para esta comprobación.

Si **Python 3.11** no aparece en la lista del punto 6, cierre Visual Studio Code, vuelva a abrirlo y repita desde el punto 4. Si sigue sin aparecer, revise que `python --version` muestre `Python 3.11.9` (paso 3 de la instalación) y que estén instaladas las extensiones Python y Jupyter (paso 7). Como alternativa, en el punto 5 puede elegir **Kernel de Jupyter existente** (Existing Jupyter Kernel) y después **Python 3.11**, el kernel registrado en el paso 5 de la instalación.

## Checklist final

Use esta lista para confirmar que cada paso de la preparación quedó bien. Marque una casilla solo cuando vea el resultado indicado. Si alguna no se cumple, vuelva al paso de la instalación señalado entre paréntesis. Los comandos de esta lista se escriben en una ventana de PowerShell nueva, abierta con la misma cuenta. Las casillas se marcan con un clic en la página del taller; las marcas se guardan solo en su navegador y siguen ahí si vuelve a abrir la página.

**Python y librerías (PowerShell)**

- [ ] `python --version` muestra exactamente `Python 3.11.9` (paso 3).
- [ ] La primera línea de `where.exe python` termina en `\Python311\python.exe` (paso 3).
- [ ] `python -m pip --version` muestra `pip 23.3.2` y una ruta que contiene `Python311` (paso 4).
- [ ] Este comando imprime `numpy 1.26.4`, `pandas 2.2.0`, `matplotlib 3.8.2` y `scikit-learn 1.4.0` (paso 4):

  ```powershell
  python -c "import numpy, pandas, matplotlib, sklearn; print('numpy', numpy.__version__); print('pandas', pandas.__version__); print('matplotlib', matplotlib.__version__); print('scikit-learn', sklearn.__version__)"
  ```

- [ ] `python -m pip show ipykernel` muestra `Version: 6.29.0` (paso 4).
- [ ] `jupyter kernelspec list` muestra el kernel `nlp-bancario-py311` (paso 5). Si PowerShell no reconoce `jupyter`, use `python -m jupyter kernelspec list`.

**Visual Studio Code**

Los dos primeros puntos se revisan en PowerShell; el tercero, en Visual Studio Code.

- [ ] `code --version` responde con un número de versión (paso 6).
- [ ] `code --list-extensions` incluye `ms-python.python`, `ms-toolsai.jupyter` y `ms-ceintl.vscode-language-pack-es` (paso 7).
- [ ] Los menús de Visual Studio Code están en español: en la barra superior aparece el menú **Terminal** y, al abrirlo, la opción **Nueva terminal** (paso 8).

Para revisar los tres puntos siguientes, cree un cuaderno de prueba:

1. En Visual Studio Code, seleccione **Archivo > Nuevo archivo**.
2. Seleccione **Jupyter Notebook**.
3. Guarde el archivo como `prueba.ipynb`, en el Escritorio.
4. En la parte superior derecha, haga clic en **Seleccionar kernel**.
5. Seleccione **Entornos de Python**.
6. Busque y seleccione **Python 3.11**.
7. Pulse **+ Código**, pegue `print("listo")` y ejecute la celda con el triángulo de la izquierda.
8. Pulse otra vez **+ Código**, pegue `import sys; print(sys.version)` y ejecute la celda.

Al terminar, cierre el cuaderno y borre `prueba.ipynb` del Escritorio. Los mismos pasos, con más detalle, están en [Comprobar que el equipo está listo](#comprobar-que-el-equipo-está-listo).

- [ ] Con los puntos 4 a 6, **Python 3.11** (versión `3.11.9`) aparece en **Entornos de Python** y queda seleccionado en el cuaderno (pasos 3 y 7).
- [ ] Con el punto 7, la celda `print("listo")` muestra el texto `listo` debajo de la celda (pasos 5 y 7).
- [ ] Con el punto 8, la celda muestra un texto que empieza con `3.11.9` (paso 3).

**Equipo y seguridad**

- [ ] La cuenta preparada es la misma que usará el participante.
- [ ] Al terminar la prueba del cuaderno, ya borró el archivo `prueba.ipynb` del Escritorio.
- [ ] No hay mensajes reales de clientes ni datos bancarios en el equipo de práctica.

Cuando todas las casillas estén marcadas, el ambiente está listo para la práctica.

## Qué conviene haber visto en el curso

No hace falta saber programar ni administrar el servidor. Durante el taller se copian bloques ya escritos y se observa el resultado.

Conviene reconocer estas ideas del curso:

- Frecuencia y probabilidad de una palabra.
- Probabilidad condicional.
- Distancia mínima de edición.
- Modelos de lenguaje con n-gramas.
- Suavizado aditivo.
- Palabras fuera del vocabulario.
- Perplejidad.

## Seguridad de la información

El taller usa solo mensajes inventados. En el equipo, el cuaderno y las carpetas del ejercicio no deben copiarse mensajes reales de clientes, números de cuenta, tarjetas, identificadores, contraseñas, códigos de un solo uso, importes ni información operativa.
