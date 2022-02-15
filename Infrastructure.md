This page will describe the overall structure of the infrastructure on which the environments of GIRAF is deployed on, with a focus on how Docker Swarm and how it is used to manage the deployments, but also how persistent volumes are kept. At last points of interest will be presented, which can be future works for groups.

# Docker Swarm
![swarm-diagram](https://user-images.githubusercontent.com/58144556/152691387-20fe4f23-a556-4123-9334-66b992e7930e.png)
Docker Swarm is a container orchestration tool, used to manage container deployment across multiple physical or virtual node spanning one or more networks, with secure mTLS container communication. A simplified overview of the inner workings making this work: One or more manager nodes listens gossip on a shared communication line, based on these observations the managers make certain decisions in order to ensure that the Swarm follows the service deployment specifications, such as ensuring the correct amount of NGINX Reverse Proxies and such. With this kind of architecture where we have managers and workers allows us to have fault tolerant and self balancing systems, however this can only be "ensured" iff, there is a [quorum](https://docs.docker.com/engine/swarm/admin_guide/#add-manager-nodes-for-fault-tolerance) of manager nodes running in the Swarm. As a note, one must remember that the managers also acts as workers, if they have the available resources.  

# Infrastructure overview
![giraf-server](https://user-images.githubusercontent.com/58144556/152690960-feead410-1668-451c-81b2-fcab662e0a75.png)  
The image above is the overall network structure hosted by ITS representing (without network specific nodes, such as routers) the Swarm nodes, consisting of a total of six nodes. On the image we can see a total five "ends": Services, GitHub Container registry (ghcr), Network File System (NFS), Developer, Active Directory (AD).  The two top nodes (Node 00, 01) are both manager nodes, and beneath we have four worker nodes (Node 01, 02, 03, 04), we have intersecting node IDs because they are of different categories; Managers and workers. Additional all nodes have an associated internal IP (In.) which is the IP for the nodes with the ITS network, and the manager nodes have external IPs (Ex.) which are accessible to the outside internet. There are some security concerns and some reliability/availability/scalability concerns regarding the current structure of the network this mentioned in the "Future works".  

The following sections will cover the various ends on the image above.  

## Services
The services are published open-source Docker Images on Image distributions site mostly DockerHub. When we are deploying a service like MySQL or NGINX we retrieve it from there. It is then the job of the Docker Swarm to deploy the services on nodes with the required capacity in the form of CPU, mem., and network (Basic htop information statistics).

## gchr
We publish the web_api Docker Image to this roganization's Container Registry from where we retrieve it when deploying.

## NFS
Hosting services which requires persistent volumes such as MySQL which requires the data to be persistent between restarts but also across different physical nodes on the network. This is handled with a NFS hosted by ITS, which also handles the creation and handling of backups. By using a NFS allows us to emulate a distributed file system (FS) across the physical nodes, as if it was a local directory as seen on the image below:
![portainer-nginx-volumes](https://user-images.githubusercontent.com/58144556/152691447-937b367e-dcdb-4a77-84dc-1cdcb9b992ad.png)

## Active Directory
Is a system used by ITS (and other enterprise companies OFC), to handle authentication and to some degree authorization to multiple nodes distributed on a network. ITS uses AD to handle sudo access to nodes and such.

## Developer
For a developer/operations/server responsible to be able to access the nodes on the network (which are not exposed) one has to be on AAU network or VPN to it preferably following the guide provided on AAUs website, and then SSH into a specific node.

# Networks
![giraf-docker-networks](https://user-images.githubusercontent.com/58144556/152691392-3f0b0bc5-c5c2-4936-be5c-57894c1aad0f.png)  
In order to allow separation between services which can be reversed proxyed to fromm NGINX we have created a frontend and backend network related to the deployment of a service configuration (docker-compose). 

# Future works
- [ ] Reliability/availability/scalability concern: Introduce an additional manager node to conform to the recommended specification for a Swarm deployment, right now we dont have manager redudancy, we require an odd number of managers in order to maintain quorum when a manager is down.
- [ ] Security concern: The nodes hosting the managers within the Swarm are also the ones publicly available, this means that an outside attacker can target the complete deployment of the Swarm, I recommend making the managers only avaible internally and then allow the Swarm to automatically route traffic from worker nodes to the correct service (NGINX in the current configuration as it is the reverse proxy), this is what Docker Swarm was created for.
- [ ] Introduce some service like Watchtower to enable Continous Deployment upon version releases.
- [ ] Switch from NGINX to Traefik, personally it is much better and easier to understand the configuration for and there is less configuration for specific deployments, resulting in a deployment which can be used both for development and production without any specific changes (less configuration and code the better - in some cases, but most).

# Images
The following section contains various images on the topic, these are included because GitHub Wiki and upload of images does not work. The way they are uploaded is by starting (without making it public or creating it) an issue, then uploading the images and using their URL.  

Some of the images within this section have not been covered as of yet, because they are mostly regarding the Portainer Interface, which is constantly evolving and not very interesting. Hovering over the images gives an idea of what I believe are the most important aspects of the Swarm.
## Portainer containers
![portainer_containers](https://user-images.githubusercontent.com/58144556/152691452-5f5c6a65-7c2f-43c6-8e0f-54d8c1d85816.png)
## Portainer deployments
![portainer_deployments](https://user-images.githubusercontent.com/58144556/152691453-df9193d4-8818-4dda-9892-0a5fddd2ebd6.png)
## NGINX Volumes
![portainer-nginx-volumes](https://user-images.githubusercontent.com/58144556/152691447-937b367e-dcdb-4a77-84dc-1cdcb9b992ad.png)
## Portainer MySQL monitoring
![portainer_mysql_monitoring](https://user-images.githubusercontent.com/58144556/152691445-fa7bad64-53a8-4737-9e89-8f7957823e70.png)
## Portainer nodes
![portainer_nodes](https://user-images.githubusercontent.com/58144556/152691446-9cea9fab-a56e-44c2-833e-753ed02c2aff.png)
## Portainer cluster
![portainer_cluster](https://user-images.githubusercontent.com/58144556/152691451-5c28f01c-0f60-444c-a611-b3f4f1e7cee0.png)
## Giraf server
![giraf-server](https://user-images.githubusercontent.com/58144556/152691450-f132f46c-e62e-405b-a8e3-1131f398927e.png)
## Swarm diagram
![swarm-diagram](https://user-images.githubusercontent.com/58144556/152691448-d7345f4c-567a-4ce8-9363-24643ccf7079.png)
## Docker networks
![giraf-docker-networks](https://user-images.githubusercontent.com/58144556/152691449-c9d7fbdf-b555-41e3-a43e-43d57f458abe.png)
