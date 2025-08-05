# UNIDAD 6

## LA ACTITUD DEL DECISOR ANTE EL RIESGO

### Introducción

El comportamiento y los valores del decisor dependerán de la información recibida en una situación de incertidumbre y del conocimiento de las consecuencias unidas a cada alternativa. Como complemento, el decisor dispone de una función de utilidad como orientación en la preferencia de ordenación o jerarquización de todas las consecuencias, y su comportamiento revelará su actitud ante el problema de decisión, la cual puede ser adversa al riesgo, propensa al riesgo o neutral ante el riesgo. De acuerdo con ello, se dice que si el decisor adopta una actitud adversa al riesgo es porque prefiere obtener el beneficio esperado con certeza. Por el contrario, si el decisor posee una actitud propensa al riesgo, preferirá arriesgarse a las probabilidades de obtener o no algún beneficio, y con una actitud neutra resulta indiferente el beneficio esperado u obtenido con certeza. Con base en lo anterior y con el estudio de esta unidad, la cual forma parte de los contenidos desarrollados en el trabajo práctico de la asignatura, el estudiante podrá determinar la estrategia a seguir para solucionar un problema de decisión de forma óptima haciendo uso de la función de utilidad.

-----

### OBJETIVO UNIDAD 6

Determinar la estrategia óptima a seguir en un problema de decisiones utilizando la Función de Utilidad del decisor.

-----

**Sinopsis del contenido:** Teoría de la Utilidad, Función de Utilidad, Determinación de la actitud del decisor ante el riesgo, Utilización de la Función de Utilidad en el proceso de Decisión.

-----

### Instrucciones y recomendaciones para el estudio del contenido de la Unidad 6

1. Estudie en el Texto UNA "Teoría de Decisiones" la Unidad 7 "La actitud del decisor ante el riesgo", con el propósito de conocer el contenido relacionado a la unidad.
2. Identifique los conceptos más importantes utilizados en el contenido de la unidad para facilitar su aplicación en la resolución de los ejercicios propuestos.
3. Realice el ejercicio de autoevaluación que se encuentra al final de la unidad para verificar los conocimientos adquiridos con el estudio de los contenidos definidos y realice la retroalimentación correspondiente.
4. Estudie en el texto de "Selección de Lecturas UNA", la lectura 6.1 "Evaluación subjetiva de las consecuencias monetarias (Teoría de utilidad)", para identificar conceptos que sirvan como complemento a los identificados en 6.2.

-----

### PARA RECORDAR

**Función de Utilidad:** Para definir la utilidad se consideran las necesidades de las personas cuando se consumen bienes y servicios y el nivel de satisfacción relacionado a las mismas. En este sentido, la teoría considera este nivel como utilidad y representa su función como se muestra a continuación:

$$U = f(X_1, X_2, X_3, X_n)$$

Donde $U$ es el nivel de la utilidad y $X$ son los bienes y/o servicios que consume una determinada persona. De acuerdo con ello, se dice que la utilidad es un concepto ordinal, es decir, si $U(x)=6$ y $U(y)=2$, entonces $x$ es estrictamente preferida a $y$, pero $x$ no es tres veces preferida sobre $y$.

Si una función de utilidad se incorpora al momento de analizar un problema de decisión, esta se debe construir ajustada a las preferencias y valores del decisor. En este caso, la clave para considerar que la función de utilidad se ajusta al decisor es determinar si este se muestra o no indiferente ante dos cursos de acción alternativos si los dos tienen la misma utilidad esperada.

Se dice entonces que para construir una función de utilidad se debe:

1. Hacer al decisor una oferta hipotética de obtener una gran suma de dinero con probabilidad $p$ o nada.
2. Para cada una de las pequeñas cantidades se le pide al decisor que elija un valor de $p$ que lo vuelva indiferente ante la oferta y la obtención definitiva de esa cantidad de dinero.

