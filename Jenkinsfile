pipeline {
    agent any

    environment {
        OWNER = 'mee001'
        REPO_NAME = 'app-source'
        GITHUB_TOKEN = credentials('github-token-latest')
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Fetch Context') {
            steps {
                script {
                    echo "Branch: ${env.BRANCH_NAME}"
                    echo "PR Number: ${env.CHANGE_ID}"
                    echo "Commit: ${env.GIT_COMMIT}"
                    if (!env.CHANGE_ID) {
                        sh """
                        curl -s -H "Authorization: token ${GITHUB_TOKEN_PSW}" -H "Accept: application/vnd.github.v3+json" https://api.github.com/repos/${OWNER}/${REPO_NAME}/pulls/${env.CHANGE_ID} > pr.json
                        cat pr.json
                        """
                    } else {
                        echo "Branch build, not PR - skipping PR fetch"
                    }
                }
            }
        }

        stage('Run Evaluation') {
            steps {
                sh """
                ls -la
                dir('evaluation') {
                    git url: 'https://github.com/mee001/app-evaluation.git', branch: 'main'
                }
                python3 evaluation/evaluate.py || python3 evaluation.py || python3 scripts/evaluate.py
                cat evaluation_report.json
                """
            }
        }

        stage('Approve & Merge or Reject') {
            steps {
                script {
                    if (!env.CHANGE_ID) {
                        echo "Branch build, not PR - skipping merge"
                        return
                    }
                    def prNumber = env.CHANGE_ID
                    // No readJSON, No JsonSlurper - use python3 via shell, sandbox-safe
                    def score = sh(script: "python3 -c \"import json; print(json.load(open('evaluation_report.json'))['score'])\"", returnStdout: true).trim().toInteger()
                    echo "Score: ${score}/100 for PR ${prNumber}"
                    if (score >= 70) {
                        echo "Score >= 70 - Approving and Merging"
                        sh """
                        curl -s -X POST -H "Authorization: token ${GITHUB_TOKEN_PSW}" -H "Accept: application/vnd.github.v3+json" https://api.github.com/repos/${OWNER}/${REPO_NAME}/pulls/${prNumber}/reviews -d '{"event":"APPROVE","body":"Auto-approved by Jenkins. Score: ${score}/100"}'
                        curl -s -X PUT -H "Authorization: token ${GITHUB_TOKEN_PSW}" -H "Accept: application/vnd.github.v3+json" https://api.github.com/repos/${OWNER}/${REPO_NAME}/pulls/${prNumber}/merge -d '{"commit_title":"Auto-merge by Jenkins","merge_method":"merge"}'
                        """
                    } else {
                        echo "Score < 70 - Requesting changes"
                        sh """
                        curl -s -X POST -H "Authorization: token ${GITHUB_TOKEN_PSW}" -H "Accept: application/vnd.github.v3+json" https://api.github.com/repos/${OWNER}/${REPO_NAME}/pulls/${prNumber}/reviews -d '{"event":"REQUEST_CHANGES","body":"Auto-rejected by Jenkins. Score: ${score}/100"}'
                        """
                        error("Evaluation failed. Score ${score} < 70. PR blocked.")
                    }
                }
            }
        }
    }
}
