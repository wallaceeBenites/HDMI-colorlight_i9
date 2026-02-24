# Colorlight i9 HDMI Demo using LiteX

Projeto desenvolvido durante a 3ª fase da EmbarcaTech com o objetivo de habilitar e validar a saída HDMI na FPGA **Colorlight i9** utilizando o framework **LiteX**.

## 📌 Objetivo

Criar um SoC LiteX com suporte a vídeo e validar:

- inicialização do sistema via HDMI
- terminal LiteX exibido no monitor
- escrita de pixels através do framebuffer

---

## 🧩 Hardware utilizado

- FPGA Colorlight i9 (ECP5)
- Cabo HDMI
- Conversor USB-UART (ttyACM)
- Monitor HDMI

---

## 🛠️ Ferramentas utilizadas

- LiteX
- litex-boards
- Yosys
- nextpnr
- openFPGALoader
- Python 3

---

## 📂 Arquivo principal

colorlight_i9.py

Script baseado no `colorlight_i5.py`, adaptado para o projeto.

---

## ⚙️ Build do projeto

Entre na pasta dos targets:

```bash
cd ~/eda/litex/litex-boards/litex_boards/targets
source ~/eda/litex/litex_env/bin/activate
```
Compile o projeto:
```bash
python3 colorlight_i9.py \
  --board i9 \
  --revision 7.2 \
  --build \
  --with-video-framebuffer
```
🚀 Gravar na FPGA
```bash
python3 colorlight_i9.py \
  --board i9 \
  --revision 7.2 \
  --build \
  --load \
  --with-video-framebuffer \
  --load-openfpgaloader \
  --openfpgaloader-path ~/eda/oss-cad-suite/bin/openFPGALoader \
  --openfpgaloader-sudo
  ```
  🖥️ Abrir terminal LiteX
  ```bash
  cd ~/eda/litex
source litex_env/bin/activate
litex_term /dev/ttyACM0
```
🎨 Teste do framebuffer

Exemplo de escrita simples:
  ```bash
  mem_write 0x40c00000 0x00FF0000 32 4
  ```

