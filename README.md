# After Date

Aplicativo web empacotado para Android com Capacitor 7. O APK é compilado pelo GitHub Actions.

## Para gerar o APK
1. Envie o arquivo **after date completo.zip** para a raiz deste repositório (Add file > Upload files).
2. Antes de executar, configure `firebase-config.js` com os dados do seu app Web do Firebase.
3. No Firebase, ative Authentication por e-mail/senha, crie o Firestore em modo produção e publique as regras do arquivo `firestore.rules`.
4. Abra Actions > Gerar APK > Run workflow.
5. Quando a execução ficar verde, abra-a e baixe o artefato `afterdate-apk`.

**Importante:** sem as credenciais reais do Firebase o APK não é gerado. Não publique as regras do Firestore como abertas. O app é destinado a maiores de 18 anos e não deve mostrar a localização exata de usuários.