Cuando se usa la función de utilidad, para medir el valor relativo de los distintos valores monetarios posibles, la regla de Bayes sustituye los pagos monetarios por las utilidades correspondientes. Por lo tanto, la acción o serie de acciones óptimas son las que maximizan la utilidad esperada.

**Ejemplo:** Actualmente una empresa no atraviesa por una situación financiera sólida y está operando con poco capital, por lo que una pérdida de 100.000,00 BsF, sería bastante seria. Sin embargo, el peor escenario sería conseguir 30.000,0 BsF y después todavía perder 100.000 BsF. Por otro lado, si se genera una ganancia de 700.000 BsF, daría a la empresa una base financiera sólida.

Para aplicar la función de utilidad a este problema de decisiones, es necesario conocer todos los gastos posibles de la empresa, los cuales se muestran a continuación, representados en forma tabular:

| Pago monetario | Utilidad |
| :------------: | :------: |
| -130           | -150     |
| -100           | -105     |
| 60             | 60       |
| 90             | 90       |
| 670            | 580      |
| 700            | 600      |

Igualmente se presenta el siguiente árbol de decisión:

```mermaid
---
config:
  theme: neutral
---

flowchart LR
%% nodos de decisión
dec1@{shape: rect, label: "123 a", }
dec2@{shape: rect, label: "60 c"}
dec3@{shape: rect, label: "270 d"}
dec4@{shape: rect, label: "100 e"}
%% nodos de incertidumbre
in1@{shape: circ, label: "123 b"}
in2@{shape: circ, label: "15,7 f"}
in3@{shape: circ, label: "270 g"}
in4@{shape: circ, label: "100 h"}
%% nodos terminales
t1@{shape:text, label: "670"}
t2@{shape:text, label: "-130"}
t3@{shape:text, label: "60"}
t4@{shape:text, label: "670"}
t5@{shape:text, label: "-130"}
t6@{shape:text, label: "60"}
t7@{shape:text, label: "700"}
t8@{shape:text, label: "-100"}
t9@{shape:text, label: "90"}
%% árbol de decisión 
subgraph "Árbol de Decisión"
direction LR
  dec1 ---|"Incrementar <br> Producción"| in1;
  in1 ---|Desfavorable <br> 0,7| dec2;
  dec2 ---|comprar| in2;
  in2 ---|Pérdida| t1;
  in2 ---|1/7| t2;
  dec2 ---|Vender <br> Ganancia <br> 6/7| t3;
  in1 ---|Favorable <br> 0,3| dec3;
  dec3 ---|Comprar| in3;
  in3 ---|Pérdida <br> 1/2| t4;
  in3 ---|Vender <br> Ganancia <br> 1/2| t5;
  dec3 ---|Vender <br> Ganancia <br> 1/2| t6;
  dec1 ---|Normal| dec4;
  dec4 ---|Comprar| in4;
  in4 ---|Pérdida <br> 1/4| t7;
  in4 ---|Vender <br> Ganancia <br> 3/4| t8;
  dec4 ---|Vender <br> Ganancia <br> 1/2| t9;
end
```

Los valores de utilidad presentados se obtuvieron de la siguiente manera:

El punto de inicio adecuado para construir la función de utilidad es considerar el peor y el mejor de los escenarios.

Suponga que solo se tienen dos alternativas:

* **Alternativa 1:** No hacer nada, lo que generaría una utilidad = 0 y pago = 0.
* **Alternativa 2:** Probabilidad $p$ pago 700; Probabilidad $1-p$ pago -130.

Se plantea entonces la interrogante: ¿Qué valor de $p$ haría que el decisor fuera indiferente ante las dos alternativas?

De acuerdo con lo anterior, suponga que la elección del decisor es $p = 1/5$. Entonces se tiene, aplicando la formula de utilidad, lo siguiente:

$$\frac{4}{5} U(-130) + \frac{1}{5} U(700) = 0$$

Uno de los valores de $U(-130)$ y $U(700)$ puede establecerse arbitrariamente, con la salvedad de que el primero sea negativo y el segundo positivo.

