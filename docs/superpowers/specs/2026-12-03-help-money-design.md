# Kantovitz Help — Documento do projeto (v3, aprovado)

> Nome do app: **Kantovitz Help** (a pasta continua "Help Money"). Criado em 03/12/2026. A v2 incorporou duas revisões externas e a revisão de um construtor independente. A v3 resolve a criação das contas demo com o cadastro fechado (4.8) e detalha reembolso, projeção e saldo livre.
> Itens marcados *(Decisão do Claude)* foram decididos por mim e podem ser contestados.

## 1. Por que existe

Hoje o controle financeiro é "no olhômetro": a pessoa abre o app do Itaú, sente que está gastando demais e não sabe em quê. O objetivo concreto é **juntar dinheiro para comprar um carro**.

O app tem três papéis:
1. **Uso real, no dia a dia**: registrar gastos rapidamente, enxergar para onde o dinheiro vai e acompanhar a meta do carro.
2. **Peça de portfólio**: um app mobile completo com IA que recrutadores possam abrir por um link.
3. **Aprendizado**: no próximo semestre o autor terá programação para celular. O projeto é construído com explicação passo a passo (seção 11). Ao terminar, o autor precisa saber explicar cada parte: autenticação, como a IA vira lançamento, compras e parcelas, proteção dos dados e duplicidade.

**Como saber se deu certo:** depois de um mês de uso, o autor consegue responder "onde eu mais gasto?" e "quando eu compro o carro nesse ritmo?" olhando para o app.

## 2. Inspirações (analisadas em 03/12/2026)

- **Pierre** (lp.pierre.finance): conversa com IA, transações por categoria e agentes com personalidade (um detecta cobrança duplicada, outro corrige categorias, outro dá bronca em gasto absurdo).
- **Meu Assessor** (meuassessor.com): gasto por mensagem, limite por categoria com alerta em 80%, resumo financeiro de manhã e gráfico de saldo com projeção.

A regra é usar as **ideias**, nunca o nome, a marca, os textos ou o visual deles.

## 3. Regras de dinheiro (o coração do app)

Esta seção define como o app soma o dinheiro. Todas as telas e respostas da IA seguem estas regras.

### 3.1 Tipos de lançamento (lista única)

| Tipo | Exemplo | Efeito |
|---|---|---|
| **Gasto** | "gastei 45 no ifood" | Soma nos gastos da categoria e reduz o saldo livre |
| **Receita** | "recebi 2500 de salário" | Aumenta o saldo livre |
| **Reembolso / estorno** | "o João me pagou 30 da pizza", "estornaram 80 da Amazon" | **Desconta** dos gastos da categoria original (não é receita) |
| **Depósito na meta** | "guardei 300 pro carro" | Transferência: sai do saldo livre e vai para a meta. **Não é gasto** |
| **Retirada da meta** | "tirei 500 do carro" | Transferência de volta: sai da meta e volta ao saldo livre |

O que **não** vira lançamento *(Decisão do Claude)*:
- "**Paguei a fatura**": os gastos do cartão já foram contados um a um. A IA responde explicando isso e não registra nada.
- **Transferência entre contas próprias** (ex.: da conta para a poupança fora do app): não muda o dinheiro total. A IA explica e não registra. Se for para guardar para o carro, ela sugere registrar como depósito na meta.
- **Pix dividindo a conta**: registra só a **sua parte** como gasto. Se você pagou tudo e o amigo te devolveu, a devolução é **reembolso**.

Regras do reembolso / estorno *(Decisão do Claude)*:
- Ele **reduz o gasto da categoria no mês em que entrou** e **conta no limite** desse mês. Ex.: delivery tinha R$ 300 gastos, entra um reembolso de R$ 30, e delivery passa a R$ 270, inclusive na barra do limite.
- **Estorno total de uma compra parcelada** (a compra foi cancelada): o caminho é **apagar a compra**, e todas as parcelas somem. O banco do cartão também cancela as futuras e devolve as pagas, então o efeito final é como se a compra não tivesse existido. A IA, ao receber "estornaram a compra do tênis", sugere isso e pede confirmação.
- **Estorno parcial de uma compra parcelada**: entra como **um reembolso único** no mês em que aconteceu, na categoria da compra. As parcelas não mudam.

### 3.2 Fórmulas do resumo do mês

- **Gastos do mês** = soma dos gastos do mês − reembolsos do mês
- **Saldo livre do mês** = receitas − gastos do mês − depósitos na meta + retiradas da meta
- **Total guardado** (por meta) = depósitos − retiradas, desde sempre

