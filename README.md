# Nogueira Gestão

Aplicação Android em Flutter para a gestão da **Nogueira Doces & Salgados**.

## Funcionalidades disponíveis

- **Produtos:** catálogo e gestão de produtos e preços em euros.
- **Ingredientes e stock:** registo de ingredientes, unidades, custos de compra, stock atual e mínimo.
- **Fichas técnicas:** associação de ingredientes aos produtos e estimativa de custo e margem bruta.
- **Encomendas e vendas:** clientes, vários artigos por encomenda, método de pagamento, estado, observações e data de entrega.
- **Pagamentos parciais:** registo de pagamentos com valor, método e data; consulta de valores recebidos e em dívida; possibilidade de anular um registo incorreto.
- **Cobranças:** data limite de pagamento separada da data de entrega, com relatório de valores vencidos, a vencer nos próximos 7 dias, sem data definida e saldo pendente.
- **Clientes:** pesquisa, histórico de encomendas, pagamentos e saldo em dívida.
- **Despesas e relatórios:** despesas por categoria/mês, receitas, despesas, saldo, vendas por produto e estimativa de resultado.
- **Exportação e cópia de segurança:** exportação CSV e cópia/restauro dos dados em JSON.

## Armazenamento e limitações

Os dados são guardados localmente no dispositivo através de SharedPreferences. **Ainda não existe sincronização automática na nuvem, partilha entre vários dispositivos, contas de utilizador ou cópia de segurança automática.**

Faça cópias de segurança JSON regularmente e guarde-as num local seguro. Antes de restaurar uma cópia, confirme que é o ficheiro correto, pois a restauração substitui os dados locais atuais.

Os custos, margens e resultados apresentados são estimativas baseadas nos dados introduzidos. Confirme os valores com os seus registos contabilísticos.

## Instalar a versão Android

1. Abra a execução validada em [GitHub Actions – Android APK](https://github.com/nogueiramafrapt-bit/nogueira-gestao/actions/runs/47242162950).
2. Na secção **Artifacts**, descarregue **Nogueira-Gestao-APK**.
3. Extraia o ficheiro ZIP e instale o APK no dispositivo Android.
4. Se o Android pedir autorização, permita a instalação desta origem apenas se reconhece e confia no ficheiro descarregado.

A compilação associada à execução indicada concluiu com sucesso, incluindo análise, testes, geração do APK e publicação do artefacto. O artefacto tem prazo de expiração indicado pelo GitHub na página da execução.

## Desenvolvimento

- Tecnologia: Flutter / Dart.
- Repositório: [nogueiramafrapt-bit/nogueira-gestao](https://github.com/nogueiramafrapt-bit/nogueira-gestao).
- Workflow Android: `.github/workflows/android-apk.yml`.

## Segurança

Nunca guardar palavras-passe, tokens, chaves privadas ou credenciais neste repositório. As cópias de segurança JSON podem conter dados de clientes e vendas; não as partilhe publicamente.
