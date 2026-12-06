# Parkiei — Sistema de Monitoramento de Vagas (ESP32-CAM)

Firmware do **Parkiei**, sistema de localização de vagas de estacionamento livres desenvolvido como Trabalho de Conclusão de Curso (TCS) de Análise e Desenvolvimento de Sistemas.

Este repositório contém o protótipo que roda na placa **ESP32-CAM**: ela captura imagens do estacionamento e serve um painel web que detecta veículos e mostra quantas vagas estão livres ou ocupadas.

Visão geral do projeto e demais repositórios: [JhonathannHenrique/Parkiei](https://github.com/JhonathannHenrique/Parkiei) · Site: https://parkiei.vercel.app

## Como funciona

```
ESP32-CAM ──(foto JPEG)──▶ Navegador (painel web)
    ▲                          │  TensorFlow.js + COCO-SSD
    │                          │  conta veículos na imagem
    └──(resultado da contagem)─┘
```

1. **Conexão:** ao ligar, a placa tenta se conectar à rede Wi-Fi configurada por até 10 segundos. Se não conseguir, cria uma rede própria (modo ponto de acesso) chamada `ESP32-PARKING`. O endereço do painel é exibido no monitor serial.
2. **Servidor web:** a placa sobe um servidor HTTP na porta 80. Ao acessar o endereço dela no navegador, o painel de monitoramento é carregado (o HTML fica embutido no firmware).
3. **Captura:** o painel pede uma foto à placa (`/?getstill`), que responde com a imagem JPEG em blocos de 1 KB.
4. **Detecção no navegador:** a imagem é desenhada num `canvas` e analisada pelo modelo **COCO-SSD** (TensorFlow.js). São contados como veículos os objetos das classes `car`, `truck`, `bus` e `motorcycle` com confiança acima do limite escolhido.
5. **Estado das vagas:** com base na contagem, o painel marca as vagas como livres ou ocupadas e atualiza o status geral ("Tudo Livre", vagas ocupadas ou "Lotado").
6. **Retorno à placa:** o painel envia o resultado (`/?detectCount=...`) e a placa registra no monitor serial quantos veículos foram detectados.
7. O ciclo se repete enquanto a detecção estiver ativa, com um tempo de segurança de 3 segundos caso a placa não responda.

## Painel web

- Imagem da câmera com as caixas de detecção desenhadas e o nome e a confiança de cada objeto
- Log das detecções
- Resumo: vagas livres, vagas ocupadas, total de vagas e confiança da IA
- Grade visual das vagas, com total configurável de 1 a 8
- Configurações da câmera: resolução (SVGA 800×600, VGA 640×480 ou QVGA 320×240), brilho e espelhamento da imagem
- Filtro de confiança: alto (70%), médio (50%) ou baixo (30%)
- Botões para iniciar e parar a detecção e para reiniciar a placa

Nesta versão, a ocupação é estimada pela quantidade de veículos na imagem: com N veículos detectados, as N primeiras vagas aparecem como ocupadas. Não há demarcação da posição de cada vaga na imagem.

## Comandos HTTP aceitos pela placa

| Requisição | Efeito |
| --- | --- |
| `/?getstill` | Retorna uma foto JPEG |
| `/?framesize=SVGA\|VGA\|QVGA;stop` | Muda a resolução da câmera |
| `/?brightness=<-2 a 2>;stop` | Ajusta o brilho |
| `/?detectCount=vehicle;<qtd>;<conf>;stop` | Informa à placa o resultado da detecção |
| `/?restart=stop` | Reinicia a placa |

## Hardware

- Placa **ESP32-CAM** (pinagem do modelo AI-Thinker)
- Programador USB-serial (ou placa base ESP32-CAM-MB) para gravar o firmware
- O LED de flash (GPIO 4) é mantido desligado

## Configuração

As credenciais da rede Wi-Fi não ficam no código. O firmware inclui um arquivo `env.h`, que está no `.gitignore` e precisa ser criado ao lado do `parkiei.cpp` definindo duas constantes:

- `WIFI_NAME`: nome da rede Wi-Fi
- `WIFI_PASS`: senha da rede Wi-Fi

O nome e a senha da rede de contingência (modo ponto de acesso) ficam no próprio `parkiei.cpp`, nas variáveis `apssid` e `appassword`. Troque a senha antes de usar a placa fora de um ambiente de testes.

## Como compilar e gravar

1. Instale a [Arduino IDE](https://www.arduino.cc/en/software) e o pacote de placas **esp32** da Espressif.
2. Abra o `parkiei.cpp` (na Arduino IDE, renomeie para `parkiei.ino` dentro de uma pasta `parkiei/`).
3. Crie o `env.h` com `WIFI_NAME` e `WIFI_PASS`.
4. Selecione a placa **AI Thinker ESP32-CAM**, a porta serial e grave.
5. Abra o monitor serial em **115200 baud** para ver o endereço do painel e acesse-o no navegador.

O painel carrega o TensorFlow.js, o COCO-SSD e o jQuery por CDN, então o navegador precisa de acesso à internet. No modo ponto de acesso (rede própria da placa) a página abre, mas o modelo de IA não carrega sem internet.

## Tecnologias

- C++ com o framework Arduino para ESP32 (`WiFi.h`, `esp_camera.h`)
- Servidor HTTP próprio com `WiFiServer` e leitura manual dos parâmetros da URL
- HTML, CSS e JavaScript embutidos no firmware
- [TensorFlow.js](https://www.tensorflow.org/js) 1.3.1 e [COCO-SSD](https://github.com/tensorflow/tfjs-models/tree/master/coco-ssd) 2.1.0 para a detecção de objetos

---

**Autor:** Jhonathan Henrique · [jhonathanhenrique.com.br](https://jhonathanhenrique.com.br) · [LinkedIn](https://www.linkedin.com/in/jhonathannhenrique/)