Exemplo: recebeu R$ 2.000, gastou R$ 1.000 e guardou R$ 300 → gastos R$ 1.000, saldo livre R$ 700, guardado R$ 300.

**O saldo livre não é o saldo do banco.** Como as compras no crédito contam no mês da compra, e não quando a fatura é paga, o número é diferente do que aparece no Itaú. A tela mostra, junto do saldo livre, a frase: *"Quanto sobrou do mês pelas suas compras. Não é o saldo do banco: compras no crédito contam no mês em que foram feitas."*

### 3.3 Forma de pagamento, cartão e parcelas

- Cada gasto tem forma de pagamento: **Pix, débito, dinheiro ou crédito**. O padrão é Pix/débito, que é como o autor mais paga. "No cartão" ou "no crédito" na frase muda para crédito.
- **O gasto conta no mês da compra** (ou da parcela), nunca no mês em que a fatura é paga. O objetivo é mostrar *onde* o dinheiro vai. O pagamento da fatura nunca vira gasto (3.1).
- *(Decisão do Claude)* A v1 **não modela faturas** (vencimento, fechamento, pagamento). Isso fica fora do escopo (seção 6).
- **Compra parcelada** = uma **compra** (valor total, nº de parcelas, data, descrição, categoria) ligada a **N parcelas**. Cada parcela é um gasto no seu mês, marcada "1/3", "2/3", "3/3". A 1ª parcela cai no mês da compra.
- **Arredondamento** *(Decisão do Claude)*: os valores são guardados em **centavos inteiros**. Quando não divide exato, o centavo que sobra vai para a **1ª parcela**. Ex.: R$ 100 em 3x = 33,34 + 33,33 + 33,33.
- **Editar uma compra parcelada** *(Decisão do Claude)*: muda valor, categoria, descrição ou nº de parcelas da compra e **recalcula todas as parcelas**. É um registro de consumo, não um pagamento real, então não há problema em mudar parcelas passadas. Editar só uma parcela isolada não é permitido: edita-se a compra.
- **Apagar uma compra** apaga todas as parcelas, com confirmação.
- **Comprometido nos próximos meses**: o resumo mostra a soma das parcelas de meses futuros.
- **Limite e parcelas**: ao lançar uma compra parcelada, o app verifica também os **meses futuros**. Se alguma parcela fizer a categoria passar de 80% ou de 100% do limite num mês seguinte, o alerta aparece na hora.

### 3.4 Datas e valores

- As datas dos lançamentos são guardadas como **data** (dia/mês/ano), sem hora.
- "Hoje" é sempre o dia em **São Paulo**. O servidor roda em UTC, então a função envia à IA a data de hoje em São Paulo. Sem isso, "ontem" à 1h da manhã sai errado.
- Valores são sempre **positivos**, em centavos inteiros. O tipo do lançamento dá o sentido. O banco recusa valor zero ou negativo.

### 3.5 Meta do carro (e outras metas)

- Cada meta tem nome, valor-alvo e prazo opcional. A primeira é o carro.
- A tela da meta mostra:
  - **Total guardado**, **quanto falta** e **% concluída**.
  - **Média mensal guardada (líquida)** = (depósitos − retiradas) dos últimos 3 meses completos ÷ 3. Com 1 ou 2 meses completos, divide pelo número de meses que houver. O mês atual, ainda incompleto, não entra.
  - **Estimativa de conclusão** = quanto falta ÷ média mensal guardada → "no ritmo atual, você chega lá em <mês/ano>".
  - *(Decisão do Claude)* **Quando não há ritmo suficiente**, a estimativa não é calculada e a tela mostra **"Ainda sem ritmo suficiente para estimar"**, com o motivo:
    - nenhum mês completo desde o primeiro depósito → "guarde por um mês completo para ver a estimativa";
    - média zero ou negativa → "no ritmo atual a meta não avança".
  - Se a estimativa passar de **30 anos**, mostra "mais de 30 anos no ritmo atual" em vez de uma data. Isso evita datas absurdas.
  - O "potencial" segue as mesmas regras.
  - **Quanto precisa guardar por mês** para cumprir o prazo, se houver prazo.
  - **Potencial**: média da sobra mensal (receitas − gastos) dos últimos 3 meses, **menos a média das parcelas já comprometidas** nos próximos meses → "se você guardasse toda a sobra, chegaria em <mês/ano>".
  - Um aviso fixo: **"Estimativa baseada no seu histórico, não é garantia."**
