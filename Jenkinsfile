pipeline {
  agent any
  stages {
    stage('Plan') {
      steps {
        echo 'plan for app developement'
      }
    }

    stage('Code ') {
      steps {
        echo 'develope the code'
      }
    }

    stage('Build ') {
      parallel {
        stage('Build ') {
          steps {
            echo 'Build the app'
          }
        }

        stage('Test') {
          steps {
            echo 'Test the App'
          }
        }

        stage('Deploy / Print Message') {
          steps {
            echo 'Deploy the app'
          }
        }

        stage('Release') {
          steps {
            echo 'Release the app'
          }
        }

        stage('Operate') {
          steps {
            echo 'Operate the app'
          }
        }

      }
    }

  }
}