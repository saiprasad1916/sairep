
# JavaScript Code Analysis using SonarQube (Ubuntu Environment)

This documentation provides a step-by-step breakdown of the commands executed to install dependencies, build a JavaScript (Angular) project, and analyze it with **SonarQube** for code quality testing.

---

## **1. Java Installation and Configuration**

Check Java version and install **OpenJDK 8**, required for SonarQube 6.7.7.

```bash
java -v
java
java --version
sudo apt install java 8
sudo apt update
sudo apt install openjdk-8-jdk -y
sudo update-alternatives --config java
java -version
```

### Explanation:
- `java --version`: Verifies the currently installed Java version.
- `sudo apt install openjdk-8-jdk -y`: Installs OpenJDK 8 (Java Development Kit).
- `sudo update-alternatives --config java`: Allows switching between multiple installed Java versions.
- SonarQube 6.7.7 supports **Java 8**, hence switching from Java 17 to 8 was necessary.

---

## **2. Node.js and NPM Installation**

SonarQube supports JavaScript/TypeScript code scanning through Node.js. Install Node.js and NPM to build and manage Angular apps.

```bash
sudo apt install nodejs npm unzip wget
node -v
npm -v
```

### Explanation:
- Installs Node.js, NPM, and essential utilities like `unzip` and `wget`.
- `node -v` and `npm -v` verify installation.

---

## **3. Clone Angular Project from GitHub**

```bash
git clone https://github.com/Ai-TechNov/AngularCalculator.git
ls
cd AngularCalculator/
ls
```

### Explanation:
- Clones the **Angular Calculator** project from GitHub.
- Navigates to the project directory to prepare for dependency installation.

---

## **4. Install Project Dependencies and Build**

```bash
npm install
npm run build
```

### Explanation:
- `npm install`: Installs all required Node.js modules listed in `package.json`.
- `npm run build`: Compiles the Angular project and generates a production-ready build inside the `dist/` folder.

---

## **5. Install and Configure SonarQube**

Download and set up **SonarQube 6.7.7**.

```bash
cd
wget https://binaries.sonarsource.com/Distribution/sonarqube/sonarqube-6.7.7.zip
sudo apt install unzip -y
unzip sonarqube-6.7.7.zip
cd sonarqube-6.7.7/bin/linux-x86-64/
./sonar.sh start
./sonar.sh status
```

### Explanation:
- Downloads the SonarQube 6.7.7 binary.
- Extracts the ZIP file and navigates to the Linux binaries.
- Starts the SonarQube service using `./sonar.sh start`.
- `./sonar.sh status` verifies whether the service is running.

---

## **6. Configure Project for SonarQube Analysis**

Inside the Angular project, create or edit a `sonar-project.properties` file:

```bash
cd ../..
cd AngularCalculator/
vi sonar-project.properties
```

### Sample Configuration File (`sonar-project.properties`):

```properties
sonar.projectKey=AngularCalculator
sonar.projectName=Angular Calculator
sonar.projectVersion=1.0
sonar.sources=src
sonar.language=js
sonar.sourceEncoding=UTF-8
sonar.host.url=http://localhost:9000
sonar.login=admin
```

### Explanation:
- Defines project metadata and SonarQube server connection details.
- `sonar.sources=src` specifies the folder containing JavaScript/TypeScript files to scan.

---

## **7. Install Sonar Scanner and Run Analysis**

```bash
sudo npm install -g sonar-scanner
sonar-scanner -v
sonar-scanner
```

### Explanation:
- `sonar-scanner` is a command-line utility that sends the source code to SonarQube for analysis.
- `sonar-scanner -v` checks if the scanner was installed successfully.
- `sonar-scanner` runs the analysis using the configuration from `sonar-project.properties`.

---

## **8. View Analysis Results**

After successful execution, open your web browser and visit:

```
http://<your-ec2-public-ip>:9000
```
Login with default credentials:
- Username: **admin**
- Password: **admin**

You can now view **code quality metrics**, **bugs**, **vulnerabilities**, and **code smells** for your JavaScript project.

---

## **9. Command History Reference**

```bash
history
```

This command prints all the executed commands in your current shell session. Useful for documentation, debugging, or reproducing a setup.

---

## **Summary**

| Step | Task | Command Summary |
|------|------|------------------|
| 1 | Install Java 8 | `sudo apt install openjdk-8-jdk -y` |
| 2 | Install Node.js/NPM | `sudo apt install nodejs npm -y` |
| 3 | Clone Repo | `git clone <repo_url>` |
| 4 | Build Angular App | `npm install && npm run build` |
| 5 | Install SonarQube | `wget`, `unzip`, `./sonar.sh start` |
| 6 | Configure Project | Edit `sonar-project.properties` |
| 7 | Run Scanner | `sonar-scanner` |

---

## **Outcome**

After completing these steps, the **Angular JavaScript project** has been successfully analyzed in **SonarQube** for:
- Code quality
- Maintainability
- Bug detection
- Vulnerability assessment

This setup establishes a solid foundation for integrating SonarQube analysis into CI/CD pipelines like Jenkins, GitHub Actions, or GitLab CI.

---

**Author:** *Automated Documentation Generated via Command History*  
**Environment:** Ubuntu EC2 Instance (Java 8 + Node.js + SonarQube 6.7.7)
