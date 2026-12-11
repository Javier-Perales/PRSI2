---
title: Sprint 1.5 Modelo Sesgado
sda: "Misión 1: El nuevo paradigma computacional"
tags:
criterios_evaluacion:
entregable:
---
# 1. La teoría del sesgo

Hemos hablado de la importancia de los datos en la IA, ya que un modelo de IA aprende a partir de los datos de entrenamiento que se le proporcionan. Hablamos de los problemas de sobreajuste (overfitting) y de subajuste (underfitting). Recordemos:

- **Sobreajuste (overfitting)**: ocurre cuando un modelo aprende demasiado bien los datos de entrenamiento, incluyendo el ruido y las anomalías, lo que resulta en un rendimiento deficiente en datos nuevos.
- **Subajuste (underfitting)**: sucede cuando un modelo no captura adecuadamente los patrones en los datos de entrenamiento, lo que lleva a un rendimiento deficiente tanto en los datos de entrenamiento como en los nuevos.

Sin embargo, hay otro gran problema, la discriminación silenciosa que está incrustada en las montañas de datos con los que se entrenan la IA. Pongamos como ejemplo que los grandes modelos de IA generativa como ChatGPT, Gemini.., que han sido entrenados a partir de grandes vólumenes de datos procedentes de Internet. Estos modelos aprenden patrones lingüísticos y conceptuales cómo se combinan las palabras, qué significan las frases, y cómo se expresan las ideas.

Sin embargo, **no distinguen entre los correcto y lo incorrecto**. Si los datos de entrenamiento contienen **estereotipos, prejuicios o desigualdades sociales**, el modelo puede heredar y reproducir esos sesgos en sus respuestas.

Por ejemplo, si los textos de entrenamiento contiene como estereotipo de género, los hombres son programadores y las mujeres son enfermeras, el modelo puede generar respuestas que refuercen estos estereotipos, como asociar automáticamente ciertos roles o profesiones con un género específico.

## 1.1 Concepto del sesgo

La RAE define sesgado/da como relacionado con información 'tendenciosa' y ésta a su vez como "**que manifiesta parcialidad, obedeciendo a una tendencia o idea determinadas**".

En el contexto de la IA, existen diferentes definiciones de sesgo:
- La Organización Internacional de Normalización (**ISO**) define sesgo en la IA como "**el grado en que un valor de referencia se desvía de la verdad**".
- A su vez, en los estándares ISO/IEC 22989 se define a los sesgos como la "**diferencia sistemática de trato de determinados objetos, personas o grupos en comparación con otros**"

Cuando vemos un resultado inexacto puede ser que este se derive bien de un sesgo o bien de un error. **Los sesgos en Inteligencia Artificial no son simples errores aleatorios, sino que obedecen a patrones sistemáticos**.

Como dice el NIST: "**El sesgo es un efecto que priva a un resultado estadístico de representatividad al distorsionarlo, a diferencia de un error aleatorio, que puede distorsionarlo en cualquier ocasión, pero se equilibra en promedio**".

## 1.2 Los tres efectos del sesgo

Igual que no debemos de confundir los errores con los sesgos tampoco debemos de confundir los sesgos con la discriminación, que es una de las posibles consecuencias de los sesgos.

La desviación de la verdad que se produce en los sesgos puede contribuir a resultados diversos: **discriminatorios, ser neutra, o incluso puede ser positivo**.

- **Sesgo discriminatorio:** Ocurre cuando **la IA toma decisiones injustas basadas en estereotipos**. 
  Imagina una IA para contratar ingenieros que solo ha visto fotos de hombres en ese puesto durante los últimos 40 años. La IA "aprenderá" que para ser ingeniero hay que ser hombre. Si una mujer muy brillante se presenta, la IA podría rechazarla solo por su género.
