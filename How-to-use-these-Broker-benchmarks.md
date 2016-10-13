#Benchmark all Brokers without serialization

1. follow step 1 of every benchmark explanation below.
2. clone all benchmark projects to your local machine
3. import all projects to your IDE (e.g. I used eclipse)
4. if you just want to benchmark all brokers add the "Message_Processor" to every client Projects build path.
5- Look at the configuration Part on this projects wiki page to configure every broker to get comparable measurements.
6. Now you can start the first broker, run its related receiver.java and then run the sender.java in the same client project. 
7. Repeat this procedure for every message broker.
8. If you have some ideas or find some issues or probably terrible source code, let me know.
