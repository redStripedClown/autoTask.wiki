## Meu Primeiro Projeto (Exemplo "Hello World")

Neste tutorial, criamos três tarefas: uma normal, uma de limpeza e uma que falha para demonstrar retentativas.

### `apps/limpeza/tasks.php`

```php
<?php

function helloWorld(): void
{
    echo "Hello World!\n";
}

function limparTemporarios(): void
{
    $dir = sys_get_temp_dir();
    $removidos = 0;
    foreach (glob($dir . '/autotask_*') as $arquivo) {
        if (is_file($arquivo) && @unlink($arquivo)) {
            $removidos++;
        }
    }
    echo "Arquivos temporários removidos: {$removidos}\n";
}

function tarefaComErro(): void
{
    throw new RuntimeException("Erro simulado para teste de retentativa");
}
```

A função `limparTemporarios` usa um padrão seguro (`autotask_*`) para não apagar arquivos aleatórios do sistema.

### `config/tasks.php`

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

### Execução

```bash
php run.php pending
```

### Saída esperada

```text
Hello World!
Arquivos temporários removidos: 0
[log] tarefa_com_erro: falha após 4 tentativas (3 retentativas)
```

O log em `storage/logs.jsonl` terá linhas como:

```json
{"task":"hello_world","start":"2026-10-26T10:00:00-03:00","duration":0.0002,"status":"sucesso","attempts":1,"error":null}
{"task":"tarefa_com_erro","start":"2026-10-26T10:00:00-03:00","duration":0.0005,"status":"falha","attempts":4,"error":"Erro simulado para teste de retentativa"}
```

### Explicação das linhas principais

- `register('hello_world', 'helloWorld')`: associa o nome lógico da configuração à função PHP.
- `runPending()`: percorre a configuração e executa apenas tarefas cuja frequência já venceu.
- `flock($lock, LOCK_EX | LOCK_NB)`: impede que a mesma tarefa rode simultaneamente.
- `do { ... } while ($attempt <= $max)`: executa a tarefa e, em caso de exceção, tenta novamente até o limite.
- `file_put_contents($this->logFile, ...)`: grava o log em formato JSONL.

### Dicas de erros comuns

- **Tarefa não executa:** verifique se a frequência já venceu. Use `php run.php task nome` para forçar.
- **Erro de configuração ausente:** toda tarefa registrada precisa existir em `config/tasks.php`.
- **Retentativas não ocorrem:** confirme `max_retries` na configuração.
- **Execução ignorada:** se outra execução da mesma tarefa estiver ativa, o log registrará "Ignorada: execução anterior ainda ativa".
- **Permissões:** garanta que a pasta `storage/` tenha permissão de escrita.

### Segunda aplicação (reutilização)

Crie `apps/relatorios/tasks.php`:

```php
<?php

function gerarRelatorioDiario(): void
{
    file_put_contents(__DIR__ . '/../../storage/relatorio.txt', "Relatório gerado em " . date('c') . "\n", FILE_APPEND);
}
```

E adicione em `config/tasks.php`:

```php
'gerar_relatorio' => [
    'description' => 'Gera relatório diário',
    'frequency'   => ['type' => 'daily', 'time' => '08:00'],
    'max_retries' => 1,
],
```

Registre no `run.php`:

```php
$core->register('gerar_relatorio', 'gerarRelatorioDiario');
```

O mesmo núcleo atende agora duas aplicações: limpeza e relatórios.