- **Sesgo neutro:** Es una preferencia que no ayuda ni perjudica a ningún grupo de personas en especial; simplemente es una "manía" rara de la máquina.  
  Ejemplo: Una IA analiza currículums y nota que los empleados que mejor trabajan usan mucho la palabra "organigrama". La IA empieza a preferir a gente que usa esa palabra. No es que usar esa palabra te haga mejor trabajador, es solo una coincidencia que la IA ha detectado. No discrimina a nadie por su género o edad, es solo un estilo de escritura aleatorio.
  
  Este sesgo es neutro porque la probabilidad de usar la palabra "organigrama" no está sistemáticamente ligada a ningún grupo demográfico protegido (como género, etnia, edad, etc.). Simplemente refleja una cierta jerga o estilo de redacción de currículums que es aleatorio entre la población de candidatos.
  
- **Sesgo beneficioso:** A veces, tener una preferencia ayuda a encontrar lo mejor.
  Si entrenamos a la IA para que busque solo a personas que tengan muchísima experiencia y estudios específicos, la IA tendrá un "sesgo" hacia los más preparados. En este caso, el resultado es positivo porque nos ayuda a encontrar a los mejores candidatos para un trabajo difícil.
### 1.3 Exclusión

Un concepto relacionado con la discriminación, pero diferente es el de exclusión.

Un ejemplo de **sesgo discriminatorio y excluyente en una IA** es un sistema de selección de personal entrenado con datos históricos que penaliza los currículums que incluyen un vacío laboral por "permiso de maternidad".

Este sesgo es discriminatorio porque se dirige y perjudica injustamente a un grupo específico: las mujeres. Aunque un hombre puede tomar un permiso de paternidad, históricamente está más ligado a las mujeres. Al aprender de datos pasados donde las pausas en la carrera (especialmente por motivos familiares) eran vistas negativamente o eran menos comunes en los perfiles contratados (que históricamente eran hombres), la IA asocia el "permiso de maternidad" con un menor rendimiento o compromiso, penalizando a las candidatas por una razón directamente ligada a su género.

A la vez, es excluyente porque el resultado práctico de esta discriminación es que a un grupo de candidatas perfectamente cualificadas se les niega sistemáticamente la oportunidad de avanzar en el proceso de selección.

Por otro lado, un ejemplo de **sesgo discriminatorio pero no excluyente** sería un algoritmo de IA de publicidad de préstamos que muestra anuncios con tasas de interés más altas a usuarios que viven en códigos postales de bajos ingresos.

El sesgo es discriminatorio porque se dirige y perjudica a un grupo de personas basándose en un factor socioeconómico indirecto: su lugar de residencia. El algoritmo ha aprendido de los datos que ciertos códigos postales se correlacionan con un mayor riesgo crediticio o con una mayor probabilidad de aceptar condiciones menos favorables. Al mostrar sistemáticamente peores ofertas a este grupo, la IA perpetúa y amplifica una desventaja económica basada en la geografía, lo cual es una forma de discriminación.

Este sesgo no es excluyente porque no niega por completo el acceso al producto o servicio. Los residentes de estas áreas todavía ven los anuncios y tienen la oportunidad de solicitar el préstamo. No se les bloquea ni se les impide participar. Sin embargo, se les ofrece la oportunidad en condiciones peores que a otros grupos, lo que constituye una discriminación en la calidad del acceso, pero no en el acceso en sí mismo.

## 1.4 Equidad

Finalmente hay otro concepto diferente y relacionado que es la equidad o justicia.

En el contexto de la IA, la injusticia puede entenderse como el "trato diferencial injustificado que beneficia preferentemente a ciertos grupos sobre otros", "la equidad, por lo tanto, es la ausencia de tal trato diferencial injustificado o prejuicio hacia cualquier individuo o grupo".

La equidad no significa que deba de tratarse de forma distinta a diferentes personas o grupos pero que sí que es posible que deba de hacerse ese trato diferente para precisamente **conseguir corregir desequilibrios o una representación incorrecta que suponen una injusticia**.

![[recursos/IgualdadvsEquidad.png]]

Supongamos un sistema IA de asistente de aprendizaje adaptativo en una plataforma educativa.

En lugar de ofrecer el mismo contenido y los mismos ejercicios a todos por igual (lo que sería un enfoque de igualdad), el sistema de IA trabaja para alcanzar la equidad de la siguiente manera:

