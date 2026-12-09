# 🛡️ OWASP Juice Shop – CTF Challenge Solving

\<p align="center">   \<img src="[https://img.shields.io/badge/DEPI-Graduation%20Project-blue?style=for-the-badge](https://img.shields.io/badge/DEPI-Graduation%20Project-blue?style=for-the-badge)" />   \<img src="[https://img.shields.io/badge/Domain-Web%20Application%20Security-red?style=for-the-badge](https://img.shields.io/badge/Domain-Web%20Application%20Security-red?style=for-the-badge)" />   \<img src="[https://img.shields.io/badge/Platform-OWASP%20Juice%20Shop-orange?style=for-the-badge](https://img.shields.io/badge/Platform-OWASP%20Juice%20Shop-orange?style=for-the-badge)" />   \<img src="[https://img.shields.io/badge/Environment-Kali%20Linux-black?style=for-the-badge](https://img.shields.io/badge/Environment-Kali%20Linux-black?style=for-the-badge)" /> \</p>

\<p align="center">   \<strong>A Practical Web Application Penetration Testing & CTF Challenge-Solving Project\</strong> \</p>

\<p align="center">   Developed as a Cybersecurity Graduation Project under the   \<strong>Digital Egypt Pioneers Initiative (DEPI)\</strong>. \</p>

---

## 📌 Table of Contents

