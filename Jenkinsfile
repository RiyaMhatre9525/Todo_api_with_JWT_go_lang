stage('Fetch Secrets from Vault') {
    steps {
        sh '''
        export DATABASE_URL=$(vault kv get -field=DATABASE_URL dev/todo-api)
        export JWT_SECRET=$(vault kv get -field=JWT_SECRET dev/todo-api)
        export PORT=$(vault kv get -field=PORT dev/todo-api)

        echo "Secrets fetched from Vault successfully"
        '''
    }
}