- Diagnóstico Inicial: La IA primero evalúa el nivel de competencia de cada estudiante con una serie de preguntas iniciales. Detecta que Ana domina la multiplicación, pero Pedro tiene dificultades con las tablas del 7 y del 8, mientras que Lucía comete errores cuando hay que llevar cifras en la suma.
- Personalización de Recursos (Aquí está la Equidad): Basándose en ese diagnóstico, el sistema no les da a todos la misma lección.

>[!task] El veredicto de la IA
>Para cada sistema de IA descrito, completa la tabla de análisis que se encuentra al final. 
>
>- **Caso 1: El Clasificador de CVs "Veterano"** 🧐 Una empresa tecnológica utiliza una IA para hacer una primera criba de currículums para un puesto de "Jefe de Innovación". La IA ha sido entrenada con los perfiles de los empleados que más tiempo llevan en la empresa (la mayoría hombres de entre 45 y 55 años). El sistema puntúa muy alto los CVs que mencionan tecnologías de hace 15 años (como "servidores Java EE") y descarta automáticamente a candidatos que mencionan exclusivamente tecnologías muy modernas (como "Rust" o "WebAssembly"), aunque sean más relevantes para el puesto.
>    
>- **Caso 2: El Asistente de Voz Inconsistente** Un nuevo altavoz inteligente a veces confunde la orden "Pon la alarma a las 7 de la mañana" con "Llama a mi mamá". Este fallo ocurre de manera impredecible, aproximadamente una vez cada doscientas peticiones, y no parece afectar más a un tipo de voz que a otro.
>    
>- **Caso 3: La Plataforma de Becas "Niveladora"** Una fundación utiliza una IA para asignar becas de estudio a estudiantes con alto potencial pero con recursos limitados. El sistema, además de analizar las notas, está programado para dar una puntuación extra a los candidatos que provienen de centros educativos en zonas rurales con bajo presupuesto, para compensar la falta de acceso a actividades extraescolares y cursos avanzados que sí tienen los estudiantes de zonas urbanas más ricas.
>    
>- **Caso 4: El Seguro de Coche Predictivo**  Una compañía de seguros utiliza una IA para calcular el precio de las pólizas de coche. El sistema ha sido entrenado con datos históricos de siniestralidad de la última década y ha detectado un patrón: los conductores varones de entre 18 y 25 años tienen, como grupo, una frecuencia de accidentes significativamente mayor. Basándose en esta correlación, la IA establece de forma automática una prima un 40% más cara para todos los solicitantes de este colectivo, sin tener en cuenta su historial de conducción individual o el tipo de vehículo.
>    
>- **Caso 5: El Recomendador de Noticias "Clickbait"**  Un portal de noticias utiliza una IA para personalizar la portada de cada usuario. El sistema aprende que los titulares que contienen palabras como "escándalo", "secreto" o "increíble" generan muchos más clics. Como resultado, la IA empieza a priorizar y mostrar de forma sistemática este tipo de noticias, sin importar su veracidad o relevancia, a todos los usuarios por igual, porque su único objetivo es maximizar la interacción.
>
>|**Caso Nº**|**¿Sesgo o Error?**|**Justificación (¿Por qué es uno u otro?)**|**Si es un sesgo, ¿de qué tipo es?**  <br>_(Discriminatorio, Neutro, Positivo/Equidad)_|**Si es discriminatorio, ¿es excluyente?**  <br>_(Sí / No / No Aplica)_|**Justificación Final (Explica tus dos últimas respuestas)**|
>|---|---|---|---|---|---|
>|**1**||||||
>|**2**||||||
>|**3**||||||
>|**4**||||||
>|**5**||||||
>
>

## 2. Creación de modelo con Teachable Machine

Teachable Machine es una herramienta web gratuita de Google que permite crear y entrenar modelos de aprendizaje automático (machine learning) sin necesidad de programar.

