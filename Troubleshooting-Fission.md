### Function hangs, no output, no logs

> I created a function, assigned it to an env and i can see it correctly when doing `fission fn list`. However when I try to run it (e.g. `fission fn test --name myfunc`) nothing happens.

This is most likely because the docker image could not be pulled correctly when instantiating your function. 
In my case:
```
kubectl -n fission-function get pod

NAME                                                              READY     STATUS             RESTARTS   AGE
hubotjs-05e0d64c-8fed-11e8-9f05-080027ff751a-g3ihkvdh-57754547g   1/2       Terminating        1          13m
hubotjs-05e0d64c-8fed-11e8-9f05-080027ff751a-g3ihkvdh-5775cpg2j   1/2       Terminating        1          13m
hubotjs-05e0d64c-8fed-11e8-9f05-080027ff751a-g3ihkvdh-5775gmqxz   1/2       Terminating        1          13m
hubotjs-05e0d64c-8fed-11e8-9f05-080027ff751a-xow3zskc-6fbfjq6ks   1/2       ImagePullBackOff   0          4m
hubotjs-05e0d64c-8fed-11e8-9f05-080027ff751a-xow3zskc-6fbfwkrzj   1/2       ImagePullBackOff   0          4m
hubotjs-05e0d64c-8fed-11e8-9f05-080027ff751a-xow3zskc-6fbfxvmn6   1/2       ImagePullBackOff   0          4m
```

If you see `ImagePullBackOff` or `ErrImagePull` that means your docker image wasn't found in the context. 

✅ Make sure to rebuild your Docker image after `minikube delete` or after the first time you run `minikube start`.


