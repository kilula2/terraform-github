# Практическая работа №13 — Terraform и GitHub

Terraform управляет учебным репозиторием GitHub, защитой ветки `main`,
доступом проверяющего и webhook. Webhook настроен на события `issues`
и `pull_request` и отключён после проверки доставки.

## Запуск

1. Выполните `cp terraform.tfvars.example terraform.tfvars` и замените заглушки.
2. В Bash передайте токен GitHub classic с правами `public_repo` и `read:org`:

   ```bash
   read -r -s -p 'GitHub token: ' GITHUB_TOKEN
   printf '\n'
   export GITHUB_TOKEN
   ```

3. Выполните `terraform init` и `terraform plan -out=lab.tfplan`.
4. Проверьте план и примените его командой `terraform apply lab.tfplan`.

Для новой инфраструктуры имя репозитория должно быть свободно. Для управления
существующими ресурсами понадобится исходный Terraform state или импорт ресурсов.
