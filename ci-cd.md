# CI/CD — непрерывная интеграция и доставка

CI/CD автоматизирует сборку, тесты и выкатку приложения при каждом коммите или merge.

## CI (Continuous Integration)

- Каждый push/PR запускает сборку и тесты.
- Раннее обнаружение ошибок до merge в основную ветку.
- Инструменты: GitHub Actions, GitLab CI, Jenkins, CircleCI.

## CD (Continuous Delivery / Deployment)

- **Continuous Delivery** — код всегда готов к деплою, релиз делается вручную.
- **Continuous Deployment** — каждый успешный проход pipeline автоматически выкатывается в прод.

## Пример минимального pipeline (GitHub Actions)

```yaml
name: Build and Test
on: [push]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Run tests
        run: npm test
```
