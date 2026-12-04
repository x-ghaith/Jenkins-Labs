pipeline {
  agent any
  stages {
    stage('Build') {
      steps {
        sh 'rm -rf calc && git clone --depth 1 https://github.com/nouhakhyari-sys/jenkins-labs-template.git calc && cd calc/lab2/java-app && javac -d build/classes src/Calculator.java test/CalculatorTest.java'
      }
    }

    stage('Test') {
      parallel {
        stage('Test') {
          steps {
            junit 'calc/lab2/java-app/build/test-results/*.xml'
          }
        }

        stage('Java version') {
          steps {
            sh 'cd calc/lab2/java-app && java -cp build/classes CalculatorTest'
          }
        }

      }
    }

    stage('Package') {
      steps {
        archiveArtifacts 'calc/lab2/java-app/build/calculator.jar'
        sh 'cd calc/lab2/java-app && jar cfe build/calculator.jar Calculator -C build/classes .'
      }
    }

  }
}