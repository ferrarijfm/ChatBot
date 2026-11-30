# Chatbot de atendimento no WhatsApp

Exemplo em Node.js com `whatsapp-web.js`. Em uma conversa individual, uma saudação ou a palavra “menu” inicia um fluxo de cinco opções. As mensagens, preços e links em [chatbot.js](chatbot.js) são exemplos para personalizar.

## Executar

1. Instale as dependências com `npm ci`.
2. Execute `npm start` e leia o QR exibido no terminal com a conta de teste que atenderá as mensagens.
3. Em uma conversa individual com essa conta, envie `menu` e depois uma opção de `1` a `5`. Encerre o processo com Ctrl+C.

A sessão fica em `.wwebjs_auth/` e permite reconectar a conta. Essa pasta e o cache local estão no `.gitignore`. Para verificar a sintaxe sem conectar uma conta, execute `node --check chatbot.js`.
