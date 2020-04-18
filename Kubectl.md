You can check your current maximum number of pods per node with:

`$ kubectl get nodes -o yaml | grep pods`
>    pods: "30"
>    pods: "30"

And your current with:

`$ kubectl get pods --all-namespaces | grep Running | wc -l`
>   18
