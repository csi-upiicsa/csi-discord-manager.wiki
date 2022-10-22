# Setup

Para homologación se seteo el proyecto con la versión de Python `3.10.2`, haciendo uso de [pyenv](https://github.com/pyenv/pyenv)

```bash
git clone https://github.com/csi-upiicsa/csi-discord-manager.git
cd csi-discord-manager
cp .env.example .env
pyenv install 3.10.2
pyenv virtualenv 3.10.2 csi-discord-manager
pyenv activate csi-discord-manager
pip install -r requirements.txt
```

# Ejecución

```bash
python -m csidiscordmanager
```

# Estructura de proyecto

Se creó la siguiente estructura siguiendo las recomendaciones de algunas guías en línea para buscar obtener la estructura más adecuada.

```bash
csi-discord-manager
├── csidiscordmanager
│   ├── app.py
│   ├── common # Folder para clases y código en general que se llegue a usar en múltiples partes del proyecto
│   │   ├── class.py
│   │   ├── constants.py 
│   │   ├── dayschedule.py
│   │   ├── log.py
│   │   └── reminder.py
│   ├── data # Folder para código que tenga que ver con datos (db, mensajes, etc) del proyecto
│   │   ├── db.py
│   ├── __main__.py
├── db.json
├── .env
├── README.en.md
├── README.md
└── requirements.txt
```

## Guías consultadas

- [Structuring Your Project](https://python-docs.readthedocs.io/en/latest/writing/structure.html).
- [Dead Simple Python: Project Structure and Imports](https://dev.to/codemouse92/dead-simple-python-project-structure-and-imports-38c6).
- [The Good way to structure a Python Project](https://towardsdatascience.com/the-good-way-to-structure-a-python-project-d914f27dfcc9).
- [Python Application Layouts: A Reference](https://realpython.com/python-application-layouts/).