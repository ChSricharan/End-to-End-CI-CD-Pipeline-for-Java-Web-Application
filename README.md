# End-to-End-CI-CD-Pipeline-for-Java-Web-Application
#  Java CI/CD Pipeline Project

This project shows how I built a simple **CI/CD pipeline** to automatically build and deploy a Java web application.

Instead of doing everything manually, this pipeline takes code from GitHub, builds it, converts it into a Docker container, and deploys it on Kubernetes.

---

##  What This Project Does

Whenever I push code to GitHub:

* Jenkins automatically picks up the code
* Maven builds the Java application
* Docker creates a container image
* Kubernetes deploys the application

At the end, the app is live and accessible through a public URL.

---

##  Tech Stack

* GitHub (code repository)
* Jenkins (CI/CD automation)
* Maven (build tool)
* Docker (containerization)
* Kubernetes (deployment & scaling)
* AWS (EKS, EC2)

---

##  Project Structure

java-cicd-pipeline/

* pom.xml
* Dockerfile
* Jenkinsfile
* deployment.yaml
* service.yaml
* src/main/webapp/index.jsp

---

##  How to Run This Project

### 1. Clone the repository

git clone https://github.com/<your-username>/java-cicd-pipeline.git

### 2. Set up Jenkins

* Install Jenkins on an EC2 instance
* Install required plugins (Git, Pipeline, Docker)

### 3. Configure tools

* Install Java and Maven
* Install Docker and give Jenkins access

### 4. Run the pipeline

* Create a Jenkins pipeline
* Use the Jenkinsfile in this repo
* Run the build

### 5. Deploy to Kubernetes

* Create EKS cluster
* Apply deployment.yaml and service.yaml

---

##  Output

After successful deployment:

* Kubernetes creates pods and services
* A LoadBalancer is created
* You can access the app using the external IP

---

##  Cost Note

This project uses AWS services like EC2 and EKS.

* EC2 (free tier) → free for limited usage
* EKS → not free (charges apply)

 Make sure to delete resources after testing to avoid charges.

---

##  What I Learned

* How CI/CD pipelines work in real-world projects
* How to automate builds and deployments
* Basics of Docker and Kubernetes
* Deploying applications on AWS

---

##  Final Note

This is a beginner-friendly DevOps project to understand how modern deployment pipelines work.

Feel free to fork, modify, and improve it 
