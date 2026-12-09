# ZLI-Modul-210-web-app-buildconfig

This project serves as a practical exercise for the ZLI Module 210 (Auftrag 6.5). It deploys the same static web application as Auftrag 6.3, but the container image is no longer built on the student's laptop. OpenShift clones the code from GitHub, builds the image inside the cluster with **Source-to-Image (S2I)**, stores it in an **ImageStream** and rolls out every new build automatically.

The exercise description (German) is in [AUFTRAG.html](AUFTRAG.html).

## Technologies

<p>
  <a href="https://www.nginx.com">
    <img src="https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white" alt="Nginx">
  </a>
  <a href="https://developer.mozilla.org/en-US/docs/Web/HTML">
    <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5">
  </a>
  <a href="https://www.docker.com">
    <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker">
  </a>
  <a href="https://kubernetes.io">
    <img src="https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white" alt="Kubernetes">
  </a>
  <a href="https://www.redhat.com/en/technologies/cloud-computing/openshift">
    <img src="https://img.shields.io/badge/OpenShift-EE0000?style=for-the-badge&logo=redhatopenshift&logoColor=white" alt="OpenShift">
  </a>
</p>

---

## Architecture

### Request path and build

How a browser request reaches the container, and how OpenShift builds the image from the Git repository. Each box shows the OpenShift object and the file that creates it.

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryTextColor":"#333333","textColor":"#333333","titleColor":"#333333","lineColor":"#7a7a7a","clusterBkg":"#ffffde","clusterBorder":"#aaaa33","edgeLabelBackground":"#e8e8e8"}}}%%
flowchart TB
    subgraph EXT["External Access"]
        CLIENT["External Client/Browser"]
        GIT["GitHub repository<br/>web-app-buildconfig<br/>Folder: app/web"]
    end

    subgraph CLUSTER["OpenShift Cluster&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;"]
        ROUTE["Route<br/>web-app-route<br/>TLS: edge termination<br/>📄 050-Route.yml"]
        SVC["Service<br/>web-app-svc<br/>Port: 8080<br/>📄 040-Service.yml"]
        BASE["ImageStreamTag<br/>nginx:1.26-ubi9<br/>Namespace: openshift<br/>(provided by the platform)"]
        BC["BuildConfig<br/>web-app<br/>Strategy: Source (S2I)<br/>📄 020-BuildConfig.yml"]
        IS["ImageStream<br/>web-app<br/>Tag: latest<br/>📄 010-ImageStream.yml"]
        subgraph DEP["Deployment&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;"]
            DEPLOY["Deployment<br/>web-app<br/>Replicas: 1<br/>📄 030-Deployment.yml"]
            subgraph POD["Pod"]
                C["Container<br/>web-app<br/>Image: web-app:latest<br/>Port: 8080"]
            end
        end
    end

    GIT ~~~ BASE
    CLIENT -->|HTTPS| ROUTE
    ROUTE -->|HTTP| SVC
    SVC -->|Port 8080| C
    GIT -->|source code| BC
    BASE -->|builder image| BC
    BC -->|pushes image| IS
    IS -.->|"new image triggers rollout"| DEPLOY
    DEPLOY -.->|manages| C

    class CLIENT,GIT external
    class ROUTE route
    class SVC service
    class DEPLOY deployment
    class C container
    class BC,IS,BASE build
    classDef external fill:#e1f5ff,stroke:#9370db,color:#333333
    classDef route fill:#fff3e0,stroke:#9370db,color:#333333
    classDef service fill:#f3e5f5,stroke:#9370db,color:#333333
    classDef deployment fill:#e8f5e9,stroke:#9370db,color:#333333
    classDef container fill:#fce4ec,stroke:#9370db,color:#333333
    classDef build fill:#efebe9,stroke:#9370db,color:#333333
```

### How the files are connected

An arrow means "this file refers to that one". The label is the field that creates the link: if the two values don't match, the connection breaks.

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryTextColor":"#333333","textColor":"#333333","titleColor":"#333333","lineColor":"#7a7a7a","clusterBkg":"#ffffde","clusterBorder":"#aaaa33","edgeLabelBackground":"#e8e8e8"}}}%%
flowchart TB
    R["📄 050-Route.yml<br/>Route: web-app-route"]
    S["📄 040-Service.yml<br/>Service: web-app-svc"]
    D["📄 030-Deployment.yml<br/>Deployment: web-app"]
    I["📄 010-ImageStream.yml<br/>ImageStream: web-app"]
    B["📄 020-BuildConfig.yml<br/>BuildConfig: web-app"]
    BASE["ImageStreamTag<br/>openshift/nginx:1.26-ubi9<br/>(already in the cluster)"]
    GIT["GitHub repository<br/>(outside the cluster)"]

    R -->|"spec.to.name: web-app-svc<br/>spec.port.targetPort:<br/>web-app-tcp-8080"| S
    S -->|"selector app: web-app<br/>matches the Pod label"| D
    D -->|"image: web-app:latest<br/>image.openshift.io/triggers<br/>(annotation)"| I
    B -->|"output.to:<br/>web-app:latest"| I
    B -->|"sourceStrategy.from"| BASE
    B -->|"source.git.uri<br/>source.contextDir: app/web"| GIT

    class R route
    class S service
    class D deployment
    class B,I,BASE build
    class GIT external
    classDef external fill:#e1f5ff,stroke:#9370db,color:#333333
    classDef route fill:#fff3e0,stroke:#9370db,color:#333333
    classDef service fill:#f3e5f5,stroke:#9370db,color:#333333
    classDef deployment fill:#e8f5e9,stroke:#9370db,color:#333333
    classDef build fill:#efebe9,stroke:#9370db,color:#333333
```

