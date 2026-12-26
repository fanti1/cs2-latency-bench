# Tutorial

[English](tutorial.md) · [Voltar ao README](../README.pt-BR.md)

Do download até a sua melhor configuração, em seis passos.

## 1. Prepare o PC

- Abra o Steam e faça login. Deixe o CS2 **fechado** e atualizado.
- Se for notebook, ligue na tomada.
- Feche navegador, gravadores e overlays. O app lista os que encontrar e pode fechá-los para você.
- Se você usa opções de inicialização no Steam, como `+fps_max` ou `-vulkan`, tire por enquanto. O Steam as soma a todas as medições. O app avisa quando encontra uma que atrapalha.

## 2. Abra o app

Extraia o `.zip` e abra o `CS2LatencyBench.exe`. Aceite o aviso de administrador, necessário para gravar os quadros do jogo.

Se aparecer "O Windows protegeu o computador", clique em *Mais informações* → *Executar assim mesmo*. O app não tem o certificado pago de assinatura.

O selo no canto de cima, à direita, deve dizer **PRONTO**. Se disser **PENDENTE**, clique nele para ver o que falta.

## 3. Escolha os testes

<img src="images/setup.png" alt="Tela Novo teste" width="820">

Cada cartão é um teste e mostra as opções que ele compara. Na primeira vez, escolha **NVIDIA Reflex** (ou Anti-Lag, na AMD) e **Anti-aliasing**: são rápidos e costumam pesar mais.

- **Precisão:** Rápida, Normal e Alta confirmam ganhos a partir de cerca de 5%, 3% e 2%.
- **Tempo:** é o máximo que pode levar. Costuma acabar antes.

Depois aperte **Começar**.

## 4. Deixe rodar

<img src="images/running.png" alt="Benchmark rodando" width="820">

O CS2 abre e fecha sozinho muitas vezes. **Não use o PC.** Se você mexer no mouse ou no teclado, aquela medição é descartada e repetida.

As primeiras aberturas não são medidas: o jogo compila shaders, o que pode levar alguns minutos depois de atualizar o driver ou o jogo.

**Precisa do PC?** Aperte **Parar** ou <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>P</kbd>, mesmo com o jogo aberto. Suas configurações voltam ao normal e o que já foi medido fica guardado. Depois, clique em **Retomar** para continuar.

Não dá para retomar se você mudar, nesse meio-tempo, as configurações de vídeo do CS2, o driver ou as opções de inicialização do Steam: a comparação deixaria de ser justa.

## 5. Entenda o resultado

<img src="images/best.png" alt="Melhor configuração" width="820">

O número grande é quanto a sua latência cai com a melhor opção. Cada linha é uma mudança que vale a pena:

| Selo | O que quer dizer |
| --- | --- |
| **Confirmado** | A diferença é real, não é sorte |
| **Provável** | Foi mais rápida, mas ainda pode ser sorte. Rode de novo com precisão Alta |
| **Igual** | Menos de 2% de diferença: escolha a que ficar mais bonita |
| **Incerto** | Perto demais para saber |
| **Atual** | O que você usa hoje |

<img src="images/tests.png" alt="Cada teste" width="820">

Nos gráficos, verde para a esquerda é mais rápido do que você usa hoje, e vermelho para a direita é mais lento. A linha branca fina mostra onde está a diferença real, com 95% de confiança. Um aviso vermelho como `1% LOW −16%` quer dizer que a opção deixa o jogo menos fluido.

## 6. Aplique

Aperte **Aplicar no CS2** com o jogo fechado. O app faz um backup antes, e **Desfazer** traz de volta as suas configurações.

## As outras abas

**Rede** leva cerca de um minuto e mede ping, jitter e perda até os servidores mais próximos da Valve e da FACEIT. Também mostra quanto o seu ping sobe quando alguém usa toda a internet (bufferbloat).

<img src="images/network.png" alt="Teste de rede" width="820">

**Windows** mostra só ajustes com efeito medido em jogos e explica por que os "tweaks" famosos ficaram de fora.

<img src="images/windows.png" alt="Aba Windows" width="820">

**Histórico** guarda todos os testes e mostra a sua latência ao longo do tempo.

<img src="images/history.png" alt="Histórico" width="820">

## Se algo der errado

| Problema | O que fazer |
| --- | --- |
| O CS2 não abre | Abra uma vez pelo Steam e veja se há atualização ou alguma janela pedindo confirmação |
| "Cache de shaders da NVIDIA cheio" | Aperte **Limpar agora**. Para não voltar, ponha *Tamanho do cache do sombreador* em *Ilimitado* no Painel de Controle NVIDIA |
| As medições vivem repetindo | Algo está mexendo no mouse ou roubando o foco: feche overlays e outros programas |
| O app ou o PC travou | Abra o app de novo: ele restaura suas configurações e oferece retomar |

## Onde ficam os arquivos

- Resultados: `Documentos\CS2 Latency Bench`
- Backups e preferências: `%LOCALAPPDATA%\CS2LatencyBench`

Para desinstalar, desfaça as mudanças que não quiser manter e apague o `.exe` e essas pastas.

<sub>As imagens usam dados de demonstração.</sub>