- **Simulação de corte**: "se você cortar R$ X por mês em <categoria> **e guardar esse valor na meta**, chega N meses antes". Supõe que o valor cortado vira depósito, e a tela diz isso.

### 3.6 Categorias

- Categorias padrão: alimentação, delivery, transporte, mercado, moradia, contas, lazer, assinaturas, saúde, compras, educação, outros. O usuário pode criar, renomear e trocar o ícone ou a cor.
- **Apagar uma categoria com lançamentos** *(Decisão do Claude)*: o app pede para escolher outra categoria e move os lançamentos para ela. O padrão sugerido é "outros". "Outros" não pode ser apagada.

## 4. Funcionalidades

### 4.1 Registrar por conversa
- Uma tela de chat em que o usuário escreve em linguagem natural. **O app abre direto nessa tela, com o campo de texto pronto.**
- A IA devolve o lançamento por **tool use com esquema fixo** (tipo, valor em centavos, descrição, categoria, data, forma de pagamento, nº de parcelas, meta). O servidor **valida** o resultado (com zod) antes de mostrar.
- Antes de salvar, aparece um **cartão de confirmação**. O usuário pode tocar e corrigir qualquer campo, inclusive por mensagem ("na verdade foi delivery"). **O que vale é o que for confirmado e salvo, não a interpretação inicial da IA.**
- Se faltar informação, a IA pergunta de volta ("Quanto foi?") em vez de inventar.
- Formulário manual como alternativa, para quando a IA estiver indisponível.
- **Histórico do chat** *(Decisão do Claude)*: as mensagens ficam salvas no banco. A IA recebe as **últimas 10 mensagens** como contexto, assim "32" faz sentido como resposta a "Quanto foi?". O histórico fica guardado sem prazo para o autor, e as contas demo são apagadas com tudo (4.7).
- **Requisito de rapidez:** do abrir o app até o gasto salvo, menos de 10 segundos no caso comum. Esse tempo é **medido na fase 2**. Se não bater, a otimização entra antes de seguir.

### 4.2 Enxergar para onde o dinheiro vai
- **Tela de resumo do mês**: gastos do mês, receitas, saldo livre, total guardado, comprometido nos próximos meses, gráfico por categoria e últimos lançamentos.
- **Lista de lançamentos** com filtro por mês, categoria e forma de pagamento, além de editar e apagar.
- **Exportar CSV** de todos os lançamentos. Também serve como backup (seção 7).

### 4.3 Limites por categoria
- Limite mensal por categoria, com barra de progresso.
- Alertas em **80%** e ao **passar de 100%**, no resumo e no chat logo após o lançamento que cruzou a marca, considerando também os meses futuros das parcelas (3.3).

### 4.4 Perguntar para a IA
- No mesmo chat: "quanto gastei com comida esse mês?", "qual foi meu maior gasto?", "estou melhor que mês passado?".
- A IA responde com **números reais** obtidos por ferramentas (tool use) que consultam o banco **com o token do usuário logado**. Ela nunca estima e nunca calcula de cabeça: os totais vêm do código, com as fórmulas da seção 3.

### 4.5 Assistente com personalidade
- Um assistente com **nome próprio** (a escolher, seção 12).
- **Modo bronca**: quando um gasto passa do limite ou fica muito acima da média da categoria, o assistente comenta com humor. Pode ser desligado.
- **Card de resumo ao abrir o app**: os números ("Delivery em 80% do limite", "Faltam R$ 12.400 para o carro") são **calculados pelo código, sem IA**. *(Decisão do Claude)* A IA escreve no máximo uma frase de tom, **gerada uma vez por dia** e guardada.

### 4.6 Importar extratos do Itaú (fase 5)
- **Antes desta fase**, conferir na prática o que o Itaú exporta hoje para a **conta corrente** e para a **fatura do cartão** (OFX, XLS/CSV ou só PDF). O plano da importação depende disso.
- A IA sugere a categoria de cada linha, e o usuário revisa tudo numa tela antes de importar.
- **Mesmo arquivo duas vezes** não duplica nada: cada linha importada guarda um identificador do extrato.
- **Possível repetido** (lançamento já feito pelo chat): mesmo valor e até 2 dias de diferença. A linha aparece marcada, e o usuário decide.
- **Parcelas na fatura** ("02/10"): a comparação é com as parcelas existentes **do mesmo mês** (mesmo valor e descrição parecida), não pela data da compra.
- **Parcela de compra anterior ao app** *(Decisão do Claude)*: importar a "02/10" de uma compra que o app não conhece cria a compra com **as parcelas a partir dessa** (02 a 10). As parcelas anteriores não são criadas no passado. A compra registra que começou antes ("2 de 10").
- **Pagamento da fatura** no extrato da conta é ignorado por padrão (3.1).

