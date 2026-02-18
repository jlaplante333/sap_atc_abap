if (env.LOCAL_RUN?.toBoolean()) {
    pipeline {
        agent any
        stages {
            stage('Local Smoke') {
                steps {
                    echo 'LOCAL_RUN enabled: running a local smoke pipeline only.'
                    sh 'pwd'
                    sh 'ls -la'
                    sh 'cat atcConfig.yml'
                    sh 'cat repositories.yml'
                }
            }
        }
    }
} else {
    library('piper-lib-os')
    abapEnvironmentPipeline script: this
}
