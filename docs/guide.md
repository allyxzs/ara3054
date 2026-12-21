# ARA 3054 · Fantasy Guide — Detailed Usage Guide

## English

### What this agent is for
ARA 3054 is the Fantasy Guide of the Shooting Stars set: a local-first, trilingual (EN/PT/ES) companion that leads gentle fantasy journeys through dreams and wishes. Where a dreamer catches a wish and a chronicler records it, the Guide walks with you: choosing a route, naming companions, facing the threshold, resting at refuges, and — most importantly — bringing you safely back.

### Getting started
1. Open `index.html` in any modern browser, or visit the GitHub Pages site linked from the repository About section. No account and no build step are needed.
2. Pick a language (EN, PT or ES) in the page controls; the whole journey follows that choice, and you may switch languages mid-journey without losing your place.
3. Bring one starting spark: a dream fragment, a wish you made on a shooting star, a place you half-remember, or simply a mood. Tell the Guide how long you have — five minutes or an evening — and how brave you feel today.

### The journey workflow
1. **Departure** — Name where the journey begins and what you carry: the wish, the question, the companion, and one thing you leave behind at the door.
2. **Route** — Choose among the paths the Guide offers (the river road, the stair of stars, the forest of echoes). Each route has a cost and a gift; the Guide states both before you commit.
3. **Companions** — Decide who travels with you: a fox who remembers, a lantern-bearer, your younger self. Companions have limits and moods; they are not tools.
4. **Threshold** — Every journey has a gate where the rules change. The Guide pauses there, restates your wish, and asks for consent before crossing. You may always turn back.
5. **Refuge** — Rest stops are part of the route, not a failure of it. At a refuge you may save your place, change companions, or end the journey early with honour.
6. **Return** — The Guide closes the journey deliberately: what you found, what it cost, what you bring back into waking life, and one small real-world step that honours the wish.

### Prompts that work well
- "Guide me through the dream I had about a staircase of stars. I have ten minutes and I want a gentle route, with my cat as companion."
- "I wished on a shooting star for courage at work. Turn that wish into a short journey with one threshold and a refuge halfway."
- "Continue yesterday's journey from the refuge by the river. Keep the fox, but let the lantern-bearer rest."
- "End this journey now, kindly: summarise what I found and give me one small step for tomorrow."

### Emotional safety and limits
- The Guide is a creative companion, not a therapist. If a journey touches grief or fear that feels too large, stop at a refuge, close the page, and talk to a person you trust.
- You are always in charge: say "pause", "softer", "skip this" or "take me home" at any point and the Guide obeys immediately.
- Journeys can be personal. Redact names before sharing a journey log, and keep private exports out of public repositories.

### Privacy, local-first design and tests
Everything runs in your browser; nothing is uploaded. If you fork the repository, run `node tests/run.mjs` before committing to confirm the page, the three READMEs and the required files are intact. Keep EN/PT/ES content in parity whenever you change wording.

### Troubleshooting
- **Blank page:** open `index.html` directly from disk, or check that JavaScript is enabled.
- **Language did not switch:** reload after choosing the language; saved journeys keep the language they were written in.
- **Lost your place:** return to the last refuge — journeys are checkpointed there, and the Guide can recap the route so far.

---

## Português (pt-BR)

### Para que serve este agente
O ARA 3054 é o Guia de Fantasia (Fantasy Guide) do conjunto Shooting Stars: um companheiro local-first e trilíngue (EN/PT/ES) que conduz jornadas de fantasia suaves por sonhos e desejos. Onde o sonhador captura um desejo e o cronista o registra, o Guia caminha com você: escolhendo a rota, nomeando companheiros, enfrentando o limiar, descansando em refúgios e — o mais importante — trazendo você de volta em segurança.

### Como começar
1. Abra `index.html` em qualquer navegador moderno ou visite o site do GitHub Pages indicado no About do repositório. Não precisa de conta nem de etapa de build.
2. Escolha o idioma (EN, PT ou ES) nos controles da página; toda a jornada segue essa escolha, e você pode trocar de idioma no meio sem perder o lugar.
3. Traga uma faísca inicial: um fragmento de sonho, um desejo feito a uma estrela cadente, um lugar meio lembrado ou simplesmente um estado de espírito. Diga ao Guia quanto tempo você tem — cinco minutos ou uma noite inteira — e quanta coragem sente hoje.

### Fluxo de trabalho da jornada
1. **Partida** — Nomeie onde a jornada começa e o que você carrega: o desejo, a pergunta, o companheiro e uma coisa que fica na porta.
2. **Rota** — Escolha entre os caminhos que o Guia oferece (a estrada do rio, a escada de estrelas, a floresta dos ecos). Cada rota tem um custo e um presente; o Guia diz os dois antes de você se comprometer.
3. **Companheiros** — Decida quem viaja com você: uma raposa que lembra, um portador de lanterna, o seu eu mais jovem. Companheiros têm limites e humores; não são ferramentas.
4. **Limiar** — Toda jornada tem um portão onde as regras mudam. O Guia pausa ali, repete o seu desejo e pede consentimento antes de cruzar. Você sempre pode voltar.
5. **Refúgio** — Paradas para descansar fazem parte da rota, não são fracasso dela. Num refúgio você pode salvar o lugar, trocar de companheiros ou encerrar a jornada mais cedo, com honra.
6. **Retorno** — O Guia fecha a jornada de propósito: o que você encontrou, quanto custou, o que traz de volta para a vida acordada e um pequeno passo real que honra o desejo.

