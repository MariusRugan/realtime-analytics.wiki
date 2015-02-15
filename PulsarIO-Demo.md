PulsarIODemo demonstrates the visualization solution for data analyzing. 

### PulsarIODemo components  
1. [MetricService](https://github.com/pulsarIO/realtime-analytics/tree/master/Demo/metricservice)
2. [MetricUI](https://github.com/pulsarIO/realtime-analytics/tree/master/Demo/metricUI)
3. [TwitterSample](https://github.com/pulsarIO/realtime-analytics/tree/master/twittersample)

### How to run the PulsarIODemo
**Pre-Request:**
* Make sure you've followed [GetStarted](./Get-Started) and all the components are running in the pipeline  
* Please create an Twitter account before running the below docker if you don't have one

**Approach 1 : Run demo through docker hub**  

    echo '>>> Start demo'
    sudo docker run -d -p 0.0.0.0:8009:9999 --link zkserver:zkserver --link mongoserver:mongoserver -e TWITTER4J_OAUTH_CONSUMERKEY={Your Twitter ConsumerKey} -e TWITTER4J_OAUTH_CONSUMERSECRET={Your Twitter ConsumerSecret}  -e TWITTER4J_OAUTH_ACCESSTOKEN={Your Twitter AccessToken}  -e TWITTER4J_OAUTH_ACCESSTOKENSECRET={Your Twitter AccessTokenSecret} -t pulsar/twitter
    sleep 5
    sudo docker run -d -p 0.0.0.0:8006:9999 -p 0.0.0.0:8083:8083 --name metricservice --link zkserver:zkserver --link mongoserver:mongoserver --link cassandraserver:cassandraserver -t "pulsar/mservice"
    sleep 5
    sudo docker run -d -p 0.0.0.0:8007:9999 -p 0.0.0.0:8088:8088 --link zkserver:zkserver --link mongoserver:mongoserver --link metricservice:metricservice --link metriccalculator:metriccalculator -t "pulsar/ui"
    sleep 5

**Approach 2 : Self build**  
* Maven build in [Demo](https://github.com/pulsarIO/realtime-analytics/tree/master/Demo) and [TwitterSample](https://github.com/pulsarIO/realtime-analytics/tree/master/twittersample)  
* Dockerization  
  In [metricservice](https://github.com/pulsarIO/realtime-analytics/tree/master/Demo/metricservice)  

      docker build -t pulsar/mservice .  

  In [metricUI](https://github.com/pulsarIO/realtime-analytics/tree/master/Demo/metricUI)  

      docker build -t pulsar/ui .  

  In [twittersample](https://github.com/pulsarIO/realtime-analytics/tree/master/twittersample)  

      docker build -t pulsar/twitter .  
  
* Run docker  

      sudo docker run -d -p 0.0.0.0:8009:9999 --link zkserver:zkserver --link mongoserver:mongoserver -e TWITTER4J_OAUTH_CONSUMERKEY={Your Twitter ConsumerKey} -e TWITTER4J_OAUTH_CONSUMERSECRET={Your Twitter ConsumerSecret}  -e TWITTER4J_OAUTH_ACCESSTOKEN={Your Twitter AccessToken}  -e TWITTER4J_OAUTH_ACCESSTOKENSECRET={Your Twitter AccessTokenSecret} -t pulsar/twitter  

      sudo docker run -d -p 0.0.0.0:8006:9999 -p 0.0.0.0:8083:8083 --name metricservice --link zkserver:zkserver --link mongoserver:mongoserver --link cassandraserver:cassandraserver -t "pulsar/mservice"  

      sudo docker run -d -p 0.0.0.0:8007:9999 -p 0.0.0.0:8088:8088 --link zkserver:zkserver --link mongoserver:mongoserver --link metricservice:metricservice --link metriccalculator:metriccalculator -t "pulsar/ui"


* Visit the tool  
   http://host:8088

### Data Feeding
We have some demo data feed into the pipeline and MetricCalculator does the aggregation and persistent the metrics into Cassandra.  
1. In collector application, there is one processor push mocked PulsarRawEvent into pipeline and go through collector->sessionization->distributor->MetricCalculator  
   Pause traffic: http://HOST:8002/Event/Processor/EventGenerator/?pause  
   Start traffic: http://HOST:8002/Event/Processor/EventGenerator/?start  
2. In TwitterSample application, it will listen on the twitter messages and push the data into MetricCalculator directly. 

### Report
1. Realtime tab  
   MetricCalculator does the run-time aggregation on several metrics with 10s interval and broadcast the metric data to MertricUI through Jetstream message. And then MertricUI aggregates on the metrics in its Esper again in 10s interval then broadcast the metrics to browser via websocket channel.   

   MetricList you can refer to the EPL statement: http://HOST:8005/Event/Processor/MCEPL?$format=xml  
   MC_Metric  
   PulsarDeviceCount  
   PulsarOsCount  
   PulsarBrowserCount  
   PulsarTopCountryCount

2. Batch tab  
   MetricCalculator does the run-time aggregation on several metrics within a longer window(5 min), aggregation result are stored to a metric store and it's Cassandra. MertricUI will pull the metrics from Cassandra through
MetricService. It supports drill down queries and also draw graphs on historical data.

3. Twitter Feed tab  
   MetricCalculator doing the run time aggregation on several metric with 10s interval. The metric flow is the same as the Realtime tab.

   MetricList you can refer to the EPL statement: http://HOST:8005/Event/Processor/MCEPL?$format=xml  
   TwitterTopCountryCount  
   TwitterTopLangCount  
   TwitterTopHashTagCount  
   TwitterEventCount
