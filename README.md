# Cipó de Rede

Jogo de plataforma em que um técnico de T.I. se balança em cabos de rede presos nas eletrocalhas, como um cipó, para fechar chamados antes do SLA estourar.

O jogo inteiro está em um único arquivo: [`www/index.html`](www/index.html). Não precisa de build para rodar no navegador.

## Como jogar

| Ação | Celular | Teclado |
| --- | --- | --- |
| Andar | ◀ ▶ | ← → ou A D |
| Pular | Pular | ↑, W ou espaço |
| Cabo (segure para se pendurar) | Cabo | X, J ou Shift |
| Atirar RJ45 | RJ45 | Z, F ou C |
| Pausa | II | P ou Esc |

- **Cabo:** perto de um gancho, segure Cabo. Solte para se lançar; pular pendurado dá impulso.
- **SLA:** cada chamado tem prazo. Café dá tempo extra. SLA estourado custa uma vida.
- **Crimpador:** atira RJ45. Remove vírus, desconecta impressoras e resolve usuários de longe.
- **Fila de chamados:** depois de cada chamado você escolhe o próximo. Prioridade alta paga mais, mas tem SLA menor e mais perigos. Às vezes o chamado é reaberto.
- **Almoxarifado:** gaste créditos em cabo Cat6 longo, crimpador duplo, tênis antiderrapante, garrafa térmica, testador de cabo (revela ganchos ocultos), abraçadeiras, kit de primeiros socorros e caixas de RJ45.
- **Expedientes:** queda de energia (lanterna e placas de saída), plantão noturno (segurança pede crachá), almoxarifado, estacionamento e telhado com vento.
- **Técnicos:** técnico de suporte, estagiário, veterano e analista de redes, cada um com atributos próprios.
- **Chefões a cada 3 chamados:** Márcia da recepção, ransomware, multifuncional possuída, switch em loop, diretor com urgência, impressora 3D descontrolada e nobreak apitando.
- **Conquistas, ranking e relatório de expediente:** ficam salvos no próprio aparelho.

## Rodar no computador

Abra `www/index.html` no navegador, ou sirva a pasta:

```bash
npm run serve   # http://localhost:8080
```

## App Android (APK)

O workflow [`.github/workflows/android.yml`](.github/workflows/android.yml) gera o APK com Capacitor a cada push na `main`.

1. Abra a aba **Actions** do repositório e entre na última execução de **APK Android**.
2. Baixe o artefato **Cipo-de-Rede-apk** (vem em `.zip`; dentro está o `.apk`).
3. No Android, abra o `.apk` e permita instalar de fontes desconhecidas quando o sistema pedir.

Para gerar uma versão com o APK anexado numa release, crie uma tag:

```bash
git tag v1.0.0 && git push origin v1.0.0
```

O APK é de depuração (assinado com a chave de debug), próprio para instalar no seu aparelho. Para publicar na Play Store é preciso gerar um build de release assinado com a sua chave.

Para compilar localmente (precisa de Node 24, JDK 21 e Android SDK):

```bash
npm ci
npm run android:prepare
npm run android:build   # android/app/build/outputs/apk/debug/app-debug.apk
```

## Site (opcional)

O workflow [`.github/workflows/pages.yml`](.github/workflows/pages.yml) publica a pasta `www` no GitHub Pages. Ative em **Settings > Pages > Source: GitHub Actions** e rode o workflow manualmente. Pelo site o jogo pode ser instalado na tela inicial (PWA) e funciona offline depois da primeira visita.

## Estrutura

```
www/            jogo (index.html), manifest, service worker e ícones
assets/         ícone e splash usados para gerar os recursos do Android
capacitor.config.json
.github/workflows/
```
