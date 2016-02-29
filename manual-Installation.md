## Ubuntu 14-04


* **install node**
```
wget -qO- https://deb.nodesource.com/setup_4.x | sudo bash -
sudo apt-get install --yes nodejs
```
* **Install npm (version 2)**
```
npm -g install npm@latest-2
```
* **Install mongodb**
```
sudo apt-get install mongodb
```
* **Install git**
```
sudo apt-get install git
```
* **Install elasticsearch**
```
wget https://download.elasticsearch.org/elasticsearch/release/org/elasticsearch/distribution/deb/elasticsearch/2.1.1/elasticsearch-2.1.1.deb
dpkg install elasticsearch-2.1.1.deb
```