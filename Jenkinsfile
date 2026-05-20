pipeline {
    agent any

    triggers {
        cron('0 2 * * *') // каждый день в 02:00
    }

    environment {
        GIT_REPO_URL      = 'https://github.com/your-org/your-repo.git' // замените на ваш репозиторий
        GIT_CREDENTIALS_ID = 'your-git-credentials-id'                  // ID credentials (Username/Password) в Jenkins
    }

    stages {
        stage('Checkout') {
            steps {
                git(
                    url: env.GIT_REPO_URL,
                    credentialsId: env.GIT_CREDENTIALS_ID,
                    branch: 'main'
                )
            }
        }

        stage('List Tags') {
            steps {
                script {
                    def tags = sh(script: 'git tag -l', returnStdout: true).trim()
                    if (tags) {
                        echo "Теги для удаления:\n${tags}"
                    } else {
                        echo "Тегов не найдено — удалять нечего."
                    }
                }
            }
        }

        stage('Delete Tags') {
            steps {
                script {
                    def tags = sh(script: 'git tag -l', returnStdout: true).trim()

                    if (!tags) {
                        echo "Теги отсутствуют, этап пропускается."
                        return
                    }

                    def tagList = tags.split('\n')
                    def deletedTags = []
                    def failedTags = []

                    // Удаление локальных тегов
                    tagList.each { tag ->
                        try {
                            sh "git tag -d '${tag}'"
                            deletedTags << tag
                        } catch (e) {
                            failedTags << tag
                            echo "Не удалось удалить локальный тег: ${tag} — ${e.message}"
                        }
                    }

                    // Удаление тегов из удалённого репозитория через HTTPS с логином/паролем
                    if (deletedTags) {
                        withCredentials([usernamePassword(
                            credentialsId: env.GIT_CREDENTIALS_ID,
                            usernameVariable: 'GIT_USER',
                            passwordVariable: 'GIT_PASSWORD'
                        )]) {
                            def repoWithCreds = env.GIT_REPO_URL
                                .replace('https://', "https://\${GIT_USER}:\${GIT_PASSWORD}@")

                            sh "git remote set-url origin '${repoWithCreds}'"

                            def deleteRefs = deletedTags.collect { ":refs/tags/${it}" }.join(' ')
                            sh "git push origin ${deleteRefs}"

                            // Убираем credentials из remote URL после использования
                            sh "git remote set-url origin '${env.GIT_REPO_URL}'"
                        }
                    }

                    echo "=========================================="
                    echo "Итог удаления тегов (${deletedTags.size()} из ${tagList.size()}):"
                    echo "=========================================="
                    deletedTags.each { tag -> echo "  [УДАЛЁН] ${tag}" }
                    failedTags.each  { tag -> echo "  [ОШИБКА] ${tag}" }
                    echo "=========================================="
                }
            }
        }
    }

    post {
        success {
            echo "Pipeline завершён успешно. Все теги удалены."
        }
        failure {
            echo "Pipeline завершился с ошибкой. Проверьте логи."
        }
    }
}
