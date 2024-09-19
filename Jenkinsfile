pipeline { 
  agent any
  tools{
      gradle 'gradle'
  }
  stages{ 
    stage('clone repository'){
      steps{ 
           git branch: 'master', url: 'https://github.com/Ngumonelson123/java-todo.git'
        }
   }
   stage('build'){
       steps{
           sh 'gradle build'
       }
   }
   stage('Test'){
       steps{
           sh 'gradle test' 
       }
   }
  
 }
}
