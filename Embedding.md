# NLP con spaCy: Embeddings y Similitud Semántica

## 1. Instalación y carga del modelo

Se instala y carga el modelo de spaCy en español con vectores preentrenados (`es_core_news_md`).

```python
!python -m spacy download es_core_news_md

import spacy

nlp = spacy.load("es_core_news_md")
```

---

## 2. Análisis de una palabra y sus embeddings

Se analiza una palabra para verificar si pertenece al vocabulario del modelo, si dispone de un vector y la dimensionalidad de dicho vector.

```python
text = "computadora"

# Procesar la palabra
tokens = nlp(text)

# Analizar token por token
for token in tokens:

    print("Texto:", token.text)
    print("Esta fuera del vocabulario?", token.is_oov)
    print("Tiene un vector?:", token.has_vector)
    print()

print(len(token.vector))
print(tokens.text, ":", token.vector[:5])
```

---

## 3. Similitud semántica entre palabras

Se calcula la similitud semántica entre la palabra "estudiante" y otras palabras utilizando los embeddings del modelo.

```python
tokens = nlp('estudiante abeja automóvil profesor')

token1 = tokens[0]

for j in range(1, len(tokens)):
    token2 = tokens[j]

    print(
        "Similitud entre",
        token1.text,
        "y",
        token2.text,
        token1.similarity(token2)
    )
```

---

## 4. Similitud semántica entre oraciones

Se compara el significado de dos oraciones mediante la similitud entre sus vectores.

```python
sentence1 = nlp("La vida tiene varias etapas")
sentence2 = nlp("Hoy llovio")

print("Similitud:", sentence1.similarity(sentence2))
```

---



