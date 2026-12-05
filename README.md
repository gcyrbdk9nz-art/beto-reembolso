# Beto Reembolso

App web (PWA) para fotografar notas, conferir os dados e baixar a planilha **Reembolso de Despesas**.

- Lê o QR code da NFC-e e o texto da nota no próprio celular (nada é enviado para servidor).
- Regras: almoço acima de R$ 45 entra como R$ 45; jantar acima de R$ 65 entra como R$ 65 (limites ajustáveis em "Meus dados").
- Tipos: Almoço, Jantar, Lanche/café, Combustível, Pedágio, Estacionamento, Hospedagem, Telefone, Outros. Cada um cai na coluna certa da planilha.
- Dados pessoais (nome, CPF, banco) ficam só no aparelho (localStorage); notas e fotos em IndexedDB.
- Funciona sem internet depois da primeira abertura.

Bibliotecas em `vendor/`: jsQR 1.4.0, Tesseract.js 5.1.1 + dados `por`, PDF.js 3.11.174 (Apache-2.0). Fonte Plus Jakarta Sans (OFL).
