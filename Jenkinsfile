@Library("library") _
pipeline {
    agent any
         stages {
        stage('Hello-wrod') {
            steps {
                script {
                    hello()
                }
            }
        }
        stage('Code') {
            steps {
                script{
                    clone("https://github.com/LondheShubham153/django-notes-app.git","main")
                }
            }
        }
        stage('Build') {
            steps {
               script{
                   build()
               }
            }
        }
        stage('Docker_Hub_Push') {
              steps {
                  script{
                     push("django-app","latest")
                }
            }
        }
    }
}
