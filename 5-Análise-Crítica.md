## Vale a pena usar? (Pontos Fortes e Fracos)

### Pontos fortes

- **Simplicidade:** um único núcleo em PHP, sem dependências externas.
- **Configuração externa:** frequências e retentativas ficam em `config/tasks.php`.
- **Separação núcleo/aplicação:** o núcleo não conhece as tarefas concretas.
- **Reutilização:** duas aplicações usam o mesmo `AutoTask`.
- **Tratamento de erros:** exceções capturadas, logs claros e retentativas.
- **Concorrência:** `flock` impede execução simultânea da mesma tarefa.
- **Comandos manuais:** úteis para testes e operação.
- **Portabilidade:** roda em qualquer ambiente com PHP CLI.

### Pontos fracos

- **Escopo local:** não é distribuído; para múltiplos servidores seria necessário adaptar.
- **Armazenamento em arquivos:** simples, mas não ideal para alto volume.
- **Sem interface web:** operação via CLI.
- **Agendamento depende do sistema:** `cron` ou Agendador de Tarefas.
- **Não substitui orquestradores complexos:** fluxos com dependências entre tarefas exigem complemento.

### Quando vale a pena

- Múltiplas tarefas repetitivas em um único servidor.
- Necessidade de logs, retentativas e bloqueio de concorrência sem infraestrutura pesada.
- Equipes que já usam PHP e querem algo simples.
- Projetos acadêmicos ou pequenos serviços internos.

### Quando não vale a pena

- Tarefas únicas e descartáveis.
- Ambientes distribuídos que já usam Airflow, Kubernetes CronJobs etc.
- Necessidade de interface gráfica ou controle multiusuário.