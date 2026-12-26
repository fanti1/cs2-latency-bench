<div align="center">

<img src="docs/images/banner.pt-BR.png" alt="CS2 Latency Bench" width="100%">

<br><br>

[![Versão](https://img.shields.io/badge/vers%C3%A3o-v1.12.0-f4a51c?style=for-the-badge)](https://github.com/fanti1/cs2-latency-bench/releases/latest)

![Windows 10 | 11](https://img.shields.io/badge/Windows-10_|_11-0078D4?style=flat-square)
![NVIDIA](https://img.shields.io/badge/NVIDIA-compat%C3%ADvel-76B900?style=flat-square&logo=nvidia&logoColor=white)
![AMD](https://img.shields.io/badge/AMD-compat%C3%ADvel-ED1C24?style=flat-square&logo=amd&logoColor=white)
![Intel](https://img.shields.io/badge/Intel-compat%C3%ADvel-0071C5?style=flat-square&logo=intel&logoColor=white)
![Sem telemetria](https://img.shields.io/badge/telemetria-nenhuma-61d98c?style=flat-square)
![Grátis](https://img.shields.io/badge/pre%C3%A7o-gr%C3%A1tis-f4a51c?style=flat-square)

[English](README.md) · **Português**

[**Baixar**](https://github.com/fanti1/cs2-latency-bench/releases/latest) · [Tutorial](docs/tutorial.pt-BR.md) · [Como mede](#como-mede) · [Perguntas](#perguntas-frequentes) · [Novidades](CHANGELOG.pt-BR.md)

</div>

---

O CS2 Latency Bench abre o Counter-Strike 2, roda a mesma cena com cada configuração, mede cada quadro e diz quais configurações dão a menor latência **no seu PC**. Depois aplica tudo com um clique.

Guias dizem o que funcionou no PC de outra pessoa. Este app mede o seu.

## Destaques

<table>
<tr>
<td width="33%" valign="top"><h3>🎯 Uma resposta</h3>A melhor opção de cada teste, quanto ela ganha e um botão para aplicar.</td>
<td width="33%" valign="top"><h3>🔬 Estatística de verdade</h3>Ordem aleatória, várias rodadas e intervalo de 95%. Se a diferença pode ser sorte, ele avisa.</td>
<td width="33%" valign="top"><h3>⚡ Sem perder tempo</h3>Opção claramente mais lenta, ou igual, para de ser medida antes do fim.</td>
</tr>
<tr>
<td valign="top"><h3>↩️ Sempre restaura</h3>Suas configurações são salvas antes do teste e voltam depois, mesmo se o app for encerrado à força.</td>
<td valign="top"><h3>⏸️ Pare e retome</h3><kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>P</kbd> para a qualquer momento. Continue depois do mesmo ponto.</td>
<td valign="top"><h3>🛡️ Não mexe no jogo</h3>Nunca toca na memória do CS2 nem injeta nada. Roda offline, na Dust2 oficial.</td>
</tr>
</table>

## Telas

<table>
<tr>
<td width="50%"><img src="docs/images/setup.png" alt="Escolha do que testar"><br><sub><b>Novo teste</b>: marque o que comparar e aperte começar.</sub></td>
<td width="50%"><img src="docs/images/best.png" alt="Melhor configuração"><br><sub><b>Melhor config</b>: o que mudar e quanto você ganha.</sub></td>
</tr>
<tr>
<td><img src="docs/images/tests.png" alt="Resultado de cada teste"><br><sub><b>Cada teste</b>: todas as opções contra o que você usa hoje.</sub></td>
<td><img src="docs/images/running.png" alt="Benchmark rodando"><br><sub><b>Rodando</b>: progresso e tempo que falta.</sub></td>
</tr>
<tr>
<td><img src="docs/images/network.png" alt="Teste de rede"><br><sub><b>Rede</b>: ping, jitter e perda até os servidores da Valve e da FACEIT.</sub></td>
<td><img src="docs/images/windows.png" alt="Ajustes do Windows"><br><sub><b>Windows</b>: só ajustes com efeito medido.</sub></td>
</tr>
</table>

<sub>As telas usam dados de demonstração. Os seus números serão outros.</sub>

## Começo rápido

1. Baixe o `.zip` da [última versão](https://github.com/fanti1/cs2-latency-bench/releases/latest) e extraia.
2. Abra o Steam e faça login. Deixe o CS2 **fechado**.
3. Abra o `CS2LatencyBench.exe` e aceite o aviso de administrador.
4. Escolha os testes, aperte **Começar** e deixe o PC quieto até terminar.
5. Aperte **Aplicar no CS2**.

O Windows pode mostrar um aviso do SmartScreen porque o app não tem o certificado pago de assinatura: *Mais informações* → *Executar assim mesmo*. Antes, você pode conferir o arquivo com o `SHA256SUMS.txt`.

O [tutorial passo a passo](docs/tutorial.pt-BR.md) tem imagens e explica os resultados.

## O que ele testa

| Grupo | Testes |
| --- | --- |
| **Latência** | NVIDIA Reflex ou AMD Anti-Lag, V-Sync, limite de FPS, API gráfica (DirectX 11 ou Vulkan) |
| **Imagem** | Anti-aliasing, sombras, sombras dinâmicas, texturas, filtragem de texturas, shaders, partículas, oclusão de ambiente, paralaxe, HDR, FSR, contraste dos jogadores |
| **Tela** | Resoluções que o seu monitor aceita, tela cheia ou janela sem borda, perfis prontos |
| **Driver** | NVIDIA: Low Latency Mode, energia, qualidade de textura, limite de FPS. AMD: Anti-Lag, Chill, Boost, Enhanced Sync |
| **Windows** | Plano de energia, Modo de Jogo, serviços em segundo plano, prioridade do CS2 |

## Como mede

```mermaid
flowchart LR
  A[Salva suas configurações] --> B[Aquecimento sem medir]
  B --> C[Abre o CS2 com uma opção]
  C --> D[Cena de 39 s na Dust2]
  D --> E[PresentMon grava cada quadro]
  E --> F{Resposta clara?}
  F -- não --> C
  F -- sim --> G[Restaura e recomenda]
```

- **A mesma cena sempre.** Dez bots com roteiro, smokes, molotovs e granadas, e uma câmera que segue um caminho fixo.
- **Latência, não só FPS.** Na NVIDIA usa a *PC Latency*. Na AMD e na Intel, o tempo do início do quadro na CPU até a tela. Também mede FPS médio, 1% e 0.1% low e travadinhas.
- **Comparação justa.** Cada rodada mede todas as opções em ordem aleatória, e a comparação é feita dentro da rodada. Se o PC esquenta ao longo do teste, ninguém é favorecido.
- **Resposta honesta.** Teste t com correção de Holm e intervalos de 95%. "Igual" só aparece quando o intervalo inteiro cabe em ±2%.
- **Mexeu no mouse ou no teclado?** Aquela medição é repetida.

| Precisão | Rodadas | Confirma ganhos a partir de cerca de |
| --- | --- | --- |
| Rápida | 3 | 5% |
| Normal | 5 | 3% |
| Alta | 9 | 2% |

<sub>Em simulações com o ruído medido num PC real (1,5%), acertando cerca de 80% das vezes.</sub>

## Requisitos

- Windows 10 ou 11, 64 bits
- Steam e CS2, aberto pelo menos uma vez
- Qualquer placa NVIDIA, AMD ou Intel que rode o CS2
- Direitos de administrador, exigidos pelo PresentMon

Nada mais para instalar: o PresentMon vem dentro do app.

## Perguntas frequentes

<details>
<summary><b>Posso tomar ban do VAC?</b></summary>

O app não faz nada do que um cheat faz: não lê nem escreve a memória do jogo e não injeta nada. Ele muda os arquivos de configuração do próprio jogo e roda um mapa offline. Mesmo assim, quem decide sobre o VAC é a Valve, e nenhum programa de terceiros pode prometer algo em nome dela. Detalhes em [segurança](SECURITY.pt-BR.md).
</details>

<details>
<summary><b>Quanto tempo leva?</b></summary>

Cerca de 20 minutos para um teste na precisão normal. O app mostra o tempo máximo antes de começar e costuma acabar antes.
</details>

<details>
<summary><b>Posso usar o PC enquanto roda?</b></summary>

Não. O CS2 abre e fecha sozinho várias vezes. Se precisar do PC, aperte <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>P</kbd>: suas configurações voltam e você retoma depois.
</details>

<details>
<summary><b>E se faltar luz no meio?</b></summary>

Abra o app de novo. Ele restaura suas configurações e oferece continuar de onde parou.
</details>

<details>
<summary><b>Ele envia algum dado?</b></summary>

Não há telemetria. O app só acessa o GitHub, para atualizar o PresentMon, e os servidores do teste de rede quando você roda esse teste.
</details>

## Licença

Grátis para usar. O app não tem código aberto: você pode rodar nos seus computadores, mas não modificar nem redistribuir. Veja [LICENSE](LICENSE). Os componentes de terceiros mantêm as próprias licenças, em [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).

Copyright © 2026 fanti1.

<sub>Projeto independente, sem vínculo com Valve, NVIDIA, AMD, Intel ou FACEIT. Counter-Strike e Steam são marcas da Valve Corporation.</sub>
