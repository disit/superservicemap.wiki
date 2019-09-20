## Install superservicemap
install needed packages:

    sudo apt-get install tomcat8
    sudo apt-get install mysql
    sudo apt-get install maven

get superservicemap from github and build it

    git clone https://github.com/disit/superservicemap

    #build superservicemap (using maven)
    cd superservicemap
    mvn install:install-file -Dfile=lib/virt-rdf4j-1.0.jar \
       -DgroupId=virtuoso \
       -DartifactId=virt-rdf4j \
       -Dversion=1.0 \
       -Dpackaging=jar \
       -DgeneratePom=true

    mvn install:install-file -Dfile=lib/virtjdbc4-1.0.jar \
       -DgroupId=virtuoso \
       -DartifactId=virtjdbc4 \
       -Dversion=1.0 \
       -Dpackaging=jar \
       -DgeneratePom=true

    mvn package
