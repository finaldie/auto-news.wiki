Install Auto-news using ArgoCD, which gives us a graphical way to virtualize and operate the cluster.

![image](https://github.com/finaldie/auto-news/assets/1088543/56ffa3ba-0844-4ce8-a499-55a1651ba559)

# Installation
If we are familiar with how to install it using Helm, essentially, installing it using ArgoCD is just replacing `step 5` in [Intallation using Helm](https://github.com/finaldie/auto-news/wiki/Installation-using-Helm), all other steps are the same.

## 1. Prepare
Go through preparation and steps 1 - 4 from [Intallation using Helm](https://github.com/finaldie/auto-news/wiki/Installation-using-Helm)

## 2. Install ArgoCD manifests
Notes: the `Auto-news` will be installed into ArgoCD `default` project and k8s `auto-news` namespace.

```bash
make k8s-argocd-install
```

## 3. Kick-off The Deployment
Open ArgoCD from browser, and start deployment for the `auto-news` application: auto-news application -> Refresh -> Sync
![image](https://github.com/finaldie/auto-news/assets/1088543/e60082de-34c6-4ea1-afb6-34e538ebf0dd)

![image](https://github.com/finaldie/auto-news/assets/1088543/15b13f5b-1d6f-45b8-9409-37e2846904d3)

## 4. Post Installation
Follow the step 6 - 7 from [Intallation using Helm](https://github.com/finaldie/auto-news/wiki/Installation-using-Helm)

Now, enjoy and have fun, happy reading!