| data | o que quebrou | menor correção | prompt \| infra |
|---|---|---|---|
| 16/12/2026 | rodada de teste (`VALIDAR=1`) no sábado ou domingo publicaria o vídeo longo no YouTube: só o curto recebia o `SEM_YT` (achado na revisão do playbook do imobviral) | `auto/rodar.sh`: `VALIDAR` passa `SEM_YT=1` também ao `longo.sh` | infra |
| 2026-11-28 | curto reprovado por passar de 420 palavras em 25 e 28/11, sem vídeo no dia: 19 falas × ~23 palavras não cabem em 400, e a correção só dizia "passou" | pedido de 280 a 350 palavras e até 18 por fala; ao estourar, a correção mostra as falas mais longas e tira o último assunto (aceita 4) | prompt |
| 16/11/2026 | diário barrado com 14 falsas divergências de citações por \n literal devolvido no JSON | normalizar escapes só no base.md e manter o portão factual; 24 citações reais passaram após corrigir | infra |
| 27/10/2026 | versão com foto reprovada na conferência da voz: sigla falada ("cê bê ésse") × sigla do Whisper ("CBS") e "R$" em fala curta (82–85% < 85%) | `motor/narrar.py` normaliza as siglas do contábil dos dois lados; f1 alongada | prompt + infra |
| 27/10/2026 | avatar da 1ª edição recusado pelo HeyGen ("plan does not support 1080p") depois de ~1 h na fila | nenhuma no código (plano não se troca); versão com foto ao bot; timer 10:00 tenta de novo | infra |
