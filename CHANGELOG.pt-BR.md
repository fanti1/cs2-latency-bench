# Novidades

[English](CHANGELOG.md)

As versões seguem o [Versionamento Semântico](https://semver.org/lang/pt-BR/).

## 1.12.1 - 26/12/2026

### Corrigido
- Placa de rede: um botão corrige todos os ajustes e a placa reinicia uma vez só, em vez de uma vez por ajuste.
- O cartão da placa de rede podia sumir logo depois da mudança, enquanto a conexão ainda voltava.

## 1.12.0 - 25/12/2026

Primeira versão publicada no GitHub.

### Novo
- Se o app for encerrado à força durante um benchmark, suas configurações voltam na hora, e não só quando você o abrir de novo.
- O pacote vem com `SHA256SUMS.txt`, e as dependências são checadas contra vulnerabilidades conhecidas.

### Mudou
- "Desfazer" volta sempre às suas próprias configurações, mesmo se o app foi fechado entre uma mudança e outra, e não mistura contas do Steam.

### Segurança
- DLLs colocadas ao lado do `.exe` são ignoradas.
- O PresentMon roda de uma pasta que só administradores alteram.
- Os programas do Windows não recebem mais as variáveis nem os módulos do PowerShell do usuário.
- Steam, navegador e pastas abrem sem direitos de administrador.

## 1.11.0 - 25/12/2026 (não publicada)

### Novo
- Intervalo de 95% em cada barra e o resultado "Incerto".
- Opção claramente mais lenta, ou igual, para de ser medida antes: cerca de 23% menos medições nas simulações.
- Contas do Windows sem administrador, PCs com mais de 64 threads, planos de energia do Modern Standby e arquivo de vídeo somente leitura.

### Mudou
- As opções são comparadas dentro de cada rodada, o que desconta a variação do PC. Nas simulações, 3 rodadas acham um ganho de 5% em 88% das vezes.
- Aquecimentos já feitos são pulados, e a aba Windows abre em milissegundos.
- Benchmarks pausados na 1.10.0 não podem ser retomados.

### Corrigido
- "Verificar de novo" não lia o PC de novo.
- O teste de resolução sumia se o monitor estivesse desligado ao abrir o app.
- Confirmar uma combinação só de Windows ou driver dava erro.
- Retomar depois de uma queda de energia podia perder uma medição.

## 1.10.0 - 09/12/2026

- Servidores da FACEIT no teste de rede; ajustes dos drivers NVIDIA e AMD; teste de prioridade do CS2.

## 1.9.0 - 07/12/2026

- Aba Rede: ping, jitter, perda, bufferbloat e rota até os servidores da Valve.

## 1.8.0 - 07/12/2026

- Aba Windows e testes do Windows.

## Antes

- 1.4 a 1.7: parar e retomar, cena mais longa, visual novo, resoluções lidas do monitor.
- 1.3.0: primeira versão com histórico de mudanças.
