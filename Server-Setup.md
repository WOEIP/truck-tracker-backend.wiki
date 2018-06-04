```bash
apt update
apt upgrade
apt autoremove
apt dist-upgrade 
apt install unattended-upgrades 
apt install build-essential
useradd --base-dir "/home" --create-home --shell "/bin/bash" --groups "sudo" "gurpreet"
passwd --delete --expire gurpreet
rsync --archive --chown="gurpreet:gurpreet" /root/.ssh /home/gurpreet
ls -al ~gurpreet/
useradd --base-dir "/home" --create-home --shell "/bin/bash" "deploy"
passwd --delete --expire deploy
rsync --archive --chown="deploy:deploy" /root/.ssh /home/deploy
ls -al ~deploy/
sed --in-place 's/^PermitRootLogin.*/PermitRootLogin prohibit-password/g' /etc/ssh/sshd_config
sed --in-place 's/^PasswordAuthentication.*/PasswordAuthentication no/g' /etc/ssh/sshd_config
sshd -t
systemctl restart sshd
ufw allow OpenSSH
apt install nginx 
ufw allow 'Nginx Full'
ufw default deny
ufw enable
ufw status
exit
pm2 startup -u deploy --hp /home/deploy
curl --location https://git.io/n-install | N_PREFIX=/opt/nodejs bash -s -- -n lts
vim /etc/profile.d/10-nodejs.sh 
npm i -g npm pm2
pm2 startup -u deploy --hp /home/deploy

sudo -u postgres createdb traffic_counter
sudo -u postgres createuser traffic_counter_user
sudo -u postgres psql -c "GRANT ALL PRIVILEGES ON DATABASE traffic_counter TO traffic_counter_user;"
sudo -u postgres psql -c "ALTER USER traffic_counter_user WITH PASSWORD '$PASSWORD'"
exit

```