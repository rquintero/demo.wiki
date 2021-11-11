# Flashing SD Card(Mac)

* Disk Utility
* sudo newfs_msdos -F 16 /dev/disk2s1
* diskutil list
* diskutil unmountdisk /dev/disk2

(Raspbian images at https://downloads.raspberrypi.org/raspbian/images/)
* sudo dd if=2020-02-13-raspbian-buster.img of=/dev/disk2 bs=2**m**

(Enable ssh on new Raspbian)
* touch ssh /SD-Card
* sudo vi ~/.ssh/known_hosts (Where SSH host keys live)

# On raspbian host

Hostname
* sudo raspi-config
## Installing Docker

(https://dev.to/rohansawant/installing-docker-and-docker-compose-on-the-raspberry-pi-in-5-simple-steps-3mgl)
* curl -sSL https://get.docker.com | sh
* sudo usermod -aG docker pi

## Installing Kubernetes

https://github.com/alexellis/k8s-on-raspbian/blob/master/GUIDE.md
* sudo curl -s https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo apt-key add - &&   echo "deb http://apt.kubernetes.io/ kubernetes-xenial main" | sudo tee /etc/apt/sources.list.d/kubernetes.list &&   sudo apt-get update -q &&   sudo apt-get install -qy kubeadm
## Installing Kubernetes (another way)

(Kubernetes releases https://github.com/kubernetes/kubernetes/releases)

* sudo apt-cache madison kubeadm
* sudo apt-get install -y kubeadm=1.19.7-00 kubectl=1.19.7-00 kubelet=1.19.7-00
## Uninstalling k8s
* sudo apt-get purge kubeadm kubectl kubelet kubernetes-cni kube*
* sudo apt-get autoremove
* sudo reboot
## Configuring K8S

* sudo kubeadm config images pull -v3
* sudo kubeadm init --token-ttl=0

>  ` mkdir -p $HOME/.kube`

>   `sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config`

>   `sudo chown $(id -u):$(id -g) $HOME/.kube/config`

## K8S Dashboard

https://github.com/kubernetes/dashboard/releases
* kubectl apply -f https://raw.githubusercontent.com/kubernetes/dashboard/v2.0.5/aio/deploy/recommended.yaml
* kubectl proxy
* ssh -L 8001:127.0.0.1:8001 pi@rpi-0.local
* kubectl get pods --namespace=kubernetes-dashboard
* http://localhost:8001/api/v1/namespaces/kubernetes-dashboard/services/https:kubernetes-dashboard:/proxy/#/login
* kubectl -n kubernetes-dashboard get secret
* kubectl -n=kubernetes-dashboard describe secrets default-token-w4qr7

### K8s Dashboard Cluster-Admin

It's required a service account to bind the _cluster-admin_ cluster role.

    apiVersion: v1

    kind: ServiceAccount

    metadata:

      name: k8s-dashboard-admin

      namespace: kubernetes-dashboard

    ---

    apiVersion: rbac.authorization.k8s.io/v1

    kind: ClusterRoleBinding

    metadata:

      name: dashboard-admin

    roleRef:

      apiGroup: rbac.authorization.k8s.io

      kind: ClusterRole

      name: cluster-admin

    subjects:

    - kind: ServiceAccount

      name: k8s-dashboard-admin

      namespace: kubernetes-dashboard

* kubectl apply -f k8s-dashboard-admin.yml