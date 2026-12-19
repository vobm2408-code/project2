pipeline {
	agent any
	stages {
		stage("Fetch code"){
			steps{
			git branch : 'main', url : 'https://github.com/vobm2408-code/project2.git'	
}
}

stage("Build Docker Image"){
                        steps{
			sh 'docker build -t bdakadamat/project2:${BUILD_NUMBER} .'

}
}
stage("Login to Docker Hub"){
                        steps{
			withCredentials([usernamePassword(credentialsId: 'docker_cred', passwordVariable: 'DOCKER_PASSWORD', usernameVariable: 'DOCKER_USERNAME')]) {
                        sh "echo ${DOCKER_PASSWORD} | docker login -u ${DOCKER_USERNAME} --password-stdin"

			}
}
}
stage("Push image to Docker Hub"){
                        steps{
                        sh 'docker push bdakadamat/project2:${BUILD_NUMBER}'

}
}

stage("Update image to minikube"){
                        steps{
			sh 'kubectl set image deployment proj2 project2=bdakadamat/project2:${BUILD_NUMBER}'

}
}
}
}
