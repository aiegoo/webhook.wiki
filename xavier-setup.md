### agx xavier
/etc/systemd/system/webhook.service
```
After=network.target

[Service]
User=root
Group=www-data
WorkingDirectory=/var/www/webhook
ExecStart=/usr/local/bin/gunicorn --bind 0.0.0.0:8080 --workers 1 wsgi:application

[Install]
WantedBy=multi-user.target
```
### nlp-mosa
/etc/systemd/system/gunicorn.servcie
```
1   [Unit]
  1 Description=Gunicorn instance to serve olora
  2 After=network.target
  3 
  4 [Service]
  5 User=pawan
  6 Group=www-data
  7 WorkingDirectory=/home/pawan/olora/sandbox
  8 Environment="PATH=/home/pawan/olora/venv/bin"
  9 ExecStart=/home/pawan/olora/sandbox/venv/bin/gunicorn --workers 3 --threads     3 --bind unix:/home/pawan/olora/server/server.sock -m 007 wsgi:application
 10 
 11 [Install]
 12 WantedBy=multi-user.target
```


history of xavier while working on webhook
```
699  # okay i will search about which plan is suitable on free time....
  700  # great. good night
  701  # gn
  702  cd ~/repos/projects/drones
  703  cd ~/repos/projects
  704  ls
  705  cd ..
  706  ls
  707  cd ..
  708  ls
  709  cd _deliverydrone/
  710  git status
  711  ls
  712  systemctl status webhook.service 
  713  npm
  714  sudo apt install npm
  715  sudo npm install -g localtunnel
  716  sudo apt install nodejs
  717  sudo npm install -g localtunnel
  718  npm install -g npm@latest
  719  sudo npm install -g npm@latest
  720  sudo npm install -g localtunnel
  721  lt --port 8080 --subdomain tonystark
  722  sudo n stable
  723  sudo apt-get update
  724  sudo apt upgrade
  725  sudo apt-get install nodejs
  726  sudo lt --port 8080 --subdomain tonystark
  727  sudo npm install -g n
  728  sudo n stable
  729  which node
  730  export PATH=$PATH:/usr/local/bin/node
  731  sudo lt --port 8080 --subdomain tonystark
  732  ls
  733  clear
  734  sudo lt --port 8080 --subdomain tonystark
  735  which lt
  736  /usr/local/bin/lt --port 8080 --subdomain tonystark
  737  sudo vi /etc/systemd/system/webhook.service 
  738  sudo systemctl restart webhook.service 
  739  systemctl daemon-reload
  740  sudo systemctl restart webhook.service 
  741  sudo systemctl status webhook.service 
  742  sudo vi /etc/systemd/system/webhook.service 
  743  sudo vi /etc/systemd/system/localtunnel.service 
  744  systemctl restart webhook.service 
  745  systemctl daemon-reload
  746  systemctl restart webhook.service 
  747  sudo systemctl status webhook.service 
  748  sudo systemctl start localtunnel.service 
  749  sudo vi /etc/systemd/system/localtunnel.service 
  750  sudo systemctl start localtunnel.service 
  751  sudo systemctl restart localtunnel.service 
  752  systemctl status localtunnel.service
  753  systemctl daemon-reload
  754  sudo systemctl restart localtunnel.service 
  755  systemctl status localtunnel.service
  756  # ok try changing the file i think its working. but i dont know it will run forever.. lets try for few days and if its not good then we can opt for ngork paid plan.
  757  #okay
  758  ls
  759  cd ..
  760  ls
  761  cd repos/
  762  ls
  763  cd projects/
  764  ls
  765  cd _webhook/
  766  ls
  767  cd hanuman/
  768  touch hello_tunnel.txt
  769  sudo touch hello_tunnel.txt
  770  git add .
  771  cat jan28_test.txt 
  772  sudo git  add .
  773  sudo git commit -m "add hello tunnel.txt"
  774  sudo git push origin master
  775  sudo git pull
  776  sudo git push origin master
  777  ls
  778  # that error maybe due to permission issue.
  779  # yes
  780  # git is acting strange.. I hardly get this issue.. I had to add sudo to git cli
  781  sudo adduser sozipum www-data
  782  cd /var/www/webhook/
  783  ls
  784  touch demo.txt
  785  ls -la
  786  cd ..
  787  ls -la
  788  # is sozium root ??
  789  cd /home/sozipum/
  790  ls
  791  sudo vi /etc/systemd/system/webhook.service 
  792  systemctl restart webhook.service 
  793  systemctl daemon-reload
  794  systemctl restart webhook.service 
  795  clear
  796  ls
  797  cat /var/www/webhook/.env 
  798  cd /home/sozipum/repos/projects/_webhook/hanuman
  799  git status
  800  ls
  801  cat jan28.txt 
  802  # its working right ??
  803  # yes. great
  804  echo hello again from sozipum >> jan29.txt
  805  sudo echo hello again from sozipum >> jan29.txt
  806  cat jan29.txt
  807  tee jan29.txt
  808  sudo tee jan29.txt
  809  cat jan29.txt
  810  git add .
  811  sudo git add .
  812  sudo git commit -m 
  813  sudo git commit -m "edit jan29"
  814  sudo git push
  815  # you are great!
  816  # thank you..
  817  # but this is getting hard when issues like this come along
  818  # let's try this for some time and see if we need to do some more with static ip or this tunnel service or ngork
  819  # okay
  820  clear
  821  cat /etc/lsb-release
  822  fdisk -l
  823  du
  824  df .
```