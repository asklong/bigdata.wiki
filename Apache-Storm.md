### 1. Which components are used for stream flow of data?  

**Topologies**
* A topology is a graph of computation. 
 
**Spout**
* A spout is a **source of streams** in a topology. 
* Generally, spouts will read tuples from an **external source** and emit them into the topology (e.g. a Kestrel queue or the Twitter API). Spouts can either be reliable or unreliable. 
* **A reliable spout** is capable of **replaying a tuple** if it failed to be processed by Storma
* an **unreliable spout** forgets about the tuple as soon as it is emitted.  

**Bolt**
* All **processing** in topologies is done in bolts. Bolts can do anything from **filtering, functions, aggregations, joins, talking to databases**, and more. 
* Bolts can also emit tuples (data messages) for **the subsequent bolts** to process. 
* Additionally, bolts are **responsible to acknowledge** the processing of tuples after they are done processing.

**Tuple**  
* The tuple is the **main data structure** in Storm.  
* A tuple is a named list of values, where each value can be any type. 
* Tuples are dynamically typed — the types of the fields do not need to be declared. 
* Storm needs to know how to serialize all the values in a tuple. By default, Storm knows how to serialize the primitive types, strings, and byte arrays. 
* If you want to use another type, you’ll need to implement and **register** a **serializer**for that type.    
> public class DataBean implements Serializable {

>     private static final long serialVersionUID = 1L;

>     // add more properties as necessary
>     int id;
>     String word;

>     public DataBean(int id, String word) {
>         setId(id);
>         setWord(word);
>     }
>     public int getId() {
>         return id;
>     }
>     public void setId(int id) {
>         this.id = id;
>     }
>     public String getWord() {
>         return word;
>     }
>     public void setWord(String word) {
>         this.word = word;
>     }
> }

> Config stormConfig = new Config();  
> stormConfig.registerSerialization(DataBean.class);  
> // more stuff  
> StormSubmitter.submitTopology("MyTopologyName", stormConfig, builder.createTopology());
[how to use tuple](http://stackoverflow.com/questions/32053795/how-to-use-apache-storm-tuple)
### 2. What is the use of Zookeeper in Storm?
* Storm uses Zookeeper for coordinating the cluster.
### 3. When do you call the cleanup method?
* The cleanup method is called when a Bolt is being shutdown and should cleanup any resources that were opened.  
* There’s no guarantee that this method will be called on the cluster: For instance, if the machine the task is running on blows up, there’s no way to invoke the method.
### 4. Tuple fully processed.
* Storm considers a tuple coming off a spout “fully processed” when the tuple tree has been exhausted and every message in the tree has been processed. 
* A tuple is considered failed when its tree of messages fails to be fully processed within a specified timeout.    
* This timeout can be configured on a topology-specific basis using the Config.TOPOLOGY_MESSAGE_TIMEOUT_SECS configuration and defaults to 30 seconds.
[Guaranteeing Message Processing](http://storm.apache.org/releases/1.1.0/Guaranteeing-message-processing.html)
