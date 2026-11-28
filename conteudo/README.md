# Conteúdo do Chutei (`chutei.json`)

Este arquivo diz ao app quais realities existem, quem está no elenco, quais rodadas estão abertas (e até quando dá para palpitar) e quem saiu em cada rodada. Ele vai junto com o site e fica em `https://chutei.site/conteudo/chutei.json`.

O app baixa o arquivo quando abre, quando volta para a tela e a cada 15 minutos aberto. Quando uma rodada ganha resultado, o app dá os pontos e mostra "Saiu o resultado" no início. Sem internet, ele usa a última cópia baixada ou a que veio no app.

## Regras que valem sempre

1. **Mude o `atualizadoEm` toda vez que editar** (data e hora de agora, com o fuso `-03:00`). O app fica com a versão de data mais nova. Se a data não mudar, a mudança pode não chegar a quem tem uma cópia mais nova embutida no app.
2. **Nunca mude o `id` de um reality, de uma pessoa ou o `numero` de uma rodada que já existe.** Os palpites das pessoas estão presos a eles. Apagar uma rodada esconde os palpites dela.
3. Datas e horas sempre assim: `2026-12-03T22:45:00-03:00` (ano-mês-dia, `T`, hora, fuso de Brasília). Data de estreia sem hora: `2027-01-11`.
4. `id` só com letras minúsculas sem acento, números e hífen: `ana-paula`, `bbb-27`.
5. Antes de publicar, cole o arquivo num validador de JSON (por exemplo, jsonlint.com). Vírgula sobrando ou faltando quebra o arquivo inteiro, e aí o app ignora a versão nova.
6. Se algo estiver errado só num reality, numa pessoa ou numa rodada, o app ignora só aquele pedaço e segue com o resto.

## Formato

```json
{
  "formato": 1,
  "atualizadoEm": "2026-11-28T12:00:00-03:00",
  "realities": [ { ...um reality por temporada... } ]
}
```

### Reality (uma temporada)

| Campo | Obrigatório | O que é |
|---|---|---|
| `id` | sim | Identificador fixo, com a temporada: `a-fazenda-18`, `bbb-27` |
| `nome` | sim | Como aparece no app: `A Fazenda 18` |
| `descricao` | não | Uma frase sobre o programa |
| `canal` | não | Onde passa: `Record`, `YouTube` |
| `cor` | não | Cor do reality no app, `#RRGGBB` |
| `temporada` | não | Número da temporada, ou `null` |
| `noAr` | sim | `true` se a temporada está passando agora |
| `estreia` | não | `AAAA-MM-DD`, só quando a estreia estiver confirmada |
| `situacao` | não | Texto curto quando está fora do ar: `Temporada 2026 encerrada` |
| `nomeDaRodada` | sim | Como o programa chama a eliminação: `Paredão`, `Roça`, `Episódio` |
| `ilustrativo` | sim | `true` se o elenco é de exemplo (nomes inventados). O app mostra "Elenco de exemplo". Com o elenco oficial, `false` |
| `banner` | não | Endereço `https://` de uma imagem de capa (quem escolhe a imagem é você) |
| `elenco` | sim | Lista de pessoas (pode ser `[]`) |
| `rodadas` | sim | Lista de rodadas (pode ser `[]`) |

### Pessoa do elenco

| Campo | Obrigatório | O que é |
|---|---|---|
| `id` | sim | Apelido curto e fixo dentro do reality: `ana-paula` |
| `nome` | sim | Nome como aparece no app |
| `foto` | não | Endereço `https://` da foto. Sem foto, o app mostra as iniciais |
| `bio` | não | Uma linha sobre a pessoa |
| `saida` | não | Só para quem saiu **sem** ser por rodada: `{ "rodada": 4, "motivo": "desistencia" }` ou `"expulsao"` |

Quem saiu por rodada não precisa de `saida`: o app descobre pelo `saiu` da rodada.

### Rodada

| Campo | Obrigatório | O que é |
|---|---|---|
| `numero` | sim | 1, 2, 3... Fixo. Vira "Roça 6", "Paredão 3" no app |
| `indicados` | sim | `id`s de quem está na berlinda (pelo menos 2, todos do `elenco`) |
| `fechaEm` | sim | Quando o palpite fecha (normalmente a hora em que o programa começa) |
| `saiu` | não | `id` de quem saiu. `null` ou sem o campo = ainda sem resultado |

## Tarefas da semana

### Cadastrar o elenco de uma temporada nova

1. Copie um bloco de reality inteiro e cole no fim da lista `realities` (ponha vírgula entre um bloco e outro).
2. Troque `id` (com a temporada: `bbb-27`), `nome`, `canal`, `cor` e `nomeDaRodada`.
3. Antes da estreia: `"noAr": false`, `"estreia": "2027-01-11"`, `"elenco": []`, `"rodadas": []`.
4. Saiu o elenco oficial: preencha `elenco`, uma linha por pessoa: `{ "id": "ana-paula", "nome": "Ana Paula" }`. Use `"ilustrativo": false`.
5. No dia da estreia: `"noAr": true` e apague `estreia`.

### Abrir uma rodada

Quando sair a formação (paredão, roça), acrescente no fim de `rodadas`:

```json
{ "numero": 7, "indicados": ["celina", "dante", "gloria"], "fechaEm": "2026-12-10T22:45:00-03:00", "saiu": null }
```

O app mostra a rodada aberta com contagem regressiva até `fechaEm`. Depois desse horário não aceita mais palpite e mostra "Aguardando resultado".

### Lançar o resultado

Na rodada, troque `"saiu": null` pelo `id` de quem saiu:

```json
{ "numero": 7, "indicados": ["celina", "dante", "gloria"], "fechaEm": "2026-12-10T22:45:00-03:00", "saiu": "dante" }
```

Pronto: o app dá os pontos e a pessoa aparece como "Saiu" no elenco. Errou o nome? Corrija o `saiu` e publique de novo: o app recalcula os pontos. Apagou o `saiu`? O palpite volta a "aguardando".

### Desistência ou expulsão

No elenco: `{ "id": "joaquim", "nome": "Joaquim", "saida": { "rodada": 5, "motivo": "desistencia" } }`. Se a pessoa estava numa rodada aberta, tire-a dos `indicados` (quem já palpitou nela fica com o palpite pendurado até a rodada ter resultado; se a rodada for cancelada, apague a rodada inteira).

### Fim da temporada

`"noAr": false` e `"situacao": "Temporada encerrada"`. Mantenha as rodadas: elas guardam o histórico de quem palpitou.

## Publicar

O arquivo de verdade fica em `apps/chutei/public/conteudo/chutei.json` no repositório. Depois de editar:

1. Em `apps/chutei`, rode `npm.cmd run deploy:site`. Ele gera o site e publica em chutei.site (o GitHub Pages leva 1 a 2 minutos; o app pode levar até uns 15 minutos para buscar).
2. Faça o commit da mudança, para o próximo build do app já levar a versão nova embutida.

Para conferir: abra `https://chutei.site/conteudo/chutei.json` no navegador e veja se aparece o seu `atualizadoEm`. No app, Perfil > Sobre > "Rodadas e resultados" mostra a data da versão em uso e busca na hora.

Atalho para um resultado urgente: editar o `chutei.json` direto no repositório do site (`GabrielPassos43/chutei-site`) pelo GitHub. Faça a mesma mudança aqui também, ou ela some na próxima publicação.
