pipeline{
  agent any
  tools{
    maven 'Maven'
  }
  stages{
    stage('Checkout'){
      steps{
        git 'https://github.com/rakshitha-v1/Test-maven.git'
      }
    }
    stage('Build'){
      steps{
        sh 'mvn compile'
      }
    }
    stage('Test'){
      steps{
        sh 'mvn test'
      }
    }
    stage('Package'){
      steps{
        sh 'mvn package'
      }
    }
    stage('Run'){
      steps{
        sh 'java -jar target/Test-maven-1.0-SNAPSHOT.jar'
      }
    }
  }
}
