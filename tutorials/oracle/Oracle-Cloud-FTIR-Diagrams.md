# Oracle Cloud FTIR Diagrams

## Logical Diagram

![Oracle Cloud FTIR Logical Diagram](https://raw.githubusercontent.com/RastonLab/.github/main/wiki-images/oracle-cloud-ftir-diagrams/oke-logical-overview.png)

- Internet

  > The open web! No additional information needed.

- Ingress Controller

  > An ingress controller is a specialized load balancer for Kubernetes. These controllers help assist and remedy issues around network traffic incoming to an application. Ingress controllers primarily accept incoming traffic and distribute it to pods (containers) ([link](https://www.nginx.com/resources/glossary/kubernetes-ingress-controller/)).

- HPA

  > Horizontal Pod Autoscaling is a function of Kubernetes that allows for automatic resource scaling to match user demand. If the load increase, more pods can be deployed. If the load decreases, less pods can be deployed ([link](https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/)).

  - FTIR App Pod

    > An instance or instances of our application running depending on user demand. The user is unaware that they may be connected to one of multiple instances of the same back-end software.

## Physical Diagram

![Oracle Cloud FTIR Physical Diagram](https://raw.githubusercontent.com/RastonLab/.github/main/wiki-images/oracle-cloud-ftir-diagrams/oke-physical-overview.png)

- Internet

  > The open web! No additional information needed.

- Control Plane

  > The portion of the network that controls how data packets are forwarded ([link](https://www.cloudflare.com/learning/network-layer/what-is-the-control-plane/), [link](https://www.nginx.com/resources/glossary/control-plane/)).

- Worker Node

  > A worker node reports to a control plane and processes data stored in the cluster. The worker node's main responsibility is to ensure traffic between the application cluster and external network traffic are properly handled ([link](https://docs.digitalocean.com/glossary/worker-node/))

  - FTIR App Service


    > An instance or instances of our application running depending on user demand. The user is unaware that they may be connected to one of multiple instances of the same back-end software.