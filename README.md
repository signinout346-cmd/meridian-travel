# Meridian Travel: Docker + Jenkins + AWS

## 1. Run locally
    docker compose up -d --build        # site at http://localhost
    HOST_PORT=8081 docker compose up -d --build   # if port 80 is busy

## 2. Jenkins (CI/CD)
Push this folder to a GitHub repo. Install Jenkins on the same machine as Docker, then:
    sudo usermod -aG docker jenkins && sudo systemctl restart jenkins
In Jenkins: New Item > Pipeline > "Pipeline script from SCM" > Git > your repo URL > branch main > Save > Build Now.
Stages: Checkout, Build Image, Smoke Test, Deploy.

## 3. AWS (EC2)
1. Launch an Ubuntu 22.04 EC2 instance (t2.micro or t3.small).
2. Security group inbound: 22 (your IP), 80 (anywhere), 8080 (your IP, Jenkins).
3. SSH in and install Docker and Jenkins:
       sudo apt update && sudo apt install -y docker.io git openjdk-17-jre curl
       sudo systemctl enable --now docker
       # install Jenkins from https://www.jenkins.io/doc/book/installing/linux/
       sudo usermod -aG docker jenkins && sudo systemctl restart jenkins
4. Open http://<EC2-public-IP>:8080, finish Jenkins setup, create the pipeline job (step 2), click Build Now.
5. Your site is live at http://<EC2-public-IP>

Tip: attach an Elastic IP so the address never changes. Stop the instance when not in use to avoid charges.

## 4. How to change the website later
1. Open `index.html` in Notepad or VS Code. Text, prices and destinations are easy to find: search (Ctrl+F) for the words you see on the page.
2. Save the file, then rebuild: `docker compose up -d --build` and refresh the browser (Ctrl+F5).
3. Once Jenkins is set up, push the change to GitHub (`git add . && git commit -m "update" && git push`) and Jenkins rebuilds and redeploys automatically.
