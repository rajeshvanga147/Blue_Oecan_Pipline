pipeline {
  agent any
  stages {
    stage('start') {
      steps {
        echo 'Lets start'
      }
    }

    stage('run') {
      steps {
        echo 'started running'
      }
    }

    stage('build') {
      parallel {
        stage('build') {
          steps {
            echo 'stage1'
          }
        }

        stage('stage2') {
          steps {
            echo 'running stage 2'
          }
        }

        stage('stage3') {
          steps {
            echo 'running stage 3'
          }
        }

        stage('final stage') {
          steps {
            echo 'final stage running'
          }
        }

      }
    }

    stage('complet') {
      steps {
        echo 'build completed'
      }
    }

  }
}