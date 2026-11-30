# BOT DEATH NOX — WhatsApp

Projeto inicial de bot para comandos privados e boas-vindas em grupos **quando a conta tiver acesso à Groups API oficial da Meta**.

## O que está incluído
- `!menu`, `!pontos`, `!ranking`, `!meta` e `!regras`
- `!adicionar NUMERO quantidade` para o número de líder configurado
- Recepção de eventos `group_participants_add` para boas-vindas, caso a integração Groups API esteja habilitada
- Verificação do token de webhook e suporte opcional à assinatura `x-hub-signature-256`

## Limitação importante do WhatsApp
A API oficial comum do WhatsApp Business não transforma qualquer grupo existente do WhatsApp em um grupo controlável por bot. A função de grupos depende de elegibilidade e aprovação/recursos específicos da Meta; confirme os requisitos atuais antes de planejar o uso. Se a conta não tiver Groups API, o bot ainda pode responder mensagens privadas, mas não detectará entradas em grupos comuns.

## Requisitos
- Node.js 20+
- Hospedagem com URL HTTPS pública
- Conta WhatsApp Business Platform/Cloud API elegível e configurada
- Um responsável adulto deve cuidar da criação e administração da conta empresarial e das credenciais.

## Instalação técnica
1. Descompacte o projeto.
2. Execute `npm install`.
3. Copie `.env.example` para `.env`.
4. Preencha as variáveis no ambiente seguro da hospedagem. **Nunca envie tokens, senhas ou códigos de verificação pelo chat.**
5. Execute `npm start`.
6. Configure a URL pública `https://SEU-DOMINIO/webhook` e o mesmo `VERIFY_TOKEN` no painel de desenvolvedor da Meta.
7. Assine os eventos de mensagens e, se liberados para a conta, os eventos de participantes de grupos.

## Observações
- O ranking guarda pontos em memória; reiniciar o processo zera os dados. Para produção, use um banco de dados.
- Pontos são registrados manualmente pelo líder; o bot não joga Free Fire nem coleta pontos dentro do jogo.
- Teste primeiro com dados fictícios e um número de teste.
