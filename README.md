# Leitor de IR

Leitor rápido e livre de impulse responses (IR) em WAV. Processamento
100% local: nenhum arquivo é enviado para servidor algum.

## Como usar

- **Windows:** execute `LeitorIR.exe` (portátil, sem instalação). Ele abre o
  navegador numa página local (`127.0.0.1`); feche a janela do programa para
  encerrar. Como o executável não é assinado, o Windows SmartScreen pode
  avisar na primeira vez ("Mais informações" → "Executar assim mesmo").
- **Qualquer sistema / online:** abra `index.html` no navegador, ou use a
  versão GitHub Pages (mesmo arquivo, sem build).

Arraste 1 ou 2 arquivos `.wav` para a página. O segundo vira comparação (B).

## O que mostra

- Sample rate, formato (PCM 16/24/32, float 32/64), canais, amostras, duração
- Pico (dBFS) e posição do pico (amostras/ms — latência do IR)
- RMS, DC offset, silêncio inicial/final (−60 dB)
- Última amostra e RMS da cauda; alerta de truncamento provável e fade provável
- Forma de onda com zoom (roda do mouse), deslocamento (arrastar) e reset
  (duplo clique); marcador do pico
- Resposta em frequência (magnitude dB × Hz, eixo log, suavização 1/12 oitava)
- Comparação de 2 IRs sobrepostos, com opção de normalizar o pico
- Exportação de relatório TXT/CSV e imagem PNG

## GitHub Pages

A pasta `github-pages/` contém `index.html`, `README.md` e `LICENSE` prontos:
crie um repositório público, suba esses arquivos na raiz e ative
**Settings → Pages → Deploy from a branch → main / (root)**.
A página roda inteira no navegador do visitante; o IR nunca sai da máquina dele.

## Código-fonte

`src/main.go` (Go, sem dependências) embute o `index.html` e serve em
`127.0.0.1`. Recompilar para Windows:

```
cd src && GOOS=windows GOARCH=amd64 CGO_ENABLED=0 go build -o ../LeitorIR.exe .
```

## Licença

MIT — ver `LICENSE`.
