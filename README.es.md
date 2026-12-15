<!-- Selector de idioma: permite pasar a la otra versión de este archivo. -->
[English](README.md) · **Español**

<!-- Nombre y una frase: qué hace el proyecto y para quién. -->
# Computational Physics Lab

Aplicación web interactiva en Streamlit que resuelve cuatro problemas clásicos de física con métodos numéricos programados desde cero, compara tres de ellos con la solución analítica exacta y anima los resultados para estudiantes.

<!-- Demo en vivo: permite probar la app sin instalar nada. -->
**[▶ Demo en vivo](https://fisica-cc-6320-2026-1-grupo-9.streamlit.app/)**: se abre sin cuenta. Funciona en Streamlit Community Cloud y puede tardar unos segundos en despertar.

<!-- Problema y solución: el contexto que un reclutador necesita en pocos segundos. -->
## Problema y solución

- **Problema:** muchos problemas de física no tienen una solución cerrada sencilla y hay que resolverlos numéricamente. Una página estática de libro no muestra cómo funciona un método numérico ni cuánto se acerca a la respuesta real.
- **Solución:** una sola aplicación web, hecha como proyecto en equipo para un curso universitario (*Física para Ciencias de la Computación*), con cuatro simulaciones. Cada una resuelve su problema con un método numérico y permite mover sliders para ver cómo se actualizan las gráficas y animaciones; tres de ellas además comparan el resultado con la solución analítica. Las páginas se llaman DDA a DDD, los códigos del curso para sus cuatro trabajos evaluados.
- **Métodos cubiertos:** regla del trapecio (dos problemas), diferencias finitas de segundo orden para la ecuación de onda y Runge-Kutta de cuarto orden (RK4) para un sistema de ecuaciones diferenciales.

> La interfaz de la aplicación está en español.

<!-- Puntos fuertes: hasta cinco, cada uno comprobable en el código. -->
## Puntos fuertes

- **Métodos numéricos implementados a mano:** la regla del trapecio, un esquema explícito de diferencias finitas y RK4 están programados directamente con Python y NumPy, sin usar una librería de resolución.
- **Validación contra soluciones exactas:** tres simulaciones muestran juntos el valor numérico, el valor analítico y el error porcentual (0,032 % para la fuerza sobre el dique y 0,071 % para el campo a 2 m, con las entradas por defecto); la de ondas parte de la solución exacta y fija su paso de tiempo para mantener el número de Courant en 0,90, por debajo del límite de estabilidad de 1.
- **Interactiva:** los sliders cambian las entradas (largo y altura del dique, número de trapecios, distancia a la barra cargada, posición sobre el rayo de luz, modo de vibración en una vista previa) y los resultados y gráficas se vuelven a dibujar tras cada cambio.
- **Animaciones propias:** tres páginas incluyen animaciones en HTML5 Canvas escritas en JavaScript y alimentadas con valores calculados en Python.
- **Código conectado con la física:** cada página tiene una tabla que relaciona cada fórmula con la función o línea de código que la implementa, y una barra lateral con el código clave para una exposición en clase.

<!-- Capturas: imágenes reales de la aplicación, guardadas en assets/. -->
## Capturas

### Inicio

![Página de inicio con las cuatro simulaciones](assets/home.png)

### Simulaciones

| Fuerza hidráulica | Campo eléctrico |
|-------------------|-----------------|
| ![Presión animada sobre el dique y conclusiones](assets/hydraulic-force.png) | ![Campo animado de la barra cargada y tabla de resultados](assets/electric-field.png) |

| Ondas estacionarias | Espejismo óptico |
|---------------------|------------------|
| ![Amplitud del antinodo en el tiempo y animación de la cuerda](assets/standing-waves.png) | ![Trayectoria del rayo con ángulo local y observador](assets/optical-mirage.png) |

<!-- Arquitectura: cómo se conectan las partes y dónde entra cada tecnología. -->
## Arquitectura

```mermaid
flowchart LR
    U[Usuario en el navegador] --> A["app.py<br/>Streamlit: menú lateral + enrutamiento"]
    A --> H["inicio.py<br/>página de inicio"]
    A --> S1["hydraulic_force.py<br/>regla del trapecio"]
    A --> S2["electric_field.py<br/>regla del trapecio"]
    A --> S3["standing_waves.py<br/>diferencias finitas"]
    A --> S4["optical_mirage.py<br/>RK4"]
    S1 & S2 & S3 & S4 --> N["NumPy<br/>cálculo numérico"]
    S1 & S2 & S3 & S4 --> M["Matplotlib<br/>gráficas estáticas"]
    S1 & S2 & S3 --> C["HTML5 Canvas + JavaScript<br/>animaciones con components.html"]
    S2 --> P["pandas<br/>tabla de resultados"]
    S3 --> SC["SciPy find_peaks<br/>picos de la oscilación"]
```

<!-- Tabla de tecnologías: cada herramienta, dónde se usa y para qué. -->
## Tecnologías

| Tecnología | Dónde | Para qué |
|---|---|---|
| Python 3.12 | Todo el proyecto | Lenguaje de los modelos y de la aplicación |
| Streamlit | `app.py`, `inicio.py`, todos los archivos de `simulations/` | Interfaz web, sliders, métricas, fórmulas LaTeX, navegación con `session_state` |
| NumPy | Los cuatro archivos de `simulations/` | Arreglos, actualización vectorizada de diferencias finitas, vector de estado de RK4 |
| Matplotlib | Los cuatro archivos de `simulations/` | Gráficas numérico vs analítico, trapecios, trayectoria del rayo |
| HTML5 Canvas + JavaScript | `hydraulic_force.py`, `electric_field.py`, `standing_waves.py` | Animaciones insertadas con `streamlit.components.v1.html` |
| SciPy | `standing_waves.py` | `find_peaks` para marcar los máximos de la oscilación del antinodo |
| pandas | `electric_field.py` | Tabla de resultados mostrada con `st.dataframe` |

<!-- Secciones plegadas: detalle para entrevistadores y para el autor. -->

<details>
<summary><b>Cómo funciona el núcleo: método numérico vs solución exacta</b></summary>

Cada simulación está en su propio archivo dentro de `simulations/`. Tres de ellas (fuerza hidráulica, campo eléctrico, espejismo óptico) siguen el mismo patrón:

1. **Modelo:** la física se escribe como una integral o una ecuación diferencial (se muestra en la página con LaTeX).
2. **Solución numérica:** un método programado a mano calcula el resultado.
3. **Solución exacta:** también se calcula la fórmula analítica.
4. **Comparación:** la página muestra ambos valores y el error porcentual; las dos páginas de integración además grafican ambas curvas juntas.

La página de ondas estacionarias usa la solución exacta solo como estado inicial y no calcula un error.

| Simulación | Problema | Método | Se compara con |
|---|---|---|---|
| Fuerza hidráulica (`hydraulic_force.py`) | Fuerza total de un fluido de densidad variable sobre un dique | Regla del trapecio, `n` de 1 a 1000 | Integral resuelta en forma cerrada |
| Campo eléctrico (`electric_field.py`) | Campo de una barra infinita cargada a distancia `x` | Regla del trapecio, Δy = 0,01 m sobre media barra de 100 m (10.000 intervalos por punto, 200 puntos) | E = λ / (2πε₀x) |
| Ondas estacionarias (`standing_waves.py`) | Cuerda fija en ambos extremos, modo n = 7 | Diferencias finitas explícitas de 2.º orden, 251 nodos, número de Courant 0,90 | Onda estacionaria exacta usada solo como estado inicial |
| Espejismo óptico (`optical_mirage.py`) | Rayo de luz que se curva en aire con índice n(y) = n₀ + αy | RK4 sobre el sistema dy/dx = tan θ, dθ/dx = α/n(y), 12.000 pasos | Altura mínima obtenida del invariante de Snell |

**Por qué se hizo así:** la solución exacta solo se usa como referencia. Las páginas explican que el método numérico hace falta cuando la densidad, la geometría o el medio son demasiado complejos para una fórmula cerrada, y el error indica cuánto se puede confiar en el método.

Cifras comprobadas ejecutando el código numérico fuera de la aplicación (con las entradas por defecto):

- Fuerza hidráulica: error de 0,032 % con n = 6 para L = 2 m, H = 3 m; como máximo 0,74 % con n = 6 en todo el rango de los sliders.
- Campo eléctrico: error de 0,071 % en x = 2 m, que sube a 21,8 % en x = 80 m, porque a esa distancia una barra de 200 m (±100 m) ya no se comporta como infinita.
- Espejismo óptico: y_min ≈ 0,720 m en x ≈ 30,2 m, igual al valor teórico con una diferencia de unos 10⁻⁷ %.
- Ondas estacionarias: v ≈ 136,9 m/s, f ≈ 191,7 Hz, unos 28.000 pasos de tiempo por ejecución.

</details>

<details>
<summary><b>Ondas estacionarias: diferencias finitas y estabilidad</b></summary>

Archivo: `simulations/standing_waves.py`

- La cuerda se divide en 251 puntos (Δx = 0,01 m). En cada paso de tiempo se actualizan todos los puntos interiores a la vez con slicing de NumPy:
  `u_next[1:-1] = 2*u_curr[1:-1] - u_prev[1:-1] + a**2 * (u_curr[2:] - 2*u_curr[1:-1] + u_curr[:-2])`
- Los dos extremos se mantienen en cero (extremos fijos).
- El paso de tiempo es Δt = 0,90·Δx/v, así que el número de Courant es 0,90 por construcción. La página lo muestra junto al límite de estabilidad de 1.
- Los dos primeros niveles de tiempo salen de la solución exacta y = 2A·sin(kₙx)·sin(ωt), para que la simulación arranque en el modo correcto.
- Se capturan cinco perfiles separados por un cuarto de período y se sigue el movimiento de un antinodo durante dos períodos. `scipy.signal.find_peaks` marca sus máximos para leer el período en la gráfica.
- Una animación en canvas recorre los cinco perfiles, y otro slider muestra nodos y antinodos para los modos 1 a 10.

**Por qué:** un margen fijo del 10 % bajo el límite de Courant mantiene estable el esquema explícito sin necesidad de un paso más pequeño.

</details>

<details>
<summary><b>Espejismo óptico: RK4 sobre un sistema de ecuaciones</b></summary>

Archivo: `simulations/optical_mirage.py`

- El estado es el vector u = (y, θ): altura y ángulo del rayo.
- `sistema_ecuaciones` devuelve (tan θ, α/n(y)); `rk4` lo avanza de x = 0 a 60 m con paso de 5 mm usando las cuatro pendientes k₁…k₄ y los pesos (1, 2, 2, 1)/6.
- La página verifica la condición para que exista el espejismo (α mayor que un valor mínimo) y compara el punto más bajo simulado con el valor del invariante de Snell n(y)·cos θ = constante.
- Un slider recorre la trayectoria y dibuja el ángulo local y la dirección aparente que ve un observador.

**Por qué:** RK4 da precisión de cuarto orden usando solo evaluaciones del lado derecho del sistema, así que un bucle simple basta para coincidir con la teoría.

</details>

<details>
<summary><b>Estructura de la aplicación y animaciones</b></summary>

- `app.py` configura la página, arma el menú lateral y llama a la función `mostrar()` del módulo elegido. Los botones de la página de inicio (`inicio.py`) guardan la página de destino en `st.session_state` y vuelven a ejecutar la app, así el menú y los botones quedan sincronizados.
- Cada módulo de simulación expone una sola función `mostrar()` y guarda sus funciones del modelo en el mismo archivo.
- Las animaciones son cadenas HTML con un `<canvas>` y JavaScript, armadas en Python con f-strings para que los valores calculados (presiones, intensidad del campo, perfiles de la cuerda en JSON) entren directo al script. Se muestran con `components.html`.
  - Fuerza hidráulica: flechas cuyo largo y velocidad siguen la presión a cada profundidad.
  - Campo eléctrico: partículas y flechas que se mueven más rápido donde el campo es más fuerte, más una línea de medición en la `x` elegida.
  - Ondas estacionarias: botones de reproducir, pausar, anterior y siguiente sobre los cinco perfiles capturados.

</details>

<details>
<summary><b>Habilidades demostradas en este proyecto</b></summary>

- **Computación científica / métodos numéricos:** integración numérica (regla del trapecio), métodos de diferencias finitas para EDP, Runge-Kutta (RK4) para sistemas de EDO, análisis de estabilidad (condición CFL/Courant), análisis de error frente a soluciones analíticas.
- **Python y datos:** vectorización con NumPy, visualización de datos con Matplotlib, tablas con pandas, procesamiento de señales con SciPy (detección de picos).
- **Frontend / aplicaciones interactivas:** aplicaciones web con Streamlit, manejo de estado con `session_state`, animaciones en HTML5 Canvas con JavaScript, integración de componentes propios.
- **Modelado físico:** hidrostática, electrostática, ondas mecánicas, óptica geométrica; traducción de leyes físicas a código.
- **Comunicación:** explicación de modelos paso a paso con fórmulas LaTeX y relación de cada fórmula con su código.

</details>

<details>
<summary><b>Decisiones de diseño, límites y próximos pasos</b></summary>

**Decisiones de diseño**

- Un módulo por simulación, cada uno con un solo punto de entrada (`mostrar()`), así una simulación nueva necesita un archivo nuevo más un import y una entrada de menú en `app.py`.
- Los métodos numéricos están escritos como bucles simples o slices de NumPy para que el código se pueda leer junto a la fórmula.
- Cada página termina con conclusiones: si se cumplió el objetivo, por qué el error es el que es, los límites del método y sus ventajas.

**Límites**

- No hay pruebas automatizadas.
- La mayoría de los parámetros físicos están fijos en el código; solo la página de fuerza hidráulica permite cambiar las entradas del modelo (L, H, n). Las otras páginas permiten mover la distancia de medición, recorrer el rayo de luz o ver otros modos de vibración sin volver a ejecutar la simulación.
- La página de campo eléctrico recalcula 200 × 10.000 trapecios en un bucle de Python puro en cada interacción, por eso responde más lento.
- Los textos de la interfaz están solo en español.

**Próximos pasos**

- Agregar más simulaciones de física computacional.
- Incorporar otros métodos numéricos.
- Mejorar la validación de parámetros y el manejo de errores.
- Exportar los resultados de las simulaciones.
- Agregar pruebas automatizadas.
- Mejorar la documentación de cada simulación.
- Vectorizar o cachear el cálculo del campo eléctrico.
- Medir el error de las diferencias finitas frente a la onda estacionaria exacta.

</details>

<details>
<summary><b>Cómo ejecutarlo</b></summary>

**Requisitos:** Python 3.12 y los paquetes de `requirements.txt` (la versión fijada de NumPy, 1.26.4, no es compatible con versiones más nuevas de Python).

```bash
git clone https://github.com/LuisLazaroMachado/computational-physics-lab.git
cd computational-physics-lab
pip install -r requirements.txt
```

```bash
streamlit run app.py
```

o

```bash
python -m streamlit run app.py
```

**Estructura del proyecto**

```text
computational-physics-lab/
│
├── assets/                  # capturas usadas en este README
├── simulations/
│   ├── hydraulic_force.py   # regla del trapecio: fuerza sobre un dique
│   ├── electric_field.py    # regla del trapecio: campo de una barra cargada
│   ├── standing_waves.py    # diferencias finitas: modos de una cuerda
│   └── optical_mirage.py    # RK4: rayo de luz en un espejismo
├── app.py                   # punto de entrada, menú y enrutamiento
├── inicio.py                # página de inicio
├── requirements.txt
├── LICENSE
├── README.md
└── README.es.md
```

</details>

<!-- Licencia: indica cómo se puede reutilizar el código. -->
## Licencia

Este proyecto se distribuye bajo la licencia MIT. Ver el archivo [`LICENSE`](LICENSE) para más información.