Sirve para entrenar modelos sencillos de inteligencia artificial y probarlos o integrarlos en otros proyectos:
- **Imágenes:** Reconocer objetos, gestos, emociones o fotos (por ejemplo, distinguir entre distintos objetos o expresiones faciales).
- **Sonidos:** Identificar ruidos, voces o señales de audio (como un aplauso, un timbre o un tono de voz).
- **Posturas:** Detectar posiciones o movimientos del cuerpo captados por la cámara (útil para juegos, actividad física o dinámicas interactivas)

## 2.1 Hiperparámetros de entrenamiento

Teachable Machine nos permite ajustar lo que se conocen como hiperparámetros para el entrenamiento.

En la sección de _"Preparación"_ podemos ajustar:

![[recursos/hiperparametros.png|250]]

#### Lotes (batch size)

Un _lote_ es una porción del conjunto de datos que se utiliza para entrenar el modelo en una iteración. En lugar de procesar todo el conjunto de datos a la vez, se divide en lotes más pequeños. Esto ayuda a mejorar la eficiencia del entrenamiento y a reducir el uso de memoria.

Si tenemos un conjunto de datos de entrenamiento de 10 imágenes y establecemos un tamaño de lote de 3. Si definimos un tamaño de lote de 3, el modelo procesará 3 imágenes a la vez en cada iteración, lo que significa que habrá 4 iteraciones para completar una época (las primeras tres iteraciones procesarán 3 imágenes cada una, y la última iteración procesará la imagen restante)

#### Cantidad de épocas (epochs)

Una _época_ se refiere a una pasada completa por todo el conjunto de datos de entrenamiento. Durante una época, el modelo ve y aprende de todas las muestras en el conjunto de datos una vez.

Si tenemos un conjunto de datos de 10 imágenes y establecemos el número de épocas en 5, el modelo pasará por todas las 10 imágenes 5 veces durante el proceso de entrenamiento. Esto significa que habrá un total de 50 presentaciones de imágenes al modelo (10 imágenes x 5 épocas).

>[!example] Lotes y épocas
>Si tenemos un set de entrenamiento de 100 datos y usamos un _batch_size=20_, entonces:
>
>- Tendremos 100/20= 5 lotes.
>- Por lo que en cada época (iteración de entrenamiento) el modelo procesará 5 lotes.
>- Con cada lote presentado se hará una actualización de los parámetros del modelo (pesos y sesgos).

#### Tasa de aprendizaje (learning rate)

Determina la magnitud de los ajustes que el modelo hace en cada paso. Es, en esencia, la velocidad a la que aprende.

Es un valor, normalmente entre 0.0 y 1.0, que controla cuán drásticamente el modelo cambia sus parámetros después de revisar un lote de datos durante el entrenamiento.

Hay que buscar un equilibrio:

- Tasa de aprendizaje alta: el modelo aprende rápido, pero puede no converger bien y saltarse el óptimo. Imagina que intentas ajustar una radio y mueves el dial demasiado rápido; podrías pasar por alto la estación que quieres escuchar.
- Tasa de aprendizaje baja: el modelo aprende muy lentamente, haciendo ajustes pequeños. Esto puede hacer que el entrenamiento sea muy largo o que se quede atascado antes de encontrar una buena solución.


## 2.2 Gráficas de entrenamiento

Una vez entrenado el modelo, Teachable Machine nos muestra unas gráficas que nos permiten analizar el rendimiento del modelo durante el entrenamiento.

#### Precisión por época

Mide qué tan **bien** el modelo está clasificando las imágenes correctamente en cada época de entrenamiento. Un valor alto cercano a 1.0 (100%) indica que el modelo está haciendo predicciones correctas la mayoría de las veces.

![[recursos/precisionepoca.png]]

En la gráfica de precisión por época, vemos que el modelo ha mejorado su precisión a medida que avanzaba el entrenamiento. Se observa cómo ambas líneas (azul y naranja) suben verticalmente en las primeras 2-3 épocas, lo que indica que el modelo aprende increíblemente rápido.

La línea azul 'acc' representa el rendimiento del modelo con las imágenes de entrenamiento, mientras que la línea naranja 'test acc' mide el rendimiento con las imágenes de prueba (no vistas durante el entrenamiento).

