# Install Tiledesk with Kubernetes and Helm

[Tiledesk](https://www.tiledesk.com/) is an open source live chat platform.

I moduli a pagamento (per esempio Queues) non sono nel chart di default. Si aggiungono come subchart, rileggono la ConfigMap di questa installazione e per le immagini private serve il secret `tiledesk-enterprise-image-secret`. La guida è in [README-MODULI-PRIVATI.md](./README-MODULI-PRIVATI.md).

## Introduction

This chart bootstraps a Tiledesk deployment on a [Kubernetes](http://kubernetes.io) cluster using the [Helm](https://helm.sh) package manager.

## Prerequisites

- Kubernetes 1.14+
- Helm 3.2+
- A Kubernetes Cluster. This guide is tested with: Minikube with [Ingress plugin enabled](https://kubernetes.io/docs/tasks/access-application-cluster/ingress-minikube/#enable-the-ingress-controller) (This [Minkube Tiledesk Guide](./docs/MINIKUBE.md) can be helpful) and Google Kubernetes Engine (GKE)


## Cluster Requirements

To install the Tiledesk chart, you need an existing Kubernetes cluster. The figures below are the `resources.requests` set in `values.yaml` for the base chart: the CPU and memory Kubernetes reserves for one replica. Dashboard, design studio, Ionic and the web widget ship with an empty `resources` block, so they have no reserved minimum.

| Component | Values key | In the base chart | CPU request | Memory request |
| --- | --- | --- | --- | --- |
| server | `server` | yes | 1 | 1Gi |
| server worker | `serverworker` | yes | 0.1 | 256Mi |
| chatbot | `chatbot` | off by default (`chatbot.enabled: false`) | 0.2 | 128Mi |
| dashboard | `dashboard` | yes | — | — |
| design studio | `cds` | yes | — | — |
| design studio v3 | `cds_v3` | yes | 0.1 | 16Mi |
| chat (Ionic) | `ionic` | yes | — | — |
| web widget | `webwidget` | yes | — | — |
| chat21 HTTP server | `c21httpsrv` | yes | 0.5 | 256Mi |
| chat21 server | `c21srv` | yes | 0.5 | 128Mi |
| backend LLM, train | `backendllm_train` | yes | 1 | 4Gi |
| backend LLM, qa | `backendllm_qa` | yes | 0.5 | 2Gi |
| MongoDB | `mongodb` | yes | 0.25 | 512Mi |
| RabbitMQ | `rabbitmq` | yes | 1 | 4Gi |
| Redis | `redis.master` | yes | 0.1 | 4Gi |
| Qdrant | `qdrant` | yes | 1 | 512Mi |

The components that declare a request reserve about 6 CPU and 16.6Gi of memory for one replica each, chatbot excluded. Backend LLM train, RabbitMQ and Redis account for most of the memory.

The chart requests an 8Gi volume for MongoDB and a 10Gi volume for Qdrant. A production database needs a larger MongoDB volume.

Paid modules such as Queues are not part of this list. See [README-MODULI-PRIVATI.md](./README-MODULI-PRIVATI.md).

## Adding repo

```console
helm repo add tiledesk https://tiledesk.github.io/tiledesk/helm/releases
```

## Installing the Chart

To install the chart with the release name `my-tiledesk`:

```console
helm install my-tiledesk tiledesk/tiledesk
```

 **PAY-ATTENTION: helm release-name must contains 'tiledesk' word as suffix or prefix (e.g. *my-tiledesk*)**

The command deploys Tiledesk on the Kubernetes cluster in the default namespace. 

# Open the dashboard
Open the browser at http://<YOUR_INGRESS_IP>*/dashboard/* (ATTENTION the final slash is required) and signin as admin with :

* email: admin@tiledesk.com
* password: superadmin

You can get the Ingress Ip from the Address column running ```kubectl get ingress my-tiledesk-proxy-nginx```

# Accessing Logs
This section describes how to get logs from the running containers.

1. Get the name of the pod which you want to get the logs of with: ```kubectl get pods```
If namespace is used run : ```kubectl --namespace <your namespace> get pods ```
The output should be similar to this
```
NAME                                                  READY   STATUS    RESTARTS   AGE
nginx-ingress-controller-5c798c9ffc-t5wmb             1/1     Running   0          50d
nginx-ingress-default-backend-7db6cc5bf-qgdtb         1/1     Running   0          50d
tiledesk-helm-1593793077-dashboard-6f4654c465-f566q   1/1     Running   0          51d
tiledesk-helm-1593793077-ionic-56b474d986-jgqsl       1/1     Running   0          51d
tiledesk-helm-1593793077-mongodb-6d4fdf5965-kbcdg     1/1     Running   0          51d
tiledesk-helm-1593793077-server-5c4cbf75f5-v2d67      1/1     Running   0          48d
tiledesk-helm-1593793077-webwidget-7445fb45cc-gdpmd   1/1     Running   0          51d
```
tiledesk-helm-1593793077 is for example the name of the Tiledesk deployment.

2. To get the logs of the container run: ```kubectl --namespace <your namespace> logs -f <name of the pod>```

## Ingress

The default Tiledesk Ingress is configured whitout the hostname, so the rule applies to all inbound HTTP traffic through the IP address specified. There are other ingress hosts in the configuration but they are disabled by default. See the values.yaml file.

# Parameters
## Common Parameters

| Name                    | Description                                                       | Value                                                                        |
|-------------------------|-------------------------------------------------------------------|------------------------------------------------------------------------------|
| mongodb.enabled         | Enable MongoDB® chart                                             | true                                                                         |
| MONGODB_URI             | The mongodb connection uri for Tiledesk server                    | mongodb://{{tiledesk.fullname}}-mongodb/tiledesk                             |
| CHAT21_MONGODB_URI      | The mongodb connection uri for chat21 messaging system            | mongodb://{{tiledesk.fullname}}-mongodb/chat21                               |
| WEB_CLICK_ACTION        | The Web click action url for web push notification                |                                                                              |
| EMAIL_ENABLED           | Enable email module                                               | false                                                                        |
| EMAIL_HOST              | The smtp email host                                               |                                                                              |
| EMAIL_USERNAME          | The smtp email username                                           |                                                                              |
| EMAIL_PASSWORD          | The smtp email password                                           |                                                                              |
| EMAIL_FROM_ADDRESS      | The smtp email from address                                       |                                                                              |
| EMAIL_BASEURL           | The dashboard base url used by email template                     | http://console.tiledesk.local/dashboard                                      |
| CACHE_ENABLED           | Enable the redis cache module                                     | true                                                                         |
| SUPER_PASSWORD          | Specify the Super Admin password                                  | superadmin                                                                   |
| CLOUDAMQP_URL           | The Rabbit MQ connection string                                   | amqp://{{QUEUE_CREDENTIAL}}@{{tiledesk.fullname}}-rabbitmq:5672?heartbeat=60 |
| server.enabled          | Deploy the Tiledesk API                                              | true                                                                         |
| server.resources.requests | CPU and memory reserved for the API                              | cpu: 1, memory: 1Gi                                                          |
| serverworker.enabled    | Deploy the Tiledesk server worker                                 | true                                                                         |
| serverworker.resources.requests | CPU and memory reserved for the server worker              | cpu: 0.1, memory: 256Mi                                                      |
| chatbot.enabled         | Deploy the flow engine. Off in the base chart                     | false                                                                        |
| chatbot.resources.requests | CPU and memory reserved when the chatbot is enabled            | cpu: 0.2, memory: 128Mi                                                      |
| dashboard.resources     | Dashboard pod resources. Empty: no request is set                 | {}                                                                           |
| cds.enabled             | Deploy design studio                                               | true                                                                         |
| cds.resources           | Design studio pod resources. Empty: no request is set             | {}                                                                           |
| cds_v3.enabled          | Deploy design studio v3                                            | true                                                                         |
| cds_v3.resources.requests | CPU and memory reserved for design studio v3                    | cpu: 0.1, memory: 16Mi                                                       |
| ionic.resources         | Ionic chat pod resources. Empty: no request is set                | {}                                                                           |
| webwidget.resources     | Web widget pod resources. Empty: no request is set                | {}                                                                           |
| c21httpsrv.resources.requests | CPU and memory reserved for the Chat21 HTTP server          | cpu: 0.5, memory: 256Mi                                                      |
| c21srv.resources.requests | CPU and memory reserved for the Chat21 server                    | cpu: 0.5, memory: 128Mi                                                      |
| backendllm_train.enabled | Deploy the knowledge-base training workload                      | true                                                                         |
| backendllm_train.resources.requests | CPU and memory reserved for LLM train               | cpu: 1, memory: 4Gi                                                          |
| backendllm_qa.enabled   | Deploy the knowledge-base query workload                          | true                                                                         |
| backendllm_qa.resources.requests | CPU and memory reserved for LLM qa                        | cpu: 0.5, memory: 2Gi                                                        |
| mongodb.resources.requests | CPU and memory reserved for the MongoDB subchart               | cpu: 0.25, memory: 512Mi                                                     |
| rabbitmq.enabled        | Deploy the RabbitMQ subchart                                      | true                                                                         |
| rabbitmq.resources.requests | CPU and memory reserved for RabbitMQ                          | cpu: 1, memory: 4Gi                                                          |
| redis.master.resources.requests | CPU and memory reserved for Redis                          | cpu: 0.1, memory: 4Gi                                                        |
| qdrant.enabled          | Deploy the Qdrant subchart                                        | true                                                                         |
| qdrant.resources.requests | CPU and memory reserved for Qdrant                              | cpu: 1, memory: 512Mi                                                        |
| ingress.enabled         | Set to true to enable ingress record generation                   | true                                                                         |
| server.image.repository | Tiledesk server image repository                                  | tiledesk/tiledesk-server                                                     |
| server.image.tag        | Tiledesk server image tag                                         | 3.5.9                                                                        |

# Other configurations (Optional)

## Create an nginx Ingress controller
If your cluster doesn't have a built-in nginx ingress controller (ex. GKE) you must mannually deploy it with :

```console
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx/
helm install ingress-nginx ingress-nginx/ingress-nginx
```

More info here: https://kubernetes.github.io/ingress-nginx/deploy/#using-helm



## Configure a Custom Domain

You can configure the Custom Domain passing the Ingress parameters inline without modifing the value.yaml file for the hosts as follow:

```console
helm upgrade --recreate-pods my-tiledesk tiledesk/tiledesk --set EXTERNAL_BASE_URL=http://console.YOUR_CUSTOM_DOMAIN --set ingress.hosts.hostconsole.enabled=true --set ingress.hosts.hostconsole.name=console.YOUR_CUSTOM_DOMAIN
```
Remember to create a DNS entry for your "console.YOUR_CUSTOM_DOMAIN" domain or add it to your /etc/hosts file (just for local testing).

If you want you can disable the first ingress host "all inbound HTTP traffic through the IP address" adding : ```--set ingress.hosts.hostip.enabled=false```. So you only have to log in using the domain name and not the ip.

Add ```--recreate-pods``` option to the above command if you want to be sure all the pods are restarted with the new values.

Complete example with console.tiledesk.local domain:

```console
helm upgrade --recreate-pods my-tiledesk tiledesk/tiledesk --set EXTERNAL_BASE_URL=http://console.tiledesk.local --set ingress.hosts.hostconsole.enabled=true --set ingress.hosts.hostconsole.name=console.tiledesk.local --set ingress.hosts.hostip.enabled=false
```

## Configure TLS

See [here](https://github.com/Tiledesk/tiledesk-deployment/blob/master/helm/docs/tls.md) how to configure TLS certificate for the Tiledesk installation. 


## Push Notifications

Push notifications are available only with a configured TLS certificate.


# Useful instructions

## Upgrade the Chart


To upgrade the `my-tiledesk` deployment:

```console
helm upgrade --recreate-pods my-tiledesk tiledesk/tiledesk
```
##  Passing inline environment variables

To install the `my-tiledesk` deployment passing the parameters inline without modifing the value.yaml you can for example :

```console
helm install my-tiledesk tiledesk/tiledesk --set EMAIL_ENABLED=true --set EMAIL_HOST=YOUR_EMAIL_HOST 
```

## Security

You can also set your own jwt secret key to sign mqtt tokens into Tiledesk system to communicate with RABBITMQ over AMQP and MQTT protocols.

Steps to configure your own secret are:
- First of all, download *[tdchatserver](https://github.com/chat21/tdchatserver)* chat21 git project or use:
```
git repo clone tdchatserver
```
- Follow the instructions into README file in the same repo and take note to:
    - JWT_RABBIT_SECRET value (choose by you)
    - OBSERVER TOKEN, CHAT21 HTTP SERVER TOKEN and RABBIT ADMIN (WEB CONSOLE) TOKEN values generated after repo is launched

- Replace the following variables with the created ones:
    - **CHAT21_JWT_SECRET** --> JWT_RABBIT_SECRET
    - **CHAT21_ADMIN_TOKEN** --> 'ignored:' + CHAT21 HTTP SERVER TOKEN
    - **QUEUE_CREDENTIAL** --> 'ignored:' + CHAT21 HTTP SERVER TOKEN
    - **CHAT21_SRV_RABBITMQ_CREDENTIAL** --> 'ignored:' + OBSERVER TOKEN
    - **JWT_KEY** --> JWT_RABBIT_SECRET 
    - **CHAT21_HTTPSRV_RABBITMQ_CREDENTIAL** --> 'ignored:' + CHAT21 HTTP SERVER TOKEN
    - **<<"value">>** into rabbitmq.advancedConfiguration --> JWT_RABBIT_SECRET
    
- Upgrade the `my-tiledesk` deployment:

```console
helm upgrade --recreate-pods my-tiledesk tiledesk/tiledesk
```
## Access to RabbitMQ console

user: admin
password: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJqdGkiOiJhOWI5ZTY1OS03NTMwLTQ5MGEtYTE4Ni02NjFiNmU0ZmMyOTciLCJzdWIiOiJhZG1pbiIsInNjb3BlIjpbInJhYmJpdG1xLnJlYWQ6Ki8qLyoiLCJyYWJiaXRtcS53cml0ZToqLyovKiIsInJhYmJpdG1xLnRhZzphZG1pbmlzdHJhdG9yIiwicmFiYml0bXEuY29uZmlndXJlOiovKi8qIl0sImNsaWVudF9pZCI6ImFkbWluIiwiY2lkIjoiYWRtaW4iLCJhenAiOiJhZG1pbiIsInVzZXJfaWQiOiJhZG1pbiIsImFwcF9pZCI6InRpbGVjaGF0IiwiaWF0IjoxNzQ3MTQ5MTQyLCJleHAiOjIwNTgxODkxNDIsImF1ZCI6WyJyYWJiaXRtcSIsImFkbWluIl0sImtpZCI6InRpbGVkZXNrLWtleSIsInRpbGVkZXNrX2FwaV9yb2xlcyI6InVzZXIifQ.kMtJghcf1Tbm1j5hTnrPhp8iYhNkwITJ6ezokutL4Jo


## Uninstalling the Chart

To uninstall/delete the `my-tiledesk` deployment:

```console
helm delete my-tiledesk
```

The command removes all the Kubernetes components associated with the chart and deletes the release.

