![The 3rd Birthday em português do Brasil](imagens/topo.png)

*The 3rd Birthday* de PSP, com textos e legendas em português do Brasil. O patch não muda as vozes: ficam as da sua cópia.

**Tradução por [@GuhClemente](https://youtube.com/@GuhClemente)**

**Discord:** [Guh and Friends](https://discord.gg/rUDHaXDTPD), para falar das traduções, e [Karamelo Emu](https://discord.gg/tXKCvvybWq), para o emulador.

## Baixar

| O que é | Download | Tamanho |
|---|---|---|
| **Patches para a versão americana e para a UNDUB** | [The_3rd_Birthday_PTBR.zip](https://github.com/GuhClemente/The-3rd-Birthday-PSP-PTBR/releases/latest/download/The_3rd_Birthday_PTBR.zip) | 0,4 MB |

[Ver todas as versões](https://github.com/GuhClemente/The-3rd-Birthday-PSP-PTBR/releases)

> **O jogo não vem junto.** Você precisa da sua própria cópia: versão americana (USA) ou UNDUB 1.02. Guarde o seu original.

## Qual versão do jogo usar

O jogo é de **PSP**, versão **americana (USA)**, `ULUS-10567`, em `.iso`. A europeia e a japonesa não servem. São duas cópias possíveis, e cada uma tem o seu patch:

| Sua ISO | Patch | Tamanho exato |
|---|---|---|
| **Americana (USA)**, vozes em inglês | `The 3rd Birthday PT-BR (USA).xdelta` | 1.467.547.648 bytes |
| **UNDUB 1.02**, vozes em japonês | `The 3rd Birthday PT-BR (UNDUB).xdelta` | 1.395.380.224 bytes |

A UNDUB é a americana com as vozes trocadas, então o número de série é o mesmo nas duas. Para saber qual é a sua, confira o código:

| Sua ISO, antes do patch | MD5 | SHA-1 |
|---|---|---|
| Americana (USA) | `378f1a1802d5908fc19d3db52594c279` | `f120afe28763f539f7f3c7c469ec64c357c09529` |
| UNDUB 1.02 | `ff84a4c5dded73cc760013e274201d91` | `058f6cecd63a2fba43c03aba9f49c255c9b7af00` |

**Como conferir no Windows:** abra o PowerShell pelo menu Iniciar, troque o caminho pelo da sua ISO e aperte Enter.

```powershell
Get-FileHash -Algorithm MD5 -LiteralPath "C:\Jogos\jogo.iso"
```

Compare com o MD5 da tabela. Letras maiúsculas ou minúsculas não fazem diferença. Para ver o SHA-1, troque `MD5` por `SHA1`. Basta conferir um dos dois.

**Não bateu?** É outra versão do jogo ou uma cópia já modificada, e o patch pode dar erro. Se o seu jogo estiver em `.chd`, `.cso` ou `.zip`, transforme de volta em `.iso` antes de conferir.

| ![](imagens/tela1.png) | ![](imagens/tela2.png) | ![](imagens/tela3.png) |
|---|---|---|

## O que foi feito

- Diálogos e legendas
- Menus e tutoriais
- Mensagens das missões

Há relato de que o desafio de escapar dos Reapers sem se ferir (episódio 1, capítulo 3) não completa. Comparamos o jogo original com o traduzido, nas duas versões: a tradução só muda textos, fonte e índice de arquivos, e não achamos nada nela que explique isso. Falta reproduzir jogando. Se acontecer com você, [conte aqui](https://github.com/GuhClemente/The-3rd-Birthday-PSP-PTBR/issues) qual versão usa e se joga no PSP ou em emulador.

## Como instalar

1. Extraia o zip e faça uma cópia da sua ISO.
2. Abra o [Delta Patcher](https://github.com/marco-calautti/DeltaPatcher/releases).
3. Em **Original file**, escolha a cópia. Em **XDelta patch**, escolha o patch certo.
4. Clique em **Apply patch**.

Para conferir se deu certo, a ISO em português fica com estes códigos:

| Patch aplicado | MD5 | SHA-1 |
|---|---|---|
| `The 3rd Birthday PT-BR (USA).xdelta` | `bde3ccf223500a98a80f8bdf64edecd0` | `dec2b23e17946b0455f6ce6db8dcd8290ec77486` |
| `The 3rd Birthday PT-BR (UNDUB).xdelta` | `f5d12e5c9cb900f08a75f105519e0f5a` | `b22a8f161256051a2fe1afda4351b0c12759d56b` |

O patch para a UNDUB é o mais recente.

## O que já foi testado

- **Os dois patches:** aplicados nas ISOs indicadas acima, sem erros.
- **Falta:** jogar as duas versões do começo ao fim.

Encontrou um erro? [Conte aqui](https://github.com/GuhClemente/The-3rd-Birthday-PSP-PTBR/issues), de preferência com uma foto da tela.

## Aprenda a traduzir

Este projeto ainda não tem tutorial. Para começar, veja o [curso grátis do Alisia Dragoon](https://github.com/GuhClemente/Alisia-Dragoon-MegaDrive-PTBR), com cinco aulas e os scripts.

## Outros jogos

Todas as traduções estão na [central de jogos em português](https://github.com/GuhClemente/Traducoes-PTBR).

## Créditos e avisos

- Tradução: [@GuhClemente](https://youtube.com/@GuhClemente)
- Feito em parceria com **@FrameZero-x7t**.
- Obrigado a quem jogou e avisou das falhas: **@Sun_Ahhh** e **@mauricioSBR5897**.
- **Agradecimento especial** à Faith, do canal [**Chibi Quest**](https://www.youtube.com/@ChibiQuest). Ela tem um excelente canal sobre RPG, com histórias das franquias, curiosidades, entrevistas e lives, e ajuda a divulgar projetos como o nosso. Vale muito a pena conhecer e se inscrever!
- **Esquecemos de alguém?** Se você ajudou e seu nome não está aqui, fale com a gente no [Discord](https://discord.gg/rUDHaXDTPD) ou [por aqui](https://github.com/GuhClemente/The-3rd-Birthday-PSP-PTBR/issues), que colocamos o seu crédito.
- Projeto de fã, grátis e sem fins comerciais. *The 3rd Birthday*, suas imagens, músicas e marcas pertencem aos seus respectivos donos, que não têm ligação com este trabalho.

Do mesmo autor: [Karamelo Emulador](https://karamelo-emu.com), grátis.
