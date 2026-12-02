<div align="center">

# 🚀 End-to-End CI/CD Pipeline on AWS

### Jenkins · Maven · SonarQube · Nexus · Apache Tomcat · AWS EC2

A fully automated CI/CD pipeline that takes a Java web application from **source commit → build → unit test → code-quality gate → artifact storage → live deployment** on AWS.

![Jenkins](https://img.shields.io/badge/Jenkins-CI%2FCD-D24939?logo=jenkins&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-Build-C71A36?logo=apachemaven&logoColor=white)
![SonarQube](https://img.shields.io/badge/SonarQube-Code%20Quality-4E9BCD?logo=sonarqube&logoColor=white)
![Nexus](https://img.shields.io/badge/Nexus-Artifact%20Repo-1B1C30?logo=sonatype&logoColor=white)
![Tomcat](https://img.shields.io/badge/Apache%20Tomcat-11-F8DC75?logo=apachetomcat&logoColor=black)
![AWS](https://img.shields.io/badge/AWS-EC2-FF9900?logo=amazonaws&logoColor=white)
![Java](https://img.shields.io/badge/Java-21-007396?logo=openjdk&logoColor=white)

</div>

---

## 📑 Table of Contents

1. [Project Overview](#-project-overview)
2. [Architecture](#-architecture)
3. [Tech Stack](#-tech-stack)
4. [Pipeline Stages](#-pipeline-stages)
5. [Repository Structure](#-repository-structure)
6. [Infrastructure](#-infrastructure)
7. [Setup Guide](#-setup-guide)
8. [Jenkins Configuration](#-jenkins-configuration)
9. [Pipeline as Code](#-pipeline-as-code-jenkinsfile)
10. [Results & Screenshots](#-results--screenshots)
11. [Security Considerations](#-security-considerations)
12. [Troubleshooting & Lessons Learned](#-troubleshooting--lessons-learned)
13. [Future Improvements](#-future-improvements)
14. [Credits](#-credits)
15. [Author](#-author)

---

## 📌 Project Overview

Manual builds and deployments are slow, inconsistent and error-prone. This project implements a **production-style CI/CD workflow** that removes manual steps between a code change and a running application.

**What the pipeline does, end to end:**

- Pulls source code from **GitHub**
- Compiles and unit-tests it with **Maven**
- Runs static code analysis against a **SonarQube** quality gate
- Packages a versioned `myapp.war` artifact
- Publishes the artifact to a **Nexus** Maven repository
- Deploys the WAR to **Apache Tomcat** running on **AWS EC2**
- Makes the application available to users through a browser

Each tool runs on its **own dedicated EC2 instance**, mirroring how a real DevOps toolchain is separated by responsibility.

---

## 🏗 Architecture

![CI/CD DevOps Architecture](<DevOps_Project/Architecture/CI_CD%20DevOps%20Architecture%20Pipeline.png>)

**Flow of a change:**

1. A developer pushes code to **GitHub** (source repository).
2. **Jenkins** (CI orchestrator) checks out the code, compiles it, runs unit tests and triggers **SonarQube** analysis.
3. On success, Maven builds the deployable artifact `myapp.war`.
4. The artifact is uploaded to the **Sonatype Nexus** repository (`hotstar` Maven repo, `8.3.3-SNAPSHOT`).
5. The **Jenkins CD stage** deploys the WAR to **Apache Tomcat** on an **EC2** instance inside the AWS VPC (public subnet).
6. **Users** access the live application at `http://<tomcat-public-ip>:8080/myapp`.
7. Code-quality results, test results and build status flow back to the developer as feedback.

---

## 🧰 Tech Stack

| Layer | Tool | Purpose |
|---|---|---|
| Source Control | **GitHub** | Hosts application source code |
| CI/CD Orchestration | **Jenkins** (LTS, Java 21) | Runs the declarative pipeline |
| Build & Test | **Maven**, **JUnit** | Compile, test, package as WAR |
| Code Quality | **SonarQube Community** (v26.11) | Static analysis + Quality Gate |
| Artifact Repository | **Sonatype Nexus 3** (v3.79.0) | Stores versioned build artifacts |
| App Server | **Apache Tomcat 11** | Hosts the deployed WAR |
| Cloud | **AWS EC2** (Amazon Linux, `ap-southeast-2`) | Hosts every component |
| Runtime | **Amazon Corretto** (JDK 17 / 21) | Java runtime for the tools |

---

## 🔄 Pipeline Stages

The Jenkins declarative pipeline (`project_hotstar`) has **8 stages**:

| # | Stage | Command / Plugin | What it does |
|---|---|---|---|
| 1 | **checkout** | `git` | Clones the application repository |
| 2 | **compile** | `mvn compile` | Compiles Java sources |
| 3 | **test** | `mvn test` | Runs JUnit unit tests (`CalculatorTest`) |
| 4 | **SonarQube Analysis** | `sonar-maven-plugin` | Static code analysis, results sent to SonarQube |
| 5 | **Artifacts** | `mvn clean package` | Builds `target/myapp.war` |
| 6 | **Nexus Authentication Test** | `curl` + Jenkins credentials | Verifies Nexus is reachable and credentials are valid *before* uploading |
| 7 | **nexus** | `nexusArtifactUploader` | Uploads `myapp.war` to the `hotstar` repo |
| 8 | **Deployment** | `deploy` (Deploy to Container plugin) | Deploys the WAR to Tomcat at context path `/myapp` |

> ✅ Latest successful run (#8): all 8 stages green, SonarQube Quality Gate **Passed**, end-to-end in roughly **27 seconds**.

---

## 📂 Repository Structure

```
DevOps_Project/
├── Architecture/
│   └── CI_CD DevOps Architecture Pipeline.png     # Architecture diagram
├── Scripts/                                       # EC2 bootstrap scripts
│   ├── Jenkins.sh                                 # Git, Maven, Java 21, Jenkins
│   ├── SonarQube.sh                               # SonarQube server setup
│   ├── Nexus.sh                                   # Nexus 3 repository manager
│   └── Tomcat.sh                                  # Tomcat 11 + manager access
├── Jenkins_Pipeline/
│   └── Jenkins_Pipeline.txt                       # Declarative pipeline script
├── java-project-maven/
│   └── java-project-maven-new-master/             # Sample Java web app (Maven WAR)
│       ├── pom.xml
│       └── src/{main,test}/...
└── Screenshorts/                                  # Proof of execution
    ├── Jenkins_SS/   ├── Sonar_SS/
    └── Nexus_SS/     └── Tomcat_SS/
```

---

## ☁️ Infrastructure

Four EC2 instances in **ap-southeast-2 (Sydney)**, one per tool:

| Instance | Role | Type | Port |
|---|---|---|---|
| `jenkins` | CI/CD server | c7i-flex.large | `8080` |
| `Sonar` | Code-quality server | c7i-flex.large | `9000` |
| `nexus` | Artifact repository | c7i-flex.large | `8081` |
| `Tomcat` | Application server | t3.small | `8080` |

**Security group rules** (inbound): `22` (SSH, restrict to your IP), `8080` (Jenkins/Tomcat), `9000` (SonarQube), `8081` (Nexus).

> SonarQube needs at least **t2.medium-class memory (4 GB+)** — it will not start reliably on a micro instance.

---

## 🛠 Setup Guide

### Prerequisites
- AWS account with permission to launch EC2 instances
- A key pair for SSH access
- A GitHub repository containing the Maven project
- Basic Linux command-line knowledge

### 1. Launch the four EC2 instances
Launch Amazon Linux instances as listed above and open the required ports in their security groups.

### 2. Bootstrap each server
SSH into each instance and run the matching script from [`Scripts/`](DevOps_Project/Scripts):

```bash
# On the Jenkins instance
sudo bash Jenkins.sh

# On the SonarQube instance
sudo bash SonarQube.sh
# then, as the sonar user:
sh /opt/sonarqube-26.11.0.134175/bin/linux-x86-64/sonar.sh start

# On the Nexus instance
sudo bash Nexus.sh

# On the Tomcat instance
sudo bash Tomcat.sh
```

| Server | Installs | Notes |
|---|---|---|
| **Jenkins** | Git, Maven, Corretto 21, Jenkins (stable repo) | Enabled to auto-start with `chkconfig` |
| **SonarQube** | Corretto 21, SonarQube 26.11 | Runs as a dedicated non-root `sonar` user |
| **Nexus** | Corretto 17, Nexus 3.79.0 | Runs as a dedicated `nexus` user |
| **Tomcat** | Corretto 21, Tomcat 11.0.29 | Creates a `manager-script` user and opens Manager for remote deploy |

### 3. First-time access

| Tool | URL | Initial credentials |
|---|---|---|
| Jenkins | `http://<jenkins-ip>:8080` | `/var/lib/jenkins/secrets/initialAdminPassword` |
| SonarQube | `http://<sonar-ip>:9000` | `admin` / `admin` (forced change on first login) |
| Nexus | `http://<nexus-ip>:8081` | Password in `sonatype-work/nexus3/admin.password` |
| Tomcat | `http://<tomcat-ip>:8080` | User defined in `tomcat-users.xml` |

### 4. Create the Nexus repository
Create a **maven2 (hosted)** repository named `hotstar` with **Snapshot** version policy.

### 5. Create the SonarQube project and token
Create a project with key `hotstar`, then generate a user token for Jenkins.

---

## ⚙️ Jenkins Configuration

**Plugins to install**
- Pipeline
- SonarQube Scanner
- Nexus Artifact Uploader
- Deploy to Container
- Credentials Binding

**Credentials** (Manage Jenkins → Credentials → Global)

| ID | Type | Used for |
|---|---|---|
| `nexus` | Username + Password | Upload artifact to Nexus |
| `tomcat` | Username + Password | Deploy WAR via Tomcat Manager |
| SonarQube token | Secret text | Referenced by the `sonar` server entry |

**SonarQube server** (Manage Jenkins → System → SonarQube servers)
- Name: `sonar`
- Server URL: `http://<sonar-ip>:9000`
- Authentication token: the token created above

**Create the job**: *New Item → Pipeline* → name it `project_hotstar` → paste the script from [`Jenkins_Pipeline.txt`](DevOps_Project/Jenkins_Pipeline/Jenkins_Pipeline.txt) → Save → **Build Now**.

---

## 📜 Pipeline as Code (Jenkinsfile)

```groovy
pipeline {
    agent any

    stages {
        stage('checkout') {
            steps { git '<YOUR_GITHUB_REPO_URL>' }
        }
        stage('compile') {
            steps { sh 'mvn compile' }
        }
        stage('test') {
            steps { sh 'mvn test' }
        }
        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv('sonar') {
                    sh 'mvn org.sonarsource.scanner.maven:sonar-maven-plugin:5.9.0.7382:sonar -Dsonar.projectKey=hotstar'
                }
            }
        }
        stage('Artifacts') {
            steps { sh 'mvn clean package' }
        }
        stage('Nexus Authentication Test') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'nexus',
                        usernameVariable: 'NEXUS_USER', passwordVariable: 'NEXUS_PASS')]) {
                    sh '''
                        curl -sS -o /dev/null -w "HTTP Status: %{http_code}\\n" \
                        -u "$NEXUS_USER:$NEXUS_PASS" \
                        http://<NEXUS_IP>:8081/service/rest/v1/security/users
                    '''
                }
            }
        }
        stage('nexus') {
            steps {
                nexusArtifactUploader(
                    nexusVersion: 'nexus3', protocol: 'http',
                    nexusUrl: '<NEXUS_IP>:8081',
                    groupId: 'in.reyaz', version: '8.3.3-SNAPSHOT',
                    repository: 'hotstar', credentialsId: 'nexus',
                    artifacts: [[artifactId: 'myapp', classifier: '',
                                 file: 'target/myapp.war', type: 'war']]
                )
            }
        }
        stage('Deployment') {
            steps {
                deploy adapters: [tomcat9(credentialsId: 'tomcat', url: 'http://<TOMCAT_IP>:8080')],
                       contextPath: 'myapp', war: '**/*.war'
            }
        }
    }
}
```

The full script lives in [`DevOps_Project/Jenkins_Pipeline/Jenkins_Pipeline.txt`](DevOps_Project/Jenkins_Pipeline/Jenkins_Pipeline.txt).

---

## 📸 Results & Screenshots

| Stage | Evidence |
|---|---|
| **Jenkins pipeline – all 8 stages green** | ![Pipeline](DevOps_Project/Screenshorts/Jenkins_SS/Pipeline1.png) |
| **SonarQube Quality Gate – Passed** | ![Quality Gate](DevOps_Project/Screenshorts/Sonar_SS/Project_status.png) |
| **SonarQube quality-gate history** | ![Sonar History](DevOps_Project/Screenshorts/Sonar_SS/Sonar3.png) |
| **Nexus – `myapp.war` stored as snapshot** | ![Nexus](DevOps_Project/Screenshorts/Nexus_SS/Nexus6.png) |
| **AWS EC2 – 4 running instances** | ![EC2](DevOps_Project/Screenshorts/Tomcat_SS/EC2_AWS.png) |
| **Live application on Tomcat** | ![App](DevOps_Project/Screenshorts/Tomcat_SS/Projects3.png) |

More screenshots (plugins, credentials, instance setup) are in the [`Screenshorts/`](DevOps_Project/Screenshorts) folder.

---

## 🔐 Security Considerations

This is a learning/demo environment. Before using the pattern in production, address the following:

- **No hard-coded secrets** – credentials are stored in the Jenkins Credentials store and injected with `withCredentials`; they never appear in the pipeline text. Replace the placeholder password in `Tomcat.sh` with a strong, unique value and never commit real ones.
- **Replace hard-coded IPs** in the pipeline with Jenkins environment variables or parameters.
- **Restrict security groups** – limit SSH to your own IP and expose Jenkins, Nexus and SonarQube only to trusted CIDRs.
- **Use HTTPS** – put an Application Load Balancer or reverse proxy with TLS in front of each service.
- **Lock down the Tomcat Manager** – `Tomcat.sh` removes the default localhost-only restriction so Jenkins can deploy remotely; restrict it to the Jenkins server IP instead.
- **Rotate default admin passwords** for Jenkins, SonarQube and Nexus.
- **Do not publish screenshots** containing public IPs, account IDs or tokens.

---

## 🧯 Troubleshooting & Lessons Learned

The Jenkins history shows several failed runs (#4–#6) before the first green build. Typical causes and fixes:

| Problem | Cause | Fix |
|---|---|---|
| SonarQube fails to start | Insufficient memory / ran as root | Use a 4 GB+ instance and a non-root `sonar` user |
| `Nexus Authentication Test` returns 401 | Wrong credential ID or password | Re-save the `nexus` credential in Jenkins |
| Nexus upload fails with 400 | Repository version policy mismatch | Use a **Snapshot** repo for `-SNAPSHOT` versions |
| Tomcat deploy returns 403 | Manager role / remote access not enabled | Add `manager-script` role and relax `context.xml` `RemoteAddrValve` |
| SonarQube step can't connect | Server name mismatch | The name in *Manage Jenkins → System* must equal `sonar` in the pipeline |
| Maven compile warnings on Java 21 | Source/target set to 1.8 | Update `maven.compiler.source/target` (see improvements) |

**Key takeaways:** separate each tool onto its own host, validate connectivity before long stages (hence the dedicated Nexus auth test), and keep secrets out of code.

---

## 🔮 Future Improvements

- [ ] **GitHub webhook** to trigger the pipeline automatically on every push
- [ ] Move the pipeline to a **`Jenkinsfile` stored in the repo** (true Pipeline-as-Code)
- [ ] Fail the build on a **Quality Gate failure** using `waitForQualityGate`
- [ ] Provision infrastructure with **Terraform** instead of manual EC2 launches
- [ ] **Containerise** the app with Docker and deploy to ECS/EKS
- [ ] Add **Slack/Email notifications** for build status
- [ ] Add **Jenkins agents** instead of running builds on the controller
- [ ] Upgrade tests to **JUnit 5** and add coverage reporting (JaCoCo → SonarQube)
- [ ] Add **Prometheus + Grafana** monitoring
- [ ] Introduce **blue/green or rolling deployments**

---

## 🙏 Credits

The sample Java web application is based on the open-source project [`ReyazShaik/java-project-maven-new`](https://github.com/ReyazShaik/java-project-maven-new). The focus of this repository is the **DevOps pipeline, infrastructure and automation** around it, not the application code. The demo UI uses third-party branded assets for demonstration purposes only; no ownership of these assets is claimed.

---

## 👤 Author

**PARKOTE ABUTALHA**
Final-year MCA student · Data, Cloud & DevOps enthusiast · Thane, Maharashtra, India

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/parkote-abutalha)
[![GitHub](https://img.shields.io/badge/GitHub-Follow-181717?logo=github&logoColor=white)](https://github.com/Abutalha2132)

⭐ If you found this project useful, please star the repository!