Suponga que se selecciona $U(-130) = -150$ y $U(700) = 600$. Sustituyendo, se tiene:

$$\frac{4}{5} (-150) + \frac{1}{5} (600) = 0$$

Igualmente, para identificar $U(-100)$, se selecciona un valor de $p$ que le permita al decisor ser indiferente entre un pago de -130 con probabilidad $p$ o la de definitivamente incurrir en un pago de -100.

Si $p = 0.7$, entonces $U(-100) = p U(-130) = 0.7(-150) = -105$.

Para obtener $U(90)$, se selecciona un valor de $p$ que le permita al decisor ser indiferente entre un pago de 700 con probabilidad $p$ o la obtención de un pago definitivo de 90.

Si $p = 0.15$, entonces $U(90) = p U(700) = 0.15(600) = 90$.

Los valores obtenidos se pueden representar de forma gráfica como sigue:

![Gráfico de función de utilidad. El gráfico muestra una línea diagonal ascendente desde la esquina inferior izquierda hasta la esquina superior derecha, representando la relación entre el pago monetario en el eje horizontal y la utilidad total en el eje vertical. Los ejes están etiquetados con valores numéricos: el eje horizontal tiene marcas de -200, -100, 100, 200, 300, 400, 500, 600 y 700; el eje vertical tiene marcas de -200, -100, 100, 200, 300, 400, 500, 600 y 700. El fondo es blanco y el gráfico transmite una sensación neutral y analítica, enfocada en la representación matemática de la utilidad.](assets/FU26P50A.svg)
En la figura el eje vertical es la utilidad total y el eje horizontal las cantidades que representan el pago monetario. A partir de ello, se analiza cómo evoluciona la utilidad a medida que aumenta este pago monetario. Observe que el resultado de la función de utilidad de un número es en esencia igual a ese número para valores pequeños, sean estos positivos o negativos, y después se separa gradualmente para valores grandes.

Se dice que el uso de la teoría de la utilidad refleja la actitud del decisor respecto al riesgo. De acuerdo con ello, dada la función de utilidad de la empresa, se considera en el proceso de toma de decisiones las utilidades y los pagos monetarios.

**Determinación de la actitud del decisor ante el riesgo:** En muchas ocasiones los decisores no están dispuestos a correr riesgos aunque la ganancia esperada sea mucho mayor. De acuerdo con ello, se pueden transformar los valores monetarios a una escala apropiada que refleje las preferencias del decisor, llamada función de utilidad.

Si se consideran las situaciones de riesgo o incertidumbre en las que se haga uso de las loterías, el decisor puede tener una actitud de aversión, de riesgo o puede ser indiferente a los resultados a obtener. En un primer acercamiento a las causas de este comportamiento se resalta la forma en como las personas perciben el beneficio reportado por una lotería, el cual depende de múltiples factores diferentes o no para cada individuo. Con base en ello, se pueden especificar los posibles factores relacionados al comportamiento de los decisores:

1. **La riqueza personal del decisor:** indudablemente, no proporciona la misma utilidad un determinado valor a un individuo rico que a uno pobre. Por el mismo motivo, el límite de los riesgos que se está dispuesto a asumir es mayor para las personas que poseen mayor fortuna.
2. **La actitud personal ante la sensación de riesgo:** el riesgo en este juego lo introduce la posibilidad de no ganar y por tanto de perder la cantidad que se había pagado inicialmente por jugar.
3. **Las características de entorno que rodean la decisión:** en distintas situaciones las personas no se comportan de la misma manera ante la misma decisión.
4. **La capacidad de reflexión y evaluación racional del individuo** y, por tanto, aprendizaje y entrenamiento previo.
5. **El estado de ánimo.**
6. **La prisa con la que se deba tomar la decisión.**

**Ejemplo:** Suponga que se le ofrece a una persona dos alternativas: la primera incluye el 50% de posibilidades de ganar 10.000 BsF, y el 50% de posibilidades de no ganar nada; la segunda alternativa le ofrece ganar 4.000 BsF fijos.

