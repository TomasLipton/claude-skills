# claude-skills

Личный маркетплейс плагинов Claude Code. Внутри один плагин `my-skills` со скиллом `coordinator`.

```
.claude-plugin/marketplace.json          маркетплейс «tomaslipton-skills»
plugins/my-skills/.claude-plugin/plugin.json
plugins/my-skills/skills/coordinator/SKILL.md
```

## Скилл `coordinator`

Превращает текущий чат в координатора: чат только обсуждает, а каждую задачу отдаёт в новый подчат (`start_session`) или сабагенту на Opus 5.5, сам код не трогает. Включается только по явному вызову (`disable-model-invocation: true`, сам Claude его не подхватит) и действует только в чате, где его вызвали.

Вызов в чате:

```
/my-skills:coordinator
```

Если в длинном чате правила начали ослабевать, вызовите скилл ещё раз.

## Подключить на новом устройстве

Репозиторий приватный, поэтому на устройстве должен работать доступ к GitHub через git (Claude Code берёт его из настроек git, токен в маркетплейсе не хранится). Проще всего войти под аккаунтом TomasLipton и подключить gh к git:

```bash
gh auth login
```

```bash
gh auth setup-git
```

Или настройте SSH-ключ. Переменной `GITHUB_TOKEN` одной не хватит.

В чате Claude Code (CLI или вкладка Code в десктопе):

```
/plugin marketplace add TomasLipton/claude-skills
/plugin install my-skills@tomaslipton-skills
```

То же из терминала:

```bash
claude plugin marketplace add TomasLipton/claude-skills
```

```bash
claude plugin install my-skills@tomaslipton-skills
```

После установки перезапустите Claude Code (или откройте новую сессию), затем проверьте, что скилл виден: наберите `/my-skills:` в поле ввода.

## Обновить

1. Поменяйте `SKILL.md`, поднимите `version` в `plugins/my-skills/.claude-plugin/plugin.json` и в `.claude-plugin/marketplace.json`, закоммитьте и запушьте.
2. На каждом устройстве:

```bash
claude plugin marketplace update tomaslipton-skills
```

```bash
claude plugin update my-skills@tomaslipton-skills
```

Затем перезапустите Claude Code. В чате то же самое: `/plugin marketplace update tomaslipton-skills`, дальше `/plugin` → Installed → my-skills → Update.

## Добавить новый скилл

Создайте папку `plugins/my-skills/skills/<имя>/SKILL.md` с frontmatter (`name`, `description`), поднимите версию и обновите, как выше. Вызов: `/my-skills:<имя>`.

Проверка перед пушем:

```bash
claude plugin validate .
```
