# Sinaleiro — Painel de Sinais (PWA)

App de sinais de análise técnica para Cripto (Binance), Forex (Twelve Data) e B3 (brapi.dev).

## Recursos
- 5 indicadores em confluência: RSI, EMA 9/21, MACD, Bollinger, Estocástico
- Medidor COMPRA / VENDA / NEUTRO com força do sinal
- Backtest por estratégia (taxa de acerto no histórico)
- Histórico de sinais ao vivo com resultado (acerto/erro) e placar acumulado
- Alerta sonoro (🔊) e notificação do sistema (🔔) em sinal forte
- Filtro de sessão (🕐): só alerta/loga no pregão da B3 ou nas sessões fortes do forex
- Tudo salvo no navegador (modo, par, chaves, som, histórico)

## Publicar no GitHub Pages
1. Suba TODOS os arquivos na raiz de um repositório.
2. Settings > Pages > Source: branch `main`, pasta `/root`. Salve.
3. Acesse `https://SEU_USUARIO.github.io/REPO/`.

## Instalar / APK
- Celular: abra o link e "Adicionar à tela inicial".
- APK: cole a URL no https://www.pwabuilder.com → Android.

## Notificações — leia isto
As notificações (🔔) e o filtro de sessão funcionam enquanto o app está **aberto ou em segundo plano** (rodando). Se o sistema encerrar o app, elas param.
Para receber alerta com o app **totalmente fechado**, é preciso um servidor de push (Web Push + VAPID, ou Firebase Cloud Messaging) — o GitHub Pages é estático e não envia push sozinho. Dá pra montar com um servidor pequeno/grátis depois, se quiser.

## Chaves (opcional)
- Forex: chave grátis em twelvedata.com.
- B3 (tickers além de PETR4/VALE3/ITUB4/MGLU3): token grátis em brapi.dev.
As chaves ficam salvas só no seu navegador (localStorage), nunca saem do dispositivo.

## Horários de sessão usados
- B3: seg–sex, 10h–17h (horário de Brasília).
- Forex: dom 22h UTC a sex 22h UTC; janela forte Londres+NY (~7h–21h UTC).
- Cripto: 24/7.

## Arquivos
- index.html — app completo
- manifest.json, sw.js — PWA (instalável, abre offline o shell)
- icon-*.png — ícones
