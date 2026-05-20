pipeline {
    agent any

    triggers {
        cron('0 2 * * *') // каждый день в 02:00
    }

    environment {
        GIT_REPO_URL       = 'https://github.com/your-org/your-repo.git' // замените на ваш репозиторий
        GIT_CREDENTIALS_ID = 'your-git-credentials-id'                   // ID credentials (Username/Password) в Jenkins
        GIT_BRANCH         = 'main'                                       // ветка репозитория
    }

    stages {
        stage('Checkout') {
            steps {
                git(
                    url: env.GIT_REPO_URL,
                    credentialsId: env.GIT_CREDENTIALS_ID,
                    branch: env.GIT_BRANCH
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

                    def tagList    = tags.split('\n') as List
                    def deletedTags = []
                    def failedTags  = []
                    def batchSize   = 10
                    def totalTags   = tagList.size()
                    def batchNum    = 0

                    echo "Всего тегов для удаления: ${totalTags}"

                    withCredentials([usernamePassword(
                        credentialsId: env.GIT_CREDENTIALS_ID,
                        usernameVariable: 'GIT_USER',
                        passwordVariable: 'GIT_PASSWORD'
                    )]) {
                        while (tagList) {
                            def batch      = tagList.take(batchSize)
                            tagList        = tagList.drop(batchSize)
                            batchNum++

                            echo "------------------------------------------"
                            echo "Батч ${batchNum}: обрабатываю ${batch.size()} тег(ов)..."

                            def batchDeleted = []

                            // Удаление локальных тегов батча
                            batch.each { tag ->
                                try {
                                    sh "git tag -d '${tag}'"
                                    batchDeleted << tag
                                    deletedTags  << tag
                                } catch (e) {
                                    failedTags << tag
                                    echo "  [ОШИБКА] Локальное удаление: ${tag} — ${e.message}"
                                }
                            }

                            // Пуш удалений на remote
                            if (batchDeleted) {
                                def deleteRefs = batchDeleted.collect { ":refs/tags/${it}" }.join(' ')
                                sh """
                                    set +x
                                    git \
                                        -c credential.helper='' \
                                        -c 'credential.helper=!f() { echo "username=\$GIT_USER"; echo "password=\$GIT_PASSWORD"; }; f' \
                                        push origin ${deleteRefs}
                                """
                                echo "  Запушено: ${batchDeleted.size()} тег(ов) — [${batchDeleted.join(', ')}]"
                            }

                            echo "  Прогресс: ${deletedTags.size() + failedTags.size()} / ${totalTags}"
                        }
                    }

                    echo "=========================================="
                    echo "Итог удаления тегов (${deletedTags.size()} из ${totalTags}):"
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
