# Métodos numéricos para ecuaciones diferenciales

**Simulación, estabilidad y visualización interactiva**

Proyecto de computación científica que estudia tres modelos matemáticos mediante aproximaciones numéricas, visualizaciones y experimentos interactivos. El objetivo es analizar cómo la discretización y la elección del método influyen en el comportamiento de las soluciones.

[**Explorar publicación interactiva**](https://anagundermann.github.io/metodos-numericos/) · [Consultar informe académico original](Informe_M_Numerico_Ana_Gundermann.pdf)

![Portada del proyecto](portada.png)

## Problemas estudiados

| Modelo | Métodos numéricos | Aspectos analizados |
| --- | --- | --- |
| Ecuación del calor unidimensional | Diferencias finitas, Euler explícito e implícito | Difusión térmica, estabilidad y diferencias entre aproximaciones. |
| Ecuación de transporte lineal | Esquema upwind | Propagación de un pulso, comparación con la solución exacta, difusión numérica y condición CFL. |
| Sistema masa-resorte no lineal | Euler explícito, Euler implícito y Runge-Kutta de cuarto orden (RK4) | Oscilaciones amortiguadas y forzadas, trayectoria en el plano posición-velocidad e influencia del paso temporal. |

## Características de la publicación

- Diez simulaciones con gráficos, comparaciones y animaciones.
- Tres experimentos interactivos para explorar condiciones de estabilidad y modificar parámetros de discretización.
- Resolución de sistemas tridiagonales para el esquema implícito de difusión y uso del método de Newton en el experimento del oscilador no lineal.
- Formulación matemática, código Python desplegable e interpretación de resultados junto a las visualizaciones.
- Documento web con experimentos reactivos ejecutados en el navegador, sin necesidad de un servidor Python permanente.

## Tecnologías

| Herramienta | Aplicación |
| --- | --- |
| Python | Implementación de algoritmos y cálculo numérico. |
| NumPy y SciPy | Operaciones vectoriales, matriciales y resolución de sistemas lineales. |
| Plotly / Plotly.js | Gráficos científicos y animaciones interactivas. |
| Observable JS | Experimentos reactivos y modificación de parámetros en el navegador. |
| Quarto y Jupyter | Integración de formulaciones matemáticas, código y resultados reproducibles. |
| HTML, CSS y JavaScript | Presentación web y adaptación de visualizaciones a dispositivos móviles. |
| GitHub Pages | Publicación del documento HTML. |

## Estructura del repositorio

```text
metodos-numericos/
├── index.qmd                              # Documento fuente y código de las simulaciones
├── index.html                             # Publicación generada con Quarto
├── index_files/                           # Recursos generados para el documento web
├── styles_mn.css                          # Estilos de la publicación
├── plotly_movil.js                        # Ajustes de visualización móvil
├── footer.html                            # Pie de página
├── portada.png                            # Imagen de portada
└── Informe_M_Numerico_Ana_Gundermann.pdf    # Informe académico original
```

## Consulta y reproducción local

La [publicación web](https://anagundermann.github.io/metodos-numericos/) se puede consultar directamente desde un navegador, sin instalar Python ni Quarto. Los gráficos y algunos experimentos requieren conexión a Internet para cargar sus bibliotecas JavaScript.

Para regenerar el documento desde el código fuente, se requiere Python 3, Quarto y un entorno Jupyter. Los siguientes comandos corresponden a Windows PowerShell:

```powershell
git clone https://github.com/anagundermann/metodos-numericos.git
cd metodos-numericos
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install numpy scipy plotly jupyter
quarto render index.qmd
```

Para revisar los cambios en el navegador durante el desarrollo:

```powershell
quarto preview index.qmd
```

## Conclusiones

Los experimentos permiten diferenciar estabilidad numérica, precisión y costo computacional. En particular, muestran que mantener una solución acotada no basta para garantizar que reproduzca correctamente el modelo. La selección del esquema y de los pasos espacial y temporal depende de las propiedades del problema y del propósito del cálculo.

## Contexto académico y autoría

**Ana Gundermann** — Ingeniería Civil Matemática, Universidad de Valparaíso.

La publicación web amplía el trabajo académico original mediante una implementación en Python, documentación con Quarto y experimentos interactivos. Los algoritmos del trabajo original se desarrollaron en Mathematica (Wolfram Language); su código no forma parte actualmente de este repositorio.

[Portafolio — La práctica de resolver…](https://anagundermann.github.io/)
