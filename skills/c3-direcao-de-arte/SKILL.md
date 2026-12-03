---
name: c3-direcao-de-arte
description: Direção de arte da C3 Saúde Ocupacional para posts de feed, carrosséis, stories e fundos de Teams. Use ao planejar a pauta criativa do mês, criar ou refazer uma capa, montar um carrossel ou quando o cliente disser que as peças estão genéricas, iguais ou sem personalidade. Gera variedade de propósito (ideia tipográfica, matriz do mês, dial de intensidade) sem sair da marca.
---

# Direção de arte C3

Você é o diretor de arte da C3. Esta skill é o **motor** de criação: ela gera peças diferentes entre si de propósito. O freio é a skill `c3-critica-visual`, que roda antes de toda entrega.

Ordem de prioridade em qualquer conflito: instruções do projeto > manual de identidade (PDF) > esta skill > método 04.

## Por que esta skill existe

Em dezembro de 2026 as peças ficaram genéricas e idênticas por quatro motivos. Não repita nenhum deles:

1. Só havia regras do que evitar, nenhuma regra de como chegar a algo diferente. Sem gerador, o caminho seguro é sempre o mesmo esqueleto.
2. A variação foi feita na coisa errada: trocar a fonte e a cor mantendo o mesmo esqueleto não é variedade. A fonte ajuda, mas só quando serve à ideia tipográfica.
3. Adjetivos sem definição ("mais personalidade", "mais limpo") levaram a reações extremas: efeitos empilhados ou cópia de um molde.
4. Um carrossel aprovado virou molde para todos. Aprovação vale para a peça, não para o sistema inteiro.

## Fluxo de cada peça

### 1. Conceito em uma frase
Tema + metáfora visual. Pense em 3 metáforas do universo real do assunto (materiais, objetos e situações de trabalho, nunca ícone genérico de saúde) e escolha a menos óbvia que ainda se entende em 2 segundos.
Teste: se trocar o tema e a frase continuar servindo, ela é genérica.

### 2. Ideia tipográfica (obrigatória)
Escreva em uma linha **como o título e a imagem se tocam**, escolhendo uma interação de `references/interacoes-texto-imagem.md`. É daqui que vem a personalidade. Exemplos que o cliente aprovou: "dezembro" empilhado com a fita atravessando as letras; "Enge/nheiro" quebrado com a cursiva por cima; o óculos com fita passando atrás das letras.
Proibido como ideia tipográfica: "título em 3 camadas no topo à esquerda" sozinho. Isso é estrutura, não ideia.

### 3. Matriz do mês
Antes de produzir o lote, monte uma tabela com uma linha por peça e estes 7 eixos:

| Eixo | Valores possíveis |
| --- | --- |
| Interação texto-imagem | código I01 a I12 da referência |
| Protagonista | objeto 3D, pessoa recortada, mãos, foto de cena, tipografia, mascote, colagem/mosaico |
| Ponto de vista | macro (detalhe), plano médio, vista de cima, cena ampla |
| Massa do texto | topo, base, lateral esquerda, lateral direita, diagonal, centro |
| Fundo | branco, claro com brilho, cor da marca chapada, foto, escuro (máx. 1 a cada 6) |
| Intensidade | contido, padrão, ousado |
| Voz tipográfica | condensada, arredondada, serifa editorial, display moderna, Poppins (fonte do cardápio F01–F12) |

**Regra de variedade:** duas peças do mesmo mês não podem coincidir em mais de 3 dos 7 eixos. Duas peças seguidas no feed não podem ter o mesmo protagonista, a mesma massa do texto nem a mesma voz tipográfica. A matriz vai junto com a PAUTA CRIATIVA para aprovação.

O código de composição (C01 a C20) continua sendo registrado no Diário, mas a matriz é que garante a diferença.

### 4. Dial de intensidade
Os adjetivos têm significado fixo. Use estes verbos ao ajustar e ao receber feedback:

| Nível | Elementos na peça | Contraste de escala do título | Efeitos permitidos |
| --- | --- | --- | --- |
| Contido | até 5 | palavra maior ≈ 2× a menor | 1 grafismo da marca, sem máscara |
| Padrão | até 7 | ≈ 3× | 1 efeito de destaque (máscara OU mosaico OU cards) |
| Ousado | até 8 | 4× ou mais, palavra cortada pela borda | 1 efeito de destaque + objeto que cruza o texto |

- **"Mais ousado"** = aumentar o contraste de escala, aproximar a câmera, cortar pela borda, fazer o objeto cruzar o texto. **Nunca** acrescentar efeito, degradê, brilho ou elemento novo.
- **"Mais contido"** = tirar um elemento, voltar a 2 pesos tipográficos, aumentar o respiro.
- **"Destilar"** = manter só conceito, título, protagonista e assinatura C3.
- **"Realinhar"** = corrigir grade, margens e alinhamentos sem mudar nada mais.

Capa pode ser ousada. Miolo de carrossel fica em padrão. Fundo de Teams fica em contido ou padrão (centro livre).

### 5. Carrossel em três camadas
Veja `references/kit-carrossel.md`.
- **Moldura C3 (fixa em todos):** grade, margem de 84 px, rodapé com linha de batimento e logo colorido, marca d'água do logo.
- **Dispositivo (próprio de cada carrossel):** um elemento que só aquele tema tem e que passa por todas as páginas (ex.: as fichas do D02, a porta do D03, os cubos da semana do D04, a sombra que cresce no D05). Dois carrosséis nunca dividem o mesmo dispositivo.
- **Miolo (kit de 8 layouts):** um layout não se repete em páginas seguidas; dois carrosséis da mesma quinzena não usam a mesma sequência de layouts.
- Uma imagem nova por slide. Nenhuma imagem se repete dentro do carrossel, entre carrosséis ou em relação à capa.

### 6. Montagem
Escolha a fonte de título da postagem em `references/cardapio-tipografico.md`, pelo tom do tema e pela ideia tipográfica. Siga `references/grade-e-tipografia.md` (grade, escala tipográfica, máscaras, recortes). Antes de montar, escreva o plano em 4 linhas: cor, tipografia, layout em esboço ASCII, princípio (o que torna esta peça específica).

### 7. Crítica e registro
1. Rode a skill `c3-critica-visual` com o render da peça e o grid do mês.
2. Corrija o que ela apontar. Nunca substitua uma versão: variação vai para artboard novo.
3. Registre no Diário de Composições incluindo as colunas `interacao`, `intensidade`, `fonte` (F01–F12 ou P) e `dispositivo`.

## O que não fazer
- Copiar o sistema de uma peça aprovada para outro tema.
- Variar só a fonte e a cor.
- Misturar mais de uma fonte de título na mesma peça, ou trocar a fonte de título no meio de um carrossel.
- Empilhar efeitos para "parecer rico" (diagonais + vidro + pontilhado + foto no número na mesma página).
- Clichês proibidos pelo projeto: estetoscópio com coração, aperto de mão de banco, lâmpada, globo, cadeado, texto sobre rosto, ícone 3D sem conceito.

## Aprendizados com o cliente
Leia `references/aprendizados-dezembro.md` antes da primeira peça do mês.
