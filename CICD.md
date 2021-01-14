# Jenkins
Start exited Jenkins container

* docker start 1df2a713eec1

Iteractive bash
* docker exec -it 1df2a713eec1 bash


Create Jenkins user
* echo 'jenkins.model.Jenkins.instance.securityRealm.createAccount("test", "test123")' | java -jar ./jenkins-cli.jar -s "http://localhost:8080" -auth manager:110d88b6e0701a59cccf9bcb42bca0586a -noKeyAuth groovy = –