
The following is a heavily annotated [Jenkinsfile](Jenkinsfile) as used to run a reference pipeline.

Pipelines by their nature are largely boiler-plate and reused with minimal changes - as such **we create pipelines like the following via templates** Therefore the below is intended as a high level example of "what's going on" rather than an example that will require coding.

Code comments are included and are always `//lines that start with two forward slashes`.

```json
pipeline {
    agent {
        label 'master'
    }
    stages {
        // Stage 1 - Test that the reference data is appropriately formatted  
        stage('Test') {
            agent {
                // 1.1 We select the agent (agin, this is a docker container) our validation tool will run on/in.
                docker {
                    image 'cloudfluff/csvlint'
                    reuseNode true
                }
            }
            steps {
                1.2 We execute a shell command to run the 'csvlint' tool with codelists-metadata.json as an argument
                script {
                    ansiColor('xterm') {
                        sh "csvlint -s codelists-metadata.json"
                    }
                }
            }
        }
        // Stage 2 -
        stage('Upload draftset') {
            steps {
                script {
                    jobDraft.replace()
                    def codelists = readJSON(file: 'codelists-metadata.json')
                    for (def table : codelists['tables']) {
                        String codelistFilename = table['url']
                        String label = table['rdfs:label']
                        uploadCodelist(codelistFilename, label)
                    }
                    uploadComponents("components.csv")
                }
            }
        }
        // Stage 3 - Publish the reference data to the PMD platform
        stage('Publish') {
            steps {
                script {
                    jobDraft.publish()
                }
            }
        }
    }
    post {
        //
        success {
            build job: '../GDP-tests', wait: false
        }
    }
}
```
