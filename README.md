[![Open in MATLAB Online](https://www.mathworks.com/images/responsive/global/open-in-matlab-online.svg)](https://matlab.mathworks.com/open/github/v1?repo=l23212219-bot/Proyecto-final)

# Proyecto final — Modelado y control del sistema endocrino aplicado al síndrome de ovario poliquístico (SOP)

Repositorio académico de la asignatura **Modelado de Sistemas Fisiológicos**, correspondiente al programa de **Ingeniería Biomédica** del Tecnológico Nacional de México / Instituto Tecnológico de Tijuana. El proyecto integra fisiología humana, analogías eléctricas, modelado matemático, análisis de estabilidad, simulación computacional y diseño de un controlador para comparar la respuesta dinámica de un individuo sano (**control**) con la de un individuo con síndrome de ovario poliquístico (**caso**).

El sistema estudiado corresponde al eje hipotálamo–hipófisis–ovario (HHO), representado mediante un circuito RLC de parámetros concentrados. Se conserva la misma topología eléctrica en ambos modelos y se modifican exclusivamente los valores de sus componentes para representar cualitativamente las alteraciones asociadas con el SOP.

**Docente:** Dr. Paul Antonio Valle Trujillo  
**Correo:** paul.valle@tectijuana.edu.mx  
**Departamento:** Ingeniería Eléctrica y Electrónica  
**Institución:** Tecnológico Nacional de México / Instituto Tecnológico de Tijuana  
**Asignatura:** Modelado de Sistemas Fisiológicos (IBF-1020)  
**Programa:** Ingeniería Biomédica  
**Periodo:** 2026-2

### Integrantes del equipo

| Nombre | Número de control | Correo institucional |
|---|---|---|
| Gómez Quiroa Emiliano | 23212196 | l23212196@tectijuana.edu.mx |
| Navarro Rodríguez Sergio Andree | 23212219 | l23212219@tectijuana.edu.mx |
| Trinidad Diaz Kiara Vianney | 23212240 | l23212240@tectijuana.edu.mx |

**Repositorio de la asignatura:** [MSF-IBF1020](https://github.com/DrPaulValle/MSF-IBF1020)  
**Sede:** Blvd. Alberto Limón Padilla s/n, C. P. 22454, Tijuana, B. C., México.

---

<a id="contenido"></a>
## Contenido

1. [Resumen](#resumen)
2. [Competencia y objetivos](#objetivos)
3. [Relación con el temario](#temario)
4. [Sistema fisiológico y enfermedad](#fisiologia)
5. [Modelo físico y analogía eléctrica](#analogia)
6. [Comparación entre control y caso](#parametros)
7. [Formulación matemática](#modelo)
8. [Análisis temporal y de estabilidad](#analisis)
9. [Selección de la señal de entrada](#senales)
10. [Implementación en MATLAB, Simulink y Simscape](#matlab)
11. [Control en lazo cerrado y sintonización PI](#pid)
12. [Reproducción en Python](#python)
13. [Resultados y discusión](#resultados)
14. [Limitaciones del modelo](#limitaciones)
15. [Flujo de trabajo](#flujo)
16. [Estructura del repositorio](#estructura)
17. [Requisitos y reproducibilidad](#requisitos)
18. [Conclusiones](#conclusiones)
19. [Referencias](#referencias)

---

<a id="resumen"></a>
## 1. Resumen

El proyecto tiene como propósito desarrollar un modelo eléctrico y matemático que permita estudiar la dinámica del sistema endocrino bajo dos condiciones fisiológicas: un individuo sano y un individuo con síndrome de ovario poliquístico (SOP). La cascada de señalización, transporte, almacenamiento y depuración hormonal se aproxima mediante resistencias, capacitancias e inductancia.

A partir del circuito equivalente se establecen las ecuaciones integro-diferenciales, se obtiene la función de transferencia y se analizan los polos y el error en estado estacionario. La simulación permite contrastar las respuestas de ambos conjuntos de parámetros ante un estímulo común. Adicionalmente, se incorpora una estrategia de control proporcional-integral (PI) como representación computacional de una intervención correctiva.

La comparación se desarrolla mediante MATLAB, Simulink, Simscape Electrical y Python. El modelo es **fenomenológico y cualitativo**: los parámetros fueron seleccionados heurísticamente para producir respuestas diferenciadas, no identificados a partir de mediciones clínicas.

**Palabras clave:** sistema endocrino; síndrome de ovario poliquístico; eje hipotálamo–hipófisis–ovario; circuito RLC; función de transferencia; controlador PI; MATLAB; Simulink; Python.

[Volver al contenido](#contenido)

---

<a id="objetivos"></a>
## 2. Competencia y objetivos

### Competencia a desarrollar

Aplicar los principios de ingeniería de control y modelado matemático a un sistema fisiológico, relacionando las características de sus respuestas dinámicas con una analogía eléctrica y con las limitaciones de dicha representación.

### Objetivo general

Modelar y analizar el comportamiento del sistema endocrino asociado con el SOP mediante un circuito eléctrico equivalente, comparando las respuestas del control y del caso y estudiando una estrategia de control en lazo cerrado.

### Objetivos específicos

- Identificar el funcionamiento normal del eje HHO y las alteraciones asociadas con el SOP.
- Establecer la correspondencia entre los componentes eléctricos y las propiedades fisiológicas representadas.
- Definir parámetros para el control y el caso sin modificar la topología del circuito.
- Obtener las ecuaciones integro-diferenciales, la función de transferencia y una representación equivalente de primer orden.
- Calcular los polos y el error en estado estacionario ante un escalón unitario de prueba.
- Seleccionar y justificar una señal de entrada que represente la secreción hormonal.
- Implementar el sistema mediante herramientas de simulación y analizar su respuesta temporal.
- Incorporar un controlador PI y reproducir el comportamiento mediante Python.
- Documentar los resultados, las evidencias y las limitaciones de la analogía.

[Volver al contenido](#contenido)

---

<a id="temario"></a>
## 3. Relación con el temario

| Unidad | Área | Aplicación en el proyecto |
|---|---|---|
| I | Sistemas de control retroalimentados | Señales, respuesta temporal, estabilidad, error y retroalimentación negativa. |
| II | Modelado matemático | Analogía eléctrica, leyes de Kirchhoff, ecuaciones integro-diferenciales y función de transferencia. |
| III | Controladores | Control proporcional-integral y análisis de lazo cerrado. |

[Volver al contenido](#contenido)

---

<a id="fisiologia"></a>
## 4. Sistema fisiológico y enfermedad

### Funcionamiento normal

El eje hipotálamo–hipófisis–ovario regula el ciclo reproductivo femenino. El hipotálamo libera GnRH de manera pulsátil, estimulando a la hipófisis para secretar la hormona luteinizante (LH) y la hormona foliculoestimulante (FSH). Estas gonadotropinas actúan sobre los ovarios y regulan la maduración folicular y la producción de estrógenos, progesterona y andrógenos. La retroalimentación hormonal participa en el mantenimiento del equilibrio dinámico del sistema.

### Síndrome de ovario poliquístico

El SOP es una endocrinopatía asociada con disfunción ovulatoria, hiperandrogenismo y, en algunas pacientes, morfología ovárica poliquística. Puede acompañarse de alteraciones en los pulsos de LH, resistencia a la insulina e hiperinsulinemia compensatoria. La disminución de la globulina fijadora de hormonas sexuales (SHBG) puede incrementar la disponibilidad de andrógenos libres. La alteración de la maduración folicular también contribuye a la disfunción ovulatoria.

<p align="center">
  <img src="Biorender.png" alt="Representación del sistema endocrino elaborada en BioRender" width="800">
</p>
<p align="center"><em>Figura 1. Representación fisiológica del sistema de estudio elaborada en BioRender.</em></p>

### Alcance fisiológico de la representación

El circuito aproxima la transmisión de un estímulo hormonal desde su origen hasta la respuesta del órgano diana, incorporando efectos de transporte, almacenamiento y depuración. No representa de manera explícita las concentraciones de cada hormona, sus receptores ni todos los mecanismos de retroalimentación del eje HHO.

[Volver al contenido](#contenido)

---

<a id="analogia"></a>
## 5. Modelo físico y analogía eléctrica

| Elemento | Función eléctrica | Interpretación fisiológica propuesta |
|---|---|---|
| $V_e(t)$ | Fuente de tensión | Estímulo hormonal inicial normalizado. |
| $R_1$ | Resistencia en serie | Oposición al transporte sistémico de la señal hormonal. |
| $C$ | Capacitor en derivación | Volumen de distribución y almacenamiento transitorio en plasma. |
| $L$ | Inductor en serie | Inercia metabólica o retraso de los procesos biosintéticos. |
| $C_1$ | Capacitor de acoplamiento | Transmisión de cambios dinámicos hacia la etapa diana. |
| $R_2$ | Resistencia de carga | Resistencia a la captación celular y depuración metabólica. |
| $C_2$ | Capacitor de carga | Almacenamiento local o acumulación en el compartimento ovárico. |
| $V_s(t)$ | Voltaje de salida | Respuesta hormonal u ovárica normalizada en el órgano diana. |

### Topología del circuito

La fuente de voltaje alimenta a la resistencia R₁. Después de esta resistencia se encuentra un nodo conectado a tierra a través del capacitor C. Desde dicho nodo parte la rama en serie formada por L, C₁, R₂ y C₂. La salida se mide sobre la rama R₂–C₂.

```mermaid
flowchart LR
    E[Entrada Ve] --> R1[R1]
    R1 --> A((Nodo A))
    A --> L[L]
    A --> C[C]
    C --> G((Referencia))
    L --> C1[C1]
    C1 --> B((Salida Vs))
    B --> R2[R2]
    R2 --> C2[C2]
    C2 --> G
```

**Figura 2.** Esquema de conectividad del circuito equivalente. El diagrama eléctrico original se encuentra en la primera página de la [bitácora del proyecto](BitacoraProyecto.pdf).

> La correspondencia eléctrica es una analogía didáctica. En particular, la inductancia no posee una equivalencia biofísica directa en los procesos de transporte hormonal considerados.

[Volver al contenido](#contenido)

---

<a id="parametros"></a>
## 6. Comparación entre control y caso

### Parámetros de los componentes

Los valores utilizados se encuentran documentados en la bitácora y coinciden con la definición de las plantas en el programa Python del repositorio.

| Componente | Control (sano) | Caso (SOP) | Factor de cambio |
|---|---:|---:|---:|
| $R_1$ | 10 kΩ | 100 kΩ | ×10 |
| $R_2$ | 1 kΩ | 10 kΩ | ×10 |
| $C$ | 1 µF | 100 µF | ×100 |
| $C_1$ | 67 µF | 6700 µF | ×100 |
| $C_2$ | 67 µF | 6700 µF | ×100 |
| $L$ | 1 µH | 10 µH | ×10 |

### Interpretación de los cambios

- **Resistencias:** el incremento representa cualitativamente una mayor oposición al transporte y a la captación de la señal hormonal.
- **Capacitancias:** el aumento representa una mayor capacidad de almacenamiento y produce una dinámica de carga y descarga más lenta.
- **Inductancia:** su aumento modifica el término asociado con el retraso dinámico. Sin embargo, su magnitud es muy pequeña frente a las resistencias, por lo que predomina la dinámica RC en la escala temporal observada.

Por ejemplo, el producto R₁C pasa de 0.01 s en el control a 10 s en el caso. Este producto caracteriza una escala temporal de la red, pero no constituye por sí solo la constante de tiempo completa del sistema.

> Los factores de cambio son heurísticos. No deben interpretarse como incrementos cuantitativos de resistencia a la insulina, concentración hormonal o volumen ovárico observados en pacientes.

[Volver al contenido](#contenido)

---

<a id="modelo"></a>
## 7. Formulación matemática

La formulación siguiente se deriva del circuito de la primera página de la bitácora y de la condición C₁ = C₂ utilizada en ambos conjuntos de parámetros. Se adopta el sentido horario de las corrientes de malla y se consideran condiciones iniciales nulas para la función de transferencia.

### 7.1. Ecuaciones integro-diferenciales (EID)

Sean $i_1(t)$ la corriente que atraviesa R₁ e $i_2(t)$ la corriente que circula por la rama L–C₁–R₂–C₂. La corriente del capacitor C es la diferencia de ambas corrientes.

$$
i_C(t)=i_1(t)-i_2(t)
$$

**Primera malla:**

$$
V_e(t)=R_1i_1(t)+\frac{1}{C}\int_0^t[i_1(\tau)-i_2(\tau)]\,d\tau
$$

**Segunda malla:**

$$
\begin{aligned}
\frac{1}{C}\int_0^t[i_1(\tau)-i_2(\tau)]\,d\tau
&=L\frac{di_2(t)}{dt}+R_2i_2(t)\\
&\quad+\left(\frac{1}{C_1}+\frac{1}{C_2}\right)\int_0^t i_2(\tau)\,d\tau
\end{aligned}
$$

**Ecuación de salida:**

$$
V_s(t)=R_2i_2(t)+\frac{1}{C_2}\int_0^t i_2(\tau)\,d\tau
$$

### 7.2. Función de transferencia

Al aplicar la transformada de Laplace con condiciones iniciales nulas y utilizar $C_1=C_2$, las ecuaciones de malla se expresan como:

$$
V_e(s)=\left(R_1+\frac{1}{sC}\right)I_1(s)-\frac{I_2(s)}{sC}
$$

$$
0=-\frac{I_1(s)}{sC}+\left(sL+R_2+\frac{2}{sC_2}+\frac{1}{sC}\right)I_2(s)
$$

$$
V_s(s)=\left(R_2+\frac{1}{sC_2}\right)I_2(s)
$$

Despejando las corrientes y formando el cociente salida–entrada se obtiene:

$$
G(s)=\frac{V_s(s)}{V_e(s)}
$$

$$
\boxed{G(s)=\frac{R_2C_2s+1}{a_3s^3+a_2s^2+a_1s+a_0}}
$$

donde

$$
\begin{aligned}
a_3&=R_1CLC_2,\\
a_2&=LC_2+R_1R_2CC_2,\\
a_1&=2R_1C+R_2C_2+R_1C_2,\\
a_0&=2.
\end{aligned}
$$

La función de transferencia es de tercer orden. Los dos capacitores de la rama serie comparten la misma corriente, por lo que su comportamiento combinado puede representarse mediante una capacitancia equivalente cuando las condiciones iniciales son nulas.

### 7.3. Funciones de transferencia de control y caso

**Control:**

$$
\boxed{G_{\mathrm{control}}(s)=\frac{0.067s+1}{6.7\times10^{-13}s^3+6.70000067\times10^{-4}s^2+0.757s+2}}
$$

**Caso:**

$$
\boxed{G_{\mathrm{caso}}(s)=\frac{67s+1}{6.7\times10^{-7}s^3+670.000000067s^2+757s+2}}
$$

Ambas expresiones tienen la misma estructura matemática, pero coeficientes distintos como consecuencia del cambio de parámetros eléctricos.

### 7.4. Representación mediante EDO de primer orden

Se definen tres variables de estado: el voltaje del capacitor C, la corriente de la rama serie y la carga común de los capacitores C₁ y C₂.

$$
x_1=v_C,\qquad x_2=i_2,\qquad x_3=q
$$

$$
\begin{aligned}
\dot{x}_1&=\frac{1}{C}\left(\frac{V_e-x_1}{R_1}-x_2\right),\\
\dot{x}_2&=\frac{1}{L}\left[x_1-R_2x_2-\left(\frac{1}{C_1}+\frac{1}{C_2}\right)x_3\right],\\
\dot{x}_3&=x_2,\\
V_s&=R_2x_2+\frac{x_3}{C_2}.
\end{aligned}
$$

Esta representación permite implementar la dinámica utilizando integradores, sumadores y ganancias. El desarrollo matemático del equipo se encuentra en [Análisis matemático](Analisis%20matematico.pdf).

[Volver al contenido](#contenido)

---

<a id="analisis"></a>
## 8. Análisis temporal y de estabilidad

### 8.1. Polos del sistema

Los polos se obtienen a partir de las raíces del denominador de la función de transferencia:

$$
a_3s^3+a_2s^2+a_1s+a_0=0
$$

Los valores siguientes fueron calculados a partir de los coeficientes de las plantas documentadas.

| Polo | Control (s⁻¹) | Caso (s⁻¹) |
|---|---:|---:|
| $p_1$ | −9.999990 × 10⁸ | −1.000000 × 10⁹ |
| $p_2$ | −1.127204 × 10³ | −1.127203 |
| $p_3$ | −2.648215 | −2.648215 × 10⁻³ |

Los tres polos de cada planta son reales y negativos, por lo que ambos modelos entrada–salida son asintóticamente estables. El polo dominante del caso se encuentra considerablemente más cerca del origen, lo que indica una dinámica mucho más lenta. La presencia de un polo extremadamente rápido explica la separación entre escalas temporales y la conveniencia de emplear un solver adecuado para sistemas rígidos.

### 8.2. Error en estado estacionario ante escalón unitario

Como prueba matemática independiente de la señal elegida para la simulación principal, se considera una entrada escalón unitario:

$$
V_e(s)=\frac{1}{s}
$$

El error entre entrada y salida de la planta en lazo abierto es:

$$
E(s)=V_e(s)-V_s(s)=\frac{1-G(s)}{s}
$$

Aplicando el teorema del valor final a las plantas estables:

$$
e_{ss}=\lim_{s\to0}sE(s)=1-G(0)
$$

Para ambos conjuntos de parámetros:

$$
G_{\mathrm{control}}(0)=G_{\mathrm{caso}}(0)=\frac{1}{2}
$$

$$
\boxed{e_{ss,\mathrm{control}}=e_{ss,\mathrm{caso}}=0.5}
$$

Por tanto, ambas plantas presentan un error del 50 % respecto al escalón unitario en régimen permanente. La diferencia fundamental entre el control y el caso corresponde a su **comportamiento transitorio**, no a la ganancia estática. Para un pulso de duración finita, en cambio, tanto la entrada como la salida tienden a cero con el tiempo y el error final también es nulo.

[Volver al contenido](#contenido)

---

<a id="senales"></a>
## 9. Selección de la señal de entrada

### Comparación de alternativas

| Señal | Interpretación para el sistema endocrino |
|---|---|
| Escalón | Estímulo hormonal sostenido; útil para estudiar el valor final. |
| Pulso rectangular | Liberación hormonal temporal seguida del cese del estímulo. |
| Rampa | Incremento progresivo de la excitación. |
| Sinusoidal | Representación simplificada de una variación periódica. |
| Pseudoaleatoria | Excitación de identificación sin interpretación fisiológica directa en este modelo. |

### Señal seleccionada: pulso rectangular de amplitud unitaria

La señal elegida en el análisis fisiológico es el pulso rectangular de duración finita, debido al carácter pulsátil de la secreción de hormonas como GnRH y LH.

$$
V_e(t)=A[u(t-t_0)-u(t-t_1)]
$$

La configuración observada en la gráfica de la bitácora y en el script Python corresponde a:

$$
\boxed{V_e(t)=u(t-1)-u(t-1.5)}
$$

| Parámetro | Valor |
|---|---:|
| Amplitud | 1 V |
| Inicio del pulso | 1 s |
| Fin del pulso | 1.5 s |
| Duración | 0.5 s |
| Ventana de la gráfica de referencia | 0–10 s |
| Incremento temporal en Python | 0.001 s |

El pulso puede implementarse en Simulink mediante la suma de dos bloques Step, uno ascendente en 1 s y otro descendente en 1.5 s. También puede utilizarse un generador de pulsos configurado para una sola activación dentro de la ventana analizada.

La documentación fisiológica propone adicionalmente una ventana de hasta 500 s para estudiar la descarga lenta del caso. La gráfica de 10 s permite observar el estímulo y la respuesta temprana, pero no todo el régimen transitorio del caso.

[Volver al contenido](#contenido)

---

<a id="matlab"></a>
## 10. Implementación en MATLAB, Simulink y Simscape

La simulación del sistema se organiza en torno a tres representaciones equivalentes de la planta:

| Representación | Implementación | Finalidad |
|---|---|---|
| Ecuaciones integro-diferenciales | Simulink: ganancias, sumadores e integradores. | Representar las relaciones obtenidas mediante Kirchhoff. |
| Función de transferencia | Simulink: Transfer Fcn. | Comparar la dinámica entrada–salida de control y caso. |
| Circuito equivalente | Simscape Electrical: resistencias, capacitores e inductor. | Evaluar el comportamiento mediante la topología eléctrica. |

El modelo se encuentra en [`Proyectofinal.slx`](Proyectofinal.slx) y el cuaderno de trabajo en [`Proyectofinal.mlx`](Proyectofinal.mlx). Las exportaciones PDF se incluyen para consultar la documentación y los resultados sin necesidad de abrir MATLAB.

### Configuración de la simulación

- Mantener la misma entrada y condiciones iniciales al comparar las plantas.
- Introducir los parámetros de cada condición en unidades del SI.
- Utilizar un sensor de voltaje para medir la rama R₂–C₂ en la representación eléctrica.
- Elegir un solver apto para la rigidez numérica del modelo y comprobar la convergencia al modificar las tolerancias.
- Comparar las señales de las diferentes representaciones bajo la misma configuración temporal.

[Volver al contenido](#contenido)

---

<a id="pid"></a>
## 11. Control en lazo cerrado y sintonización PI

La estrategia de control representa una intervención correctiva de forma abstracta. El programa del proyecto define un controlador con ganancias proporcional, integral y derivativa; debido a que la ganancia derivativa es cero, se trata específicamente de un **controlador PI**.

### Ley de control

$$
\begin{aligned}
e(t)&=r(t)-y(t),\\
u_c(t)&=k_Pe(t)+k_I\int_0^t e(\tau)\,d\tau.
\end{aligned}
$$

$$
K(s)=k_P+\frac{k_I}{s}
$$

### Ganancias empleadas en Python

| Ganancia | Valor |
|---|---:|
| $k_P$ | 461514.0845 |
| $k_I$ | 3414506425.5587 |
| $k_D$ | 0 |

$$
K(s)=\frac{461514.0845s+3412506425.5587}{s}
$$

La implementación en Python establece una retroalimentación negativa unitaria alrededor de la planta del control sano:

$$
T(s)=\frac{K(s)G_{\mathrm{control}}(s)}{1+K(s)G_{\mathrm{control}}(s)}
$$

En el script, la salida del modelo sano se utiliza además como referencia del sistema realimentado. Por tanto, la curva denominada **Tratamiento** corresponde a esta configuración computacional concreta, y no a la aplicación del PI directamente sobre la planta del caso.

### Equivalencia nominal con componentes eléctricos

Para la realización PI ideal descrita en el código:

$$
k_P=\frac{R_r}{R_e},\qquad k_I=\frac{1}{R_eC_r}
$$

| Componente | Valor nominal calculado |
|---|---:|
| $C_r$ | 1 µF |
| $R_e$ | 0.198546 Ω |
| $R_r$ | 10.650152 kΩ |

Estos valores corresponden al cálculo teórico del controlador. No constituyen evidencia de un montaje analógico físico ni de un tratamiento médico validado.

[Volver al contenido](#contenido)

---

<a id="python"></a>
## 12. Reproducción en Python

El archivo [`Proyectofinal.py`](Proyectofinal.py) permite definir los dos modelos matemáticos, calcular sus polos, construir el controlador y generar las curvas de respuesta mediante simulación de sistemas lineales.

El flujo de ejecución comprende la definición del vector temporal, la generación de señales de entrada, la construcción de las funciones de transferencia de control y caso, la configuración de la retroalimentación negativa y la generación de la figura comparativa.

Aunque el script define escalón, pulso, rampa y senoide, su ciclo de simulación activo procesa únicamente la primera columna de entradas, correspondiente al pulso rectangular. La etiqueta interna del primer archivo generado es `Step_python.pdf`; la señal aplicada en el cálculo es un pulso, no un escalón sostenido. El resultado PDF disponible en el repositorio se enlaza en la sección siguiente.

Para reproducir el proyecto con Python, instalar las dependencias y ejecutar el programa desde la carpeta del repositorio:

```bash
python -m pip install numpy matplotlib control
python Proyectofinal.py
```

[Volver al contenido](#contenido)

---

<a id="resultados"></a>
## 13. Resultados y discusión

### Evidencias del proyecto

| Recurso | Archivo |
|---|---|
| Bitácora: circuito, parámetros, gráfica inicial y análisis fisiológico | [BitacoraProyecto.pdf](BitacoraProyecto.pdf) |
| Desarrollo matemático | [Analisis matematico.pdf](Analisis%20matematico.pdf) |
| Documento del proyecto | [Proyectofinal.pdf](Proyectofinal.pdf) |
| Resultado MATLAB | [Proyecto.matlab.pdf](Proyecto.matlab.pdf) |
| Resultado Python | [Proyectofinal_python.pdf](Proyectofinal_python.pdf) |
| Representación fisiológica | [Biorender.png](Biorender.png) |

### Comparación de la respuesta del control y el caso

En la gráfica de la página 2 de la bitácora se observa el pulso de entrada entre 1 y 1.5 s. La respuesta del control aumenta durante el estímulo, alcanza un pico cercano a 0.4 V y disminuye posteriormente. La respuesta del caso presenta un pico mucho menor, del orden de 0.04 V en esa ventana gráfica.

| Característica | Control (sano) | Caso (SOP) |
|---|---|---|
| Amplitud ante el pulso | Mayor | Menor |
| Dinámica dominante | Relativamente rápida | Mucho más lenta |
| Respuesta observable | Aumento y recuperación tras el estímulo | Respuesta atenuada en la ventana de 10 s |
| Polos de la planta | Reales negativos | Reales negativos |
| Ganancia estática | 0.5 | 0.5 |

La diferencia se explica por el incremento de los elementos resistivos y capacitivos del caso. La atenuación observada ante el pulso no implica una reducción de la ganancia estática; la excitación termina antes de que la planta lenta alcance el valor correspondiente a un estímulo sostenido.

### Interpretación de la salida y el tratamiento

El voltaje de salida es una variable normalizada que aproxima la respuesta en el órgano diana. El controlador PI representa una estrategia matemática de seguimiento respecto a la respuesta sana, tal como se encuentra configurado en Python. Para evaluar una intervención sobre el caso sería necesario cerrar el lazo alrededor de esa planta y comprobar estabilidad y desempeño con esa configuración.

La coincidencia entre implementaciones debe evaluarse utilizando las mismas entradas, parámetros y condiciones iniciales. Los archivos PDF enlazados permiten consultar las evidencias computacionales; no se asignan métricas de desempeño no verificadas ni se presentan las simulaciones como mediciones clínicas.

[Volver al contenido](#contenido)

---

<a id="limitaciones"></a>
## 14. Limitaciones del modelo

- **Linealidad:** el circuito es lineal e invariante en el tiempo, mientras que la regulación hormonal incluye relaciones no lineales y procesos de saturación.
- **Retroalimentación fisiológica:** la planta original se encuentra en lazo abierto y no reproduce los mecanismos de retroalimentación propios del eje HHO.
- **Inductancia:** su interpretación corresponde a una abstracción didáctica y su magnitud produce una dinámica eléctrica demasiado rápida para ser significativa en la escala temporal principal.
- **Parámetros heurísticos:** no proceden de mediciones clínicas ni de una identificación experimental del sistema fisiológico.
- **Tratamiento:** el PI constituye una estrategia computacional de control, no una prescripción farmacológica ni una demostración de eficacia terapéutica.
- **Validación:** la diferencia entre las curvas de simulación permite estudiar la analogía cualitativa, pero no demuestra que el circuito reproduzca de manera cuantitativa la evolución del SOP.

[Volver al contenido](#contenido)

---

<a id="flujo"></a>
## 15. Flujo de trabajo

```mermaid
flowchart TD
    A[Sistema endocrino y SOP] --> B[Analogia electrica RLC]
    B --> C[Parametros de control y caso]
    C --> D[Leyes de Kirchhoff]
    D --> E[Ecuaciones integro-diferenciales]
    D --> F[Funcion de transferencia]
    F --> G[Polos, estabilidad y error]
    C --> H[Seleccion de entrada]
    E --> I[Simulink: ecuaciones]
    F --> J[Simulink: funcion de transferencia]
    B --> K[Simscape Electrical]
    H --> I
    H --> J
    H --> K
    F --> L[Control PI]
    L --> M[Retroalimentacion negativa]
    F --> N[Python]
    M --> N
    I --> O[Comparacion de respuestas]
    J --> O
    K --> O
    N --> O
    G --> O
    O --> P[Interpretacion fisiologica y limitaciones]
    P --> Q[Documentacion en GitHub]
```

[Volver al contenido](#contenido)

---

<a id="estructura"></a>
## 16. Estructura del repositorio

La organización siguiente corresponde a los archivos publicados en la rama `main` del proyecto.

| Archivo | Descripción |
|---|---|
| [`README.md`](README.md) | Documentación y guía de reproducción del proyecto. |
| [`Analisis matematico.pdf`](Analisis%20matematico.pdf) | Desarrollo y análisis matemático. |
| [`Biorender.png`](Biorender.png) | Representación fisiológica. |
| [`BitacoraProyecto.pdf`](BitacoraProyecto.pdf) | Bitácora y análisis de la analogía fisiológica. |
| [`Proyecto.matlab.pdf`](Proyecto.matlab.pdf) | Resultado gráfico de MATLAB. |
| [`Proyectofinal.mlx`](Proyectofinal.mlx) | Cuaderno computacional de MATLAB. |
| [`Proyectofinal.pdf`](Proyectofinal.pdf) | Documento PDF del proyecto. |
| [`Proyectofinal.py`](Proyectofinal.py) | Código de reproducción en Python. |
| [`Proyectofinal.slx`](Proyectofinal.slx) | Modelo de Simulink. |
| [`Proyectofinal_python.pdf`](Proyectofinal_python.pdf) | Resultado gráfico de Python. |
| [`LICENSE`](LICENSE) | Licencia BSD de dos cláusulas. |

[Volver al contenido](#contenido)

---

<a id="requisitos"></a>
## 17. Requisitos y reproducibilidad

### Software

- MATLAB y Simulink.
- Simscape Electrical para los modelos basados en componentes eléctricos.
- Control System Toolbox para el análisis de funciones de transferencia y polos.
- Python con NumPy, Matplotlib y python-control.
- Git o acceso al repositorio mediante GitHub.

### Secuencia de reproducción

1. Descargar el repositorio mediante **Code → Download ZIP** o clonarlo utilizando Git:

   ```bash
   git clone https://github.com/l23212219-bot/Proyecto-final.git
   cd Proyecto-final
   ```

2. Consultar la bitácora, el diagrama y los valores de los componentes.
3. Abrir `Proyectofinal.slx` y revisar las conexiones y parámetros de las plantas.
4. Abrir `Proyectofinal.mlx` y ejecutar las secciones de simulación correspondientes.
5. Instalar las dependencias de Python y ejecutar `Proyectofinal.py`.
6. Comparar las respuestas de control y caso, así como la referencia utilizada en el lazo cerrado.
7. Consultar las figuras y el análisis matemático publicados; interpretar los resultados dentro del alcance cualitativo del modelo.

[Volver al contenido](#contenido)

---

<a id="conclusiones"></a>
## 18. Conclusiones

El circuito equivalente permite analizar de forma cualitativa una cascada de señalización hormonal y contrastar dos condiciones mediante la modificación de parámetros eléctricos, conservando la topología del sistema. El aumento de resistencias y capacitancias en el caso produce una respuesta más lenta y atenuada ante un pulso finito, en concordancia con la interpretación fenomenológica de una menor eficiencia en el transporte y una mayor capacidad de almacenamiento.

El análisis matemático muestra que las dos plantas tienen polos reales negativos y que la diferencia principal se encuentra en las escalas de tiempo de sus respuestas. Ambas poseen la misma ganancia estática, lo que permite distinguir el comportamiento transitorio de las propiedades en régimen permanente. La incorporación de un controlador PI permite explorar una estrategia de seguimiento de la respuesta sana dentro de una configuración computacional de retroalimentación negativa.

El proyecto integra fisiología, electrónica, matemáticas e ingeniería de control mediante herramientas de simulación complementarias. Su principal contribución es didáctica: permite relacionar cambios de parámetros con modificaciones de la dinámica de un sistema fisiológico simplificado. Para una interpretación clínica cuantitativa serían necesarios datos experimentales, parámetros identificados y mecanismos fisiológicos de regulación más completos.

[Volver al contenido](#contenido)

---

<a id="referencias"></a>
## 19. Referencias

1. Khoo, M. C. K. (2018). *Physiological control systems: Analysis, simulation, and estimation* (2.ª ed.). IEEE Press/Wiley.
2. Guyton, A. C., & Hall, J. E. (2021). *Textbook of medical physiology* (14.ª ed.). Elsevier.
3. Diamanti-Kandarakis, E., & Dunaif, A. (2012). Insulin resistance and the polycystic ovary syndrome revisited: An update on mechanisms and implications. *Endocrine Reviews, 33*(6), 981–1030. https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5393155/
4. Cobelli, C., & Carson, E. (2008). *Introduction to modeling in physiology and medicine*. Academic Press.
5. Valle Trujillo, P. A. (2026). *Materiales de la asignatura Modelado de Sistemas Fisiológicos*. Tecnológico Nacional de México / Instituto Tecnológico de Tijuana. https://github.com/DrPaulValle/MSF-IBF1020

[Volver al contenido](#contenido)

---

## Uso académico y licencia

Este repositorio constituye la evidencia del proyecto final de **Modelado de Sistemas Fisiológicos**. El modelo y sus simulaciones se desarrollaron con fines educativos y no deben emplearse para diagnóstico, pronóstico ni toma de decisiones clínicas. El código se distribuye bajo los términos indicados en el archivo [LICENSE](LICENSE).
