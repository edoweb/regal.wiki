sudo apt-get install apache2
...Download jdk ...
tar -xzf jdk-7u40-linux-x64.tar.gz 
mv jdk1.7.0_40/ /opt/
cd op
cd /opt/
ls
ln -s jdk1.7.0_40/ jdk
sudo update-alternatives --install "/usr/bin/java" "java" "/opt/jdk/bin/java" 1
sudo update-alternatives --install "/usr/bin/javac" "javac" "/opt/jdk/bin/javac" 1
sudo update-alternatives --install "/usr/bin/javaws" "javaws" "/opt/jdk/bin/javaws" 1
sudo update-alternatives --install "/usr/bin/jar" "jar" "/opt/jdk/bin/jar" 1
sudo update-alternatives --set "/usr/bin/java" "java" "/opt/jdk/bin/java" 1
sudo update-alternatives --set "java" "/opt/jdk/bin/java" 1
sudo update-alternatives --set "java" "/opt/jdk/bin/java" 
sudo update-alternatives --set "javac" "/opt/jdk/bin/javac" 
sudo update-alternatives --set "jar" "/opt/jdk/bin/jar"
sudo update-alternatives --set "javaws" "/opt/jdk/bin/javaws"
java --version
java -version
sudo apt-get install maven
java -version
mvn -version
sudo apt-get install apache2
sudo service apache2 restart
sudo apt-get install php5-librdf
sudo a2enmod proxy_mod
sudo a2enmod proxy
sudo a2enmod rewrite
sudo a2enmod proxy_http
sudo /etc/init.d/apache2 restart
sudo apt-get install curl
sudo apt-get install mysql-server
sudo apt-get install libapache2-mod-php5
sudo apt-get install php5-gd
sudo apt-get install php5-common php5-mysql
sudo apt-get install php5-librdf
sudo apt-get install php5-curl
sudo apt-get install git
sudo mkdir /opt/regal
chown -R edoweb:edoweb /opt/regal
