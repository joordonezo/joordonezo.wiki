shutdown
2  su
3  su apt-get install openssh-server
4  su
5  ls
6  apt-get install nano
7  su
8  sudo apt-get update
9  ls
10  nano [[script-docker.sh](http://script-docker.sh/)](http://script-docker.sh/)
11  sudo sh [[script-docker.sh](http://script-docker.sh/)](http://script-docker.sh/)
12  nano Dockerfile
13  cat Dockerfile
14  ls
15  mkdir wordpress
16  mv Dockerfile wordpress/Dockerfile
17  ls
18  cd wordpress/
19  mkdir DB
20  cd DB/
21  ls
22  nano Dockerfile
23  cd ..
24  nano Dockerfile
25  nano Dockerfile
26  ls -la
27  mkdir install
28  cd install/
29  wget [https://wordpress.org/latest.zip](https://wordpress.org/latest.zip)
30  ls
31  unzip latest.zip
32  ls
33  cd  ../DB/
34  nano Dockerfile
35  cd ../install/
36  nano Dockerfile
37  ls
38  cd ../
39  ls
40  nano Dockerfile
41  cd install/
42  nano Dockerfile
43  cd ..
44  ls
45  nano Dockerfile
46  nano DB/Dockerfile
47  cd DB/
48  sudo docker build -t db .
49  cd ../
50  ls
51  cd install/
52  ls
53  cat Dockerfile
54  docker ps
55  sudo docker ps
56  sudo docker images -a
57  sudo docker build -t wordpress .
58  cd ..
59  ls
60  sudo docker build -t wordpress .
61  cd .
62  ls
63  cd install/
64  ls
65  sudo docker build -t wordpress .
66  cd ../DB/
67  ls
68  docker network create wordpress-net
69  sudo docker network create wordpress-net
70  sudo docker run --name maradb -p 3306:3306 --net=wordpress-net -d db
71  mysql -u joordonezo -p123456 -h 127.0.0.1
72  vm ../Dockerfile ../install/Dockerfile
73  mv ../Dockerfile ../install/Dockerfile
74  cd ../install/
75  ls
76  cat Dockerfile
77  sudo docker build -t wordpress .
78  sudo docker run --name wordpress -v ./wordpress/:/var/www/html -e WORDPRESS_DB_HOST=localhost -e WORDPRESS_DB_USER=joordonezo -e WORDPRESS_DB_PASSWORD=123456 -e WORDPRESS_DB_NAME=wordpress -p 80:80 --net=wordpress-net -d wordpress
79  docker PS
80  docker ps
81  sudo docker ps
82  sudo docker images -a
83  sudo poweroff
84  docker ps
85  sudo docker ps
86  cd wordpress/install/
87  sudo docker network create wordpress-net
88  sudo docker run --name maradb -p 3306:3306 --net=wordpress-net -d db
89  sudo  docker ps
90  sudo docker images
91  sudo docker run --name wordpress -e WORDPRESS_DB_HOST=mariadb -e WORDPRESS_DB_USER=joordonezo -e WORDPRESS_DB_PASSWORD=123456 -e WORDPRESS_DB_NAME=wordpress -p 80:80 --net=wordpress-net -d wordpress
92  sudo docker ps
93  sudo docker stop wordpress
94  sudo docker stop mariadb
95  sudo docker stop maradb
96  sudo docker ps -a
97  sudo docker run --name mariadb -p 3306:3306 --net=wordpress-net -d db
98  sudo docker run --name wordpress -e WORDPRESS_DB_HOST=mariadb -e WORDPRESS_DB_USER=joordonezo -e WORDPRESS_DB_PASSWORD=123456 -e WORDPRESS_DB_NAME=wordpress -p 80:80 --net=wordpress-net -d wordpress
99  sudo docker stop wordpress
100  sudo docker run --name wordpress -e WORDPRESS_DB_HOST=mariadb -e WORDPRESS_DB_USER=joordonezo -e WORDPRESS_DB_PASSWORD=123456 -e WORDPRESS_DB_NAME=wordpress -p 80:80 --net=wordpress-net -d wordpress
101  sudo docker ps
102  sudo docker ps -a
103  sudo docker rm wordpress
104  sudo docker rm maradb
105  sudo docker ps -a
106  sudo docker run --name wordpress -e WORDPRE
107  sudo docker ps -a
108  sudo docker stop wordpress
109  sudo docker rm wordpress
110  sudo docker run --name wordpress -p 80:80
111  sudo docker run --name wordpress -p 80:80 wordpress
112  sudo docker rm wordpress
113  sudo docker run --name wordpress -p 80:80 --net=wordpress-net wordpress
114  sudo poweroff
115  history
116  clear
117  sudo poweroff
118  ls
119  git --version
120  curl -fsSL [https://pkg.jenkins.io/debian-stable/jenkins.io-2023.key](https://pkg.jenkins.io/debian-stable/jenkins.io-2023.key) | sudo tee   /usr/share/keyrings/jenkins-keyring.asc > /dev/null
121  echo deb [signed-by=/usr/share/keyrings/jenkins-keyring.asc]   [https://pkg.jenkins.io/debian-stable](https://pkg.jenkins.io/debian-stable) binary/ | sudo tee   /etc/apt/sources.list.d/jenkins.list > /dev/null
122  sudo apt-get update
123  sudo apt-get install jenkins
124  ls
125  nano [[jenkins.sh](http://jenkins.sh/)](http://[jenkins.sh](http://jenkins.sh/)/)
126  sh [jenkins.sh](http://jenkins.sh/)
127  git clone [https://github.com/cesarpalacios/install_jenkins.git](https://github.com/cesarpalacios/install_jenkins.git)
128  cd install_jenkins/
129  cat /var/lib/jenkins/secrets/initialAdminPassword
130  sudo cat /var/lib/jenkins/secrets/initialAdminPassword
131  sudo poweroff
132  ls
133  mkdir GTNube
134  cd GTNube/
135  git init
136  nano [[README.md](http://readme.md/)](http://readme.md/)
137  git add .
138  git commit -m "primer commit"
139  git config --global user.email "[[joordonezo@gmail.com](mailto:joordonezo@gmail.com)](mailto:joordonezo@gmail.com)"
140  git commit -m "primer commit"
141  git branch -M main
142  git remote add origin [https://github.com/joordonezo/GTNube.git](https://github.com/joordonezo/GTNube.git)
143  git push -u origin main
144  git remote add origin [https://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@github.com/joordonezo/GTNube.git](https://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@github.com/joordonezo/GTNube.git)
145  git remote set origin [https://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@github.com/joordonezo/GTNube.git](https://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@github.com/joordonezo/GTNube.git)
146  git remote set-url origin [https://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@github.com/joordonezo/GTNube.git](https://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@github.com/joordonezo/GTNube.git)
147  git push -u origin main
148  git status
149  rm [[README.md](http://readme.md/)](http://readme.md/)
150  ls
151  git add .
152  git commit -m "delete readme"
153  git push
154  cd ../install_jenkins/
155  git pull
156  cp -r ./ ../GTNube/
157  cd ../GTNube/
158  ls
159  git add .
160  git commit -m "lo de jenkins"
161  git push
162  git remote set-url origin [https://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@github.com/joordonezo/GTNube.git](https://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@github.com/joordonezo/GTNube.git)
163  git push
164  git push -u origin main
165  git push -u origin main -f
166  df -h
167  sudo poweroff
168  df -h
169  sudo su
170  ls
171  cd GTNube/
172  cd BASICA/
173  ls
174  nano index.html
175  git add .
176  git commit -m "nuevo cambio"
177  git push
178  git status
179  cd ..
180  ls
181  cat docker-compose.yml
182  cat [[jenkins.sh](http://jenkins.sh/)](http://jenkins.sh/)
183  cat Jenkinsfile
184  history
185  cat Dockerfile
186  sudo poweroff
187  history