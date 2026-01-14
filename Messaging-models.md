# Point-to-Point model:

![Point-to-Point model](https://github.com/user-attachments/assets/58b1d3b3-05eb-40d9-89b7-58af4a5257d9)

***

# Publish-Subscribe model:

The Publish-Subscribe (Pub/Sub) model is an asynchronous messaging pattern where publishers send messages (events) to a central broker (or event bus) without knowing the recipients, categorizing them by topic, while subscribers register interest in specific topics and receive relevant messages from the broker.

### Key components:

* **Publisher**: An application or service that creates and sends messages (events) to a topic.

* **Subscribe**r: An application or service that listens for and consumes messages from specific topics.

* **Topic / Channel**: A named category or channel where publishers send messages and subscribers listen for them (e.g., "new_orders," "weather_alerts").

* **Message broker / Event bus**: The intermediary system that receives messages from publishers and routes them to the correct subscribers.

* **Message**: The data or event being transmitted.

### How it works:

* **Subscription**: Subscribers connect to the message broker and subscribe to the topics they are interested in.

* **Publishing**: A publisher sends a message to a specific topic on the broker, without knowing which (if any) subscribers are listening.

* **Routing**: The broker receives the message and delivers a copy to all subscribers that have registered for that topic.

* **Consumption**: Subscribers process the message independently. 

![publish-subscribe](https://github.com/user-attachments/assets/22bbfb31-3e5e-4081-8fe6-55f04e774cf8)

![image6](https://github.com/user-attachments/assets/cb82418e-e10f-4fcd-8da7-e8db2b56f1f7)

![image5](https://github.com/user-attachments/assets/9d00e9a0-3a80-4066-90ca-eb15905f902d)


