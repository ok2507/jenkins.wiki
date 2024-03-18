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



