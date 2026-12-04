# Preparar Firebase — Nogueira Gestão

Este guia prepara a ligação à nuvem sem ativar uma sincronização incompleta nem colocar os dados atuais em risco.

## Estado

- A aplicação continua a guardar os dados localmente no dispositivo.
- Firebase ainda não está ligado ao APK.
- A sincronização só deve ser ativada depois de criar o projeto Firebase, configurar Android e publicar as regras de segurança.
- Não apague nem desinstale a aplicação atual antes de exportar uma cópia JSON.

## Arquitetura proposta

Cada utilizador autenticado terá os seus dados isolados pelo UID do Firebase Authentication:

`users/{uid}/products`
`users/{uid}/ingredients`
`users/{uid}/recipes`
`users/{uid}/orders`
`users/{uid}/customers`
`users/{uid}/expenses`

A primeira conta será a conta proprietária. A aplicação deverá manter cache local para permitir consulta e registo quando estiver temporariamente sem internet, e sincronizar alterações quando a ligação regressar.

## Criar o projeto Firebase

1. Aceda a https://console.firebase.google.com/ e entre com a conta Google que pretende usar como proprietária.
2. Crie um projeto chamado `Nogueira Gestao`.
3. Adicione uma aplicação Android com o identificador `pt.nogueira.nogueira_gestao`.
4. Descarregue o ficheiro `google-services.json`.
5. Ative **Authentication → Sign-in method → Email/Password**.
6. Crie a base de dados **Cloud Firestore** em modo de produção.
7. Não publique regras abertas nem permita leitura/escrita pública.

## Regras iniciais do Firestore

O ficheiro `firestore.rules` deste repositório restringe todos os documentos ao utilizador autenticado correspondente ao UID no caminho. Não permite acesso público.

Antes de publicar as regras, confirme que a aplicação usa exatamente a estrutura `users/{uid}/...`.

## Migração dos dados existentes

1. No APK atual, abra **Backup** e copie/exporte uma cópia JSON completa.
2. Guarde o ficheiro num local privado.
3. Na primeira autenticação, a aplicação deverá perguntar se pretende importar os dados locais para a conta na nuvem.
4. A importação deve validar os dados e apresentar um resumo antes de confirmar.
5. Só depois de confirmar a contagem de produtos, ingredientes, encomendas, clientes e despesas deverá ativar a sincronização.

## Próxima entrega de desenvolvimento

Depois de o projeto Firebase estar criado e o ficheiro Android estar disponível, integrar:
- Firebase Core e Cloud Firestore;
- Firebase Authentication por e-mail e palavra-passe;
- configuração Android e inicialização segura;
- sincronização por UID, com isolamento por conta;
- indicador de estado online/sincronização;
- importação inicial com confirmação e proteção contra duplicados;
- testes de regras e de migração.

## Cuidados

- O ficheiro `google-services.json` identifica a aplicação Firebase, mas as regras do Firestore são a proteção real dos dados.
- Nunca colocar service-account JSON, chaves privadas ou tokens administrativos no APK ou no repositório.
- Os dados de clientes, telefones, encomendas e pagamentos são informação privada.
- O plano gratuito do Firebase tem limites de utilização; confirme os limites atuais na consola antes de aumentar o uso.