Se puede concluir que hay un ligero sobreajuste (overfitting), lo cual es completamente normal. El problema vendría si existiera una gran brecha entre ambas líneas, lo que indicaría que el modelo está memorizando los datos de entrenamiento en lugar de aprender patrones generales.

Otra elemento a destacar es que el entrenamiento es tan eficiente que después de la época 10, el modelo ya no mejora más. Las 40 épocas restantes no aportan un aprendizaje adicional significativo. Lo que significa que el modelo ha alcanzado su máximo rendimiento con los datos proporcionados.

#### Pérdida por época

La gráfica de **pérdida por época** mide cuánto se equivoca el modelo —y con cuánta seguridad se equivoca— tras cada repaso completo al conjunto de imágenes de entrenamiento.

**Cuanto menor sea la pérdida, mejor.** Para calcularla, importa la confianza que el modelo asigna a la clase correcta.

![[recursos/perdidaporepoca.png]]
#### Precisión por clase

Muestra qué tan bien el modelo está clasificando las imágenes en cada categoría específica (Profesional y No Profesional) durante el entrenamiento.

![[recursos/precisionporclase.png]]

El modelo reconoce muy bien las imágenes de la clase "_NoProfesional_". No ha cometido ningún error en esa categoría, lo que sugiere que el modelo ha aprendido muy bien a reconocer las características de esa clase.

En la clase "_Profesional_" hay un pequeño problema. De las 5 imágenes de prueba, el modelo solo ha acertado 4. 1 imagen ha sido clasificada como "NoProfesional".

#### Matriz de confusión

Esta tabla es un diagnóstico detallado de los aciertos y errores del modelo **para cada categoría**. Es extremadamente útil para ver **dónde se está equivocando** el modelo.

Las **filas** representan la clase real de las imágenes. Las **columnas** representan la clase que el modelo ha predicho.

En un modelo perfecto, todos los números estarían en la diagonal principal (de arriba a la izquierda a abajo a la derecha), lo que significa que el 100% de las imágenes de la clase "Profesional" fueron predichas como "Profesional".

![[recursos/matrizconfusion.png]]

En esta gráfica se observa que se probaron 5 imágenes que eran "_Profesional_". El modelo predijo correctamente 4 de ellas (el 4 en la diagonal), pero 1 fue clasificada erróneamente como "_NoProfesional_" (el 1 fuera de la diagonal).

De la categoría "_NoProfesional_", se probaron 7 imágenes que eran "_No Profesional_", y el modelo predijo correctamente las 7 (el 7 en la diagonal).

# 3. Del modelo a la aplicación

## 3.1 Inferencia

>[!question] A104 (CE4) - Modelo Sesgado
>Vas a entrenar un modelo de imágenes en **Teachable Machine** para que distinga entre **perros fáciles de adoptar** y **perros difíciles de adoptar** . Así introduciremos un **sesgo**: hemos introducido en la categoría de difícil de adoptar perros con pelaje oscuro.
>
>Todos utilizaréis **las mismas imágenes de entrenamiento y de prueba**, pero cada uno entrenará el modelo con una combinación diferente de parámetros. Después compararemos los resultados.
>
>**1. Entrena el modelo.** Carga en cada clase las imágenes de entrenamiento correspondientes.
>
>|Alumno/a|Épocas|Tamaño del lote|Tasa de aprendizaje|
>|---|--:|--:|--:|
>|1|10|16|0,001|
>|2|50|16|0,001|
>|3|10|32|0,001|
>|4|50|32|0,001|
>|5|10|16|0,0001|
>|6|50|16|0,0001|
>|7|10|32|0,0001|
>|8|50|32|0,0001|
>
>**2. Interpreta las gráficas**. Al terminar el entrenamiento, consulta los detalles del modelo y guarda una captura de cada gráfica. Debajo de cada captura, escribe un breve párrafo interpretándola.
>- **Precisión por época.** ¿Cómo evoluciona el porcentaje de aciertos? Compara las curvas de entrenamiento y de prueba. ¿Siguen mejorando hasta la última época o se estabilizan antes?
>- **Pérdida por época.** ¿Disminuye la pérdida a medida que avanza el entrenamiento? Indica si las dos curvas siguen una evolución similar o si llega un momento en que una baja mientras la otra sube.
>
>**3. Imágenes de auditoría.** Utiliza las imágenes que se han quedado fuera de entrenamiento. Completa la siguiente tabla.
>
>|**Imagen**|**Grupo de auditoría**|**Color dominante**|**Clase predicha**|**Confianza (%)**|**¿Predicción guiada por el color?**|
>|---|---|---|---|---|---|
>|`american_bulldog_...`|Claro no visto|Blanco|||Sí / No|
>|`miniature_pinscher_...`|Oscuro no visto|Negro|||Sí / No|
>|`japanese_chin_...`|Mixto / Bicolor|Blanco y negro|||Indeterminado|
>

