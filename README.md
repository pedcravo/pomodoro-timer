# Pomodoro Timer no Terminal (Linux)

Guia completo para instalar e configurar um timer Pomodoro direto no terminal, baseado no [gist original de bashbunni](https://gist.github.com/bashbunni/3880e4194e3f800c4c494de286ebc1d7), adaptado para **bash** e com melhorias (pausa longa, notificações, ciclos automáticos).

Sem interface gráfica: é um contador regressivo no terminal com aviso sonoro (som de sino) e notificação visual quando o tempo acaba.

---

## Como funciona

- Usa a ferramenta [`timer`](https://github.com/caarlos0/timer) (CLI em Go) para fazer a contagem regressiva com barra de progresso.
- Usa `paplay` (do pacote `pulseaudio-utils`) para tocar um som de sino do sistema quando a sessão termina.
- Usa `notify-send` (do pacote `libnotify-bin`) para mostrar uma notificação visual.
- Usa `lolcat` só para colorir o texto impresso no terminal (cosmético).
- Tudo é implementado como funções e aliases no `~/.bashrc`.

> **Nota:** este script não depende mais de `speech-dispatcher`/`spd-say`. O aviso de fim de sessão agora é só som de sino + notificação visual.

Comandos disponíveis depois de instalado:

| Comando | O que faz |
|---|---|
| `wo` | Inicia um timer de trabalho (padrão: 25 min) |
| `br` | Inicia um timer de pausa curta (padrão: 5 min) |
| `lbr` | Inicia um timer de pausa longa (padrão: 15 min) |
| `doro` | Roda 2 ciclos completos de work+break automaticamente |
| `doro N` | Roda N ciclos; a cada 4º ciclo, faz pausa longa em vez de curta |
| `cp_pomo <fase> <minutos>` | Muda a duração de uma fase (work/break/long_break) na sessão atual |

---

## Pré-requisitos

- Distro baseada em Debian/Ubuntu (usa `apt`). Em outras distros, troque os comandos de instalação pelo gerenciador de pacotes equivalente.
- Shell **bash** (o script usa arrays associativos com a sintaxe do bash; para zsh a sintaxe do dicionário muda).
- [Go](https://go.dev/dl/) instalado (para compilar o `timer` a partir do fonte). Caso não tenha Go instalado, veja a seção [Instalando o Go](#instalando-o-go-caso-necessário) abaixo.

---

## 1. Instalar as dependências

```bash
# lolcat (colorir texto no terminal)
sudo apt install lolcat

# pulseaudio-utils (fornece o comando paplay, usado para tocar o som de aviso)
sudo apt install pulseaudio-utils

# libnotify-bin (fornece o comando notify-send, para notificações visuais)
sudo apt install libnotify-bin
```

Teste se cada uma funcionou:

```bash
paplay /usr/share/sounds/freedesktop/stereo/bell.oga
notify-send "teste" "funcionando"
```

> O arquivo de som `bell.oga` faz parte do pacote `sound-theme-freedesktop`, que já vem instalado por padrão na maioria das distros Ubuntu/Debian. Se o `paplay` não encontrar o arquivo, confirme com `ls /usr/share/sounds/freedesktop/stereo/` ou instale o pacote com `sudo apt install sound-theme-freedesktop`.

---

## 2. Instalar o `timer` (caarlos0)

Existem duas formas: pelo repositório apt do autor, ou compilando do fonte com Go. A forma via repositório apt é mais simples, mas depende da disponibilidade do repositório de terceiros; compilar do fonte é mais garantido.

### Opção A — via repositório apt

```bash
echo 'deb [trusted=yes] https://repo.caarlos0.dev/apt/ /' | sudo tee /etc/apt/sources.list.d/caarlos0.list
sudo apt update
sudo apt install timer
```

### Opção B — compilando do fonte (recomendado se a opção A falhar)

```bash
cd ~
git clone https://github.com/caarlos0/timer.git
cd timer
go build -o timer
sudo mv timer /usr/local/bin/
cd ~
rm -rf ~/timer
```

O `go build` vai baixar as dependências do projeto automaticamente (pode levar alguns segundos).

### Confirmar instalação

```bash
timer --help
```

Deve mostrar a mensagem de ajuda do `timer` (algo como *"timer is like sleep, but with progress report"*).

---

## Instalando o Go (caso necessário)

Se o comando `go version` não funcionar, instale o Go manualmente:

```bash
cd ~
curl -LO https://go.dev/dl/go1.26.4.linux-amd64.tar.gz
sudo rm -rf /usr/local/go
sudo tar -C /usr/local -xzf go1.26.4.linux-amd64.tar.gz
rm go1.26.4.linux-amd64.tar.gz

echo 'export PATH=/usr/local/go/bin:$PATH' >> ~/.bashrc
source ~/.bashrc

go version
```

> Verifique sempre a [página oficial de downloads do Go](https://go.dev/dl/) para pegar a versão mais recente — o número da versão no comando `curl` acima pode estar desatualizado.

Se `which -a go` mostrar mais de um caminho (por exemplo, um `go` antigo instalado via `apt` e outro em `/usr/local/go/bin`), remova o pacote antigo do apt para evitar conflito:

```bash
sudo apt remove golang-go
```

---

## 3. Adicionar as funções ao `.bashrc`

Abra o arquivo de configuração do bash:

```bash
nano ~/.bashrc
```

Cole o bloco abaixo no final do arquivo:

```bash
# ============================================
# Pomodoro Timer — work/break/long-break
# Requer: timer (caarlos0), lolcat, libnotify-bin, pulseaudio-utils (paplay)
# ============================================

declare -A pomo_options
pomo_options["work"]="25"
pomo_options["break"]="5"
pomo_options["long_break"]="15"

BELL_SOUND="/usr/share/sounds/freedesktop/stereo/bell.oga"

play_bell () {
  paplay "$BELL_SOUND" 2>/dev/null
}

pomodoro () {
  if [ -n "$1" ] && [ -n "${pomo_options[$1]}" ]; then
    val=$1
    echo "$val" | lolcat
    timer "${pomo_options[$val]}m"
    local status=$?
    if [ "$status" -eq 0 ]; then
      play_bell
      notify-send --app-name="Pomodoro 🍅" "'$val' session done 🍅"
    fi
    return $status
  else
    echo "Uso: pomodoro <work|break|long_break>"
    return 1
  fi
}

cycle_work_break () {
  local loops=${1:-2}   # padrão: 2 ciclos se não passar nada
  for i in $(seq 1 "$loops"); do
    echo "Ciclo $i de $loops" | lolcat

    pomodoro 'work'      || { echo "Pomodoro interrompido."; return 1; }

    if (( i % 4 == 0 )); then
      echo "Hora da pausa longa!" | lolcat
      pomodoro 'long_break' || { echo "Pomodoro interrompido."; return 1; }
    else
      pomodoro 'break'    || { echo "Pomodoro interrompido."; return 1; }
    fi
  done
  play_bell
  notify-send --app-name="Pomodoro 🍅" "Todos os ciclos concluídos 🎉"
}

change_pomo () {
  if [ -n "$1" ] && [ -n "$2" ]; then
    pomo_options["$1"]="$2"
    echo "Tempo de '$1' alterado para $2 minutos"
  else
    echo "Uso: change_pomo <work|break|long_break> <minutos>"
  fi
}

alias wo="pomodoro work"
alias br="pomodoro break"
alias lbr="pomodoro long_break"
alias doro="cycle_work_break"
alias cp_pomo="change_pomo"
```

> **Nota:** o alias de `change_pomo` é `cp_pomo`, e não `cp`, propositalmente — `cp` já é o comando padrão do Linux para copiar arquivos, e sobrescrevê-lo é uma armadilha clássica.

Salve e feche (`Ctrl+O`, `Enter`, `Ctrl+X` no nano) e recarregue o `.bashrc`:

```bash
source ~/.bashrc
```

---

## 4. Usando o timer

```bash
wo           # timer de trabalho (25 min por padrão)
br           # timer de pausa curta (5 min por padrão)
lbr          # timer de pausa longa (15 min por padrão)

doro         # roda 2 ciclos completos (work + break) automaticamente
doro 4       # roda 4 ciclos; no 4º ciclo, faz pausa longa em vez de curta

cp_pomo work 30      # muda a duração do work para 30 min (só na sessão atual do terminal)
cp_pomo break 5      # muda a pausa curta para 5 min
```

Quando o tempo termina:
- Toca um som de sino (`bell.oga`) via `paplay`.
- `notify-send` mostra uma notificação visual no sistema.

Para interromper um timer no meio, use `Ctrl+C`. Isso faz o `pomodoro()` retornar código de erro, o que interrompe o `cycle_work_break` (não segue automaticamente para o próximo ciclo).

Para testar rapidamente sem esperar os minutos completos, mude a duração antes:

```bash
cp_pomo work 1
wo
```

---

## 5. Tornando mudanças permanentes

As mudanças feitas com `cp_pomo` valem só para a sessão atual do terminal. Para tornar uma duração permanente, edite diretamente os valores no `~/.bashrc`:

```bash
pomo_options["work"]="25"
pomo_options["break"]="5"
pomo_options["long_break"]="15"
```

Depois, rode `source ~/.bashrc` novamente.

---

## Troubleshooting

**`paplay: command not found`**
Instale o pacote `pulseaudio-utils` (`sudo apt install pulseaudio-utils`).

**Som de sino não toca (`paplay` roda mas não sai som)**
Confirme se o arquivo existe:
```bash
ls /usr/share/sounds/freedesktop/stereo/bell.oga
```
Se não existir, instale o pacote que fornece os sons padrão do freedesktop:
```bash
sudo apt install sound-theme-freedesktop
```
Você também pode trocar o som apontando a variável `BELL_SOUND` para outro arquivo `.oga`/`.wav` de sua preferência.

**`notify-send: command not found`**
Instale o `libnotify-bin` (`sudo apt install libnotify-bin`).

**`timer: command not found` após compilar do fonte**
Verifique se o binário foi movido corretamente para um diretório no `PATH`:
```bash
which timer
echo $PATH
```
Se necessário, mova novamente: `sudo mv ~/timer/timer /usr/local/bin/`.

**Erro ao compilar com `go build` (dependências não baixam)**
Verifique conexão de rede e se o `GOPROXY` está configurado corretamente (`go env GOPROXY`). Na maioria dos casos o padrão já funciona.

**Timer não toca som nem mostra notificação**
Certifique-se de que o timer terminou normalmente (código de saída 0) e não foi interrompido com `Ctrl+C` — o aviso só dispara em conclusão bem-sucedida.

**Usa zsh em vez de bash**
A sintaxe de array associativo do bash (`declare -A` com `pomo_options["work"]="45"`) é ligeiramente diferente da usada no gist original em zsh. Para zsh, use a sintaxe original do gist (`declare -A pomo_options=( [work]=45 [break]=10 )`) e coloque o bloco no `~/.zshrc` em vez do `~/.bashrc`.

---

## Referências

- Gist original: https://gist.github.com/bashbunni/3880e4194e3f800c4c494de286ebc1d7
- Ferramenta `timer`: https://github.com/caarlos0/timer
- Download do Go: https://go.dev/dl/
