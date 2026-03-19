def sendEmail(jobName, jobID, jonStatus, outStr) {
    echo "Job: ${jobName} (ID: ${jobID}): ${jonStatus}!"
    echo "${outStr}"
}

def outStr = ""

pipeline {
    agent any
    parameters {
        string (
            name: "ARTIFACT_NAME",
            defaultValue: "defName.zip",
            description: "final zipfile name"
        )
        booleanParam (
            description: 'fail pipeline',
            name: 'FAIL_PIPELINE'
        )
        booleanParam (
            description: 'Run the test',
            name: 'RUN_TEST',
            defaultValue: true
        )
        booleanParam (
            description: 'Send the email',
            name: 'SEND_EMAIL',
            defaultValue: true
        )
    }

    stages {
        stage('Dynamic') {
            when {
                branch 'feature/multi/*'
            }
            steps {
                echo "Dynamic"
            }
        }
        stage('Download') {
            steps {
                echo 'Download'
                withCredentials (
                    [usernamePassword(credentialsId: 'BILBIJA_CREDENTIAL_ID', passwordVariable: 'pwd', usernameVariable: 'user')]
                ) {
                    echo "user: ${user}, password: ${pwd}"
                }
                cleanWs()
                script {
                    if ( params.FAIL_PIPELINE ) {
                        bat (
                            script: "exit 1"
                        )
                    }
                }
                dir('pipeline') {
                    git branch: 'pipeline', url: 'https://github.com/KLevon/jenkins-course'
                }
                rtDownload (
                    serverId: 'vjezba_jfrog',
                    spec: '''{
                        "files": [
                            {
                                "pattern": "generic-local/libraries/printer.zip",
                                "target": "./",
                                "flat": "true"
                            }
                        ]
                    }'''
                )
                unzip (
                    zipFile: "printer.zip",
                    dir: "pipeline"
                )
            }
        }
        stage('Build') {
            steps {
                echo 'Build'
                bat (
                    script: """
                        cd pipeline
                        Makefile.bat
                    """
                )
            }
        }
        stage('Test') {
            when {
                equals expected: true,
                actual: params.RUN_TEST
            }
            steps {
                echo 'Test'
                dir('pipeline') {
                    script {
                        def array = ["printer", "scanner", "main"]

                        for (element in array) {
                            outStr += bat (
                                script: "Tests.bat ${element}",
                                returnStdout: true
                            ).trim()
                        }
                    }
                }
            }
        }
        stage('Publish') {
            steps {
                echo 'Publish'
                script {
                    zip (
                        zipFile: params.ARTIFACT_NAME,
                        archive: true,
                        dir: "pipeline",
                        glob: ""
                    )
                }
                rtUpload (
                    serverId: 'vjezba_jfrog',
                    spec: """{
                        "files": [
                            {
                                "pattern": "${params.ARTIFACT_NAME}",
                                "target": "generic-local/release/bilbija/${env.BUILD_ID}/"
                            }
                        ]
                    }"""
                )
                // script {
                //     sendEmail(env.JOB_NAME, env.BUILD_ID, currentBuild.currentResult)
                // }
            }
        }
    }
    post {
        success {
            script {
                if ( params.SEND_EMAIL ) {
                    sendEmail(env.JOB_NAME, env.BUILD_ID, currentBuild.currentResult, outStr)
                }
            }
        }
        failure {
            sendEmail(env.JOB_NAME, env.BUILD_ID, currentBuild.currentResult, outStr)
        }
        unstable {
            sendEmail(env.JOB_NAME, env.BUILD_ID, currentBuild.currentResult, outStr)
        }
    }
}
