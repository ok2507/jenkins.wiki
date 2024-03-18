### # Environmental Variables-
****1)selfDecalred**   


    pipeline {  
 
    environment {
        FOO = "BAR"  

      }  

    agent any  

      stages {  

         stage("foo") {
            steps {
                sh 'echo "FOO is $FOO"'
            }
        } 
    }
}     



**2)Environmental Variables **    

    pipeline {  
    

      agent any  

    stages {
        stage('secret') {
            steps {
                echo "Job '${env.JOB_NAME}' (${env.BUILD_NUMBER}) is waiting for input"  
            }
        }
    }
}