### 4.7 Modo demonstração (portfólio)
- Botão **"Ver demonstração"** na tela de login.
- *(Decisão do Claude)* **Cada visitante ganha uma conta anônima própria e temporária** (login anônimo do Supabase). Logo depois, o app chama uma **função do Postgres** que preenche essa conta com **dados fictícios** realistas: 3 a 6 meses de lançamentos, compras parceladas, limites e a meta do carro. Os detalhes de como as contas são criadas e protegidas estão em 4.8.
  - O visitante usa o app **de verdade**: registra gastos, e a IA enxerga esses gastos ao responder. Não há uma "camada de memória" separada nem diferença entre o que ele digitou e o que a IA consulta.
  - Um recrutador nunca vê o que outro digitou, e ninguém vê os dados reais. As **mesmas regras de RLS** (cada um só acessa as próprias linhas) protegem tudo.
  - Uma rotina agendada apaga contas anônimas e seus dados **após 24 horas**.
- Por causa disso, o código do app **não precisa saber** se está na demo. Isso fica pronto desde a fase 1.

### 4.8 Como as contas demo são criadas sem abrir o cadastro

O cadastro por e-mail fica fechado e a demo precisa criar contas. As duas formas possíveis foram comparadas:

| Opção | Problema |
|---|---|
| Uma função da Vercel cria o usuário com a chave mestra (`service_role`) | A chave mais poderosa do projeto fica num servidor exposto à internet. Um erro nessa função compromete tudo |
| **Login anônimo do Supabase** | É separado do cadastro por e-mail, que continua fechado. O risco é um robô criar contas em massa e encher o banco grátis. Esse risco é tratado abaixo |

*(Decisão do Claude)* **Login anônimo**, com estas proteções:

1. **A chave mestra não é usada em nenhum código em execução.** Nem no app, nem na Vercel. Ela só existe no painel do Supabase.
2. **O preenchimento é feito por uma função do Postgres** (`seed_demo`), chamada pelo próprio usuário anônimo, sem nenhum servidor no meio. A função:
   - só aceita usuários **anônimos** (lê `is_anonymous` do token) e grava **apenas** no `id` de quem chamou;
   - roda **uma vez por conta**: se já houver dados, não faz nada;
   - **recusa** quando houver mais de **200 contas demo ativas** ao mesmo tempo. Isso limita o tamanho máximo que a demo ocupa no banco, mesmo sob ataque. O app mostra "demonstração lotada, tente mais tarde".
3. **Limite de criação por IP**: o Supabase já limita logins anônimos por IP (ajustado para **10 por hora**). Também fica ativado o **CAPTCHA invisível (Cloudflare Turnstile)** do Supabase para logins anônimos, que barra robôs.
4. **Limite de mensagens da IA**: 20 por dia por conta demo (seção 5).
5. **Limpeza automática dentro do Supabase**: uma tarefa **`pg_cron`** roda de hora em hora e apaga os usuários anônimos com mais de 24 horas. Todas as tabelas ligam `user_id` a `auth.users` com **`on delete cascade`**, então apagar o usuário apaga tudo dele junto: lançamentos, compras, metas, chat e contadores.
6. **Testes de isolamento incluem a demo** (seção 7): um usuário demo tentando ler, alterar ou apagar dados da conta real; um usuário demo tentando gravar com o `user_id` de outro; `seed_demo` chamada por um usuário não anônimo; e `seed_demo` chamada duas vezes.

## 5. Segurança e custo

