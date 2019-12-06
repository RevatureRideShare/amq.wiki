# What Is The AMQ?
The AMQ micro-service uses RabbitMQ to send and receive messages. A AMQ allows us to send messages asynchronously to other microservices throughout our application. This is how microservices should communicate with each other, because RabbitMQ will automatically route messages to active and healthy microservices exclusively.

Routing keys:
Routing keys are used in direct exchanges to determine which micro-service will recieve a message from the queue.

Direct Exchanges:
Each direct exchange queue has a binding for the routing keys they accept.

Anonymous Queues:
All queues are anonymous, meaning that they are non-durable, exclusive, and automatically delete when their consumers disconnect.

Consumers:
A consumer is any micro-service that listens in for messages by a producer.

Producers:
A producer persists messages into a queue for a consumer to recieve.

Usage:
The AMQ Micro-service is completed and well documented, however, in the current state of the project, micro-services communicate to each other directly 
using a branching design pattern. The AMQ Micro-service is prepped and ready for implementation.

The way that microservice communication should work is that a microservice will send a Http post request to the AMQ microservice. From there, the AMQ microservice will persist the message into a queue. The body of the message should begin with the destination microservice for it to go. When the AMQ microservice sends the message into the queue, it separates the destination of the message from the message itself. The separation happens where the first "!" is located in the message. Example message: "UserService!Hello World". The destination is entered as a routing key into the convertAndSend method which persists the message into the queue, followed by the message itself. The current receiver class that exists within the AMQ microservice should be moved onto any microservice that should receive messages from the AMQ microservice. The receiver class uses a @RabbitListener annotation and so messages are automatically received by a active and healthy microservice. No call to the receiver should be necessary.

RabbitMQ messages are not stored in a server like when using Amazon SQS, they are stored in a queue object. To view messages on the queue for debugging purposes or to view any other live RabbitMQ information, install the developer plugin for Rabbit by doing the following;

# RABBITMQ WEB MANAGEMENT PLUGIN INSTALLATION
RabbitMQ runs, by default, as a Windows Service and technically you shouldn’t need to do anything else to start interacting with it. RabbitMQ comes with a web-based management plugin which is part of the installation files. To install the web plugin you just need follow the steps below:
Open an elevated command line (Run as Administrator)
Navigate to the sbin directory of the RabbitMQ Server installation directory. Example path: C:\Program Files (x86)\RabbitMQ Server\rabbitmq_server-3.3.4\sbin
Run the following command to enable the plugin rabbitmq-plugins.bat enable rabbitmq_management
Then, re-install the RabbitMQ service using the commands below:
rabbitmq-service.bat stop
rabbitmq-service.bat install
rabbitmq-service.bat start
To check if everything worked as expected, navigate to http://localhost:15672/mgmt. You will be prompted for username and password. The default credentials are:
Username: guest
Password: guest
You should now be presented with the following page:

https://cmatskas.com/content/images/2014/Jul/RabbitMQManagementPortal.png

Official RabbitMQ webpage: [RabbitMQ Site](https://www.rabbitmq.com/)
