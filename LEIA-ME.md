# Diário de Classe – 4º e 5º ano

App do professor para o diário do 4º e 5º ano, da SEMED Viseu/PA.

- Endereço: https://semedviseu-ai.github.io/diario-45/
- Código da turma: 45-XXXXXX. O professor pode digitar só os 6 caracteres.
- DEMO abre uma turma de demonstração.

## Dois códigos por turma
Cada turma tem **dois códigos** (aba DIARIO_45, coluna "papel"):

- **REGENTE:** chamada geral, registro de atividades e notas de todos os componentes, menos Educação Física.
- **ED. FÍSICA:** chamada, registro e notas só de Educação Física.

Um não vê nem altera o diário do outro: a central confere cada envio. Os dois vão para o mesmo diário da turma no monitoramento.

## Chamada
- C = compareceu, F = falta, FJ = falta justificada.
- FJ entra na soma como presença.
- O registro de atividades tem o dia, a C.H (carga horária) e o texto.

## Notas
Em cada bimestre e componente:
- O professor lança a atividade em classe e a atividade extraclasse.
- Cada uma vai de 0 a 10, mas a soma (o resultado acumulado do bimestre) não passa de 10.
- O resultado acumulado é a nota do bimestre no monitoramento.

Recuperações:
- A 1ª recuperação (fim do 2º bimestre) e a 2ª (fim do 4º) entram no lugar da menor nota do semestre, se forem maiores.

Média anual:
- M.A = (1ª×2 + 2ª×3 + 3ª×2 + 4ª×3) ÷ 10.
- A média mínima para aprovação é 5,0.

## O que vai para o monitoramento
Vale a regra do gestor: se ele já lançou outro valor, vale o dele, e o app avisa o professor.
- Presenças e faltas por bimestre, geral e de Educação Física.
- Aulas dadas.
- As notas dos 4 bimestres de cada componente.
- As duas recuperações.
- A situação do estudante (T, D ou F com data; R = regular).

## Turmas multisseriadas de 1º ao 5º ano
A turma tem dois códigos:
- **CI-** (Diário do Ciclo) para os estudantes de 1º a 3º ano.
- **45-** (este diário) para os de 4º e 5º ano.

Cada diário mostra só os seus estudantes. As aulas dadas gerais da turma ficam com o Diário do Ciclo.

## Impressão
Segue o modelo oficial, na ordem:
1. Capa
2. Hino
3. Relação dos estudantes
4. Frequência mensal
5. Registro de atividades (contínuo)
6. Atividades avaliativas (2 folhas por bimestre)
7. 1ª e 2ª recuperação
8. Mapa final do resultado escolar (1 folha por componente)
9. Instruções normativas, competências da BNCC e códigos alfanuméricos

O professor de Educação Física imprime a parte dele: frequência, registro e mapa final de Educação Física.

## Versões
- 1.0.0: primeira versão.
- 1.1.0: um código para o(a) professor(a) regente e outro para o(a) de Educação Física; cada um só vê a sua parte.
- 1.1.1: impressão — "Ano Letivo" na mesma linha da lista de estudantes e tabela do mapa final alinhada.
- 1.2.0: envio automático mais espaçado (cerca de 10 min, e 1 a 2 min depois de mexer), para a central aguentar a rede toda (central v2.26, com fila).
- 1.3.0: botão Instalar o diário neste aparelho (tela inicial e aba Turma) e link para a página inicial dos diários (todas as etapas).
- 1.4.0: abre também as turmas do Diário do 6º ao 9º ano (códigos 69-).
- 1.5.0: aba Turma → "Importar planilha do diário (Excel)": traz da planilha do diário da rede a frequência (C, F, FJ), o registro de atividades, as observações dos meses, as notas dos 4 bimestres e as recuperações. Os estudantes são reconhecidos pelo nome; datas com erro de digitação (mês ou ano trocado, dia repetido) são corrigidas e avisadas. O código de Ed. Física importa só as notas de Ed. Física. Novo arquivo: `xlsx.mini.min.js` (leitor de planilhas, SheetJS, licença Apache 2.0) — suba junto.
- 1.5.1: na importação, os estudantes da planilha que não estão na turma do monitoramento podem ser incluídos (caixa "Incluir na turma"): entram no monitoramento como inserção do(a) professor(a), com a nota "Incluído(a) pelo(a) professor(a) no Diário de Classe em dd/mm/aaaa — a escola deve conferir", e os dados deles da planilha entram em seguida (central: Diario45.gs e DiarioFila.gs).
- 1.5.2: importação reconhece nomes escritos de jeito parecido (SOUSA/SOUZA, CORREA/CORREIA, TH/T, Y/I, letras dobradas). Para cada nome que ainda não bater, a tela mostra uma lista para escolher: "= estudante da turma" (mesma pessoa, nome diferente — já vem sugerido quando é parecido), "incluir na turma" ou "deixar de fora".
- 1.5.3: a importação ignora estudantes excluídos no monitoramento (não casa nomes com eles).
- 1.6.0: vale sempre o último lançamento (do diário ou do gestor no monitoramento). Os avisos do app explicam isso.
- 1.6.1: o link do WhatsApp entra direto na turma também no 1º acesso (antes a página recarregava e pedia o código).
- 1.6.2: reconhece também os códigos do diário da EJA (EJ-…).
- 1.6.3: reconhece também os códigos do diário da EJA 3ª e 4ª etapa (E3-…).
- 1.8.1: proteção contra clique repetido (o botão fica travado até a central responder; pedido igual não vai duas vezes; prazo máximo de 3 minutos). Não desfazer.
- 1.9.0: o INEP da escola já vem preenchido (lista `INEPS`, a mesma do Monitoramento) e o(a) diretor(a) vem da central (arquivo EscolaDiario.gs do Apps Script). O que vem pronto fica travado. Não desfazer.
- 1.10.0: topo no mesmo desenho dos outros sistemas da SEMED. No celular, a parte do logo sobe ao rolar e o nome da turma fica preso. Não desfazer.
- 1.11.0: revisão geral. Data ou hora errada do aparelho não faz perder lançamento; o diário ocupa cerca de um quarto do espaço no aparelho; duas janelas abertas não apagam uma o que a outra fez; quando a central está ocupada, avisa e tenta de novo sozinho. Não desfazer.
- 1.12.0: no celular, a frequência do mês cabe na largura da tela (uma tira por estudante, `tiraMes`; toque no estudante abre o mês dele, `verMes`); no computador continua a grade. Os botões de mês, componente e bimestre quebram a linha em vez de rolar. O Monitoramento passou a se chamar Escola em Dia. A folha impressa não mudou. Não desfazer.
- 1.14.0: nota e média sem arredondar (decisão do Robson, 31/12/2026). 5,0 ou mais aprova; 4,95 continua 4,95 e reprova. Não desfazer.
- 1.14.1: ícone novo do sistema, da série "Ícones dos sistemas da SEMED" (pedido do Robson, 01/01/2027). Não desfazer.
