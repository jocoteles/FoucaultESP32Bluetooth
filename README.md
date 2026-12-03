# FoucaultESP32Bluetooth

Firmware para ESP32 e interface web (PWA) via Bluetooth Low Energy (BLE) para controle da bobina de reforço de oscilação do Pêndulo de Foucault.

## Instalação (ESP32)

### Requisitos
- **Arduino IDE** com o pacote de placas **ESP32** (Espressif) instalado.
- Biblioteca **ArduinoJson** instalada pelo Gerenciador de Bibliotecas.

### Passos
1. Clone ou baixe este repositório.
2. Crie o arquivo `EWBSecret.h` na raiz do projeto (ignorado pelo Git) definindo a senha de acesso Bluetooth:
   ```cpp
   #ifndef EWB_SECRET_H
   #define EWB_SECRET_H

   const char* AUTH_PASSWORD = "sua_senha_aqui";

   #endif
   ```
3. Conecte o hardware aos pinos configurados:
   - `GPIO 32` (`pinVprobe`): entrada analógica da sonda.
   - `GPIO 25` (`pinVtip`): saída DAC para acionamento da bobina.
4. Abra `FoucaultESP32Bluetooth.ino` na Arduino IDE, selecione sua placa ESP32 e a porta serial, e faça o upload.
   > No Linux, se houver erro de permissão na porta serial, execute `sudo usermod -aG dialout $USER` e reinicie a sessão.

## Como Usar (Interface Web)

A interface (`index.html`) usa **Web Bluetooth**, que requer **HTTPS** (ou `localhost`) e um navegador compatível (Google Chrome ou Microsoft Edge em desktop/Android).

1. **Abra a interface**:
   - Via GitHub Pages (HTTPS): `https://jocoteles.github.io/FoucaultESP32Bluetooth/` *(pode ser instalada no celular como PWA)*; ou
   - Localmente: rode `python3 -m http.server 8000` na pasta do repositório e acesse `http://localhost:8000`.
2. **Conecte ao ESP32**:
   - Na aba **Conexão**, informe a senha configurada em `EWBSecret.h`.
   - Clique em **Conectar** e selecione o dispositivo **`Foucault-Araras`**.
3. **Ajuste os parâmetros**:
   - Após a autenticação, abra a aba **Parâmetros**, edite o campo desejado e clique em **ENVIAR**.
   - Os valores são salvos automaticamente na memória flash (NVS) do ESP32 e restaurados ao reiniciar.

### Parâmetros configuráveis

| Parâmetro | Descrição | Faixa |
| :--- | :--- | :--- |
| `Np` | Número de impulsos seguidos | `0` – `32` |
| `tp` | Atraso antes da sequência de pulsos | `0` – `1000 ms` |
| `Von` | Tensão de trabalho da bobina | `0` – `3.3 V` |
| `Vprobing` | Tensão de sondagem | `0` – `0.6 V` |
| `fp` | Fração de tolerância de detecção | `0.01` – `0.99` |
| `ton` | Duração do pulso (`toff` é recalculado automaticamente) | `50` – `500 ms` |
