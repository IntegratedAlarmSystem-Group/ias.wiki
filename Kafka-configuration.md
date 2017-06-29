# Kafka framework

The ¦AS uses [kafka](https://kafka.apache.org/) for the publisher/subscriber protocol. Kafka, in turn, depends on [zookeper](https://zookeeper.apache.org/).

Kafka has been selected because it is distributed, fast, reliable and easy to scale. 
One important feature is the possibility to keep the records in the topic for a definite amount of time that matches with the life span of the monitor point values and IASIOs circulating in the core of the alarm system.

Kafka will initially be configured in the easiest possible way unless there is a immediate reason the requires to add complexity.
For that reason, we are going to run only one kafka broker.