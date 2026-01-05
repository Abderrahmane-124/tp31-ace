# TP 31 - Microservices Spring Boot avec RabbitMQ

## Aperçu
Ce TP comprend deux mini-projets exploitant RabbitMQ pour la communication asynchrone entre microservices Spring Boot.

## Pré-requis
- **JDK 17+**
- **Maven**
- **RabbitMQ** (Docker recommandé) - ports 5672 (AMQP) et 15672 (UI)
- **MySQL** (pour Mini-Projet 2) - créer la base `testdb`
- **Postman** ou curl

### Lancer RabbitMQ avec Docker
```bash
docker run -d --name rabbitmq -p 5672:5672 -p 15672:15672 rabbitmq:3-management
```
Interface RabbitMQ : http://localhost:15672 (guest/guest)

---

## Mini-Projet 1 : Messagerie JSON

### Architecture
```
REST Producer (8123) → RabbitMQ (TopicExchange) → Consumer (8223) → Console logs
```

### Lancement
```bash
# Terminal 1 - Producer
cd spring-rabbitmq-producer
mvn spring-boot:run

# Terminal 2 - Consumer
cd spring-rabbitmq-consumer
mvn spring-boot:run
```

### Test avec Postman
- **Méthode** : POST
- **URL** : `http://localhost:8123/publish`
- **Body** (JSON) :
```json
{
  "message": "je suis oussama de 2ite"
}
```
- **Réponse** : `Message Published`

### Vérification
- Console Consumer : affiche `CustomMessage(messageId=..., message=..., messageDate=...)`
- RabbitMQ UI : exchange `2ite_micro_message_exchange` et queue `2ite_micro_message_queue` visibles

---

## Mini-Projet 2 : Messagerie + MySQL

### Architecture
```
REST Producer (8081) → RabbitMQ (DirectExchange) → Consumer (8080) → MySQL (table user)
```

### Préparation MySQL
```sql
CREATE DATABASE testdb;
```

### Lancement
```bash
# Terminal 1 - Producer
cd microservices-messaging-producer
mvn spring-boot:run

# Terminal 2 - Consumer
cd microservices-messaging-consumer
mvn spring-boot:run
```

### Test avec Postman
- **Méthode** : POST
- **URL** : `http://localhost:8081/api/produce`
- **Body** (JSON) :
```json
{
  "userId": "1",
  "userName": "oussama"
}
```
- **Réponse** : `user sent: User(userId=1, userName=oussama)`

### Vérification
- Console Consumer : affiche `persisted User(...)` et `User recieved: User(...)`
- RabbitMQ UI : exchange `user.exchange` et queue `user.queue` visibles
- MySQL : table `user` alimentée avec les données envoyées

---

## Structure des Projets

```
TP 31 Microservices Spring Boot avec RabbitMQ/
├── spring-rabbitmq-producer/          # Mini-Projet 1 - Producer (port 8123)
├── spring-rabbitmq-consumer/          # Mini-Projet 1 - Consumer (port 8223)
├── microservices-messaging-producer/  # Mini-Projet 2 - Producer (port 8081)
└── microservices-messaging-consumer/  # Mini-Projet 2 - Consumer (port 8080)
```
