# smarthome-gitops-infra

Репозиторий релизного стенда сервиса правил «СмартДома»: за каталогом `canary/` следит Argo CD, namespace `gitops05-release`.

Тег образа изменяется только слиянием Pull Request, который создаёт конвейер репозитория [smarthome-gitops](https://github.com/stepanovahehehehe/smarthome-gitops). Выкат выполняет Argo Rollouts: 10 % → пауза 3 минуты → 100 %.
