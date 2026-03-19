# RabbitMQ - Exemple Work Queues  Python

Utilisation du pattern **Work Queues** avec **RabbitMQ** et **Python**

## Architecture

- `new_task.py` : joue le rôle du **producteur** et envoie des messages dans la queue (*task_queue*) avec des messages persistants
- `worker.py` : joue le rôle du **consommateur**, attend des messages, simule un délai traitement, confirme la fin avec un basic_ack et limite la charge avec prefetch_count=1 (RabbitMQ n’envoie pas plusieurs tâches à un worker déjà occupé. Il attend qu’il ait confirmé la précédente.)
- `requirements.txt` : dépendances Python (`pika`)


## Installation et mise en place de l'environnement

1) Exécuter RabbitMQ avec Docker :
```bash
docker run -d --rm --name rabbitmq -p 5672:5672 -p 15672:15672 rabbitmq:management
```
  - Accès à l'interface web @ [http://localhost:15672](http://localhost:15672)  
    - **Login :** `guest` / **Mot de passe :** `guest`

2) Créer un environnement virtuel :
```bash
python -m venv venv
```

3) Activer l'environnement virtuel :
```bash
venv\Scripts\Activate
```

4) Installer les dependances :

```bash
pip install -r requirements.txt
```

## Exécution

### 1. Lancer un ou plusieurs workers (Consumer)

Dans un ou plusieurs terminaux (environnement virtuel activé) :

```bash
python worker.py
```

Chaque terminal représente un **worker** qui consomme les messages de la queue `"task_queue"`.

### 2. Envoyer des messages

Dans un autre terminal :

```bash
python new_task.py "Tâche 1..."
python new_task.py "Tâche 2....."
python new_task.py "Tâche 3.."
```

Le nombre de points (`.`) simule la durée de traitement (ex: 3 points → 3 secondes).


---
Tutoriel officiel RabbitMQ @
📚 [https://www.rabbitmq.com/tutorials/tutorial-two-python.html](https://www.rabbitmq.com/tutorials/tutorial-two-python.html)