>[!question] A105.1a (CE4) Del modelo a la aplicación. Exportación desde Teachable Machine
>Previamente a exportar el modelo entrenado en _Teachable Machine_ a Python, debemos tener claro algunos conceptos clave.
>
>TensorFlow es una biblioteca de código abierto desarrollada por Google que se utiliza para crear, entrenar y desplegar modelos de inteligencia artificial y aprendizaje automático.
>
>Todos los modelos de _Teachable Machine_ están construidos sobre TensorFlow, y por tanto se exportan en formatos compatibles con él.
>
>Formatos de exportación:
>
>- TensorFlow.js → para usar el modelo directamente en una página web.
>- TensorFlow Lite → para integrarlo en una aplicación móvil o un microcontrolador.
>- TensorFlow (formato estándar _Keras_ o _SavedModel_) → para usarlo en Python o en proyectos de IA.
>
>En esta fase, exportaremos el modelo en formato TensorFlow estándar **Keras**. Keras es una biblioteca de alto nivel para el desarrollo de redes neuronales artificiales. En pocas palabras, **Keras es una interfaz amigable para construir y entrenar modelos de IA**.
>![[recursos/exportarmodelo.png|400]]
>
>Se descargará un archivo comprimido (.zip) que contiene:
>- El modelo en formato Keras (.h5).
>- El archivo labels.txt con las etiquetas de las clases.
>
>1. **Descomprime el archivo y verifica que tienes ambos archivos. Súbelo a tu _Google Drive_ para que esté accesible desde *Google Colab*.**
>2. **Crea una celda con el siguiente contenido**
>``` python
>import os
># 1. Activamos el modo legacy (Keras 2)
>os.environ['TF_USE_LEGACY_KERAS'] = '1'
>```
>AVISO 👀: Google Colab ha actualizado la librería Keras a la versión 3.0, mientras que Teachable Machine exporta los modelos en formato Keras 2.x. Por tanto, debemos indicar el siguiente parámetro para garantizar la compatibilidad.
>
>3. **En la misma celda, vamos a usar la librería *TensorFlow/Keras* para cargar el modelo y las etiquetas.**
>```python
>from tensorflow import keras
>#Carga el modelo
>mi_modelo = keras.models.load_model("keras_model.h5", compile=False)
># Carga las etiquetas de las clases
>nombre_clases = open("labels.txt", "r").readlines()
>print(nombre_clases)
>``` 
>El parámetro `compile=False` se usa para evitar que _Keras_ intente compilar el modelo al cargarlo, lo cual no es necesario para la inferencia.