- [1. Project Overview](#-1-project-overview)
- [2. Project Objectives](#-2-project-objectives)
- [3. Project Scope](#-3-project-scope)
- [4. Project Roadmap](#-4-project-roadmap)
- [5. Technologies and Tools](#-5-technologies-and-tools)
- [6. Testing Environment Setup](#-6-testing-environment-setup)
- [7. Understanding the Target Application](#-7-understanding-the-target-application)
- [8. Challenge Discovery and Research](#-8-challenge-discovery-and-research)
- [9. Challenge-Solving Methodology](#-9-challenge-solving-methodology)
- [10. Security Testing Techniques](#-10-security-testing-techniques)
- [11. Challenge Categories](#-11-challenge-categories)
- [12. Technical Reporting](#-12-technical-reporting)
- [13. Evidence Collection](#-13-evidence-collection)
- [14. Project Workflow](#-14-project-workflow)
- [15. Challenge Progress](#-15-challenge-progress)
- [16. Repository Structure](#-16-repository-structure)
- [17. Learning Outcomes](#-17-learning-outcomes)
- [18. Team Collaboration](#-18-team-collaboration)
- [19. References and Learning Resources](#-19-references-and-learning-resources)
- [20. Presentation](#-20-presentation)
- [21. Disclaimer](#-21-disclaimer)
- [22. Acknowledgment](#-22-acknowledgment)

---

# 🎯 1. Project Overview

The **OWASP Juice Shop CTF Challenge Solving Project** is a practical cybersecurity graduation project focused on Web Application Security and Penetration Testing.

The project uses [OWASP Juice Shop](https://owasp.org/www-project-juice-shop/), an intentionally vulnerable web application developed for security training, demonstrations, and Capture The Flag (CTF) exercises.

Our team aims to solve as many as possible of the **186 CTF challenges** defined within the project's scope.

Throughout the project, we investigate web application behavior, identify potential security weaknesses, analyze HTTP communication, perform controlled exploitation, verify challenge completion, and document our findings in professional technical reports.

Rather than focusing only on theoretical knowledge, the project emphasizes practical testing, vulnerability understanding, problem-solving, and technical documentation.

## 🎯 2. Project Objectives

The main objectives are:

- Solve as many as possible of the 186 OWASP Juice Shop CTF challenges.
- Understand common web application security vulnerabilities.
- Practice real-world Web Application Penetration Testing methodologies.
- Understand HTTP requests, responses, headers, cookies, and parameters.
- Analyze client-side and server-side application behavior.
- Identify and investigate security weaknesses.
- Practice using Burp Suite and Browser Developer Tools.
- Understand vulnerability exploitation and verification.
- Document each solved challenge in a structured technical report.
- Collect screenshots and supporting evidence.
- Improve technical research, problem-solving, and teamwork skills.

## 🔍 3. Project Scope

The project focuses on practical testing within the OWASP Juice Shop environment.

The scope includes:

| Area                    | Description                                             |
| ----------------------- | ------------------------------------------------------- |
| Environment Setup       | Preparing Kali Linux, Docker, and Juice Shop            |
| Application Exploration | Understanding pages, features, and application behavior |
| Reconnaissance          | Investigating accessible application components         |
| HTTP Analysis           | Inspecting requests and responses                       |
| Vulnerability Testing   | Investigating potential security weaknesses             |
| Exploitation            | Performing controlled challenge-solving activities      |
| Verification            | Confirming successful challenge completion              |
| Reporting               | Preparing individual challenge reports                  |
| Evidence                | Collecting screenshots and technical proof              |

The project is conducted within an isolated and authorized training environment.

## 🗺️ 4. Project Roadmap

The project follows a structured development and testing roadmap.

```mermaid
flowchart TD
    A["Project Planning"] --> B["Environment Preparation"]
    B --> C["Docker Configuration"]
    C --> D["OWASP Juice Shop Deployment"]
    D --> E["Application Exploration"]
    E --> F["Challenge Identification"]
    F --> G["Security Research"]
    G --> H["Practical Testing"]
    H --> I["Challenge Verification"]
    I --> J["Technical Reporting"]
    J --> K["Evidence Collection"]
    K --> L["Final Documentation"]
    L --> M["Project Presentation"]
```

### Project Phases

**Phase 1 – Planning**

- Define project objectives and scope.
- Identify the testing platform.
- Establish the challenge-solving workflow.
- Distribute responsibilities among team members.

**Phase 2 – Environment Setup**

- Prepare Kali Linux inside VMware.
- Install and configure Docker.
- Download the OWASP Juice Shop image.
- Create and run the application container.
- Verify application accessibility.

**Phase 3 – Application Exploration**

- Explore the application interface.
- Understand available features.
- Inspect application behavior.
- Identify the challenge categories.

**Phase 4 – Challenge Solving**

- Investigate individual challenges.
- Research relevant vulnerabilities.
- Analyze application behavior.
- Perform practical testing.
- Verify successful solutions.

**Phase 5 – Documentation**

- Prepare technical reports.
- Capture supporting screenshots.
- Organize challenge evidence.
- Upload completed reports to GitHub.

**Phase 6 – Final Delivery**

- Review project documentation.
- Organize repository contents.
- Prepare the presentation.
- Demonstrate practical project results.

## 🧰 5. Technologies and Tools

The following tools and technologies are used in the project.

| Tool                    | Purpose                                           |
| ----------------------- | ------------------------------------------------- |
| Kali Linux              | Main penetration testing environment              |
| VMware                  | Running Kali Linux in a virtual machine           |
| Docker                  | Deploying and managing Juice Shop                 |
| OWASP Juice Shop        | Vulnerable target web application                 |
| Burp Suite              | HTTP interception and request analysis            |
| Browser Developer Tools | Inspecting frontend behavior and network activity |
| Firefox                 | Accessing and testing the web application         |
| Git                     | Version control                                   |
| GitHub                  | Source repository and project documentation       |
| Markdown                | Technical documentation and README files          |

### Main Testing Tools

**Burp Suite**

Used to:

- Intercept HTTP requests and responses.
- Inspect application communication.
- Modify request parameters.
- Replay requests using Repeater.
- Investigate authentication and session behavior.

**Browser Developer Tools**

Used to:

- Inspect HTML and JavaScript.
- Analyze network requests.
- Examine cookies and browser storage.
- Investigate frontend behavior.
- Debug client-side functionality.

**Docker**

Used to:

- Download application images.
- Create application containers.
- Start and stop the testing environment.
- Manage the Juice Shop deployment.

---

# ⚙️ 6. Testing Environment Setup

The testing environment is built using Kali Linux running inside VMware, with Docker used to deploy OWASP Juice Shop.

### 6.1 Environment Architecture

```mermaid
flowchart TD
    A["Host Machine - Windows"] --> B["VMware Workstation"]
    B --> C["Kali Linux"]
    C --> D["Docker Engine"]
    D --> E["OWASP Juice Shop Container"]
    E --> F["Web Application"]
    F --> G["Firefox Browser"]
    G --> H["Burp Suite Testing"]
```

### 6.2 Installing Docker on Kali Linux

Update the package repository:

```bash
sudo apt update
```

Install Docker:

```bash
sudo apt install -y docker.io
```

Enable and start the Docker service:

```bash
sudo systemctl enable docker --now
```

Verify the installation:

```bash
docker --version
```

Check the service status:

```bash
sudo systemctl status docker
```

> Note: These are the Kali Linux package installation instructions. Docker is already installed and configured in the project's current environment.

### 6.3 Downloading OWASP Juice Shop

Download the official Docker image:

```bash
sudo docker pull bkimminich/juice-shop
```

Verify downloaded images:

```bash
sudo docker images
```

### 6.4 Creating and Running the Container

For a new environment:

```bash
sudo docker run -d \
  --name juice-shop \
  -p 3000:3000 \
  bkimminich/juice-shop
```

For the existing project container:

```bash
sudo docker start juice-shop
```

Check running containers:

```bash
sudo docker ps
```

Display all containers:

```bash
sudo docker ps -a
```

### 6.5 Accessing the Application

Open Firefox and navigate to:

```text
http://localhost:3000
```

The Juice Shop application should now be accessible locally.

### 6.6 Accessing the Score Board

Navigate to:

```text
http://localhost:3000/#/score-board
```

The Score Board displays challenge information and tracks successfully completed challenges.

### 6.7 Environment Setup Evidence

The following screenshots document the environment preparation process.

| #  | Screenshot            | Description                          |
| -- | --------------------- | ------------------------------------ |
| 01 | Kali Linux VM         | Kali Linux running inside VMware     |
| 02 | Docker Version        | Verifying Docker installation        |
| 03 | Docker Service        | Confirming Docker is running         |
| 04 | Juice Shop Image      | Downloaded Docker image              |
| 05 | Docker Container      | Running Juice Shop container         |
| 06 | Application Interface | Accessing Juice Shop                 |
| 07 | Score Board           | Viewing the CTF challenge scoreboard |

**Environment Screenshots:**















---

# 🔎 7. Understanding the Target Application

OWASP Juice Shop is a deliberately insecure web application designed to demonstrate different types of web security vulnerabilities.

It provides:

- A realistic web application interface.
- User registration and authentication.
- Product browsing and shopping functionality.
- User feedback and reviews.
- Administrative functionality.
- REST API endpoints.
- A CTF Score Board.
- Challenges with different difficulty levels.

The platform allows learners to investigate how vulnerabilities affect application functionality and security.

Official website:

[https://owasp.org/www-project-juice-shop/](https://owasp.org/www-project-juice-shop/)

## 🧭 8. Challenge Discovery and Research

Finding the correct approach to a challenge is an important part of the project.

Our research process combines application exploration, technical investigation, documentation, and practical experimentation.

### 8.1 Where Do We Look for Information?

| Resource                         | How It Helps                                      |
| -------------------------------- | ------------------------------------------------- |
| Juice Shop Score Board           | Identifying available challenges                  |
| Official Companion Guide         | Understanding challenge concepts and hints        |
| OWASP Documentation              | Learning vulnerability fundamentals               |
| PortSwigger Web Security Academy | Studying attack techniques and practical examples |
| Application Interface            | Discovering functionality and possible weaknesses |
| Burp Suite                       | Investigating HTTP communication                  |
| Browser Developer Tools          | Understanding frontend behavior                   |

### 8.2 Research Workflow

1. Identify the challenge from the Score Board.
2. Read the challenge description and available hints.
3. Identify the related application functionality.
4. Research the underlying vulnerability.
5. Inspect relevant application requests and responses.
6. Develop a testing hypothesis.
7. Test the hypothesis in the authorized lab.
8. Verify the result.

### 8.3 Official Learning Resources

- [OWASP Juice Shop Companion Guide](https://pwning.owasp-juice.shop/)
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)
- [PortSwigger Web Security Academy](https://portswigger.net/web-security/)
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)

---

# 🧪 9. Challenge-Solving Methodology

Each challenge follows a structured technical workflow.

```mermaid
flowchart TD
    A["Challenge Identification"] --> B["Read Description and Hints"]
    B --> C["Application Exploration"]
    C --> D["Vulnerability Research"]
    D --> E["Inspect HTTP Traffic"]
    E --> F["Develop Testing Hypothesis"]
    F --> G["Perform Practical Testing"]
    G --> H{"Challenge Solved?"}
    H -->|No| I["Analyze Results and Refine Approach"]
    I --> E
    H -->|Yes| J["Verify Completion"]
    J --> K["Capture Screenshots"]
    K --> L["Prepare Technical Report"]
    L --> M["Upload to GitHub"]
```

### Step 1 – Challenge Identification

Identify the target challenge and understand its description.

### Step 2 – Application Exploration

Explore the relevant application pages and functions.

### Step 3 – Vulnerability Research

Understand the vulnerability and investigate possible testing approaches.

### Step 4 – HTTP Traffic Analysis

Inspect relevant HTTP requests and responses using Burp Suite.

### Step 5 – Practical Testing

Perform controlled testing to validate the identified weakness.

### Step 6 – Verification

Confirm that the application registers the challenge as solved.

### Step 7 – Documentation

Prepare a technical report and collect supporting screenshots.

---

# 🛠️ 10. Security Testing Techniques

The project involves investigating different web application security concepts.

### HTTP Request and Response Analysis

Understanding:

- HTTP methods.
- Request URLs.
- Headers.
- Query parameters.
- Request bodies.
- Response status codes.
- Cookies and session information.

### Authentication Testing

Investigating:

- Login functionality.
- Authentication behavior.
- Password-related weaknesses.
- Session management.
- Authentication-related application logic.

### Authorization and Access Control Testing

Investigating:

- User permissions.
- Access restrictions.
- Protected application resources.
- Unauthorized access possibilities.

### Injection Testing

Investigating how application input is processed and how improper input handling may affect backend operations.

### Cross-Site Scripting (XSS)

Investigating how untrusted input may be processed and rendered by the browser.

### API Security Testing

Investigating:

- API endpoints.
- Request parameters.
- Response data.
- Authentication and authorization behavior.

> The techniques above describe areas of investigation. Individual reports document the specific methods actually used for each challenge.

---

# 🗂️ 11. Challenge Categories

The project covers different areas of web application security, including:

| Category                   | Description                                |
| -------------------------- | ------------------------------------------ |
| Injection                  | Investigating unsafe input processing      |
| Cross-Site Scripting (XSS) | Investigating client-side script injection |
| Broken Authentication      | Investigating authentication weaknesses    |
| Broken Access Control      | Investigating unauthorized access          |
| Security Misconfiguration  | Investigating insecure configurations      |
| Sensitive Data Exposure    | Investigating exposed information          |
| Other Vulnerabilities      | Additional application security weaknesses |

Each challenge is investigated individually and documented according to its technical nature.

---

# 📝 12. Technical Reporting

Every successfully solved challenge is documented in an individual PDF report.

The reports provide a technical record of the testing process and the discovered vulnerability.

### Report Documentation Includes

- Challenge identification.
- Vulnerability description.
- Technical analysis.
- Testing methodology.
- Practical exploitation details.
- Relevant HTTP requests and responses.
- Screenshots and evidence.
- Verification of successful completion.
- Security impact and relevant recommendations.

### Reporting Process

```mermaid
flowchart TD
    A["Challenge Solved"] --> B["Collect Technical Information"]
    B --> C["Capture Screenshots"]
    C --> D["Analyze Results"]
    D --> E["Prepare PDF Report"]
    E --> F["Review Report"]
    F --> G["Upload to GitHub"]
```

### Challenge Reports Repository

All completed challenge reports are organized in:

[`Challenge-Reports/`](Challenge-Reports/)

Reports are grouped into categories to make reviewing and navigation easier.

---

# 📸 13. Evidence Collection

Evidence is an essential part of the project because it supports the practical testing and reporting process.

The Evidence directory contains screenshots documenting both the testing environment and individual challenge-solving activities.

### Evidence Structure

```text
Evidence/
│
├── README.md
│
├── 01-Environment-Setup/
│   ├── README.md
│   ├── 01-Kali-VM.png
│   ├── 02-Docker-Version.png
│   ├── 03-Docker-Service.png
│   ├── 04-Juice-Shop-Image.png
│   ├── 05-Juice-Shop-Container.png
│   ├── 06-Juice-Shop-Application.png
│   └── 07-Juice-Shop-Scoreboard.png
│
└── 02-Challenges/
    ├── README.md
    └── Challenge Screenshots
```

### Evidence Types

- Environment setup screenshots.
- Application interface screenshots.
- Burp Suite request and response screenshots.
- Vulnerability testing screenshots.
- Successful challenge completion screenshots.

[Explore Project Evidence](Evidence/)

---

# 🔄 14. Project Workflow

The following diagram summarizes the complete project lifecycle.

```mermaid
flowchart TD
    A["Planning and Team Organization"] --> B["Kali Linux and Docker Setup"]
    B --> C["Deploy OWASP Juice Shop"]
    C --> D["Explore Application"]
    D --> E["Identify CTF Challenges"]
    E --> F["Research Vulnerabilities"]
    F --> G["Perform Security Testing"]
    G --> H["Verify Challenge Completion"]
    H --> I["Write Technical Reports"]
    I --> J["Collect Evidence"]
    J --> K["Upload Reports to GitHub"]
    K --> L["Review and Presentation"]
```

---

# 📊 15. Challenge Progress

The project aims to solve and document as many as possible of the 186 challenges defined in the project scope.

Progress is tracked through the Juice Shop Score Board and the completed technical reports.

| Metric                            | Status                  |
| --------------------------------- | ----------------------- |
| Total Challenges in Project Scope | 186                     |
| Solved Challenges                 | In Progress             |
| Challenge Reports                 | Available in Repository |
| Evidence Collection               | In Progress             |
| Documentation                     | In Progress             |

> Challenge statistics should be updated using verified Score Board results and completed reports.

---

# 📁 16. Repository Structure

The GitHub repository is organized to make project documentation, reports, evidence, and presentation materials easy to access.

```text
OWASP-Juice-Shop-CTF/
│
├── README.md
│
├── Documentation/
│
├── Challenge-Reports/
│   ├── Injection/
│   ├── XSS/
│   ├── Authentication/
│   ├── Access-Control/
│   └── Other-Challenges/
│
├── Evidence/
│   ├── README.md
│   ├── 01-Environment-Setup/
│   └── 02-Challenges/
│
└── Presentation/
```

### Main Directories

| Directory            | Purpose                                       |
| -------------------- | --------------------------------------------- |
| `Documentation/`     | Project planning and supporting documentation |
| `Challenge-Reports/` | Individual PDF challenge reports              |
| `Evidence/`          | Screenshots and testing evidence              |
| `Presentation/`      | Project presentation materials                |

---

# 🎓 17. Learning Outcomes

Through this project, the team gains practical experience in:

- Web Application Penetration Testing.
- Understanding common web vulnerabilities.
- HTTP protocol analysis.
- Request and response manipulation.
- Authentication and authorization testing.
- Burp Suite usage.
- Browser Developer Tools.
- Docker container management.
- Vulnerability research.
- Technical report writing.
- Evidence collection.
- Git and GitHub collaboration.

The project also strengthens analytical thinking, technical research, and collaborative problem-solving.

---

# 👥 18. Team Collaboration

This project is a collaborative graduation project developed as part of the Digital Egypt Pioneers Initiative (DEPI).

Team members contribute to:

- Challenge identification.
- Vulnerability research.
- Practical challenge solving.
- Security analysis.
- Technical reporting.
- Evidence collection.
- Documentation and project organization.

Each member works on assigned challenges, and completed work is consolidated into the shared GitHub repository.

---

# 📚 19. References and Learning Resources

The following resources support the technical and educational aspects of this project.

| Resource                                                                | Purpose                                       |
| ----------------------------------------------------------------------- | --------------------------------------------- |
| [OWASP Juice Shop](https://owasp.org/www-project-juice-shop/)           | Target application and CTF platform           |
| [Official Companion Guide](https://pwning.owasp-juice.shop/)            | Challenge guidance and technical explanations |
| [OWASP Top 10](https://owasp.org/www-project-top-ten/)                  | Common web application security risks         |
| [OWASP WSTG](https://owasp.org/www-project-web-security-testing-guide/) | Web security testing methodology              |
| [PortSwigger Academy](https://portswigger.net/web-security/)            | Practical vulnerability learning              |
| [Kali Linux Documentation](https://www.kali.org/docs/)                  | Kali environment setup                        |
| [Docker Documentation](https://docs.docker.com/)                        | Docker installation and container management  |
| [Burp Suite Documentation](https://portswigger.net/burp/documentation)  | HTTP testing and analysis                     |

---

# 🎥 20. Presentation

The final project presentation summarizes the project objectives, testing environment, methodology, challenge-solving process, and practical results.

**Project Presentation:**

[View OWASP Juice Shop CTF Presentation on Gamma](https://gamma.app/docs/OWASP-Juice-Shop-CTF-Challenge-Solving-m0w47arxdzsjwvy)

---

# ⚠️ 21. Disclaimer

This project is conducted strictly for educational and cybersecurity training purposes.

All penetration testing and exploitation activities are performed within the intentionally vulnerable OWASP Juice Shop environment under authorized conditions.

The techniques demonstrated in this project must not be used against systems or applications without explicit authorization.

---

# 🙏 22. Acknowledgment

Special thanks to the **Digital Egypt Pioneers Initiative (DEPI)** for providing the training opportunity and supporting practical cybersecurity learning.

We also acknowledge the OWASP community for developing and maintaining OWASP Juice Shop as a valuable open-source security training platform.

---

\<p align="center">   \<strong>OWASP Juice Shop – CTF Challenge Solving\</strong>   \<br/>   Cybersecurity | Web Application Penetration Testing   \<br/>   Digital Egypt Pioneers Initiative (DEPI) \</p>

\<p align="center">   \<em>Learn • Investigate • Test • Verify • Document\</em> \</p>
