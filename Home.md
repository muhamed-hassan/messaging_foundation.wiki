![GVST2NgWkAAlTgG](https://github.com/user-attachments/assets/67a7588e-ea3a-4a67-8312-5e76e2277230)

![federated-queue-symmetric](https://github.com/user-attachments/assets/e651f225-d5db-408c-b2b1-6808e0c5c299)

***

# [Curriculum](https://en.wikipedia.org/wiki/Curriculum):

* What is a [message broker](https://en.wikipedia.org/wiki/Message_broker)?
  - Used for asynchronous processing 
  - Used tool is [ActiveMQ](https://en.wikipedia.org/wiki/Apache_ActiveMQ)

* What are the messaging models?
  - [Point-to-Point model](https://github.com/muhamed-hassan/messaging_foundation/wiki/Messaging-models#point-to-point-model)
    - implemented as a queue 
      - **1 producer** (deployed on a separate machine as a part of an app) **`->`** **1 queue** (installed on a separate machine as a part of a message broker capabilities) **`->`** **1 consumer** (deployed on a separate machine as a part of an app)
  - [Publish-Subscribe model](https://github.com/muhamed-hassan/messaging_foundation/wiki/Messaging-models#publish-subscribe-model)
    - implemented as a topic
      - **1 publisher** (deployed on a separate machine as a part of an app) **`->`** **1 topic** (installed on a separate machine as a part of a message broker capabilities) **`->`** **m subscriber(s)** (can be deployed on multiple machines as a part of an app based on business need)

* What is the [JMS](https://en.wikipedia.org/wiki/Jakarta_Messaging)?

***

# Examples:

* [Queue usage example](https://github.com/muhamed-hassan/messaging-poc-using-a-queue)

***
***

![500237565-79134173-2e0e-4f3e-83d0-a98ba06b3292](https://github.com/user-attachments/assets/9085fb35-e757-49c9-bf60-7a0927713476)