De acuerdo a las alternativas presentadas se realiza el cálculo de los resultados esperados por lo que se tiene:
  
  $\begin{aligned}
    E[p(A_1,q)] &= 0.5 \times 10.000 \text{ BsF} + 0.5 \times 0 = 5.000 \text{ BsF}\\
    E[p(A_2,q)] &= 1 \times 4.000 \text{ BsF} = 4.000 \text{ BsF}
    \end{aligned}$

Aunque la alternativa 1 tiene un pago esperado mayor, muchas personas preferirán los 4.000 BsF fijos.

**Utilización de la función de utilidad en el proceso de decisión:** El concepto de utilidad se utiliza con el objeto de medir el provecho que tiene el dinero para el decisor en lo individual. Igualmente con este concepto se puede explicar por qué, por ejemplo, algunas personas compran billetes de lotería por un costo mucho menor al valor del premio, para estas personas, el costo del billete es menos que el premio, independientemente del monto del mismo. Por lo tanto, para tomar una decisión acertada considerando la actitud que tiene el decisor con respecto al riesgo, se debe convertir la matriz de beneficios monetarios en una matriz de utilidad. La principal pregunta sería: ¿Cómo se mide la función de la utilidad con cada decisor?

Una función es algo que hace algo, en este caso, una función de utilidad transforma o convierte los valores monetarios hacia los resultados, con dos valores finales de utilidad 0 y 100. En otras palabras, la función de utilidad determina el grado de sensibilidad de las preferencias del decisor.

-----

### AMPLIACIÓN DE CONOCIMIENTOS

Para complementar la información utilizada hasta el momento y ampliar sus conocimientos, solicite en la Sala de Recursos Múltiples/Biblioteca de su Centro Local el libro "Investigación de Operaciones: El arte de la toma de decisiones". Año de publicación: 1996, 1ª Edición. Autores: K. Mathur y D. Solow. Editorial: Prentice Hall. En este libro consulte el Capítulo 11 "Análisis de Decisiones", específicamente el punto 11.7 y 11.3 relacionado a la "Toma de decisiones usando teoría de utilidades" (pág. 611).

### CONSULTA EN LA WEB

