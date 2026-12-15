pipeline {
    agent any

  environment {
    TF_VAR_subscription_id = credentials('azure-subscription-id')
    ANSIBLE_HOST_KEY_CHECKING = 'False'
}

    stages {
        stage('1. Descargar código de GitHub') {
            steps {
                checkout scm
            }
        }

        stage('2. Crear infraestructura en Azure (Terraform)') {
            steps {
                sh '''
                    terraform init
                    terraform apply -auto-approve
                '''
            }
        }

        stage('3. Configurar servidor web (Ansible)') {
            steps {
                sh '''
                    IP=$(terraform output -raw vm_public_ip)
                    echo "Esperando 30s a que arranque el servicio SSH en $IP..."
                    sleep 30
                    ansible-playbook -i "${IP}," -u azureuser --private-key clave_lab.pem playbook.yml
                '''
            }
        }

        stage('4. Validar que la web responde') {
            steps {
                sh '''
                    IP=$(terraform output -raw vm_public_ip)
                    curl -s http://$IP | grep "Desplegado"
                    echo "Web lista en: http://$IP"
                '''
            }
        }

        stage('5. Aprobar destrucción del laboratorio') {
            steps {
                input message: 'Abre la IP en tu navegador para comprobarlo. ¿Destruir recursos en Azure?', ok: 'Destruir todo'
            }
        }

        stage('6. Destruir infraestructura (Terraform)') {
            steps {
                sh 'terraform destroy -auto-approve'
            }
        }
    }
}