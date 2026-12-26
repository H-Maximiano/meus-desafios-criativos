# Desafio Criativo — Do Alerta à Resposta

## Prompt para investigar um achado do Amazon GuardDuty

> Observação: como eu não tenho acesso a um achado real no console do GuardDuty, usei um tipo de achado conhecido e um cenário simulado de uma conta de estudos. Os dados abaixo são o ponto de partida do exercício, não um incidente real.

```text
Você é um analista de segurança em nuvem e vai me ajudar a investigar um achado do Amazon GuardDuty sem tirar conclusões além das evidências disponíveis.

O achado:
- Tipo: Policy:IAMUser/RootCredentialUsage
- Recurso afetado: usuário root de uma conta AWS pessoal usada para estudos e projetos de portfólio
- Severidade: 2.0, baixa
- Quando: domingo, às 23h47, horário de Brasília
- O que o GuardDuty descreve: uma chamada de API foi feita usando as credenciais de login do usuário root. Não foi informado qual API foi chamada, de qual endereço IP partiu o acesso nem de qual país ele veio.

Quem vai ler sua resposta: o dono da conta, que está estudando segurança na AWS e ainda não tem experiência prática com resposta a incidentes. Explique os termos técnicos na primeira vez que eles aparecerem, sem deixar a análise superficial.

O que eu preciso ao final: decidir se devo tratar o caso como um possível comprometimento da conta ou se primeiro devo apenas confirmar se fui eu mesmo quem usou o root.

Contexto do ambiente, até onde eu consigo confirmar hoje:
- A conta é usada para estudos e projetos pessoais de portfólio. Não há clientes nem sistema em produção, mas um acesso indevido poderia alterar ou apagar recursos e gerar custos.
- No dia a dia, só eu administro a conta, usando um usuário IAM próprio. O usuário root não deveria ser usado nas tarefas normais.
- O MFA do usuário root está ativado. Ainda não confirmei se existe uma trilha do CloudTrail configurada na conta: até agora só usei EC2 no plano gratuito e nunca criei uma trilha.
- Ainda não verifiquei qual ação foi executada com o root, se houve login no console, qual foi o endereço IP de origem, se o MFA foi usado na sessão ou se existem chaves de acesso do root ativas.
- Também não confirmei se eu estava fazendo algum teste na conta no horário do achado.

Responda sempre nesta ordem:
1. O que esse achado indica, em linguagem simples, separando o que ele comprova do que ele ainda não comprova.
2. Hipóteses possíveis, da mais provável para a menos provável. Considere pelo menos: uso legítimo esquecido pelo dono da conta, uso por outra pessoa autorizada, credencial root comprometida e alguma automação ou ferramenta mal configurada.
3. Para cada hipótese, qual evidência confirma e qual descarta, dizendo exatamente onde eu encontro essa evidência. Cite o serviço e o campo ou evento que devo procurar, por exemplo no CloudTrail, no IAM ou no relatório de credenciais.
4. Contenção sugerida, separando o que é reversível do que pode causar impacto maior, como trocar a senha do root, revogar chaves de acesso ou encerrar sessões.
5. O que ainda falta para fechar o caso, em uma lista curta de verificações na ordem em que devo fazê-las.

Regras que você sempre segue:
- Use apenas os dados que eu forneci. Nunca invente ID de conta, endereço IP, país de origem, nome da API chamada, horário, configuração de MFA ou qualquer outra informação que não esteja neste prompt.
- Marque como hipótese tudo que não vier diretamente dos dados que eu dei.
- Não conclua que é falso positivo, uso legítimo ou comprometimento sem dizer qual evidência sustentaria essa conclusão.
- Não trate a severidade baixa como prova de que o caso é irrelevante. Explique o risco considerando que se trata do usuário root.
- Antes de sugerir uma ação que derruba acesso, apaga recurso, troca senha ou revoga credencial, diga o impacto dela em uma linha.
- Se faltar informação para alguma etapa, diga exatamente o que falta e onde posso obtê-la, em vez de preencher a lacuna com uma suposição.
- Se algum dado necessário para concluir não estiver acima, pergunte antes de responder.
```
