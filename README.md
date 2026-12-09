# Humanizador PT-BR

**Escrita e revisão natural em português brasileiro para agentes de inteligência artificial.**

[English](#english) · [Skill](./skills/humanizer-ptbr/SKILL.md) · [MIT](./LICENSE) · v1.0.0

O Humanizador PT-BR adapta o [Humanizer](https://github.com/blader/humanizer), de Siqi Chen, às particularidades do português brasileiro. A skill ajuda a reduzir vícios de escrita, preservar a voz do autor e melhorar a clareza sem inventar informações ou alterar o sentido do texto.

## ☕ Apoie este projeto

<table>
  <tr>
    <td align="center" valign="middle"><img src=".github/assets/qr-code-pix-flavio-lomeu.png" alt="QR Code Pix — Flavio Lomeu" width="220" /></td>
    <td valign="middle">
      Este software é gratuito. Se ele facilitou seu trabalho, você pode contribuir voluntariamente via Pix.<br />
      <strong>Abra seu aplicativo de banco para leitura do QR Code. Qualquer valor é bem-vindo!</strong><br />
      Ou acesse o link do Banco do Brasil: <a href="https://pagamentospix.apps.bb.com.br/m/#/cm49eyJvcHIiOiJQSVhRUkMiLCJpZCI6IjgyZTNlYTVjLWM5ZTYtNDJmYS1iZDM5LTlkMmE4ODUwOTllMyJ9">clique aqui para contribuir</a>.
    </td>
  </tr>
</table>

## Recursos

- 26 padrões de revisão adaptados ao português brasileiro, com atenção ao contexto.
- Oito modos de escrita: natural, editorial, político, jornalístico, redes sociais, institucional, técnico e autoral.
- Preservação de fatos, números, nomes, citações, incertezas, ironia e estilo pessoal.
- Revisão silenciosa quando pertinente, com diagnóstico sob solicitação.
- [Exemplos de revisão e casos de regressão](./skills/humanizer-ptbr/references/exemplos.md) para avaliação manual.
- Sem executáveis, hooks, MCP ou serviços externos próprios. O processamento depende do agente utilizado.

## Exemplos de humanização

Exemplos ilustrativos de como a skill pode revisar diferentes tipos de texto, preservando o sentido e as informações originais.

### 1. Comunicação institucional — gerundismo

**Antes:** Informamos que estaremos realizando a manutenção do sistema das 14h às 16h.

**Depois:** O sistema passará por manutenção das 14h às 16h.

### 2. Redes sociais — entusiasmo artificial

**Antes:** É com imensa alegria que anunciamos uma novidade incrível: a nova versão do nosso aplicativo já está disponível para download!

**Depois:** A nova versão do nosso aplicativo já está disponível para download!

### 3. Texto jornalístico — adjetivação e relevância inflada

**Antes:** Em um marco extremamente significativo para a mobilidade urbana, a prefeitura inaugurou três estações de bicicletas compartilhadas nesta segunda-feira.

**Depois:** A prefeitura inaugurou três estações de bicicletas compartilhadas nesta segunda-feira.

### 4. Documentação técnica — jargão desnecessário

**Antes:** Para potencializar a eficiência do fluxo de trabalho, é fundamental realizar a reinicialização do aplicativo após a instalação do plugin.

**Depois:** Após instalar o plugin, reinicie o aplicativo.

### 5. Texto editorial — contraste vazio e redundância

**Antes:** A falta de manutenção não é apenas um problema de infraestrutura — é um obstáculo à circulação dos moradores. Quando a chuva alaga a passagem, quem depende dela precisa fazer um desvio de 20 minutos. Esse é um desafio que não pode ser ignorado.

**Depois:** A falta de manutenção dificulta a circulação dos moradores. Quando chove e a passagem alaga, quem depende dela precisa fazer um desvio de 20 minutos.

### 6. Voz autoral — preservação da ironia

**Antes:** O aplicativo travou três vezes hoje. Uma maravilha, né? Além disso, é importante destacar que perdi o arquivo em todas as ocasiões.

**Depois:** O aplicativo travou três vezes hoje. Uma maravilha, né? Perdi o arquivo nas três.

## Instalação

Baixe o repositório (Code → Download ZIP) ou clone:

```bash
git clone https://github.com/Wolfricbr/Humanizador-PT-BR.git
```

### OpenCode e Codex

Copie a pasta inteira `skills/humanizer-ptbr` para `~/.agents/skills/humanizer-ptbr` (no Windows, `%USERPROFILE%\.agents\skills\humanizer-ptbr`). No OpenCode, também pode usar `.opencode/skills/humanizer-ptbr` na raiz do projeto. Reinicie o agente se necessário. A descoberta da skill depende da versão e configuração do ambiente.

### ChatGPT

Use o pacote como skill ou plugin se a conta oferecer um mecanismo de instalação compatível. O manifesto `.codex-plugin/plugin.json` está incluído. Como alternativa, adicione o [SKILL.md](./skills/humanizer-ptbr/SKILL.md) às fontes de um projeto e peça que seja consultado, ou copie o conteúdo de [INSTRUCOES-GLOBAIS.txt](./INSTRUCOES-GLOBAIS.txt) às instruções personalizadas, preservando as preferências existentes. Essa última alternativa aplica regras resumidas, não instala a skill completa.

## Como usar

Peça ao agente, por exemplo:

- “Revise este texto com Humanizador, modo jornalístico, mantendo os fatos.”
- “Humanize a legenda em português brasileiro, preservando minha voz.”
- “Revise a documentação sem alterar comandos, números ou links.”

O identificador técnico da skill é `humanizer-ptbr`. O comportamento e a seleção automática variam conforme o modelo e o ambiente. A skill não foi criada para burlar detectores de IA. Os exemplos são critérios de avaliação, não resultados de testes automatizados.

## Créditos e licença

Adaptação do [Humanizer original](https://github.com/blader/humanizer) (versão 4.0.0 consultada), de Siqi Chen, sob licença MIT. O aviso de copyright e os termos da licença original foram preservados. Veja [LICENSE](./LICENSE).

---

<a id="english"></a>
## English

**Humanizador PT-BR** is a Brazilian Portuguese writing and editing skill for AI agents, adapted from Siqi Chen's [Humanizer](https://github.com/blader/humanizer). It helps improve clarity, preserve the author's voice and reduce formulaic writing without changing the meaning or inventing facts.

### ☕ Apoie este projeto / Support this project

<table>
  <tr>
    <td align="center" valign="middle"><img src=".github/assets/qr-code-pix-flavio-lomeu.png" alt="QR Code Pix — Flavio Lomeu" width="220" /></td>
    <td valign="middle">
      Este software é gratuito. Se ele facilitou seu trabalho, você pode contribuir voluntariamente via Pix.<br />
      <strong>Abra seu aplicativo de banco para leitura do QR Code. Qualquer valor é bem-vindo!</strong><br />
      Ou acesse o link do Banco do Brasil: <a href="https://pagamentospix.apps.bb.com.br/m/#/cm49eyJvcHIiOiJQSVhRUkMiLCJpZCI6IjgyZTNlYTVjLWM5ZTYtNDJmYS1iZDM5LTlkMmE4ODUwOTllMyJ9">clique aqui para contribuir</a>.
    </td>
  </tr>
</table>

### Features

- 26 contextual editing patterns adapted to Brazilian Portuguese.
- Eight writing modes: casual, editorial, political, journalistic, social media, institutional, technical and authorial.
- Preserves factual claims, names, numbers, quotations, uncertainty and intentional rhetorical choices.
- Includes examples and manual regression cases.
- No bundled executables, hooks, MCP or external services of its own. Processing depends on the host agent.

### Editing examples (in Brazilian Portuguese)

These illustrative before-and-after examples show how the skill can revise different kinds of writing while preserving meaning and factual claims. The samples remain in Brazilian Portuguese because that is the skill's target language.

#### 1. Institutional communication — unnecessary wordiness

**Before:** Informamos que estaremos realizando a manutenção do sistema das 14h às 16h.

**After:** O sistema passará por manutenção das 14h às 16h.

#### 2. Social media — exaggerated enthusiasm

**Before:** É com imensa alegria que anunciamos uma novidade incrível: a nova versão do nosso aplicativo já está disponível para download!

**After:** A nova versão do nosso aplicativo já está disponível para download!

#### 3. News writing — inflated significance

**Before:** Em um marco extremamente significativo para a mobilidade urbana, a prefeitura inaugurou três estações de bicicletas compartilhadas nesta segunda-feira.

**After:** A prefeitura inaugurou três estações de bicicletas compartilhadas nesta segunda-feira.

#### 4. Technical documentation — unnecessary jargon

**Before:** Para potencializar a eficiência do fluxo de trabalho, é fundamental realizar a reinicialização do aplicativo após a instalação do plugin.

**After:** Após instalar o plugin, reinicie o aplicativo.

#### 5. Editorial writing — formulaic contrast and repetition

**Before:** A falta de manutenção não é apenas um problema de infraestrutura — é um obstáculo à circulação dos moradores. Quando a chuva alaga a passagem, quem depende dela precisa fazer um desvio de 20 minutos. Esse é um desafio que não pode ser ignorado.

**After:** A falta de manutenção dificulta a circulação dos moradores. Quando chove e a passagem alaga, quem depende dela precisa fazer um desvio de 20 minutos.

#### 6. Authorial voice — preserving irony

**Before:** O aplicativo travou três vezes hoje. Uma maravilha, né? Além disso, é importante destacar que perdi o arquivo em todas as ocasiões.

**After:** O aplicativo travou três vezes hoje. Uma maravilha, né? Perdi o arquivo nas três.

### Installation and usage

Clone this repository or download its ZIP. For OpenCode and Codex, copy the full `skills/humanizer-ptbr` directory to `~/.agents/skills/humanizer-ptbr` (Windows: `%USERPROFILE%\.agents\skills\humanizer-ptbr`). OpenCode also supports the project-local `.opencode/skills/humanizer-ptbr` directory. Restart the agent if necessary.

For ChatGPT, use the available skill/plugin installation mechanism if supported by your account. Alternatively, add the skill file to a project or use the condensed custom instructions in [INSTRUCOES-GLOBAIS.txt](./INSTRUCOES-GLOBAIS.txt). The latter is not a full skill installation.

Example prompt: “Use humanizer-ptbr to revise this Brazilian Portuguese text while preserving the author's voice and every factual claim.”

Behavior and automatic activation depend on the model and host. The skill is not intended to evade AI detectors. Included examples are manual evaluation cases, not automated test results.

### Credits and license

Adapted from [Humanizer](https://github.com/blader/humanizer) by Siqi Chen (version 4.0.0 consulted), licensed under MIT. The original copyright and license notice are preserved in [LICENSE](./LICENSE).
