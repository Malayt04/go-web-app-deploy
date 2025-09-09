# Go Web App

This is a simple Go web application that serves static HTML pages. The project is configured to be built with Docker and deployed to Kubernetes.

## Features

*   Serves multiple static pages (Home, Courses, About, Contact).
*   Simple and clean Go web server.
*   Dockerized for easy building and deployment.
*   Kubernetes manifests for deployment.

## Technologies Used

*   [Go](https://golang.org/)
*   [Docker](https://www.docker.com/)
*   [Kubernetes](https://kubernetes.io/)

## Prerequisites

*   [Go](https://golang.org/doc/install)
*   [Docker](https://docs.docker.com/get-docker/)
*   [kubectl](httpss://kubernetes.io/docs/tasks/tools/install-kubectl/)
*   A Kubernetes cluster (e.g., [Minikube](https://minikube.sigs.k8s.io/docs/start/), [Kind](https://kind.sigs.k8s.io/docs/user/quick-start/), or a cloud provider's cluster)

## Getting Started

To run the application locally, you can use the following command:

```bash
go run main.go
```

The application will be available at [http://localhost:8080](http://localhost:8080).

## Building and Running with Docker

1.  **Build the Docker image:**

    ```bash
    docker build -t go-web-app .
    ```

2.  **Run the Docker container:**

    ```bash
    docker run -p 8080:8080 go-web-app
    ```

The application will be available at [http://localhost:8080](http://localhost:8080).

## Deployment with Kubernetes

1.  **Apply the Kubernetes manifests:**

    ```bash
    kubectl apply -f k8s/manifests/
    ```

2.  **Verify the deployment:**

    ```bash
    kubectl get deployments
    kubectl get pods
    kubectl get services
    ```

3.  **Access the application:**

    If you are using a local cluster like Minikube, you can expose the service:

    ```bash
    minikube service go-web-app-service
    ```

    For a cloud provider, you might need to configure an Ingress controller or a LoadBalancer.

## Endpoints

*   `/home`
*   `/courses`
*   `/about`
*   `/contact`
*   `/hello`

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.