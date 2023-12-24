Welcome to the 73772114187 wiki!

# Assignment-1

## Q1: Virtualization
### 1.Download and install Virtual Box 2M
Visit the official [VirtualBox website](https://www.virtualbox.org/) and download the installer for your operating system. Follow the installation instructions.
![image](https://github.com/Rockgowtham/73772114187/assets/112768839/e5a04a13-2570-4468-8a91-75b70bccb7e1)
### 2.Download the Ubuntu VM from osboxes.org (https://www.osboxes.org/) 2M
###    a.Image: Ubuntu 23.10 Mantic Minotaur
###    b.Type: VirtualBox (VDI) 64bit

1)Visit [osboxes.org](https://www.osboxes.org/).

2)Navigate to the "Ubuntu" section.

3)Download the Ubuntu 23.10 Mantic Minotaur VirtualBox (VDI) image.
![image](https://github.com/Rockgowtham/73772114187/assets/112768839/e064c028-4a29-4060-bd41-00452f6d9014)

### 3.Import the Ubuntu VM in the virtual box by creating a new VM 3M

1)Open VirtualBox and click on "New" to create a new virtual machine.

2)Enter a name for the VM (e.g., Ubuntu 23.10).

3)Choose "Linux" as the type and "Ubuntu (64-bit)" as the version.

4)Click "Next" and allocate memory (RAM) for the VM.

5)Choose "Use an existing virtual hard disk file" and select the downloaded VDI file.

6)Click "Create" to finish creating the VM.

