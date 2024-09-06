# Tratamiento de los datos para el modelado.
Para poder usar los datos para el modelado de los algoritmos, recurrimos a 3 técnicas diferentes. La primera, y la más importante, fue convertir cada línea de texto en un vector TFIDF. Esto permite que los algoritmos puedan que solo toman atributos numéricos, puedan aproximar de forma más exitosa la variable objetivo. Esto lo hicimos por medio de la siguiente función:

<div align="center">
    <img src="https://github.com/user-attachments/assets/b198e588-a3a0-48f0-85d1-5b15d0e0d312" alt="Vectorizer">
</div>

Luego, proseguimos a hacer un count vectorizer el cual nos permite pasar los textos a una matriz que contabiliza los tokens usados en los mismos. Esto lo realizamos con la siguiente función: 

<div align="center">
    <img src="https://github.com/user-attachments/assets/e90d23d9-451c-4715-bfcd-10763493c96b" alt="Count Vectorize">
</div>

Por último, creamos datos dummies a partir del texto preprocesado. Esto lo hicimos para tener una tercera opción para entrenar a los modelos y lo hicimos con la siguiente función: 

<div align="center">
    <img src="https://github.com/user-attachments/assets/53662377-7b3d-47cc-8e2f-d662e70f08cb" alt="Dummy">
</div>

# Búsqueda de hiper parámetros para los modelos.
Este paso lo realizamos para poder encontrar los mejores modelos para los datos con los que estamos trabajando. 
El primer paso para todos los modelos fue crear el objeto que contendría el algoritmo como se muestra en las siguientes imágenes:

<div align="center">
    <img src="https://github.com/user-attachments/assets/ea9476c5-20d9-4e73-bb23-16297a76ef49" alt="Árbol de decisión">
</div>

Esta imagen muestra la creación del árbol de decisión.

<div align="center">
    <img src="https://github.com/user-attachments/assets/4c5adeb1-8821-41b8-a1d0-0d2d665361d4" alt="Naïve Bayes">
</div>

Esta imagen muestra la creación del algoritmo multinominal Bayes Ingenuo.

<div align="center">
    <img src="https://github.com/user-attachments/assets/5441daec-eb1e-4d12-ad86-7ed0cc28f1b0" alt="K-vecinos">
</div>

Esta imagen muestra la creación del algoritmo de K-vecinos.

Luego, creamos una lista de los hiper parámetros que cada uno de los algoritmos recibe. Esto lo hicimos para que GridSearchCV busque la mejor combinación y, por ende, nos dé el mejor modelo. En el caso del árbol de decisión, los hiper parámetros son los siguientes: 

<div align="center">
    <img src="https://github.com/user-attachments/assets/3f1637e2-a5e9-4548-95f0-6f5eb333ace6" alt="K-vecinos">
</div>
