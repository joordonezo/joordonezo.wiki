https://www.digitalocean.com/community/tutorials/how-to-install-and-use-postgresql-on-ubuntu-20-04-es

sudo apt update
233  sudo apt-get install postgresql postgresql-contrib
234  sudo -i -u postgres
235  sudo -u postgres psql
236  sudo -u postgres createuser --interactive
237  man createuser
238  sudo -u postgres psql
239  sudo -u postgres createuser --interactive --pwprompt
240  sudo -u userStagingDB psql
241  sudo -u postgres psql
242  sudo -u postgres createdb sammy
243  sudo -u postgres createdb blocktracedb
244  sudo adduser userStagingDB
245  sudo -u postgres createuser --interactive --pwprompt
246  sudo adduser userstagingdb
247  sudo -u userstagingdb psql
248  sudo -i -u userstagingdb psql
249  sudo -i -u userstagingdb
250  sudo visudo
251  sudo usermod -aG sudo userstagingdb