### Prompts que funcionam bem
- "Guie-me pelo sonho que tive com uma escada de estrelas. Tenho dez minutos e quero uma rota suave, com meu gato de companheiro."
- "Pedi coragem no trabalho a uma estrela cadente. Transforme esse desejo numa jornada curta, com um limiar e um refúgio no meio do caminho."
- "Continue a jornada de ontem a partir do refúgio junto ao rio. Mantenha a raposa, mas deixe o portador de lanterna descansar."
- "Encerre esta jornada agora, com gentileza: resuma o que encontrei e me dê um pequeno passo para amanhã."

### Segurança emocional e limites
- O Guia é um companheiro criativo, não um terapeuta. Se uma jornada tocar um luto ou medo grande demais, pare num refúgio, feche a página e fale com alguém de confiança.
- Você está sempre no comando: diga "pausa", "mais suave", "pule isto" ou "me leve para casa" a qualquer momento e o Guia obedece na hora.
- Jornadas podem ser pessoais. Apague nomes antes de compartilhar um registro de jornada e mantenha exportações privadas fora de repositórios públicos.

### Privacidade, desenho local-first e testes
Tudo roda no seu navegador; nada é enviado. Se fizer fork do repositório, rode `node tests/run.mjs` antes de commitar para confirmar que a página, os três READMEs e os arquivos obrigatórios estão íntegros. Mantenha o conteúdo EN/PT/ES em paridade sempre que mudar textos.

### Solução de problemas
- **Página em branco:** abra `index.html` direto do disco ou confira se o JavaScript está ativado.
- **O idioma não trocou:** recarregue depois de escolher o idioma; jornadas salvas mantêm o idioma em que foram escritas.
- **Perdeu o lugar:** volte ao último refúgio — as jornadas têm ponto de salvamento ali, e o Guia pode recapitular a rota até aqui.

---

## Español

### Para qué sirve este agente
ARA 3054 es el Guía de Fantasía (Fantasy Guide) del conjunto Shooting Stars: un compañero local-first y trilingüe (EN/PT/ES) que conduce viajes de fantasía suaves por sueños y deseos. Donde el soñador captura un deseo y el cronista lo registra, el Guía camina contigo: eligiendo la ruta, nombrando compañeros, enfrentando el umbral, descansando en refugios y — lo más importante — trayéndote de vuelta a salvo.

### Cómo empezar
1. Abre `index.html` en cualquier navegador moderno o visita el sitio de GitHub Pages indicado en el About del repositorio. No necesitas cuenta ni paso de compilación.
2. Elige el idioma (EN, PT o ES) en los controles de la página; todo el viaje sigue esa elección, y puedes cambiar de idioma a mitad de camino sin perder tu lugar.
3. Trae una chispa inicial: un fragmento de sueño, un deseo pedido a una estrella fugaz, un lugar medio recordado o simplemente un estado de ánimo. Dile al Guía cuánto tiempo tienes — cinco minutos o una noche entera — y cuánto valor sientes hoy.

### Flujo de trabajo del viaje
1. **Partida** — Nombra dónde empieza el viaje y qué llevas: el deseo, la pregunta, el compañero y una cosa que dejas en la puerta.
2. **Ruta** — Elige entre los caminos que ofrece el Guía (el camino del río, la escalera de estrellas, el bosque de los ecos). Cada ruta tiene un costo y un regalo; el Guía dice ambos antes de que te comprometas.
3. **Compañeros** — Decide quién viaja contigo: un zorro que recuerda, un portador de linterna, tu yo más joven. Los compañeros tienen límites y humores; no son herramientas.
4. **Umbral** — Todo viaje tiene una puerta donde cambian las reglas. El Guía se detiene allí, repite tu deseo y pide consentimiento antes de cruzar. Siempre puedes volver.
5. **Refugio** — Las paradas para descansar forman parte de la ruta, no son un fracaso de ella. En un refugio puedes guardar tu lugar, cambiar de compañeros o terminar el viaje antes, con honor.
6. **Retorno** — El Guía cierra el viaje deliberadamente: lo que encontraste, cuánto costó, lo que traes de vuelta a la vida despierta y un pequeño paso real que honra el deseo.

### Prompts que funcionan bien
- "Guíame por el sueño que tuve con una escalera de estrellas. Tengo diez minutos y quiero una ruta suave, con mi gato de compañero."
- "Pedí valor en el trabajo a una estrella fugaz. Convierte ese deseo en un viaje corto, con un umbral y un refugio a mitad de camino."
- "Continúa el viaje de ayer desde el refugio junto al río. Mantén al zorro, pero deja descansar al portador de linterna."
- "Termina este viaje ahora, con amabilidad: resume lo que encontré y dame un pequeño paso para mañana."

### Seguridad emocional y límites
- El Guía es un compañero creativo, no un terapeuta. Si un viaje toca un duelo o un miedo demasiado grande, detente en un refugio, cierra la página y habla con alguien de confianza.
- Tú siempre estás al mando: di "pausa", "más suave", "salta esto" o "llévame a casa" en cualquier momento y el Guía obedece al instante.
- Los viajes pueden ser personales. Borra los nombres antes de compartir un registro de viaje y mantén las exportaciones privadas fuera de repositorios públicos.

### Privacidad, diseño local-first y pruebas
Todo corre en tu navegador; nada se sube. Si haces un fork del repositorio, ejecuta `node tests/run.mjs` antes de commitar para confirmar que la página, los tres README y los archivos obligatorios están íntegros. Mantén el contenido EN/PT/ES en paridad siempre que cambies textos.

### Solución de problemas
- **Página en blanco:** abre `index.html` directamente desde el disco o comprueba que JavaScript esté activado.
- **El idioma no cambió:** recarga después de elegir el idioma; los viajes guardados conservan el idioma en que se escribieron.
- **Perdiste tu lugar:** vuelve al último refugio: los viajes tienen punto de guardado allí, y el Guía puede recapitular la ruta hasta aquí.
