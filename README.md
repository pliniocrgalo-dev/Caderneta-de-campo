# Caderneta de Campo — compilação Android

O workflow em `.github/workflows/android-apk.yml` compila um APK debug automaticamente.

## Envio do código-fonte

1. Na página principal do repositório, selecione **Add file → Upload files**.
2. Envie o arquivo `Caderneta-de-Campo-Android-Build.zip` para a raiz do repositório.
3. Confirme em **Commit changes**.

O GitHub Actions extrairá o pacote, instalará as dependências do Capacitor, gerará o projeto Android e compilará o APK debug.

## Baixar o APK

Abra a aba **Actions**, selecione **Build Caderneta de Campo APK**, abra a execução concluída e baixe o artefato **Caderneta-de-Campo-APK-debug**.

Este APK é de testes (debug), não é uma versão assinada para publicação na Play Store.
