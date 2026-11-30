pipeline{
    agent any
   parameters{
       choice(
           name: 'APP_DEPLYMENT',
           choices: ['Development', 'Testing', 'Staging', 'Production'],
           description: 'Select from deployment environment'
                   )
                    }
    
    
    
    environment{
        APP_NAME='maven-demo'
        APP_VERSION='1.0-SNAPSHOT'
        APP_BUILD_TOOL='maven'
    }
    stages{
        stage('parameters'){
            steps{ echo "select a deployment environment: ${params.APP_DEPLOYMENT}"}
        }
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

        stage('deployment'){
            when {
                expression {params.APP_DEPLYMENT == 'production'}
            }
            steps{
                echo 'This deploys to production: ${params.APP_DEPLYMENT}'
        }
                    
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

