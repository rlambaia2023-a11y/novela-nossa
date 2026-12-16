# Novela Nossa — instruções para o Claude Code

Estúdio de criação de novelas originais em pt-BR, capítulo a capítulo com escolha de quem cria. Sem catálogo de vídeos de terceiros. Crédito no rodapé: Harrison e SJ. Dono: Harrison Costa. Comunicação e interface sempre em português (pt-BR).

## Stack e onde fica cada coisa

- Node sem dependências externas: `server.mjs` (SQLite experimental), frontend em `public/`, dados em `data/`, piloto em `dorama-piloto/`.
- No ar na Railway: novela-nossa-production.up.railway.app.
- Comandos: `npm start`, `npm test`.

## Regras que não mudam

- **IA do produto é só Gemini** (Google), nunca OpenAI. Nunca cole chave, senha ou token no código ou no chat; credencial só em variável de ambiente ou no cofre seguro.
- Comunicação e interface sempre em português (pt-BR), tom natural, sem emojis decorativos.
- Nada de nova exposição pública (link, túnel, funnel), gasto ou serviço pago sem aprovação do Harrison.
- Conteúdo original do estúdio; nada de vídeo ou texto de terceiros sem direito de uso.
- Cada capítulo termina com gancho, conforme o desenho do produto no README.
## Como trabalhar gastando pouco crédito

- Uma tarefa por sessão, descrita em uma frase. Terminou, encerre a sessão; assunto novo, sessão nova.
- Antes de executar mudança grande, apresente o plano curto e espere aprovação.
- Leia só os arquivos da tarefa. Não varra o repositório inteiro para se localizar; se não souber onde algo fica, pergunte ou use busca pontual por nome.
- Não releia arquivo que já está no contexto da sessão.
- Implemente e teste na mesma tarefa, com o comando indicado acima quando houver.
- Commit pequeno e descritivo ao fim de cada tarefa aprovada, em português.
- Se algo falhar duas vezes do mesmo jeito, pare e relate o erro em vez de insistir em tentativas caras.

## Estado em 16/12/2026

- Pendentes conhecidos: erro de login do estúdio e veredito da cena 1 do dorama piloto.