| File | Object | What it does |
| :--- | :--- | :--- |
| `010-ImageStream.yml` | ImageStream | Keeps track of the built image. `lookupPolicy.local: true` lets the Deployment use the short name `web-app:latest`. |
| `020-BuildConfig.yml` | BuildConfig | Clones `app/web` from GitHub and builds an image with the nginx S2I builder image. The result is pushed to `web-app:latest`. |
| `030-Deployment.yml` | Deployment | Keeps one Pod running. The trigger annotation rolls it out again whenever `web-app:latest` gets a new image. |
| `040-Service.yml` | Service | Gives the Pod a stable name and port inside the cluster, even when the Pod is replaced. |
| `050-Route.yml` | Route | Publishes the Service under an HTTPS address outside the cluster. |

### Update cycle

What happens after a change to `index.html`. Compared to Auftrag 6.3, `docker build`, `docker push` and `oc rollout restart` are no longer needed.

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryTextColor":"#333333","textColor":"#333333","titleColor":"#333333","lineColor":"#7a7a7a","actorBkg":"#e1f5ff","actorBorder":"#9370db","noteBkgColor":"#ffffde","noteBorderColor":"#aaaa33","signalColor":"#7a7a7a","signalTextColor":"#333333"}}}%%
sequenceDiagram
    actor Dev as Student
    participant GH as GitHub
    participant BC as BuildConfig
    participant IS as ImageStream
    participant D as Deployment

    Dev->>GH: git push
    alt manual
        Dev->>BC: oc start-build web-app
    else Bonus: webhook
        GH->>BC: webhook (POST)
    end
    BC->>GH: clone app/web
    Note over BC: Build Pod web-app-N-build<br/>S2I with nginx builder image
    BC->>IS: push image to web-app:latest
    IS-->>D: image trigger
    Note over D: rolling update:<br/>new Pod starts, old Pod stops
```

---

## Deployment Options

### 1. Local Test with Docker

The Dockerfile from Auftrag 6.3 is kept for local testing only. OpenShift does not use it.

```bash
# Build
docker build -f dockerfiles/Dockerfile.web.openshift -t web-app:local .

# Run (nginx-unprivileged listens on port 8080)
docker run -d -p 8080:8080 --name my-web-app web-app:local
```

### 2. OpenShift Deployment

#### A. Git Repository Prerequisite

The build clones the code from GitHub, not from your laptop. Push this project to a **public** GitHub repository and set its URL in `openshift/020-BuildConfig.yml` (`spec.source.git.uri`).

#### B. Apply the Manifests

```bash
# Start (files are applied in order: 010 → 050)
oc apply -f openshift

# Follow the first build
oc logs -f bc/web-app

# Show what was created
oc get bc,builds,is,deploy,svc,route
```

#### C. Roll Out a New Version

```bash
# After git push
oc start-build web-app --follow

# Watch the automatic rollout
oc get pods -w
```

#### D. Bonus: GitHub Webhook

The BuildConfig contains a `GitHub` trigger. It needs a Secret, which is created with `oc` and is **not** stored in the repository:

```bash
oc create secret generic web-app-github-webhook \
  --from-literal=WebHookSecretKey=<random-value>

# Shows the webhook URL; replace <secret> with the value above
oc describe bc/web-app
```

Add the URL in GitHub under *Settings → Webhooks* with content type `application/json`. From then on, every `git push` starts a build.

#### E. Delete

```bash
oc delete all --selector=app=web-app
oc delete secret web-app-github-webhook
```

---

## Notes

* **Why S2I and not the Dockerfile?** APPUiO does not allow the `Docker` build strategy (`build strategy Docker is not allowed`). The `Source` strategy with the nginx builder image from the `openshift` namespace works and needs no Dockerfile. The builder image also runs without root on port 8080, like `nginx-unprivileged`.
* **`ImagePullBackOff` right after `oc apply`** is expected: the Deployment exists before the first build has finished. It resolves itself once the image is in the ImageStream.
