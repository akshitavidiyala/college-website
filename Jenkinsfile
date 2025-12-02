 pipeline {                                                                                  
    agent any
        
    stages {          
                
        stage('Checkout') {                                          
            steps {                                         
                checkout scm                                               
        }
    }
        stage('Build') {    
            steps {
                echo "Building project college"                                                     
            }                                                            
        } 
         stage('Run') {
            steps {
                echo "Running filee..."      
            }                                                                    
        }      
        stage('Test') {                                   
            steps {
                echo "Running basic tests..."
            }
        }
        stage('Artifacts') {
            steps {
                echo "Creating and archiving artifacts..."                   
                archiveArtifacts artifacts: 'build-info.txt, build/index.html', fingerprint: true
            }                                                                
        }          
    post {                                                                   
        always {                                                                                                                         
            echo "Pipeline completed (success or fail)."               
        }             
    }
}                             
