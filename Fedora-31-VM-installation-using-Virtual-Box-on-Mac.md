### Download VirtualBox https://www.virtualbox.org/wiki/Downloads

### Download from https://getfedora.org/en/server/download/

### Install Fedora --> https://wiki.dlib.indiana.edu/display/VarVideo/Installing+Fedora+23+on+a+VirtualBox+VM

### Install Docker CE --> https://linuxconfig.org/how-to-install-docker-on-fedora-31

### Add an user (e.g OpenShift) --> https://docs.fedoraproject.org/en-US/Fedora/12/html/Deployment_Guide/s2-users-add.html 

### Give newly added user docker administrative privileges
```sudo usermod -aG docker openshift```

### Add the newly created user to sudoers
https://docs.fedoraproject.org/en-US/quick-docs/adding_user_to_sudoers_file/

### as root: enable sudo without login
edit /etc/sudoers as root so that the following lines are uncommented (look like this):

`   
 
    %wheel  ALL=(ALL)       ALL        
                                                                                                                                                       
    %wheel ALL=(ALL)       NOPASSWD: ALL 
` 

### Install and setup GO --> https://echorand.me/posts/golang-setup/

### Install Git
`sudo dnf install git`

### Generate ssh key and add it to your GitHub repos
`ssh-keygen`

### Install `make` and other development tools
`sudo dnf install @development-tools`

### Install pip
`sudo dnf install python-pip`

### Copy ~/.aws directory to ~/.aws directory on fedora VM

### Install EC2 instance shared key --> https://mojo.redhat.com/docs/DOC-1081313?sr=inbox&ru=6157#jive_content_id_EC2_Instance_Shared_SSH_Key