7)Select the newly created VM and click "Start" to launch the Ubuntu VM.
![image](https://github.com/Rockgowtham/73772114187/assets/112768839/16218a35-c120-4d5c-8888-ca5ce14e689f)


### 4.Take the screenshot of the login screen of the Ubuntu OS. (This needs to be documented in the GitHub Wiki) 1M
Once the VM is started, it will boot into the Ubuntu login screen.
![image](https://github.com/Rockgowtham/73772114187/assets/112768839/cdaa9f86-3c70-41cf-a3ca-2a7b24a36336)


## Q2: Git + GitHub 8M
### 1.Install Git in the Ubuntu VM and take the screenshot of git version that you have installed. 1M

**Install Git**
sudo apt update
sudo apt install git -y

**Verify Git version**
git --version

![image](https://github.com/Rockgowtham/73772114187/assets/112768839/a997dd1f-939b-4efb-b76e-3d93819b489f)
### 2.Create GitHub account with personal mail ID. 1M
Visit [GitHub](https://github.com/) and sign up for an account using your personal email.
![image](https://github.com/Rockgowtham/73772114187/assets/112768839/14f98d93-a677-48e4-855c-a0488954d5f5)
### 3.Create a remote repo in Github account with the name as register_number. 1M
1)Log in to your GitHub account.

2)Click the "+" icon in the top right corner and choose "New repository."

3)Set the repository name as register_number and follow the instructions to create the repository.

![image](https://github.com/Rockgowtham/73772114187/assets/112768839/0d2c619a-db2d-438d-86df-e84710e3d989)
### 4.Create a file with in the format register_number.txt: 1M
### a.Name:
### b.Department:
### c.Year:
### d.Register Number:
### e.Area of Interest:
Create a file named register_number.txt with the specified format using a text editor of your choice.
![Screenshot (57)](https://github.com/Rockgowtham/73772114187/assets/112768839/4dc9ac87-cb14-4ed6-8aba-4d8df3a099bb)
### 5.Add the file to the staging area. 1M
**Inside the directory where the file is located**
git add register_number.txt
![Screenshot (57)](https://github.com/Rockgowtham/73772114187/assets/112768839/19e063cb-6a08-4e05-a659-8b7ddeddb467)
### 6.Commit the file to the repo. 1M
git commit -m "Add register_number.txt file"
![Screenshot (57)](https://github.com/Rockgowtham/73772114187/assets/112768839/c16d1bd2-744f-424b-b672-be6ef2e42b42)
### 7.Push the file to the remote repo. 1M
git push origin master
![Screenshot (57)](https://github.com/Rockgowtham/73772114187/assets/112768839/39ef3f58-259c-419b-8cb6-dc05798bb232)
![Screenshot (56)](https://github.com/Rockgowtham/73772114187/assets/112768839/8e96ff3f-caca-4640-bba4-100ac2ddc189)
![Screenshot (55)](https://github.com/Rockgowtham/73772114187/assets/112768839/a37e1fe4-fc0d-47dd-8cb4-2a8068755ec8)
### 8.Add the screenshot for each step in GitHub Wiki with the topics and commands. 1M
Screenshots Added Sucessfully.


## Q3: Jenkins 8M
### 1.Download and install Jenkins in the Ubuntu VM 2M
**Update package list**
sudo apt update

**Install Java Development Kit (JDK)**
sudo apt install openjdk-8-jdk -y

**Import the GPG keys of the Jenkins repository**
wget -q -O - https://pkg.jenkins.io/debian-stable/jenkins.io.key | sudo apt-key add -

**Add the Jenkins repository to the system**
sudo sh -c 'echo deb http://pkg.jenkins.io/debian-stable binary/ > /etc/apt/sources.list.d/jenkins.list'

**Update the package list again**
sudo apt update

**Install Jenkins**
sudo apt install jenkins -y

**Start Jenkins service**
sudo systemctl start jenkins

**Enable Jenkins to start on boot**
sudo systemctl enable jenkins

![Screenshot from 2023-11-15 21-13-58](https://github.com/Rockgowtham/73772114187/assets/112768839/7856ade0-b1ee-49e6-9ce3-912be3a38bb6)
![Screenshot from 2023-11-15 21-37-51](https://github.com/Rockgowtham/73772114187/assets/112768839/3cec938e-1ed1-4344-ba8c-15441097cc94)
### 2.Configure Jenkins with the user name of your register number and take the screenshot of the homepage 3M
![Screenshot (58)](https://github.com/Rockgowtham/73772114187/assets/112768839/b2e32cb4-21e5-42fc-a3b8-1ced0af5143a)
### 3.Create a freestyle project with the name of REGISTER_NUMBER_CI_JOB to display your register number using echo command 2M
![Screenshot (59)](https://github.com/Rockgowtham/73772114187/assets/112768839/882696a3-97ce-4bb6-ac1b-8d6992eaf7f8)
### 4.Add the screenshot for each step in GitHub Wiki with the topics and commands. 1M
Screenshots Added Successfully.

## Q4: Create react app 8M
### 1.Create a basic react app 2M

**npx create-react-app my-react-app**
**cd my-react-app**

![Screenshot (62)](https://github.com/Rockgowtham/73772114187/assets/112768839/4d61b136-eb2f-4ee2-839f-8e3d5ad8a462)
### 2.Edit the app to display the below mentioned details: 2M
### a.Name:
### b.Department:
### c.Year:
### d.Register Number:
### e.Area of Interest:

Edit the src/App.js file to include the specified details:
**nano src/App.js**

![image](https://github.com/Rockgowtham/73772114187/assets/112768839/43b1a694-31f6-483f-a99a-bcc486d7db19)
### 3.Test the app locally and take the screenshot 1M

Open your browser and go to http://localhost:3000/. Verify that the app displays the specified details. Take a screenshot.

**npm start**

![Screenshot (63)](https://github.com/Rockgowtham/73772114187/assets/112768839/52ccc0e5-d38c-4039-bbf8-47c7b8efd9de)
### 4.Deploy the same app in Github Pages 2M

**npm install gh-pages --save-dev**

Add the following scripts to your package.json file:
// package.json
{
  "scripts": {
    "predeploy": "npm run build",
    "deploy": "gh-pages -d build",
    // ... other scripts
  }
}

**npm run deploy**


![Screenshot (65)](https://github.com/Rockgowtham/73772114187/assets/112768839/a8b79693-56e2-4915-aed4-36c14a454903)
![Screenshot (66)](https://github.com/Rockgowtham/73772114187/assets/112768839/380ca688-06d1-4145-8595-19a83f2fdd4d)
Git Deployed Page Link:-[Click Here](https://rockgowtham.github.io/73772114187/)
### 5.Add the screenshot for each step in GitHub Wiki with the topics and commands 1M
**Screenshots Added Successfully.**

## Q5: Deploy the app in Github Pages via Jenkins 9M
### 1.Create a new freestyle job in Jenkins with the name of REGISTER_NUMBER_REACT_JOB 3M
![Screenshot (96)](https://github.com/Rockgowtham/73772114187/assets/112768839/c28f8aa0-1f5d-4868-82cc-905a2a95f462)
![Screenshot (97)](https://github.com/Rockgowtham/73772114187/assets/112768839/f3801402-19a7-47af-895e-9f046055fcaf)
### 2.Automate the deployment of above created code in this job. The job should be successfully executed 3M
![Screenshot (99)](https://github.com/Rockgowtham/73772114187/assets/112768839/5f6421a7-6af0-48ec-bb59-097d9fbad67c)
### 3.Add the screenshot for each step in GitHub Wiki with the topics and commands 3M
Screenshots Added Successfully...


## Q6: Video Creation Assignment: DevOps in 3 Minutes: 9M
### Create a concise and engaging 3-minute video that provides a comprehensive overview of any one of the topics in the given syllabus of DevOps.

**My Topic for video creation is ANSIBLE- The Powerful Automation Tool**

GOOGLE DRIVE LINK :-[Click Here](https://drive.google.com/file/d/1eEErwZ5iqoeKHlAsRj1ByDDMbNaMwf9Z/view?usp=drive_link)


# Assignment #2

## Q1: Configuration Management | Ansible 8M
### 1.Download and install Ansible in the Ubuntu VM 1M
**Update package list**
sudo apt update

**Install Ansible**
sudo apt install ansible -y

![Screenshot (70)](https://github.com/Rockgowtham/73772114187/assets/112768839/f9539bc6-4338-403d-9181-91da80474500)
### 2.Write a playbook to perform the below mentioned things: 5M
### a.Create a file named Registration_Number.txt 
### b.Create a file named Registration_Number
### c.Install the package called tree
Create a new file named ansible_playbook.yml with the above content.
![Screenshot (71)](https://github.com/Rockgowtham/73772114187/assets/112768839/9bd3213f-ba37-4e60-82bf-d7a5df91f326)
### 3.Commit the Ansible playbook to GitHub repo 1M
**Initialize a new Git repository (if not already initialized)**
git init

**Add the playbook to the staging area**
git add ansible_playbook.yml

**Commit the changes**
git commit -m "Add Ansible playbook to create files and install tree"

![Screenshot (72)](https://github.com/Rockgowtham/73772114187/assets/112768839/771e083a-b302-4ffc-b7b2-dffee1d848d6)
![Screenshot (73)](https://github.com/Rockgowtham/73772114187/assets/112768839/c9501b67-83bf-40d0-8bed-1678de94cef2)
### 4.Document all the steps with screenshots in GitHub Wiki 1M
Screenshots added Successfully.


## Q2: Containerization and Orchestration | Docker 7M
### 1.Download and install Docker in the Ubuntu VM 1M
**Update package list**
sudo apt update

**Install prerequisites**
sudo apt install apt-transport-https ca-certificates curl software-properties-common -y

**Add Docker's GPG key**
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg

**Add Docker repository**
echo "deb [signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

**Install Docker**
sudo apt update
sudo apt install docker-ce docker-ce-cli containerd.io -y

**Start Docker service**
sudo systemctl start docker

**Enable Docker to start on boot**
sudo systemctl enable docker

### 2.Create an account in DockerHub with the personal email ID 1M
Visit [DockerHub](https://hub.docker.com/) and sign up for an account using your personal email.
![Screenshot (77)](https://github.com/Rockgowtham/73772114187/assets/112768839/5ac7ff01-9737-4a59-836a-ac0169689935)
### 3.Do the following things in the Docker: 4M
### a.Pull the image called alpine
### b.Tag the alpine image with your register_number
### c.Push the new image to the dockerhub
**Pull the alpine image**
docker pull alpine

**Tag the alpine image with your register_number**
docker tag alpine your-dockerhub-username/register_number

**Push the new image to DockerHub**
docker login -u your-dockerhub-username
docker push your-dockerhub-username/register_number

![Screenshot (75)](https://github.com/Rockgowtham/73772114187/assets/112768839/bca77b01-6322-44ef-b2f6-9e4ca5a63086)
![Screenshot (76)](https://github.com/Rockgowtham/73772114187/assets/112768839/e31422e0-b029-4feb-a306-804deeb26a8b)
### 4.Document all the steps with screenshots in GitHub Wiki 1M
Screenshots added successfully.


## Q3: Prometheus 5M
### 1.Download and install Prometheus in the Ubuntu VM 1M
![Screenshot (78)](https://github.com/Rockgowtham/73772114187/assets/112768839/627c0778-4934-447c-a915-312825fe8c96)
### 2.Configure Prometheus to scrape basic metrics from the machine itself. 1M
![Screenshot (79)](https://github.com/Rockgowtham/73772114187/assets/112768839/1495c74a-fdaa-4e0e-968c-accaf14274a7)
### 3.Confirm that Prometheus is up and running by accessing its web interface 1M
![Screenshot (79)](https://github.com/Rockgowtham/73772114187/assets/112768839/c3d107b9-3021-4455-a938-bbe9778c9593)
### 4.Check the "Targets" page to ensure that Prometheus is successfully scraping metrics. 1M
![Screenshot (80)](https://github.com/Rockgowtham/73772114187/assets/112768839/3a9a92fb-37a1-4b9a-80ad-b68b2141e90e)
### 5.Document all the steps in GitHub Wiki 1M
Screenshot added Successfully.

## Q4: Grafana 5M
### ## 1.Download and install Grafana in the Ubuntu VM 1M
![Screenshot (81)](https://github.com/Rockgowtham/73772114187/assets/112768839/67eaa11a-ff64-4bef-b511-34623e0f0e65)
![Screenshot (82)](https://github.com/Rockgowtham/73772114187/assets/112768839/a478da60-d2da-4e9c-bd72-d56298d52dab)
### ## 2.Configure Prometheus as a data source in Grafana. 1M
![Screenshot (100)](https://github.com/Rockgowtham/73772114187/assets/112768839/8fe7e116-a123-49e5-9270-84b7feb852ee)
![Screenshot (102)](https://github.com/Rockgowtham/73772114187/assets/112768839/aea96f4a-f1ff-4c5f-9cd3-6b6337953afc)
### ## 3.Create a simple Grafana dashboard that visualizes metrics collected by Prometheus 2M
![Screenshot (103)](https://github.com/Rockgowtham/73772114187/assets/112768839/40273c62-8b17-4374-92d6-9e499464cac8)

### ## 4.Document all the steps in GitHub Wiki 1M
Screenshot Added Successfully.

## Q5: Poster Designing and Presentation: 

**TOPIC:MAVEN TOOL**

![Black and Orange Halloween Pumpkin Modern Infographic (1)_page-0002](https://github.com/Rockgowtham/73772114187/assets/112768839/22c04c4a-327f-45ed-b2c8-702654c7aea4)


## Q6: Case Studies of Successful DevOps Implementations: 9M
### Create a PPT by taking a real-world case studies of companies that have successfully implemented DevOps practices.

PPT GOOGLE DRIVE LINK: [CLICK HERE](https://docs.google.com/presentation/d/131QCMNSayArhBspcS_W9YmncciHqMEcK/edit?usp=drive_link&ouid=105955625747348804905&rtpof=true&sd=true)

## Q7: LinkedIn Post: 3M
### Create a LinkedIn post with the below mentioned things: 

[LINKEDIN POST](https://www.linkedin.com/posts/rockgowtham_devops-continuousintegration-automation-activity-7144705512511537152-jbys?utm_source=share&utm_medium=member_desktop)

## Q8: Dev.to Post: 4M

[DEV.TO POST](https://dev.to/rockgowtham/exploring-ansible-a-powerful-automation-tool-2646)