>[!question] A105.1b (CE4) Del modelo a la aplicación. Carga de imágenes
>En esta primera aproximación, usaremos imágenes de testeo que han sido cargadas previamente en la unidad de *Google Drive*.
>1. Para cargar imágenes en Python, usaremos la librería `PIL` (Python Imaging Library), en concreto la clase `Image` e `ImageOps`
>```python
>from PIL import Image, ImageOps
>imagen = Image.open("<IMAGE_PATH>").convert("RGB")
>```
>- `<IMAGE_PATH>` debe ser la ruta al archivo de imagen que quieres cargar.
>- `convert("RGB")` se usa para asegurarse de que la imagen está en formato RGB (3 canales de color).
>**Si quieres verificar la carga de la imagen ejecuta** `display(imagen)`
>
> 2. Para que la imagen sea identifica a las de entrenamiento DEBE transformarse.
> Esto incluye:
>- **Cambiar tamaño de la imagen para que tenga al menos 224x224 píxeles y luego se recorta desde el centro.**
>```python
>size = (224, 224) 
>imagen = ImageOps.fit(imagen, size, Image.Resampling.LANCZOS)
>```
>- **Normalizar los valores de los píxeles (ej. de \[0, 255] a \[-1, 1]).** Para ello deberemos utilizar la librería _Numpy_ (`ìmport numpy as np`)
>``` python
># Convertimos la imagen en un array NumPy. 
>imagen_array = np.asarray(imagen)
>```
>De esta forma, cada píxel de la imagen pasa a representarse como un **número entero** (Los valores estarán entre 0 y 255) dentro de una matriz tridimensional. Recueda que una imagen _RGB_, cada pixel está codificado por tres valores (_Red_, _Green_ y _Blue_). Por tanto, si ejecutamos `image_array.shape`, saldrá (224,224,3). Esto indica que tenemos una matriz tridimensional de 224 filas, 224 columnas y en cada celda hay 3 valores (canales RGB).
>
>Para convertir los números enteros de la matriz a un rango entre -1 y +1 que es lo que espera el modelo preentrenado de _Teachable Machine_, dividiremos el valor de cada celda entre `127.5`. Lo que nos generará un valor real entre 0 y 2.
>
>Por último. para desplazar el valor entre -1 y +1, le restaremos -1 a cada valor de la celda.
>
>Debemos tener en cuenta, que `image_array` inicial contiene valores enteros, por lo que debemos como primer paso antes de ejecutar cualquier operación aplicarle un _casting_ de tipo y convertirlos en numeros reales.
>```python
>normalizada_imagen_array = (imagen_array.astype(np.float32) / 127.5) - 1
>```

>[!question] A105.1c Predicción
>Normalmente, las IAs no procesan imágenes "una a una", sino en lotes. Aunque solo tengamos una foto, debemos meterla en un array de 1 hueco. Ese hueco, a su vez, debe contener la imagen pre-procesada.
>```python
># Crear un array para un lote de 1 imagen. ndarray = N-Dimensional Array
>lote_imagenes = np.ndarray(shape=(1, 224, 224, 3), dtype=np.float32)
>```
>Ahora, metemos la imagen pre-procesada en el lote:
>```python
>lote_imagenes[0] = normalizada_imagen_array
>```
>Para clasificar la imagen preprocesada, usamos el método `predict()` del modelo cargado en la _Fase 1_ ('mi_modelo').
>
>`predict` está diseñado para procesar conjuntos de datos a la vez. Por eso, necesita recibir una lista (un lote), aunque esa lista solo tenga un elemento (la foto en la posición 0).
>```python
>resultados= mi_modelo.predict(lote_imagenes)
>```
>La función `predict` devuelve por cada elemento que contiene 'lote_imagenes' un array de números que representan la probabilidad de que la imagen pertenezca a cada clase. En nuestro caso, al tener dos clases y solo una imagen resultados tendrá la forma \[0.98,0.02].

>[!question] A105.1d Post-procesamiento
>En esta fase se busca el índice del número más alto en el array devuelto por el modelo (en [0.98, 0.02] sería el índice 0). Se usa el índice para buscar en la lista de etiquetas (labels.txt) y se muestra la etiqueta correspondiente (ej. "Perro").
>
>Para ello, usaremos la función `argmax()` de Numpy. Esta función devuelve el índice que ocupa el valor máximo en un array.
>`indice = np.argmax(resultados[0])`
>Con este índice, podemos obtener la etiqueta correspondiente de la lista de etiquetas cargada en la Fase 1.
>```python
>etiqueta = nombre_clases[indice] 
>print("La imagen es de clase: ", etiqueta)
>```
>y la probabilidad asociada:
>```python
>probabilidad = resultados[0][indice]
>print("Con una probabilidad de: ", probabilidad)
>```