* **Herramientas para el Análisis de Decisión - Análisis de Decisiones Riesgosas** 
  
  [http://home.ubalt.edu/ntsbarsh/opre640s/SpanishP.htm](https://web.archive.org/web/20250614101738/http://home.ubalt.edu/ntsbarsh/opre640S/SpanishP.htm)

* **Aspectos conceptuales básicos de ingeniería económica** 
  
  [http://www.universia.edu.ve/download.php%filename%3Daspectos_conceptuales_bscos_de_ingenieria_econmica.doc](http://wdp.universia.edu.ve/download.php%3Ffilename%3Daspectos_conceptuales_bsicos_de_ingeniera_econmica.doc)

* **Teoría de decisiones** 
  
  [http://fce.unse.edu.ar/eoperativa/apuntesteoricos/teoriaDecisiones.pdf](http://fce.unse.edu.ar/eoperativa/apuntesteoricos/teoriaDecisiones.pdf)

-----

### EJEMPLO

Para resolver este ejemplo se tomará como base la información proporcionada en el ejemplo de la Unidad 1 y 5.

De acuerdo con el rendimiento obtenido el decisor debe decidir entre dos alternativas:
$A_1$ = Comprar la parcela en A
$A_2$ = Comprar la parcela en B

Y partiendo de la demanda que se proyecta para los próximos años y las probabilidades asociadas, los resultados que se consideran son los siguientes:

$R_1$ = Se construye en el lugar A y la demanda es alta

$R_2$ = Se construye en el lugar A y la demanda es media

$R_3$ = Se construye en el lugar A y la demanda es baja

$R_4$ = Se construye en el lugar B y la demanda es alta

$R_5$ = Se construye en el lugar B y la demanda es media

$R_6$ = Se construye en el lugar B y la demanda es baja

Considerando esta información, se aplicó el Criterio del Valor Presente para determinar la mejor estrategia a seguir, de lo cual se obtuvo como resultado $E[A_2] > E[A_1]$ que representa la selección de la alternativa $A_2$ , es decir, comprar la parcela para construir el hotel en B.

Adicionalmente, se requiere construir la función de Utilidad correspondiente a la actitud del decisor frente al riesgo, para ello suponga que usted ha sido interrogado y sus respuestas han sido que es indiferente entre:

  a. Recibir 100 mil BsF con certeza o participar en una lotería equiprobable de ganar 60 mil BsF y perder 450 mil BsF.

  b. Recibir 60 mil BsF con certeza o participar en una lotería equiprobable de ganar 100 mil BsF y ganar 30 mil BsF.

  c. Recibir 80 mil BsF con certeza o participar en una lotería equiprobable de ganar 100 mil BsF y ganar 60 mil BsF.

Suponga además que usted ha establecido, expresando las ganancias en BsF x $10^3$, que $U(-450) = -1$ y $U(60) = 2$.

Se pide construir la función de Utilidad, y para cada uno de los resultados posibles, encuentre el valor de utilidad correspondiente, grafique la función y proyecte los resultados en la curva. Con base en los resultados obtenidos, encuentre la alternativa óptima según la curva de la función de utilidad.

A partir de la información proporcionada se representan los premios u opciones de ganar en la lotería haciendo uso de un árbol de decisión, para lo cual se tiene:

```mermaid
---
  config:
    theme: neutral
---
flowchart TB
  A@{shape: text, label: "100"}
  B@{shape: text, label: "60"}
  C@{shape: text, label: "-450"}
  D@{shape: text, label: "60"}
  E@{shape: text, label: "100"}
  F@{shape: text, label: "30"}
  G@{shape: text, label: "80"}
  H@{shape: text, label: "100"}
  I@{shape: text, label: "60"}
  subgraph " "
  A ---|1/2| B & C;
  end
  subgraph "  "
  D ---|1/2| E & F;
  end
  subgraph "  "
  G ---|1/2| H & I;
  end
```

Realizando el cálculo de la función de utilidad para cada una de las opciones anteriores, se tiene:

* **Opción A:**
  
    $$\begin{aligned}
    U(100) &= \frac{1}{2}U(-450) + \frac{1}{2}U(60)\\
    U(100) &= \frac{1}{2}(-1) + \frac{1}{2}(2)\\ 
    &= -0,5 + 1 = 0,5  
    \end{aligned}
    $$

* **Opción B:**
    
    $$
    \begin{aligned}
    U(60) &= \frac{1}{2}U(100) + \frac{1}{2}U(30)\\
    U(60) &= \frac{1}{2}(0,5)+\frac{1}{2}U(30)\\
    1 &= 0,25 + \frac{1}{2}U(30)\\
    0,75 &= \frac{1}{2}U(30) \implies U(30)=1,50\\
    \end{aligned}
    $$

* **Opción C:**
  
    $$
    \begin{aligned}
    U(80) &= \frac{1}{2}U(60) + \frac{1}{2}U(100)\\
    U(80) &= \frac{1}{2}(2) + \frac{1}{2}(0,5) \\
    U(80) &= 1 + 0,25 = 1,25  
    \end{aligned}
    $$

<!-- end list -->

1. **En forma tabulada:**

    |  x   | U(x) |
    | :--: | :--: |
    | -450 |  -1  |
    |  30  | 1,50 |
    |  80  | 1,25 |
    | 100  | 0,5  |
    |  60  |  2   |

2. **En forma gráfica:**

![Gráfico que muestra la relación entre el pago monetario en el eje horizontal y la utilidad total en el eje vertical. El gráfico presenta una línea negra que asciende en diagonal desde la esquina inferior izquierda hacia la superior derecha, ilustrando cómo varía la utilidad a medida que aumenta el pago. El eje horizontal está etiquetado con valores desde menos 600 hasta 200 en incrementos de 100, y el eje vertical está marcado desde menos 1.5 hasta 2.5 en incrementos de 0.5. El fondo es blanco y el tono general es analítico y neutral, centrado en la representación matemática de la utilidad. No hay texto adicional dentro de la imagen.](assets/F4U6P54A.svg)

De la función graficada se puede hallar la utilidad para el valor presente de cada resultado posible, utilizando la fórmula general de la recta unida por dos puntos representada por:

$$y - y_1 = \frac{y_2 - y_1}{x_2 - x_1}(x - x_1)$$

Entonces, se tiene:

* **Recta desde -450 hasta 30:**
    Donde $(x_1, y_1) = (-450, -1)$ y $(x_2, y_2) = (30, \frac{3}{2})$, entonces sustituyendo se tiene:

    $$y - (-1) = \frac{\frac{3}{2} - (-1)}{30 - (-450)}(x - (-450))$$

    $$y+1=\dfrac{\frac{5}{2}}{480}(x+450) \to y=\frac{1}{192} x+ \frac{43}{32}$$

* **Recta desde 30 hasta 60:**
    Donde $(x_1, y_1) = (30, \frac{3}{2})$ y $(x_2, y_2) = (60, 2)$, entonces:

    $$y-\frac{3}{2}=\dfrac{2-\frac{3}{2}}{60-30} \to y=\frac{1}{60}x+1 $$

* **Recta desde 60 hasta 80:**
    Donde $(x_1, y_1) = (60, 2)$ y $(x_2, y_2) = (80, \frac{5}{4})$, entonces:
    
    $$y - 2 = \frac{\frac{5}{4} - 2}{80 - 60}(x - 60) \to y = -\frac{3}{80}x + \frac{17}{4}$$

* **Recta desde 80 hasta 100:**
    Donde $(x_1, y_1) = (80, \frac{5}{4})$ y $(x_2, y_2) = (100, \frac{1}{2})$, entonces:
    $$y - 1.25 = \frac{\frac{1}{2}- \frac{5}{4}}{100 - 80}(x - 80) \to y = -\frac{3}{80}x + \frac{17}{4}$$

En consecuencia la función utilidad viene dada de la siguiente manera:

$$U(x) =
\begin{cases}
\frac{1}{192}x + \frac{43}{32} & \text{si } -450 \le x < 30 \\
\frac{1}{60}x + 1 & \text{si } 30 \le x < 60 \\
-\frac{3}{80}x + \frac{17}{4} & \text{si } 60 \le x < 100  \\
\frac{1}{2} & \text{si }  100 \le x
\end{cases}$$

Para determinar la estrategia óptima, según la función de utilidad, se calcula el Valor Esperado de la utilidad por alternativa, para lo cual se deben hallar los $U(R_I)$ del Valor Presente de cada resultado posible, obtenido anteriormente:

| RESULTADO | VALOR PRESENTE (X) | CÁLCULO U (X) | U (X) |
| :-------- | :----------------- | :------------ | :---- |
| $R_1$       | 297,72             | y = 0.50      | 0.50  |
| $R_2$       | -42,51             | y = 1.12      | 1.12  |
| $R_3$       | -382,75            | y = -0.64     | -0.64 |
| $R_4$       | 401,71             | y = 0.50      | 0.50  |
| $R_5$       | 61,47              | y = 1.94      | 1.94  |
| $R_6$       | -278,76            | y = -0.10     | -0.10 |

Entonces:

$\begin{aligned}E[U(A)] &= 0.30 \cdot (0.50) + 0.50 \cdot (1.12) + 0.20 \cdot (-0.64)\\
E[U(A)] &= 0.15 + 0.56 - 0.13 = 0.58\end{aligned}$

$\begin{aligned}
E[U(B)] &= 0.30 \cdot (0.50) + 0.5 \cdot (1.94) + 0.2 \cdot (-0.10)\\
E[U(B)] &= 0.15 + 0.97 - 0.
\end{aligned}$

Tomando en cuenta la actitud del decisor ante el riesgo, se tiene que $E[U(B)] \gt E[U(A)]$, por lo cual se debe seleccionar la alternativa B, o sea, comprar la parcela para construir el hotel en B.

-----

### EJERCICIO DE AUTOEVALUACIÓN

El planteamiento del presente ejercicio de autoevaluación es continuación del enunciado propuesto como ejercicio de autoevaluación en la **Unidad 5**, es por ello que para el desarrollo del mismo se considerarán los resultados obtenidos anteriormente. Se sugiere la resolución del problema en dicha unidad.

Adicionalmente a la información obtenida anteriormente, se requiere construir la **función de Utilidad** correspondiente a la actitud del decisor frente al riesgo, para ello suponga que usted ha sido interrogado y sus respuestas han sido:

  a. Recibir 700 mil BsF con certeza o participar en una lotería equiprobable de ganar 1.000 mil BsF y perder 1.200 mil BsF.

  b. Recibir 800 mil BsF con certeza o participar en una lotería equiprobable de ganar 1.000 mil BsF y ganar 700 mil BsF.

  c. Recibir 700 mil BsF con certeza o participar en una lotería equiprobable de ganar 800 mil BsF y perder 800 mil BsF.

Suponga además que usted ha establecido, expresando las ganancias en BsF x $10^3$, que $U(-1.200) = -1$ y $U(700) = 2$.

-----

### EJERCICIOS PROPUESTOS

1.  Con el objeto de contar con definiciones claras para el estudio de la unidad y partiendo de las lecturas realizadas, con la ayuda del diccionario, la bibliografía recomendada y/o realizando búsquedas en Internet, defina con sus propias palabras los conceptos más relevantes estudiados en esta unidad, como son **teoría de la utilidad** y **función de utilidad**.
2.  Especifique, haciendo uso de un mapa conceptual, las características que puede presentar el decisor para la determinación de su actitud ante el riesgo, con el objeto de facilitar la identificación de dicha actitud en un problema de decisión.
3.  Realice un gráfico en el cual se representen los pasos que se deben seguir para la utilización de la **función de utilidad** en el proceso de decisión considerando sus elementos y características, todo ello para complementar los conceptos manejados y definidos en la actividad 1 y 2.
4.  Intercambie los conceptos y ejemplos obtenidos en los puntos anteriores con su grupo de estudio, con el propósito de aclarar cualquier duda que pueda existir a partir de la retroalimentación.
5.  Considerando las especificaciones del trabajo práctico a resolver, identifique los elementos solicitados, tomando como base el ejemplo y el ejercicio de autoevaluación aquí presentados.

Tome nota de las dudas que no haya podido resolver hasta el momento y consulte al asesor de su Centro Local.

-----

### RESPUESTA DEL EJERCICIO DE AUTOEVALUACIÓN

A partir de la información proporcionada se representan los premios u opciones de ganar en la lotería haciendo uso de un árbol de decisión, para lo cual se tiene:

```mermaid
---
config:
  theme: neutral
---
flowchart TB
%% nodos
A@{shape: text, label: "700"}
B@{shape: text, label: "1.000"}
C@{shape: text, label: "-1.200"}
D@{shape: text, label: "800"}
E@{shape: text, label: "1.000"}
F@{shape: text, label: "700"}
G@{shape: text, label: "700"}
H@{shape: text, label: "800"}
I@{shape: text, label: "-800"}
%% árbol de decisión
subgraph "Opción C"
G --1/2--> H & I
end

subgraph "Opción B"
D --1/2--> E & F
end
subgraph "Opción A"
A --1/2--> B & C
end
```

Realizando el cálculo de la función de utilidad para cada una de las opciones anteriores, se tiene:

**Opción A**

$\begin{aligned}
U(700) &= \frac{U(-1.200) + U(1.000)}{2}\\
2 &= \frac{-1 + U(1.000)}{2}\\
4 &= -1 + U(1.000)\\
U(1.000) &= 5
\end{aligned}$



**Opción B**

$\begin{aligned}
  U(800) &= \frac{U(700) + U(1.000)}{2}\\
  U(800) &=  \frac{2 + 5}{2}\\
  U(800) &= 3,5
  \end{aligned}$

**Opción C**

$\begin{aligned}
  U(700) &= \frac{U(-800) + U(800)}{2}\\
  2 &= \frac{U(-800) + 3,5}{2}\\
  4 &= U(-800) + 3,5\\
  U(-800) &= 0,5
\end{aligned}$

Estos resultados pueden ser tabulados como sigue:

| x      | U(x) |
| :----- | :--- |
| -1.200 | -1   |
| -800   | 0,5  |
| 700    | 2    |
| 800    | 3,5  |
| 1.000  | 5    |

Estos datos se representan de forma gráfica como se muestra a continuación:

![alt text](assets/F2U6P58A.svg)

De la función graficada se puede hallar la utilidad para el VP de cada resultado utilizando la fórmula general de la recta unida por dos puntos representada por:

$$y - y_1 = \frac{y_2 - y_1}{x_2 - x_1}(x - x_1)$$

Entonces, se tiene:

**Recta desde -1.200 hasta -800**
Donde $(x_1, y_1) = (-1.200, -1)$ y $(x_2, y_2) = (-800, ½)$, entonces sustituyendo se tiene:

$$y - (-1) = \frac{½ - (-1)}{-800 - (-1.200)}(x - (-1.200))$$

$$y + 1 = \frac{\frac{3}{2}}{400}(x + 1.200)$$

$$y + 1 = \frac{3}{800}(x + 1.200)$$

$$y = \frac{3}{800}x + \frac{7}{2}$$

**Recta desde -800 hasta 700**
Donde $(x_1, y_1) = (-800, \frac{1}{2})$ y $(x_2, y_2) = (700, 2)$, entonces:

$$y - \frac{1}{2} = \frac{2- \frac{2}{2}}{700 -(-800)}(x - (-800))$$

$$y = \frac{\frac{3}{2}}{1.500}(x + 800)+\frac{1}{2}$$

$$y = \frac{1}{1.000}x + \frac{39}{30}$$

**Recta desde 700 hasta 800**
Donde $(x_1, y_1) = (700, 2)$ y $(x_2, y_2) = (800, \frac{7}{2})$, entonces:

$$y - 2 = \frac{\frac{7}{2} - 2}{800 - 700}(x - 700)+2$$

$$y = \frac{\frac{3}{2}}{100}(x - 700)+2$$

$$y = \frac{3}{200}x - \frac{17}{2}$$

**Recta desde 800 hasta 1.000**
Donde $(x_1, y_1) = (800, \frac{7}{2})$ y $(x_2, y_2) = (1.000, 5)$, entonces:

$$y - \frac{7}{2} = \frac{5 - \frac{7}{2}}{1.000 - 800}(x - 800)$$

$$y = \frac{\frac{3}{2}}{200}(x - 800) + \frac{7}{2}$$

$$y = \frac{3}{400}x - \frac{5}{2}$$

En consecuencia, la función utilidad viene dada de la siguiente manera:

$$U(X)=
\begin{cases}
\frac{3}{800}x + \frac{7}{2} & \text{Si } -1.200 \leq x < -800 \\
\frac{1}{1.000}x + \frac{39}{30} & \text{Si } -800 \leq x < 700 \\
\frac{3}{200}x - \frac{17}{2} & \text{Si } 700 \leq x < 800 \\
\frac{3}{400}x - \frac{5}{2} & \text{Si } 800 \leq x \leq 1.000\\
2 & \text{Si }   1.000 \leq x
\end{cases}$$
