# CS2 Lab

Aplicativo para Windows que **diagnostica travadas (stuttering) no CS2** e aplica tweaks reversíveis de sistema e de NVIDIA. Funciona em qualquer PC: identifica o seu hardware, monitora o jogo em tempo real e aponta o que pode estar causando o problema.

Feito por [-LaranjaAzul](https://www.youtube.com/@laranjaazul532).

> ⚠️ Tweaks alteram configurações do Windows (registro, bcdedit, powercfg, serviços). Cada mudança fica no **Histórico** com botão **Desfazer**, mas use por sua conta e risco. Nenhum tweak é garantia de melhora: o app mostra o estado atual e você testa o resultado.

## Recursos

| Aba | O que faz |
|---|---|
| **Painel ao vivo** | CPU, DPC/interrupções, memória, disco, GPU e FPS lento do CS2 em tempo real. Marca travadas sozinho ou por tecla (padrão F8). |
| **Travadas** | Linha do tempo das travadas com os processos e causas prováveis de cada uma. |
| **Achados** | Resumo das conclusões automáticas, por gravidade. |
| **Console do CS2** | Lê o `console.log` do jogo (quadros lentos, avisos). |
| **Tweaks** | ~80 ajustes em 10 categorias (jogos, GPU, energia, serviços, privacidade, atualização, notificações, entrada, interface, som), com ligar/desligar, resumo e **histórico com desfazer**. |
| **NVIDIA** | Estado da GPU, travar/liberar clock, limpar cache de shaders e 4 itens do perfil do `cs2.exe` controlados via NVAPI. Some se o PC não tiver GPU NVIDIA. |
| **Hardware** | Identifica CPU, RAM (canal/velocidade/XMP), GPU, placa-mãe, BIOS, discos, monitores e áudio, com observações automáticas. |
| **Sistema** | Análise detalhada (HAGS, Game DVR, HVCI, energia, inicialização, eventos de erro…). |
| **Relatório** | Gera `.txt` + `.csv` na pasta `CS2Lab-Relatorios` para compartilhar. |

## Usar

1. Baixe o `CS2Lab.exe` em **Releases** (ou compile, veja abaixo).
2. Execute. O app pede permissão de administrador (necessária para ler contadores e aplicar tweaks).
3. Deixe aberto durante a partida e use a tecla de marcação quando travar.

Requisitos: Windows 10/11 64 bits. A janela usa o **WebView2 Runtime** (já vem com o Windows 11 e com o Edge). Se ele não existir, o app abre automaticamente em modo janela do Edge/Chrome. Para forçar esse modo: `CS2Lab.exe -browser`.

### Problemas

Ao clicar no X da janela, o app apenas **minimiza**; para encerrar de verdade use o botão **⏻ FECHAR APLICAÇÃO**. O app pede permissão de administrador ao abrir e roda com prioridade baixa ("Modo leve") para não competir com o jogo.

O app grava logs em `%TEMP%\cs2lab.log` (erros do programa) e `%TEMP%\cs2lab-webview.log` (janela nativa). Anexe-os ao abrir uma issue.

## Compilar

Requer [Go](https://go.dev/dl) 1.21+. Não há dependências externas.

```powershell
# Windows (PowerShell)
./build.ps1
```
```sh
# Linux / macOS
./build.sh
```
Ou manualmente:
```sh
GOOS=windows GOARCH=amd64 CGO_ENABLED=0 go build -trimpath -ldflags "-s -w -H windowsgui" -o CS2Lab.exe .
```

O workflow `.github/workflows/build.yml` compila no GitHub Actions a cada push e publica o `.exe` em uma Release quando você cria uma tag `v*` (ex.: `git tag v3.1 && git push --tags`). Ícone e informações de versão do `.exe` vêm de `winres/` via [go-winres](https://github.com/tc-hib/go-winres) (opcional).

### Testar a interface fora do Windows

```sh
go run . -headless   # imprime a URL; usa dados simulados
```

## Estrutura

```
main.go              lógica, análise, relatórios, API HTTP local
plat_windows.go      coleta no Windows (PDH, processos, GPU, admin, janela)
plat_other.go        versão simulada (testes em Linux/macOS)
webview_windows.go   janela nativa via WebView2 (COM direto, sem dependências)
hardware.go, ps/hardware.ps1   identificação do hardware
sys.go, ps/sistema.ps1         relatório de sistema
tweaks*.go           lista, motor e histórico de tweaks
nvidia*.go, nvdrs_windows.go   aba NVIDIA (nvidia-smi e NVAPI)
ui/index.html        interface (embutida no .exe com go:embed)
```

### Adicionar um tweak

Copie um item de `tweaks` em `tweaks.go` e ajuste `ID`, `Cat`, `Name`, `Desc` e `Ops` (tipos `reg`, `bcd`, `pwr`, `svc`). Informe o valor ligado e o padrão para o botão e o desfazer funcionarem.

## Privacidade

Tudo roda localmente. O app abre um servidor em `127.0.0.1` (porta aleatória), não envia dados para a internet e só abre links externos (canal do autor) no navegador padrão.

## Licença

[MIT](LICENSE)
