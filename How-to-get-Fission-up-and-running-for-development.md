On macOS (using `brew cask`):

1) Install VirtualBox

```
brew cask install virtualbox
```
Please note: if installation fails, ensure you allow installing Oracle packages from the Security & Privacy system preference page and try again.

2) Install [Minikube](https://github.com/kubernetes/minikube)

```
brew cask install minikube
```

3) Verify 

```
kubectl version
# Something like...
Client Version: version.Info{Major:"1", Minor:"11", GitVersion:"v1.11.0", GitCommit:"91e7b4fd31fcd3d5f436da26c980becec37ceefe", GitTreeState:"clean", BuildDate:"2018-07-10T11:19:51Z", GoVersion:"go1.10.3", Compiler:"gc", Platform:"darwin/amd64"}
Server Version: version.Info{Major:"1", Minor:"10", GitVersion:"v1.10.0", GitCommit:"fc32d2f3698e36b93322a3465f63a14e9f0eaead", GitTreeState:"clean", BuildDate:"2018-03-26T16:44:10Z", GoVersion:"go1.9.3", Compiler:"gc", Platform:"linux/amd64"}
```

4) Install [Helm](https://github.com/kubernetes/helm)

```
brew install kubernetes-helm

helm init

# ...
Tiller (the Helm server-side component) has been installed into your Kubernetes Cluster.
```

5a) [Install Fission](https://docs.fission.io/0.9.1/installation/installation/#install-fission)🔗 via Helm
5b) Install Fission CLI (follow the instructions above)

6) Verify your Fission installation [by running an example](https://docs.fission.io/0.9.1/installation/installation/#run-an-example)





