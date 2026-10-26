## O que é este Framework e para que serve?

O **autoTask** é um framework em PHP para agendamento e execução de tarefas automáticas. Ele resolve o problema de gerenciar várias tarefas repetitivas sem espalhar scripts, sem implementar logs e retentativas em cada uma e sem correr o risco de executar a mesma tarefa duas vezes ao mesmo tempo.

### O que ele oferece

- Registro de tarefas com nome, descrição e função responsável.
- Frequência configurável: intervalo em minutos, execução diária ou horários definidos.
- Identificação de tarefas aptas a executar com base na última execução.
- Execução com registro de início, término, duração e resultado.
- Tratamento de exceções: uma tarefa com erro não impede automaticamente as demais.
- Retentativas configuráveis para tarefas que falharem.
- Logs com duração, situação final e mensagem de erro.
- Bloqueio para impedir execução simultânea da mesma tarefa.
- Comandos para executar uma tarefa manualmente e todas as tarefas pendentes.
- Demonstração com pelo menos três tarefas.
- Separação entre núcleo e aplicação.
- Configuração externa sem alterar o núcleo.
- Reutilização por duas aplicações diferentes.

### O que você precisa saber antes de usar

- PHP 8+ instalado e acesso ao terminal.
- Noções básicas de funções, arrays e exceções em PHP.
- Conceito de agendamento (`cron` ou Agendador de Tarefas do Windows).

> **Exemplo:** sem o autoTask, você teria vários scripts separados, cada um com seu próprio controle de log e retentativa. Com o autoTask, você registra as tarefas em uma configuração e o núcleo cuida do agendamento, da execução, dos logs e do bloqueio de concorrência.