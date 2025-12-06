# PokeInsights

Script en Python que consulta la PokeAPI para responder las preguntas solicitadas:

- Clasificación por tipos (ej. número de Pokémon tipo fuego en Kanto, agua con altura mayor a 10, etc.)
- Evoluciones (cadenas evolutivas y qué eléctricos no evolucionan)
- Estadísticas de batalla (mayor ataque en Johto, velocidad no legendaria más alta)
- Datos extra (hábitat más común para tipo planta, Pokémon de menor peso en la API)

Instalación
------------

1. Crear un entorno virtual (opcional pero recomendado):

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

2. Instalar dependencias:

```powershell
python -m pip install -r requirements.txt
```

Uso
---

- Ejecutar todas las consultas (puede tardar varios minutos):

```powershell
python poke_insights.py --all
```

- Modo rápido (reduce algunos escaneos):

```powershell
python poke_insights.py --all --fast-scan
```

- Para no usar la caché local:

```powershell
python poke_insights.py --all --no-cache
```

