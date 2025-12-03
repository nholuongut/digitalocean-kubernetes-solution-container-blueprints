![](https://i.imgur.com/waxVImv.png)
### [View all Roadmaps](https://github.com/nholuongut/all-roadmaps) &nbsp;&middot;&nbsp; [Best Practices](https://github.com/nholuongut/all-roadmaps/blob/main/public/best-practices/) &nbsp;&middot;&nbsp; [Questions](https://www.linkedin.com/in/nholuong/)
<br/>

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=24&pause=1000&color=F7931E&width=435&lines=Hello%2C+I'm+Nho+Luong🇻🇳🇻🇳🇻🇳🇻🇳🇻)](https://git.io/typing-svg)

# **About Me🇻**
- ✍️ Blogger
- ⚽ Football Player
- ♾️ DevOps Engineer
- ⭐ Open-source Contributor
- 😄 Pronouns: Mr. Nho Luong
- 📚 Lifelong Learner | Always exploring something new
- 📫 How to reach me: luongutnho@hotmail.com

# Solution container-blueprints

This tutorial provides an automated way to recycle unhealthy nodes in a DigitalOcean Kubernetes (DOKS) cluster using [Digital Mobius](https://github.com/Qovery/digital-mobius).  

## Prerequisites

- [DigitalOcean access token](https://docs.digitalocean.com/reference/api/create-personal-access-token) for managing the DOKS cluster. Ensure that the access token has a *read-write* scope.

    ```bash
    export DIGITAL_OCEAN_TOKEN="<your_do_personal_access_token>"
    # Copy the token value and save it in a local environment variable to use later
    ```

- [doctl CLI](https://docs.digitalocean.com/reference/doctl/how-to/install)

     ```bash
     # Initialize doctl
     doctl auth init --access-token "$DIGITAL_OCEAN_TOKEN"
     ```

- [Helm CLI](https://helm.sh/docs/intro/install/)

## Digital Mobius setup

Digital Mobius is an open-source application written in Go specifically for DOKS cluster node recycling. The application monitors DOKS cluster nodes that are in an unhealthy state at specified regular intervals.

Digital Mobius needs a set of environment variables to be configured and available. You can see these variables in the [values.yaml](https://github.com/Qovery/digital-mobius/blob/main/charts/Digital-Mobius/values.yaml):

```yaml
LOG_LEVEL: "info"
DELAY_NODE_CREATION: "10m"                                  # Node recycle period
DIGITAL_OCEAN_TOKEN: "<your_digitalocean_api_token>"       # Personal DO API token value
DIGITAL_OCEAN_CLUSTER_ID: "<your_digitalocean_cluster_id>" # DOKS cluster ID that needs to be monitored
```

### **Note:**

Choose an appropriate value for `DELAY_NODE_CREATION.` A value that is too low will interfere with the time interval needed for a node to become ready and available after it gets recycled. In real-world situations, this can take several minutes or more to complete. A good starting point is `10m`, the value used in this tutorial.

## Configure and Deploy

Digital Mobius can be easily deployed using the [Helm chart](https://github.com/Qovery/digital-mobius/tree/main/charts/Digital-Mobius) (or [artifacthub.io](https://artifacthub.io/packages/helm/digital-mobius/digital-mobius)).

1. Add the required Helm repository:

    ```bash
    helm repo add digital-mobius https://qovery.github.io/digital-mobius
    ```

2. Fetch the cluster-ID that you want to monitor for node failures:

    ```bash
    doctl k8s cluster list
    export DIGITAL_OCEAN_CLUSTER_ID="<your_cluster_id_here>"
    ```

3. Set the DigitalOcean access token:

    ```bash
    export DIGITAL_OCEAN_TOKEN="<your_do_personal_access_token>"
    echo "$DIGITAL_OCEAN_TOKEN"
    ```

4. Start the deployment in a dedicated namespace. This example uses `maintenance` as the namespace:

    ```bash
    helm install digital-mobius digital-mobius/digital-mobius --version 0.1.4 \
      --set environmentVariables.DIGITAL_OCEAN_TOKEN="$DIGITAL_OCEAN_TOKEN" \
      --set environmentVariables.DIGITAL_OCEAN_CLUSTER_ID="$DIGITAL_OCEAN_CLUSTER_ID" \
      --set enabledFeatures.disableDryRun=true \
      --namespace maintenance --create-namespace
    ```

### **Note:**

    The `enabledFeatures.disableDryRun` option enables or disables the tool’s `DRY RUN` mode. Setting it to `true` means the dry run mode is disabled, and the cluster nodes will be recycled. Enabling the dry run mode is helpful if you want to test it first without performing any changes to the actual cluster nodes.

5. Check the deployment once it completes.

    ```bash
    # List the deployments
    helm ls -n maintenance
    ```

    The output looks similar to the following:

    ```bash
    NAME            NAMESPACE       REVISION        UPDATED                                 STATUS          CHART                   APP VERSION
    digital-mobius  maintenance     1               2023-03-04 11:24:10.131055 +0300 EEST   deployed        digital-mobius-0.1.4    0.1.4 
    ```

    Verify the running Pod(s):

    ```bash
    kubectl get pods -n maintenance
    ```

    The output looks similar to the following:

    ```bash
    NAME                             READY   STATUS    RESTARTS   AGE
    digital-mobius-55fbc9fdd-dzxbh   1/1     Running   0          8s
    ```

    Inspect the logs:

    ```bash
    kubectl logs -l app.kubernetes.io/name=digital-mobius -n maintenance
    ```

    The output looks similar to the following:

    ```bash
        _ _       _ _        _                      _     _           
     __| (_) __ _(_) |_ __ _| |     _ __ ___   ___ | |__ (_)_   _ ___ 
    / _` | |/ _` | | __/ _` | |    | '_ ` _ \ / _ \| '_ \| | | | / __|
    | (_|| | (_| | | || (_| | |    | | | | | | (_) | |_) | | |_| \__ \
    \__,_|_|\__, |_|\__\__,_|_|    |_| |_| |_|\___/|_.__/|_|\__,_|___/
            |___/                                                     
    time="2023-03-04T08:29:52Z" level=info msg="Starting Digital Mobius 0.1.4
    ```

Now that we have successfully deployed `Digital Mobius,`. Let us check out the underlying logic in which it operates.

### **Note:**

All examples used in this tutorial use the `default` Argo CD project.

Please visit the official documentation website to read more about [Argo CD core concepts](https://argo-cd.readthedocs.io/en/stable/core_concepts).

In this blueprint, you will learn how to use Argo CD to continuously deploy code changes for your custom applications.

# Additional Resources

You can browse following resources to learn more:

- [Manage Helm Releases via Argo CD](https://argo-cd.readthedocs.io/en/stable/user-guide/helm)
- [ArgoCD User Guide for Kustomizations](https://argo-cd.readthedocs.io/en/stable/user-guide/kustomize)
- [Kustomizations Best Practices](https://www.r-bloggers.com/2021/02/kustomize-best-practices)
- [Knative Developer Topics](https://knative.dev/docs/serving/services/#:~:text=Autoscaling-,Developer,-Topics)
- [Knative Observability](https://knative.dev/docs/serving/services/#:~:text=Serving%20configuration-,Observability,-Collecting%20logs)
- [Converting a Kubernetes Service to a Knative Service](https://knative.dev/docs/serving/convert-deployment-to-knative-service)
- [Knative Serving Code Samples](https://knative.dev/docs/samples/serving)
- [Knative Eventing Code Samples](https://knative.dev/docs/samples/eventing)
- [Knative GitHub Source Component Documentation and Examples](https://github.com/knative/docs/tree/main/code-samples/eventing/github-source)
- [Tekton Catalog](https://hub.tekton.dev)

![](https://i.imgur.com/waxVImv.png)
# I'm are always open to your feedback🚀
# **[Contact Me🇻]**
* [Name: Nho Luong]
* [Telegram](+84983630781)
* [WhatsApp](+84983630781)
* [PayPal.Me](https://www.paypal.com/paypalme/nholuongut)
* [Linkedin](https://www.linkedin.com/in/nholuong/)
![](Donate.png)

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/nholuong)

# License🇻
* Nho Luong (c). All Rights Reserved.🌟

