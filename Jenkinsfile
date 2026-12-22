pipeline{
  agent any
  stages{
    stage('Checkout'){
      steps{
        checkout scm
      }
    }

    stage('Run Script'){
      steps{
        bat '"C:\Python312\python.exe" test.py'
      }
    }
  }
}
