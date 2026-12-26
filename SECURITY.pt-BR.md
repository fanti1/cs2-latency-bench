# Segurança

[English](SECURITY.md)

## Relatar um problema

Abra uma issue sem os detalhes técnicos e peça um canal privado. Só a versão mais recente recebe correções.

## O que o app faz e o que não faz

- **Nunca lê nem escreve a memória do jogo** e não injeta nada nele. Usa os arquivos de configuração do próprio jogo, um mapa oficial offline, as APIs oficiais de configuração dos drivers e o PresentMon da Intel, que escuta os eventos de quadros do próprio Windows (ETW).
- **Roda como administrador** porque o PresentMon exige. Para nenhum outro programa se aproveitar disso:
  - O PresentMon roda de uma pasta nova que só administradores alteram, e é essa cópia que é verificada. Atualizações precisam ter a assinatura da Intel.
  - DLLs pedidas pelo nome só vêm da pasta do Windows, nunca da pasta do `.exe`.
  - Os programas do Windows abrem pelo caminho completo e sem as variáveis de ambiente do usuário.
  - Steam, navegador e pastas abrem como o usuário comum, sem direitos de administrador.
- **Tudo o que um benchmark muda é salvo em disco antes** e restaurado no fim, ao parar, em caso de erro e se o app for encerrado à força. Depois de uma queda de energia, a restauração acontece quando o app é aberto de novo.
- **Sem telemetria.** O app acessa o GitHub (atualizações do PresentMon) e, só quando você roda o teste de rede, os servidores medidos.

## Limites conhecidos

- O `.exe` não tem certificado de assinatura, então o SmartScreen do Windows pode avisar. Confira o download com o `SHA256SUMS.txt`.
- O app inteiro roda como administrador, inclusive a janela. Ela só carrega arquivos que vêm dentro do app, nunca sites.
