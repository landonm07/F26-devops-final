github link: https://github.com/landonm07/F26-devops-final


Attached with this will be a screenshot of proof that all final tests ran.

1. How to build and run the Docker container:
Wrote a dockerfile and .dockerignore

2. How to configure the Ansible inventory and required collections:
Wrote inventory.ini and deploy.yml
Install required collections with ansible-galaxy commands for the link you had previously mentioned in class.

3. Execute ansible playbook
Command used: ansible-playbook -i inventory.ini deploy.ym
I also tested the connection between my ubuntu and my VM with a ping through inventory.ini

4. Verify with curl:
Ran each of the 5 given curl commands to test that it worked as requested by cross checking results.

I used Chatgpt to help walk me through the creation of the dockerfile and .dockerignore, as well as helping 2 or 3 times to help get me through errors that occured. I also chatted with Gordon for a minute and he fixed an error that was in my deploy.yml

Also attached is a screenshot of my playbook testing.