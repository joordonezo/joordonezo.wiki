sudo chown -R $USER:$USER /var/www/api.blocktrace.traksoft.co/
286  sudo chown -R $USER:$USER /var/www/blocktrace.traksoft.co/
287  sudo chown -R $USER:$USER /var/www/dev.traksoft.co/
288  sudo chown -R $USER:$USER /var/www/traksoft.co/

curl -fsSL https://deb.nodesource.com/setup_lts.x | sudo -E bash - &&sudo apt-get install -y nodejs
278  sudo apt-get install -y nodejs

sudo apt install npm

sudo npm install pm2 -g

“Clonar repositorio de git y pasarse a la rama adecuada”
git clone [https://apikey@github.com/Traksoft/trakingsoftSolutionApi.git](https://github.com/Traksoft/trakingsoftSolutionApi.git)

cd trakingsoftSolutionApi/

npm install

“crear el archivo .env”

nano .env

“hacer build del proyecto ejecutando ‘npm run tsc’  pero en su lugar usar“

npm run build

“hacer desplieugue ejecutando ‘pm2 start dist/index.js --name trakingapiProd’ pero en su lugar ejecute”
npm run prod
pm2 save