# terraform-github

Учебный проект практической работы №13 по дисциплине
«Инструменты DevOps».

## Назначение

Декларативное управление ресурсами GitHub средствами Terraform:

- публичный репозиторий;
- защита ветки main;
- доступ коллаборатора;
- webhook для событий issues и pull_request.

## Требования

- Terraform 1.6 или новее;
- провайдер integrations/github версии 6.7.5;
- учётная запись GitHub;
- персональный токен с разрешением public_repo.

## Настройка проекта

Создайте файл переменных на основе шаблона:

```bash
cp terraform.tfvars.example terraform.tfvars
```

Замените значения-заглушки действительными значениями.

Передайте токен GitHub через переменную окружения:

```bash
read -r -s -p 'GitHub token: ' GITHUB_TOKEN
printf '\n'
export GITHUB_TOKEN
```

Инициализируйте проект:

```bash
terraform init
terraform fmt
terraform validate
```

Сформируйте и проверьте план изменений:

```bash
terraform plan -out=lab.tfplan
terraform show lab.tfplan
```

После проверки примените сохранённый план:

```bash
terraform apply lab.tfplan
```

Для проверки состояния выполните:

```bash
terraform state list
terraform plan -detailed-exitcode
echo $?
```

## Состояние инфраструктуры

Terraform использует локальный файл terraform.tfstate.

Клонирование данного Git-репозитория не восстанавливает состояние Terraform.

При создании новой инфраструктуры имя управляемого
репозитория должно быть свободно.

Для управления существующими ресурсами необходимо
использовать исходный state либо импортировать ресурсы.

## Безопасность

Токены, terraform.tfvars, файлы состояния и сохранённые
планы не должны попадать в Git.

После завершения работы выполните:

```bash
rm -f lab.tfplan
unset GITHUB_TOKEN
```
