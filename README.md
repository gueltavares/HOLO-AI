# HOLO AI — projeto inicial

Assistente holográfico Android com widget de tela inicial e chat conectado à OpenAI Responses API por um servidor Node.js.

## O que já está neste projeto
- Aplicativo Android inicial com WebView e interface holográfica local.
- Widget Android de tela inicial que abre o assistente.
- Servidor Node.js que guarda a chave da OpenAI no ambiente do servidor.
- Interface de chat com histórico temporário durante a sessão.
- Configuração por variáveis de ambiente.

## Importante
Este pacote é o **código-fonte inicial**, não um APK pronto. O APK precisa ser compilado e assinado.
A chave da API nunca deve ser colocada no HTML, JavaScript, APK ou enviada em conversas.
Como a API pode gerar custos, peça a um responsável para cuidar da conta, da cobrança e dos limites de uso.

## 1) Configurar o servidor
Requer Node.js 20 ou superior.

1. Entre na pasta `server`.
2. Copie `.env.example` para `.env`.
3. Defina `OPENAI_API_KEY` no `.env` no próprio ambiente de hospedagem.
4. Opcionalmente ajuste `OPENAI_MODEL` para um modelo disponível na sua conta.
5. Execute `npm install` e `npm start`.

O servidor escuta na porta `3000` por padrão. Publique-o em um serviço HTTPS confiável antes de usar no celular.
**Não publique o arquivo `.env` e não envie a chave para ninguém.**

## 2) Apontar o app para o servidor
Abra `android/app/src/main/assets/app.js` e substitua `https://SEU-SERVIDOR-HTTPS` por seu endereço HTTPS real.
Não coloque a chave da OpenAI nesse arquivo.

## 3) Compilar Android
Abra a pasta `android` em um ambiente de desenvolvimento Android compatível e compile o módulo `app`.
Configuração inicial: Android Gradle Plugin 8.7.3, Gradle 8.9, Kotlin 2.0.21, compileSdk 35.
O projeto não inclui o Gradle Wrapper JAR nem um APK pré-compilado.

## Limitações desta versão
- O widget é um atalho interativo simples; widgets Android não podem exibir uma página Web completa como um app.
- A conversa é mantida na memória da página; fechar o app apaga o histórico desta versão.
- A voz sintetizada do Android ainda não foi ligada nesta versão.
- A API depende de internet, servidor ativo e acesso/cobrança habilitados.