- **Cadastro fechado de verdade** *(Decisão do Claude)*: nas configurações de Auth do Supabase, o cadastro por e-mail fica **desativado**. A conta do autor é criada pelo painel. Apenas o **login anônimo** fica ativo, para a demo. Esconder o botão não basta, porque a chave pública vai dentro do app.
- **Login anônimo só no projeto de desenvolvimento** até a fase 6. No projeto com os dados reais, ele é ligado junto com o CAPTCHA.
- **O banco só muda por migrations** versionadas no git, aplicadas primeiro no desenvolvimento e depois na produção.
- **RLS em todas as tabelas**: cada linha tem dono, e as políticas só permitem ler e alterar as próprias linhas. Isso inclui contas anônimas.
- **Teste de isolamento**: um teste automatizado confirma que um usuário não lê nem altera dados de outro.
- **Funções da Vercel**:
  - Exigem login: sem token válido do Supabase, recusam a chamada.
  - Consultam o banco **com o token do usuário**, nunca com a chave `service_role`. Assim uma pergunta maliciosa no chat não alcança dados de outra pessoa.
  - A `service_role` **não é usada em nenhum código em execução**. O preenchimento e a limpeza da demo rodam dentro do Postgres (4.8).
  - A chave da API do Claude fica **só na Vercel**, nunca no app.
- **A IA não grava nada**. Fluxo: mensagem → função → IA devolve estrutura → servidor valida → app mostra a confirmação → usuário confirma → grava no banco. **A IA interpreta, o código aplica as regras e o banco guarda.**
- **Regras também no banco** *(Decisão do Claude)*: restrições impedem valor ≤ 0 e tipos inválidos. Criar compra + parcelas é **uma função no Postgres**, que grava tudo ou nada. O app chama essa função em vez de inserir parcela por parcela.
- **Limite de uso da IA**: um contador por usuário e por dia, guardado numa **tabela no Supabase**, já que funções serverless não guardam estado. Contas anônimas: 20 mensagens por dia. Conta do autor: limite alto, só de segurança.
- **Limite de criação de contas demo**: por IP, com CAPTCHA, mais um teto de contas ativas (4.8).
- **IA restrita ao assunto**: o prompt de sistema mantém a IA em finanças pessoais e recusa o resto, e o `max_tokens` é baixo. Assim a demo não vira um chatbot grátis.
- **Teto de gasto mensal** configurado no painel da Anthropic, e o consumo é acompanhado lá.

## 6. Fora do escopo (agora)

- Open Finance e conexão automática com bancos
- Faturas de cartão (vencimento, fechamento, pagamento), investimentos, cartão próprio, compras, reservas, agenda, notas fiscais
- WhatsApp ou Telegram
- Uso compartilhado (família ou casal) e cadastro público
- Notificações push com o app fechado
- Publicação na Play Store ou App Store (uso via Expo Go ou APK, e web na Vercel)
- Lançamento por áudio ou foto de nota
- Modo offline (fila que sincroniza depois)
- Exclusão de conta pelo app: só o autor tem conta real, e as contas demo se apagam sozinhas

## 7. Qualidade e operação

- **Testes**: funções puras com testes automatizados para dividir parcelas (com arredondamento), resumo do mês (seção 3.2), média, estimativa e potencial da meta, e alertas de limite (incluindo meses futuros). Também os testes de isolamento entre usuários, **incluindo os casos da demo** listados em 4.8. Escrever esses testes faz parte do aprendizado (seção 11).
- **Registro de origem e alterações**: cada lançamento guarda a origem (chat, manual, importação, demo), o texto original da mensagem quando veio do chat, e datas de criação e última alteração.
- **Backup** *(Decisão do Claude)*: o plano grátis do Supabase não dá backups para baixar. O autor usa o **exportar CSV** (4.2) uma vez por mês. Um script de `pg_dump` fica documentado no README.
- **Erros**: sem internet ou com a IA fora do ar, o app mostra um erro claro e **mantém o texto digitado** para tentar de novo. Dá para usar o formulário manual.
- **Gráficos**: a biblioteca escolhida precisa funcionar **também na web**, porque o link do portfólio é a versão web. Isso é testado antes de adotar.

## 8. Anti-objetivos (o que faria o projeto fracassar mesmo funcionando)

- **Chave da API exposta** no app.
- **Dados financeiros reais visíveis** para outra pessoa.
- **Registrar ser lento ou chato**, a ponto de o autor voltar para o olhômetro.
- **A IA inventar números** ou gravar algo sem confirmação.
- **Parecer cópia** do Pierre ou do Meu Assessor.
- **Código que o autor não entende.**

## 9. Restrições

- Desenvolvimento em Windows 11. Teste no celular via **Expo Go** e no navegador.
- **Plano grátis** de Supabase e Vercel. A exceção é a API do Claude, paga por uso: centavos por mês para o autor, mais o que a demo consumir, que tem limite e teto.
- Real (R$), formato brasileiro (1.234,56), fuso de São Paulo, interface em português.
- **Funciona só online.**

## 10. Abordagens consideradas

