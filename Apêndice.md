## Requisitos atendidos

### Requisitos específicos do autoTask

1. **Registro com nome, descrição e função** — `config/tasks.php` + `register()`.
2. **Frequência por intervalo, diária ou horários** — `shouldRun()`.
3. **Identificação de tarefas aptas** — `runPending()`.
4. **Registro de início, término e resultado** — `logs.jsonl`.
5. **Exceções não impedem as demais** — cada tarefa é executada isoladamente.
6. **Retentativas com limite** — `max_retries` + laço `do/while`.
7. **Logs com duração, situação e erro** — `log()`.
8. **Impedir execução simultânea** — `flock`.
9. **Comandos manual e pendentes** — `php run.php task <nome>` e `php run.php pending`.
10. **Pelo menos três tarefas** — `hello_world`, `limpar_temporarios`, `tarefa_com_erro` (e `gerar_relatorio`).

### Requisitos gerais

- **Separação núcleo/aplicação:** `src/AutoTask.php` vs `apps/*/tasks.php`.
- **Configuração externa:** `config/tasks.php`.
- **Reutilização:** duas aplicações (limpeza e relatórios).
- **Tratamento de erros:** exceções capturadas e mensagens claras.
- **Demonstração funcional:** `php run.php pending`.
- **Documentação:** este manual.
- **Testes:** cenário normal (`hello_world`), entrada inválida/tarefa não registrada, falha com retentativas (`tarefa_com_erro`) e concorrência (execução simultânea é ignorada).

---

**Conclusão:** o autoTask em PHP atende aos requisitos com uma implementação mínima e didática. É indicado para quem precisa de agendamento local, logs e retentativas sem adicionar complexidade desnecessária.