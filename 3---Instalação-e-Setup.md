## Guia de Instalação Rápida (Quick Start)

### Requisitos

- PHP 8+ com extensões padrão (`json`; `fileinfo` não é necessária).
- Terminal/CLI.
- Opcional: `cron` (Linux/macOS) ou Agendador de Tarefas do Windows.

### Estrutura mínima do projeto

```text
autotask/
├── src/
│   └── AutoTask.php
├── config/
│   └── tasks.php
├── apps/
│   ├── limpeza/tasks.php
│   └── relatorios/tasks.php
├── storage/
│   ├── state.json
│   ├── logs.jsonl
│   └── locks/
├── run.php
└── run-task.php
```

### Passo a passo

**1. Crie as pastas:**

```bash
mkdir -p src config apps/limpeza apps/relatorios storage/locks
```

**2. Crie a configuração externa (`config/tasks.php`):**

```php
<?php

return [
    'tasks' => [
        'hello_world' => [
            'description' => 'Imprime Hello World',
            'frequency'   => ['type' => 'interval', 'minutes' => 1],
            'max_retries' => 0,
        ],
        'limpar_temporarios' => [
            'description' => 'Remove arquivos temporários antigos',
            'frequency'   => ['type' => 'daily', 'time' => '08:00'],
            'max_retries' => 2,
        ],
        'tarefa_com_erro' => [
            'description' => 'Sempre falha para testar retentativas',
            'frequency'   => ['type' => 'interval', 'minutes' => 2],
            'max_retries' => 3,
        ],
    ],
];
```

**3. Crie o ponto de entrada (`run.php`):**

```php
<?php

require __DIR__ . '/src/AutoTask.php';
require __DIR__ . '/apps/limpeza/tasks.php';
require __DIR__ . '/apps/relatorios/tasks.php';

$config = require __DIR__ . '/config/tasks.php';
$core   = new AutoTask($config, __DIR__ . '/storage');

// Registra as tarefas (aplicação)
$core->register('hello_world', 'helloWorld');
$core->register('limpar_temporarios', 'limparTemporarios');
$core->register('tarefa_com_erro', 'tarefaComErro');

$cmd = $argv[1] ?? 'pending';

if ($cmd === 'pending') {
    $core->runPending();
} elseif ($cmd === 'task' && isset($argv[2])) {
    $core->runTask($argv[2]);
} else {
    fwrite(STDERR, "Uso: php run.php pending | php run.php task <nome>\n");
    exit(1);
}
```

**4. Execute:**

```bash
php run.php pending
php run.php task hello_world
```

**5. Agendamento periódico:**

- **Linux/macOS (cron):**

  ```bash
  * * * * * cd /caminho/autotask && php run.php pending
  ```

- **Windows:** crie uma tarefa no Agendador de Tarefas chamando `php.exe run.php pending` a cada minuto.

### Comandos principais

- `php run.php pending` — executa todas as tarefas pendentes.
- `php run.php task hello_world` — executa uma tarefa manualmente.
- Os logs ficam em `storage/logs.jsonl`; o estado em `storage/state.json`.