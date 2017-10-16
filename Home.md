Monitoring Kubernetes with Datadog

Jay Hotta
/ datadog 
Published: September 15, 2015
Original Source: https://www.datadoghq.com/ja/blog/monitoring-kubernetes-datadog/ 
This will be a guest post by Increments, Inc's engineer Uchida Seike (@ spesnova)
When saying "monitoring Kubernetes" there are two meanings. One is monitoring the container group running on Kubernetes and the other is monitoring the Kubernetes cluster itself. How should we monitor the containers dynamically placed by Kubernetes and the Kubernetes cluster itself?
Monitoring Theory
Before I start talking about Kubernetes' monitoring, I would like to introduce the monitoring theory advocated by DataSog , a SaaS type monitoring service . Based on several existing theories, this is based on the experience Datadog has been monitoring various customer systems.
(As a side note, similar to Heroku's The Twelve-Factor App , The Twelve-Factor App is an application operation theory originated from the experience Heroku hosted various customers' applications.
For details, please refer to the following blog of the headquarters, and here, briefly explain the main points.
Monitoring Best Practices Learned from IT Outages - PagerDuty
Monitoring 101: Collecting the right data
Monitoring 101: Alerting on what matters - Datadog
Monitoring 101: Investigating performance issues
Collecting the right data
In this theory, we collect the following three kinds of data.

Work metrics

First of all, when you return to what to monitor, you can see that you want to know if your system works normally. Then, how do you know "whether your system works normally?"
For example, in general Web applications, it means that there is sufficient throughput, the error rate is low, and the response time is short. These "metrics indicating the degree to which my system works normally" are called Work metrics.
Resource metrics

Work metrics is effective for knowing if my system works normally, but if you are not normal you can not know what is causing the problem. For example, even if you just look at the throughput of the web application is declining, you do not know what is the cause. In that case, look at the "resource" that the application uses. It can be said that it depends. Common web applications use machine resources such as CPU and memory, and also use databases. Bottlenecks become apparent by looking at usage of dependent resources. Such remitrix is ​​called resource metrics.
Events

Even if you see only Resource metrics, there are things you do not understand. For example, if you look at the graph of CPU utilization and think that "Why CPU utilization is falling from this timing?" Just watching the graph will not know the cause. Events is effective in such cases. If there is an event "server scale" or "deployment (code change)" before the timing when there is a change in the graph, it is understood that there is a cause for it.
(I think that various logs can be regarded as event data in monitoring)
Alert on actionable work metrics

Alerts only for metrics that can act when an alert comes up.
Work metrics "Indicates whether my system works normally". Therefore, if there is an abnormality in the value of work metrics, it should be alerted as some correspondence is necessary.
On the other hand, basically you should not issue alerts for resource metrics. For example, even if there is an alert that the memory usage rate of an application exceeds 80%, something can not be dealt with. Whether the memory usage rate 80% is a problem or not depends on whether or not the application is affected.
Investigating recursively

As explained so far, when investigating when there is a problem, we will start looking at work metrics and look at resources metrics and events next. Since some resources metrics also use something resources, investigations are done recursively. Suppose, for example, there is a problem with the throughput of a Web application that uses a database. For a Web application, a database can be regarded as one resource. And since the database also uses resources such as CPU and memory, it is an image that drills down like application throughput, database query latency, CPU and memory.
Monitoring Containers
"Monitoring of Kubernetes" includes "monitoring of containers that run on Kubernetes" and "monitoring of Kubernetes clusters themselves". Let's consider "Monitoring containers moving on Kubernetes" first, based on Datadog's monitoring theory.
Collecting
In the container world, how to gather data is different from when server / VM.
Collecting in Servers / DC

In the era when there was no cloud, it was a mechanism to hard-code the server to be monitored in the configuration file. Therefore, it was necessary to rewrite the setting file every time adding a server, but since the number of physical machines did not change so frequently, it did not become a problem to that.
Collecting in VMs / Cloud

When clouds and VMs appeared, the number of servers increased and decreased significantly. Therefore, it became impossible to operate with the mechanism that rewrites the setting file every time the server increases or decreases.

The concept of Auto registration & de-registration and role based aggregation came out there. It is no longer necessary for the monitoring client (agent) to automatically revoke its instance on the server to be monitored at the time of creation of its own instance, and automatically delete it at the time of deletion, thereby eliminating the need to rewrite the setting file every time the scale is reached (Auto registration & de -registration).
In addition, by handling servers collectively as roles, it became possible to see servers as server groups, such as application server groups and cache server groups, instead of seeing one server at a time. For example, if you have a server with the "app" role, you monitor what the application is for whatever server name it is. The same applies to visualization of metrics. (role based aggregation).
Collecting in Containers

In the container world, putting monitored applications and monitoring agents in the same container is not recommended. Therefore, we need to prepare a container specialized for monitoring . Furthermore, using a container management system called a scheduler such as Kubernetes, Swarm, ECS, we do not know which hosts the container will be deployed anymore .
To cope with this situation, you can do it in one of the following ways.
Pattern 1: Agent as side-cars container

Instead of putting the monitored application and the monitoring agent in the same container, place the application container and the monitoring container together. Kubernetes makes it easy by virtue of the Pod concept. (You can do the same thing with Swarm and ECS) Include application container and monitoring container in one Pod.
Pattern 2: Agent with Service Discovery

As with Server / VM, install monitoring agents on each host machine one by one. (To be precise, put one monitoring container on each host machine)

Since the monitoring agent is not informed in advance what kind of container is running on the host, listen to Docker or Kubernetes and have the container tell the container on its own host.
Side-cars vs Service Discovery
Pattern
Pros
Cons
Side-cars
Simple
Bad Efficiency
Service Discovery
Good Efficiency
Not simple
The Side-cars pattern and Service Discovery pattern are in the game.
The Side-cars pattern can be deployed by grouping the monitoring target container and the container dedicated to monitoring without considering the difficulty, and while it is simple, on the other hand, there are several monitoring-dedicated containers on one host. Furthermore, it is inefficient because it is necessary to write to the Pod manifest every time a new container is deployed to the container dedicated to monitoring.
The Service Discovery pattern has only one monitoring-dedicated container for each host, which is efficient in terms of machine resources. In addition, it is strong in adding new containers if it is set in many cases to use monitoring setting more often. On the other hand, it is necessary to acquire a list of containers from Docker / Kubernetes API and dynamically create monitoring settings, which is not a simple mechanism.
Native Solution
Now that I have an overview of how to collect data in the container world, I will move on to concretely talk about how to prepare the monitoring environment. I'd like to talk about Datadog, but first I will summarize the monitoring environment of Kubernetes native. (I can tell later why I start with the native story)

Kubernetes Explain the flow of how native methods collect data.
CAdvisor gathers the basic metrics (CPU, Mem, Disk, Network) of all containers on each node
Kubelet of each node acquires monitoring data from cAdvisor on the same host
Heapster collects monitoring data from each kubelet
Heapster throws data to the storage back end (currently Influx DB)
Influx DB persists data you receive
Grafana visualizes based on persistent data in Influx DB
kubedash visualizes based on data that Heapster has in the short term
cAdvisor
cAdvisor monitors all containers on the host where it is. By default, it collects basic resource metrics of containers such as CPU, Mem, DiskIO, and NetworkIO. Usually it runs as a container, but in the Kubernetes environment it is built into kubelet's binary. By default, you can get metrics from cAdvisor by accessing port 4194.
The API document is as follows:
cadvisor / api.md at master · google / cadvisor
Collecting custom metrics
In addition to the basic metrics such as CPU and memory, a little more configuration is required if you want to collect custom metrics such as nginx's request count, Redis cache hit ratio, Elasticsearch query latency.

To collect custom metrics about your application, use the Prometheus client library so that the application itself will return Prometheus metrics. In other words, prepare an endpoint for acquiring metrics in the application container.
Client libraries | Prometheus
To collect custom metrics on Third-Party applications (such as Redis, for example), Prometheus arranges an agent called exporter in a side-cars pattern. Prometheus exporter gathers custom metrics of Third-Party application (eg redis cache hit ratio, etc.) and creates an endpoint that returns Prometheus metrics.
Exporters and integrations | Prometheus
To cAdvisor add the setting to go to the endpoint for the custom metric prepared above.
This will allow you to gather custom metrics.
(As of June 20, 2016, custom metrics in cAdvisor is alpha support.)
Prometheus
Some people may have thought of "why" suddenly Prometheus came out of the custom metrics. Prometheus is an OSS monitoring tool developed by SoundCloud. It is inspired by Google's internal monitoring system Borgmon (developed by former Google SREs), and it is also an official component of Kubernetes' current development agency CNCF.
Docker, CoreOS, Digital Ocean use it internally as it is famous.
Kubernetes and cAdvisor support Prometheus natively, /metricsand accessing the endpoint of each API returns Prometheus metrics.
It is almost a good image of one of Kubernetes's native monitoring tools.
Monitoring with Datadog
Finally the main subject. How will Datadog describe the contents explained in the part of native monitoring?
Why Datadog?
I think that there are people who want to listen first why there are various choices in Datadog. I pick up what I think is important for Kubernetes' monitoring, especially for various reasons.
Docker, Kubernetes and etcd integration
Long Data retention and high resolution
Events timeline
Query based monitoring
Docker, Kubernetes and etcd integration
Naturally, there are Docker, Kubernetes and etcd integration.
Long Data retention and high resolution
In the case of retention period of time series data Rather than just looking at periods, you should also pay attention to "rollup" policy. For example, if you keep keeping the data every minute for a while, it becomes a huge amount of data, so in the time series database it is structured as "rollup" It has become.
Meanwhile Datadog keeps it for 13 months without rolling up.
Retention as to how long it will hold the data, how much "resolution" to hold the data will be called resolution.
Events timeline
When it comes to the Kubernetes environment, various things such as scheduling, autoscale, auto healing, and job execution like cron are done automatically, so there is a possibility that it will be unknown what happened. I think Kubernetes' various events can be seen on the timeline in the operation of Kubernetes.
Acquisition of events of Kubernetes seems to be released soon as pull requests to dd-agent are merged.
Query based monitoring
Containers are dynamically placed in the Kubernetes environment. Under these circumstances, the host information is abstracted and has little meaning. Logical groups such as replicaSet, namespace, and labels are more important than hosts. So it is not necessary to see it only in one dimension such as 'container image', but it needs to be seen in multidimensional such as replicaSet, namespace, labels, cluster, region. This is a concept that further developed the "Role based aggregation" which we spoke on monitoring in the world of VM / Cloud.
When actually kubectlpod list is produced, I think that it filters with rc, namespace, label. It is nice to be able to use it also for monitoring. For example, what is the number of Pods under this namespace, and what is the average memory usage of Pod with a label attached?
Monitoring that handles data diversely using such queries is called query based monitoring , and how to hold data that includes multiple meta information in one data point is called Multi dimension data model .
And Datadog 's Query based monitoring concept (tags) perfectly matches Kubernetes labels and namespace concepts.
Supplementally, this Multi dimension data model and Query based monitoring are not only for Datadog, but also for Sysdig Cloud, Prometheus, Heapster. Especially it is regarded as considerable importance in Prometheus. (Borg, the predecessor of Kubernetes, has a labels concept and it is natural that it is Borgmon inspired Prometheus who was monitoring it)
How to setup?

Datadog officially has a container version agent, dd-agent image, and takes the latter approach in the side-cars pattern, Service Discovery pattern shown earlier. Since I want to place one for each node, I use DaemonSets of Kubernetes .
DaemonSets of Kubernetes is a mechanism for placing pods on all nodes or nodes meeting specific conditions. Pods are automatically placed on newly added nodes, and conversely, when a certain node is deleted, the Pod above it is also deleted.
The following is an example of DaemonSet
yaml
apiVersion: extensions/v1beta1
kind: DaemonSet
metadata:
  name: dd-agent
spec:
  template:
    metadata:
      labels:
        app: dd-agent
      name: dd-agent
    spec:
      containers:
      - image: datadog/docker-dd-agent:kubernetes
        imagePullPolicy: Always
        name: dd-agent
        ports:
          - containerPort: 8125
            name: dogstatsdport
        env:
          - name: API_KEY
            value: "xxxxxxxxxxxxxxxxxxxxxxxxxxx"
        volumeMounts:
          - name: dockersocket
            mountPath: /var/run/docker.sock
          - name: procdir
            mountPath: /host/proc
            readOnly: true
          - name: cgroups
            mountPath: /host/sys/fs/cgroup
            readOnly: true
      volumes:
        - hostPath:
            path: /var/run/docker.sock
          name: dockersocket
        - hostPath:
            path: /proc
          name: procdir
        - hostPath:
            path: /sys/fs/cgroup
          name: cgroups


In order to place it on a different namespace from the Pod to be monitored, it would be better to first create "datadog" and "ops" and namespace.
$ kubectl create -f ops.namespace.yaml
$ kubectl create -f dd-agent.ds.yaml --namespace=ops
$ kubectl get nodes --no-headers=true | wc -l
       3
$ kubectl get ds --namespace=ops
NAME        DESIRED   CURRENT   NODE-SELECTOR   AGE
dd-agent   3          3         <none>          1m


Collecting basic resource metrics

dd-agent collects basic resource metrics such as Pod's CPU, Mem, DiskIO, Network from the cAdvisor. The design philosophy that Kubernetes is pluggable is appearing, not only dd-agent but also Prometheus and Sysdig Agent take the same way to gather metrics from cAdvisor and Heapster.
It also obtains Pods list information from kubelet and gives meta information such as label and namespace of that Pod to metrics for each Pods (containers).
Collecting custom metrics
If you want to collect custom metrics also in Datadog, use the Service Discovery function released in dd-agent 5.8. The mechanism of the Service Discovery function is shown below.

The user sets a "monitoring setting template" for each Docker image in the KV store
dd-agent obtains "monitoring configuration template" from KV store
dd-agent gets pods list from kubelet
dd-agent dynamically generates a monitoring setting file based on "monitoring setting template" and pods list
dd-agent monitors endpoints that return custom metrics based on the generated monitoring configuration file
Only when "Monitoring Setting Template" exists in the image that became the source of the container becomes the monitoring target
Only the containers on the same host are monitored
It is easier to understand by concrete examples. If you want to gather custom metrics for Elasticsearch containers, first prepare a template for monitoring settings for the Elasticsearch container and put it in the KV store as a setting for the Elasticsearch image. If there is a container running on Elasticsearch image on the same host, dd - agent dynamically elastic.yamlcreates and monitors the configuration file based on the template prepared earlier .
In the KV store (etcd or consul is available), set "monitoring setting template" with the following structure
/datadog/
  check_configs/
    docker_image_0/
      - check_names: ["check_name_0"]
      - init_configs: [{init_config}]
      - instances: [{instance_config}]
    docker_image_1/
      - check_names: ["check_name_1"]
      - init_configs: [{init_config}]
      - instances: [{instance_config}]
    …
    …


The following is quay.io/spesnova/nginx-examplean example of setting a "monitoring setting template" for the image.
$ etcdctl mkdir /datadog/check_configs/nginx-example
$ etcdctl set /datadog/check_configs/nginx-example/check_names '["nginx"]'
$ etcdctl set /datadog/check_configs/nginx-example/init_configs '[{}]'
$ etcdctl set /datadog/check_configs/nginx-example/instances '[{"nginx_status_url": "http://%%host%%:%%port%%/nginx_status/", "tags": "%%tags%%"}]'


Note that the Docker image name specification repo/user/name:tagis not the nameonly one. I heard that this specification will be updated a little more.
dd-agent.ds.yamlSD_***Pass the setting for Service Discovery via the environment variable called.
yaml
        env:
          - name: API_KEY
            value: "xxxxxxxxxxxxxxxxxxxxxxxx"
          # Only "docker" is supported
          - name: SD_BACKEND
            value: "docker"
          # Specify etcd or consul
          - name: SD_CONFIG_BACKEND
            value: "etcd"
          - name: SD_BACKEND_HOST
            value: "<your-etcd-hostname>"
          - name: SD_BACKEND_PORT
            value: "<your-etcd-port>"


I think that setting to put in the KV store is easy to manage using git2consul, git2etcd, terraform.
Monitoring Cluster
Next is the story of Kubernetes cluster's own monitoring.
What are work metrics for Kubernetes?
How to measure work metrics of the Kubernetes cluster, that is, how the Kubernetes cluster works normally.
As far as I know, there are no endpoints that will return the state of the cluster. So what does Kubernetes work for? If it is a general Web application, it should return a response. In the case of Kubernetes, I think that it is to schedule containers and operate the service consisting of that container.
So at least if there are no problems with pods and services Kubernetes thinks that it is working. However, when there is something on the Pod side I can not easily distinguish whether Kubernetes is the cause of the problem is troubling.
Looking back at it, Kubernetes is made up of multiple services. Like a conventional Web application, there is an application first, it is not like a configuration that said to use machine resources and database resources. So there is no top level system.

One composition in Kubernetes is composed of using other services and being used from other services. To be precise, many services use the API as a resource, with the API server as a hub, and the API server itself uses etcd as a resource. Well then it is not so if the API server is at the top level. It is a feeling close to the hub to the last. For example, even if there is no abnormality in the API server, kube - dns - addon may not work and problems may occur with Pod.
In other words, work metrics of Kubernetes cluster is considered to be a collection of work metrics of each component making up Kubernetes.
Therefore, as monitoring of the Kuberentes cluster itself, each component making up Kubernetes is monitored.
Kubernetes Components
The components of Kubernetes are largely the following three types.
kubelet
etcd
pods in "kube-system"
Monitoring kubelet
Datadog supports kubelet monitoring, and it can monitor the following.
Alive monitoring by ping
Whether the Docker daemon is running or not
kubelet 's syncloop (kubelet is iterating over the process to bring the current state closer to the desired state)
Monitoring etcd
etcd /statscan get work metrics such as throughput, success, error, latency from the endpoint. Datadog supports etcd monitoring and uses this endpoint.
Client API Documentation
Also, there is /metricsan endpoint in etcd that returns internal metrics such as disk operation and gRPC as Prometheus metrics. Datadog /statscan acquire resource metrics which are not currently using this end point but can not be obtained from.
etcd / metrics.md at master · coreos / etcd
Monitoring pods in "kube-system"
The number of has stopped Docker container, by filtering in the namespace "kube-system", apiserverya schedulercan to monitoring whether non stop.
# query

sum:docker.containers.stopped{
  kube_namespace:kube-system
}by{kubernetescluster}


However, because Kubernetes itself is a design philosophy of auto healing, they never remain stopped. It would be better to see if the status is "crashloop" which repeats startup and startup failure more than that. Current status Datadog has not seen whether it is "crashloop" or not.
There is a componentstatus API, and it is good to prepare a custom check of Datadog that uses it.
$ kubectl get componentstatuses
NAME                 STATUS    MESSAGE              ERROR
scheduler            Healthy   ok
controller-manager   Healthy   ok
etcd-0               Healthy   {"health": "true"}
...


Monitoring apiserver
Since apiserver has a health check endpoint /healthz/ping, you can use a custom check of Datadog.
$ curl -X GET http://your-api-url/healthz/ping
OK


# conf.d/http_check.yaml

init_config:
instances:
    -    name: kube-apiserver
         url: http://apiserver-url
         timeout: 1


Also like the etcd, it /metricsreturns Prometheus metrics. API related metrics such as latency and latency of request to etcd can be acquired for each API resource. Current status Datadog does not use this end point.
Monitoring nodes
The dd-agent container also performs monitoring of the Kubernetes node by default. The contents are the same as normal host monitoring. If you only want to see Kubernetes nodes, you can filter by kubernetestags and kubernetescluster:<CLUSTER_NAMEtags.
Conclusion
There are two parts to monitoring Kubernetes: container monitoring and monitoring of the Kubernetes cluster itself. Monitoring dynamically placed containers requires the concept of Agent as side-cars container, Agent with Service Discovery, and Query based monitoring. For the monitoring of the Kubernetes cluster itself, which is a collection of small services, "summation" of monitoring of kubelet, etcd, and kubernetes components is required.
Specifically, Datadog and Prometheus are tools to realize container monitoring using Query based monitoring and Agent with Service Discovery. Datadog is a particularly powerful option, especially considering the retention period of monitoring data and the handling of event data.
I would like to expect further development of Datadog's Kubernetes support in the future.

