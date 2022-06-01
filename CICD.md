# Git

git init

git add ngnix-rpi

git remote add origin https://github.com/rquintero/helm.git

git remote -v

git commit -m "first version"

git push --set-upstream (-u) origin master

git branch --unset-upstream

git branch --set-upstream-to=origin/feature/ebabne-906 feature/ebabne-905-I


(Checking gone remote branches)

git branch -vv

git remote prune origin

git branch -D <branch_name)

Setting name and email

git config --global --edit

git commit --amend --reset-author

git config credential.username "rquintero" GitHub

--It had another credential.username on .git/config

git config credential.helper store

# VS Code

https://code.visualstudio.com/docs/java/java-tutorial


# Jenkins
Start exited Jenkins container

* docker start 1df2a713eec1

Iteractive bash
* docker exec -it 1df2a713eec1 bash


Create Jenkins user
* echo 'jenkins.model.Jenkins.instance.securityRealm.createAccount("test", "test123")' | java -jar ./jenkins-cli.jar -s "http://localhost:8080" -auth manager:110d88b6e0701a59cccf9bcb42bca0586a -noKeyAuth groovy = –

# JFROG Artifactory
Follow instructions at https://www.jfrog.com/confluence/display/JFROG/Installing+Artifactory

* mkdir -p $JFROG_HOME/artifactory/var/etc/

* cd $JFROG_HOME/artifactory/var/etc/

* touch ./system.yaml

* chown -R $UID:$GID $JFROG_HOME/artifactory/var

* chmod -R 777 $JFROG_HOME/artifactory/var


Delete invalid container
* docker rm 562a399b2e3e

Run new container
* docker run --name artifactory -v $JFROG_HOME/artifactory/var/:/var/opt/jfrog/artifactory -d -p 8081:8081 -p 8082:8082 docker.bintray.io/jfrog/artifactory-pro:latest
