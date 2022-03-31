The purpose of the project is to read data from files pushed in directories specified in configuration file, files handled are of different type, .txt, .xml, .json.
Files format also are defined by schema pushed in config directory, each direcotry has its file format and a bloc data to extracte from.
a validation file is done by validator, also data to extracte is done by delimitor config file and service delimitor.
After validate file and extracte data, the data is transmited to a Kafka producer component in order to put it in Kafka service under a specified topic.
Kafka settings are defined in configuration file, the configuration is used to create the Kafka producer.

We can have multiple directories, the solution is java multi-threading solution, implemented with sprint-boot and java 8.