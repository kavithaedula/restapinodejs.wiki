```javascript

#!/usr/bin/env groovy

import groovy.json.JsonOutput
import groovy.json.JsonSlurper
import hudson.model.*
import hudson.EnvVars
import groovy.json.JsonSlurperClassic
import groovy.json.JsonBuilder
import groovy.json.JsonOutput
import java.net.URL

def projectProperties = [
        [$class: 'BuildDiscarderProperty', strategy: [$class: 'LogRotator', numToKeepStr: '50']],
]

properties(projectProperties)

node("linux") {
    currentBuild.result = "SUCCESS"

    fromemail = 'noreply@.com'
    toemail = ''
    CleanBuild = true
    EmailNotification = true

    currentBuild.result = "SUCCESS"
    timestamps {
        ansiColor('xterm') {
            try {
                def workspace = pwd()
                echo "Building Job at ${workspace}"

                if (JOB_BASE_NAME.toLowerCase().endsWith('qa_prd')) {
                    stage('Wait for user to input text?') {
                        try {
                            timeout(time: 300, unit: 'SECONDS') {
                                script {
                                    def userInput = input(id: 'userInput', message: 'Merge to?',
                                            parameters: [[$class: 'ChoiceParameterDefinition', defaultValue: 'QA',
                                                          description: 'describing choices', name: 'BUILD_ENV', choices: "QA\nPRD"]
                                                         ,
                                                         [$class: 'TextParameterDefinition', defaultValue: '', description: 'Docker Image TAG ( eg. 1.5.23.67)', name: 'imageTag']])

                                    BUILD_ENV = userInput['BUILD_ENV']
                                    imageTag = userInput['imageTag']
                                    println (BUILD_ENV)
                                    println(imageTag)
                                }
                            }
                        } catch(err) { // timeout reached or input false
                            error("Input not Received")
                        }
                    }
                } else {
                    try {
                        echo "BUILD_ENV is:" + BUILD_ENV
                    } catch (ex) {
                        BUILD_ENV = 'DEV'
                    }
                }
                sh 'printenv'
                echo "Env: $BUILD_ENV"

                BUILD_LOWER_ENV = "${BUILD_ENV.toLowerCase()}"
                BUILD_ENV = "${BUILD_ENV.toUpperCase()}"

                stage('Clean workspace') {
                    if (CleanBuild == true) {
                        deleteDir()
                    }
                    sh 'ls -lahtr'
                }

                stage('Per-build') {
                    print "Environment will be : $BUILD_ENV"
                    sh '[ -f /usr/bin/npm ] &&  npm version'
                }

                stage('Check Out') {
                    echo 'Check Out..'
                    checkout scm

                    files = findFiles(glob: 'app_info.yaml')
                    filename = files[0]
                    println "fileame :$filename"
                    obj = readYaml file: "$filename"

                    println obj.Servers."${BUILD_ENV}"
                    imageName = obj.applicaton.appname
                    AppID = obj.applicaton.appid
                    println "Appname: $imageName"

                    toemail = obj.BuildEmai.email
                    println "Build Email: $toemail"

                    NAMESPACE = "${obj.applicaton.namespace}-${BUILD_LOWER_ENV}"
                    println "Name space ${NAMESPACE}"

                    def versionProps = readProperties file: 'version.properties'
                    def _major = versionProps['MAJOR'].toInteger()
                    def _minor = versionProps['MINOR'].toInteger()
                    def _patch = versionProps['PATCH'].toInteger()

                    if (BUILD_ENV == 'DEV') {
                        imageTag = "${_major}.${_minor}.${_patch}.${BUILD_NUMBER}"
                    }
                    println "imageTag: ${imageTag}"
                }

                if (BUILD_ENV == 'DEV') {
                    stage('SonarQube analysis') {

                        if (fileExists('sonar-project.properties')) {
                            def scannerHome = tool 'SonarQubeScanner'
                            withSonarQubeEnv('sonar-dev') {
                                sh "${scannerHome}/bin/sonar-scanner"
                            }
                        } else {
                            echo 'sonar-project.properties: file not found skipping sonar scan'
                        }
                    }

                    def container
                    stage('Build docker image') {
                        dir('.') {
                            FullImageTag = "registry.xyz.com:5000/xyz/${AppID}-${imageName}:${imageTag}"
                            echo "Creating the container ${FullImageTag}"
                            docker.withRegistry('https://registry.xyz.com:5000', 'docker-registry') {
                                container = docker.build("${FullImageTag}")
                            }
                        }
                    }

                    stage('Scan Image for Security') {
                        localIP = '192.168.37.34'
                        println "local IP ${localIP}, testing jenkins clair"
                        runcmd = "clair-scanner --clair ${clairURL} --ip ${localIP} ${FullImageTag}"
                        sh "${runcmd}"
                    }

                    stage('Publish docker image') {
                        docker.withRegistry('https://registry.xyz.com:5000', 'docker-registry') {
                            container.push()
                            container.push("latest")
                        }
                    }
                }
               stage('Deploy to Kubernetes') {

                    if (!imageTag) {
                        error("Image Tag is empty, we can't deploy the code")
                    }

                    print "Environment PATH : ${env.PATH}"
                    env.KUBECONFIG = "/home/jenkins/.kube-${BUILD_LOWER_ENV}/config"
                    env.HELM_HOME = "/home/jenkins/helm_${BUILD_LOWER_ENV}"
                    release = "${imageName}-${BUILD_LOWER_ENV}"

                    sh(script: """helm init --client-only --skip-refresh
                        helm list --namespace  ${NAMESPACE}                      
                                            
                        [ -z \"\$(helm ls --short ${release} --namespace ${NAMESPACE} 2>/dev/null | egrep "^${release}\$" )\" ] || helm delete --purge ${release} 
                      
                        helm install --namespace  ${NAMESPACE} --set "env=${BUILD_LOWER_ENV}"  --set image.tag=${imageTag}  --debug --name ${release} microservice -f microservice/values-${imageName}-${BUILD_LOWER_ENV}.yaml
                                           
                    """, returnStdout: true)
                }
                stage('Cleanup') {
                    if (EmailNotification == true) {
                        mail from: fromemail, replyTo: toemail, to: toemail,
                                subject: 'project build successful',
                                body: 'project build successful'
                    }
                    if (CleanBuild == true) {
                        echo 'prune and cleanup'
                        deleteDir()
                    }
                }
            } catch (err) {
                currentBuild.result = "FAILURE"
                mail from: fromemail, replyTo: toemail, to: toemail,
                        subject: 'project build failed',
                        body: "project build error is here: ${env.BUILD_URL}"
                throw err
            }
        }
    }
}