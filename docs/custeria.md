# Custeria — da definição do MVP à Google Play

[English](./custeria.en.md) · [Perfil GitHub](../README.md)

**Android nativo · Kotlin, Jetpack Compose, Room e StateFlow · Produto proprietário publicado**

Idealizei, desenvolvi, testei e publiquei o Custeria como único desenvolvedor. Continuo responsável pela manutenção e pela evolução do aplicativo. O código-fonte fica em um repositório privado para proteger a propriedade intelectual e as informações internas do produto.

[Google Play](https://play.google.com/store/apps/details?id=com.dsjdev.custeria) · [Site oficial](https://custeria.dsjdev.com.br/)

## O problema e o MVP

Confeiteiros, produtores artesanais e pequenos negócios de alimentação precisam transformar o preço de embalagens, as quantidades usadas nas receitas e outros custos de produção em um preço de venda. Uma embalagem de 1 kg comprada por R$ 12, por exemplo, representa R$ 3 de custo numa receita que consome 250 g. A precificação também pode precisar considerar rendimento, mão de obra e custos indiretos.

No MVP, priorizei o cadastro de insumos, o cálculo de custos da ficha técnica e a simulação de um preço de venda. Para reduzir o esforço inicial de configuração, avaliei formas de estimar o custo de gás. O tempo de preparo, sozinho, era insuficiente para representar o consumo do equipamento ou o uso compartilhado do forno. A análise orientou a adoção de uma estimativa configurável no Modo Simples e de controles de custo mais detalhados no Modo Completo.

## O que está disponível

- Cadastro e atualização de insumos com quantidades fracionadas e conversão de unidades.
- Fichas técnicas, receitas e cálculo de custos de produção com base nos insumos cadastrados.
- Simulação de preço de venda por unidade ou quilograma nos modos Simples e Completo, com opção de incluir mão de obra e custos indiretos.
- Gestão de encomendas e acompanhamento dos valores recebidos e pendentes.
- Painel de faturamento, custos e lucro com base nos registros do aplicativo.
- Geração de orçamentos e cardápios em PDF, além de backup de dados.

## Decisões de engenharia

| Problema | Decisão técnica | Implementação | Resultado | Aprendizado |
| --- | --- | --- | --- | --- |
| O preço de compra e a quantidade usada podem estar em unidades diferentes. | Converter medidas compatíveis antes de calcular o custo proporcional. | Mantive as conversões no domínio e testei quantidades fracionadas e combinações de medidas. | A ficha técnica usa a parcela do insumo consumida na receita. | Unidade de compra, unidade de consumo e unidade de venda precisam estar explícitas. |
| A lista de receitas e o simulador precisam reagir à mesma alteração no preço de um insumo. | Usar as mesmas regras de cálculo nos dois fluxos. | Separei os cálculos da interface e adicionei testes de consistência entre telas e de recálculo após alterações na despensa. | O custo atualizado se reflete nos dois fluxos de precificação. | Vale testar a mesma regra em todos os fluxos que exibem seu resultado. |
| Insumos, receitas e encomendas precisam continuar acessíveis em locais com conexão instável. | Persistir os dados dos fluxos centrais no dispositivo. | Organizei o app em domínio, dados e apresentação. Usei Room para persistência e Kotlin Coroutines e StateFlow para operações assíncronas e estado da interface em Compose. | Os fluxos centrais de consulta e cálculo podem funcionar com dados locais. | Planejar a persistência desde o início ajuda a preservar a utilidade do app em situações reais de uso. |

## Testes, lançamento e privacidade

Organizei o teste fechado na Google Play Console. Conseguir testadores comprometidos foi um dos principais obstáculos. Convidei amigos e familiares e recrutei participantes externos pela comunidade iTester. O grupo usou o app em dispositivos diferentes e os relatos ajudaram a revisar o cadastro e a identificar ajustes de interface. Repeti os testes após as correções antes da publicação. A suíte automatizada cobre, entre outros cenários, regras de precificação, conversão de unidades, encomendas e validação de backups.

Na preparação da versão de produção, revisei configurações de distribuição e validei os dados importados no fluxo de restauração de backups. A Google Play disponibiliza a declaração de segurança dos dados e a política de privacidade do aplicativo.

## Manutenção e próximos passos

Sigo responsável por corrigir problemas, revisar decisões de segurança e aperfeiçoar a arquitetura, as regras de precificação e a experiência de uso. O feedback de usuários orienta a priorização das próximas melhorias.
