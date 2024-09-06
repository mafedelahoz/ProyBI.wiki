# Entendimiento de los datos

Para empezar este proceso de perfilamiento, es importante empezar por el entendimiento de los datos. Para lograr esto, sacamos un sample de 5 registros y obtuvimos el número total de registros:

<div align="center">
    <img src="https://github.com/user-attachments/assets/f2ce4158-16ff-4931-b604-5da26b3e6cfa" alt="Sample image">
</div>

De esto logramos concluir que los datos con los que vamos a trabajar tienen 4049 registros y 2 columnas. Esto, en términos del problema, se traduce a 4049 opiniones de los ciudadanos y 2 variables con las que vamos a trabajar: la primera es Textos_espanol que son los comentarios de los ciudadanos, la cual sería nuestra variable independiente X; la segunda, por su parte, sería sgd (o el ODS al que pertenece el comentario) la cual es nuestra variable objetivo.

Además, hicimos un test de unicidad, es decir, comprobamos que no hubiera duplicados y, efectivamente, este fue el caso: 

<div align="center">
    <img src="https://github.com/user-attachments/assets/1555a198-5844-4db1-929a-93b6630ba7c5" alt="Uniqueness test image">
</div>

Por otro lado, hicimos test de completitud para asegurarnos de que no hubiera valores nulos: 

<div align="center">
    <img src="https://github.com/user-attachments/assets/c6f42036-c982-4087-8067-b72e5acb869c" alt="Completeness test image">
</div>

Por último, antes de pasar al preprocesamiento, comprobamos el tipo de datos que contenía este conjunto y estos fueron:

<div align="center">
    <img src="https://github.com/user-attachments/assets/7ece063c-512a-4911-b61c-bc5174ada02f" alt="Data type test image">
</div>

Lo anterior nos permite inferir que estos datos son de muy buena calidad ya que no existen duplicados, ni valores nulos, lo cual permite que su procesamiento sea más rápido y oportuno ya que no hay que eliminar datos. Por otro lado, esto será beneficioso a la hora de crear los modelos porque al tener una mayor cantidad de datos, permitimos que haya una menor probabilidad de sesgos. 

# Preprocesamiento de los datos

Para empezar el preprocesamiento, hicimos uso de la librería spaCy que permite dividir las cadenas de texto en listas donde cada palabra corresponde a un índice de esta: 

<div align="center">
    <img src="https://github.com/user-attachments/assets/4147afcf-c1a9-4cc0-97cc-7a15a58a371d" alt="spaCy tokenization">
</div>

Después de esto, creamos tokens a partir de las palabras para asegurarnos de tener cada palabra de forma individual: 

<div align="center">
    <img src="https://github.com/user-attachments/assets/8d4f57f2-3d6c-477e-92ed-833eab9bca01" alt="Tokenization">
</div>

Por último, hicimos la lematización para obtener la forma base de las palabras. Esto nos permitió llevar a cabo la remoción de las _stopwords_, es decir, las palabras que, sin contexto no aportan ninguna información. Por último, filtramos todos los caracteres especiales para asegurarnos de que estábamos trabajando con caracteres alfabéticos. Como resultado obtuvimos lo que se puede:

<div align="center">
    <img src="https://github.com/user-attachments/assets/9bc02977-57d2-4d5a-9d0d-a5e8d8c37281" alt="Lemmatization and stopwords removal">
</div>

Después, obtuvimos un listado de todas las entidades existentes junto al su _label _correspondiente:

<div align="center">
    <img src="https://github.com/user-attachments/assets/41bb8bff-9a87-4497-a901-a0f161113239" alt="Entity recognition">
</div>

Además, clasificamos las palabras por el tipo de sintagma (nominal, verbal, adjetival, etc.) al que pertenecen. Es decir, clasificamos las palabras para saber si son adjetivos, adverbios, pronombres, sustantivos, verbos, entre otros. El resultado de esto fue: 

<div align="center">
    <img src="https://github.com/user-attachments/assets/279e939f-e2f9-40ad-95c8-334de73176e0" alt="Syntactic classification">
</div>

Por último, volvimos a articular el texto procesado a partir de los espacios para poder guardar el resultado en una tabla de Excel. Lo anterior nos permitirá crear de forma más sencilla los vectores que se usarán para entrenar los modelos.

# Frecuencia de palabras por ODS

## ODS 3

<div align="center">
    <img src="https://github.com/user-attachments/assets/b78a3bb9-9246-4244-b88e-9da820448b8d" alt="ODS 3 word frequency">
</div>

La imagen anterior nos permite apreciar que las palabras más usadas en los comentarios sobre el ODS tres giran alrededor del campo semántico de la salud, es decir, las palabras que con más frecuencia se usan giran en torno al área de la salud. Esto corresponde perfectamente con este ODS ya que se enfoca en la salud y el bienestar de la población. De igual manera, esto se puede ver claramente en el siguiente gráfico de barras donde la palabra "salud" corresponde a la barra más larga:

<div align="center">
    <img src="https://github.com/user-attachments/assets/42cd571f-3c93-446b-a56a-4ae71c14b28a" alt="ODS 3 bar graph">
</div>

## ODS 4

<div align="center">
    <img src="https://github.com/user-attachments/assets/c3d23cc4-05c5-4041-9ea3-f2a3fbb7e35c" alt="ODS 4 word frequency">
</div>

La imagen anterior nos permite apreciar que las palabras más usadas en los comentarios sobre el ODS cuatro giran alrededor del campo semántico de la educación, es decir, las palabras que con más frecuencia se usan giran en torno al sector educativo. Esto corresponde perfectamente con este ODS ya que se enfoca en que la población tenga acceso a educación de calidad. De igual manera, esto se puede ver claramente en el siguiente gráfico de barras donde las palabras "escuela" y "educación" corresponden a las barras más largas:

<div align="center">
    <img src="https://github.com/user-attachments/assets/dbd500fd-6ced-4756-8bf6-35f0f7e6e4e6" alt="ODS 4 bar graph">
</div>

## ODS 5

<div align="center">
    <img src="https://github.com/user-attachments/assets/2c9f187b-e95f-4ca2-9027-91133af10caf" alt="ODS 5 word frequency">
</div>

La imagen anterior nos permite apreciar que las palabras más usadas en los comentarios sobre el ODS cinco giran alrededor del campo semántico de la igualdad de género, es decir, las palabras que con más frecuencia se usan giran en torno a la igualdad de género. Esto corresponde perfectamente con este ODS ya que se enfoca en conseguir la igualdad de género entre los diferentes sectores que conforman la población. De igual manera, esto se puede ver claramente en el siguiente gráfico de barras donde las palabras "mujer" y "género" corresponden a las barras más largas:

<div align="center">
    <img src="https://github.com/user-attachments/assets/f1a1ad19-b105-4452-a113-57b40fdbc75c" alt="ODS 5 bar graph">
</div>