| Opção | Prós | Contras | Decisão |
|---|---|---|---|
| **Expo (React Native + TypeScript)** | Mesmo React da web do autor; Android, iOS e web; teste rápido com Expo Go; web na Vercel para o portfólio | Bibliotecas precisam funcionar nas duas plataformas | **Escolhida** |
| Flutter | Interface bonita e rápida | Linguagem nova (Dart); web mais fraca | Descartada |
| Kotlin nativo | Padrão Android | Só Android, sem web para o portfólio | Descartada |
| Site instalável (Next.js PWA) | Mais simples | Não treina programação mobile | Descartada |

**Entrada dos gastos:** chat no próprio app. O Telegram é pouco usado pelo autor. O WhatsApp tem API oficial paga e alternativas que arriscam banimento. O Open Finance exige autorização do Banco Central ou um agregador pago.

**Dados da demo:** foram consideradas três opções:
- Memória da sessão: a IA não enxerga o que o visitante digitou, e o código precisaria de uma camada dupla.
- Enviar os lançamentos da sessão junto com cada pergunta: mais frágil e mais caro.
- **Conta anônima temporária com cópia dos dados fictícios**: escolhida, porque usa o mesmo código e as mesmas regras de segurança do uso real.

**Projeção da meta:** foi escolhido o **ritmo de depósitos** como estimativa principal, porque reflete o que o autor realmente guarda. A **sobra mensal menos as parcelas** aparece como "potencial", porque mostra o que seria possível.

### Decisões técnicas
- **App:** Expo (React Native) + TypeScript + Expo Router.
- **Dados e login:** Supabase (Postgres, Auth com login anônimo, RLS, funções no Postgres, `pg_cron` para a limpeza da demo e CAPTCHA Turnstile no login anônimo).
- **IA:** funções serverless na Vercel + API do Claude (Haiku) com tool use e validação com zod.
- **Web:** versão web do Expo publicada na Vercel, que é o link do portfólio.
- **Design:** fase própria, com a skill *impeccable* e as referências transitions.dev, tasteskill.dev e reactbits.dev. Até lá, a interface é simples e funcional.

## 11. Forma de trabalho (aprendizado)

Pedido do autor, válido para todas as fases:
- **Uma etapa pequena por vez.** Nada de despejar centenas de linhas de código.
- **O conceito vem antes do código**, e cada arquivo criado tem sua finalidade explicada.
- Código organizado, sem soluções desnecessariamente complexas.
- **O autor escreve as partes importantes** com orientação, e o código dele é **revisado antes de avançar**. Os testes das regras de dinheiro são bons candidatos.
- **Testes** confirmam que cada funcionalidade realmente funciona.
- Ao fim de cada fase: um resumo do que foi aprendido e as perguntas que um recrutador poderia fazer sobre aquela parte, com as respostas. O objetivo é saber explicar o Kantovitz Help numa entrevista técnica.

## 12. Ponto em aberto

- **Nome do assistente.** O app se chama **Kantovitz Help**. O nome do assistente pode ser decidido até a fase 4, quando a personalidade entra.

## 13. Ordem de construção (fases)

1. **Base**: modelo do banco (tabelas, relações, RLS, restrições, função de compra parcelada), login do autor e **login anônimo com dados fictícios** (a demo já nasce aqui), projeto Expo com navegação, lançamento manual (inclusive parcelado), lista, resumo do mês, categorias e os testes das regras de dinheiro e de isolamento.
2. **Chat que registra**: função na Vercel + Claude (tool use + zod), cartão de confirmação, correção por mensagem, histórico, limite de uso e **medição dos 10 segundos**.
3. **Limites e meta**: limites com alertas (inclusive meses futuros), meta do carro com média, estimativa, potencial e simulação.
4. **IA que responde e personalidade**: perguntas sobre os dados, modo bronca e card de resumo.
5. **Importação do Itaú**: conferir os formatos reais, depois importar conta e fatura com tela de revisão.
6. **Portfólio**: design com impeccable, publicação web na Vercel, README com prints e arquitetura.

Cada fase termina com algo usável no celular.

## 14. Deixado para quem constrói

- Estrutura de pastas, bibliotecas de estado e de gráficos (respeitando a seção 7) e o esquema exato das tabelas.
- O texto dos prompts da IA e o esquema exato da ferramenta de interpretação.
- A regra exata de gasto "desproporcional" para a bronca, desde que seja explicável e ajustável.
- O conteúdo dos dados fictícios da demo.
