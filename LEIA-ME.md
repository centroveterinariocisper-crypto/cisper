# Lista do dia · Centro Veterinário Cisper

App da recepção com as mensagens de WhatsApp do dia (pós-atendimento, vacinas, depois do orçamento e clientes sumidos).

- **Endereço do app:** https://centroveterinariocisper-crypto.github.io/cisper/
- **Quem usa:** Duda (manhã, 8h às 14h), Débora (tarde, 14h às 20h) e Paulo (administrador). Cada um entra com a própria senha.
- **Senhas e chave do GitHub:** não ficam aqui. Ficam só com o Paulo.

## Rotina

1. Domingo e quarta à noite, uma tarefa agendada do Claude monta a lista sozinha (passo a passo em `ferramentas/ROTINA-AUTOMATICA.md`). Para atualizar fora desses dias, o Paulo toca em **Executar agora** na tarefa. A tarefa usa a **chave da automação**, que fica só no computador do Paulo (Área de Trabalho\Cisper\chave-automacao.txt), nunca aqui.
2. O Claude lê o NuvemVet (só leitura), gera a lista criptografada e publica direto neste repositório (`dados.enc`). Basta a senha do Paulo: a lista reaproveita a chave da lista publicada, então Débora e Duda continuam com as mesmas senhas. As três senhas só são necessárias para trocar alguma delas.
3. A lista aparece sozinha no app da Débora, da Duda e do Paulo. O app não pede mais chave do GitHub: confere sozinho a cada 2 minutos, tem o botão **🔄 Atualizar** e avisa em verde quando chega lista nova.
4. Na mesma hora o Claude roda `ferramentas/receitas.js` no NuvemVet, confere as doses das receitas desde a última lista (mg/kg × literatura) e manda o que estiver fora da faixa em `alertas.json` (`publicar.py … alertas=alertas.json`). Esses avisos aparecem **só no perfil do Paulo** ("💊 Receitas para conferir"), criptografados com uma chave que só a senha dele abre.

5. **Contagem do estoque (sábado):** a mesma tarefa puxa os produtos do NuvemVet (`ferramentas/produtos.js`, relatório "Produtos e Estoque") e manda junto com a lista. No sábado, quem está de plantão vê o aviso "🔢 Hoje tem contagem do estoque" e digita a quantidade de cada produto no app (Estoque → 🔢 Contagem), sem folha. A contagem fica gravada, criptografada, em `contagem-AAAA-MM-DD.json` no `cisper-marcas`. O Paulo vê na mesma aba o que bateu, o que ficou diferente do NuvemVet e o que zerou.

## O que tem neste repositório

| Arquivo | Para que serve |
| --- | --- |
| `index.html` | O app (tela, mensagens prontas, regras de quem vê o quê) |
| `sw.js`, `manifest.webmanifest`, `*.png` | Instalar no celular em tela cheia, com o ícone da clínica |
| `dados.enc` | A lista publicada, **criptografada** (sem a senha não dá para ler) |
| `ferramentas/coleta_semana.js` | Script que o Claude roda no NuvemVet para montar a lista da semana |
| `ferramentas/receitas.js` | Script que o Claude roda no NuvemVet para ler as receitas e conferir as doses |
| `ferramentas/publicar.py` | Gera a lista criptografada (e os avisos de receita só do adm) |

## Regras da lista

- **Pós-atendimento:** consulta, aplicação, curativo, fluido ou cirurgia de 2 a 4 dias atrás, de quem não voltou. Fica de fora quem fez exame, internação ou ticket de R$ 400 ou mais, exceto cirurgia e castração, que entram sempre.
- **Vacina:** retorno vencido há até 14 dias ou que vence nos próximos dias, sem aviso marcado no NuvemVet. A mensagem sai 3 dias antes.
- **Depois do orçamento:** um contato, 2 dias depois, perguntando como o animal está, sem falar do orçamento. Fica de fora quem já pagou metade, fez exame ou ticket de R$ 400 ou mais.
- **Cliente sumido:** sem visita entre 6 meses e 2 anos, quem mais gastou primeiro, 20 por dia.
- **Pós-atendimento com receita:** a mensagem cita os remédios da receita do dia e pergunta se o tutor está conseguindo dar certinho.
- **Para todos:** sem animal com óbito ou eutanásia; cliente que teve óbito, eutanásia, cremação ou "corpo" no financeiro (qualquer animal) ou óbito em internação nos últimos 24 meses fica fora inteiro; animal que teve internação e não voltou mais à clínica fica fora; o que ficou fora vai como aviso para o Paulo; no máximo uma mensagem por semana por cliente; cliente parado só a cada 4 meses; quem tem "NÃO ENVIAR WHATSAPP" nas anotações do NuvemVet nunca entra.
- **Divisão:** de segunda a sexta, cada tipo de mensagem é dividido meio a meio entre as duas. No sábado só uma trabalha e a lista inteira do dia é dela. Quem faz cada sábado o Paulo marca no app, na aba "📅 Sábados" (fica gravado em `escala.json` no repositório `cisper-marcas`). Sábado sem ninguém marcado: as duas dividem.

## Lembretes

- A chave do GitHub usada para publicar vence em **01/01/2027**. Criar outra em github.com/settings/personal-access-tokens/new (repositório `cisper`, permissão Contents: Read and write) e trocar no app em "Trocar chave do GitHub".
- **Acompanhamento (adm):** aba "📊 Acompanhamento" mostra o que cada uma fez e não fez no dia e o total da semana. As marcações são gravadas, criptografadas, no repositório privado `cisper-marcas`, com uma chave própria (Contents: Read and write só nesse repositório). Essa chave vai criptografada dentro da lista publicada; sem ela, cada celular vê só as próprias marcações.
- Visual "Maré Mansa": fontes Outfit e Instrument Serif (licença OFL, pasta `fonts/`).
