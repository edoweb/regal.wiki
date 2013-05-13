Required: *apache2 with proxy and rewrite module, maven3, git*!

Download "installer.tar.gz":https://raw.github.com/edoweb/edoweb2/master/installer.tar.gz

Uncompress

bc.. tar -xzf installer.tar.gz
cd installer

p. Edit variables.sh as you need e.g.

bc.. ARCHIVE_HOME=/opt/regal
SERVER=localhost
ARCHIVE_USER=user
ARCHIVE_PASSWORD=password
EMAIL=schnasse@hbz-nrw.de

TOMCAT_PORT=8080
ELASTICSEARCH_PORT=9200

# Only needed when you want to mirror from a supported system (edoweb|ellinet|dipp)
PREFIX=edoweb
DOWNLOAD=http://klio.hbz-nrw.de:1801
OAI=http://klio.hbz-nrw.de:1801/edowebOAI
SET=doc-type:report

p. Execute

bc.. mkdir /opt/regal
chmod u+x install.sh
./install.sh

p. Make html readable for apache user

bc.. chown -R www-data /opt/archive/html

p. Link apache to site.conf

bc.. echo "Include /opt/archive/conf/site.conf" >> /etc/apache2/apache2.conf
/etc/init.d/apache2 restart

p. Test

bc.. curl -i -u user:password -XPUT http://localhost/resources/test:1234 -d '{"type":"monograph"}' -H "Content-Type:application/json";echo
curl -i -u user:password -XPUT http://localhost/resources/test:1234/data --form "data=@test.pdf" --form "type=application/pdf" -H "Content-Type:multipart/mixed";echo
curl -i -u user:password -XPOST http://localhost/utils/index/test:1234

p. Finish ?!
Navigate your browser to http://localhost

h2. Update

bc.. cd /opt/regal/bin
./install.sh -u 