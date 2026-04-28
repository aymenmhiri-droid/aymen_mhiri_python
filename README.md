# aymen_mhiri_python
# README.md — Création d’un site web Django sous Windows

## Prérequis

Avant de créer un site Django, installer :

* Python 3.x
* pip (gestionnaire de paquets Python)
* Django
* Un éditeur de code (VS Code recommandé)

Vérifier l'installation :

```bash
python --version
pip --version
```

Installer Django :

```bash
pip install django
```

---

# Étape 1 — Créer un dossier du projet

Créer un dossier pour le projet :

```bash
mkdir monsite
cd monsite
```

---

# Étape 2 — Créer un environnement virtuel (recommandé)

Créer l'environnement virtuel :

```bash
python -m venv venv
```

Activer l’environnement virtuel (Windows) :

```bash
venv\Scripts\activate
```

Installer Django dans l’environnement :

```bash
pip install django
```

Créer un fichier des dépendances :

```bash
pip freeze > requirements.txt
```

---

# Étape 3 — Créer un projet Django

Créer le projet :

```bash
django-admin startproject config .
```

Structure générée :

```
monsite/
│
├── manage.py
├── requirements.txt
├── venv/
│
└── config/
    ├── __init__.py
    ├── settings.py
    ├── urls.py
    ├── asgi.py
    └── wsgi.py
```

Explication des fichiers :

* **manage.py** → outil principal pour exécuter les commandes Django
* **settings.py** → configuration du projet
* **urls.py** → routes (liens URL)
* **asgi.py / wsgi.py** → déploiement du site

Ces fichiers sont générés automatiquement lors de la création du projet. ([Django Project][1])

---

# Étape 4 — Lancer le serveur

Appliquer les migrations :

```bash
python manage.py migrate
```

Lancer le serveur :

```bash
python manage.py runserver
```

Ouvrir dans le navigateur :

```
http://127.0.0.1:8000/
```

Le serveur Django démarre avec cette commande. ([djangoprojects.net][2])

---

# Étape 5 — Créer une application Django

Créer une application :

```bash
python manage.py startapp contacts
```

Structure générée :

```
contacts/
│
├── __init__.py
├── admin.py
├── apps.py
├── models.py
├── tests.py
├── views.py
│
└── migrations/
    └── __init__.py
```

Chaque application contient ses modèles, vues et logique métier. ([Django Project][3])

---

# Étape 6 — Ajouter l’application au projet

Modifier :

```
config/settings.py
```

Ajouter dans :

```python
INSTALLED_APPS = [
    'contacts',
]
```

---

# Étape 7 — Créer un modèle (base de données)

Modifier :

```
contacts/models.py
```

Exemple :

```python
from django.db import models

class Contact(models.Model):
    nom = models.CharField(max_length=100)
    email = models.EmailField()

    def __str__(self):
        return self.nom
```

Créer les migrations :

```bash
python manage.py makemigrations
python manage.py migrate
```

---

# Étape 8 — Créer un administrateur

```bash
python manage.py createsuperuser
```

Accès interface admin :

```
http://127.0.0.1:8000/admin/
```

---

# Étape 9 — Créer les templates HTML

Créer dossier :

```
contacts/templates/contacts/
```

Créer fichier :

```
contacts/templates/contacts/index.html
```

Exemple :

```html
<!DOCTYPE html>
<html>
<head>
    <title>Accueil</title>
</head>
<body>

<h1>Bienvenue sur mon site Django</h1>

</body>
</html>
```

---

# Étape 10 — Créer une vue

Modifier :

```
contacts/views.py
```

```python
from django.shortcuts import render

def index(request):
    return render(request, 'contacts/index.html')
```

---

# Étape 11 — Configurer URLs de l’application

Créer :

```
contacts/urls.py
```

```python
from django.urls import path
from . import views

urlpatterns = [
    path('', views.index, name='index'),
]
```

Modifier :

```
config/urls.py
```

```python
from django.contrib import admin
from django.urls import path, include

urlpatterns = [
    path('admin/', admin.site.urls),
    path('', include('contacts.urls')),
]
```

---

# Étape 12 — Ajouter fichiers statiques (CSS / JS / Images)

Créer :

```
contacts/static/contacts/
```

Exemples :

```
contacts/static/contacts/style.css
contacts/static/contacts/logo.png
```

Dans `settings.py` :

```python
STATIC_URL = 'static/'
```

Dans HTML :

```html
{% load static %}

<link rel="stylesheet" href="{% static 'contacts/style.css' %}">
<img src="{% static 'contacts/logo.png' %}">
```

---

# Structure finale du projet

```
monsite/
│
├── manage.py
├── requirements.txt
│
├── config/
│   ├── settings.py
│   ├── urls.py
│   ├── asgi.py
│   └── wsgi.py
│
├── contacts/
│   ├── migrations/
│   ├── templates/
│   │   └── contacts/
│   │       └── index.html
│   │
│   ├── static/
│   │   └── contacts/
│   │       ├── style.css
│   │       └── logo.png
│   │
│   ├── admin.py
│   ├── models.py
│   ├── views.py
│   ├── urls.py
│   └── apps.py
│
└── venv/
```

---

# Commandes utiles Django

Créer projet :

```bash
django-admin startproject config .
```

Créer application :

```bash
python manage.py startapp contacts
```

Migrations :

```bash
python manage.py makemigrations
python manage.py migrate
```

Créer admin :

```bash
python manage.py createsuperuser
```

Lancer serveur :

```bash
python manage.py runserver
```

Créer fichier requirements :

```bash
pip freeze > requirements.txt
```

Installer dépendances :

```bash
pip install -r requirements.txt
```

---

# Technologies utilisées

* Python 3.x
* Django
* SQLite3 (base de données par défaut)
* HTML / CSS
* Bootstrap (optionnel)
* JavaScript (optionnel)

---

# Auteur

Nom : Votre Nom
Projet : Site Web Django (station de train)
Système : Windows
Année : 2026

[1]: https://docs.djangoproject.com/en/5.2/intro/tutorial01/?utm_source=chatgpt.com "Writing your first Django app, part 1 | Django documentation | Django"
[2]: https://djangoprojects.net/tutorials/getting-started.html?utm_source=chatgpt.com "Getting Started with Django - Django Projects"
[3]: https://docs.djangoproject.com/en/5.0/intro/tutorial01/?utm_source=chatgpt.com "Writing your first Django app, part 1 | Django documentation | Django"
