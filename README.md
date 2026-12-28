# DevOps Notes

Notes, installation steps, practice tasks and interview questions covering Git, Jenkins, Maven, Docker, Kubernetes, Ansible and monitoring.

## Suggested learning order

SDLC → Git → Shell scripting → Maven → Jenkins → Docker → Kubernetes → Ansible → Monitoring

## Fundamentals

| File | What's inside |
|---|---|
| [SDLC.MD](SDLC.MD) | Software Development Life Cycle and its phases |
| [GIT.MD](GIT.MD) | Git and GitHub basics |
| [shellscriot.MD](shellscriot.MD) | Shell scripting, basic to advanced |

## Build and CI/CD

| File | What's inside |
|---|---|
| [Maven.MD](Maven.MD) | Java project types and Maven |
| [Jenkins.MD](Jenkins.MD) | CI/CD concepts and Jenkins |
| [Jenkins-linux](Jenkins-linux) | Command history for installing Jenkins with `yum` |

## Containers and orchestration

| File | What's inside |
|---|---|
| [docekrfile.MD](docekrfile.MD) | Writing Dockerfiles and building images |
| [Docker-commands](Docker-commands) | Docker installation and commands |
| [Dockerfile](Dockerfile) | Apache web server on CentOS 7 |
| [Dockerfile-multistage](Dockerfile-multistage) | Maven build deployed to Tomcat 9 |
| [K8s-01.MD](K8s-01.MD) | Introduction to Kubernetes |
| [k8s-02](k8s-02) | Orchestration and its advantages |
| [k8s-03](k8s-03) | ReplicationController, ReplicaSet, Deployment and other controllers |
| [kubenetes-notes.txt](kubenetes-notes.txt) | Docker and `kubectl` setup steps |

## Configuration management

| File | What's inside |
|---|---|
| [Ansible_Insytallation.MD](Ansible_Insytallation.MD) | Preparing machines for Ansible |

## Monitoring

| File | What's inside |
|---|---|
| [MOnitoring.MD](MOnitoring.MD) | Monitoring concepts and tools |
| [Prometheus_Grafana.MD](Prometheus_Grafana.MD) | Installing Prometheus and Grafana on Amazon Linux 2023 |

## Interview questions

| File | What's inside |
|---|---|
| [devops-q.md](devops-q.md) | Scenario-based: DevOps, Waterfall, Agile, SDLC, Scrum |
| [Devops-q.md](Devops-q.md) | Web server questions and answers |
| [git-q.MD](git-q.MD) | Advanced Git and GitHub |
| [jenkins-q.MD](jenkins-q.MD) | Jenkins scenarios |
| [Docker-q.MD](Docker-q.MD) | Docker questions and answers |
| [monitoring-q.MD](monitoring-q.MD) | Prometheus and Grafana scenarios |

## Practice tasks

| File | What's inside |
|---|---|
| [Devops-Task.MD](Devops-Task.MD) | Ansible, Jenkins and Maven pipeline exercise |
| [D-Task.MD](D-Task.MD) | CI/CD automation task, starting with three servers |
| [M.MD](M.MD) | Jenkinsfile, Dockerfile and Ansible playbook exercise |

## Getting started

```bash
git clone https://github.com/harikrishnan-knr/Devops-notes.git
cd Devops-notes
```

The Dockerfiles need files that are not in this repository:

- `Dockerfile` expects `templatemo_616_split_index.zip` in the build folder.
- `Dockerfile-multistage` expects a Maven project folder named `A10-maven`.

`Dockerfile` also needs two fixes before it will build: use `yum install` instead of `yum update` for `httpd` and `unzip`, and add `WORKDIR /var/www/html` before the `COPY` line.

To run the Maven example once its project folder is in place:

```bash
docker build -t maven-demo -f Dockerfile-multistage .
docker run -d -p 8081:8080 maven-demo
```

The second app is served at `http://localhost:8081/ms/`.

> **Note:** These are learning notes. Settings such as SSH password login and passwordless `sudo` are for lab machines only, and CentOS 7 is past end of life.

## Contributing

Corrections and additions are welcome. Fork the repository, create a branch and open a pull request.
