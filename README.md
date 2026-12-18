# NitroPlay — Otimizador de jogos via Shizuku

App Android (Kotlin + Jetpack Compose) que usa o **Shizuku** para rodar comandos no nível do `adb shell` e preparar o celular para jogar.

## O que ele faz (de verdade)

| Recurso | Comando por trás |
|---|---|
| Modo de jogo (Desempenho/Padrão/Bateria) por app — Android 12+ | `cmd game set --mode performance <pacote>` |
| Compilar o app (abre/carrega mais rápido) | `cmd package compile -m speed-profile -f <pacote>` |
| Liberar RAM | `am kill-all` |
| Limpeza profunda (com lista de protegidos) | `am force-stop <pacote>` |
| Limpar caches | `pm trim-caches 999G` |
| Animações rápidas | `settings put global *_scale 0.5` |
| Forçar taxa de atualização alta | `settings put system min/peak_refresh_rate` |
| Desempenho fixo | `cmd power set-fixed-performance-mode-enabled true` |
| Não perturbar durante o jogo | `cmd notification set_dnd priority` |
| Desligar economia de bateria | `settings put global low_power 0` |
| Reverter tudo | restaura os valores acima |

> **Honestidade:** não existe app que "dobra o FPS". O ganho real vem de mais RAM livre, menos processos
> competindo, jogo priorizado pelo Android e tela na taxa máxima. Alguns comandos variam por fabricante
> (Samsung/Xiaomi podem ignorar a taxa de atualização, por exemplo). O histórico na aba **Sistema** mostra
> o que funcionou e o que falhou no seu aparelho.

---

## PARTE 1 — Preparar o celular (Shizuku)

1. Instale o **Shizuku** (Play Store ou https://github.com/RikkaApps/Shizuku/releases).
2. Ative as **Opções do desenvolvedor**: Configurações → Sobre o telefone → toque 7x em "Número da versão".
3. Em Opções do desenvolvedor, ligue **Depuração sem fio** (precisa estar no Wi-Fi).
4. Abra o Shizuku → **Iniciar via Depuração sem fio** → siga o pareamento (código de 6 dígitos na notificação).
5. Quando aparecer "Shizuku está em execução", está pronto.
   - Se reiniciar o celular, repita o passo 4 (sem root, o Shizuku não inicia sozinho).

## PARTE 2 — Gerar o APK (escolha UM caminho)

### Caminho A — Só com o celular, via GitHub (recomendado, grátis)
1. Crie uma conta em https://github.com e um repositório **novo e vazio** (ex.: `NitroPlay`).
2. Envie TODOS os arquivos deste projeto (inclusive a pasta oculta `.github`). Pelo site: *Add file → Upload files*
   (se o celular não deixar subir pastas ocultas, use o app **GitHub Mobile** ou o modo "Desktop site" do navegador).
3. Aba **Actions** → workflow **Build APK** → **Run workflow** (ou ele roda sozinho no primeiro envio).
4. Espere ~5 min (bolinha verde) → abra a execução → baixe **NitroPlay-APK** em *Artifacts* (vem em .zip).
5. Extraia o zip, toque no `.apk` e permita "Instalar de fontes desconhecidas".

### Caminho B — Android Studio (PC)
1. Instale o Android Studio (versão recente).
2. *File → Open* e escolha a pasta `NitroPlay`. Aguarde o Gradle sincronizar.
3. Conecte o celular (depuração USB) e clique em ▶ **Run**, ou
   *Build → Build Bundle(s)/APK(s) → Build APK(s)* e pegue em `app/build/outputs/apk/debug/`.

### Caminho C — Linha de comando
```
./gradlew assembleDebug        # APK: app/build/outputs/apk/debug/app-debug.apk
./gradlew assembleRelease      # APK assinado com a chave de debug (uso pessoal)
```
Requer JDK 17 e Android SDK (ANDROID_HOME).

## PARTE 3 — Usar o app

1. Abra o NitroPlay → aba **Sistema** → toque em **Autorizar NitroPlay** e aceite o pedido do Shizuku.
2. O chip no topo deve ficar verde: **Shizuku conectado**.
3. Aba **Ferramentas**: escolha o que o boost deve fazer.
4. Aba **Jogos**: seus jogos aparecem sozinhos; use a ⭐ para adicionar outros apps.
   Toque no jogo → **Jogar com boost**.
5. Terminou de jogar? Ferramentas → **Reverter tudo ao normal**.

Dicas: rode **Compilar (speed-profile)** uma vez por jogo; use **Limpeza profunda** só se proteger antes
os apps importantes (apps fechados à força ficam sem notificações até serem abertos de novo).

## Estrutura

```
app/src/main/
  aidl/.../IUserService.aidl        # ponte para o processo do Shizuku
  java/com/nitroplay/app/
    shizuku/ShizukuManager.kt       # estado, permissão, execução de comandos
    shizuku/UserService.kt          # roda como shell (uid 2000)
    Optimizer.kt                    # todos os comandos de otimização
    MainViewModel.kt                # lógica, estatísticas, perfis de boost
    ui/*.kt                         # Tema, componentes e telas (Compose)
```

## Ideias para evoluir
Overlay com FPS/temperatura, tile nas Configurações rápidas, boost automático ao abrir um jogo
(UsageStats + serviço), perfis por jogo, widget na tela inicial.

## Solução de problemas
- **"Shizuku parado"**: reinicie o serviço no app Shizuku (passo 4 da Parte 1).
- **Pede permissão e nada acontece**: abra o Shizuku → *Apps autorizados* → ative o NitroPlay.
- **Algum passo aparece em vermelho no histórico**: seu Android/fabricante não suporta aquele comando; desligue-o em Ferramentas.
- **Build falhou no GitHub**: abra a execução com ❌, copie o erro e me mande que eu corrijo.
