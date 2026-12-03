# Versionitis

> El desarrollador humano comete errores. La inteligencia artificial los automatiza.

Colección de frases originales sobre humor informático, depuración, deuda técnica, KISS, inteligencia artificial y el inevitable apocalipsis de las actualizaciones.

## Importación

JSON UTF-8: https://raw.githubusercontent.com/aibarz/versionitis/main/quotes.json

El archivo contiene un array de objetos con `id` estable, `text`, `author`, `lang` y `tags`. Las aplicaciones pueden descargarlo por HTTPS, conservar una copia local y elegir una frase al azar. No requiere API propia ni autenticación. Ejemplo en Python:

```python
import json, random
from urllib.request import urlopen

url = "https://raw.githubusercontent.com/aibarz/versionitis/main/quotes.json"
with urlopen(url) as response:
    quotes = json.load(response)
print(random.choice(quotes)["text"])
```

Para añadir frases, conservar los IDs existentes y crear otros únicos; no modificar la atribución original. No copiar textos ajenos sin autorización. Las referencias a ficción son humorísticas, no citas literales de películas. Las frases de aibarz y las generadas por ChatGPT se identifican por separado. La licencia de reutilización y contribuciones queda pendiente de elección del titular.
