Introduction
------------
This SOP describes the steps to build and deploy the Nursa Reactome Portal.

Note:
* For illustration purposes, we use MySql version 5.5 and Tomcat version 8.
  Change these if necessary to match the target environment.
* The instructions below indicate a user `me` and a password `mine`. These
  should, of course, be changed.
* The instructions assume a Mac OS workstation.

Build
-----

Deploy
------
1. `ssh` to the target Linux server.

2. On your workstation, open the browser to the Oracle Java 8
   [download site](http://www.oracle.com/technetwork/java/javase/downloads/index.html)
   and download the Oracle Java 8 Linux x64 JDK rpm (not the JRE).
   There are yum-based instructions in the wild, but those are
   faulty. In the following steps, we assume the download is
   `jdk-8u161-linux-x64.rpm`. Your release build modifier,
   `8u161` in the example, might differ.

3. Copy the rpm to the target Linux server:

       scp -i ~/.ssh/nursa-reactome-ec2.pem ~/Downloads/jdk-8u161-linux-x64.rpm \
       me@my.compute.amazonaws.com:

4. On the server, install the rpm:

       sudo yum --nogpgcheck localinstall ~/jdk-8u161-linux-x64.rpm

5. Add the following line to `~/.bashrc`:

       JAVA_HOME=/usr/java/default

5. Refresh your environment:

       . ~/.bashrc

5. Install MySQL and tomcat:

       yum install yum mysql55-server mysql55 tomcat8

4. Start MySQL:

       sudo service mysql start

5. Follow the directions printed to the console to change the root password:

       /usr/libexec/mysql55/mysqladmin -u root password 'mine'

6. Make a non-root MySQL user:

       mysql --user=root --password=mine
       mysql> CREATE USER 'me'@'localhost' IDENTIFIED BY 'mine';
       mysql> GRANT ALL PRIVILEGES ON *.* TO 'me'@'localhost' IDENTIFIED BY 'mine' WITH GRANT OPTION;

   Don't grant access to a host other than `localhost`.

6. Install Neo4j per the
   [Yum KnowledgeBase Article](https://neo4j.com/developer/kb/how-to-list-and-install-neo4j-versions-using-yum/).
   Modify the instructions to use sudo.

5. Start Neo4j:

       sudo service neo4j start

7. Change the Neo4j password:

       curl -H "Content-Type: application/json" -X POST -d '{"password":"mine"}'\
       -u neo4j:neo4j http://localhost:7474/user/neo4j/password

8. Copy the databases from your workstation to the server:

       scp -i ~/.ssh/nursa-reactome-ec2.pem ~/nursa-0401017.sql \
       ~/nursa-0401017.graphdb me@my.compute.amazonaws.com:

   