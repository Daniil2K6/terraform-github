# Практика 13 — Terraform/GitHub

Подготовить закрытый файл `terraform.tfvars` из примера и экспортировать токен только в текущую сессию терминала способом из задания №13. Не добавлять `.tfvars`, state, планы или URL временного webhook в Git. До `apply` всегда просматривать `terraform show lab.tfplan`.

```bash
umask 077
cp terraform.tfvars.example terraform.tfvars
# Заменить login, collaborator и URL временного HTTPS webhook
export GITHUB_TOKEN=... # значение вводить локально, не сохранять в истории
terraform init
terraform fmt
terraform validate
terraform plan -out=lab.tfplan
terraform show lab.tfplan
terraform apply lab.tfplan
terraform state list
terraform plan -detailed-exitcode
```

Ожидаемые адреса state: `github_repository.lab`, `github_branch_protection.main`, `github_repository_collaborator.reviewer`, `github_repository_webhook.events`. Требуется завершить эксперимент ручного drift и доказать код `2`, затем `apply` и код `0`. Создание webhook не означает доставку: подтвердить событие в GitHub → Settings → Webhooks → Recent Deliveries.

В этом наборе в HCL включено `pull_request` заранее, чтобы оно соответствовало самостоятельному пункту задания. Для повторения аудиторной части сначала примените только `events = ["issues"]`, затем добавьте `pull_request` отдельным изменением.