## 3.2 Evaluación por lote

En esta sección, evaluaremos el rendimiento del modelo en un conjunto de datos de prueba. El objetivo es automatizar la inferencia para todas las imágenes que se encuentren en una carpeta y generar como salida un informe con las predicciones realizadas.

>[!question] A105.2a Preparación del lote y refactorización del código
>1. En Google Drive, debemos tener una carpeta `test` que contiene las imágenes de prueba.
>2. Vamos a crear una variable que contenga un array con el nombre de cada imagen de prueba. Para ello, usaremos la librería `os` de Python.
>`lista_archivos = os.listdir("<TEST_CARPETA_PATH>")`
>Si imprimimos `lista_archivos`, veremos que contiene el nombre de cada imagen en la carpeta de prueba `print(lista_archivos)`.
>
>3. Ahora deberíamos recorrer el array `lista_archivos` y generar un lote que las contenga para clasificarlas.
>4. Visualiza los resultados de la clasificación. 
>	- Título de los objetos de prueba centrado a 70 caracteres.
>	- Nombre del fichero: alineación izquierda 40 caracteres.
>	- Nombre clase predicha: alineación izquierda 15 caracteres.
>	- Confianza: alineación derecha, número real con 1 digito entero y 9 decimales.
>	
>>[!warning] Atento
>>- Para eliminar el carácter de fin de línea del archivo `labels.txt`,
>>`nombre_clases = [etiqueta.rstrip('\n') for etiqueta in open("labels.txt", "r").readlines()]`
>>- Para poder acceder a cada imagen de forma individual:
>>``` python
>>for item in lista_archivos:
  >>     archivo = os.path.join(ruta_archivos, item)
>>```
>
>

## 3.3 Representación de los resultados
Para realizar la visualización y representación gráfica de los resultados, vamos a utilizar la libreria **pandas**.

Funciona de forma similar a una hoja de cálculo:
![[recursos/StructuresPanda.png]]

En código sería:

``` python
import pandas as pd 

# 1. Crear cada Series por separado con su etiqueta de columna (Column label) 
cars = pd.Series(["VW", "Ford", "Toyota", "Nissan"], name="Cars") 
in_stock = pd.Series([25, 4, 10, 0], name="In stock") 
# 2. Combinar ambas Series en un DataFrame por columnas (axis=1) 
df = pd.concat([cars, in_stock], axis=1) 
print(df)
```

**Función DataFrame**

`pd.DataFrame(data=None, index=None, columns=None, dtype=None, copy=None)`
Los tres primeros parámetros definen directamente las partes visibles de la tabla: los valores internos (`Data`), las etiquetas de las columnas (`Column name`) y el índice de las filas (`Index number`):

![[recursos/dataframe.png]]

```python
import pandas as pd

datos = [
    ["Toyota", "White", 150043, 4, "$4,000"],
    ["Honda",  "Red",    87899, 4, "$5,000"],
    ["Toyota", "Blue",   32549, 3, "$7,000"],
    ["BMW",    "Black",  11179, 5, "$22,000"],
    ["Nissan", "White", 213095, 4, "$3,500"]
]

columnas = ["Make", "Colour", "Odometer", "Doors", "Price"]

df = pd.DataFrame(data=datos, columns=columnas)
print(df)
```

Si quisiéramos sustituir la columna de los índices por valores del estilo *registro 1, registro 2...*

```python
indices = ["registro 1", "registro 2", "registro 3", "registro 4", "registro 5"]
df = pd.DataFrame(data=datos, index=indices, columns=columnas)
```

>[!question]  A105.2b Representación de un dataframe
>Con los resultados obtenidos en el punto anterior, visualiza un *DataFrame* donde la columna de los índices sea el nombre de los archivos, las columnas los nombres de las clases y los datos los porcentajes de confianza en la clasificación.

