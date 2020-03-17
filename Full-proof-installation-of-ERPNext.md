Take the following steps to implement ERPNext on any Ubuntu Version:

sudo apt update
sudo apt -y upgrade
sudo apt -y install python-minimal
python –V
sudo apt -y install git build-essential python-setuptools python-dev libffi-dev libssl-dev
adduser [frappe-user]
usermod -aG sudo [frappe-user]
Switch to [frappe-user] (using su [frappe-user]
Change folder: cd /home/[frappe-user]
wget https://raw.githubusercontent.com/frappe/bench/master/playbooks/install.py
run the command “export LC_ALL=C.UTF-8”
sudo python3 install.py
sudo python3 install.py --production --user [frappe-user] (For production environment)
sudo python3 install.py --develop
sudo python3 install.py --develop --user [frappe-user]
sudo python3 install.py --production --user [frappe-user] –container
wait for 12 minutes on an online server and probably longer in a local machine depending on connectivity 
Change folder: cd frappe-bench
Run the following command: ./env/bin/pip install werkzeug==0.16.0
For development: Go to your bench folder (frappe-bench by default) and start the bench with bench start
For production: Your process will be setup and managed by nginx and supervisor. Checkout Setup Production for more information.