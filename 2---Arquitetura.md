## Como o Framework funciona por dentro?

A arquitetura do framework é baseada no padrão de projeto **Strategy**, que divide as responsabilidades em componentes independentes, facilitando a compreensão, a manutenção e a reutilização do código.

## Fluxo da arquitetura

<!-- Insira aqui a imagem do fluxo da arquitetura (arraste o arquivo para o editor da wiki) -->

## Conceitos principais

### 1. Motor (Retryer)

É o componente central do sistema, responsável por coordenar o processo de execução e as novas tentativas. Suas principais funções são:

- Receber a tarefa que o usuário deseja executar.
- Executar o processo de forma protegida contra falhas.
- Consultar a estratégia de parada sempre que ocorrer um erro.
- Acionar a estratégia de espera antes de realizar uma nova tentativa.
- Retornar o resultado final em caso de sucesso ou propagar o erro quando as tentativas forem encerradas.

### 2. Estratégia de Parada (StopStrategy)

É o componente responsável por definir quando o sistema deve interromper as tentativas. Suas principais funções são:

- Controlar a quantidade de tentativas realizadas.
- Determinar quando o sistema deve desistir de executar a tarefa.
- Evitar tentativas ilimitadas que possam consumir recursos desnecessariamente.

### 3. Estratégia de Espera (WaitStrategy)

É o componente responsável por controlar o intervalo de tempo entre as tentativas. Suas principais funções são:

- Calcular o tempo de espera entre as tentativas que falharem.
- Aplicar um aumento gradual no intervalo de espera, reduzindo a sobrecarga sobre o servidor.
- Adicionar uma variação aleatória de milissegundos (*jitter*) para evitar que várias requisições sejam realizadas simultaneamente.

## Resumo

O framework combina três componentes principais: o **Retryer**, que coordena a execução; a **StopStrategy**, que define quando interromper as tentativas; e a **WaitStrategy**, que determina quanto tempo esperar antes de tentar novamente. Essa divisão torna o sistema mais organizado, flexível e fácil de manter.