## speech
# Guia: Criando uma Página com Google Cloud TTS, Hospedando no GitHub Pages e Protegendo a Chave com Appwrite

Este guia passo a passo demonstra como criar uma página web simples que utiliza a API de Text-to-Speech (TTS) do Google Cloud, hospedar a página gratuitamente no GitHub Pages e proteger a chave da API usando o Appwrite.

---

### Pré-requisitos

1.  **Conta no Google Cloud:** Para criar credenciais da API.
2.  **Conta no GitHub:** Para hospedar a página.
3.  **Instância do Appwrite:** Você pode rodar localmente ou em um servidor. Veja o guia de instalação [aqui](https://appwrite.io/docs/installation).
4.  **Node.js e npm:** Necessário para o Appwrite CLI e scripts.

---

### Passo 1: Configuração do Google Cloud Text-to-Speech

1.  **Habilitar a API:** No console do Google Cloud, crie um projeto e habilite a **API Cloud Text-to-Speech**.
2.  **Criar uma Conta de Serviço:**
    * Vá para **IAM e Admin > Contas de Serviço**.
    * Clique em **Criar Conta de Serviço**.
    * Dê um nome e atribua a permissão **Cloud Text-to-Speech User**.
3.  **Gerar a Chave JSON:**
    * Clique na conta de serviço que você criou.
    * Vá para a aba **Chaves** e clique em **Adicionar Chave > Criar nova chave**.
    * Selecione **JSON** e baixe o arquivo. **Mantenha este arquivo seguro!**

---

### Passo 2: Configuração do Appwrite para Proteger a Chave

Vamos usar o Appwrite Functions para chamar a API do Google Cloud do lado do servidor, protegendo a chave.

1.  **Configurar o Projeto no Appwrite:**
    * No seu painel do Appwrite, crie um novo projeto.
    * Vá para **Funções** e clique em **Criar Função**.
2.  **Criar a Função:**
    * Dê um nome (ex: `googleTTS`).
    * Selecione o runtime **Node.js**.
3.  **Configurar Variáveis de Ambiente:**
    * Vá para a função que você criou e clique em **Configurações**.
    * Em **Variáveis de Ambiente**, adicione sua chave da API. É melhor codificar a chave JSON para Base64 para evitar problemas de formatação.
        * `GOOGLE_APPLICATION_CREDENTIALS_JSON_BASE64` = **`sua-chave-json-codificada-em-base64`**
4.  **Código da Função (`index.js`):**

    ```javascript
    const sdk = require('node-appwrite');
    const { TextToSpeechClient } = require('@google-cloud/text-to-speech');
    const { Buffer } = require('buffer');

    module.exports = async (req, res) => {
        const { text } = JSON.parse(req.body);

        // Decodificar a chave JSON da variável de ambiente
        const keyJson = Buffer.from(req.env.GOOGLE_APPLICATION_CREDENTIALS_JSON_BASE64, 'base64').toString('utf8');
        process.env.GOOGLE_APPLICATION_CREDENTIALS = JSON.parse(keyJson);

        const client = new TextToSpeechClient();

        const request = {
            input: { text: text },
            voice: { languageCode: 'pt-BR', ssmlGender: 'NEUTRAL' },
            audioConfig: { audioEncoding: 'MP3' },
        };

        const [response] = await client.synthesizeSpeech(request);
        const audioContent = response.audioContent.toString('base64');

        res.json({ audio: audioContent });
    };
    ```

5.  **Adicionar Dependências:**
    * Crie um arquivo `package.json` com as dependências necessárias.

    ```json
    {
      "name": "google-tts-function",
      "version": "1.0.0",
      "dependencies": {
        "@google-cloud/text-to-speech": "^4.0.0",
        "node-appwrite": "^7.0.0"
      }
    }
    ```

6.  **Fazer Deploy da Função:**
    * Use o Appwrite CLI ou a interface web para fazer upload do seu código (`index.js` e `package.json`).

---

### Passo 3: Criação da Página HTML para GitHub Pages

1.  **Estrutura do Projeto:**
    * Crie uma pasta para seu projeto.
    * Dentro dela, crie um arquivo `index.html`.
2.  **Código do `index.html`:**

    ```html
    <!DOCTYPE html>
    <html lang="pt-br">
    <head>
        <meta charset="UTF-8">
        <meta name="viewport" content="width=device-width, initial-scale=1.0">
        <title>Leitor de Texto</title>
        <style>
            body { font-family: sans-serif; max-width: 600px; margin: 40px auto; padding: 20px; }
            textarea { width: 100%; height: 150px; margin-bottom: 10px; }
            button { padding: 10px 15px; cursor: pointer; }
        </style>
    </head>
    <body>
        <h1>Leitor de Texto com Google TTS</h1>
        <textarea id="inputText" placeholder="Digite o texto aqui..."></textarea>
        <button onclick="falar()">Falar</button>
        <audio id="audioPlayer" controls style="width: 100%; margin-top: 20px;"></audio>

        <script>
            // Substitua com a URL da sua função do Appwrite
            const APPWRITE_FUNCTION_URL = "https://[SEU-DOMINIO-APPWRITE]/v1/functions/[ID-DA-FUNCAO]/executions";

            async function falar() {
                const text = document.getElementById('inputText').value;
                if (!text) return;

                const audioPlayer = document.getElementById('audioPlayer');
                
                try {
                    const response = await fetch(APPWRITE_FUNCTION_URL, {
                        method: 'POST',
                        headers: {
                            'Content-Type': 'application/json',
                            // Chave de API se a função não for pública
                            'X-Appwrite-Project': 'seu-id-do-projeto'
                        },
                        body: JSON.stringify({ text: text })
                    });
                    
                    const data = await response.json();
                    
                    if (data.audio) {
                        const audioBlob = b64toBlob(data.audio, 'audio/mp3');
                        const audioUrl = URL.createObjectURL(audioBlob);
                        audioPlayer.src = audioUrl;
                        audioPlayer.play();
                    }
                } catch (error) {
                    console.error('Erro ao chamar a função do Appwrite:', error);
                    alert('Erro ao converter o texto. Verifique o console.');
                }
            }

            // Função para converter Base64 para Blob
            function b64toBlob(b64Data, contentType) {
                const sliceSize = 512;
                const byteCharacters = atob(b64Data);
                const byteArrays = [];

                for (let offset = 0; offset < byteCharacters.length; offset += sliceSize) {
                    const slice = byteCharacters.slice(offset, offset + sliceSize);
                    const byteNumbers = new Array(slice.length);
                    for (let i = 0; i < slice.length; i++) {
                        byteNumbers[i] = slice.charCodeAt(i);
                    }
                    const byteArray = new Uint8Array(byteNumbers);
                    byteArrays.push(byteArray);
                }
                return new Blob(byteArrays, {type: contentType});
            }
        </script>
    </body>
    </html>
    ```
    **Lembre-se de substituir `APPWRITE_FUNCTION_URL` e `X-Appwrite-Project` com os valores corretos do seu projeto Appwrite.**

---

### Passo 4: Hospedagem no GitHub Pages

1.  **Criar Repositório:**
    * No GitHub, crie um novo repositório público (ex: `meu-leitor-tts`).
2.  **Fazer Upload dos Arquivos:**
    * Faça upload do seu arquivo `index.html` para este repositório.
3.  **Ativar GitHub Pages:**
    * Vá para **Configurações** do seu repositório, clique em **Pages**.
    * Selecione o branch **`main`** (ou `master`) e a pasta **`/ (root)`**.
    * Clique em **Save**.
4.  **Acessar a Página:**
    * O GitHub Pages irá gerar um link para sua página (ex: `https://[seu-usuario].github.io/meu-leitor-tts/`). A propagação pode demorar alguns minutos.

Pronto! Sua página agora usa a API do Google Cloud, e a chave está protegida, pois a chamada é feita através da sua função do Appwrite no lado do servidor.
