pipeline{
    agent any
    environment{
        APP_NAME='maven-demo'
        APP_VERSION='1.0-SNAPSHOT'
        APP_BUILD_TOOL='maven'
    }
    stages{
        stage('configuration'){
           steps{ echo "This is the application name: $env.APP_NAME"
                  echo "This is the application version: ${env.APP_VERSION}"
                  echo "My build too is: ${APP_BUILD_TOOL}"}
        }
        stage('Build'){
            steps{echo 'Building the application'}
        }
        stage('Test'){
            steps{echo 'Testing the application'}
        }
        stage('Deployment'){
            steps{echo 'Deploying to production infra'}
        }
        
    }
    post{
        success{ echo 'Congratulations, your pipeline ran successfully'
               }
        failure{ echo 'Sorry your pipeline failed, check configure'}
        always{ echo 'End of pipeline'}
}   
}
