pipeline {
    agent any
    environment {
        REPO2_URL = 'https://github.com/mee001/app-evaluation.git'
        GITHUB_TOKEN = credentials('github-token-latest')
        PR_NUMBER = "${env.CHANGE_ID}"
        OWNER = 'mee001'
        REPO_NAME = 'app-source'
    }
    stages {
        stage('Checkout PR Code - Repo 1') {
            steps {
                checkout scm
                sh 'ls -la'
            }
        }
        stage('Fetch Evaluation Script - Repo 2') {
            steps {
                dir('evaluation') {
                    git url: "${REPO2_URL}", branch: 'main', credentialsId: 'github-token-latest'
                    sh 'ls -la'
                }
            }
        }
        stage('Run Evaluation') {
            steps {
                sh 'cp evaluation/evaluate.py ./evaluate.py'
                sh 'python3 evaluate.py || true'
                sh 'cat evaluation_report.txt'
                archiveArtifacts artifacts: 'evaluation_report.*', allowEmptyArchive: true
            }
        }
        stage('Approve & Merge or Reject') {
            steps {
                script {
                    if (!env.CHANGE_ID) {
                        echo "Branch build, not PR - skipping merge"
                        return
                    }
                    def reportText = readFile file: 'evaluation_report.json'
                    def report = new groovy.json.JsonSlurperClassic().parseText(reportText)
                    def score = report.score.toInteger()
                    echo "Score: ${score}"
                    if (score >= 70) {
                        sh """
                        curl -s -X POST -H "Authorization: token ${GITHUB_TOKEN}" -H "Accept: application/vnd.github.v3+json" https://api.github.com/repos/${OWNER}/${REPO_NAME}/pulls/${PR_NUMBER}/reviews -d '{"event":"APPROVE","body":"Auto-approved by Jenkins. Score: ${score}/100"}'
                        curl -s -X PUT -H "Authorization: token ${GITHUB_TOKEN}" -H "Accept: application/vnd.github.v3+json" https://api.github.com/repos/${OWNER}/${REPO_NAME}/pulls/${PR_NUMBER}/merge -d '{"commit_title":"Auto-merge by Jenkins","merge_method":"merge"}'
                        """
                    } else {
                        sh """
                        curl -s -X POST -H "Authorization: token ${GITHUB_TOKEN}" -H "Accept: application/vnd.github.v3+json" https://api.github.com/repos/${OWNER}/${REPO_NAME}/pulls/${PR_NUMBER}/reviews -d '{"event":"REQUEST_CHANGES","body":"Auto-rejected by Jenkins. Score: ${score}/100"}'
                        """
                        error("Evaluation failed. Score ${score} < 70. PR blocked.")
                    }
                }
            }
        }
    }
}
