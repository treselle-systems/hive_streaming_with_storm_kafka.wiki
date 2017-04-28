Welcome to the hive_streaming_with_storm_kafka wiki!

[Hive Streaming with Kafka and Storm with Atlas](http://www.treselle.com/wp-content/uploads/freshizer/f66f29462a722aba398c1d27c555fa70_hive_streaming_with_kafka_and_storm_with_atlas_lineage-863-430-c.jpg)

With the release of Hive 0.13.1 and HCatalog, a new Streaming API was released to support continuous data ingestion into Hive tables. This API is intended to support streaming clients like Flume or Storm to better store data in Hive, which traditionally had batch oriented storage.

In our use case, we are going to use Kafka with Storm to load streaming data into bucketed Hive table. Multiple Kafka topics produce the data to Storm that ingests the data into transactional Hive table. Data committed in a transaction is immediately available to Hive queries from other Hive clients. Apache Atlas will track the lineage of Hive transactional table, Storm (Bolt, Spout), and Kafka topic, which will help us to understand how data is ingested into the Hive table.

Visit our blog post to find more details,

[Hive Streaming with Kafka and Storm with Atlas](http://www.treselle.com/blog/hive-streaming-with-kafka-and-storm-with-atlas/)