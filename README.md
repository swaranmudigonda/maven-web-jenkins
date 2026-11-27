# Q4 Maven Web Project

This project packages `src/main/webapp/index.html` into
`target/maven-web-jenkins.war`. Run the following commands from the folder
containing `pom.xml`.

## Push to GitHub

Create an empty GitHub repository named `maven-web-jenkins`. Replace
`YOUR_USERNAME` before running these commands.

```bash
git init
git add .
git commit -m "Add Maven web project and Jenkins pipeline"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/maven-web-jenkins.git
git push -u origin main
```

## Freestyle job

Create `MavenWeb_Build`. Under Source Code Management, select Git, enter your
repository URL, and select branch `*/main`. Add three **Invoke top-level Maven
targets** steps using the configured Maven installation, with goals `clean`,
`install`, and `package` in that order. Under **Post-build Actions**, choose
**Archive the artifacts** and enter `target/*.war`.

## Pipeline job

Create `MavenWeb_Pipeline`. Select **Pipeline script from SCM**, choose Git,
enter the same repository URL and branch, and set **Script Path** to
`Jenkinsfile`. The script uses Windows batch steps and expects a Maven tool
named `Maven3`. If the exam machine uses `MAVEN-HOME`, change the name in
`Jenkinsfile` to match. Click **Build Now** and check Console Output for
`BUILD SUCCESS` and `Finished: SUCCESS`. Download the WAR from the build's
archived artifacts.

The stages mirror the lab record. Maven's `install` goal already builds the WAR,
so the separate `package` stage builds it again.

## Optional Tomcat check

If the exam asks for deployment, deploy `maven-web-jenkins.war` to your lab
Tomcat instance. With Tomcat's default WAR-based context path, open
`/maven-web-jenkins/` on the Tomcat host and port.
