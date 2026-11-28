[![Open in MATLAB Online](https://www.mathworks.com/images/responsive/global/open-in-matlab-online.svg)](https://matlab.mathworks.com/open/github/v1?repo=l23212219-bot/Proyecto-final)
[![Licencia BSD-2-Clause](https://img.shields.io/badge/Licencia-BSD--2--Clause-blue)](LICENSE)

# Proyecto final — Modelado y control del sistema endocrino: síndrome de ovario poliquístico (SOP)

**Tecnológico Nacional de México / Instituto Tecnológico de Tijuana**  
**Ingeniería Biomédica · Modelado de Sistemas Fisiológicos (IBF-1020)**

Proyecto académico orientado al estudio de la dinámica del sistema endocrino mediante una analogía eléctrica de tercer orden, tomando como caso de estudio el síndrome de ovario poliquístico (SOP). Se comparan dos condiciones, **control** y **caso**, mediante una misma estructura de modelado con diferentes parámetros eléctricos y se estudia el uso de un controlador proporcional-integral (PI) para el seguimiento de una respuesta de referencia.

El trabajo integra el fundamento fisiológico, el análisis matemático, la simulación en MATLAB/Simulink y la reproducción computacional en Python.

## Información del equipo

| Integrante | Número de control | Correo institucional |
| :--- | :---: | :--- |
| Gómez Quiroa Emiliano | 23212196 | l23212196@tectijuana.edu.mx |
| Navarro Rodríguez Sergio Andree | 23212219 | l23212219@tectijuana.edu.mx |
| Trinidad Díaz Kiara Vianney | 23212240 | l23212240@tectijuana.edu.mx |

**Docente:** Dr. Paul Antonio Valle Trujillo · paul.valle@tectijuana.edu.mx  
**Departamento:** Ingeniería Eléctrica y Electrónica  
**Sede:** Blvd. Alberto Limón Padilla s/n, Tijuana, C. P. 22454, Baja California, México.  
**Repositorio de la asignatura:** [MSF-IBF1020](https://github.com/DrPaulValle/MSF-IBF1020)

---

<a id="contenido"></a>
## Contenido

1. [Resumen](#resumen)
2. [Competencia y objetivos](#objetivos)
3. [Relación con el temario](#temario)
4. [Fundamento fisiológico](#fisiologia)
5. [Modelo eléctrico y parámetros](#parametros)
6. [Formulación matemática](#modelo)
7. [Polos, ceros y estabilidad](#estabilidad)
8. [Error en estado estacionario](#error)
9. [Señal de entrada y condiciones de simulación](#entrada)
10. [Diseño del controlador PI](#controlador)
11. [Implementación en MATLAB y Simulink](#matlab)
12. [Reproducción en Python](#python)
13. [Resultados y discusión](#resultados)
14. [Flujo de trabajo](#flujo)
15. [Estructura del repositorio](#estructura)
16. [Requisitos y ejecución](#ejecucion)
17. [Reproducibilidad y alcance](#reproducibilidad)
18. [Conclusiones](#conclusiones)
19. [Referencias](#referencias)

---

<a id="resumen"></a>
## 1. Resumen

El sistema endocrino interviene en la regulación de procesos fisiológicos mediante señales hormonales y mecanismos de retroalimentación. En el SOP se presentan alteraciones de la función ovárica y de la regulación endocrina que pueden involucrar hiperandrogenismo, disfunción ovulatoria y cambios en la sensibilidad a la insulina.

Para estudiar de forma cualitativa la respuesta dinámica de un sistema regulado, se emplea un modelo eléctrico equivalente con dos resistencias, dos capacitores y un inductor. Las condiciones control y caso se representan mediante funciones de transferencia de tercer orden con una estructura común. El análisis incluye los polos, los ceros, la ganancia estática y el error en estado estacionario, así como una estrategia de seguimiento mediante un controlador PI.

La documentación reúne el modelo de Simulink, la bitácora, el desarrollo matemático, el cuaderno MATLAB, el código Python, una representación fisiológica elaborada en BioRender y las figuras de simulación. Los valores numéricos desarrollados en este README se obtienen del [script Python publicado](Proyectofinal.py); el circuito y el desarrollo original se documentan en los PDF del proyecto.

**Palabras clave:** sistema endocrino; síndrome de ovario poliquístico; SOP; circuito RLC; modelado de sistemas fisiológicos; función de transferencia; estabilidad; control PI; MATLAB; Simulink; Python.

[Volver al contenido](#contenido)

---

<a id="objetivos"></a>
## 2. Competencia y objetivos

### Competencia a desarrollar

Integrar conocimientos de fisiología, circuitos eléctricos, modelado matemático, programación y control automático para representar e interpretar la respuesta dinámica de un sistema fisiológico simplificado.

### Objetivo general

Modelar y analizar el comportamiento dinámico del sistema endocrino con enfoque en el SOP, comparar las condiciones control y caso y estudiar una estrategia de control retroalimentado que permita aproximar la respuesta del caso a la referencia.

### Objetivos específicos

- Describir los mecanismos fisiológicos relacionados con el SOP y delimitar el alcance de la analogía eléctrica.
- Identificar las variables de entrada, salida y parámetros de los modelos control y caso.
- Formular el modelo matemático y las funciones de transferencia correspondientes.
- Determinar los polos, ceros, estabilidad y error en estado estacionario de ambas plantas.
- Comparar las respuestas ante una misma excitación y analizar el efecto de los cambios de parámetros.
- Estudiar la acción de un controlador PI con retroalimentación negativa.
- Documentar la implementación en MATLAB/Simulink y Python, así como las evidencias de simulación.

[Volver al contenido](#contenido)

---

<a id="temario"></a>
## 3. Relación con el temario

| Área de la asignatura | Aplicación en el proyecto |
| :--- | :--- |
| Sistemas de control retroalimentados | Respuesta entrada–salida, error estacionario y estabilidad. |
| Modelado matemático | Analogía eléctrica, ecuaciones diferenciales, transformada de Laplace y función de transferencia. |
| Controladores | Acción proporcional e integral y seguimiento de una referencia. |
| Simulación computacional | Implementación y comparación de modelos en MATLAB/Simulink y Python. |

[Volver al contenido](#contenido)

---

<a id="fisiologia"></a>
## 4. Fundamento fisiológico

### Sistema endocrino y regulación hormonal

El eje hipotálamo–hipófisis–ovario coordina la función reproductiva. El hipotálamo libera la hormona liberadora de gonadotropinas (GnRH), que estimula la secreción hipofisaria de la hormona luteinizante (LH) y la hormona foliculoestimulante (FSH). Estas participan en la maduración folicular y la producción de hormonas ováricas. Las señales hormonales también intervienen en la retroalimentación del eje.

### Síndrome de ovario poliquístico

El SOP es un trastorno endocrino heterogéneo. Entre los mecanismos que pueden intervenir en su fisiopatología se encuentran el exceso de andrógenos, la alteración de la dinámica folicular y, en algunas personas, la resistencia a la insulina y la hiperinsulinemia. No todas las pacientes presentan las mismas alteraciones ni un mismo patrón hormonal.

En este proyecto, la condición control funciona como referencia dinámica y la condición caso representa cualitativamente una alteración de dicha dinámica. Los componentes eléctricos permiten modificar tiempos de respuesta y ganancias, pero no equivalen directamente a concentraciones hormonales medidas.

### Representación fisiológica en BioRender

<p align="center">
  <img src="Biorender.png" alt="Representación fisiológica del sistema endocrino con enfoque en SOP" width="820">
</p>
<p align="center"><em>Figura 1. Representación fisiológica elaborada en BioRender para el proyecto.</em></p>

[Consultar imagen original](Biorender.png) · [Consultar bitácora del proyecto](BitacoraProyecto.pdf)

[Volver al contenido](#contenido)

---

<a id="parametros"></a>
## 5. Modelo eléctrico y parámetros

### Analogía eléctrica

La estructura matemática utiliza elementos resistivos y de almacenamiento de energía. La siguiente interpretación es funcional: describe el papel de cada tipo de componente dentro del modelo y no establece una equivalencia clínica individual con una hormona.

| Símbolo | Elemento o variable | Interpretación en el modelo |
| :---: | :--- | :--- |
| Vₑ | Voltaje de entrada | Estímulo aplicado al sistema equivalente. |
| Vₛ | Voltaje de salida | Respuesta dinámica que se desea analizar. |
| R₁, R₂ | Resistencias | Oposición y disipación dentro de las trayectorias del modelo. |
| C, C₂ | Capacitores | Almacenamiento y acumulación en los procesos dinámicos. |
| L | Inductor | Inercia eléctrica frente a cambios de corriente. |

El modelo contiene tres elementos reactivos y la función de transferencia implementada posee un denominador cúbico. La topología se consulta en el [modelo Simulink](Proyectofinal.slx) y el [análisis matemático](Analisis%20matematico.pdf).

### Valores de los componentes

| Componente | Control | Caso | Unidad |
| :---: | ---: | ---: | :---: |
| R₁ | 10 | 100 | kΩ |
| R₂ | 1 | 10 | kΩ |
| C | 1 | 100 | µF |
| C₂ | 67 | 6700 | µF |
| L | 1 | 10 | µH |

*Tabla 1. Parámetros de las dos plantas definidos en `Proyectofinal.py`.*

Se conserva la misma expresión de la función de transferencia al sustituir los parámetros de cada condición. La comparación permite estudiar el efecto de los cambios de los componentes sobre la dinámica sin introducir una estructura matemática diferente.

[Volver al contenido](#contenido)

---

<a id="modelo"></a>
## 6. Formulación matemática

### 6.1. Relación entrada–salida

Para condiciones iniciales nulas, la función de transferencia se define como la relación entre la transformada de Laplace de la salida y la de la entrada:

$$
G(s)=\frac{V_s(s)}{V_e(s)}
$$

### 6.2. Función de transferencia general

La estructura empleada en el código Python se expresa mediante:

$$
G(s)=\frac{R_2C_2s+1}{a_3s^3+a_2s^2+a_1s+a_0}
$$

Los coeficientes están dados por:

$$
\begin{aligned}
a_3 &= R_1CLC_2 \\
a_2 &= LC_2+R_1R_2CC_2 \\
a_1 &= 2R_1C+R_2C_2+R_1C_2 \\
a_0 &= 2
\end{aligned}
$$

Por tanto, la expresión desarrollada es:

$$
\boxed{G(s)=\frac{R_2C_2s+1}{R_1CLC_2s^3+(LC_2+R_1R_2CC_2)s^2+(2R_1C+R_2C_2+R_1C_2)s+2}}
$$

El procedimiento a partir de las leyes de Kirchhoff y el desarrollo del circuito se encuentran en [Análisis matemático](Analisis%20matematico.pdf).

### 6.3. Función de transferencia del control

Sustituyendo los valores de la condición control:

$$
\boxed{G_{\mathrm{control}}(s)=\frac{0.067s+1}{6.7\times10^{-13}s^3+0.000670000067s^2+0.757s+2}}
$$

### 6.4. Función de transferencia del caso

Sustituyendo los valores de la condición caso:

$$
\boxed{G_{\mathrm{caso}}(s)=\frac{67s+1}{6.7\times10^{-7}s^3+670.000000067s^2+757s+2}}
$$

Ambos modelos son de tercer orden y tienen un cero finito. Los coeficientes anteriores corresponden a los parámetros publicados en Python.

### 6.5. Ecuación diferencial entrada–salida

Al multiplicar por el denominador y aplicar la transformada inversa de Laplace, con condiciones iniciales nulas, se obtiene la ecuación equivalente:

$$
a_3\frac{d^3v_s}{dt^3}+a_2\frac{d^2v_s}{dt^2}+a_1\frac{dv_s}{dt}+a_0v_s=R_2C_2\frac{dv_e}{dt}+v_e
$$

Esta ecuación describe la relación dinámica entre la entrada y la salida de la función de transferencia implementada. No sustituye las ecuaciones integro-diferenciales de malla del circuito físico.

### 6.6. Representación equivalente en variables de estado

Para disponer de una formulación de primer orden que no requiera derivar la señal de entrada, se define una realización canónica auxiliar:

$$
\begin{aligned}
\dot{x}_1 &= x_2 \\
\dot{x}_2 &= x_3 \\
\dot{x}_3 &= \frac{v_e-a_0x_1-a_1x_2-a_2x_3}{a_3} \\
v_s &= x_1+R_2C_2x_2
\end{aligned}
$$

Las variables auxiliares no se identifican con corrientes de malla ni con concentraciones hormonales. Esta realización es matemáticamente equivalente a la función de transferencia y puede utilizarse como comprobación independiente de la representación mediante bloques.

[Volver al contenido](#contenido)

---

<a id="estabilidad"></a>
## 7. Polos, ceros y estabilidad

### 7.1. Polos

Los polos son las raíces del polinomio característico de cada planta:

$$
a_3s^3+a_2s^2+a_1s+a_0=0
$$

| Polo | Control | Caso |
| :---: | ---: | ---: |
| p₁ | −9.999990 × 10⁸ | −1.000000 × 10⁹ |
| p₂ | −1.127204 × 10³ | −1.127203 |
| p₃ | −2.648215 | −2.648215 × 10⁻³ |

*Tabla 2. Raíces recalculadas a partir de los coeficientes de las plantas; valores aproximados en s⁻¹.*

Todos los polos son reales y negativos. En consecuencia, los dos modelos en lazo abierto son asintóticamente estables y no poseen modos oscilatorios complejos.

### 7.2. Ceros

El cero se obtiene igualando el numerador a cero:

$$
R_2C_2s+1=0
$$

$$
z=-\frac{1}{R_2C_2}
$$

| Condición | Cero (s⁻¹) |
| :--- | ---: |
| Control | −14.925373 |
| Caso | −0.014925373 |

### 7.3. Interpretación dinámica

El polo más cercano al origen determina la escala temporal dominante. En primera aproximación, la constante de tiempo asociada a ese polo es:

$$
\tau_{\mathrm{dom}}=\frac{1}{|p_{\mathrm{dom}}|}
$$

| Condición | Constante de tiempo dominante aproximada |
| :--- | ---: |
| Control | 0.378 s |
| Caso | 377.6 s |

El modelo caso presenta una dinámica dominante aproximadamente mil veces más lenta. La diferencia explica por qué, en un intervalo de simulación de pocos segundos, la respuesta del caso puede permanecer lejos de su valor final aun siendo estable.

Los polos muy alejados del origen representan escalas temporales extremadamente rápidas. La elección del algoritmo de integración y el paso de simulación es relevante si se desea resolver esos modos.

[Volver al contenido](#contenido)

---

<a id="error"></a>
## 8. Error en estado estacionario

El error en lazo abierto se define como la diferencia entre la entrada y la salida:

$$
E(s)=V_e(s)-V_s(s)=V_e(s)[1-G(s)]
$$

Para evaluar la ganancia estática se considera una entrada escalón unitario, independientemente de la señal seleccionada para las figuras del proyecto:

$$
V_e(s)=\frac{1}{s}
$$

Como las plantas son estables, se puede aplicar el teorema del valor final:

$$
e_{ss}=\lim_{s\to0}sE(s)=1-G(0)
$$

### Control

$$
G_{\mathrm{control}}(0)=\frac{1}{2}=0.5
$$

$$
\boxed{e_{ss,\mathrm{control}}=1-0.5=0.5}
$$

### Caso

$$
G_{\mathrm{caso}}(0)=\frac{1}{2}=0.5
$$

$$
\boxed{e_{ss,\mathrm{caso}}=1-0.5=0.5}
$$

| Condición | Valor final ante escalón unitario | Error estacionario | Error respecto a la unidad |
| :--- | ---: | ---: | ---: |
| Control | 0.5 V | 0.5 V | 50 % |
| Caso | 0.5 V | 0.5 V | 50 % |

*Tabla 3. Resultados analíticos de lazo abierto para las plantas publicadas en Python.*

Ambas plantas poseen la misma ganancia estática; por ello el error estacionario teórico es igual. Su diferencia se encuentra en la rapidez para alcanzar ese valor. El error observado al final de una simulación de 10 s no debe confundirse con el límite cuando el tiempo tiende a infinito.

[Volver al contenido](#contenido)

---

<a id="entrada"></a>
## 9. Señal de entrada y condiciones de simulación

El programa Python define cuatro señales: escalón unitario, pulso rectangular, rampa y senoide. La ejecución publicada selecciona la primera columna de la matriz de entradas, que corresponde a un **pulso rectangular de amplitud unitaria**, activo entre 1 y 1.5 s.

$$
v_e(t)=\begin{cases}
1\ \mathrm{V}, & 1\le t<1.5\ \mathrm{s} \\
0\ \mathrm{V}, & \text{en otro caso}
\end{cases}
$$

El pulso se utiliza para estudiar la respuesta ante una excitación de duración finita, la recuperación posterior y la diferencia dinámica entre las dos condiciones.

| Parámetro | Configuración del script Python |
| :--- | :--- |
| Tiempo inicial | 0 s |
| Tiempo final | 10 s |
| Intervalo de muestreo | 1 ms |
| Número de muestras | 10 001 |
| Condición inicial | 0 |
| Amplitud del pulso | 1 V |
| Duración del pulso | 0.5 s |

La entrada escalón también está definida en el código y es la segunda columna de la matriz. El escalón permite examinar el valor final y el error estacionario, mientras que el pulso permite analizar el comportamiento transitorio.

[Volver al contenido](#contenido)

---

<a id="controlador"></a>
## 10. Diseño del controlador PI

### 10.1. Ley de control

El propósito del control retroalimentado es que la respuesta de la planta del caso siga la trayectoria de referencia obtenida del modelo control. La diferencia entre ambas señales genera el error de seguimiento:

$$
e(t)=v_{s,\mathrm{control}}(t)-v_{s,\mathrm{tratamiento}}(t)
$$

El controlador proporcional-integral aplica una acción en función del error instantáneo y de su acumulación temporal:

$$
u_c(t)=K_Pe(t)+K_I\int_0^t e(\tau)\,d\tau
$$

Su función de transferencia es:

$$
K(s)=K_P+\frac{K_I}{s}=\frac{K_Ps+K_I}{s}
$$

### 10.2. Ganancias del controlador

| Ganancia | Valor publicado |
| :--- | ---: |
| Proporcional, Kₚ | 53640.8083 |
| Integral, Kᵢ | 5036623.8556 |
| Derivativa, K𝒹 | 0 |

*Tabla 4. Ganancias definidas en el código Python.*

Como la acción derivativa es nula, el controlador corresponde a un PI, aunque algunas variables del programa conservan la denominación PID.

$$
\boxed{K(s)=\frac{53640.8083s+5036623.8556}{s}}
$$

### 10.3. Arquitectura de seguimiento del caso

```mermaid
flowchart LR
    U[Entrada] --> H[Planta control]
    U --> C[Planta caso sin tratamiento]
    H --> S((Σ))
    S --> P[Controlador PI]
    P --> G[Planta caso]
    G --> Y[Salida con tratamiento]
    Y -->|Retroalimentación negativa| S
```

*Figura 2. Arquitectura de seguimiento propuesta para aplicar el PI a la planta caso.*

Con retroalimentación negativa unitaria, la transferencia desde la referencia hasta la salida del caso con tratamiento sería:

$$
T_{\mathrm{caso}}(s)=\frac{K(s)G_{\mathrm{caso}}(s)}{1+K(s)G_{\mathrm{caso}}(s)}
$$

Si la referencia es la salida de la planta control, la transferencia global desde la entrada original es:

$$
\frac{V_{s,\mathrm{tratamiento}}(s)}{V_e(s)}=G_{\mathrm{control}}(s)T_{\mathrm{caso}}(s)
$$

El script publicado construye actualmente el lazo cerrado con la planta control (`sys`), en lugar de la planta caso (`sysC`). Por ello, la respuesta generada por esa instrucción no demuestra por sí sola el seguimiento de la planta caso. La arquitectura anterior describe el objetivo de control; la implementación se debe contrastar con el modelo Simulink antes de afirmar su cumplimiento.

### 10.4. Equivalencia nominal con componentes electrónicos

El código también calcula los valores nominales para una realización PI basada en resistencias y una capacitancia:

$$
K_P=\frac{R_r}{R_e},\qquad K_I=\frac{1}{R_eC_r}
$$

$$
R_e=\frac{1}{K_IC_r},\qquad R_r=K_PR_e
$$

| Componente | Valor nominal calculado |
| :--- | ---: |
| Cᵣ | 1 µF |
| Rₑ | 0.198546 Ω |
| Rᵣ | 10.6502 kΩ |

Estos son valores algebraicos del controlador, no mediciones ni evidencia de una realización física. Su selección comercial y viabilidad electrónica requieren evaluación independiente.

[Volver al contenido](#contenido)

---

<a id="matlab"></a>
## 11. Implementación en MATLAB y Simulink

MATLAB y Simulink proporcionan el entorno de simulación para representar la dinámica del modelo, estudiar las respuestas y comparar las condiciones del sistema. El repositorio contiene los siguientes recursos:

| Archivo | Contenido |
| :--- | :--- |
| [Proyectofinal.mlx](Proyectofinal.mlx) | Cuaderno computacional de MATLAB. |
| [Proyectofinal.slx](Proyectofinal.slx) | Modelo de simulación de Simulink. |
| [Proyectofinal.pdf](Proyectofinal.pdf) | Documento PDF del proyecto asociado al cuaderno. |
| [Proyecto.matlab.pdf](Proyecto.matlab.pdf) | Figura o documento de resultados de MATLAB. |
| [Analisis matematico.pdf](Analisis%20matematico.pdf) | Desarrollo matemático del proyecto. |

Para verificar la equivalencia entre las representaciones, es necesario usar los mismos valores de componentes, condiciones iniciales y señal de entrada, así como comparar el voltaje de salida. La configuración del solver, el intervalo de simulación y las ganancias implementadas deben consultarse directamente en el modelo `.slx` y el cuaderno `.mlx`.

[Volver al contenido](#contenido)

---

<a id="python"></a>
## 12. Reproducción en Python

El archivo [Proyectofinal.py](Proyectofinal.py) realiza el cálculo de las funciones de transferencia, las raíces de los denominadores, las ganancias del controlador y las respuestas forzadas.

Se utilizan NumPy para los arreglos y el cálculo numérico, Matplotlib para las gráficas y Python Control Systems Library para representar y simular los sistemas dinámicos.

La gráfica generada por el código contempla cuatro señales:

| Señal | Representación en la figura |
| :--- | :--- |
| Voltaje de entrada | Vₑ(t) |
| Respuesta control | Vₛ(t): Control |
| Respuesta caso | Vₛ(t): Caso |
| Respuesta del lazo cerrado | PI(t): Tratamiento |

Las señales se obtienen mediante `forced_response`, mientras que el sistema retroalimentado se construye mediante `feedback` con signo negativo. El resultado se exporta a PDF.

[Consultar código fuente](Proyectofinal.py) · [Consultar figura de Python](Proyectofinal_python.pdf)

[Volver al contenido](#contenido)

---

<a id="resultados"></a>
## 13. Resultados y discusión

### Evidencias de simulación

| Entorno | Evidencia publicada |
| :--- | :--- |
| MATLAB / Simulink | [Abrir resultados de MATLAB](Proyecto.matlab.pdf) |
| Python | [Abrir resultados de Python](Proyectofinal_python.pdf) |
| Desarrollo analítico | [Abrir análisis matemático](Analisis%20matematico.pdf) |
| Documentación del proyecto | [Abrir bitácora](BitacoraProyecto.pdf) |

### Interpretación de los resultados analíticos

La comparación de polos y constantes de tiempo indica que la condición control posee una respuesta dominante considerablemente más rápida que el caso. El desplazamiento del polo dominante hacia el origen en la condición caso incrementa la escala temporal de su dinámica, sin generar inestabilidad de lazo abierto.

Ambas plantas tienen una ganancia estática de 0.5. Por tanto, su diferencia no se debe a un valor final distinto ante un escalón unitario, sino a la rapidez con la que evoluciona su respuesta. Ante un pulso de duración finita, es esperable una diferencia considerable en la amplitud transitoria y en la recuperación de cada condición.

La acción integral de un PI estable puede reducir el error de seguimiento ante referencias constantes. La efectividad específica del controlador para el caso requiere comprobar que el lazo cerrado utiliza la planta correspondiente, verificar sus polos y comparar las señales bajo condiciones equivalentes. No se reportan tiempos de establecimiento, sobreimpulsos o porcentajes de mejora medidos que no hayan sido verificados.

### Alcance biomédico

La simulación ilustra principios de regulación y control mediante variables eléctricas equivalentes. No representa una intervención farmacológica, una medición de hormonas ni un modelo clínicamente validado del SOP.

[Volver al contenido](#contenido)

---

<a id="flujo"></a>
## 14. Flujo de trabajo

```mermaid
flowchart TD
    A[Sistema endocrino y SOP] --> B[Fundamento fisiológico]
    B --> C[Analogía eléctrica y parámetros]
    C --> D[Modelo matemático]
    D --> E[Función de transferencia]
    E --> F[Control]
    E --> G[Caso]
    F --> H[Polos, estabilidad y error]
    G --> H
    H --> I[Selección de señal de entrada]
    I --> J[Simulación en MATLAB y Simulink]
    I --> K[Reproducción en Python]
    H --> L[Diseño del controlador PI]
    L --> J
    L --> K
    J --> M[Comparación de resultados]
    K --> M
    M --> N[Documentación y evidencias en GitHub]
```

*Figura 3. Secuencia general de modelado, análisis, simulación y documentación.*

[Volver al contenido](#contenido)

---

<a id="estructura"></a>
## 15. Estructura del repositorio

La organización corresponde a los archivos publicados en la rama `main` del repositorio.

```text
Proyecto-final/
├── README.md
├── Analisis matematico.pdf
├── Biorender.png
├── BitacoraProyecto.pdf
├── LICENSE
├── Proyecto.matlab.pdf
├── Proyectofinal.mlx
├── Proyectofinal.pdf
├── Proyectofinal.py
├── Proyectofinal.slx
└── Proyectofinal_python.pdf
```

| Categoría | Archivos |
| :--- | :--- |
| Documentación técnica | [BitacoraProyecto.pdf](BitacoraProyecto.pdf) · [Analisis matematico.pdf](Analisis%20matematico.pdf) |
| Modelo fisiológico | [Biorender.png](Biorender.png) |
| MATLAB | [Proyectofinal.mlx](Proyectofinal.mlx) · [Proyectofinal.pdf](Proyectofinal.pdf) |
| Simulink | [Proyectofinal.slx](Proyectofinal.slx) |
| Python | [Proyectofinal.py](Proyectofinal.py) |
| Resultados | [Proyecto.matlab.pdf](Proyecto.matlab.pdf) · [Proyectofinal_python.pdf](Proyectofinal_python.pdf) |
| Licencia | [LICENSE](LICENSE) |

[Volver al contenido](#contenido)

---

<a id="ejecucion"></a>
## 16. Requisitos y ejecución

### Herramientas

| Herramienta | Aplicación |
| :--- | :--- |
| MATLAB | Cálculo y ejecución del cuaderno computacional. |
| Simulink | Simulación mediante diagramas de bloques. |
| Control System Toolbox | Funciones de análisis de sistemas dinámicos. |
| Simscape Electrical | Requerido si el modelo utiliza componentes eléctricos de Simscape. |
| Python 3 | Reproducción de las simulaciones. |
| NumPy, Matplotlib, control | Dependencias del script Python. |
| BioRender | Elaboración de la representación fisiológica. |

### Descargar el repositorio

```bash
git clone https://github.com/l23212219-bot/Proyecto-final.git
cd Proyecto-final
```

### Ejecutar en MATLAB

1. Abrir MATLAB y establecer la carpeta del repositorio como directorio de trabajo.
2. Abrir `Proyectofinal.slx` y revisar la configuración del modelo.
3. Abrir `Proyectofinal.mlx` y ejecutar las secciones correspondientes.
4. Comparar las señales obtenidas con las evidencias incluidas.

### Ejecutar en Python

Instalar las dependencias desde una terminal:

```bash
python -m pip install numpy matplotlib control
```

Ejecutar el programa:

```bash
python Proyectofinal.py
```

En la configuración publicada, el script exporta una figura denominada `Step_python.pdf`; esa etiqueta no coincide con la columna de entrada seleccionada, que contiene un pulso rectangular. La evidencia incluida en el repositorio tiene el nombre `Proyectofinal_python.pdf`.

[Volver al contenido](#contenido)

---

<a id="reproducibilidad"></a>
## 17. Reproducibilidad y alcance

Para realizar una comparación consistente entre MATLAB, Simulink y Python, se deben verificar los siguientes criterios:

- Misma expresión de la planta y mismos parámetros eléctricos para cada condición.
- Mismas condiciones iniciales, señal de entrada e intervalo temporal.
- Inclusión de los tres polos de cada planta en el análisis; el script actual calcula tres raíces, aunque su mensaje de consola muestra solamente dos.
- Correspondencia entre la entrada seleccionada y la etiqueta de la figura.
- Aplicación del controlador a la planta que se desea controlar y verificación de estabilidad del lazo cerrado.
- Comparación de las señales y de los indicadores de desempeño mediante las evidencias de simulación.

Los resultados numéricos expuestos se derivan de los coeficientes publicados en Python. Las evidencias PDF y los archivos de MATLAB/Simulink constituyen la documentación original y deben consultarse para confirmar la concordancia entre implementaciones.

Los parámetros son valores de un modelo eléctrico académico, no estimaciones de parámetros fisiológicos a partir de datos experimentales. Por tanto, no se establece una correspondencia cuantitativa entre voltaje y concentración hormonal, ni se atribuye eficacia terapéutica al controlador.

[Volver al contenido](#contenido)

---

<a id="conclusiones"></a>
## 18. Conclusiones

El proyecto integra herramientas de Ingeniería Biomédica y control automático para estudiar cualitativamente la dinámica de un sistema endocrino con enfoque en el SOP. La formulación mediante funciones de transferencia permite analizar dos condiciones con la misma estructura matemática y diferentes parámetros eléctricos.

Los modelos publicados presentan tres polos reales negativos y son estables en lazo abierto. El caso posee una constante de tiempo dominante significativamente mayor que la del control, mientras que las dos plantas comparten la misma ganancia estática. Esto permite distinguir entre el comportamiento transitorio y el error en estado estacionario.

El controlador proporcional-integral proporciona una estrategia para estudiar el seguimiento de una referencia. La comprobación de su desempeño sobre la planta caso requiere que las implementaciones numéricas representen la misma arquitectura de retroalimentación.

La documentación del proyecto reúne el fundamento fisiológico, el desarrollo matemático, los modelos computacionales y las evidencias de simulación, con el objetivo de facilitar su consulta, reproducción y evaluación académica. El modelo se limita a una analogía educativa y no constituye una representación clínica validada del síndrome.

[Volver al contenido](#contenido)

---

<a id="referencias"></a>
## 19. Referencias

### Bibliografía de apoyo

1. Khoo, M. C. K. (2018). *Physiological control systems: Analysis, simulation, and estimation* (2.ª ed.). IEEE Press/Wiley.
2. Hall, J. E., & Hall, M. E. (2021). *Guyton and Hall textbook of medical physiology* (14.ª ed.). Elsevier.
3. Rosenfield, R. L., & Ehrmann, D. A. (2016). The pathogenesis of polycystic ovary syndrome (PCOS): The hypothesis of PCOS as functional ovarian hyperandrogenism revisited. *Endocrine Reviews, 37*(5), 467–520. https://doi.org/10.1210/er.2015-1104
4. Cobelli, C., & Carson, E. (2008). *Introduction to modeling in physiology and medicine*. Academic Press.
5. Valle Trujillo, P. A. (2026). *Syllabus para Modelado de Sistemas Fisiológicos*. Tecnológico Nacional de México / Instituto Tecnológico de Tijuana. https://biomath.xyz/course/

### Recursos académicos y computacionales

- [Repositorio de la asignatura — MSF-IBF1020](https://github.com/DrPaulValle/MSF-IBF1020).
- [Práctica 2 — Modelo del sistema cardiovascular](https://github.com/l23212219-bot/MSFP2).
- [Práctica 3 — Modelado y control del sistema musculoesquelético](https://github.com/l23212219-bot/MSFP3).
- [Práctica 4 — Modelado y control del sistema endocrino](https://github.com/l23212219-bot/MSFP4).
- [Documentación de MATLAB y Simulink](https://www.mathworks.com/help/).
- [Python Control Systems Library](https://python-control.readthedocs.io/).

[Volver al contenido](#contenido)

---

## Licencia y uso académico

Este repositorio se presenta como evidencia del proyecto final de la asignatura **Modelado de Sistemas Fisiológicos**, del programa de Ingeniería Biomédica del Instituto Tecnológico de Tijuana. El código y los materiales se rigen por la [licencia incluida en el repositorio](LICENSE). Los resultados tienen un propósito académico y no deben utilizarse como herramienta de diagnóstico o tratamiento médico.
