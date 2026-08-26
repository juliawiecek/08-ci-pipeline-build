// Lab 08 — CI Pipeline Jenkinsfile
// Deliverable written as required by the lab task sheet.
// STATUS: BLOCKED — a running Jenkins instance with a Multibranch Pipeline job and
// a GitHub webhook is required to execute and demonstrate automatic triggering.
// The Jenkinsfile is syntactically complete and follows the lab spec.

pipeline {
    agent any
    tools {
        jdk 'JDK21'   // name must match a configured JDK in Manage Jenkins → Tools
        maven 'Maven3' // if using Maven tool installations too
    }

    environment {
        IMAGE_NAME = "team-skeleton"
    }

    stages {

        stage('Checkout') {
            steps {
                // Checks out the branch that triggered this build.
                // In a Multibranch Pipeline this covers main, feature branches,
                // and PRs automatically — no per-branch configuration needed.
                checkout scm
            }
        }

        stage('Build Image') {
            steps {
                dir('starter') {
                    // Changes working directory to the starter folder where the Dockerfile is located.
                    // This is required because the Dockerfile is not in the root of the repo.
                    // Builds the Docker image using the multi-stage Dockerfile from Lab 06.
                    // Tags with the Jenkins build number so every build produces a uniquely
                    // tagged image — avoids overwriting previous builds' artefacts.
                    sh "docker build -t ${IMAGE_NAME}:${BUILD_NUMBER} ."
                }
            }
        }

        stage('Test') {
            steps {
                dir('starter') {
                    // Runs the Maven test suite inside the build environment.
                    // -B (batch mode) suppresses interactive prompts so output is clean in logs.
                    sh "mvn -B test"
                }
            }
            post {
                always {
                    // Publishes JUnit XML results to Jenkins regardless of pass/fail.
                    // This gives a test-trend chart in the Jenkins UI and lets branch
                    // protection rules check the test result as a status check.
                    junit 'starter/target/surefire-reports/*.xml'
                }
            }
        }
    }

    post {
        failure {
            // Notifies the team on build failure. Replace with your notification
            // mechanism (Slack, email, Teams) once Jenkins is configured.
            echo "Build ${BUILD_NUMBER} failed — check console output."
        }
        success {
            echo "Build ${BUILD_NUMBER} passed."
        }
    }
}
