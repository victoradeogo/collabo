pipeline{
    agent any
   parameters{
       choice(
           name: 'APP_DEPLOYMENT',
           choices: ['Development', 'Testing', 'Staging', 'Production'],
           description: 'Select from deployment environment'
                   )
                    }
    
    
    
    environment{
        APP_NAME='maven-demo'
        APP_VERSION='1.0-SNAPSHOT'
        APP_BUILD_TOOL='maven'
    }

    options{ 
        skipStagesAfterUnstable ()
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
        stage('Compilation'){
            steps {echo 'Compiling the application'
                   
            sh '''cd maven-demo
                  mvn clean compile'''}
        }
        stage('Test'){
            steps{
                catchError(stageResult: 'FAILURE', buildResult: 'UNSTABLE')
                
                {sh ''' cd maven-demo
                      mvn test '''}
                 echo 'Testing the application'
                 
                 }
        }

        stage('Build'){
            steps{
                echo 'Building application'
                sh '''cd maven-demo
                    mvn package -DskipTests
                    ls -lh '''}
        }
        stage('condition'){
            when {
                expression {params.APP_DEPLOYMENT == 'Testing'}
            }
            steps{
                echo "This deploys to Testing: ${params.APP_DEPLOYMENT}"
        }
        }  
        stage ('docker login'){
            steps{withCredentials([usernamePassword(credentialsId: 'docker-login', passwordVariable: 'DOCKER_PWD', usernameVariable: 'DOCKER_USER')]) {
        sh 'echo $DOCKER_PWD | docker login -u $DOCKER_USER --password-stdin'
             }}
                 }
}
                    
        
    }
        post{
           success{ echo 'Congratulations, your pipeline ran successfully'
                   archiveArtifacts artifacts: 'maven-demo/target/*.jar'
               }
           failure{ echo 'Sorry your pipeline failed, check configure'}
           always{ echo 'End of pipeline'}
        }   
    
}
